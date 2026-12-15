---
title: "[Web]JSP 기초 실습"
excerpt: "JSP에서 기본 패키지의 클래스를 사용하지 말 것"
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
  - 지시어
  - default package
  - WebServlet
  - forward
  - jspf
  - include
  - WEB-INF
toc: true
toc_sticky: true
published: false
---

## 1. 들어가기 전

 이번에는 JSP 간단한 실습을 해보자. 
 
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



## 1. forward와 WEB-INF in JSP

서블릿이 데이터를 포장해 request에 담아 JSP로 **forward**하면, JSP는 화면만 렌더링한다. 


<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 980 210" width="100%" height="auto">
  <defs>
    <style>
      .box-title {
        font-family: 'Pretendard', 'Noto Sans KR', 'Malgun Gothic', sans-serif;
        font-size: 18px;
        font-weight: 700;
        text-anchor: middle;
      }
      .box-sub {
        font-family: 'Pretendard', 'Noto Sans KR', 'Malgun Gothic', sans-serif;
        font-size: 13.5px;
        fill: #334155;
        text-anchor: middle;
      }
      .code-text {
        font-family: 'D2Coding', 'Fira Code', monospace;
        font-size: 13px;
        fill: #1E293B;
        text-anchor: middle;
      }
      .arrow-label {
        font-family: 'Pretendard', 'Noto Sans KR', 'Malgun Gothic', sans-serif;
        font-size: 12.5px;
        font-weight: 600;
        fill: #475569;
        text-anchor: middle;
      }
      .arrow-code {
        font-family: 'D2Coding', 'Fira Code', monospace;
        font-size: 12px;
        font-weight: 700;
        fill: #475569;
        text-anchor: middle;
      }
    </style>
    <marker id="arrow-slate" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 1.5 L 9 5 L 0 8.5 z" fill="#64748B" />
    </marker>
    <marker id="arrow-indigo" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 1.5 L 9 5 L 0 8.5 z" fill="#4338CA" />
    </marker>
  </defs>

  
  <rect x="20" y="30" width="190" height="150" rx="14" ry="14" fill="#F0F4F8" stroke="#2B6CB0" stroke-width="2" />
  <text x="115" y="72" class="box-title" fill="#1A365D">브라우저</text>
  <line x1="45" y1="88" x2="185" y2="88" stroke="#CBD5E1" stroke-width="1" />
  <text x="115" y="116" class="code-text">GET /products?q=...</text>
  <text x="115" y="142" class="box-sub">사용자 요청 전송</text>

  
  <text x="245" y="92" class="arrow-label">요청</text>
  <line x1="214" y1="105" x2="274" y2="105" stroke="#64748B" stroke-width="2.2" marker-end="url(#arrow-slate)" />

  
  <rect x="280" y="30" width="205" height="150" rx="14" ry="14" fill="#EEF2FF" stroke="#4338CA" stroke-width="2" />
  <text x="382.5" y="72" class="box-title" fill="#312E81">ProductServlet</text>
  <line x1="305" y1="88" x2="460" y2="88" stroke="#C7D2FE" stroke-width="1" />
  <text x="382.5" y="114" class="box-sub">조회 · 비즈니스 로직 처리</text>
  <text x="382.5" y="140" class="code-text">request.setAttribute(...)</text>

  
  <text x="522" y="92" class="arrow-code">forward</text>
  <line x1="489" y1="105" x2="553" y2="105" stroke="#4338CA" stroke-width="2.2" marker-end="url(#arrow-indigo)" />

  
  <rect x="559" y="30" width="205" height="150" rx="14" ry="14" fill="#F0FDF4" stroke="#15803D" stroke-width="2" />
  <text x="661.5" y="72" class="box-title" fill="#14532D">products.jsp</text>
  <line x1="584" y1="88" x2="739" y2="88" stroke="#BBF7D0" stroke-width="1" />
  <text x="661.5" y="114" class="code-text">/WEB-INF/views/</text>
  <text x="661.5" y="140" class="box-sub">데이터 바인딩 · 뷰 렌더링</text>

  
  <text x="795" y="92" class="arrow-label">응답</text>
  <line x1="768" y1="105" x2="822" y2="105" stroke="#64748B" stroke-width="2.2" marker-end="url(#arrow-slate)" />

  
  <rect x="828" y="30" width="132" height="150" rx="14" ry="14" fill="#F0FDFA" stroke="#0F766E" stroke-width="2" />
  <text x="894" y="72" class="box-title" fill="#134E4A">응답</text>
  <line x1="846" y1="88" x2="942" y2="88" stroke="#99F6E4" stroke-width="1" />
  <text x="894" y="116" class="code-text">HTML</text>
  <text x="894" y="142" class="box-sub">화면 표시</text>
</svg>


여기서 핵심은 브라우저가 JSP에 직접 접근하는 게 아니라 **Servlet을 통해서만 화면에 접근하도록 설계**되었다는 점이다.  

즉, WEB-INF안의 JSP는 URL주소로 직접 열 수 없으며 **반드시 서블릿을 거쳐야한다.**

이는 **MVC 패턴 별 역할 분리와 JSP의 직접적인 접근 제한**이라 표현할 수 있다. 

내부 구현을 외부에서 임의로 접근하지 못하도록 통제한다는 부분에서 캡슐화와도 유사한 개념이긴 하나 

**캡슐화**는 객체지향 설계 원칙이고, **WEB-INF**는 Servlet 웹 애플리케이션의 리소스 접근 규칙이다. 


실습 방향은 다음과 같다. 

**1. 검색어를 입력해 필터 적용해보기.**

`request.setAttribute("products", result) → getRequestDispatcher("/WEBINF/views/products.jsp").forward()`

**2. JSP는 `request.getAttribute("products")`로 데이터 목록을 꺼내 표를 렌더링한다.**

**3. `/war파일명/WEB-INF/views/products.jsp`과 같이 직접 URL로 요청하면 **404**가 튀어나오는데, 데이터 없이 화면만 출력되는걸 방지**

**4. JSP 안에서 다른 자원으로 넘기는 `<jsp:forward page="…"/>` 방법도 있지만, 최종 결정은 서블릿에서 하는 것이 원칙**


`ProductServlet`이 검색 결과를 request 속성에 담아 /WEB-INF/views/products.jsp로 **forward**하고, 

JSP는 스크립트릿으로 표를 렌더링하는 실습 과정을 살펴보자. 


**1) Product.java**

```java
package test;
public class Product {
private int id;
private String name;
private int price;
private int stock;
public Product() {
}
public Product(int id, String name, int price, int stock) {
this.id = id;
this.name = name;
this.price = price;
this.stock = stock;
}
public int getId() { return id; }
public void setId(int id) { this.id = id; }
public String getName() { return name; }
public void setName(String name) { this.name = name; }
public int getPrice() { return price; }
public void setPrice(int price) { this.price = price; }
public int getStock() { return stock; }
public void setStock(int stock) { this.stock = stock; }
}
```

**2) ProductServlet**

```java
package day09;

import jakarta.servlet.ServletException;
import jakarta.servlet.annotation.WebServlet;
import jakarta.servlet.http.HttpServlet;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import java.io.IOException;
import java.util.ArrayList;
import java.util.List;

@WebServlet("/products")
public class ProductServlet extends HttpServlet {
private static final List<Product> PRODUCTS = List.of(
new Product(1, "태블릿", 189000, 9),
new Product(2, "로지텍 마우스", 32000, 3),
new Product(3, "기계식 키보드", 59000, 5),
new Product(4, "외장하드", 119000, 10));
@Override
protected void doGet(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
String q = request.getParameter("q");
List<Product> result = new ArrayList<>();
for (Product p : PRODUCTS) {
if (q == null || q.isBlank() || p.getName().contains(q)) {
result.add(p);
}
}
request.setAttribute("products", result);
request.getRequestDispatcher("/WEB-INF/views/products.jsp").forward(request, response);
}
}
```

**3) products.jsp**
   
```jsp
<%@ page contentType="text/html; charset=UTF-8" pageEncoding="UTF-8" %>
<%@ page import="java.util.List, test.Product" %>
<%
@SuppressWarnings("unchecked")
List<Product> products = (List<Product>) request.getAttribute("products");
String q = request.getParameter("q");
%>
<!DOCTYPE html>
<html lang="ko">
<head><meta charset="UTF-8"><title>상품 목록</title></head>
<body>
<%@ include file="/WEB-INF/common/header.jspf" %>
<h1>상품 목록</h1>
<form action="products" method="get">
<input name="q" value="<%= q == null ? "" : q %>"> <button>검색</button>
</form>
<% if (q != null && !q.isBlank()) { %>
<p>검색어: <%= q %></p>
<% } %>
<table border="1">
<tr><th>번호</th><th>상품명</th><th>가격</th><th>재고</th></tr>
<% for (Product p : products) { %>
<tr>
<td><%= p.getId() %></td>
<td><%= p.getName() %></td>
<td><%= String.format("%,d원", p.getPrice()) %></td>
<td><%= p.getStock() > 0 ? p.getStock() + "개" : "품절" %></td>
</tr>
<% } %>
</table>
<p>총 <%= products.size() %>개</p>
</body>
</html>
```

