###1. GenericServlet
  - Servlet 인터페이스를 일부 구현한 추상 클래스
  - 상속하는 서블릿은 반드시 service() 메서드를 구현해야 한다.
  - 서블릿으로 들어오는 모든 요청은 service()에서 처리

###2. HttpServlet
  - GenericServlet 을 상속한 추상 클래스
  - GenericServlet 의 service() 메서드를 구현하여 요청방식에 따라 doXXX() 메서드를 호출하도록 한다.
  - 상속하는 서블릿은 doXXX() 메서드를 오버라이딩하여 각 요청방식별로 처리하도록 구현된다.
  - Front Controller 형태로 서블릿을 구현할 경우, service() 메서드를 오버라이딩하기도 한다.(요청방식별 처리는 Page Controller에서 처리)