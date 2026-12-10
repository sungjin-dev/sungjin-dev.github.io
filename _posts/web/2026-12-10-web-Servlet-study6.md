---
title: "[Web]JSP, 편리하게 동적 웹 페이지를 만드는 기술"
excerpt: "단 JSP에서 기본 패키지의 클래스를 사용하지 말 것!"
categories: web
tags:
  - JDK
  - Tomcat
  - JSP
  - Java
  - Servlet
  - include
  - 서블릿 컨테이너
  - 서블릿 객체
  - WebServlet
  - forward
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

## 1. 들어가기 전

 이번에는 JSP 기초적인 개념을 익혀보겠다. 다음 포스트에서 코드로 직접 실습을 해보려 한다. 
 
 사실 금일 처음으로 접했는데 JSP가 기본 클래스와 연동되지 않는다는 점을 몰라서 한참을 고생했다. 
 
 오탈자를 찾느라 눈이 뻐근할 정도였는데, 본인처럼 JSP에서 패키지가 선언되지 않은 기본 패키지(default package)의 클래스를 사용하지 않길 권한다. 
 
 아니 사실상 제약조건이라고 봐도 무방하다.

 
이유를 자세히 살펴보면, 크게 **컴파일 단계의 문제**와 **서블릿 컨테이너의 동작 방식** 이 두 가지에서 기인한다.


### 1. 핵심 원인: JSP는 서블릿 클래스로 변환된다

`JSP 파일`은 실행 시점에 컨테이너(Tomcat의 Jasper 등)가 `자바 서블릿 소스`(products_jsp.java)로 변환한 뒤 컴파일한다. 
이 변환된 서블릿 클래스는 늘 **명명된 패키지**다. (Not default!)

여기서 핵심은 **JSP도 결국 Java 코드로 변환되어 컴파일된다는 사실**이다. 따라서 자바 규칙을 따른다. 


### 2. 자바 언어 규칙: 기본 패키지의 클래스는 import할 수 없다

**이름이 있는 패키지에 속한 클래스는 기본 패키지(unnamed package)의 클래스를 import하거나 참조할 수 없다.**

기본 패키지의 클래스는 같은 기본 패키지의 클래스에서만 접근할 수 있다. 

import Product; 같은 구문은 컴파일 오류가 난다. 오늘 지겹도록 오류창을 들여다봤다. JSP파일 내 15행, 5행 해당 기본클래스에 접근하려는 시도에서 계속 오류가 발생했다.

**마주친 오류 문구**
```
The import Product cannot be resolved
Product cannot be resolved to a type
```

그래서 경로문제라는 점은 자각하고 있었는데, 순수하게 경로만 계속 바꾸니 해결이 안 됐다. 소속을 바꿔야하는데 말이다. 

JSP는 `이름 있는 패키지(org.apache.jsp)`의 서블릿으로 변환되므로, 기본 패키지의 클래스를 사용할 방법이 없다는 점 꼭 명심하자!


컴파일 오류 외에도 기본 패키지를 쓰면 이름이 충돌하기 쉽고, 패키지가 없으면 클래스를 기능별로 구조화하기 어렵다. 

물론 Maven으로 새 프로젝트를 생성해서 사용해도 상관없긴 하지만 그래도 이번 사건을 계기로 패키지 작업을 꼭 하기로 마음 먹었다. 

이제 본격적으로 기초 학습을 해보자!


## 2. JSP란?

`JSP` (Jakarta Server Pages)는 HTML 문서 안에 자바 코드를 직접 넣어 심플하게 동적인 화면을 만드는 기술이다. JSP
파일은 실행 전에 서블릿으로 바뀐다. 그 단계와 과정은 다음과 같다. 

```mermaid
flowchart LR
    classDef jsp fill:#e8f4f4,stroke:#0d7377,stroke-width:2px,color:#0d7377;
    classDef java fill:#fbe8dc,stroke:#b85d28,stroke-width:2px,color:#b85d28;
    classDef clazz fill:#e8eff7,stroke:#3b5b7c,stroke-width:2px,color:#2c445e;
    classDef servlet fill:#e6ebf0,stroke:#2d3a4b,stroke-width:2px,color:#2d3a4b;
    classDef response fill:#f2f4f7,stroke:#4a5568,stroke-width:2px,color:#2d3748;

    A["<b>hello.jsp</b><br/><span style='font-size:12px'>HTML + JSP 문법</span>"]:::jsp
    B["<b>hello_jsp.java</b><br/><span style='font-size:12px'>서블릿 소스<br/>(work 폴더)</span>"]:::java
    C["<b>hello_jsp.class</b><br/><span style='font-size:12px'>컴파일된 클래스</span>"]:::clazz
    D["<b>서블릿 객체</b><br/><span style='font-size:12px'>_jspService()<br/>요청마다 실행</span>"]:::servlet
    E["<b>응답</b><br/><span style='font-size:12px'>HTML</span>"]:::response

    A -->|"<b>번역 (Jasper)</b>"| B
    B -->|"<b>컴파일</b>"| C
    C -->|"<b>로드 · init</b>"| D
    D -->|"<b>out.write</b>"| E

    linkStyle default stroke:#b85d28,stroke-width:2.5px
```

## 3. JSP가 편리한 이유

서블릿에서 HTML을 만들면 따옴표와 이스케이프가 섞여 읽기가 어렵다. 꼴보기 싫을 정도다. 

심지어 실수할 확률도 높고 가시성 직관성 모두 최악이다. 

**예시**
```java
out.println("<!DOCTYPE html><html lang=\"ko\"><head><meta charset=\"UTF-8\"><title>로그인</title></head><body
>");
out.println("<h1>로그인</h1><p class=\"msg\">" + Html.escape(msg) + "</p>");
out.println("<form action=\"login\" method=\"post\">");
out.println("<input type=\"hidden\" name=\"redirect\" value=\"" + Html.escape(redirect) + "\">");
//...
```

JSP의 HTML 부분은 변환된 서블릿에서 `out.write("…")` 가 되고, `<%= value %>` 는 `out.print(value)` 가 된다. 

이렇듯 JSP를 처리하는 Tomcat 구성 요소를 `Jasper`라고 한다. 


## 4. JSP 처리 과정과 생명주기

JSP는 **첫 요청** 에서 자바 소스로 번역되고 컴파일되어 **서블릿 클래스**가 된다. 이후 요청은 만들어 둔 서블릿의
`_jspService()` 를 바로 실행한다. JSP 파일이 바뀌면 다음 요청에서 다시 번역한다. 

생명주기는 서블릿과 거 똑같다. 

`jspInit()` → `_jspService()` (요청마다)  → `jspDestroy()`

JSP 문법 오류는 배포할 때가 아니라 그 **JSP를 처음 요청할 때 드러난다**

잘 실행되다가도 JSP를 딱 요청할 때 그 때 오류가 터진다. 따라서 검증이 필요하다면 URL로 직접 확인해봐야한다. 


## 5. 스크립트 요소

JSP 내 자바코드를 쓰는 방법에는 크게 `선언 <%! %>`, `스크립트릿 <% %>`, `표현식 <%= %>`이 있다.

**선언**은 변환된 서블릿 클래스의 **필드 · 메서드**가 된다. 
JSP도 하나의 객체를 모두 공유하기 때문에 '서블릿 필드'와 같은 동시성 문제가 발생할 수 있다.(이전 포스팅 참조) 

**스크립트릿**은 `_jspService` **메서드 안의 코드**가 되고, 변수는 `지역 변수`이다.

**표현식**의 값은 **세미콜론을 붙이지 않는다**( <%= a + b %> ). 값을 HTML 이스케이프할 필요가 없다. 그대로 출력되니 말이다. 

```jsp
<%@ page contentType="text/html; charset=UTF-8" pageEncoding="UTF-8" %>
<%!
private int visitCount = 0;
private String echo(String s) {
return s + "-" + s;
}
%>
<%
visitCount++;
int localCount = 0;
localCount++;
%>
<!DOCTYPE html>
<html lang="ko">
<head><meta charset="UTF-8"><title>스크립트 요소</title></head>
<body>
<%-- JSP 주석: 응답에 나가지 않는다 --%>
<!-- HTML 주석: 응답에 그대로 나간다 -->
<p>선언부 필드 visitCount = <%= visitCount %></p>
<p>스크립트릿 지역 변수 localCount = <%= localCount %></p>
<p>선언부 메서드 echo("톡") = <%= echo("톡") %></p>
</body>
</html>
```
`<%!` 이게 선언부다.  그냥 `<%`이건 지역변수 느낌으로 보면 된다. 

**visitCount**는 요청할 때마다 늘어나고 **localCount**는 **항상 1**이다. 선언부 필드는 다른 사람(클라이언트) 요청에도 증가한다.

## 6. 지시어

지시어 `<%@ … %>` 는 JSP를 서블릿으로 번역하는 방법이다. 

`page` (페이지 설정) · `include` (파일 합치기) · `taglib` (태그 라이브러리) 세 가지다. 

| 속성 | 의미 | 예 |
| :--- | :--- | :--- |
| contentType | 응답 형식과 인코딩 | text/html; charset=UTF-8 |
| pageEncoding | JSP 파일 자체의 인코딩 | UTF-8 |
| import | 자바 클래스 import (쉼표로 여러 개) | java.util.List, com.web100.day10.Product |
| errorPage | 예외가 나면 보낼 JSP | /WEB-INF/views/calcError.jsp |
| isErrorPage | 오류 페이지임을 표시 → exception 객체 사용 | true |
| session | 세션 사용 여부 (기본 true) | false |


에러 부분은 다음 포스팅에서 다뤄볼 예정이다. 

일단 `contentType`(응답 담당)과 `pageEncoding`(파일 담당) 둘 다 **UTF-8** 설정을 해주는 것 잊지말자.  

```jsp
<%@ page contentType="text/html; charset=UTF-8" pageEncoding="UTF-8" ... %>
```

## 7. 내장 객체

**내장 객체**는 변환된 서블릿의 _jspService가 미리 만들어 둔 것으로, JSP 안에서 **선언 없이 바로** 쓸 수 있는 변수다. 

 | 이름 | 자료형 | 용도 |
| :--- | :--- | :--- |
| request | HttpServletRequest | 파라미터 · 속성 · 요청 정보 |
| response | HttpServletResponse | 응답 헤더 · 상태 (JSP에서는 드물게 사용) |
| session | HttpSession | 세션 속성 (session="false"면 없음) |
| application | ServletContext | 앱 전체 속성 · 설정 |
| out | JspWriter | 본문 출력 (표현식이 사용) |
| pageContext | PageContext | page 스코프 속성 · 네 스코프 차례 검색 |
| config | ServletConfig | 서블릿 설정 (JSP는 이름 jsp) |
| page | Object (= this) | 변환된 서블릿 자신 |
| exception | Throwable | isErrorPage="true"일 때만 |


## 8. include — 지시어와 액션 태그

공통 머리말 · 꼬리말을 넣는 방법으로

include는 번역할 때 파일 내용을 합치고(정적),
<jsp:include>는 실행할 때 다른 JSP를 호출해 결과를 끼워 넣는다(동적).


<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 920 230" width="100%" height="auto">
  <defs>
    <style>
      .title {
        font-family: 'Pretendard', 'Noto Sans KR', 'Malgun Gothic', sans-serif;
        font-size: 18px;
        font-weight: 700;
      }
      .body-text {
        font-family: 'Pretendard', 'Noto Sans KR', 'Malgun Gothic', sans-serif;
        font-size: 14px;
        fill: #2c3e50;
      }
      .code-highlight {
        font-family: 'D2Coding', 'Fira Code', monospace;
        font-size: 15px;
      }
    </style>
  </defs>

  
  <rect x="20" y="15" width="425" height="200" rx="14" ry="14" fill="#F0F4F8" stroke="#2B6CB0" stroke-width="2" />
  <text x="42" y="50" class="title" fill="#1A365D">
    정적 include <tspan class="code-highlight">&lt;%@ include file="..." %&gt;</tspan>
  </text>
  <line x1="42" y1="64" x2="423" y2="64" stroke="#CBD5E0" stroke-width="1" />
  
  <text x="42" y="92" class="body-text">• 번역(컴파일) 시점에 소스 코드를 그대로 병합</text>
  <text x="42" y="120" class="body-text">• 하나의 서블릿으로 변환 → 지역 변수 공유 가능</text>
  <text x="42" y="148" class="body-text">• 공통 레이아웃·조각 파일(.jspf) 삽입에 적합</text>
  <text x="42" y="176" class="body-text">• 값 전달: 선언된 변수를 별도 처리 없이 직접 사용</text>

  
  <rect x="475" y="15" width="425" height="200" rx="14" ry="14" fill="#F0FDF4" stroke="#15803D" stroke-width="2" />
  <text x="497" y="50" class="title" fill="#14532D">
    동적 include <tspan class="code-highlight">&lt;jsp:include page="..." /&gt;</tspan>
  </text>
  <line x1="497" y1="64" x2="878" y2="64" stroke="#BBF7D0" stroke-width="1" />

  <text x="497" y="92" class="body-text">• 실행(런타임) 시점에 대상 JSP의 실행 결과를 포함</text>
  <text x="497" y="120" class="body-text">• 별도의 서블릿으로 동작 → 지역 변수 공유 불가</text>
  <text x="497" y="148" class="body-text">• RequestDispatcher.include()와 동일한 동작 방식</text>
  <text x="497" y="176" class="body-text">• 값 전달: <tspan class="code-highlight" fill="#15803D">&lt;jsp:param&gt;</tspan> 태그 또는 request 속성 활용</text>
</svg>

**정적 include**는 두 파일이 하나의 서블릿이 된다. 고로 머리말(예 : header.jspf)에서 만든 변수를 본문에서 그대로 쓸 수 있다.
조각 파일은 주로 `.jspf` 확장자를 쓴다.

**동적 include**는 다른 서블릿을 호출하므로 변수를 공유하지 않고, 값은 `<jsp:param>`를 통해 요청 파라미터를 넘긴다.

### 정적 include와 동적 include — include.jsp

머리말(header.jspf)은 include 지시어로, 꼬리말(footer.jsp)은  `jsp:include 액션`으로 넣어봤다. 

머리말 변수 siteName을 본문에서 써보자.  

1) **include.jsp**

```jsp
<%@ page contentType="text/html; charset=UTF-8" pageEncoding="UTF-8" %>
<!DOCTYPE html>
<html lang="ko">
<head><meta charset="UTF-8"><title>include 비교</title></head>
<body>
<%@ include file="/WEB-INF/common/header.jspf" %>
<main>
<h1>include 비교</h1>
<p>머리말에서 선언한 변수를 본문에서 사용: siteName = <%= siteName %></p>
</main>
<jsp:include page="/WEB-INF/common/footer.jsp">
<jsp:param name="year" value="2026" />
</jsp:include>
</body>
</html>
```

머리말, 꼬리말 경로는 다음과 같다. `webapp/WEB-INF/common/header.jspf`

2) **header.jspf**
   
```jsp
<%@ page pageEncoding="UTF-8" %>
<%
String siteName = "SUNGJIN SHOPPING";
%>
<header><b><%= siteName %></b> | <a href="<%= request.getContextPath() %>/products">상품</a></header>
```

`<%@ include file="/WEB-INF/common/header.jspf" %>` 이렇게 import하듯이 넣어주면 **jspf**에서 선언된 변수를 본문에서도 사용가능하다. 


3) **footer.jsp**
   
```jsp
<%@ page contentType="text/html; charset=UTF-8" pageEncoding="UTF-8" %>
<hr>
<footer>© <%= request.getParameter("year") %> 동적 include로 넣은 꼬리말</footer>
```
`<jsp:param name="year" value="2026" />` 여기 **value**값을 동적으로 받아오는 거다. 

context-param을 이미 공부했다면 이해하기 쉬울 것이다. 


<img width="559" height="313" alt="image" src="https://github.com/user-attachments/assets/5be12de4-61dc-4166-abdb-bad5d981a80f" />


직접 실행해보면 다음과 같은 결과창이 나온다. 

머리말 변수를 브라우저 창 본문에 바로 사용할 수 있으며(정적), **jsp:include** 방식은 동적으로 값을 할당받아 구현된다. 



