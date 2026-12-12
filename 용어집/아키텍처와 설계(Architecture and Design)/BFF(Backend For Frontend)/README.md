## BFF란 ?
- BFF(Backend For Frontend)는 특정 프론트엔드 화면이나 플랫폼(웹, 모바일, 관리자 등) 하나만을 위해 두는 전용 백엔드 계층이다
- 여러 백엔드 [API](../API(Application%20Programming%20Interface)/README.md)를 대신 불러 합치고, 그 화면이 쓰기 편한 모양으로 바꿔 내려준다

### 프론트엔드와 백엔드 (Frontend, Backend)
front는 앞, back은 뒤, end는 끝이다. 프론트엔드는 사용자와 맞닿는 앞쪽 끝, 백엔드는 사용자 눈에 보이지 않는 뒤쪽 끝이다.

공학적으로 프론트엔드는 브라우저나 앱에서 화면을 그리고 사용자 입력을 받는 부분이고, 백엔드는 서버에서 데이터를 저장하고 처리하는 부분이다.

### BFF (Backend For Frontend)
말 그대로 프론트엔드를 위한 백엔드다. 보통 백엔드는 여러 화면이 함께 쓰는 API를 제공하는데, BFF는 그 프론트엔드(예: 웹, 모바일 앱)가 필요로 하는 모양에 맞춘 API를 제공한다. Newman은 사용자 경험 하나에 BFF 하나를 두라는 지침을 소개한다.

식당에서 단체석 손님만 맡는 전담 직원과 같다. 손님(브라우저)은 전담 직원에게 한 번 주문하고, 직원은 주방의 여러 파트(백엔드 API)에 나눠 전한 뒤 그 테이블에 맞게 한 상으로 차려 낸다.

<br/>

## 어떻게 동작할까
대시보드 위젯 세 개를 그리려면 원래 API를 세 번 불러야 한다. BFF를 두면 브라우저는 BFF를 한 번만 부르고, BFF가 서버 안에서 세 API를 불러 결과를 하나로 묶어 돌려준다. 백엔드 응답 모양이 바뀌어도 BFF만 고치면 되므로 화면 코드가 덜 흔들린다.

Sam Newman은 2015년 글 "Pattern: Backends For Frontends"에서 이 방식을 정리했다. 그는 이 방식을 REA와 SoundCloud에서 보았고, 이름은 SoundCloud 출신 Phil Calçado에게서 왔다고 적었다(이 글 밖의 출처는 확인 필요).

<br/>

## 읽는 법
BFF는 글자를 하나씩 "비에프에프"라고 읽는다. 풀어 쓴 backend for frontend는 백엔드 포 프론트엔드라고 읽는다. frontend는 외래어 표기법대로 쓰면 프런트엔드이고, 이 레포의 노트는 프론트엔드로 쓴다. 영어 채팅에서 BFF는 best friend forever(절친)의 줄임말로도 흔히 쓰여, 검색할 때는 Backends For Frontends로 찾는 편이 낫다.

<br/>

## 이 용어가 나오는 노트
- [BFF](../../../Architecture/BFF(Backend%20For%20Frontend)/README.md)는 Next.js Route Handler로 BFF를 만든 경험과 성능, 비용을 다룬다
- [아키텍처 종류](../../../Architecture/아키텍처%20종류(Architecture%20Types)/README.md)는 BFF를 서비스와 시스템 구조로 분류한다

[용어집 목차](../../README.md)
