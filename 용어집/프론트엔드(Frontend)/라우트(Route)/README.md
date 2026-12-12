## 라우트란 ?
- 웹 앱에서 하나의 URL 경로와, 그 경로에 보여 줄 화면을 짝지은 것이다
- 요청이 들어오면 URL을 보고 어느 라우트로 보낼지 고르는 일을 라우팅(Routing), 그 일을 맡는 것을 라우터(Router)라고 한다
- Next.js App Router는 `app` 폴더 구조가 곧 라우트가 되는 파일 기반 라우팅을 쓴다

### 라우트 (Route)
사전적 의미는 길, 노선이다. 고대 프랑스어 rute를 거쳐 라틴어 rupta via에서 왔다. rupta는 rumpere(깨뜨리다)의 과거분사라서, 숲 같은 곳을 깨고 뚫어 낸 길이라는 뜻이다(Online Etymology Dictionary route, Merriam-Webster route).

공학적으로는 목적지까지 가는 길을 말한다. 네트워크에서는 데이터 묶음이 지나갈 경로이고, 웹 앱에서는 URL 경로 하나가 어느 화면으로 이어지는지를 말한다.

건물의 층별 안내판과 같다. 3층이라는 주소(URL)를 보면 그곳이 치과(화면)라고 정해져 있다.

<br/>

## 어떻게 동작할까
App Router에서는 `app` 아래 폴더가 대부분 URL의 경로 구간(route segment) 하나가 된다. 다만 폴더만 있어서는 그 경로가 열리지 않고, 안에 `page.tsx` 가 있어야 열린다(Next.js 문서 Project Structure). `app/dashboard/page.tsx` 는 `/dashboard` 에 보여 줄 페이지이고, 같은 폴더의 `layout.tsx` 는 그 구간과 아래 구간을 함께 감싸는 [레이아웃](../레이아웃(Layout)/README.md)이다.

```
app
 ┣ layout.tsx          // 모든 페이지를 감싸는 틀
 ┗ dashboard
   ┣ layout.tsx        // /dashboard 아래를 감싸는 틀
   ┗ page.tsx          // /dashboard 페이지
```

URL에 나타나지 않는 폴더도 있다. 묶기만 하는 `(group)` 폴더, 라우팅에서 빼는 `_private` 폴더, 병렬 라우트의 `@slot` 폴더다(Next.js 문서 Project Structure, Parallel Routes). 병렬 라우트(Parallel Routes)는 `@team` 처럼 `@` 로 시작하는 폴더로 만들고, 이 폴더를 슬롯이라 부른다. 슬롯은 부모 레이아웃에 `children` 과 함께 props로 들어간다.

라우트는 언제 렌더링되는지에 따라 정적 렌더링과 동적 렌더링으로 나뉜다. `next build` 결과에서 `○` 는 빌드할 때 미리 만든 정적 렌더링이고, `ƒ` 는 요청이 올 때마다 서버에서 만드는 동적 렌더링이다. 이와 별개로 동적 라우트(Dynamic Routes)라는 말도 있는데, 이것은 `[id]` 처럼 대괄호로 감싼 폴더로 URL의 한 구간을 값으로 받는 경로를 가리킨다. 이름이 비슷하지만 다른 말이다.

<br/>

## 읽는 법
route는 루트로도 라우트로도 읽는다. 미국 영어에서는 두 발음을 함께 쓰는 것으로 알려져 있다(사전 원문 대조는 확인 필요). 개발에서는 라우터(router)와 맞춰 라우트로 많이 쓰고, 이 레포도 라우트로 통일한다.

<br/>

## 이 용어가 나오는 노트
- [레이아웃과 props](../../../NextJS/레이아웃과%20props(Layout%20and%20Props)/README.md)는 App Router 레이아웃이 받는 값과 병렬 라우트의 슬롯을 다룬다
- [Next.js](../../../NextJS/README.md)는 폴더 구조가 곧 URL이 되는 파일 기반 라우팅을 소개한다
- [CSR과 SSR](../../../NextJS/CSR과%20SSR(CSR%20and%20SSR)/README.md)은 정적 경로와 동적 경로, 빌드 결과의 라우트 표시를 다룬다
- [페이지 전환 애니메이션](../../../NextJS/페이지%20전환%20애니메이션(Page%20Transition)/README.md)은 경로 구간이 바뀔 때 템플릿이 다시 마운트되는 조건을 다룬다
- [라우팅 테이블](../../../CS_Basic/Network/라우팅%20테이블(Routing%20Table)/README.md)은 네트워크에서 데이터 묶음의 길을 고르는 라우팅을 다룬다

[용어집 목차](../../README.md)
