## 스테일이란 ?
- 캐시에 둔 데이터가 오래되어 그대로 믿기 전에 새로 확인해야 하는 상태다. 우리말로 오래된, 묵은이라고 옮긴다
- 반대는 신선한(fresh) 상태다. 스테일 데이터는 못 쓰는 것이 아니라, 그대로 믿기 전에 새로 확인해야 하는 데이터다
- 확인하는 순서는 도구마다 다르다. HTTP 캐시는 보통 서버에 먼저 확인하고 쓰고, React Query는 스테일 데이터를 먼저 보여 준 뒤 뒤에서 새로 가져온다
- React Query에서는 `staleTime` 이 지나면 데이터를 스테일로 본다. 기본값이 0이라 받자마자 스테일이 된다

### 스테일 (Stale)
사전적 의미는 신선하지 않은, 김빠진이다. 처음에는 오래 두어 맑고 독해진 맥주나 포도주를 가리켰고, 15세기 후반에 오래 두어 맛이 간 음식이나 빵을 뜻하게 됐다(Online Etymology Dictionary stale). 어디서 왔는지는 사전마다 설명이 다르다. 고대 프랑스어 estal, estaler 쪽으로 보는 설명(Online Etymology Dictionary, American Heritage Dictionary)과 중세 네덜란드어 stel 쪽으로 보는 설명(Merriam-Webster)이 있다.

공학적으로는 사본을 만든 뒤 원본이 바뀌었을 수 있어서, 사본을 그대로 믿을 수 없는 상태를 말한다. 정해 둔 시간이 지났거나, 누군가 낡았다고 표시하면 스테일이 된다.

식탁에 하루 지난 빵과 같다. 먹을 수는 있지만 새 빵을 사 와서 바꿔 두는 게 낫다.

<br/>

## 어떻게 동작할까
React Query는 스테일 데이터를 가진 쿼리를 아래 때에 백그라운드에서 다시 가져온다(TanStack Query 문서 Important Defaults).

- 같은 쿼리를 쓰는 컴포넌트가 새로 마운트될 때
- 창에 다시 포커스가 올 때
- 네트워크가 다시 연결될 때

다시 가져오는 동안에도 화면에는 스테일 데이터가 그대로 보인다. 새 데이터가 오면 바꿔 그린다. 묵은 것을 먼저 내주고 뒤에서 새로 확인하는 이 방식을 stale-while-revalidate라고 하며, Next.js의 시간 기반 [재검증](../재검증(Revalidation)/README.md)도 같은 생각을 쓴다.

Next.js 문서는 레이아웃이 `searchParams` 를 받지 않는 이유를 설명할 때도 이 말을 쓴다. 공유 레이아웃은 그 아래 페이지 사이를 이동할 때 다시 렌더링되지 않으므로, 받은 값이 스테일로 남을 수 있다는 것이다.

<br/>

## 읽는 법
stale은 스테일로 쓰고 읽는다. 한 음절 단어다(사전 원문 대조는 확인 필요). staleTime은 스테일 타임이다.

<br/>

## 이 용어가 나오는 노트
- [React Query 요청 위치](../../../NextJS/React%20Query%20요청%20위치(Where%20to%20Fetch%20with%20React%20Query)/README.md)는 스테일 데이터를 다시 가져오는 때와 `staleTime` 기본값을 다룬다
- [레이아웃과 props](../../../NextJS/레이아웃과%20props(Layout%20and%20Props)/README.md)는 레이아웃에서 값이 오래된 채 남는 문제를 다룬다
- [SSR과 Hydration](../../../Libraries/ReactQuery/SSR과%20Hydration(SSR%20and%20Hydration)/README.md)은 SSR에서 `staleTime` 을 0보다 크게 두는 이유를 다룬다
- [CSR과 SSR](../../../NextJS/CSR과%20SSR(CSR%20and%20SSR)/README.md)의 정적 렌더링 절은 stale-while-revalidate를 다룬다
- [HTTP 캐시](../../../CS_Basic/WEB/HTTP%20캐시(HTTP%20Caching)/README.md)의 fresh와 stale 절은 HTTP 응답의 신선함과 묵음을 다룬다

[용어집 목차](../../README.md)
