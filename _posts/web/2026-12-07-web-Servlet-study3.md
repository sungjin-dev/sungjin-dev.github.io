---
title: "[Web]서블릿 컨테이너"
excerpt: "서블릿의 동시성(Concurrency)"
categories: web
tags:
  - JDK
  - Tomcat
  - 동시성
  - Java
  - Servlet
  - 싱글톤
  - 서블릿 컨테이너
  - 서블릿 객체
  - WebServlet
  - 로드 밸런싱
  - load-on-startup
toc: true
toc_sticky: true
---

## 1. 서블릿 컨테이너 구조 

`서블릿의 동시성(Concurrency)`을 이해하려면 **프로세스**, **스레드**, **서블릿 객체**의 관계를 분리해서 다뤄야한다. 

우선 `서블릿 컨테이너(Apache Tomcat)`는 기본적으로 클래스(설계도)당 하나의 인스턴스(서블릿 객체)만 생성하고 관리한다. 

그리고 **스레드**는 서블릿 객체마다 할당되는 것이 아니라, **클라이언트의 요청을 처리하기 위해 할당**된다. 그리고 **여러 스레드가 동일한 서블릿 객체를 동시에 사용**한다.


예시로 클라이언트 3명이 동시에 /hello에 요청했다고 가정해보면,

```java
@WebServlet("/hello")
public class HelloServlet extends HttpServlet {

    @Override
    protected void doGet(
        HttpServletRequest request,
        HttpServletResponse response
    ) {
        System.out.println("Hello 요청 처리");
    }
}
```


```mermaid
flowchart TB
    subgraph JVM["Tomcat 프로세스 (JVM)<br/>서블릿 컨테이너 및 스레드 풀 관리"]
        direction TB

        subgraph TP["스레드 풀"]
            direction LR
            T1["Thread 1<br/>요청 A"]
            T2["Thread 2<br/>요청 B"]
            T3["Thread 3<br/>요청 C"]
            T1 ~~~ T2 ~~~ T3
        end

        S1["HelloServlet 객체 1개<br/>동일한 객체를 세 스레드가 함께 사용"]

        TP --> S1
    end

    style JVM fill:#eef3fc,stroke:#cbd5e1,stroke-width:1.5px,color:#0f172a
    style TP fill:#f8fafc,stroke:#cbd5e1,stroke-width:1.5px,color:#0f172a
    style T1 fill:#e8f8ef,stroke:#bbf7d0,stroke-width:1px,color:#0f172a
    style T2 fill:#e8f8ef,stroke:#bbf7d0,stroke-width:1px,color:#0f172a
    style T3 fill:#e8f8ef,stroke:#bbf7d0,stroke-width:1px,color:#0f172a
    style S1 fill:#fdf2e2,stroke:#fde68a,stroke-width:1px,color:#0f172a
```

즉, **서블릿 객체는 요청마다 새로 생성되지 않는다.**

서블릿 객체는 일반적으로 최초 요청 시 생성된 이후 **재사용**되며, 

HTTP 요청에 따라 여러 스레드가 동일한 서블릿 객체의 service(), doGet(), doPost() 메서드를 동시에 호출할 수 있다.

정리하면 서블릿 컨테이너는 서블릿 인스턴스를 `싱글톤`으로 하나만 생성해 두고, 여러 HTTP 요청이 들어오면 스레드 풀에서 스레드를 꺼내 동시에 실행하는 **멀티스레드 방식으로 동시성을 처리**한다. 
(개발자가 직접 생성자를 통제해서 만든 싱글톤 객체와는 다른데, 이후 글에서 자세히 다룰 예정이다.) 

물론 요청이 동시에 쇄도할 수도 있는데, Tomcat의 `server.xml`을 보면 다음과 같은 설정을 할 수 있다. 

```xml
<Connector
    port="8080"
    protocol="HTTP/1.1"
    maxThreads="200"
    acceptCount="100"
/>
```

예를 들어 `maxThreads="200"`이면 해당 커넥터의 요청 처리 스레드 수를 최대 200개로 제한할 수 있다. 

`acceptCount="100"`은 연결 수용 한도를 초과했을 때 대기할 연결의 백로그 크기다. 

이렇게 제한하는 이유는 스레드를 무한정 늘릴 수는 없기 때문이다. **스레드를 늘리는데에는 기회비용이 존재**한다. 
스레드도 운영체제의 자원을 사용하기 때문이다. 

- 메모리 사용량 증가
- 스레드 간 문맥 교환(Context Switching) 비용 증가
- CPU 자원 경쟁
- DB 커넥션 풀 고갈
- 응답 지연 증가


그래서 **대형 서비스**는 일반적으로 서버 한 대에 모든 요청을 집중시키지 않는다. 

대표적인 방법이 `로드 밸런싱(Load Balancing)`이다. 

```mermaid
flowchart TB
    Clients["수많은 클라이언트<br/>동시에 접속하는 사용자"]
    LB["Load Balancer<br/>요청을 여러 서버로 분산"]

    subgraph Servers["다중 서버 분산 처리 구조"]
        direction LR

        subgraph ServerA["서버 A"]
            direction TB
            A1["Tomcat"]
            A2["Thread Pool"]
            A3["Servlet"]
            A1 --> A2 --> A3
        end

        subgraph ServerB["서버 B"]
            direction TB
            B1["Tomcat"]
            B2["Thread Pool"]
            B3["Servlet"]
            B1 --> B2 --> B3
        end

        subgraph ServerC["서버 C"]
            direction TB
            C1["Tomcat"]
            C2["Thread Pool"]
            C3["Servlet"]
            C1 --> C2 --> C3
        end
    end

    Clients --> LB
    LB --> ServerA
    LB --> ServerB
    LB --> ServerC

    style Clients fill:#eef3fc,stroke:#cbd5e1,stroke-width:1.5px,color:#0f172a
    style LB fill:#f3eefc,stroke:#d8b4fe,stroke-width:1.5px,color:#0f172a
    style Servers fill:#f8fafc,stroke:#cbd5e1,stroke-width:1.5px,color:#0f172a
    style ServerA fill:#ffffff,stroke:#cbd5e1,stroke-width:1.5px,color:#0f172a
    style ServerB fill:#ffffff,stroke:#cbd5e1,stroke-width:1.5px,color:#0f172a
    style ServerC fill:#ffffff,stroke:#cbd5e1,stroke-width:1.5px,color:#0f172a
    style A1 fill:#f1f5f9,stroke:#94a3b8,stroke-width:1px,color:#0f172a
    style A2 fill:#f1f5f9,stroke:#94a3b8,stroke-width:1px,color:#0f172a
    style A3 fill:#f1f5f9,stroke:#94a3b8,stroke-width:1px,color:#0f172a
    style B1 fill:#f1f5f9,stroke:#94a3b8,stroke-width:1px,color:#0f172a
    style B2 fill:#f1f5f9,stroke:#94a3b8,stroke-width:1px,color:#0f172a
    style B3 fill:#f1f5f9,stroke:#94a3b8,stroke-width:1px,color:#0f172a
    style C1 fill:#f1f5f9,stroke:#94a3b8,stroke-width:1px,color:#0f172a
    style C2 fill:#f1f5f9,stroke:#94a3b8,stroke-width:1px,color:#0f172a
    style C3 fill:#f1f5f9,stroke:#94a3b8,stroke-width:1px,color:#0f172a
```

- 서버 A: 200개 스레드
- 서버 B: 200개 스레드
- 서버 C: 200개 스레드
- 
각 서버가 독립적으로 요청을 처리하고 로드 밸런서가 요청을 분산시킨다. 

이렇게 하면 단일 서버가 감당해야 하는 부하를 줄일 수 있다. 일종의 `수평 확장(Scale-out)`이다. 

`Spring WebFlux`나 `Node.js` 같은 기술을 접하면, 적은 수의 스레드로 많은 연결을 처리하는 `비동기·논블로킹 방식`도 가능하다. 


## 서블릿 동시성 문제 발생 이유(메모리 구조 차이)

다시 본론으로 돌아와서 

요청마다 달라지는 상태(사용자 이름, 아이디, 주문 금액, 검색어 등)를 서블릿의 인스턴스 변수 에 저장하면, 

여러 스레드가 같은 메모리 공간을 동시에 읽고 쓰면서 값이 덮어씌워지게 된다. 


- **인스턴스 변수 (서블릿 필드):** JVM 힙 영역에 서블릿 객체와 함께 단 하나만 존재. 즉, 요청 스레드 A와 스레드 B가 **공유**하는 자원
- 
- **지역 변수 및 매개변수 (`request`, `response` 등):** 각 스레드의 스택 프레임마다 독립적으로 생성. 스레드 A의 지역 변수는 스레드 B와 **분리**.


### 1. 잘못된 예시: 인스턴스 변수에 요청 데이터 저장

```java
@WebServlet("/greet")
public class UnsafeGreetServlet extends HttpServlet{
    // 모든 요청 스레드가 이 필드를 공유함
    private String userName;

    @Override
    protected void doGet(HttpServletRequest req, HttpServletResponse resp) throws IOException{
        // 1. 스레드 A가 userName = "카리나"를 대입
        this.userName = req.getParameter("name");

        // 2. 그 사이 스레드 B가 들어와 userName = "장원영"으로 덮어씀
        try {
            Thread.sleep(100); // 
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        }

        // 3. 스레드 A가 응답을 작성할 때 "카리나" 대신 "장원영"이 출력될 수 있음
        resp.setContentType("text/plain; charset=UTF-8");
        resp.getWriter().write("안녕하세요, " + this.userName + "님!");
    }
}
```

#### 동시 요청 시나리오

1. `10:00:00.000` — 사용자 A(`?name=카리나`) 요청 도착 → 스레드 A가 `this.userName = "카리나"` 저장 후 100ms 대기 진입.
2. `10:00:00.010` — 사용자 B(`?name=장원영`) 요청 도착 → 스레드 B가 `this.userName = "장원영"`으로 덮어씀.
3. `10:00:00.100` — 스레드 A가 깨어나 `this.userName`을 읽음 → "안녕하세요, 장원영님!"이 사용자 A에게 출력될 수 있음. 


### 2. 올바른 예시: 지역 변수와 요청/세션 스코프 활용

요청마다 달라지는 값은 **메서드 내부 지역 변수**로만 다루거나, 
유지 범위가 필요하면 `HttpServletRequest` 속성  또는 `HttpSession`을 사용한다. 

```java
@WebServlet("/greet")
public class SafeGreetServlet extends HttpServlet{

    @Override
    protected void doGet(HttpServletRequest req, HttpServletResponse resp) throws IOException{
        // 안전: 각 스레드의 호출 스택에 독립적으로 할당됨
        String userName = req.getParameter("name");

        try {
            Thread.sleep(100);
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        }

        resp.setContentType("text/plain; charset=UTF-8");
        resp.getWriter().write("안녕하세요, " + userName + "님!");
    }
}
```

## 3. 서블릿 필드에 무엇을 두고, 무엇을 두면 안 될까?

| **구분** | **저장 위치** | **서블릿 인스턴스 변수 사용 가능 여부** |
| --- | --- | --- |
| **요청 파라미터/본문 값** (`name`, `amount` 등) | 지역 변수 또는 `request` | **금지** — 요청마다 값이 달라짐 |
| **로그인 사용자 세션 정보** | `HttpSession` (또는 보안 컨텍스트) | **금지** — 사용자·세션마다 다름 |
| **불변 설정값/상수** (`final`, 읽기 전용 설정) | `final` 필드 또는 `ServletContext` | **가능** — 초기화 이후 값이 바뀌지 않음 |


## 4. 서블릿 객체 생성 시점에 따른 차이

서블릿을 첫 요청 때 만드는 방식과 배포할 때 만드는 방식(load-on-startup)은 각각 어떤 장단점이 있을까.

### 1. 첫 요청 시 생성 (기본 방식)
   
서블릿 컨테이너가 서블릿 객체를 미리 만들지 않고, 해당 서블릿에 대한 첫 요청이 들어왔을 때 생성하고 초기화하는 방식

1. 클라이언트가 첫 요청을 보냄
2. Tomcat이 서블릿 객체 생성
3. init() 실행
4. service() 실행 → doGet() 또는 doPost() 실행
5. 응답 반환
   
**장점**
- 실제 요청이 들어올 때 객체를 생성하므로 초기 자원 낭비를 줄일 수 있음.
- 사용되지 않는 서블릿이라면 불필요한 초기화 방지.
- 애플리케이션 배포 및 서버 시작 시 초기화 부담이 상대적으로 적음.
  
**단점**
- 첫 요청에서 객체 생성과 초기화가 발생하므로 응답이 상대적으로 늦어질 수 있음.
- 초기화 작업이 무거운 서블릿이라면 첫 사용자에게 지연이 집중됨.
  
### 2. 배포 시 미리 생성 (load-on-startup)
   
서블릿 컨테이너가 애플리케이션을 시작하는 과정에서 서블릿 객체를 미리 생성하고 init()까지 실행하는 방식

```java
@WebServlet(
    urlPatterns = "/test",
    loadOnStartup = 1
)
public class TestServlet extends HttpServlet {

    @Override
    public void init() throws ServletException {
        System.out.println("서블릿 사전 초기화");
    }
}
```

loadOnStartup 값이 0 이상이면 서버 시작 시 초기화 대상이 된다. 

**장점**
- 첫 요청이 들어오기 전에 객체 생성과 초기화가 완료됨.
- 첫 번째 사용자도 초기화 과정에서 발생하는 지연을 겪지 않음.
- 초기화 과정에서 발생하는 오류를 서버 시작 단계에서 발견할 수 있음.
- 
**단점**
- 실제 요청이 없더라도 객체 생성 및 초기화에 자원을 사용함.
- 서블릿이 많거나 초기화 작업이 무거우면 애플리케이션 시작 시간이 길어질 수 있음.
- 불필요하게 사용하지 않는 서블릿까지 초기화할 수 있음.
  
### **3. 핵심 비교표**

| 구분 | 첫 요청 시 생성 | load-on-startup |
| --- | --- | --- |
| 생성 시점 | 첫 요청 시 | 애플리케이션 시작 시 |
| 초기화 시점 | 첫 요청 시 | 애플리케이션 시작 시 |
| 서버 시작 속도 | 상대적으로 빠름 | 상대적으로 느림 |
| 첫 요청 응답 | 초기화 지연 가능 | 상대적으로 빠름 |
| 초기 자원 사용 | 상대적으로 적음 | 상대적으로 많음 |
| 적합한 상황 | 사용 빈도가 낮은 서블릿 | 초기화가 중요하거나 첫 응답이 중요한 서블릿 |



## 5. 마무리

1. 서블릿 컨테이너는 하나의 JVM 프로세스 내 여러 스레드를 활용하여 다수의 HTTP 요청을 동시에 처리한다.
2. 서블릿 객체는 최초 요청 시 생성된 이후 재사용되며, 여러 스레드가 동일한 서블릿 객체의 `service()`, `doGet()`, `doPost()` 메서드를 동시에 호출할 수 있다.
3. 서블릿의 인스턴스 변수나 static 변수처럼 여러 스레드가 공유하는 데이터는 동시성 문제를 고려해야 한다.
4. load-on-startup은 서블릿 객체를 미리 생성하는 시점에 관한 설정이다. 

참고자료!


<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 960 580" width="100%" height="auto" style="background-color:#1a1b26; font-family:-apple-system,BlinkMacSystemFont,&#39;Segoe UI&#39;,Roboto,sans-serif;">
  <defs>
    <marker id="arrow-cyan" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 1 L 10 5 L 0 9 z" fill="#7dcfff" />
    </marker>
    <marker id="arrow-green" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 1 L 10 5 L 0 9 z" fill="#9ece6a" />
    </marker>
    <marker id="arrow-amber" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 1 L 10 5 L 0 9 z" fill="#e0af68" />
    </marker>
  </defs>

  
  <text x="28" y="34" fill="#c0caf5" font-size="18" font-weight="700">JVM 및 Tomcat 기반 웹 요청 처리 계층 구조</text>
  <text x="28" y="54" fill="#a9b1d6" font-size="12">운영체제 자원 할당부터 HTTP 요청 스레드의 서블릿 실행 흐름까지</text>

  
  <rect x="24" y="72" width="912" height="486" rx="10" fill="#16161e" stroke="#414868" stroke-width="2" />
  <rect x="40" y="60" width="235" height="24" rx="4" fill="#1a1b26" stroke="#7aa2f7" stroke-width="1.5" />
  <text x="157" y="76" fill="#7aa2f7" font-size="12" font-weight="700" text-anchor="middle">운영체제 (OS): 프로세스·스레드 스케줄링</text>

  
  <rect x="48" y="104" width="240" height="430" rx="8" fill="#1a1b26" stroke="#565f89" stroke-width="1.5" />
  <text x="168" y="128" fill="#c0caf5" font-size="14" font-weight="700" text-anchor="middle">OS 커널 및 자원 관리</text>
  <line x1="64" y1="140" x2="272" y2="140" stroke="#292e42" stroke-width="1.5" />

  <rect x="64" y="156" width="208" height="72" rx="6" fill="#24283b" stroke="#7aa2f7" stroke-width="1" />
  <text x="168" y="178" fill="#7aa2f7" font-size="12" font-weight="700" text-anchor="middle">프로세스 격리 및 메모리</text>
  <text x="168" y="196" fill="#a9b1d6" font-size="11" text-anchor="middle">독립 가상 주소 공간 할당</text>
  <text x="168" y="212" fill="#a9b1d6" font-size="11" text-anchor="middle">파일 디스크립터 · 소켓 관리</text>

  <rect x="64" y="244" width="208" height="82" rx="6" fill="#24283b" stroke="#9ece6a" stroke-width="1" />
  <text x="168" y="266" fill="#9ece6a" font-size="12" font-weight="700" text-anchor="middle">CPU 스케줄링 (스레드)</text>
  <text x="168" y="284" fill="#a9b1d6" font-size="11" text-anchor="middle">OS 커널 스레드와 1:1 매핑</text>
  <text x="168" y="300" fill="#a9b1d6" font-size="11" text-anchor="middle">타임 슬라이스 배분 및 문맥 교환</text>
  <text x="168" y="316" fill="#7dcfff" font-size="10.5" text-anchor="middle">(Context Switching)</text>

  <rect x="64" y="342" width="208" height="174" rx="6" fill="#1f2335" stroke="#414868" stroke-width="1" />
  <text x="168" y="364" fill="#c0caf5" font-size="12" font-weight="700" text-anchor="middle">핵심 관계 요약</text>
  <text x="76" y="388" fill="#a9b1d6" font-size="11">• OS가 JVM을 단일 프로세스로 실행</text>
  <text x="76" y="410" fill="#a9b1d6" font-size="11">• JVM 내부 스레드는 프로세스</text>
  <text x="86" y="426" fill="#a9b1d6" font-size="11">메모리(Heap/Method) 공유</text>
  <text x="76" y="448" fill="#a9b1d6" font-size="11">• 각 스레드는 독립 Call Stack 보유</text>
  <text x="76" y="470" fill="#a9b1d6" font-size="11">• I/O 대기 시 OS가 다른 스레드에</text>
  <text x="86" y="486" fill="#a9b1d6" font-size="11">CPU 코어 할당</text>

  
  <rect x="312" y="104" width="600" height="430" rx="8" fill="#1a1b26" stroke="#bb9af7" stroke-width="1.8" />
  <rect x="328" y="92" width="240" height="24" rx="4" fill="#24283b" stroke="#bb9af7" stroke-width="1.5" />
  <text x="448" y="108" fill="#bb9af7" font-size="12" font-weight="700" text-anchor="middle">JVM 프로세스 (java 실행 인스턴스)</text>

  
  <rect x="332" y="132" width="266" height="84" rx="6" fill="#24283b" stroke="#565f89" stroke-width="1" />
  <text x="465" y="152" fill="#c0caf5" font-size="12" font-weight="700" text-anchor="middle">JVM 공유 메모리 영역</text>
  <text x="346" y="172" fill="#a9b1d6" font-size="11">• Heap: 서블릿 인스턴스, 객체 저장 (공유)</text>
  <text x="346" y="190" fill="#a9b1d6" font-size="11">• Method Area(Metaspace): 클래스 메타데이터</text>
  <text x="346" y="208" fill="#a9b1d6" font-size="11">• GC(가비지 컬렉터): Heap 객체 회수</text>

  
  <rect x="614" y="132" width="282" height="84" rx="6" fill="#24283b" stroke="#9ece6a" stroke-width="1.2" />
  <text x="755" y="152" fill="#9ece6a" font-size="12" font-weight="700" text-anchor="middle">Tomcat Executor (스레드 풀)</text>
  <text x="628" y="172" fill="#a9b1d6" font-size="11">• 요청마다 스레드를 매번 생성하지 않고 재사용</text>
  <text x="628" y="190" fill="#a9b1d6" font-size="11">• 동시 접속 제어 (maxThreads 제한)</text>
  <text x="628" y="208" fill="#7dcfff" font-size="11">• 워커 스레드(http-nio-*-exec-N) 할당</text>

  
  <rect x="332" y="232" width="564" height="284" rx="8" fill="#16161e" stroke="#e0af68" stroke-width="1.8" />
  <text x="350" y="254" fill="#e0af68" font-size="13" font-weight="700">Tomcat (웹 서버 커넥터 + 서블릿 컨테이너)</text>
  <text x="880" y="254" fill="#a9b1d6" font-size="11" text-anchor="end">JVM 위에서 구동</text>

  
  <rect x="350" y="270" width="215" height="92" rx="6" fill="#24283b" stroke="#7dcfff" stroke-width="1.2" />
  <text x="457" y="290" fill="#7dcfff" font-size="12" font-weight="700" text-anchor="middle">Connector (프로토콜 수신)</text>
  <text x="364" y="310" fill="#a9b1d6" font-size="11">• TCP 소켓 연결 수락 및 HTTP 파싱</text>
  <text x="364" y="328" fill="#a9b1d6" font-size="11">• 요청을 스레드 풀의 스레드에 인계</text>
  <text x="364" y="346" fill="#a9b1d6" font-size="11">• HttpServletRequest / Response 생성</text>

  
  <rect x="595" y="270" width="283" height="228" rx="6" fill="#1f2335" stroke="#e0af68" stroke-width="1.2" />
  <text x="736" y="290" fill="#e0af68" font-size="12" font-weight="700" text-anchor="middle">Servlet Container (생명주기 · URL 매핑)</text>

  <rect x="611" y="304" width="251" height="58" rx="5" fill="#24283b" stroke="#bb9af7" stroke-width="1.2" />
  <text x="736" y="323" fill="#bb9af7" font-size="11.5" font-weight="700" text-anchor="middle">서블릿 객체 A (/api/orders)</text>
  <text x="736" y="341" fill="#a9b1d6" font-size="10.5" text-anchor="middle">기본 싱글톤(1개 인스턴스) · service()/doGet()</text>
  <text x="736" y="355" fill="#7dcfff" font-size="10" text-anchor="middle">인스턴스 필드 동시 접근 시 Race Condition 주의</text>

  <rect x="611" y="372" width="251" height="54" rx="5" fill="#24283b" stroke="#bb9af7" stroke-width="1.2" />
  <text x="736" y="391" fill="#bb9af7" font-size="11.5" font-weight="700" text-anchor="middle">서블릿 객체 B (/api/users)</text>
  <text x="736" y="409" fill="#a9b1d6" font-size="10.5" text-anchor="middle">URL 패턴 매핑에 따라 해당 서블릿 메서드 호출</text>

  <rect x="611" y="436" width="251" height="48" rx="5" fill="#1a1b26" stroke="#565f89" stroke-width="1" />
  <text x="736" y="455" fill="#c0caf5" font-size="11" font-weight="700" text-anchor="middle">서블릿 생명주기 관리</text>
  <text x="736" y="472" fill="#a9b1d6" font-size="10" text-anchor="middle">init() 초기화 → service() 요청 처리 → destroy()</text>

  
  <rect x="350" y="382" width="215" height="116" rx="6" fill="#24283b" stroke="#9ece6a" stroke-width="1.2" />
  <text x="457" y="402" fill="#9ece6a" font-size="12" font-weight="700" text-anchor="middle">스레드 실행 흐름</text>
  <text x="364" y="422" fill="#a9b1d6" font-size="10.5">1. 스레드 할당 및 Call Stack 확보</text>
  <text x="364" y="440" fill="#a9b1d6" font-size="10.5">2. 서블릿 메서드(doGet/doPost) 진입</text>
  <text x="364" y="458" fill="#a9b1d6" font-size="10.5">3. 지역 변수·파라미터는 스레드별 격리</text>
  <text x="364" y="476" fill="#a9b1d6" font-size="10.5">4. 응답 완료 후 스레드 풀로 반납</text>

  
  
  <line x1="288" y1="296" x2="346" y2="296" stroke="#7dcfff" stroke-width="2" marker-end="url(#arrow-cyan)" />
  <text x="317" y="288" fill="#7dcfff" font-size="10" font-weight="700" text-anchor="middle">HTTP</text>

  
  <line x1="755" y1="216" x2="755" y2="230" stroke="#9ece6a" stroke-width="1.5" />
  <path d="M 614 174 L 580 174 L 580 410 L 569 410" fill="none" stroke="#9ece6a" stroke-width="1.8" stroke-dasharray="4,3" marker-end="url(#arrow-green)" />
  <text x="580" y="166" fill="#9ece6a" font-size="10" text-anchor="middle">스레드 할당</text>

  
  <line x1="457" y1="362" x2="457" y2="378" stroke="#7dcfff" stroke-width="1.8" marker-end="url(#arrow-cyan)" />

  
  <line x1="565" y1="420" x2="607" y2="340" stroke="#e0af68" stroke-width="1.8" marker-end="url(#arrow-amber)" />
  <text x="587" y="372" fill="#e0af68" font-size="10" font-weight="700" text-anchor="middle">호출</text>
</svg>
   
