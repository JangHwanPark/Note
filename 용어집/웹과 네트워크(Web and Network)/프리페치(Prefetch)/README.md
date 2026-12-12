## 프리페치란 ?
- 데이터가 실제로 필요해지기 전에 미리 가져와 두는 일이다
- 필요한 순간에 바로 꺼내 쓸 수 있어서 기다리는 시간이 줄어든다
- React Query의 `prefetchQuery` 는 데이터를 미리 받아 캐시에 넣고, Next.js의 `<Link>` 는 이동할 페이지를 미리 받아 둔다

### 프리페치 (Prefetch)
pre-는 미리, 앞서라는 뜻의 접두사다. fetch의 사전적 의미는 가서 가져오다이다. 고대 영어 fetian, feccan에서 왔고, 가져오다, 데려오다라는 뜻이었다(Online Etymology Dictionary fetch, Merriam-Webster fetch). 둘을 합친 prefetch는 미리 가서 가져오다라는 뜻이 된다(pre-를 붙인 뜻은 낱말 구성으로 본 것이다).

공학적으로는 앞으로 쓸 것으로 보이는 데이터나 코드를 요청하기 전에 받아 [캐시](../캐시(Cache)/README.md)에 넣어 두는 일을 말한다. CPU가 다음에 읽을 메모리를 미리 읽어 두는 것도 같은 이름으로 부른다.

식당에서 손님이 오기 전에 자주 나가는 재료를 창고에서 꺼내 조리대 옆에 두는 것과 같다. 주문이 들어오면 창고까지 가지 않고 바로 요리를 시작할 수 있다.

<br/>

## 어떻게 동작할까
`prefetchQuery` 는 브라우저에서도 쓴다. TanStack Query 문서는 버튼에 마우스를 올리거나 포커스가 갈 때 `prefetchQuery` 를 불러, 누르기 전에 데이터를 받아 두는 예를 보여 준다(TanStack Query 문서 Prefetching).

Next.js와 함께 쓸 때 서버에서 첫 화면 데이터를 받는 것은 그 쓰임 중 하나다. 첫 화면에 바로 보여야 하는 데이터는 서버 컴포넌트에서 `prefetchQuery` 로 미리 받는다. 받은 캐시를 브라우저로 넘기면, 브라우저의 `useQuery` 가 같은 `queryKey` 로 그 데이터를 꺼내 쓴다. 그래서 첫 화면에 데이터가 바로 나온다.

`prefetchQuery` 는 요청이 실패해도 예외를 던지지 않는다. 실패한 데이터는 브라우저로 넘어가지 않고, 브라우저의 `useQuery` 가 처음부터 다시 요청한다.

Next.js의 `<Link>` 는 화면에 보이면 그 경로를 미리 받아 둔다. 정적 경로는 전체를, 동적 경로는 `loading.tsx` 가 있는 구간까지만 받거나 건너뛴다. 이 동작은 프로덕션에서만 일어난다.

<br/>

## 읽는 법
prefetch는 프리페치로 쓰고 읽는다. 강세는 동사로 쓸 때 둘째 음절 "페치"에 둔다고 알려져 있다(사전 원문 대조는 확인 필요). fetch는 페치다.

<br/>

## 이 용어가 나오는 노트
- [React Query 요청 위치](../../../NextJS/React%20Query%20요청%20위치(Where%20to%20Fetch%20with%20React%20Query)/README.md)는 첫 화면 데이터를 `prefetchQuery` 로 서버에서 받는 기준을 다룬다
- [SSR과 Hydration](../../../Libraries/ReactQuery/SSR과%20Hydration(SSR%20and%20Hydration)/README.md)은 prefetch한 캐시를 `HydrationBoundary` 로 넘기는 흐름과 실패했을 때의 동작을 다룬다
- [CSR과 SSR](../../../NextJS/CSR과%20SSR(CSR%20and%20SSR)/README.md)의 페이지를 옮겨 다닐 때 절은 `<Link>` 의 prefetch를 다룬다

[용어집 목차](../../README.md)
