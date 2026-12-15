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


**DriverManager** 클래스

→ **JDBC Driver**를 관리하며 DB와 연결해서 **Connection** 구현객체를 생성

**Connection 인터페이스**

**Statement, PreparedStatement, CallableStatement 구현 객체**를 생성하며,
트랜잭션 처리 및 DB연결을 끊을 때 사용

▪ **Statement** 인터페이스:SQL의 DDL과 DML 실행 시 사용
▪ **PreparedStatement**: SQL의 DDL, DML 문 실행 시 사용

**CallableStatement** : DB에 저장된 프로시저와 함수를 호출

**ResultSet** :  DB에서가져온데이터를읽음

**Class.forName()** 메소드 : 문자열로 주어진 JDBC Driver 클래스를 BuildPath에서 찾고, JDBC Driver를
메모리로 로딩

```java
 Class.forName("oracle.jdbc.OracleDriver");
 Connection conn = DriverManager.getConnection(Config.DB_URL, Config.DB_USER, Config.DB_PASSWORD);
```

**INSERT 문**

**StringBuilder**는 **가변(mutable) 문자열 클래스**로, 문자열을 반복적으로 추가· 수정 · 삭제할 때 성능과 메모리 효율을 높이기 위해 사용

```java
 String sql = new StringBuilder() 
 .append("UPDATE book SET ")
            .append("title=?, ")
            .append("author=? ")
            .append("publisher=? ")
            .append("price=? ")
            .append("description=? ")
            .append("date=? ")
            .append("WHERE id=?")  
            .toString(); 
```

**매개변수화된 SQL문을 실행하기 위해** **Connection**의 **prepareStatement()**메소드로부터
PreparedStatement를 얻음

```java
PreparedStatement pstmt = conn.prepareStatement(sql)
```

 **close()** 메소드를호출하면PreparedStatement가사용했던메모리해제

```java
try (Connection conn = DBconnector.getConnection();
            PreparedStatement pstmt = conn.prepareStatement(sql);) {
```


pstmt.close()

