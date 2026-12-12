## 콜백이란 ?
- 미리 넘겨 둔 함수를, 정해진 일이 일어났을 때 상대 쪽에서 불러 주는 것이다. 그렇게 넘기는 함수를 콜백 함수라고 한다
- GSAP에 `onComplete` 로 함수를 넘겨 두면 애니메이션이 끝나는 순간 GSAP이 그 함수를 부른다
- 비동기 작업이 끝난 뒤 할 일을 넘길 때 많이 쓰고, `map`, `sort` 에 넘기는 함수처럼 그 자리에서 바로 불리는 콜백도 있다

### 콜백 (Callback)
call back은 다시 전화하다라는 뜻이다. 용건을 남겨 두면 상대가 때가 됐을 때 전화를 걸어 준다.

공학적으로는 내가 직접 부르지 않고, 함수를 넘겨 두면 상대가 때를 봐서 불러 준다는 뜻이다. 미용실에 연락처를 남기고 "자리 나면 전화 주세요" 하는 것과 같다. 나는 계속 기다리지 않고 다른 일을 하다가, 자리가 나면 미용실이 전화를 건다. 언제 부를지는 미용실(GSAP, 브라우저)이 정하고, 전화를 받으면 할 일(콜백 함수)은 내가 미리 정해 둔다. 이 비유는 비동기 콜백에 해당한다.

<br/>

## 왜 알아야 할까
애니메이션이 끝나는 순간, 스크롤이 어떤 구간에 들어서는 순간, 서버 응답이 오는 순간은 코드를 쓰는 사람이 미리 알 수 없다. 그 순간에 할 일을 함수로 넘겨 두면 정확한 때에 실행된다. 다만 콜백 안에서 또 콜백을 넘기는 일이 겹치면 코드가 오른쪽으로 계속 밀려나는데, 이것을 콜백 헬(Callback Hell)이라고 한다. [프로미스](../프로미스(Promise)/README.md)를 쓰면 이 중첩을 위에서 아래로 나란히 놓인 코드로 바꿀 수 있다.

<br/>

## 읽는 법
callback은 콜백으로 쓰고 읽는다. 강세는 첫 음절 "콜"에 둔다(사전 원문 대조는 확인 필요).

<br/>

## 이 용어가 나오는 노트
- [시작과 끝에 스타일 바꾸기](../../../Libraries/GSAP/04_시작과%20끝에%20스타일%20바꾸기(Callbacks)/README.md)는 `onStart`, `onComplete` 와 ScrollTrigger 콜백을 다룬다
- [ScrollTrigger 기본](../../../Libraries/GSAP/09_ScrollTrigger%20기본(ScrollTrigger%20Basics)/README.md)의 콜백과 진행 상태 절은 `onUpdate`, `onToggle` 과 `self` 를 다룬다
- [비동기 코드 테스트](../../../Libraries/Jest/03_비동기%20코드%20테스트(Async%20Testing)/README.md)의 콜백을 사용한 테스트 절
- [프로미스](../../../JavaScript/프로미스(Promise)/README.md)의 콜백 헬 절
- [여러 요소에 ref 연결하기](../../../React/여러%20요소에%20ref%20연결하기(Refs%20for%20Multiple%20Elements)/README.md)는 요소가 화면에 붙고 떨어질 때 React가 불러 주는 ref 콜백을 다룬다
- [useMemo와 useCallback](../../../React/useMemo와%20useCallback(useMemo%20and%20useCallback)/README.md)은 props로 넘기는 콜백을 같은 함수로 유지하는 `useCallback` 을 다룬다

[용어집 목차](../../README.md)
