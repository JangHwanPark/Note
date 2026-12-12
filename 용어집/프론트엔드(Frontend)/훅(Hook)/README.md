## 훅이란 ?
- 함수 컴포넌트가 상태, 렌더링 사이의 기억, 부수 효과(Side Effect) 같은 React 기능을 가져다 쓰게 해 주는 함수다
- 이름이 `use` 로 시작한다. `useState`, `useRef`, `useMemo`, `useCallback`, `useEffect` 가 모두 훅이다
- 다른 훅을 불러 로직을 묶은 함수를 직접 만들 수 있고, 이것을 커스텀 훅(Custom Hook)이라고 한다

### 훅 (Hook)
사전적 의미는 갈고리, 낚싯바늘이다. 무언가를 걸어 끌어오는 도구다. 고대 영어 hoc(갈고리)에서 왔다(Online Etymology Dictionary hook).

공학적으로는 정해진 흐름 중간에 내 코드를 걸어 넣을 수 있게 열어 둔 자리를 넓게 훅이라고 부른다. React의 훅은 함수 컴포넌트가 [상태](../상태(State)/README.md)나 생명주기(Lifecycle) 같은 React 기능에 갈고리를 걸어 끌어다 쓴다는 뜻으로 붙은 이름이다.

번호 없는 옷걸이 고리가 벽에 줄지어 있는 것과 같다. 고리에는 이름표가 없어서 React는 몇 번째 고리인지 순서만 보고 물건을 꺼내 준다. 쓰는 순서가 바뀌면 남의 물건이 나온다.

<br/>

## 어떻게 동작할까
React 공식 문서(Rules of Hooks)는 훅을 컴포넌트나 커스텀 훅 본문의 최상위에서만 부르라고 한다. 반복문, 조건문, 중첩 함수, 이벤트 핸들러, 이른 `return` 뒤에서는 부르지 않는다.

`use` 는 예외다. 공식 문서(use)는 `use` 가 `useContext` 와 달리 `if` 같은 조건문과 `for` 같은 반복문 안에서도 부를 수 있다고 따로 밝힌다. 그래도 컴포넌트나 훅 안에서 불러야 하고, try/catch로 감쌀 수는 없다. `use` 가 React 19에서 들어왔다는 점은 확인 필요다.

React는 컴포넌트마다 훅이 불린 순서로 각 훅의 값을 찾는다. 첫 번째 `useState` 는 첫 칸, 두 번째 `useState` 는 둘째 칸 하는 식이다. 조건문 안에서 훅을 부르면 렌더링마다 순서가 달라져 엉뚱한 칸의 값을 꺼내게 된다. 옷걸이 비유에서 쓰는 순서가 바뀌어 남의 물건이 나오는 것과 같다.

```jsx
function useToggle(initial = false) {
  const [on, setOn] = useState(initial);
  const toggle = () => setOn((v) => !v);
  return [on, toggle];
}
```

위 커스텀 훅을 두 컴포넌트에서 부르면 상태를 함께 쓰는 것이 아니라 각자 자기 상태를 갖는다. 훅이 나누는 것은 상태를 만드는 로직이다.

<br/>

## 읽는 법
hook은 훅으로 쓰고 읽는다. oo가 짧은 "우" 소리라 "후크"가 아니라 "훅"에 가깝다(사전 원문 대조는 확인 필요).

<br/>

## 이 용어가 나오는 노트
- [컴포넌트 패턴](../../../React/컴포넌트%20패턴(Component%20Patterns)/README.md)의 커스텀 훅 절은 hook의 사전적 의미와, 렌더 프롭이나 HOC 대신 커스텀 훅으로 로직을 나누는 방법을 다룬다
- [useRef 훅](../../../React/useRef%20훅(useRef%20Hook)/README.md)은 렌더링과 상관없이 값을 기억하는 훅을 다룬다
- [useMemo와 useCallback](../../../React/useMemo와%20useCallback(useMemo%20and%20useCallback)/README.md)은 값과 함수를 기억하는 두 메모이제이션 훅을 다룬다
- [여러 요소에 ref 연결하기](../../../React/여러%20요소에%20ref%20연결하기(Refs%20for%20Multiple%20Elements)/README.md)는 `map()` 안에서 `useRef` 를 부를 수 없는 이유로 훅의 호출 순서를 든다

[용어집 목차](../../README.md)
