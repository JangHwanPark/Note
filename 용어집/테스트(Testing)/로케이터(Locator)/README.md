## 로케이터란 ?
- Playwright에서 페이지의 요소를 어떻게 찾을지 정해 둔 것이다. `page.getByRole('button', { name: '로그인' })` 이 돌려주는 값이 로케이터(Locator)다
- 클릭, 입력 같은 조작은 로케이터에서 한다. `page` 는 이동과 찾기를, 로케이터는 찾은 요소의 조작을 맡는다
- 로케이터는 만들 때 요소를 바로 찾지 않고, 조작하거나 확인하는 순간에 찾는다

### 로케이터 (Locator)
locate(위치를 찾아내다)에 -or(하는 것)가 붙은 말로, 위치를 찾아 주는 것이라는 뜻이다. locate는 라틴어 locare(두다, 자리 잡게 하다)에서 왔고, 그 뿌리는 locus(장소)다(Online Etymology Dictionary, loco-). 처음에는 어떤 자리에 두다라는 뜻이었고, 나중에 어떤 것이 놓인 자리를 알아내다라는 뜻이 됐다(뜻이 바뀐 과정은 확인 필요). 같은 뿌리에서 location(위치), local(지역의)이 나왔다.

공학적으로는 요소 자체가 아니라 요소를 찾는 방법을 담은 객체다. 친구 집의 주소가 아니라 "역 2번 출구로 나와 빵집 옆 파란 대문" 같은 찾아가는 길 안내와 같다. 건물(요소)이 다시 지어져도(화면이 다시 그려져도) 안내가 맞으면 다시 찾아갈 수 있다.

<br/>

## 왜 중요할까
테스트가 화면 변경에 얼마나 잘 버티는지는 로케이터를 무엇으로 고르느냐에 달려 있다. CSS 클래스처럼 디자인을 바꾸면 같이 바뀌는 것보다, 역할과 이름(`getByRole`)처럼 사용자가 보는 것으로 찾으면 덜 깨진다. 고르는 순서는 [Locator 우선순위](../../../SoftwareTest/Playwright/레퍼런스(Reference)/05_Locator%20우선순위(Locator%20Priority)/README.md)에 정리했다.

<br/>

## 읽는 법
locator는 로케이터로 쓰고 읽는다. 강세는 첫 음절 "로"에 두는 발음이 흔하고, "케이"에 두는 발음도 있다(사전 원문 대조는 확인 필요). 이 레포의 Playwright 노트는 Locator라고 영문으로 쓰는 경우가 많다.

<br/>

## 이 용어가 나오는 노트
- [page 객체 주요 메서드](../../../SoftwareTest/Playwright/레퍼런스(Reference)/04_page%20객체%20주요%20메서드(page%20Methods)/README.md)
- [Locator 우선순위](../../../SoftwareTest/Playwright/레퍼런스(Reference)/05_Locator%20우선순위(Locator%20Priority)/README.md)
- [Locator 공식 문서 링크](../../../SoftwareTest/Playwright/레퍼런스(Reference)/06_Locator%20공식%20문서%20링크(Locator%20Docs)/README.md)
- [POM 리팩토링](../../../SoftwareTest/Playwright/POM%20리팩토링(POM%20Refactoring)/README.md)

[용어집 목차](../../README.md)
