### JSP Action Tag 개요
  - JSP 페이지 내에서 가능한 자바코드의 삽입을 줄이면서 자바코드로 구현해야하는 복잡한 로직을 수행하기 위해 사용
  - View 부분을 개발자가 작성하는 분량을 줄이고 개발 속도를 높이며 개발 능력이 없는 페이지 설계자나 디자이너도 작성할 수 있게 보조
  - 서블릿으로 컴파일 시 자바코드로 변환됨

### JSP Action Tag 종류 (JSP 2.2 기준)
  - <jsp:useBean>
    * 자바 인스턴스를 준비. 보관소(Archive)에서 자바 인스턴스(Java Bean)를 추출 또는 입력하기 위해 사용
    * ex) <jsp:useBean id="members"
  - <jsp:setProperty>
    * 자바빈의 프로퍼티 값 설정. 인스턴스의 setter 메서드 호출하는 코드 생성
  - <jsp:getProperty>
    * 자바빈의 프로퍼티 값 발췌. 인스턴스의 getter 메서드 호출하는 코드 생성
  - <jsp:include>
    * 정적 자원(HTML, 텍스트) 또는 동적 자원(JSP, 서블릿)을 인클루딩하는 코드 생성
  - <jsp:forward>
    * 현재 페이지 수행을 멈추고 정적 자원(HTML, 텍스트) 또는 동적 자원(JSP, 서블릿)으로 포워딩하는 코드 생성
  - <jsp:param>
    * jsp:include, jsp:forward, jsp:params의 자식태그로 사용할 수 있음. ServletRequest 객체에 매개변수 추가하는 코드 생성
  - <jsp:plugin>
    * OBJECT 또는 EMBED HTML 태그를 생성
  - <jsp:element>
    * 임의의 XML 태그나 HTML 태그를 생성