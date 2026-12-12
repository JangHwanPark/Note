## 컴포넌트란 ?
- 화면의 한 부분을 맡는, 다시 쓸 수 있는 UI 조각이다
- React에서는 JSX를 돌려주는 함수로 만든다. 버튼, 입력창, 카드처럼 작은 컴포넌트를 조립해 큰 화면을 만든다
- 부모 컴포넌트는 [프롭스](../프롭스(Props)/README.md)로 자식 컴포넌트에게 값을 넘긴다

### 컴포넌트 (Component)
사전적 의미는 구성 요소, 부품이다. 라틴어 componere(한데 모아 놓다)의 현재분사 componens에서 왔고, componere는 com-(함께)과 ponere(놓다)가 합쳐진 말이다(Online Etymology Dictionary component, Merriam-Webster component). 함께 놓여 전체를 이루는 것 하나라는 뜻이다.

공학적으로는 더 큰 시스템을 이루는, 따로 떼어 만들고 바꿔 끼울 수 있는 부분을 말한다. React에서는 화면을 이루는 부품 하나다.

레고 블록과 같다. 블록 하나하나는 따로 만들어져 있고, 같은 블록을 여러 곳에 끼워 큰 모양을 만든다.

<br/>

## 어떻게 동작할까
```jsx
function Greeting({ name }) {
  return <h1>안녕, {name}</h1>;
}

function App() {
  return (
    <>
      <Greeting name="철수" />
      <Greeting name="영희" />
    </>
  );
}
```

`Greeting` 은 한 번 만들어 두고 `App` 에서 두 번 쓴다. React는 `<Greeting />` 을 만나면 `Greeting` 함수를 불러 그 결과를 화면에 넣는다. 컴포넌트가 함수이기 때문에, [렌더링](../렌더링(Rendering)/README.md)될 때마다 함수 본문이 처음부터 다시 실행되고 그 안에서 만든 값과 함수도 새로 만들어진다. 대부분은 문제가 되지 않는다. 계산이 느리거나 새로 만든 값을 다른 곳에서 비교할 때는 [useMemo와 useCallback](../../../React/useMemo와%20useCallback(useMemo%20and%20useCallback)/README.md)이 필요해진다.

<br/>

## 읽는 법
component는 컴포넌트로 쓰고 읽는다. 강세는 둘째 음절 "포"에 둔다(사전 원문 대조는 확인 필요).

<br/>

## 이 용어가 나오는 노트
- [React](../../../React/README.md)의 컴포넌트 절은 컴포넌트의 뜻과 가장 작은 예를 다룬다
- [컴포넌트 패턴](../../../React/컴포넌트%20패턴(Component%20Patterns)/README.md)은 컴포넌트를 나누고 조립하는 다섯 가지 방식을 다룬다
- [UI 컴포넌트 만들기](../../../React/UI%20컴포넌트%20만들기(Building%20UI%20Components)/README.md)는 스텝퍼, 캐러셀 같은 부품 컴포넌트를 직접 만든다
- [useMemo와 useCallback](../../../React/useMemo와%20useCallback(useMemo%20and%20useCallback)/README.md)은 `memo` 로 감싸 렌더링을 건너뛰는 컴포넌트를 다룬다
- [프래그먼트](../../../React/프래그먼트(Fragment)/README.md)는 컴포넌트가 나란한 요소 여러 개를 돌려줄 때 묶는 방법을 다룬다

[용어집 목차](../../README.md)
