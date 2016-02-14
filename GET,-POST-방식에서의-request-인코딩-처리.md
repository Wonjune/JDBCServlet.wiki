- request 인코딩 처리를 하지 않을 경우 한글 등 특정언어를 입력 시 깨져서 처리될 수 있다.

###1. POST 방식
  - request 내의 파라미터값은 기본적으로 ISO-8859-1 로 인코딩되었다고 간주한다.(Default 설정)
  - request에서 파라미터값을 발췌하기 전에 request 에다 encoding 설정을 한다.
```
req.setCharacterEncoding("UTF-8");
```

###2. GET 방식
  - Tomcat 서버(5.x이상)의 경우 POST 방식과는 다르게 파라미터값이 URL에 포함되서 전달되므로 POST 방식에서의 request encoding 설정이 먹지 않는다.
  - Tomcat 서버의 server.xml 파일에서 설정한다.
```
<Connector connectionTimeout="20000" port="9999" 
           protocol="HTTP/1.1" redirectPort="8443"
           URIEncoding="UTF-8" />
```