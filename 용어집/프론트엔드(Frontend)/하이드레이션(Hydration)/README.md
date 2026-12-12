## 하이드레이션이란 ?
- 서버가 미리 만들어 보낸 HTML에 브라우저가 JavaScript를 연결해, 상호작용하는 화면으로 만드는 과정이다. React뿐 아니라 Vue, Svelte 같은 다른 라이브러리에서도 쓰는 말이다. 이 항목은 React를 기준으로 쓴다
- 링크 이동처럼 HTML만으로 되는 동작은 하이드레이션 전에도 된다. JavaScript로 붙인 클릭 처리는 하이드레이션이 끝나야 움직인다
- React Query에서는 서버가 보낸 캐시를 브라우저의 캐시에 다시 채우는 일을 같은 이름으로 부른다. 두 일은 다르다

### 하이드레이션 (Hydration)
사전적 의미는 수분 공급, 수화다. 마른 것에 물을 부어 되살리는 일이다. hydrate(물과 결합시키다)의 명사형이고, hydr-는 물을 뜻하는 그리스어 hydor에서 왔다. 화학에서 물과 결합한 물질을 뜻하는 명사 hydrate는 1800년 무렵 프랑스 화학자가 만든 말이다(Online Etymology Dictionary hydrate, Dictionary.com hydrate). 수분을 되찾게 한다는 뜻의 rehydrate는 1947년부터 쓰였다(Online Etymology Dictionary rehydrate).

공학적으로는 React가 서버에서 렌더링된 HTML에 컴포넌트의 로직을 붙여, 정적인 HTML을 상호작용하는 앱으로 바꾸는 일을 말한다(React 공식 문서 hydrateRoot).

전원 케이블을 꽂기 전의 진열용 텔레비전과 같다. 모양은 그대로 다 갖춰져 있지만 버튼을 눌러도 반응이 없다. 케이블을 꽂으면(하이드레이션) 모양은 바뀌지 않고 기능만 살아난다.

<br/>

## 어떻게 동작할까
[CSR과 SSR](../../../NextJS/CSR과%20SSR(CSR%20and%20SSR)/README.md) 노트에 따르면 Next.js App Router에서 처음 페이지를 열 때 브라우저는 세 단계를 거친다.
1. 받은 HTML로 움직이지 않는 미리보기 화면을 바로 보여 준다
2. RSC Payload(서버 컴포넌트의 렌더링 결과를 담은 React 전용 데이터)로 서버 컴포넌트와 클라이언트 컴포넌트의 트리를 맞춘다
3. JavaScript로 클라이언트 컴포넌트를 하이드레이션한다

React 공식 문서는 하이드레이션할 때 브라우저의 첫 [렌더링](../렌더링(Rendering)/README.md) 결과가 서버에서 만든 HTML과 같아야 한다고 적는다. 사용자는 JavaScript가 오기 전까지 서버 HTML을 보고 있는데, 갑자기 다른 내용이 나오면 안 되기 때문이다. 같은 문서는 둘이 다른 것을 버그로 보고 고치라고 한다. 개발 모드에서는 React가 불일치를 경고한다. React는 일부 하이드레이션 오류에서 스스로 복구하는데, 가까운 Suspense 경계까지를 브라우저에서 새로 렌더링하는 식이다. 좋으면 느려지는 데서 그치지만, 나쁘면 이벤트 처리기가 엉뚱한 요소에 붙을 수 있다. 속성이 다른 경우는 고쳐진다는 보장이 없다. 불일치의 흔한 원인은 렌더링 중에 `window` 같은 브라우저 전용 API를 쓰거나, 서버와 브라우저에서 다른 데이터를 그리는 것이다(React 공식 문서 hydrateRoot).

React Query의 하이드레이션은 이와 다르다. 서버가 `dehydrate` 로 말려 보낸 캐시를 브라우저가 `HydrationBoundary` 로 받아 [캐시](../../웹과%20네트워크(Web%20and%20Network)/캐시(Cache)/README.md)에 다시 채우는 일이다. 말린 것을 되살린다는 비유를 같이 쓸 뿐이다. 이때 캐시를 문자열로 바꿔 보내는 일은 [직렬화](../../프로그래밍%20기초(Programming%20Basics)/직렬화(Serialization)/README.md)다.

<br/>

## 읽는 법
hydration은 하이드레이션으로 쓰고 읽는다. 강세는 둘째 음절 dra(드레이)에 둔다(사전 원문 대조는 확인 필요). 동사 hydrate는 하이드레이트, 반대말 dehydrate는 디하이드레이트다.

<br/>

## 이 용어가 나오는 노트
- [CSR과 SSR](../../../NextJS/CSR과%20SSR(CSR%20and%20SSR)/README.md)은 Next.js App Router에서 첫 화면을 서버에서 만들고 브라우저에서 하이드레이션하는 흐름을 다룬다
- [클라이언트-서버 구조 프론트엔드 관점](../../../CS_Basic/클라이언트-서버%20구조%20프론트엔드%20관점(Frontend)/README.md)의 하이드레이션 절은 사전적 의미와 하이드레이션 전에 되는 동작과 안 되는 동작을 다룬다
- [SSR과 Hydration](../../../Libraries/ReactQuery/SSR과%20Hydration(SSR%20and%20Hydration)/README.md)은 React Query의 `dehydrate` 와 `HydrationBoundary` 로 캐시를 넘기는 흐름과, React의 하이드레이션과 다른 점을 다룬다

[용어집 목차](../../README.md)
