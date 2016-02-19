###1. 목적
  - 전체 URL 또는 일부 URL에 대하여 공통적으로 적용해야 하는 작업이 있는 경우, 예를 들어 요청을 처리하기 전이나 처리한 후에 수행되어야 할 작업을 한번에 정의하여 수행

###2. 주요 수행 작업
  - 사전 작업
    * 문자집합(Character Encoding) 설정
    * 압축 해제
    * 암호화된 데이터 복원
    * 로그 작성
    * 사용자 검증
    * 사용권한 확인
  - 사후 작업
    * 응답 데이터 압축
    * 응답 데이터 암호화
    * 데이터 형식 변환

###3. 정의 방법
  - javax.servlet.Filter 인터페이스를 구현한다.
  - Filter 인터페이스의 메서드 init, doFilter, destroy 를 구현한다.
    * init : 필터객체 생성 후 준비작업을 위해 단 한번 호출, 필터에 사용할 초기화 매개변수를 꺼내는 용도로 사용
    * doFilter : 필터와 연결된 URL에 대하여 요청이 들어오면 doFilter()에서 처리. 세번째 매개변수.doFilter(req, res) 구문 앞에 있으면 사전작업, 뒤에 있으면 사후작업
    * destroy : 웹 어플리케이션 종료 직전에 한번 수행, 별도 마무리작업이 있는 경우 정의
```
public class CharacterEncodingFilter implements Filter {

	FilterConfig config; // 필터용 초기화 파라미터를 사용하기 위해 정의
	
	@Override
	public void init(FilterConfig config) throws ServletException {
		this.config = config;
	}

	@Override
	public void doFilter(ServletRequest request, ServletResponse response,
			FilterChain nextFilter) throws IOException, ServletException {
                //config.getInitParameter를 이용하여 초기화 파라미터를 호출
		request.setCharacterEncoding(config.getInitParameter("encoding"));
		
                //다음 필터를 호출, 다음 필터가 없으면 호출된 서블릿의 service() 메서드를 호출
		nextFilter.doFilter(request, response);
	}

	@Override
	public void destroy() {}	
}
```

###4. 필터 배치 방법
  - Web.xml 파일에 정의
```
  <!-- 필터 정의 -->
  <filter>
  	<filter-name>CharacterEncodingFilter</filter-name>
  	<filter-class>spms.filters.CharacterEncodingFilter</filter-class>
  	<init-param> <!-- 초기화 파라미터 -->
  		<param-name>encoding</param-name>
  		<param-value>UTF-8</param-value>
  	</init-param>
  </filter>
  
  <!-- 필터 URL 매핑 -->
  <filter-mapping>
  	<filter-name>CharacterEncodingFilter</filter-name>
  	<url-pattern>/*</url-pattern>
  </filter-mapping>
```

  - Annotation으로 정의
    * 추후 정의