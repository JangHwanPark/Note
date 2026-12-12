## 직렬화란 ?
- 메모리 안의 객체를 차례로 이어진 문자열이나 바이트로 바꾸는 일이다. 반대로 되돌리는 일은 역직렬화(Deserialization)다
- 객체를 파일에 저장하거나 네트워크로 보내려면 이렇게 한 줄로 늘어놓아야 한다
- React 서버 컴포넌트에서는 서버 컴포넌트가 클라이언트 컴포넌트에 넘기는 props가 브라우저로 가야 하므로, 직렬화할 수 있는 값만 넘길 수 있다. Next.js App Router도 이 규칙을 따른다

### 직렬화 (Serialization)
serial의 사전적 의미는 연속된, 차례로 이어지는이다. series(연속, 줄)에 -al이 붙은 말이고, series는 라틴어 serere(잇다, 엮다)에서 왔다(Online Etymology Dictionary serial, Merriam-Webster series). serialize는 차례로 늘어놓다, serialization은 그 명사형이다(serialize의 사전 어원은 확인 필요). 우리말 직렬(直列)도 곧게 한 줄로 늘어놓는다는 뜻이다.

공학적으로는 서로 가리키며 흩어져 있는 객체의 값을 한 줄의 데이터로 늘어놓아, 저장하거나 보낼 수 있게 만드는 일을 말한다.

가구를 이사할 때 분해해 상자에 납작하게 담는 것과 같다. 옮긴 뒤에는 설명서대로 다시 조립한다.

<br/>

## 어떻게 동작할까
자바스크립트에서 가장 흔한 직렬화는 `JSON.stringify` 다.

```js
const user = { id: "u1", role: "admin", greet() { return "hi" } };
const text = JSON.stringify(user);
console.log(text);        // {"id":"u1","role":"admin"}
console.log(typeof text); // string
const back = JSON.parse(text);
console.log(back.role);   // admin
```

Node.js v22.23.5에서 실행해 확인했다. 값은 [문자열](../문자열(String)/README.md)로 바뀌었다가 `JSON.parse` 로 다시 객체가 된다. 함수인 `greet` 는 문자열에 담기지 않아 사라졌다. JSON으로는 데이터만 옮길 수 있고 함수 같은 동작은 옮길 수 없다.

React 서버 컴포넌트에서 클라이언트 컴포넌트로 가는 props는 RSC Payload라는 React 전용 데이터 형식에 담겨 브라우저로 간다([CSR과 SSR](../../../NextJS/CSR과%20SSR(CSR%20and%20SSR)/README.md)의 첫 화면은 어떻게 만들어질까 절). 넘길 수 있는 값의 제한은 React 서버 컴포넌트의 규칙이다. 평범한 객체, 배열, 원시값, Date 등은 되지만 클래스 인스턴스는 안 된다(React 문서 `'use client'` 의 직렬화 가능한 타입).

<br/>

## 읽는 법
serialization은 시리얼라이제이션으로 읽는다. 강세는 "제이"에 둔다(사전 원문 대조는 확인 필요). serialize는 시리얼라이즈다.

<br/>

## 이 용어가 나오는 노트
- [레이아웃과 props](../../../NextJS/레이아웃과%20props(Layout%20and%20Props)/README.md)는 레이아웃에서 Context Provider로 넘기는 값이 직렬화할 수 있어야 한다는 점을 다룬다
- [DTO 설계 기준](../../../NextJS/DTO%20설계%20기준(DTO%20Strategy)/README.md)은 클래스 인스턴스를 클라이언트 컴포넌트에 넘길 수 없는 이유를 다룬다
- [SSR과 Hydration](../../../Libraries/ReactQuery/SSR과%20Hydration(SSR%20and%20Hydration)/README.md)은 `dehydrate` 한 캐시를 Next.js가 직렬화해 브라우저로 보내는 흐름을 다룬다
- [CSR과 SSR](../../../NextJS/CSR과%20SSR(CSR%20and%20SSR)/README.md)은 서버 컴포넌트의 렌더링 결과를 RSC Payload라는 데이터 형식에 담아 브라우저로 보내는 흐름을 다룬다
- [리액트 서버 컴포넌트 RCE](../../../보안(Security)/원격%20코드%20실행%20사태%20정리(RCE%20Incidents%202025-2026)/01_리액트%20서버%20컴포넌트%20RCE(React2Shell)/README.md)는 RSC 요청을 역직렬화하는 단계에서 코드 실행이 일어난 취약점을, [오라클 PeopleSoft와 EBS](../../../보안(Security)/원격%20코드%20실행%20사태%20정리(RCE%20Incidents%202025-2026)/04_오라클%20PeopleSoft와%20EBS(Oracle)/README.md)는 Java `XMLDecoder` 의 안전하지 않은 역직렬화를 다룬다

[용어집 목차](../../README.md)
