###1. 초기값 매개변수
  - 서블릿을 생성하고 초기화 할때(init()메서드 호출) 서블릿 컨테이너가 전달하는 데이터
  - 보통 DB 연결정보 같은 정적인 데이터를 서블릿에 전달할 때 사용
  - 서블릿마다 따로 설정할 수도 있고 ServletContext에 설정하여 모든 서블릿이 공동으로 사용하도록 할 수도 있다.

###2. 설정방법
  - web.xml 파일에 설정(Servlet)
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

  - web.xml 파일에 설정(ServletContext)
```
  <context-param>
  	<param-name>driver</param-name>
  	<param-value>com.mysql.jdbc.Driver</param-value>
  </context-param>
  <context-param>
  	<param-name>url</param-name>
  	<param-value>jdbc:mysql://localhost/studydb</param-value>
  </context-param>
  <context-param>
  	<param-name>username</param-name>
  	<param-value>study</param-value>
  </context-param>
  <context-param>
  	<param-name>password</param-name>
  	<param-value>study</param-value>
  </context-param>
```
  - Annotation에 설정(Servlet)
    * 등록하거나 변경할 때마다 소스코드를 수정해야 하므로 별로 추천되지는 않음
    * @WebServlet 어노테이션 내부에 설정 가능
```
import javax.servlet.annotation.WebServlet;
import javax.servlet.annotation.WebInitParam;

@WebServlet(urlPatterns={"/member/update"},
initParams={
@WebInitParam(name="driver",value="com.mysql.jdbc.Driver"),
@WebInitParam(name="url",value="jdbc:mysql://localhost/dbname"),
@WebInitParam(name="username",value="dbId"),
@WebInitParam(name="password",value="dbPwd")})
```

###3. 사용방법
  - Servlet에 정의된 경우 : 초기화 매개변수가 정의된 Servlet 내에서 getInitParameter() 메서드를 이용
```
Class.forName(this.getInitParameter("driver"));
conn = DriverManager.getConnection(
  this.getInitParameter("url"),
  this.getInitParameter("username"),
  this.InitParameter("password"));
```
  - ServletContext에 정의된 경우 : ServletContext를 가져와서 getInitParameter() 메서드를 이용
```
ServletContext sc = this.getServletContext();
Class.forName(sc.getInitParameter("driver"));
conn = DriverManager.getConnection(
  sc.getInitParameter("url"), 
  sc.getInitParameter("username"), 
  sc.getInitParameter("password"));
```