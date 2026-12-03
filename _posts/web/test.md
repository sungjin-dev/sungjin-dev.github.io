---
title: "[Web]Python Flask와 Java Servlet/JSP 비교"
excerpt: "Web Server의 이해 1편 - 웹 애플리케이션 처리 흐름 비교"
categories: web
tags:
  - Python
  - Flask
  - Java
  - Servlet
  - JSP
  - render_template
  - forward
  - redirect
  - endRedirect()
  - Jinja2
  - Controller
 
toc: true
toc_sticky: true
published : false
--- 

모든 프로그래밍 언어에 능통하면 좋겠지만 보통은 특정 언어에 특화된 경우가 있다. 
이 때 어떤 개념에 대한 이해를 돕기 위해 2개 이상의 비교를 통해 좀 더 명확하게 개념을 정리해볼 수 있지 않을까 해서 글을 남겨본다. 
아주 기초적인 내용이며 아주 친숙한 자바와 파이썬을 통해 Web Server Backend 구조에 대해 한번 살펴보자. 

# **1. 전체적인 구조 비교**

먼저 두 언어의 웹 애플리케이션 처리 흐름을 개략적으로 비교해보면 다음과 같다. 

**Python (Flask)**

브라우저 (Client) → Flask 라우팅 (@app.route) → Python 함수 (비즈니스 로직) → render_template() / redirect()

**Java (Servlet/JSP)**

브라우저 (Client) → Tomcat (Servlet Container) →Servlet (@WebServlet) ->JSP / HTML 응답


# **2. GET과 POST 요청 비교**

회원가입 페이지가 아마 가장 직관적일 것이다. 

사용자가 이름과 나이를 입력하고 제출하면 서버가 데이터를 전달받는 구조이다. 

### **Python Flask**

```python
from flask import Flask, request, render_template

app = Flask(__name__)

@app.route("/register", methods=["GET", "POST"])
def register():

    if request.method == "POST":
        name = request.form["name"]
        age = request.form["age"]

        print(name, age)

        return "회원가입 완료"

    return render_template("register.html")
```

주요 요소는 다음과 같다. 

| 코드 | 역할 |
| --- | --- |
| `@app.route()` | URL과 함수 연결 |
| `methods` | 허용할 HTTP 메서드 지정 |
| `request.form` | POST로 전달된 폼 데이터 수신 |
| `render_template()` | HTML 템플릿 렌더링 |

### **Java Servlet**

Java에서는 Servlet으로 구현해볼 수 있다. 

```java
@WebServlet("/register")
public class RegisterServlet extends HttpServlet {

    @Override
    protected void doGet(
        HttpServletRequest request,
        HttpServletResponse response
    ) throws ServletException, IOException {

        request.getRequestDispatcher(
            "/register.jsp"
        ).forward(request, response);
    }

    @Override
    protected void doPost(
        HttpServletRequest request,
        HttpServletResponse response
    ) throws ServletException, IOException {

        request.setCharacterEncoding("UTF-8");

        String name = request.getParameter("name");
        String age = request.getParameter("age");

        System.out.println(name + " " + age);

        response.getWriter().println("회원가입 완료");
    }
}
```

각각의 개념들이 어떻게 서로 연결되는지를 나타낸 표다. 

| Flask | Java Servlet |
| --- | --- |
| `@app.route()` | `@WebServlet()` |
| `request.method` | `doGet()`, `doPost()` |
| `request.form["name"]` | `request.getParameter("name")` |
| `render_template()` | `RequestDispatcher.forward()` + JSP |
| `redirect()` | `response.sendRedirect()` |

당연하게도 `render_template()`과 `forward()`가 완전히 같진 않다. 다만 HTML을 서버에서 렌더링해 반환한다는 점에서 비슷한 역할을 수행한다고 볼 수 있다. 

# **3. render_template()과 JSP의 차이**


Python Flask에서:

```python
return render_template(
    "result.html",
    username="홍길동",
    age=30
)
```

Jinja2 템플릿

```
<h1>{{ username }}</h1>
<p>{{ age }}</p>
```

Java JSP에서는:

```java
request.setAttribute("username", "홍길동");
request.setAttribute("age", 30);

request.getRequestDispatcher(
    "/result.jsp"
).forward(request, response);
```

그리고 JSP에서는:

```
<h1>${username}</h1>
<p>${age}</p>
```

즉, 데이터를 HTML에 전달하는 방식이 서로 다음과 같은 방식으로 맞물린다. 

- Flask: 함수에서 템플릿에 변수 전달
- Java: request 객체에 속성 저장 후 JSP로 전달

여기서 JSP의 `${username}`은 EL(Expression Language)이라는 표현식이다.

# **4. redirect()와 sendRedirect()**

이것도 상당히 비슷한데,

**Python**

```python
from flask import redirect, url_for

return redirect(url_for("home"))
```

**Java**

```java
response.sendRedirect("home");
```

둘 다 클라이언트에게 다른 URL로 이동하라는 응답을 보내는 방식을 나타낸다. 


여기서 중요한 차이가 있다. 

!image.png

참고로 Flask의 `redirect()`와 Java의 `sendRedirect()`는 HTTP 리다이렉션이라는 점에서 대응

# **6. 최종적으로 기억할 개념**

| 구분 | Python Flask | Java Servlet/JSP |
| --- | --- | --- |
| 웹 서버 처리 | WSGI 서버 등 | Tomcat |
| URL 매핑 | `@app.route` | `@WebServlet` |
| GET 처리 | 함수 내부 분기 | `doGet()` |
| POST 처리 | 함수 내부 분기 | `doPost()` |
| 데이터 수신 | `request.form` | `getParameter()` |
| HTML 생성 | Jinja2 | JSP / EL |
| 페이지 전달 | `render_template()` | `forward()` |
| 페이지 이동 | `redirect()` | `sendRedirect()` |

**한 가지 더 중요한 점:** 지금 배우는 Servlet/JSP는 Java 웹 개발의 전통적인 방식이고, 이후 Spring MVC를 배우면 구조가 조금 달라진다. 

Spring에서는 다음처럼 작성할 수 있어.

```java
@Controller
public class RegisterController {

    @GetMapping("/register")
    public String register() {
        return "register";
    }

    @PostMapping("/register")
    public String registerPost() {
        return "redirect:/home";
    }
}
```

Flask의 `@app.route()`와 상당히 비슷한 형태지.

결국 지금 Servlet에서 배우는 `doGet()`, `doPost()`, `forward()`, `sendRedirect()`는 나중에 Spring MVC의 동작 원리를 이해하는 기반이 돼. 특히 **HTTP 요청 → 컨트롤러 → 비즈니스 로직 → 응답**이라는 흐름을 확실히 이해하는 게 중요해

Flask의 **Blueprint와 Spring의 Controller는 역할상 유사한 부분이 있어.** 둘 다 URL 요청을 특정 기능 단위로 묶어서 관리하고, 요청을 처리하는 진입점 역할을 해.

다만 내부 구조와 역할에는 차이가 있어.

## **1. Flask Blueprint와 Spring Controller 비교**

### **Python Flask**

Blueprint를 사용하면 기능별로 라우팅을 분리할 수 있어.

```python
# user.py
from flask import Blueprint

user_bp = Blueprint("user", __name__)

@user_bp.route("/register", methods=["GET"])
def register():
    return "회원가입 페이지"

@user_bp.route("/login", methods=["POST"])
def login():
    return "로그인 처리"
```

그리고 메인 애플리케이션에 등록하지.

```python
# app.py
from flask import Flask
from user import user_bp

app = Flask(__name__)

app.register_blueprint(user_bp)
```

즉, 사용자 관련 URL과 함수를 `user.py`에 모아 관리하는 방식이야.

### **Java Spring**

Spring에서는 Controller 클래스로 비슷하게 구성해.

```java
@Controller
@RequestMapping("/user")
public class UserController {

    @GetMapping("/register")
    public String register() {
        return "register";
    }

    @PostMapping("/login")
    public String login() {
        return "loginResult";
    }
}
```

여기서는 `/user`라는 공통 경로 아래에 회원가입과 로그인 기능을 묶었어.

## **2. 구조적으로 비교하면**

| 구분 | Flask | Spring |
| --- | --- | --- |
| 기능별 분리 | Blueprint | Controller 클래스 |
| URL 공통 경로 | Blueprint의 URL prefix | `@RequestMapping` |
| GET 매핑 | `methods=["GET"]` | `@GetMapping` |
| POST 매핑 | `methods=["POST"]` | `@PostMapping` |
| 요청 처리 | Python 함수 | Java 메서드 |

## **3. 그런데 Controller 안에 있는 것도 전부 메서드 아닌가?**

맞아. Java 관점에서는 전부 클래스 내부의 메서드야.

여기서 중요한 것은 **메서드 자체와 메서드를 실행시키는 주체를 구분하는 것**이야.

일반적인 Java 프로그램이라면 다음과 같이 직접 호출하겠지.

```java
UserController controller = new UserController();

controller.register();
```

그런데 Spring에서는 개발자가 직접 메서드를 호출하지 않음(**제어의 역전**)

```java
@GetMapping("/register")
public String register() {
    return "register";
}
```

대신 Spring의 DispatcherServlet이 HTTP 요청을 받고, 내부적으로 요청 URL과 HTTP Method를 확인해서 적절한 Controller의 메서드를 찾아 실행해.

이것을 흔히 **Front Controller 패턴**이라고 해.

!image.png

## **4. 한 단계 더: Controller와 Service는 왜 분리할까?**

실무에서는 Controller에 모든 로직을 넣지 않아.

```
UserController
      │
      ▼
UserService
      │
      ▼
UserRepository
      │
      ▼
Database
```

각각의 책임이 달라.

- **Controller**: HTTP 요청 수신 및 응답 처리
- **Service**: 회원가입, 로그인 등 비즈니스 로직
- **Repository**: 데이터베이스 접근 및 CRUD

예를 들어 회원가입 요청이 들어오면 Controller가 데이터를 받고 Service에 전달하고, Service가 Repository를 통해 DB에 저장하는 구조야.

**핵심적으로 기억할 것**

Flask Blueprint는 기능별 라우팅 모듈을 구성하는 개념이고, Spring Controller는 HTTP 요청을 처리하는 클래스야.

둘 다 기능을 분리하고 관리한다는 목적은 유사하지만, Spring은 DispatcherServlet이라는 중앙 요청 처리 구조와 함께 동작한다는 점이 중요한 차이야.

지금 Servlet/JSP를 배우면서 이 구조를 이해해 두면 나중에 Spring MVC로 넘어갈 때 훨씬 수월할 거야.

!image.png

맞아. 기억하고 있는 개념이 상당히 정확해. 특히 Flask의 `render_template()`과 `redirect()`를 구분했던 기준을 Java의 `forward()`와 `sendRedirect()`에 연결하면 돼.

다만 한 가지를 정확히 구분해야 해.

**화면을 새로 렌더링하는 것과 브라우저가 새로운 HTTP 요청을 보내는 것은 서로 다른 개념**이야.

## **1. Flask의 render_template() vs redirect()**

### **① render_template() : 현재 요청에 대한 HTML 응답 생성**

```
@app.route("/profile")def profile():    return render_template(        "profile.html",        username="홍길동"    )
```

동작 과정은 다음과 같아.

브라우저: `/profile` 요청

Flask: `render_template()`

Jinja2가 HTML에 데이터 삽입

HTML 응답 반환 → 브라우저 렌더링

네가 말한 것처럼 HTML 골격에 데이터를 채워서 화면을 만드는 느낌이 맞아.

중요한 특징:

- 현재 요청에 대한 응답을 반환한다.
- 새로운 HTTP 요청을 발생시키지 않는다.
- 브라우저는 응답받은 HTML을 렌더링한다.
- URL은 일반적으로 기존 요청 URL 그대로 유지된다.

### **② redirect() : 다른 URL로 이동하도록 지시**

```
@app.route("/login", methods=["POST"])def login():    return redirect("/home")
```

동작 과정은 달라.

브라우저: POST `/login`

Flask: redirect("/home")

HTTP 302 응답 + Location: /home

브라우저가 새로운 요청 전송

GET `/home` → 새로운 HTML 응답

중요한 특징:

- 서버가 브라우저에 이동할 주소를 알려준다.
- 브라우저가 새로운 HTTP 요청을 보낸다.
- URL이 변경된다.
- 일반적인 POST 후 Redirect는 PRG(Post-Redirect-Get) 패턴에 활용된다.

## **2. 그렇다면 Java에서는 어떻게 대응할까?**

바로 이 부분이 핵심이야.

| 구분 | Flask | Java Servlet |
| --- | --- | --- |
| 서버 내부에서 HTML 처리 | `render_template()` | `forward()` |
| 다른 주소로 이동 | `redirect()` | `sendRedirect()` |
| 새로운 HTTP 요청 | 발생하지 않음 | 발생함 (Redirect) |
| 기존 request 유지 | 해당 요청에서 사용 | Forward 시 유지 |
| 브라우저 URL 변경 | 일반적으로 없음 | Forward는 없음 |

Java 코드를 보면 더 명확해.

**Forward**

```
request.setAttribute("name", "홍길동");

request.getRequestDispatcher("/profile.jsp")
       .forward(request, response);
```

Servlet에서 JSP로 서버 내부에서 전달해.

브라우저는 `/profile`을 요청했지만, 서버 내부에서 `profile.jsp`를 실행해서 응답하는 거야.

**Redirect**

```
response.sendRedirect("/home");
```

브라우저에 다른 주소로 이동하라는 응답을 보내.

브라우저가 `/home`으로 새로운 요청을 보내기 때문에 기존 request 객체는 공유되지 않아.

## **3. 한 가지 주의할 점: 새로고침과 새로운 요청**

네가 기억하는 '새로고침'이라는 표현도 중요해.

실제로는 다음처럼 이해하면 정확해.

| 상황 | 브라우저 동작 |
| --- | --- |
| render_template | 서버 응답 HTML을 화면에 렌더링 |
| Flask redirect | 새로운 URL로 요청 |
| Java forward | 서버 내부에서 다른 리소스로 전달 |
| Java sendRedirect | 새로운 URL로 요청 |
| 브라우저 새로고침(F5) | 현재 페이지를 다시 요청하거나 캐시를 활용 |

특히 `render_template()`도 최초 페이지를 표시할 때는 당연히 브라우저가 화면을 다시 그려. 다만 서버 측에서 별도의 리다이렉션 요청을 발생시키지는 않는다는 뜻이야.

## **4. 실무에서 중요한 PRG 패턴**

이 개념이 실제로 가장 많이 활용되는 사례야.

예를 들어 회원가입을 한다고 생각해 보자.

## **POST → Redirect → GET**

1. **사용자가 회원가입 제출**
    
    `POST /register`
    
2. **서버에서 데이터 저장**
    
    DB INSERT 처리
    
3. **Redirect 응답**
    
    `302 Location: /register/success`
    
4. **브라우저가 GET 요청**
    
    `GET /register/success`
    
5. **완료 페이지 표시**
    
    회원가입 완료 HTML 반환
    

이렇게 하면 사용자가 완료 페이지에서 F5를 눌러도 일반적으로 회원가입 POST가 재전송되지 않아.

반대로 POST 처리 후 바로 HTML을 반환하면 새로고침 시 브라우저가 POST 요청을 재전송할 수 있어.

**최종적으로 세 가지만 기억하면 돼.**

1. `render_template()` / `forward()` : 서버 내부에서 처리하고 결과를 응답한다.
2. `redirect()` / `sendRedirect()` : 브라우저에 다른 주소를 알려주고 새로운 요청을 발생시킨다.
3. PRG 패턴 : POST 처리 후 Redirect를 거쳐 GET으로 결과 페이지를 보여준다.

네가 Flask에서 배웠던 개념을 Java Servlet에 그대로 연결할 수 있는 부분이야. 특히 Spring MVC에서도 이 원리는 그대로 이어져.
