## 재검증이란 ?
- 캐시에 저장해 둔 데이터가 아직 써도 되는지 다시 확인하고, 필요하면 새로 가져오는 일이다
- Next.js에서는 `revalidate` 로 정한 시간이 지나거나, `revalidateTag` 로 태그를 단 캐시를 오래된 것으로 표시할 때 일어난다
- 캐시를 쓰는 이득은 지키면서 데이터가 너무 낡지 않게 하려고 둔다

### 재검증 (Revalidation)
valid의 사전적 의미는 유효한, 효력이 있는이다. 라틴어 validus(강한, 효력 있는)에서 왔고, validus는 valere(강하다)에서 나왔다. validate(유효하게 하다, 확인하다)는 1640년대부터 쓰였다(Online Etymology Dictionary valid, Merriam-Webster validate). 여기에 re-(다시)가 붙은 revalidate는 다시 확인하다라는 뜻이고, revalidation은 그 명사형이다(re-를 붙인 뜻은 낱말 구성으로 본 것이다).

공학적으로는 캐시에 둔 사본이 아직 효력이 있는지 다시 따져 보는 일을 말한다. 방법은 도구마다 다르다. HTTP에서는 서버에 바뀌었는지 물어 확인하고, 바뀌지 않았으면 사본을 그대로 쓴다. Next.js와 React Query에서는 묻지 않고 새로 가져와 사본을 바꾼다.

가게 진열대의 우유와 같다. 기한이 지난 뒤 온 손님에게는 남은 우유를 일단 내주고, 그사이 새 우유를 들여와 다음 손님부터 새것을 준다.

<br/>

## 어떻게 동작할까
Next.js는 서버의 `fetch()` 에 재검증 방법을 두 가지 붙였다(`cacheComponents` 를 켜지 않은 이전 방식 기준).

```ts
// 60초가 지나면 다시 가져오기
await fetch(url, { next: { revalidate: 60 } });

// 태그를 달아 두고, 데이터가 바뀌면 revalidateTag('posts', 'max')로 이 태그의 캐시를 오래된 것으로 표시
await fetch(url, { next: { tags: ['posts'] } });
```

시간으로 재검증하면, 시간이 지난 뒤 들어온 요청에는 일단 예전 결과를 보내고 뒤에서 새로 만든다(stale-while-revalidate). 새 결과는 그다음 요청부터 보인다. 정적 페이지를 이렇게 주기적으로 다시 만드는 방식을 흔히 ISR(Incremental Static Regeneration)이라 부른다.

태그로 재검증하면 데이터를 바꾼 시점에 맞춰 캐시를 낡은 것으로 표시할 수 있다. Next.js 16에서 `revalidateTag` 는 두 번째 인수로 cacheLife 프로필(권장 `'max'`)을 받는다.

React Query에서는 같은 일을 무효화(invalidate)라고 부른다. `invalidateQueries` 로 쿼리를 오래된 것으로 표시하면, 화면에 쓰이고 있는 쿼리는 백그라운드에서 다시 가져온다(TanStack Query 문서 Query Invalidation).

<br/>

## 읽는 법
revalidation은 리밸리데이션으로 읽는다. 강세는 "데이"에 둔다(사전 원문 대조는 확인 필요). revalidate는 리밸리데이트다.

<br/>

## 이 용어가 나오는 노트
- [React Query 요청 위치](../../../NextJS/React%20Query%20요청%20위치(Where%20to%20Fetch%20with%20React%20Query)/README.md)는 `revalidate`, `revalidateTag`, `updateTag` 를 다룬다
- [CSR과 SSR](../../../NextJS/CSR과%20SSR(CSR%20and%20SSR)/README.md)의 정적 렌더링 절은 재검증 주기와 ISR을 다룬다
- [HTTP 캐시](../../../CS_Basic/WEB/HTTP%20캐시(HTTP%20Caching)/README.md)의 must-revalidate 절은 HTTP에서 재검증을 강제하는 지시어를 다룬다

[용어집 목차](../../README.md)
