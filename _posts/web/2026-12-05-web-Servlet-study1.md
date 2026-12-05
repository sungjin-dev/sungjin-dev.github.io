---
title: "[Web]Python Flask와 Java Servlet/JSP 비교"
excerpt: "Web Server의 이해 1편 - 요청 처리 흐름에서 Spring MVC 구조까지"
categories: web
tags:
  - Python
  - Flask
  - Blueprint
  - Java
  - Servlet
  - JSP
  - Spring MVC
  - DispatcherServlet
  - render_template
  - forward
  - redirect
  - PRG
  - Jinja2
  - Controller

toc: true
toc_sticky: true
---

모든 언어에 능통하면 좋겠지만 현실에서는 특정 언어에 특화된 경우가 많다. 그래서 파이썬(Flask)과 자바(Servlet/JSP)를 짝지어 요청 처리 흐름을 비교하고, 마지막에는 Spring MVC의 구조까지 이어서 살펴본다. 내용은 기초적이지만 이 뼈대가 잡혀 있으면 프레임워크가 바뀌어도 코드가 읽힌다. 예제는 회원가입 하나로 끝까지 통일한다.

## 1. 전체 구조: 요청이 지나가는 길

두 언어의 처리 흐름을 역할 기준으로 나란히 놓으면 다음과 같다.

![Flask와 Servlet/JSP의 요청 처리 흐름 비교](/assets/images/flow-compare.svg)

단계 수는 거의 같다. 차이는 각 단계를 누가 맡느냐에 있다.

Flask에서는 WSGI 서버가 요청을 넘겨주면 라우팅부터 응답 생성까지 모두 파이썬 코드 안에서 이루어진다. Java에서는 Tomcat이 HTTP 요청을 파싱해 `HttpServletRequest`와 `HttpServletResponse` 객체를 만들고, 스레드 풀의 스레드 하나에 실어 서블릿을 호출한다.

<br>

### 먼저 알아둘 용어

- **WSGI**: 웹 서버와 파이썬 애플리케이션 사이의 표준 인터페이스다. `flask run`은 개발용 서버이므로, 운영 환경에서는 Gunicorn 같은 WSGI 서버를 앞에 둔다.
- **Servlet 컨테이너**: 서블릿의 생성, 호출, 소멸을 맡는 실행 환경이다. Tomcat이 대표적이다.
- **JSP**: 첫 요청 시 서블릿 클래스로 변환되어 컴파일된다. 즉, JSP도 결국 서블릿이다.

마지막 항목은 뒤에서 `forward()`를 이해할 때 중요하다. Servlet에서 JSP로 forward한다는 것은 한 서블릿이 다른 서블릿에 처리를 넘기는 일과 같기 때문이다.

## 2. GET과 POST: 회원가입 요청 받기

회원가입이 가장 직관적이다. 사용자가 이름과 나이를 입력해 제출하면, 서버가 이 값을 전달받는다.

<br>

### Python Flask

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

| 코드 | 역할 |
| --- | --- |
| `@app.route()` | URL과 함수 연결 |
| `methods` | 허용할 HTTP 메서드 지정 |
| `request.form` | POST 본문의 폼 데이터 수신 |
| `render_template()` | HTML 템플릿 렌더링 |

<br>

### Java Servlet

같은 기능을 Servlet으로 구현하면 다음과 같다.

```java
@WebServlet("/register")
public class RegisterServlet extends HttpServlet {

    @Override
    protected void doGet(HttpServletRequest request, HttpServletResponse response)
            throws ServletException, IOException {

        request.getRequestDispatcher("/register.jsp").forward(request, response);
    }

    @Override
    protected void doPost(HttpServletRequest request, HttpServletResponse response)
            throws ServletException, IOException {

        request.setCharacterEncoding("UTF-8");   // 파라미터를 읽기 전에 지정

        String name = request.getParameter("name");
        String age = request.getParameter("age");

        System.out.println(name + " " + age);

        response.setContentType("text/html; charset=UTF-8");
        response.getWriter().println("회원가입 완료");
    }
}
```

> Tomcat 10 이상에서는 패키지가 `javax.servlet`에서 `jakarta.servlet`으로 바뀌었다. 버전에 맞춰 import를 확인해야 한다.

각 개념이 어떻게 대응되는지는 다음 표와 같다.

| Flask | Java Servlet |
| --- | --- |
| `@app.route()` | `@WebServlet()` |
| `request.method` 분기 | `doGet()`, `doPost()` |
| `request.form["name"]` | `request.getParameter("name")` |
| `render_template()` | `RequestDispatcher.forward()` + JSP |
| `redirect()` | `response.sendRedirect()` |

물론 `render_template()`과 `forward()`가 완전히 같지는 않다. 하지만 서버가 HTML을 만들어 응답한다는 점에서 같은 자리를 차지한다. 이 차이는 4장에서 자세히 다룬다.

<br>

### 코드만 봐서는 놓치기 쉬운 차이

- **GET/POST 분기 위치가 다르다.** Flask는 함수 하나 안에서 `if`로 나눈다. Servlet은 부모 클래스 `HttpServlet.service()`가 HTTP 메서드를 확인해 `doGet()`이나 `doPost()`를 호출한다.
- **값이 없을 때의 반응이 다르다.** `request.form["name"]`은 키가 없으면 400 Bad Request를 일으킨다. `request.form.get("name")`을 쓰면 `None`을 받는다. Servlet의 `getParameter()`는 `null`을 반환한다.
- **값은 항상 문자열이다.** `age`는 두 언어 모두 문자열로 들어온다. 숫자 연산이 필요하면 `int(age)`, `Integer.parseInt(age)`로 변환해야 한다.
- **한글 인코딩을 명시하는 것이 좋다.** 요청 인코딩의 기본값은 서블릿 버전과 컨테이너에 따라 다르다. `setCharacterEncoding("UTF-8")`과 응답의 `setContentType(...charset=UTF-8)`을 명시해 두면 한글 깨짐을 막을 수 있다.
- **서블릿 인스턴스는 하나다.** 컨테이너는 서블릿 객체를 하나만 만들고 여러 스레드가 공유한다. 요청마다 달라지는 값은 인스턴스 필드가 아니라 메서드 안의 지역 변수에 두어야 한다.

## 3. 화면 만들기: Jinja2와 JSP

화면은 빈칸이 있는 양식지에 비유할 수 있다. 서버는 양식지에 요청마다 다른 값을 채워 넣고, 완성본을 브라우저에 돌려준다. 이 과정을 조금 유식한 말로 렌더링이라고 한다.

<br>

### Python Flask

```python
return render_template(
    "result.html",
    username="홍길동",
    age=30
)
```

Jinja2 템플릿에서는 `{{ }}`로 값을 꺼낸다.

```html
<h1>{{ username }}</h1>
<p>{{ age }}</p>
```

<br>

### Java JSP

Servlet에서는 값을 `request` 객체에 담아 JSP로 넘긴다.

```java
request.setAttribute("username", "홍길동");
request.setAttribute("age", 30);

request.getRequestDispatcher("/WEB-INF/views/result.jsp")
       .forward(request, response);
```

JSP에서는 EL(Expression Language)로 꺼낸다.

```html
<h1>${username}</h1>
<p>${age}</p>
```

JSP를 `/WEB-INF/` 아래에 두면 브라우저가 주소창으로 직접 접근할 수 없다. 반드시 서블릿을 거쳐야 하므로 흐름을 통제하기 좋다.

두 방식의 차이는 값을 전달하는 통로에 있다.

- **Flask**: 함수 호출 인자로 템플릿에 변수를 전달한다.
- **Java**: `request` 객체에 속성을 저장하고, JSP가 그 객체에서 꺼내 쓴다.

참고로 EL의 `${username}`은 page, request, session, application 순서로 속성을 찾는다. 같은 이름이 여러 범위에 있으면 먼저 발견된 값이 쓰인다.

<br>

### 보안 측면의 차이: 이스케이프

Flask 공식 문서에 따르면 `.html` 같은 확장자의 템플릿에서는 Jinja2 자동 이스케이프가 켜져 있다. 사용자가 입력한 `<script>`가 있어도 문자 그대로 출력된다.

반면 EL은 기본적으로 이스케이프하지 않는다. 사용자 입력을 출력할 때는 JSTL의 `<c:out>`을 쓰는 것이 좋다.

```html
<p><c:out value="${username}"/></p>
```

## 4. 화면 전달 방식: forward와 redirect

회원가입을 마친 뒤 어떤 화면을 보여줄지가 이 장의 질문이다. 서버가 응답하는 방법은 크게 두 가지다.

- **직접 응답한다.** 서버가 HTML을 만들어 곧바로 돌려준다. (`render_template()`, `forward()`)
- **안내한다.** 다른 주소로 가라고 알려주고, 브라우저가 다시 요청하게 한다. (`redirect()`, `sendRedirect()`)

은행 창구에 빗대면 이해하기 쉽다. forward는 창구 직원이 뒤에서 옆 부서로 서류를 넘기고 결과만 고객에게 전달하는 방식이다. 고객은 서류가 어디를 거쳤는지 모른다. redirect는 "이 업무는 3번 창구입니다"라고 안내하는 방식이다. 고객은 3번 창구에서 번호표를 새로 뽑아야 한다.

![forward와 redirect의 요청 흐름 비교](/assets/images/forward-redirect.svg)

<br>

### 동작 방식 비교

| 구분 | forward / render_template | redirect |
| --- | --- | --- |
| HTTP 요청 횟수 | 1회 | 2회 |
| 브라우저 URL | 유지 | 변경 |
| request 객체 | 유지 (Servlet) | 새로 생성 |
| 이동 범위 | 같은 웹 애플리케이션 내부 | 외부 URL도 가능 |
| 새로고침(F5) | 직전 요청을 그대로 반복 | 마지막 GET만 반복 |
| 주 용도 | 화면 출력 | POST 처리 후 이동 |

`render_template()`은 렌더링된 HTML 문자열을 만드는 함수이고, `forward()`는 컨테이너가 처리 권한을 다른 자원으로 넘기는 메커니즘이다. 구현은 다르지만, 브라우저 입장에서는 요청 한 번에 응답 한 번이라는 점이 같다.

<br>

### Java 코드로 확인하기

```java
// forward: 서버 내부에서 JSP로 전달 (request 공유)
request.setAttribute("name", "홍길동");
request.getRequestDispatcher("/WEB-INF/views/profile.jsp")
       .forward(request, response);
```

```java
// redirect: 브라우저에 이동 주소를 응답
response.sendRedirect(request.getContextPath() + "/home");
```

`sendRedirect("/home")`처럼 슬래시로 시작하는 경로는 컨텍스트 경로가 아니라 서버 루트를 기준으로 해석된다. 컨텍스트 경로가 붙는 배포 환경에서는 `getContextPath()`를 덧붙이는 것이 안전하다.

<br>

### 실무의 핵심: PRG 패턴

회원가입 POST를 처리한 뒤 곧바로 HTML을 돌려주면 어떻게 될까? 사용자가 F5를 누를 때 브라우저가 POST를 다시 보낼 수 있다. 같은 회원가입이 두 번 저장될 수 있다는 뜻이다.

그래서 POST 처리 후에는 Redirect로 GET 요청을 한 번 더 거치게 한다. 이를 PRG(Post-Redirect-Get) 패턴이라고 한다.

1. 사용자가 회원가입을 제출한다. `POST /register`
2. 서버가 데이터를 저장한다. (DB INSERT)
3. 서버가 Redirect를 응답한다. `302 Location: /register/success`
4. 브라우저가 `GET /register/success`를 요청한다.
5. 완료 화면이 표시된다.

완료 화면은 GET이므로 몇 번을 새로고침해도 저장이 반복되지 않는다. 조금 유식하게 말하면, 상태를 바꾸지 않는 멱등한 요청만 화면에 남기는 것이다.

```python
# Flask
@app.route("/register", methods=["GET", "POST"])
def register():
    if request.method == "POST":
        # DB 저장 처리
        return redirect(url_for("register_success"), code=303)
    return render_template("register.html")

@app.route("/register/success")
def register_success():
    return render_template("success.html")
```

```java
// Servlet: doPost() 마지막 부분
response.sendRedirect(request.getContextPath() + "/register/success");
```

<br>

### 알아둘 세부 사항

- **302와 303의 차이.** 302로 응답해도 대부분의 브라우저는 POST를 GET으로 바꿔 다시 요청한다. 다만 이 동작을 명세 수준에서 명확히 보장하는 코드는 303 See Other다. Flask는 `code=303`으로 지정할 수 있고, `sendRedirect()`는 302만 보낸다. 303이 필요하면 상태 코드와 `Location` 헤더를 직접 지정한다.
- **redirect 뒤에는 request가 사라진다.** 새 요청이기 때문이다. 완료 메시지처럼 한 번만 넘기고 싶은 값은 Flask에서는 `flash()`, Servlet에서는 세션 속성, Spring에서는 `RedirectAttributes`로 전달한다.

## 5. Spring MVC로 확장하기

Servlet의 `doGet()`, `doPost()`, `forward()`, `sendRedirect()`는 Spring MVC의 동작 원리를 이해하는 기반이 된다. Spring도 Servlet 위에서 동작하기 때문이다. 여기서는 Flask와 대응시켜 구조만 확인한다.

<br>

### Flask Blueprint와 Spring Controller

둘 다 URL 요청을 기능 단위로 묶어 관리한다는 점에서 역할이 비슷하다.

**Python Flask**

```python
# user.py
from flask import Blueprint

user_bp = Blueprint("user", __name__, url_prefix="/user")

@user_bp.route("/register", methods=["GET"])
def register():
    return "회원가입 페이지"

@user_bp.route("/login", methods=["POST"])
def login():
    return "로그인 처리"
```

```python
# app.py
from flask import Flask
from user import user_bp

app = Flask(__name__)
app.register_blueprint(user_bp)
```

**Java Spring**

```java
@Controller
@RequestMapping("/user")
public class UserController {

    @GetMapping("/register")
    public String register() {
        return "register";          // 뷰 이름
    }

    @PostMapping("/login")
    public String login() {
        return "redirect:/home";    // 기본은 302 Redirect
    }
}
```

| 구분 | Flask | Spring |
| --- | --- | --- |
| 기능별 분리 | Blueprint | Controller 클래스 |
| URL 공통 경로 | `url_prefix` | 클래스의 `@RequestMapping` |
| GET 매핑 | `methods=["GET"]` | `@GetMapping` |
| POST 매핑 | `methods=["POST"]` | `@PostMapping` |
| 요청 처리 단위 | Python 함수 | Java 메서드 |

물론 둘을 같은 개념으로 볼 수는 없다. Blueprint는 라우트를 묶어 앱에 등록하는 모듈화 도구에 가깝다. Controller는 컨테이너가 객체로 만들어 관리하는 요청 처리 컴포넌트다. 역할은 닮았지만 성격은 다르다.

<br>

### Controller의 메서드는 누가 호출하는가

Controller 안의 것도 결국 Java 클래스의 메서드다. 중요한 것은 메서드 자체가 아니라 메서드를 실행시키는 주체다.

일반적인 Java 프로그램이라면 개발자가 직접 호출한다.

```java
UserController controller = new UserController();
controller.register();
```

Spring에서는 개발자가 호출하지 않는다. `DispatcherServlet`이 요청을 받아 적절한 메서드를 찾아 실행한다. 이 방식을 Front Controller 패턴이라고 한다.

1. 모든 요청이 `DispatcherServlet` 하나로 들어온다.
2. `HandlerMapping`이 URL과 HTTP 메서드로 담당 Controller 메서드를 찾는다.
3. `HandlerAdapter`가 해당 메서드를 호출한다.
4. 메서드가 반환한 뷰 이름을 `ViewResolver`가 실제 화면 템플릿으로 연결한다.
5. 렌더링된 결과가 응답으로 나간다.

여기서 `DispatcherServlet`은 이름 그대로 하나의 Servlet이다. 1장에서 본 Tomcat이 이 서블릿을 호출한다. 즉, Spring MVC는 Servlet 위에 올라간 구조다.

이렇게 프레임워크가 흐름의 주도권을 갖고 개발자 코드를 호출하는 방식을 제어의 역전이라고 한다. 물론 Flask도 라우팅된 함수를 프레임워크가 호출하므로 이 점은 같다. 하지만 Spring은 한 걸음 더 나아가, 객체의 생성과 의존성 연결까지 컨테이너가 맡는다는 점이 다르다.

<br>

### Controller와 Service는 왜 분리할까

실무에서는 Controller에 모든 로직을 넣지 않는다.

```
Controller → Service → Repository → Database
```

- **Controller**: HTTP 요청 수신과 응답 처리
- **Service**: 회원가입, 로그인 같은 비즈니스 로직
- **Repository**: 데이터베이스 접근과 CRUD

회원가입 요청이 들어오면 Controller가 값을 받아 Service에 넘기고, Service가 Repository를 통해 DB에 저장한다. 요청을 받는 일과 규칙을 처리하는 일이 섞이지 않는다. 이걸 조금 유식한 말로 관심사의 분리라고 한다. Flask에서도 함수가 커지면 같은 방식으로 나눌 수 있다.

## 6. 정리

| 구분 | Python Flask | Java Servlet/JSP | Spring MVC |
| --- | --- | --- | --- |
| 실행 환경 | WSGI 서버 | Tomcat | Tomcat 위의 `DispatcherServlet` |
| URL 매핑 | `@app.route` | `@WebServlet` | `@GetMapping`, `@PostMapping` |
| GET/POST 처리 | 함수 내부 분기 | `doGet()`, `doPost()` | 메서드별 어노테이션 |
| 데이터 수신 | `request.form` | `getParameter()` | `@RequestParam` 등 |
| HTML 생성 | Jinja2 | JSP / EL | ViewResolver + 템플릿 |
| 화면 출력 | `render_template()` | `forward()` | 뷰 이름 반환 |
| 페이지 이동 | `redirect()` | `sendRedirect()` | `redirect:` 접두어 |

세 가지만 기억하면 된다.

1. `render_template()` / `forward()`는 서버 안에서 처리하고 결과를 한 번에 응답한다.
2. `redirect()` / `sendRedirect()`는 이동할 주소만 알려주고, 브라우저가 새 요청을 보내게 한다.
3. POST 처리 후에는 PRG 패턴으로 Redirect를 거쳐 GET으로 결과 화면을 보여주는 것이 좋다.

흐름은 결국 **HTTP 요청 → 컨트롤러 → 비즈니스 로직 → 응답**으로 요약된다.

다음 단계로는 Servlet 예제의 `doPost()` 끝에 `sendRedirect()`로 완료 페이지를 분리해 보는 것이 좋다. 그다음 같은 기능을 Spring Controller로 옮겨, `DispatcherServlet`이 메서드를 찾는 과정을 로그로 확인해 보는 것이 좋다.
