###1. 초기값 매개변수
  - 서블릿을 생성하고 초기화 할때(init()메서드 호출) 서블릿 컨테이너가 전달하는 데이터
  - 보통 DB 연결정보 같은 정적인 데이터를 서블릿에 전달할 때 사용

###2. 설정방법
  - web.xml 파일에 설정
```
<servlet>
  <servlet-name>MemberUpdateServlet</servlet-name>
  <servlet-class>spms.servlets.MemberUpdateServlet</servlet-class>
  <init-param>
    <param-name>driver</param-name>
    <param-value>com.mysql.jdbc.Driver</param-value>
  </init-param>
  <init-param>
    <param-name>url</param-name>
    <param-value>jdbc:mysql://localhost/dbname</param-value>
  </init-param>
  <init-param>
    <param-name>username</param-name>
    <param-value>dbLoginId</param-value>
  </init-param>
  <init-param>
    <param-name>password</param-name>
    <param-value>dbLoginPwd</param-value>
  </init-param>
</servlet>
```
  - Annotation 으로 설정
    * 추후 설명

###3. 사용방법
  - 초기화 매개변수가 정의된 Servlet 내에서 getInitParameter() 메서드를 이용하여 사용
```
Class.forName(this.getInitParameter("driver"));
conn = DriverManager.getConnection(
  this.getInitParameter("url"),
  this.getInitParameter("username"),
  this.InitParameter("password"));
```