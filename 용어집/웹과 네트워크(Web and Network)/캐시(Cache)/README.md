## 캐시란 ?
- 한 번 가져온 데이터의 사본을 가까운 곳에 보관해 두고, 다음에 같은 데이터가 필요할 때 다시 쓰는 저장소다
- 원본을 다시 가져오는 시간을 줄이는 대신, 사본이 원본과 달라질 수 있다는 문제를 함께 안는다
- Next.js에서는 서버의 데이터 캐시, React Query에서는 브라우저 메모리에 있는 `QueryClient` 의 캐시처럼 어디에 두느냐에 따라 맡는 자리가 다르다

### 캐시 (Cache)
사전적 의미는 숨겨 둔 저장소다. 프랑스어 동사 cacher(숨기다)에서 왔다. 영어에서는 프랑스계 캐나다 사냥꾼들이 식량과 물건을 숨겨 두던 곳을 부르던 말에서 퍼졌고, 숨겨 두는 곳이라는 뜻의 명사로는 1797년 기록이 있다(Online Etymology Dictionary cache, Merriam-Webster cache).

공학적으로는 나중에 다시 쓸 데이터를 빨리 꺼낼 수 있는 곳에 따로 담아 둔 저장소를 말한다. 쓰는 쪽은 원본까지 가지 않고 숨겨 둔 저장소에서 꺼내 쓴다. CPU 캐시처럼 쓰는 쪽이 캐시가 있는지 몰라도 데이터를 빨리 받는 경우가 많아서, 숨겨 둔 저장소라는 뜻과 이어진다.

책상 위에 자주 보는 책 몇 권을 꺼내 두는 것과 같다. 책은 원래 서재 책장에 있지만, 매번 서재까지 가지 않고 책상에서 바로 집는다.

<br/>

## 어떻게 동작할까
Next.js는 서버에서 실행한 `fetch()` 결과를 서버의 데이터 캐시에 저장할지 요청마다 정하게 한다. `cache: 'force-cache'` 는 저장해 두고 다시 쓰고, `cache: 'no-store'` 는 저장하지 않는다. `cacheComponents` 를 켜지 않은 이전 방식 기준으로, Next.js 15부터는 따로 정하지 않으면 저장하지 않는다. 다만 페이지가 정적으로 렌더링되면 빌드할 때 가져온 값이 HTML에 들어간 채 남는다. 요청마다 새로 가져오려면 페이지가 동적 렌더링되어야 한다.

React Query는 `queryKey` 를 이름표로 서버 데이터를 `QueryClient` 의 캐시에 보관한다. 이 캐시는 브라우저 메모리 안의 자바스크립트 객체라서, HTTP 응답을 저장하는 브라우저의 HTTP 캐시와는 다른 것이다. 같은 키로 다시 부르면 보관해 둔 값을 먼저 내주고, 여러 컴포넌트가 그 값을 함께 쓴다.

React의 `cache` 는 이름은 같지만 쓰임이 좁다. 서버에서 한 요청을 렌더링하는 동안만 함수 결과를 기억해, 레이아웃과 페이지가 같은 함수를 불러도 한 번만 실행되게 한다. 입력별로 결과를 적어 두고 다시 쓰는 [메모이제이션](../../자료구조와%20알고리즘(Data%20Structures%20and%20Algorithms)/메모이제이션(Memoization)/README.md)에 가깝다.

<br/>

## 왜 알아야 할까
캐시는 빠른 대신 언제 새로 가져올지를 정해야 한다. 사본이 오래되면 화면에 옛 값이 보이기 때문이다. 그래서 캐시를 다루는 도구에는 [스테일](../스테일(Stale)/README.md)과 [재검증](../재검증(Revalidation)/README.md) 같은 말이 함께 따라온다. 서버의 캐시와 브라우저의 캐시가 따로 있다는 것을 알아야, Next.js의 `fetch` 와 React Query를 왜 같이 쓰는지가 보인다.

<br/>

## 읽는 법
cache는 캐시로 쓰고 읽는다. 돈을 뜻하는 cash와 소리가 같다(사전 원문 대조는 확인 필요). 캐쉬로 쓰기도 하지만 이 레포에서는 캐시로 통일한다.

<br/>

## 이 용어가 나오는 노트
- [React Query 요청 위치](../../../NextJS/React%20Query%20요청%20위치(Where%20to%20Fetch%20with%20React%20Query)/README.md)는 Next.js의 데이터 캐시와 React Query의 캐시가 맡는 자리를 나눈다
- [레이아웃과 props](../../../NextJS/레이아웃과%20props(Layout%20and%20Props)/README.md)는 React의 `cache` 로 레이아웃과 페이지가 같은 데이터를 한 번만 가져오는 방법을 다룬다
- [React Query](../../../Libraries/ReactQuery/README.md)의 캐시 절은 `queryKey` 와 `staleTime` 으로 캐시를 다루는 방식을 다룬다
- [TanStack Query 첫 기여 회고](../../../OpenSource/TanStack%20Query/README.md)는 컴포넌트 안에서 `new QueryClient()` 를 만들면 렌더링마다 캐시가 사라지는 문제를 다룬다
- [캐싱](../../../CS_Basic/캐싱(Caching)/README.md)은 캐시의 일반 개념과 메모리 계층을 다룬다
- [HTTP 캐시](../../../CS_Basic/WEB/HTTP%20캐시(HTTP%20Caching)/README.md)는 브라우저와 CDN이 응답을 저장하는 규칙을 다룬다
- [CSR과 SSR](../../../NextJS/CSR과%20SSR(CSR%20and%20SSR)/README.md)은 정적 렌더링 결과를 `revalidate` 주기로 다시 만드는 방식과, `fetch` 에 `cache: 'no-store'` 를 주면 동적 렌더링이 되는 점을 다룬다
- [모노레포](../../../Architecture/모노레포(Monorepo)/README.md)는 빌드 결과를 캐시해 바뀌지 않은 패키지를 다시 빌드하지 않는 Turborepo를 다룬다

[용어집 목차](../../README.md)
