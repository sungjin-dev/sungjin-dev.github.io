---
title: "[Web]웹브라우저에 파일 업로드하기"
excerpt: "실습을 통한 모의 구현 및 구동원리 파악하기"
categories: web
tags:
  - JDK
  - Tomcat
  - 동시성
  - Java
  - Servlet
  - UploadServlet
  - 서블릿 컨테이너
  - 서블릿 객체
  - WebServlet
  - enctype
  - MultipartConfig
  - maxFileSize
  - maxRequestSize
  - 데이터 스트림
  - HTML escape
  - CopyOnWriteArrayList
  - XSS공격
  - context-param
toc: true
toc_sticky: true
---


이번에는 웹 브라우저에 파일 업로드하는 방법에 대해서 알아보자. 


## 1. 이미지 업로드 — UploadServlet

이미지 파일 크기를 제한하고, 빈 파일이거나 크기 초과, 이미지가 아닌 내용을 반려하고, 통과하면 UUID로 지 이름으로 저장한다. 
뒤 목록으로 redirect합니다.

```java
import java.io.IOException;
import java.io.InputStream;
import java.io.PrintWriter;
import java.nio.file.Files;
import java.util.UUID;

import jakarta.servlet.ServletException;
import jakarta.servlet.annotation.MultipartConfig;
import jakarta.servlet.annotation.WebServlet;
import jakarta.servlet.http.HttpServlet;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import jakarta.servlet.http.Part;

@WebServlet("/upload")

@MultipartConfig(fileSizeThreshold = 1024 * 1024, maxFileSize = 2 * 1024 * 1024, maxRequestSize = 5 * 1024 * 1024)
// 서블릿은 @MultipartConfig 가 있어야 request.getPart() 로 파일을 받음

public class UploadServlet extends HttpServlet{

    @Override
    protected void doGet(HttpServletRequest request, HttpServletResponse response) throws IOException {
        render(response, "");
    }

    @Override
    protected void doPost(HttpServletRequest request, HttpServletResponse response) throws IOException, ServletException {
        
        Part part; // Part는 업로드된 파일 하나를 다루기 위한 Servlet API의 인터페이스
        String title;
        try {
            title = request.getParameter("title");
            part = request.getPart("image"); //- part : 업로드된 파일 객체
        } catch (IllegalStateException e) {
            response.setStatus(HttpServletResponse.SC_REQUEST_ENTITY_TOO_LARGE);
            render(response, "파일은 2MB 이하만 올릴 수 있습니다.");
            return; 
        }

        if (part == null || part.getSize() == 0) {
            render(response, "이미지 파일을 선택하세요.");
            return ;
        }

        String ext = imageExtension(part);
        if (ext == null) {
            render(response, "PNG 또는 JPG 이미지만 올릴 수 있습니다.");
            return ;
        }

        FileStore store = FileStore.of(getServletContext());
        String storedName = UUID.randomUUID() + ext;
        try (InputStream in = part.getInputStream()) {
            Files.copy(in, store.dir().resolve(storedName));
        }
        //- getInputStream() : 파일의 실제 데이터를 읽을 수 있는 입력 스트림 반환
        // - in : 파일 데이터를 읽기 위한 통로
        // 업로드된 이미지의 실제 바이너리 데이터를 읽을 준비
        String original = part.getSubmittedFileName();
        original = original.substring(Math.max(original.lastIndexOf('/'), original.lastIndexOf('\\')) + 1);
        response.sendRedirect(request.getContextPath() + "/files");
    }

    private String imageExtension(Part part) throws IOException {  // 확장자 검증
        byte[] head = new byte[8];
        int n;
        try(InputStream in = part.getInputStream()) {
            n = in.readNBytes(head, 0, 8);
        } 
        if (n >= 8 && head[0] == (byte) 0x89 && head[1] == 'P' && head[2] == 'N' && head[3] == 'G') {
            return ".png";
        }
        if (n >= 3 && head[0] == (byte) 0xFF && head[1] == (byte) 0xD8 && head[2] == (byte) 0xFF) {
            return ".jpg";
        }
        return null;
        }

        private void render(HttpServletResponse response, String msg) throws IOException {
    response.setContentType("text/html; charset=UTF-8");
    String safeMsg = msg == null ? "" : Html.escape(msg);

    String html = """
            <!DOCTYPE html>
            <html lang="ko">
            <head>
                <meta charset="UTF-8">
                <title>이미지 업로드</title>
            </head>
            <body>
                <h1>이미지 업로드</h1>
                <p class="msg">%s</p>
                <form action="upload" method="post" enctype="multipart/form-data">
                    <p>제목 <input name="title"></p>
                    <p>파일 <input type="file" name="image" accept="image/png,image/jpeg"> (PNG · JPG, 2MB 이하)</p>
                    <p><button type="submit">올리기</button></p>
                </form>
                <p><a href="files">Image List</a></p>
            </body>
            </html>
            """.formatted(safeMsg);

    response.getWriter().print(html);
}
    }
```

### CHECK POINT

1) `@MultipartConfig`<br>
   ->   서블릿은 **@MultipartConfig**가 있어야 `request.getPart()`로 파일을 받음<br>
   ->  maxFileSize : 개별 파일 최대 용량 2MB, maxRequestSize : 업로드된 모든 파일 합계 + 일반 폼 텍스트/필드 데이터 최대 5MB<br>
   <br>
2) `method="post"` 을 쓴다. **doPost()** 메서드 사용!<br><br>
3) `Part part;` : Part객체는 웹 폼에서 `<form enctype="multipart/form-data">` 방식으로 데이터를 보내면, 요청 본문이 여러 개의 파트(multipart)로 나뉘어 서버로 전달.<br>
   Part는 이 조각 하나하나의 **헤더 정보**, **파일 이름**, **크기**, **데이터 스트림에 접근**할 수 있도록 도와줌<br>
   `getInputStream()`을 통해 업로드된 이미지의 실제 바이너리 데이터를 읽을 수 있게 됨.<br><br>
4) `enctype=\"multipart/form-data` : HTML 본문 데이터를 전송할 때, 일반 텍스트와 파일 등의 데이터를 각각 분리된 파트(Part)로 구성하여 전송하는 인코딩 방식<br<br>
5) input type="file" : input 태그의 type은 'file'이다. 주의하도록 하자.<br><br>
6) Html.escape(msg) -> XSS(크로스사이트 스크립팅) 공격을 방지하기 위한 수단. 다음 코드를 통해 자세하게 알아보자!<br>


## 2. Html escape 모듈

```java
public final class Html {
    private Html() {
    }

    public static String escape(String s) {
        if (s == null) {
            return "";
        }
        StringBuilder sb = new StringBuilder(s.length() + 16);
        for (char c : s.toCharArray()) {
            switch (c) {
                case '&' -> sb.append("&amp;");
                case '<' -> sb.append("&lt;");
                case '>' -> sb.append("&gt;");
                case '"' -> sb.append("&quot;");
                case '\'' -> sb.append("&#39;");
                default -> sb.append(c);
            }
        }
        return  sb.toString();
    }
}
```

**HTML escape**는 `<, >, &, ", '`처럼 HTML 내에서 특별한 뜻을 가진 문자를 `&lt;, &gt;, &amp;, &quot;, &apos;` 같은 HTML 엔티티로 바꾼다. 
그래야 브라우저가 태그가 아닌 글자로 그대로 표시하기 떄문이다. 
<br>
**XSS공격**은 사용자의 브라우저를 통해 원치 않는 요청을 보내고 웹 애플리케이션에 의도치 않은 행동을 유발할 수 있으며, 이는 사이트 간 요청 위조(CSRF)까지 가능하다. 
따라서 태그가 아닌 문자 그대로 나오게 만들어 태그 내 악의적인 스크립트를 주입하여 공격하는 행위를 막아내는 것이다. 


## 3. AppListener : 웹 애플리케이션의 생명주기 및 상태 변화 감지

```java

import java.io.IOException;
import java.io.UncheckedIOException;
import java.nio.file.Files;
import java.nio.file.Path;

import jakarta.servlet.ServletContext;
import jakarta.servlet.ServletContextListener;
import jakarta.servlet.annotation.WebListener;
import jakarta.servlet.ServletContextEvent;

@WebListener
public class AppListener implements ServletContextListener{
    
    @Override
    public void contextInitialized(ServletContextEvent event) {
        ServletContext ctx = event.getServletContext();
        Path dir = Path.of(ctx.getInitParameter("uploadDir"));
        try {
            Files.createDirectories(dir);
        } catch (IOException e) {
            throw new UncheckedIOException("업로드 폴더를 만들 수 없습니다: " + dir, e);
        }
        ctx.setAttribute("fileStore", new FileStore(dir));
    }
}

```

### CHECK POINT

1) `@WebListener` : 서블릿 컨테이너에게 이 클래스가 리스너라는 사실을 알려주는 어노테이션
2) `ServletContextListener` : 서블릿 컨테이너가 제공하는 인터페이스 <br>
  **주요 메서드** : 웹 애플리케이션의 생명주기에 맞춰 실행(사용자가 웹페이지에 접속할 때마다 실행X)<br>

| 메서드 | 실행 시점 |
| --- | --- |
| contextInitialized() | 웹 애플리케이션 시작 |
| contextDestroyed() | 웹 애플리케이션 종료 |

3) **ServletContext ctx = event.getServletContext();** <br>
   -> 여기서 event란 서블릿 컨테이너에서 웹 애플리케이션의 생명주기(시작·종료)나 세션·속성 변화 같은 '이벤트'가 발생했을 때, 리스너(Listener) 메서드에 자동으로 넘겨주는 이벤트 객체를 말하는데, 이벤트 발생 시 그 공용객체를 꺼내 ctx에 참조값을 넣는다.<br><br>
5) `ctx.getInitParameter("uploadDir")` : `web.xml` 등에 설정된 초기화 파라미터 값을 가져온다.<br>
   
   ```xml
   <context-param>
    <param-name>uploadDir</param-name>
    <param-value>C:/uploads</param-value>
   </context-param>
   ```  
 문자열 `"C:/uploads"`으로 전환된다. `context-param`은 Python에서 **config.py**로 상수들을 모아놓고 관리하는 느낌이랑 유사하다. 

**여기서 이 부분에서 핵심은 초기화다!** <br>

```
ctx.setAttribute("fileStore", new FileStore(dir));
```
<br>

**애플리케이션이 시작될 때(이벤트 발생) FileStore객체를 생성하고 ServletContext에 등록한다.** <br>
FileStore객체 또한 당연히 공용객체이므로 여러 서블릿에서 공유하며 사용하게 된다.<br> 
<br>
고로 AppListener는 이 FileStore 객체를 애플리케이션 전체에서 공유하도록 등록하는 역할을 수행한다고 볼 수 있다.<br> 
<br>
참고로 자바스크립트의 `Event Listener`의 경우 **브라우저가** 사용자 행동이나 DOM 관련 이벤트를 발생시키는데 반해,<br> 
`AppListener`는 Servlet Container(Tomcat)가 생명주기 이벤트를 발생시킨다. 주체가 다르다는 점도 알아 두자.<br> 

**정리해보면 다음과 같다.**
<br>
1. new FileStore(dir)로 FileStore 객체 생성<br>
2. 생성자의 매개변수 dir에 업로드 경로 전달<br>
3. FileStore 내부의 this.dir에 경로 저장<br>
4. 생성된 FileStore 객체를 ServletContext에 "fileStore"라는 키로 등록<br>
<br>
이제 FileStore를 알아보자. 


## 4. FileStore 

```java
import java.nio.file.Path;
import java.util.List;
import java.util.concurrent.CopyOnWriteArrayList;

import jakarta.servlet.ServletContext;

public class FileStore {
    
    private final Path dir;
    private final List<UploadedFile> files = new CopyOnWriteArrayList<>();

    public FileStore(Path dir) {
        this.dir = dir;
    }

    public static FileStore of(ServletContext ctx) {
        return (FileStore) ctx.getAttribute("fileStore");
    } 
    public Path dir() { 
        return dir; 
    }
    public List<UploadedFile> list() { 
        return files; 
    }
    public void add(UploadedFile f) {
        files.add(0, f);
    }

    public UploadedFile find(String storedName) {
        for (UploadedFile f : files) {
            if (f.getStoredName().equals(storedName)) {
            return f;
            }
        }
        return null;
    }
       
} 
```   
<br>
FileStore 객체 안에 UploadedFile 객체들을 여러 개 저장하는 구조가 생성된다. 
<br>

`private final List<UploadedFile> files = new CopyOnWriteArrayList<>();`
<br>

일반적인 ArrayList와 달리 **CopyOnWriteArrayList**는 내부 배열을 복사해서 새로운 배열을 만들고 이를 참조하는 방식이다.  
<br>

예를 들면 [A] -> [A,B] 이 과정이 이루어질 때 파이썬과는 달리 **자바의 배열은 생성된 이후 크기를 변경할 수 없다.** 
<br>
따라서 새로 내부배열을 복사해서 새로운 주소에 배열이 생성될테고, 그 배열의 주소를 참조하는거다. 
<br>

즉 files의 객체는 그대로 존재하지만, 그 객체가 참조하는 배열의 주소는 계속 변경된다는 말이다.
<br>
`CopyOnWriteArrayList`는 어떻게 보면 귀찮은 여러 작업을 수행해주는 고마운 아이다. 안정성도 제고될테니 말이다.  
<br>

또한 final이 붙어 있어 files가 가리키는 List 객체 참조를 다른 객체로 바꿀 수 없다. 
<br>

**참고!**

```mermaid
flowchart LR
    subgraph SC["ServletContext"]
        ATTR["속성 키: #quot;fileStore#quot;"]
    end

    subgraph FS["FileStore 객체"]
        direction TB
        DIR["필드: dir"]
        FILES["필드: files"]
    end

    PATH["Path 객체"]

    subgraph COW["CopyOnWriteArrayList 객체"]
        direction TB
        ARR_TITLE["내부 배열"]
        subgraph ITEMS["요소 목록"]
            direction LR
            UF_A["UploadedFile A"]
            UF_B["UploadedFile B"]
            UF_C["UploadedFile C"]
        end
    end

    ATTR -->|"FileStore 객체 참조"| FS
    DIR -->|"Path 객체 참조"| PATH
    FILES -->|"CopyOnWriteArrayList 객체 참조"| COW
    ARR_TITLE --> ITEMS
```

`files.add(0, f);`을 통해 계속 새로운 객체들은 매번 배열 **첫번째 자리**에 들어오게 된다. 
<br>
그렇다면 이번에는 `files`가 참조하는 배열에는 어떤 값들이 들어가는지 알아보자. 

## 5. UploadedFile

```java
public class UploadedFile {

    private final String storedName;
    private final String originalName;
    private final String title;
    private final long size;

    public UploadedFile(String storedName, String originalName, String title, long size) {
       this.storedName = storedName; 
       this.originalName = originalName; 
       this.title = title; 
       this.size = size; 
    }

    public String getStoredName() { return storedName; }
    public String getOriginalName() { return originalName; }
    public String getTitle() { return title; }
    public long getSize() { return size; }

}
```

이 클래스는 파일 하나의 정보를 담는 **데이터 객체**이다. 
<br><br>
예를 들어 우리가 `report.pdf`를 업로드했다고 가정해 보자.<br>

| 필드 | 저장되는 정보 |
| --- | --- |
| storedName | 서버에서 사용하는 저장 파일명 |
| originalName | 사용자가 업로드한 원본 파일명 |
| title | 파일 제목 |
| size | 파일 크기 |

<br><br>
업로드할 때마다 다음과 같은 객체를 하나씩 생성하게 된다.<br>


```java
UploadedFile file = new UploadedFile(
    "a82f31.pdf",
    "report.pdf",
    "2026년 보고서",
    102400L
);
```


그리고 이를 **FileStore**에 전달하게 되고, 이를 배열 첫번째 자리에 넣고 이를 **files**가 참조하는 구조다. 
<br>

## 6. 결과물

<br>
Maven프로젝트 clean, compile, package과정을 정상적으로 완료한 후 `.war`파일을 tomcat webapps폴더 안에 복사해서 넣은 후
<br>


서버를 실행하고<br> 
<br>
`http://127.0.0.1:8080/day08/upload` 이 URL주소를 치고 들어가면 다음과 같은 화면이 렌더링된다.<br> 
<br>
<img width="456" height="244" alt="image" src="https://github.com/user-attachments/assets/16b261b8-989f-4f21-bfa2-c0cd73acee81" />
<br><br>
이런식으로 내 로컬 pc에 저장된다. 파일명은 UUID다.<br>
<br>
<img width="338" height="229" alt="image" src="https://github.com/user-attachments/assets/56cbbd68-7c47-4bb7-9c21-bb74f674f326" />
<br>

지금은 uploadDir의 파일경로를 `C:/web100/uploads`로 변경한 상태다. 
<br>
**즉. web.xml의 context-param태그의 param-value를 변경**


