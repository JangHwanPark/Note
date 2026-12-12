## ARIA란 ?
- HTML만으로는 의미를 전할 수 없는 화면을 위해, 요소의 역할, 상태, 이름을 보조 기술에 알려 주는 속성 모음이다
- W3C의 WAI-ARIA 명세가 정한다. `role` 속성과 `aria-` 로 시작하는 속성(`aria-level`, `aria-label` 등)이 여기에 속한다
- HTML 요소로 같은 의미를 낼 수 있으면 그쪽이 먼저다. ARIA는 그럴 수 없을 때 덧붙인다

### ARIA (Accessible Rich Internet Applications)
이름을 풀면 접근 가능한 풍부한 인터넷 애플리케이션이다. accessible은 다가갈 수 있는([접근성](../접근성(Accessibility)/README.md) 참고), rich는 기능이 많은, 풍부한이라는 뜻이다. 자바스크립트로 메뉴, 탭, 대화 상자처럼 기능이 많은 화면을 만드는 웹 애플리케이션도 보조 기술이 쓸 수 있게 하자는 뜻이 이름에 담겨 있다.

공학적으로는 HTML 요소에 붙이는 속성으로, 그 요소가 무엇이고 어떤 상태인지를 보조 기술에 알려 주는 표시다.

문에 덧붙이는 점자 안내판과 같다. `<h2>` 는 처음부터 안내판이 붙어 나오는 문이다. `<div>` 는 아무 표시 없는 문이라, 제목이라고 알리려면 안내판을 직접 붙여야 하고 잘못 붙이면 그대로 잘못 안내된다.

### 역할 (Role)
role의 사전적 의미는 배역, 역할이다. 프랑스어 rôle에서 왔는데, 원래 배우의 대사를 적은 두루마리 종이를 가리켰다(Online Etymology Dictionary role, Dictionary.com role). 영어 roll(두루마리)과 같은 뿌리다.

ARIA에서 `role` 은 요소가 화면에서 맡은 배역을 알린다. `role="heading"` 은 이 요소가 제목 배역이라는 뜻이다. 역할을 따로 주지 않으면 요소마다 기본 역할이 있다. `<div>` 는 generic, `<p>` 는 paragraph다.

<br/>

## 어떻게 동작할까
```html
<div role="heading" aria-level="2">새 소식</div>
```

`role="heading"` 으로 배역을 제목으로 정하고, `aria-level` 로 `<h2>` 와 같은 2수준이라고 알린다. React(TSX)의 타입 정의는 `aria-level` 에 숫자를 요구하므로 `aria-level={2}` 처럼 쓴다. `aria-level="2"` 처럼 문자열을 넣으면 TypeScript 타입 오류가 난다.

ARIA가 바꾸는 것은 보조 기술에 전하는 정보다. 모양은 바뀌지 않는다. 그래서 `<div>` 에 제목 역할을 줘도 글자 크기는 그대로이고, 반대로 `<div>` 를 크게 꾸며도 ARIA가 없으면 화면 낭독기에는 제목이 아니다.

`aria-label`, `aria-labelledby` 는 이름만 정하고 역할은 바꾸지 않는다. 그래서 제목을 만들지 못한다. 또 역할을 주지 않은 `<div>` 는 generic, `<p>` 는 paragraph 역할인데, WAI-ARIA 1.2는 이 두 역할에 이름을 붙이지 말라고 했다.

<br/>

## 읽는 법
ARIA는 글자를 하나씩 읽지 않고 아리아라고 읽는다(확인 필요).

<br/>

## 이 용어가 나오는 노트
- [div를 제목으로 만들기](../../../Markup_Style/웹%20접근성(Web%20Accessibility)/div를%20제목으로%20만들기(ARIA%20Heading)/README.md)는 ARIA의 뜻과 `role="heading"`, `aria-level`, `aria-label` 과 `aria-labelledby` 가 제목을 만들지 않는 이유를 다룬다
- [같은 화면에서 주소만 바뀔 때](../../../프론트엔드(Frontend)/같은%20화면에서%20주소만%20바뀔%20때(URL%20Changes%20Within%20a%20Screen)/README.md)는 결과 수를 알리는 `role="status"`, 탭의 `role="tablist"`, `aria-selected`, 페이지 링크의 `aria-current="page"` 를 다룬다
- [되돌리기와 확인 대화 상자](../../../프론트엔드(Frontend)/되돌리기와%20확인%20대화%20상자(Undo%20and%20Confirmation%20Dialogs)/README.md)의 포커스 절은 `<dialog>` 에 `role="alertdialog"` 와 `aria-labelledby`, `aria-describedby` 를 준 예를 다룬다

[용어집 목차](../../README.md)
