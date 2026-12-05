---
title: "[Web]Servlet/JSP 기반 웹 애플리케이션 구현하기"
excerpt: "Maven 프로젝트와 Tomcat"
categories: web
tags:
  - JDK
  - Tomcat
  - Maven
  - Java
  - Servlet
  - JSP
  - pom.xml
  - Lifecycle
  - 서블릿 컨테이너
  - 환경변수
  - WebServlet
  - 어노테이션
toc: true
toc_sticky: true
---

## 1. 필수 파일 설치 및 시스템 환경변수 추가하기

일단 `JDK-21`과 `Maven 3.10.2`, `Tomcat` 최신버전인 11.0.29을 다운받아 C드라이브에 설치해보자. JDK같은 경우에는 25도 있고 27도 있다.<br> 
본인용도에 맞게 설치하면 된다. 참고로 JDK 21의 장점은 가상 스레드를 통한 높은 동시성 처리와 LTS 버전 안정성이 뛰어나다.<br> 
<br>
설치 이후에는 반드시 시스템 환경변수를 등록해야한다. 
<br><br>
먼저 시스템 변수에 추가해주고

<img width="460" height="131" alt="image" src="https://github.com/user-attachments/assets/8e1d507a-8f54-4b74-9972-44d9854ac831" />

그다음 Path를 클릭해서

<img width="367" height="402" alt="image" src="https://github.com/user-attachments/assets/74a850f9-0c80-44e5-8119-68d8af35110e" />

C:\Program Files\Eclipse Adoptium\jdk-21.0.13.9-hotspot\bin
<br>
%JAVA_HOME%\bin
<br>
요것만 추가해주면 된다. 

## 2. Vscode 작업

그다음은 간단하다. 
<br>
VScode를 열어 `Community Server Connectors` 확장프로그램을 설치해준다. 

<img width="490" height="152" alt="image" src="https://github.com/user-attachments/assets/39894add-887b-417b-bb2b-8e941916b3ba" />

그러면 왼쪽 탐색기 하단에 server가 보인다. 클릭한 후 생긴 Community Server Connectors을 우클릭하고 'Create New Server'을 누른다 

<img width="202" height="85" alt="image" src="https://github.com/user-attachments/assets/5ee8c7fd-44b7-4bc3-bb0e-07535c555858" />

그러면 기존에 Tomcat을 다운 받았기 때문에 `No, use server on disk`누르고 Tomcat설치한 폴더로 경로를 지정만 해주면 끝난다. 

<img width="226" height="65" alt="image" src="https://github.com/user-attachments/assets/2bf6a5a3-ba8f-45ef-96b6-58c97ea32cd3" />
<br>
완료하고 나면 Community Server Connectors 밑에 귀여운 Tomcat 고양이가 생겨난다. 

우클릭하고 Server Start를 누르면 

<img width="664" height="109" alt="image" src="https://github.com/user-attachments/assets/49e0a7eb-388f-40b2-9449-f52c98bab7de" />

이렇게 터미널에 뭐가 막 뜨면서 Tomcat 서버가 열린다. 

자 이제 URL에 127.0.0.1:8080 입력하고 실행보자. Tomcat은 기본적으로 포트번호가 8080이다. 종료는 8005이다.

<img width="805" height="221" alt="image" src="https://github.com/user-attachments/assets/59ab9d5d-8490-4c72-bd65-1c17070fa1ac" />
요렇게 뜨면 일단 성공이다. 

## 3. Maven 자동화빌드 도구 연동 및 pom.xml 수정

이제 우리가 만든 프로젝트를 연동해서 구현하면 된다. 

여기서 Maven 자동화빌드 도구가 쓰인다. 

 1. VS Code에서 Ctrl + Shift + P를 누르고 maven을 검색기에 입력한다.<br>
 2. 그러면 Maven New Project를 클릭한다.<br>
 3. maven archetype webapps를 누른다.<br>
    
 <img width="952" height="595" alt="5" src="https://github.com/user-attachments/assets/e3533aaa-c915-4009-9f1b-2a1a2fb5803e" />

그리고 프로젝트 폴더를 지정하고 나면 터미널이 분주해진다.<br>
다음과 같이 멈추면 아무거나 누르고 나서 y or Y를 누르면 된다. 
<br>
<img width="344" height="139" alt="image" src="https://github.com/user-attachments/assets/f6c3c7b5-4217-4b89-9c5a-3f87701eab1a" />

그러면 하위 폴더에 다음과 같은 파일들이 생겨난다. 

<img width="225" height="76" alt="image" src="https://github.com/user-attachments/assets/3d10bee4-c4d9-4b3e-ab5c-4a78ff018be6" />

먼저 pom.xml 수정해주자 

<img width="1219" height="814" alt="5" src="https://github.com/user-attachments/assets/8c75a6d0-5b02-426a-b144-16d453a02fab" />

`properties` 태그 안에 보면 버전이 적혀있는데 내 JDK버전에 맞게 1.7 -> 21로 바꿔주었다. 

dependencies태그 안에 dependency도 변경하거나 추가해야하는데 주의할건 전체를 교체하는게 아니다. dependency만 교체하거나 추가하는거다.
dependencies태그는 그대로 두자. 

https://mvnrepository.com/에 들어가서 Jakarta를 치고  `Jakarta Servlet API`를 클릭한다. 
<img width="1062" height="403" alt="image" src="https://github.com/user-attachments/assets/d641f5a5-81eb-47fb-ae0f-efa99a2d43b5" />

<img width="828" height="461" alt="image" src="https://github.com/user-attachments/assets/4b77e6b4-0791-43c3-ab53-88381365b740" />
제일 인기많은 6.0을 선택해준다. 

<img width="821" height="281" alt="image" src="https://github.com/user-attachments/assets/75a8406f-5780-4e9a-9553-6eacf6fa5929" />
그리고 Maven 코드를 누르면 자동으로 카피된다. 이를 pom.xml dependencies태그 안에 넣어주면 끝! 

<img width="674" height="203" alt="image" src="https://github.com/user-attachments/assets/d986593f-9cdf-4e46-9503-964610a053db" />

## 4. Servlet 클래스 만들기

서블릿 은 HttpServlet 을 상속해 doGet · doPost 에서 요청을 읽고 응답을 쓰는 자바 클래스이다. 정적 HTML과 달리 요청이 올 때마다 응답을 새로 만든다. 
<br>
먼저 src\main 하위 폴더로 java폴더를 만들고 그곳에 서블릿 클래스 코드를 작성해서 넣어준다. 

### 1. HelloServlet
```java
import java.io.IOException;
import java.io.PrintWriter;
import java.time.LocalTime;
import java.time.format.DateTimeFormatter;

import jakarta.servlet.annotation.WebServlet;
import jakarta.servlet.http.HttpServlet;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;

@WebServlet ("/hello")
public class HelloServlet extends HttpServlet {
    
    @Override 
    protected void doGet(HttpServletRequest request, HttpServletResponse response) throws IOException {
        response.setContentType("text/html; charset=UTF-8");
        String now = LocalTime.now().format(DateTimeFormatter.ofPattern("HH:mm:ss"));

        PrintWriter out = response.getWriter();
        out.println("<!DOCTYPE html>");
        out.println("<html lang=\"ko\"><head><meta charset=\"UTF-8\"><title>Hello</title></head><body>");
        out.println("<h1>안녕하세요, 서블릿!<h1>");
        out.println("<p>서버 시각: " + now + "</p>");
        out.println("<p>요청 메서드: " + request.getMethod() + "</p>");
        out.println("<p>요청 URI: " + request.getRequestURI() + "</p>");
        out.println("</body></html>");
    }
}
```
**알아둘점**<br> 
1) `@WebServlet("/hello")` 을 클래스에 붙이면 /컨텍스트/hello 요청이 위 서블릿으로 온다.
<br>  
2) 응답을 쓰기 전에 response.setContentType("text/html; charset=UTF-8") 로 형식과 문자 인코딩을 정한다. 즉 이미 전달받은 응답 객체(HttpServletResponse)에 응답 정보를 설정한 후 클라이언트로 전송하는 것이다. 그다음 getWriter()로 HTML을 출력하게 된다. 


### 2. GreetServerlet

```java
import java.io.IOException;
import java.io.PrintWriter;

import jakarta.servlet.annotation.WebServlet;
import jakarta.servlet.http.HttpServlet;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;

@WebServlet("/greet")
public class GreetServerlet extends HttpServlet{
    
    @Override 
    protected void doGet(HttpServletRequest request, HttpServletResponse response) throws IOException {
        reply(request, response);
    }
    @Override 
    protected void doPost(HttpServletRequest request, HttpServletResponse response) throws IOException {
        request.setCharacterEncoding("UTF-8");
        reply(request, response);
    }
    private void reply(HttpServletRequest request, HttpServletResponse response) throws IOException {
        String name = request.getParameter("name");
        if (name == null || name.isBlank()) {
            name = "손님";
        }
        response.setContentType("text/html; charset=UTF-8");
        PrintWriter out = response.getWriter();
        out.println("<!DOCTYPE html>");
        out.println("<html lang=\"ko\"><head><meta charset=\"UTF-8\"><title>Hello</title></head><body>");
        out.println("<h1>" + escape(name) + "님, 반갑습니다.</h1>");
        out.println("<p>요청 메서드: " + request.getMethod() + "</p>");
        out.println("<p><a href=\"form.html\">폼으로 돌아가기</a></p>");
        out.println("</body></html>");
    }

    private static String escape(String s) {
        return s.replace("&", "&amp;").replace("<", "&lt;").replace(">", "&gt;")
                .replace("\"", "&quot;").replace("'", "&#39;");
    }

    
}
```
**알아둘점**<br> 
1) 요청 파라미터 는 URL의 ?name=값 (GET)이나 폼 본문(POST)으로 오는 이름=값 쌍이다. 서블릿은 request.getParameter("name") 으로 읽고, 없으면 null 을 받는다.<br>
2) 값이 없을 때( null 또는 빈 문자열)를 먼저 처리하고 기본값을 설정한다. 예: '손님'<br>
3) URL에 한글을 넣을 때는 퍼센트 인코딩된 값( %ED%99%8D… )으로 보낸다.<br> 

파일루트 점검 및 확인해보기
<img width="141" height="167" alt="image" src="https://github.com/user-attachments/assets/55585826-6151-44e7-a5fd-e27bc6394705" />



## 5. 폼에서 서블릿으로 — GET과 POST

HTML <form> 의 action 은 보낼 주소, method 는 GET or POST다. GET은 값을 URL에, POST는 요청 본문에 한다.<br> 
정적 파일(html,css,js)들은 src/main/webapp에 두자.<br>

### 1. form.html

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>인사말 폼</title>
</head>
<body>
    <h1>인사말 폼</h1>
    <form action="greet" method="get">
        <p>이름 (GET) <input type="text" name="name" value="강지영"></p>
        <p><button type="submit">GET으로 보내기</button></p>
    </form>
    <form action="greet" method="post">
        <p>이름 (POST) <input type="text" name="name" value="카리나"></p>
        <p><button type="submit">POST로 보내기</button></p>
    </form>
    <P><a href="./">처음으로</a></P>
</body>
</html>
```

### 2. index.html

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>첫 서블릿</title>
</head>
<body>
    <h1>2일차 - 첫 서블릿</h1>
    <ul>
        <li><a href="hello">/hello - 서버가 만든 응답</a></li>
        <li><a href="greet?name=%ED%99%8D%EA%B8%B8%EB%8F%99">/greet?name=홍길동 - 파라미터 읽기</a></li>
        <li><a href="form.html">form.html - 폼에서 서블릿으로 보내기</a></li>
    </ul>
</body>
</html>
```

**알아둘점**<br> 
1) GET 폼을 보내면 주소창에 greet?name=강지영이 보인다.<br> 
2) 서블릿은 doGet과 doPost를 따로 받는다. 처리 내용이 같으면 공통 메서드를 만들어 둘 다 호출한다.<br>
3) POST 본문의 한글은 request.setCharacterEncoding("UTF-8") 을 첫 getParameter 전에 호출해야 정확히 읽는다.<br>

   
### 3. LifeCycleServlet
   
```html
import java.io.IOException;

import jakarta.servlet.ServletException;
import jakarta.servlet.annotation.WebServlet;
import jakarta.servlet.http.HttpServlet;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;

@WebServlet("/life")
public class LifeCycleServlet extends HttpServlet{
    
    private int count = 0;

    public LifeCycleServlet() {
        System.out.println("[life] 생성자 호출");
    }

    @Override 
    public void init() throws ServletException {
        System.out.println("[life] init() 호출 - 처음 한 번");
    }

    @Override 
    protected void doGet(HttpServletRequest request, HttpServletResponse response) throws IOException {
      count ++;
      String thread = Thread.currentThread().getName();
      System.out.println("[life] doGet() 호출 #" + count + " (" + thread + ")");  
      response.setContentType("text/plain; charset=UTF-8");
      response.getWriter().println("doGet 호출 횟수: " + count);
    }

    @Override 
    public void destroy() {
        System.out.println("[life] destroy() 호출 - 서블릿 제거 직전");
    }
}
```
이 부분은 다음 글에서 설명할 예정이다.<br> 
간략하게만 설명해보자면, 서블릿 컨테이너는 서블릿 객체를 딱 하나만 만들어 계속 사용한다.<br> 
생성자 → init() 은 처음 한 번, service() (→ doGet 등)는 요청마다, destroy() 는 서블릿을 내릴 때 한 번 호출된다.<br>
위 코드는 서블릿 컨테이너 생명주기를 확인해볼 수 있는 코드이다.<br> 

```mermaid
flowchart LR
    classDef ctor fill:#1f2937,stroke:#60a5fa,stroke-width:2px,color:#f3f4f6
    classDef init fill:#134e4a,stroke:#2dd4bf,stroke-width:2px,color:#f0fdfa
    classDef service fill:#78350f,stroke:#fbbf24,stroke-width:2px,color:#fffbeb
    classDef destroy fill:#4c1d95,stroke:#c084fc,stroke-width:2px,color:#faf5ff

    A["<b>생성자</b><br/>객체 생성<br/>1번"]:::ctor
    B["<b>init()</b><br/>초기화<br/>1번"]:::init
    C["<b>service()</b><br/>→ doGet · doPost<br/>요청마다 (여러 스레드)"]:::service
    D["<b>destroy()</b><br/>정리<br/>1번 (언디플로이 · 종료)"]:::destroy

    A ==> B ==> C ==> D   
  ```

## 6 . Java, Maven, Tomcat 연동하기

모든 코드 작업이 완료되면 탐색기 하단 메이븐 부분에 프로젝트 부분을 오른쪽 클릭해서 `Run Maven Commands`를 누르고, <br>
Clean -> compile -> package를 차례로 누른다.<br> 

<img width="572" height="293" alt="image" src="https://github.com/user-attachments/assets/66a5f25d-aba5-47d7-895c-e864b2570440" />

당연하지만 코드 에러, 오타 등 컴파일 시 오류 내용들은 터미널에 표시된다. 혹시라도 문제가 발생하면 설명대로 하나씩 해결하면 된다.<br> 

모두 완벽하게 처리하고 나면 target에 `demo.war` 패키지 파일이 생성된다. (demo는 기본이고 따로 개인적으로 작명 가능하다. )<br>

이 `demo.war` 파일을 Tomcat이 설치된 경로에 가서 webapps 폴더에 복사해서 집어넣으면 끝이다.<br>

<img width="386" height="182" alt="image" src="https://github.com/user-attachments/assets/a3424003-0c51-495b-b04b-8bb5bc9fd44c" />


이후 `127.0.0.1:8080/demo/` 이렇게 열어주면 된다.<br>  

`http://127.0.0.1:8080/demo/life` 여기로 가면 새로고침해도 호출횟수만 올라가는 것을 확인할 수 있다. `@WebServlet("/life")` <br> 

<img width="293" height="134" alt="image" src="https://github.com/user-attachments/assets/5d065c65-11cc-4352-baea-c5050a82d17f" />
<br>
즉 **브라우저에서 새로고침할 때마다 서블릿 객체가 새로 만들어지는 것이 아니다. 하나의 서블릿 객체가 생성된 후 여러 HTTP 요청을 계속 처리한다.**

이것이 바로 서블릿 생명주기(Lifecycle)의 핵심!

<br>
오늘은 정말 간단하게 웹 서버 및 백엔드 기초에 대해서 알아보았다. 이제 여기서 더 복잡해질 뿐 위 기본틀은 늘 유지된다. 
