## 인증이란 ?
- 접속한 사람이나 기기가 자기가 주장하는 그 대상이 맞는지 확인하는 일이다
- 로그인이 대표적인 인증이다. 아이디로 누구인지 밝히고, 비밀번호 같은 증거로 그 주장이 맞음을 보인다
- 인증은 누구인지를 다룬다. 그 사람이 무엇을 할 수 있는지는 [인가](../인가(Authorization)/README.md)가 다룬다

### 인증 (Authentication)
authentic의 사전적 의미는 진짜인, 진본인이다. 고대 프랑스어 autentique와 중세 라틴어 authenticus를 거쳐 그리스어 authentikos(원본의, 진짜의)에서 왔다. 그 뿌리인 authentēs를 Merriam-Webster는 일을 저지른 사람, 주인으로 풀고, 스스로(autos) 행하는 사람으로 읽는 설명도 있다(Online Etymology Dictionary authentic, Merriam-Webster authentic. 원문 대조는 확인 필요). authenticate는 진짜임을 증명하다, authentication은 그 명사형이다.

공학적으로는 시스템에 들어오려는 쪽이 자기가 주장하는 그 사용자나 서버가 맞는지 확인하는 일이다. 사용자가 내미는 증거는 아는 것, 가진 것, 몸 자체로 나누는데, 이를 [인증 요소](../인증%20요소(Authentication%20Factor)/README.md)라고 한다. 로그인만 인증인 것은 아니다. HTTPS에서 브라우저가 인증서로 서버가 진짜인지 확인하는 것도 인증이다.

건물 출입구에서 경비원이 사원증 사진과 얼굴을 맞춰 보는 것과 같다. 경비원이 확인하는 것은 이 사람이 사원증의 주인이 맞는가 하나다.

<br/>

## 어떻게 동작할까
아이디와 비밀번호 로그인을 예로 들면 세 단계다.

1. 사용자가 아이디로 자신이 누구인지 밝힌다
2. 비밀번호 같은 증거를 함께 낸다
3. 서버가 저장해 둔 값과 맞춰 본다. 비밀번호는 그대로 두지 않고 비밀번호 전용 [해시](../../자료구조와%20알고리즘(Data%20Structures%20and%20Algorithms)/해시(Hash)/README.md)로 바꿔 저장해 두었다가, 입력값을 같은 방식으로 바꿔 비교한다

인증에 성공하면 서버는 요청마다 비밀번호를 다시 묻지 않도록 [세션](../세션(Session)/README.md)이나 [토큰](../토큰(Token)/README.md)으로 로그인 상태를 이어 간다. 그래서 로그인 테스트는 로그인하는 순간뿐 아니라 그 상태가 만료되고 끝나는 경로까지 본다.

<br/>

## 읽는 법
authentication은 어센티케이션으로 읽는다. 강세는 ca(케이)에 둔다(사전 원문 대조는 확인 필요). 줄여서 authn으로 쓰기도 한다.

<br/>

## 이 용어가 나오는 노트
- [로그인 인증 테스트](../../../SoftwareTest/로그인%20인증%20테스트(Login%20and%20Authentication%20Testing)/README.md)는 인증의 뜻과 로그인 인증 방식 12가지, 방식마다 QA가 확인할 것을 다룬다
- [HTTPS와 TLS](../../../CS_Basic/WEB/HTTPS와%20TLS(HTTPS%20and%20TLS)/README.md)는 TLS 통로가 갖춰야 할 성질 가운데 하나로 서버 인증을 다룬다
- [HTTP 메서드와 상태 코드](../../../CS_Basic/WEB/HTTP%20메서드와%20상태%20코드(HTTP%20Methods%20and%20Status%20Codes)/README.md)는 401과 403의 차이로 인증과 인가를 구분한다
- [HTTP 헤더](../../../CS_Basic/WEB/HTTP%20헤더(HTTP%20Headers)/README.md)의 Authorization 절은 이 헤더가 실제로 담는 것이 인증 정보라고 설명한다
- [API 테스트 체크리스트](../../../SoftwareTest/API%20테스트%20체크리스트(API%20Test%20Checklist)/README.md)는 인증 정보가 없거나 틀린 요청에 401이 오는지 확인한다
- [Playwright 인증 정보 저장하기](../../../SoftwareTest/Playwright/인증%20정보%20저장하기(Authentication%20State)/README.md)는 한 번 인증한 상태를 파일로 저장해 테스트마다 다시 쓰는 방법을 다룬다
- [원격 코드 실행 사태 정리](../../../보안(Security)/원격%20코드%20실행%20사태%20정리(RCE%20Incidents%202025-2026)/README.md)는 인증 없이 서버에서 코드를 실행할 수 있었던 사건을 다룬다

[용어집 목차](../../README.md)
