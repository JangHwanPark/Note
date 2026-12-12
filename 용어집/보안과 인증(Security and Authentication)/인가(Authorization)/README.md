## 인가란 ?
- 인증을 마친 사용자가 무엇을 할 수 있는지 판단하고 허락하는 일이다
- [인증](../인증(Authentication)/README.md)이 누구인지를 확인한다면, 인가는 그 사람이 이 페이지를 열거나 이 데이터를 바꿔도 되는지를 정한다
- 로그인은 됐는데 관리자 페이지는 막히는 것이 인가가 일하는 모습이다

### 인가 (Authorization)
authorize의 사전적 의미는 권한을 주다, 허가하다이다. 고대 프랑스어 autoriser와 중세 라틴어 auctorizare를 거쳐 라틴어 auctor에서 왔고, 영어에는 14세기 후반에 들어왔다(Online Etymology Dictionary authorize, Merriam-Webster authorize. 원문 대조는 확인 필요). authorization은 그 명사형으로 허가, 권한 부여를 뜻한다.

공학적으로는 요청한 사용자가 그 자원에 접근하거나 그 동작을 할 권한이 있는지 판단하는 일이다. 일반 회원, 관리자처럼 역할을 나누고 역할마다 할 수 있는 일을 정해 두는 방식을 많이 쓴다.

출입증을 받아 건물에 들어온 사람이라도 서버실 문은 따로 허락받은 사람만 여는 것과 같다. 출입증 확인이 인증이고, 서버실 문 앞의 확인이 인가다.

<br/>

## 왜 알아야 할까
인가는 이름 때문에 인증과 자주 헷갈린다. HTTP 상태 코드 401의 이름은 Unauthorized지만 실제 뜻은 인증되지 않았다는 것이고, 인가에서 거절당했을 때는 403 Forbidden을 쓴다. Authorization 헤더도 이름은 인가지만 실제로 담는 것은 인증 정보다.

인가 검사는 서버에서 해야 한다. 화면에서 버튼을 숨기는 것만으로는 막을 수 없다. 사용자는 주소를 직접 치거나 요청을 직접 보낼 수 있기 때문이다. 그래서 로그인 테스트에서는 일반 회원으로 로그인한 채 관리자 페이지 주소를 직접 쳐 보거나, SSO로 권한이 없는 서비스를 열어 보는 식으로 인가를 확인한다. 로그아웃한 뒤 저장해 둔 주소로 들어가 보는 것은 로그인하지 않은 상태를 보는 것이라 인증 확인이다. 이때는 401이나 로그인 화면으로 보내는 것이 맞다.

<br/>

## 읽는 법
authorization은 오서라이제이션으로 읽는다. 강세는 za(제이)에 둔다(사전 원문 대조는 확인 필요). 줄여서 authz로 쓰기도 한다.

<br/>

## 이 용어가 나오는 노트
- [로그인 인증 테스트](../../../SoftwareTest/로그인%20인증%20테스트(Login%20and%20Authentication%20Testing)/README.md)는 인증과 인가를 구분하고, SSO 절에서 로그인은 되었지만 권한이 없는 서비스 접근을 인가 확인으로 다룬다
- [HTTP 메서드와 상태 코드](../../../CS_Basic/WEB/HTTP%20메서드와%20상태%20코드(HTTP%20Methods%20and%20Status%20Codes)/README.md)는 401과 403이 왜 헷갈리는지 다룬다
- [HTTP 헤더](../../../CS_Basic/WEB/HTTP%20헤더(HTTP%20Headers)/README.md)의 Authorization 절은 서버가 인증 정보로 누구인지 확인한 뒤 권한을 판단한다고 설명한다
- [API 테스트 체크리스트](../../../SoftwareTest/API%20테스트%20체크리스트(API%20Test%20Checklist)/README.md)는 인증은 됐지만 권한이 없는 요청에 403이 오는지 확인한다
- [BFF](../../../Architecture/BFF(Backend%20For%20Frontend)/README.md)는 클라이언트가 보낸 역할 값을 믿지 않고 서버에서 역할을 확인하는 이유를 다룬다
- [Server Actions 인가 누락](../../../Project/DataArts-Studio/Testea/04.[개발노트]Server%20Actions%20인가%20누락·Open%20Redirect·시크릿%20하드코딩/README.md)은 미들웨어에만 인가 검사를 두어 생긴 실제 결함을 기록한다
- [원격 코드 실행 사태 정리](../../../보안(Security)/원격%20코드%20실행%20사태%20정리(RCE%20Incidents%202025-2026)/README.md)는 결함이 인가 로직보다 먼저 도는 단계에 있어 인가 검사로 막지 못한 사례를 다룬다

[용어집 목차](../../README.md)
