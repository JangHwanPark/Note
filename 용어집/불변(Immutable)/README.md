## 불변이란 ?
- 한 번 만든 값을 바꿀 수 없는 성질이다. 반대는 가변(Mutable)이다
- 자바스크립트에서 문자열, 숫자 같은 원시 값은 불변이다. 그래서 문자열을 바꾼다는 것은 언제나 새 문자열을 만든다는 뜻이다

### 불변 (Immutable)
사전적 의미는 변하지 않음이다. 라틴어 immutabilis에서 왔고, in-(아님)과 mutabilis(변할 수 있는)가 합쳐진 말이다. mutabilis는 mutare(바꾸다)에서 나왔다(Merriam-Webster immutable). 돌연변이(mutation)도 mutare에서 나왔다(Online Etymology Dictionary mutation).

공학적으로는 만들어진 뒤 내용을 고칠 수 없는 값을 말한다. 인쇄된 책과 같다. 오타를 고치려면 그 쪽에 덧칠하는 게 아니라 고친 판을 새로 찍는다.

<br/>

## 어떻게 동작할까
```js
const s = 'hello';
s[0] = 'H';
console.log(s); // hello
```

문자열의 한 글자를 바꾸려 해도 원래 문자열은 그대로다. strict mode가 아닌 스크립트에서는 아무 일 없이 무시된다. strict mode(ES 모듈과 클래스 안은 자동으로 strict)에서는 `TypeError: Cannot assign to read only property '0' of string 'hello'` 가 난다. 이 문구는 Node.js v22.23.5에서 실행해 확인한 것이고, 다른 엔진(Firefox 등)에서는 문구가 다르다. 바꾼 결과가 필요하면 새 문자열을 만들어 변수에 다시 넣는다.

<br/>

## 왜 알아야 할까
불변 값은 여러 곳에서 함께 써도 누가 몰래 바꿀 걱정이 없다. 반대로 배열과 객체는 가변이라, `sort()` 처럼 원본을 바꾸는 메서드를 쓰면 같은 배열을 쓰던 다른 코드도 영향을 받는다. 메서드가 원본을 바꾸는지 새 값을 돌려주는지를 구분하는 기준이 이 성질이다.

<br/>

## 읽는 법
immutable은 이뮤터블로 읽는다. 강세는 둘째 음절 "뮤"에 둔다(사전 원문 대조는 확인 필요). mutable은 뮤터블이다.

<br/>

## 이 용어가 나오는 노트
- [문자열](../../JavaScript/문자열(String)/README.md)은 자르는 메서드가 원래 문자열을 고치지 않는 이유로 불변을 든다
- [알고리즘 문자열](../../Algorithm/문자열(String)/README.md)의 불변 절
- [배열](../../JavaScript/배열(Array)/README.md)의 원본 배열이 바뀐다 절은 가변인 배열의 경우를 다룬다

[용어집 목차](../README.md)
