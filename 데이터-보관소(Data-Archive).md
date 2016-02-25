### 데이터 보관소
  - 서블릿 간에 데이터를 공유하는 방법 중 하나로서 보관 주기에 따라서 네가지 종류로 구분
    * ServletContext 보관소 : 웹 어플리케이션의 시작부터 종료될 때까지 유지, JSP 에서는 application 변수
    * HttpSession 보관소 : 클라이언트의 최초 요청 시 생성되어 브라우저 닫을 때까지 유지, JSP 에서는 session 변수
    * ServletRequest 보관소 : 클라이언트의 요청이 들어올 때부터 응답을 할 때까지 유지, JSP 에서는 request 변수
    * JspContext 보관소 : JSP 페이지를 실행하는 동안만 유지, JSP 에서는 pageContext 변수
  - jspContext 를 사용하는 이유
    * JSP 페이지 내에서 공유하는 자원을 위한 저장소인데 겉으로 봐서는 JSP 페이지 내 로컬변수와 차이가 없어보임
    * jspContext를 쓰는 이유는 태그 핸들러(JSP로 시작하는 태그들, 서블릿으로 변환될 때 특정 자바 코드로 변환)와 자원을 공유하기 위한 것 (jsp 내 로컬변수는 태그 핸들러 내의 로직과 페이지 내 로직이 공유할 수 없음)
    * ex) <jsp:include page"/header.jsp"/> 여기서 인클루드 된 header.jsp 내로 데이터를 전달하기 위해서는 jspContext를 사용해야함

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