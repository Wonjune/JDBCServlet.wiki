###1. EL(Expression Language)
  - 콤마(.)와 대괄호([])를 사용하여 자바빈 내부의 값을 쉽게 다룰 수 있게 해주는 기술
  - View에서 개발자가 작성해야 하는 JAVA 코딩 부분을 디자이너가 어느정도 커버 가능하게 해주며 코딩 시간도 단축되고 가독성도 높여줌

###2. 표기법
  - `${member.no}` 또는 `${member["no"]}`
  - member는 객체이름이고 no는 내부 프로퍼티명
  - 아래코드를 대체한 것
```
Member obj = (Member)pageContext.findAttribute("member");
int value = obj.getNo();
```
  - findAttribute() 메서드는 보관소를 순차적으로 객체를 찾고 모두 없으면 null 을 리턴
    * 객체 찾는 순서 : JspContext -> ServletRequest -> HttpSession -> ServletContext

###3. 검색범위를 지정하는 방법
  - 각 보관소 명을 객체 앞에 붙여준다. 역시 못 찾을 경우 null을 리턴
  - `${requestScope.member.no}`
  - 자바코드로 나타내면...
```
Member obj = (Member)request.getAttribute("member");
int value = obj.getNo();
```
  - 보관소 이름
    * JspContext : pageScope
    * ServletRequest : requestScope
    * HttpSession : sessionScope
    * ServletContext : applicationScope
  - 또는 pageContext에서 꺼내는 방법도 있다.
    * JspContext : `${pageContext.객체명}`
    * ServletRequest : `${pageContext.request.객체명}`
    * HttpSession : `${pageContext.session.객체명}`
    * ServletContext : `${pageContext.servletContext.객체명}`

###4. 기타 EL기본 객체
  - param : 요청 매개변수 `${param.매개변수명}`
  - paramValues : 요청 매개변수 배열 `${paramValues.매개변수명}`
  - header : HTTP 헤더값 `${header.헤더명}`
  - headerValues : HTTP 헤더값 배열 `${headerValues.매개변수명}`
  - cookie : 쿠키값 `${cookie.쿠키명}`
  - initParam : 컨텍스트에 정의된 초기화 매개변수 `${initParam.매개변수명}`

###5. 리터럴 표현식
  - EL 블록 내에 기본 객체 외에도 문자열, 정수, bool, null 등도 사용이 가능
  - 표현식 예
    * 문자열 : `${"test"}` 또는 `${'test'}` 입력시 `test` 출력
    * 정수 : `${20}` 입력시 `20` 출력
    * 부동소수점 : `${3.14}` 입력시 `3.14` 출력
    * bool : `${true}` 입력시 `true` 출력
    * null : `${null}` 입력시 빈문자열(" ") 출력

###6. 값 표현식
  - 배열에서 값 꺼내기
```
<% pageContext.setAttribute("scores", new int[]{90,80,70,60}); %>
<%-- 배열에서 두번째 값 출력 --%>
$scores[2]}
```
  - List 객체에서 값 꺼내기
```
<%
  Map<String, String> map = new HashMap<String, String>();
  map.put("s01", "홍길동");
  map.put("s02", "임꺽정");
  map.put("s03", "일지매");
%>
<%-- 맵객체에서 "s02"의 value 출력 --%>
${map.s02}
```
  - 객체에서 값 꺼내기
```
<%
  pageContext.setAttribute("member", new Member().setNo(100).setName("홍길동").setEmail("test@test.com"));
%>
<%-- 객체에서 email value 출력 --%>
${member.email}
```
  - Resource Bundle에서 값 꺼내기
    * MyResourceBuncle.java
```
import java.util.ListResourceBundle;
public class MyResourceBundle_ko_KR extends ListResourceBundle {
  public Object[] getContents() {
    return new Object[][] {
      {"OK", "확인"),
      {"Cancel", "취소"},
      {"Reset", "재설정"},
      {"Submit", "제출"}
    };
  }
}
```
    * EL표현식
```
<% pageContext.setAttribute("myRB", ResourceBundle.getBundle("MyResourcBundle")); %>
<%-- 리소스번들 객체 출력 --%>
${myRB.OK}
```
  - 정수에 대한 연산자(+, - , *, /, %, div, mod 등), bool 에 대한 논리연산(&&, ||, !, and, or, not 등), 값을 비교하는 관계연산(==, >=, eq, ne, lt, gt등)도 EL 표현식 내에서 사용가능
  - empty 연산자 : 변수 앞에 붙이면 null 인지 여부를 bool 로 리턴
  - 조건 연산자 : A ? B : C 형태로 조건연산자 가능