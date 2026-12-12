## 레이아웃이란 ?
- 여러 페이지가 함께 쓰는 화면 틀이다. 머리글, 메뉴, 바닥글처럼 페이지를 옮겨도 그대로 남는 부분을 담는다
- Next.js App Router에서는 `layout.tsx` 파일로 만들고, 그 아래 페이지가 `children` 자리에 들어간다
- 레이아웃은 페이지를 직접 렌더링하지 않고 Next.js가 렌더링한 결과를 `children` 으로 받기만 한다. 그래서 페이지에 props를 내려 주는 통로로는 쓸 수 없다
- 그 레이아웃을 함께 쓰는 페이지 사이를 이동할 때는 레이아웃이 다시 렌더링되지 않아 상태가 유지된다

### 레이아웃 (Layout)
사전적 의미는 배치, 구성이다. 동사구 lay out(펼쳐 놓다, 배치하다)이 명사가 된 말로, 배치라는 뜻의 명사로는 1852년 기록이 있다(Online Etymology Dictionary layout, Merriam-Webster layout). lay는 [레이어](../../아키텍처와%20설계(Architecture%20and%20Design)/레이어(Layer)/README.md)의 lay와 같은 놓다, 깔다다.

공학적으로는 화면의 요소를 어디에 어떻게 놓을지 정한 틀을 말한다. CSS에서는 요소 배치 방식 자체를 가리키고, Next.js에서는 여러 페이지를 감싸는 공통 틀 컴포넌트를 가리킨다.

액자와 같다. 액자는 그대로 두고 안의 그림만 바꿔 끼운다. 그림을 바꿀 때마다 액자를 새로 만들지 않는다.

<br/>

## 어떻게 동작할까
레이아웃은 페이지를 import하지도, 직접 렌더링하지도 않는다. Next.js가 URL에 맞는 페이지를 찾아 렌더링하고, 그 결과를 레이아웃의 `children` 자리에 끼워 넣는다.

```tsx
// app/dashboard/layout.tsx
export default function DashboardLayout({ children }: { children: React.ReactNode }) {
  return (
    <section>
      <header>대시보드</header>
      {children}
    </section>
  )
}
```

레이아웃이 받는 것은 `children`, `params`, 병렬 라우트를 쓸 때의 슬롯뿐이다. 페이지와 달리 `searchParams` 는 받지 않는다. Next.js 문서는 그 이유를, 공유 레이아웃은 그 아래 페이지 사이를 이동할 때 다시 렌더링되지 않아 값이 [스테일](../../웹과%20네트워크(Web%20and%20Network)/스테일(Stale)/README.md)로 남을 수 있기 때문이라고 설명한다. 일반 props를 넘길 수 없는 것도 같은 이유로 보이지만, 공식 문서가 직접 설명하지 않아 원본 노트도 추론으로 남겼다(확인 필요).

레이아웃에서 가져온 데이터를 아래 클라이언트 컴포넌트들이 써야 하면, 레이아웃에서 Context Provider로 감싸 넘길 수 있다. Next.js 문서의 스트리밍 가이드는 레이아웃에서 [프로미스](../../프로그래밍%20기초(Programming%20Basics)/프로미스(Promise)/README.md)를 만들어 Provider에 넘기고, 아래 컴포넌트가 `use()` 로 꺼내 쓰는 예를 보여 준다.

이동할 때마다 새로 마운트되는 틀이 필요하면 레이아웃 대신 `template.tsx` 를 쓴다. 템플릿은 경로 구간이 바뀔 때마다 새로 마운트된다.

<br/>

## 읽는 법
layout은 레이아웃으로 쓰고 읽는다. 강세는 첫 음절 "레이"에 둔다(사전 원문 대조는 확인 필요).

<br/>

## 이 용어가 나오는 노트
- [레이아웃과 props](../../../NextJS/레이아웃과%20props(Layout%20and%20Props)/README.md)는 레이아웃에서 페이지로 props를 넘길 수 없는 이유와 대신 쓰는 방법을 다룬다
- [페이지 전환 애니메이션](../../../NextJS/페이지%20전환%20애니메이션(Page%20Transition)/README.md)은 레이아웃이 다시 마운트되지 않아 `template.tsx` 를 쓰는 이유를 다룬다
- [SSR과 Hydration](../../../Libraries/ReactQuery/SSR과%20Hydration(SSR%20and%20Hydration)/README.md)은 prefetch를 레이아웃이 아니라 페이지에서 하는 이유를 다룬다

[용어집 목차](../../README.md)
