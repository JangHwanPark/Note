## 이 장에서 다루는 것
- 웹과 앱을 테스트하면서 버그 리포트, 개발자와의 대화, 개발자 도구에서 자주 만나는 네트워크 용어 12개를 정리한다
- 화면에 보이는 문제의 원인이 화면이 아니라 네트워크나 서버에 있는 경우가 많다. 이 말들을 알면 문제가 어디서 생겼는지 가르고, 리포트에 개발자가 바로 쓸 수 있는 정보를 적을 수 있다
- 용어마다 폴더가 하나씩 있고, 아래 목록에서 바로 들어갈 수 있다. 원리를 더 깊게 다룬 노트는 [CS_Basic의 Network](../../../CS_Basic/Network/README.md)에 있다

![QA가 알아야 할 네트워크 용어 12가지 요약 이미지](./network-terms.png)

<br/>

## 서버를 찾아갈 때
요청이 어느 서버의 어느 프로그램으로 가는지, 그 길을 안전하게 지키는 방법의 용어다.

- [IP 주소(IP Address)](./IP%20주소(IP%20Address)/README.md) : 인터넷에 연결된 기기마다 붙는 숫자 주소
- [DNS(Domain Name System)](./DNS(Domain%20Name%20System)/README.md) : 도메인 이름을 IP 주소로 바꿔 주는 체계
- [포트(Port)](./포트(Port)/README.md) : 한 컴퓨터 안에서 프로그램을 구별하는 문 번호
- [HTTPS(HTTP Secure)](./HTTPS(HTTP%20Secure)/README.md) : HTTP에 암호화를 더한 통신

<br/>

## 서버와 주고받을 때
요청을 보내고, 결과를 받고, 누구인지 기억시키는 방법의 용어다.

- [요청과 응답(Request and Response)](./요청과%20응답(Request%20and%20Response)/README.md) : 클라이언트가 묻고 서버가 답하는 한 쌍의 메시지
- [상태 코드(Status Code)](./상태%20코드(Status%20Code)/README.md) : 요청이 어떻게 처리됐는지 알려 주는 세 자리 숫자
- [쿠키와 세션(Cookie and Session)](./쿠키와%20세션(Cookie%20and%20Session)/README.md) : 요청 사이에 로그인 상태를 기억시키는 방법
- [웹소켓(WebSocket)](./웹소켓(WebSocket)/README.md) : 연결을 열어 두고 양쪽이 언제든 주고받는 통신

<br/>

## 중간과 속도
요청이 거쳐 가는 중간 단계와, 얼마나 빨리 오가는지에 관한 용어다.

- [프록시(Proxy)](./프록시(Proxy)/README.md) : 클라이언트와 서버 사이에서 대신 전달하는 중간자
- [CDN(Content Delivery Network)](./CDN(Content%20Delivery%20Network)/README.md) : 파일을 사용자와 가까운 서버에서 보내 주는 서비스
- [레이턴시(Latency)](./레이턴시(Latency)/README.md) : 요청을 보내고 응답이 오기까지 걸리는 시간
- [타임아웃(Timeout)](./타임아웃(Timeout)/README.md) : 정해 둔 시간 안에 응답이 없으면 실패로 처리하는 것

<br/>

[목차](../README.md) | [이전 장: 좋은 TC 점검 12가지](../03_좋은%20TC%20점검%2012가지(Good%20Test%20Case%20Checklist)/README.md) | [다음 장: 온보딩 12가지](../05_온보딩%2012가지(Onboarding%20Checklist)/README.md)
