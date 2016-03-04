###1. EL(Expression Language)
  - 콤마(.)와 대괄호([])를 사용하여 자바빈 내부의 값을 쉽게 다룰 수 있게 해주는 기술
  - View에서 개발자가 작성해야 하는 JAVA 코딩 부분을 디자이너가 어느정도 커버 가능하게 해주며 코딩 시간도 단축되고 가독성도 높여줌

###2. 표기법
  - ${member.no} 또는 ${member["no"]}
  - member는 객체이름이고 no는 내부 프로퍼티명
  - 아래코드를 대체한 것
```
Member obj = (Member)pageContext.findAttribute("member");
int value = obj.getNo();
```
  - findAttribute() 메서드는 보관소를 순차적으로 객체를 찾고 모두 없으면 null 을 리턴
    * 객체 찾는 순서 : JspContext -> ServletRequest -> HttpSession -> ServletContext