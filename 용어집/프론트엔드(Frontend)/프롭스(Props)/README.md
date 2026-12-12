## 프롭스란 ?
- React에서 부모 컴포넌트가 자식 컴포넌트에게 넘겨 주는 값이다
- 함수의 [인수](../../프로그래밍%20기초(Programming%20Basics)/인수(Argument)/README.md)처럼, 같은 컴포넌트라도 받은 props에 따라 다른 화면을 그린다
- 자식은 받은 props를 읽기만 하고 고치지 않는다. 값을 바꾸려면 넘겨 준 쪽이 바꿔서 다시 넘긴다

### 프롭스 (Props)
React의 props는 properties(속성)를 줄인 말로 설명한다(React 문서 원문 대조는 확인 필요). property의 사전적 의미는 고유한 성질, 자기 것이다. 컴포넌트 하나하나가 가진 성질 값이라는 뜻으로 이어진다.

곁가지로, 연극의 무대 소품을 뜻하는 prop도 properties의 줄임이다. 극장에서 쓰던 properties를 줄인 props가 1841년, 단수형 prop이 1898년부터 쓰였다(Online Etymology Dictionary prop). 같은 properties를 줄였지만 React의 props는 속성, 연극의 props는 소품이라는 다른 뜻이다.

공학적으로는 컴포넌트에 넘기는 속성 값 묶음을 말한다. JSX에서 `<Page role="admin" />` 처럼 HTML 속성을 쓰는 자리에 적고, 받는 쪽은 객체 하나로 받는다.

비유하면 연출가가 배우에게 건네는 대본 쪽지와 같다. 같은 배우라도 받은 쪽지에 따라 다른 대사를 한다. 배우는 쪽지를 읽기만 하고, 내용을 바꾸는 것은 건네준 연출가다.

<br/>

## 어떻게 동작할까
props는 부모가 자식을 직접 렌더링하면서 넘긴다.

```jsx
function Layout() {
  const role = 'admin'
  return <Page role={role} /> // Page를 직접 렌더링하며 props를 넘긴다
}
```

Next.js App Router의 레이아웃은 이런 부모가 아니다. 레이아웃은 페이지를 직접 렌더링하지 않고, Next.js가 이미 렌더링한 결과를 `children` 이라는 props로 받을 뿐이다. 그래서 레이아웃에서 페이지로 다른 props를 넘길 수 없다.

서버 컴포넌트가 클라이언트 컴포넌트에 props를 넘길 때는 값이 네트워크를 건너 브라우저로 가야 한다. 그래서 [직렬화](../../프로그래밍%20기초(Programming%20Basics)/직렬화(Serialization)/README.md)할 수 있는 값만 넘길 수 있다. 평범한 객체, 배열, 원시값, Date 등은 되지만 클래스 인스턴스와 함수(서버 함수 제외)는 안 된다.

<br/>

## 읽는 법
props는 프롭스로 쓰고 읽는다. 미국식으로는 o를 "아"에 가깝게 내어 프랍스처럼 들린다(사전 원문 대조는 확인 필요). 노트에서는 영어 그대로 props로 쓰는 경우가 많다.

<br/>

## 이 용어가 나오는 노트
- [레이아웃과 props](../../../NextJS/레이아웃과%20props(Layout%20and%20Props)/README.md)는 레이아웃에서 페이지로 props를 넘길 수 없는 이유를 다룬다
- [CSR과 SSR](../../../NextJS/CSR과%20SSR(CSR%20and%20SSR)/README.md)은 서버 컴포넌트를 `children` 같은 props로 받아 끼우면 서버 컴포넌트로 남는다는 점을 다룬다
- [DTO 설계 기준](../../../NextJS/DTO%20설계%20기준(DTO%20Strategy)/README.md)은 클라이언트 컴포넌트로 넘기는 props에 클래스 인스턴스를 쓸 수 없는 이유를 다룬다
- [컴포넌트 패턴](../../../React/컴포넌트%20패턴(Component%20Patterns)/README.md)은 props만 받아 화면을 그리는 컴포넌트를 다룬다
- [useMemo와 useCallback](../../../React/useMemo와%20useCallback(useMemo%20and%20useCallback)/README.md)은 props가 지난번과 같을 때 렌더링을 건너뛰는 `memo` 와, 함수 props를 `useCallback` 으로 유지하는 방법을 다룬다
- [배열 상태 다루기](../../../React/배열%20상태%20다루기(Array%20State)/README.md)는 상태 변경 함수를 props로 넘길 때의 타입을 다룬다

[용어집 목차](../../README.md)
