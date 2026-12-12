## 의존성 배열이란 ?
- `useEffect`, `useMemo`, `useCallback` 같은 훅에 두 번째 인수로 넘기는 배열이다. 그 훅이 안에서 쓰는 값을 적는다
- React는 렌더링할 때마다 배열의 값을 지난번 값과 하나씩 비교한다. 모두 같으면 effect(`useEffect` 에 넘긴 함수)를 다시 실행하지 않거나, 기억해 둔 값과 함수를 그대로 돌려준다
- 하나라도 바뀌면 effect를 다시 실행하거나, 값과 함수를 새로 만든다

### 의존성 (Dependency)
depend의 사전적 의미는 기대다, 달려 있다이다. 라틴어 dependere(아래로 매달리다)에서 왔고, de-(아래로)와 pendere(매달리다)가 합쳐진 말이다(Online Etymology Dictionary depend, Merriam-Webster depend). dependency는 그 명사형으로, 무언가에 매달려 있음이라는 뜻이다.

공학적으로는 어떤 것이 제대로 동작하려면 다른 것이 필요할 때, 그 필요한 것을 의존성이라고 한다. 의존성 배열에 적는 값은 이 계산이나 effect가 매달려 있는 값이다.

### 배열 (Array)
array의 사전적 의미는 정렬, 배치, 죽 늘어선 것이다. 앵글로프랑스어 arraier(정돈하다, 배치하다)에서 왔다(Merriam-Webster array). 공학적으로는 값을 순서대로 늘어놓은 자료 구조다.

### 의존성 배열 (Dependency Array)
의존성 배열은 이 훅이 매달려 있는 값을 차례로 적어 둔 목록이다.

냉장고 칸마다 붙인 재료 꼬리표와 같다. 요리사는 지난번 요리에 쓴 재료 봉지를 꼬리표로 기억해 둔다. 이번에도 같은 봉지면 지난번 요리를 그대로 내고, 내용물이 똑같은 재료라도 새 봉지로 바뀌었으면 다시 만든다.

<br/>

## 어떻게 동작할까
React는 의존성을 지난 렌더링의 값과 자리마다 `Object.is` 로 비교한다(React 공식 문서 useEffect, useMemo). 아래는 그 비교를 흉내 낸 코드다. React 내부 코드가 아니라 비교 방식만 보여 준다.

```js
function depsChanged(prev, next) {
  return prev.length !== next.length || next.some((d, i) => !Object.is(d, prev[i]));
}

const list = [3, 1, 2];
console.log(depsChanged([list], [list]));       // false (같은 배열)
console.log(depsChanged([list], [[...list]]));  // true (내용은 같아도 새 배열)
console.log(depsChanged([5, 'a'], [5, 'a']));   // false (원시 값은 값으로 비교)
```

Node.js v22.23.5에서 실행해 위 결과를 확인했다. 흉내 코드의 첫 검사는 개수를 비교한다. React에서는 의존성 개수가 렌더링마다 같아야 하고, 달라지면 경고를 낸다(React 공식 문서 useEffect). React 19.2.0 개발 빌드에서 `[1]` 을 `[1, 2]` 로 바꿔 보니 `The final argument passed to useEffect changed size between renders.` 로 시작하는 경고가 나왔다. 객체, 배열, 함수는 내용이 같아도 새로 만들면 다른 것으로 본다. 그래서 렌더링마다 새로 만드는 객체나 함수를 의존성에 넣으면 매번 바뀐 것으로 보인다. 이 비교의 뜻은 [동일성](../../프로그래밍%20기초(Programming%20Basics)/동일성(Identity)/README.md)의 자바스크립트 절에 정리했다.

`useEffect` 는 배열을 어떻게 넘기느냐에 따라 실행 시점이 달라진다(React 공식 문서 Synchronizing with Effects).

| 넘긴 것 | effect가 실행되는 때 |
| --- | --- |
| 배열을 넘기지 않음 | 매 렌더링 뒤 |
| 빈 배열 `[]` | 처음 화면에 붙었을 때(마운트) 한 번 |
| `[a, b]` | 마운트 때, 그리고 `a` 나 `b` 가 지난 렌더링과 달라졌을 때 |

StrictMode(엄격 모드)를 켠 개발 환경에서는 마운트 직후 effect를 한 번 정리하고 다시 실행한다. 그래서 빈 배열이어도 두 번 실행된 것처럼 보이고, 배포 빌드에서는 한 번이다(React 공식 문서 useEffect).

<br/>

## 왜 알아야 할까
의존성 배열이 틀리면 두 가지 문제가 생긴다. 쓰는 값을 빠뜨리면 그 값이 바뀌어도 effect가 다시 돌지 않아, 오래된 값을 쓰는 버그가 생긴다. 반대로 렌더링마다 새로 만드는 함수나 객체를 넣으면 effect가 매번 다시 돈다. 뒤쪽 경우를 막는 방법이 [useMemo와 useCallback](../../../React/useMemo와%20useCallback(useMemo%20and%20useCallback)/README.md)으로 그 값을 기억해 두거나, 함수를 effect 안으로 옮기는 것이다.

<br/>

## 읽는 법
dependency는 디펜던시, array는 어레이로 읽는다. 강세는 dependency는 둘째 음절 "펜"에, array는 둘째 음절 "레이"에 둔다(사전 원문 대조는 확인 필요). 줄여서 deps(뎁스)라고 쓰기도 한다.

<br/>

## 이 용어가 나오는 노트
- [useMemo와 useCallback](../../../React/useMemo와%20useCallback(useMemo%20and%20useCallback)/README.md)은 의존성이 같으면 값과 함수를 다시 쓰는 방식과, `useEffect` 의존성에 함수가 들어갈 때의 문제를 다룬다
- [스크롤 애니메이션](../../../React/스크롤%20애니메이션(Scroll%20Animation)/README.md)은 빈 의존성 배열을 준 `useEffect` 에서 마운트 때 IntersectionObserver를 만드는 예를 다룬다

[용어집 목차](../../README.md)
