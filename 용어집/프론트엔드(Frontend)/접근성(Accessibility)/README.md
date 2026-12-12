## 접근성이란 ?
- 장애가 있거나 보조 기술을 쓰는 사람도 웹 페이지를 보고, 듣고, 조작할 수 있게 하는 성질이다
- 웹에 한정할 때는 웹 접근성(Web Accessibility)이라 하고, W3C의 WAI(Web Accessibility Initiative)가 관련 표준을 만든다
- HTML 요소를 의미에 맞게 쓰는 것이 기본이고, 그것으로 부족할 때 [ARIA](../ARIA(Accessible%20Rich%20Internet%20Applications)/README.md)로 정보를 덧붙인다

### 접근성 (Accessibility)
사전적 의미는 다가가기 쉬움, 이용하기 쉬움이다. accessible은 후기 라틴어 accessibilis(다가갈 수 있는)에서 왔고, 이 말은 accessus(다가감, 입구)와 accedere(다가가다)에서 나왔다(Online Etymology Dictionary accessible). access(접근)와 같은 뿌리다. 한자어 접근(接近)도 가까이 다가간다는 뜻이다.

공학적으로는 누구나 그 서비스에 다가가 쓸 수 있는 정도를 말한다. 눈으로 화면을 못 보는 사람, 마우스를 못 쓰는 사람, 움직임에 어지러움을 느끼는 사람도 같은 내용에 닿을 수 있어야 한다.

건물 입구의 경사로와 같다. 계단만 있으면 휠체어를 탄 사람은 들어갈 수 없다. 경사로를 두면 같은 입구로 누구나 들어간다.

<br/>

## 어떻게 동작할까
보조 기술은 화면의 픽셀보다는 주로 요소가 가진 정보를 읽는다. `<h2>` 는 따로 설정하지 않아도 "제목, 2수준"이라는 정보를 가지고, [화면 낭독기](../화면%20낭독기(Screen%20Reader)/README.md) 사용자는 이 정보로 제목만 골라 들으며 페이지 구조를 파악한다. `<div>` 로 같은 모양을 만들면 이 정보가 없어서 ARIA 속성을 직접 붙여야 한다.

Canvas는 그린 결과가 픽셀로만 남는다. 그래서 대체 정보(`<canvas>` 안의 대체 콘텐츠, 또는 `role="img"` 와 `aria-label`)를 따로 붙이지 않으면 화면 낭독기가 그림의 내용을 읽지 못한다.

움직임도 접근성 문제다. OS에서 동작 줄이기를 켠 사용자에게는 `prefers-reduced-motion` 설정을 읽어 배경 애니메이션을 멈추거나 느리게 할 수 있다. CSS 애니메이션은 미디어 쿼리로 읽고, Canvas처럼 자바스크립트로 돌리는 애니메이션은 `matchMedia` 로 읽는다.

<br/>

## 읽는 법
accessibility는 액세서빌리티로 읽는다. 강세는 넷째 음절 "빌"에 둔다(사전 원문 대조는 확인 필요). accessible은 액세서블이다.

<br/>

## 이 용어가 나오는 노트
- [div를 제목으로 만들기](../../../Markup_Style/웹%20접근성(Web%20Accessibility)/div를%20제목으로%20만들기(ARIA%20Heading)/README.md)는 화면 낭독기 사용자를 위해 `<h1>` ~ `<h6>` 를 먼저 써야 하는 이유를 다룬다
- [Canvas와 GSAP](../../../Markup_Style/Canvas/Canvas와%20GSAP(Canvas%20and%20GSAP)/README.md)의 렌더링 방식의 차이 절은 DOM 요소는 접근성 정보를 가지지만 Canvas에는 픽셀만 남는다는 점을 다룬다
- [Canvas 애니메이션 유형](../../../Markup_Style/Canvas/Canvas%20애니메이션%20유형(Canvas%20Animation%20Types)/README.md)의 고를 때 생각할 것 절은 동작 줄이기를 켠 사용자를 다룬다
- [같은 화면에서 주소만 바뀔 때](../../../프론트엔드(Frontend)/같은%20화면에서%20주소만%20바뀔%20때(URL%20Changes%20Within%20a%20Screen)/README.md)는 주소만 바뀌는 조작에서 포커스를 두는 곳과 결과 수 알림, 탭 패턴을 다룬다
- [되돌리기와 확인 대화 상자](../../../프론트엔드(Frontend)/되돌리기와%20확인%20대화%20상자(Undo%20and%20Confirmation%20Dialogs)/README.md)의 접근성 절은 되돌리기와 확인을 함께 다루는 WCAG 3.3.4, 3.3.6과 버튼 이름, 포커스 옮기기를 다룬다

[용어집 목차](../../README.md)
