###1. 리프레시 : 화면을 출력한 후 다른 화면으로 자동 이동(출력시간 설정 가능)
  - 구현 방법 
    * Response Header에 리프레시 설정을 추가
      ```
      resp.addHeader("Refresh", "1:url=list")
      ```
    * html meta 태그로 설정
      ```<meta http-equiv='Refresh' content='1; url=list'>```
###2. 리다이렉트 : 화면을 출력하지 않고 바로 다른 화면으로 이동