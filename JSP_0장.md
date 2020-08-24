# JSP란
- Java Server Page : 서버에서 실행되는 자바파일
- Java + HTML : HTML 기반에 Java가 첨부되는 것
  - 자바영역 : ```<% %>```

```jsp
<html>
  <body>
    <h1>게시판</h1>
    <ul>
    <%
      for(BoardVO vo:list)
      {
    %>
        <li> 번호 - 제목 - 이름 - 작성일 - 조회수 </li>
    <%
      }
    %>
    </ul>
  </body>
</html>
```



### JSP의 구성요소
#### 1. 지시자
- page : JSP 파일에 대한 정보
- tablib : 태그로 자바의 문법을 만들어줌 
  - 제어문 : ```<c:forEach>``` , ```<c:if>```
```jsp
<html>
  <body>
    <h1>게시판</h1>
    <ul>
      <c:forEach items="lsit">
        <li> 번호 - 제목 - 이름 - 작성일 - 조회수 </li>
      </c:forEach>
    </ul>
  </body>
</html>
```
- include : 특정 JSP안에 JSP를 첨부


#### 2. 자바 코딩 부분
- 스크립트릿 ```<% %>``` : 일반 자바 코딩
- 표현식 ```<%= %>``` : out.println() , 화면에 값을 출력
- 선언식 ```<%! %>``` :  전역변수 , 메소드를 만들 경우 (사용빈도


#### 3. 내장객체 (8개 지원)
- 미리 객체를 생성해 놓고 필요시마다 사용가능하게 만들어주는 것
- request : 사용자의 요청값을 받는 것
- response : 서버에서 처리가되면 응답을 해줘야 하는데, 응답해주는 것을 response라고 함
- session
- pageContext
- page
- config
- exception
- application

#### 4. 표현식 (EL , JSTL)

#### 5. MVC 