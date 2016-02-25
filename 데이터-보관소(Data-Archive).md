### 데이터 보관소
  - 서블릿 간에 데이터를 공유하는 방법 중 하나로서 보관 주기에 따라서 네가지 종류로 구분
    * ServletContext 보관소 : 웹 어플리케이션의 시작부터 종료될 때까지 유지, JSP 에서는 application 변수
    * HttpSession 보관소 : 클라이언트의 최초 요청 시 생성되어 브라우저 닫을 때까지 유지, JSP 에서는 session 변수
    * ServletRequest 보관소 : 클라이언트의 요청이 들어올 때부터 응답을 할 때까지 유지, JSP 에서는 request 변수
    * JspContext 보관소 : JSP 페이지를 실행하는 동안만 유지, JSP 에서는 pageContext 변수

### 선언방법
  - ServletContext 
```
ServletContext sc = this.getServletContext();
```
  - HttpSession
```
HttpSession session = req.getSession();
```
  - request : doPost, doGet, services 메서드에 파라미터로 넘어옴
  - JspContext : 추후 정의

### 사용방법
  - 데이터 생성
```
보관소 객체명.setAttribute(키, 값);
```
  - 데이터 발췌
```
보관소 객체명.getAttribute(키);
```