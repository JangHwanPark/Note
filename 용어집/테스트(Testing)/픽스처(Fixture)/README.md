## 픽스처란 ?
- 테스트가 시작되기 전에 미리 준비해 두고, 끝나면 정리해 주는 실행 환경이나 데이터다
- Playwright에서는 `page`, `context`, `browser` 같은 것이 픽스처다. 테스트 함수의 인수로 받아 바로 쓴다
- 준비와 정리를 테스트마다 직접 쓰지 않아도 된다. Playwright의 기본 `page`, `context` 픽스처는 테스트마다 새로 만들어지므로 테스트끼리 쿠키나 로그인 상태가 섞이지 않는다

### 픽스처 (Fixture)
사전적 의미는 고정된 설비, 붙박이 가구다. 집에 미리 설치되어 있어 들어가면 바로 쓰는 것을 말한다. fix(고정하다)와 같이 라틴어 fixus(고정된)에 뿌리를 둔 말이다(어원 세부는 확인 필요).

공학적으로는 테스트가 들어가자마자 쓸 수 있게 미리 설치해 둔 것을 말한다. 숙소에 들어가면 침대와 수건이 이미 준비되어 있고, 나가면 청소가 된다. 손님(테스트)은 준비와 정리를 신경 쓰지 않고 머무는 일(검증)에만 집중한다.

<br/>

## 테스트에서는
Playwright는 테스트 함수에서 구조 분해로 꺼낸 픽스처만 준비한다. `async ({ page }) => {}` 라고 쓰면 `page` 가 준비되고, 테스트가 끝나면 그 탭이 정리된다. `test.extend` 로 로그인된 페이지 같은 픽스처를 직접 만들 수도 있다. 이 동작은 [test 객체 API](../../../SoftwareTest/Playwright/레퍼런스(Reference)/02_test%20객체%20API(test%20API)/README.md) 노트에 정리했다.

<br/>

## 읽는 법
fixture는 픽스처로 쓰고 읽는다. 강세는 첫 음절 "픽"에 둔다. 끝의 ture는 "처"에 가까워 "픽스처"와 거의 같게 들린다(사전 대조는 확인 필요). Playwright 노트는 fixture라고 영문으로 쓴다.

<br/>

## 이 용어가 나오는 노트
- [page 객체 주요 메서드](../../../SoftwareTest/Playwright/레퍼런스(Reference)/04_page%20객체%20주요%20메서드(page%20Methods)/README.md)는 `page` 가 픽스처로 들어온다고 설명한다
- [test 객체 API](../../../SoftwareTest/Playwright/레퍼런스(Reference)/02_test%20객체%20API(test%20API)/README.md)
- [POM 리팩토링](../../../SoftwareTest/Playwright/POM%20리팩토링(POM%20Refactoring)/README.md)

[용어집 목차](../../README.md)
