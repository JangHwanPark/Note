## 메서드란 ?
- 객체에 딸린 함수다. `'Hello'.toUpperCase()` 처럼 값 뒤에 점을 찍고 부른다
- 그 객체가 할 줄 아는 동작이라고 보면 된다. 문자열에는 자르기, 대문자로 바꾸기 같은 메서드가 있다
- HTTP에서도 메서드라는 말을 쓰는데, 거기서는 요청이 무엇을 하려는지 나타내는 GET, POST 같은 이름을 말한다

### 메서드 (Method)
사전적 의미는 방법, 방식이다. 라틴어 methodus를 거쳐 그리스어 methodos에서 왔고, meta-(뒤따라)와 hodos(길)가 합쳐진 말이다(Online Etymology Dictionary method, Merriam-Webster method). 길을 따라간다는 뜻에서 어떤 일을 하는 정해진 길, 방법이라는 뜻이 되었다.

공학적으로는 어떤 객체를 다루는 정해진 방법을 그 객체에 붙여 둔 함수를 말한다. 함수가 혼자 있는 도구라면, 메서드는 그 물건에 달린 버튼이다. 세탁기의 시작 버튼을 누르면 그 세탁기가 돈다.

<br/>

## 어떻게 동작할까
`str.substring(0, 5)` 에서 `str` 은 메서드를 부르는 대상이고, `substring` 이 메서드, 괄호 안이 [인수](../인수(Argument)/README.md)다. 문서에서 `String.prototype.substring` 이라고 쓰는 것은 이 메서드가 모든 문자열이 함께 쓰는 원형(prototype)에 들어 있다는 뜻이다. 클래스로 만든 객체의 메서드도 같은 방식으로 원형에 한 번만 들어 있다. 버튼 비유와 달리, 메서드는 객체마다 따로 복사되어 붙어 있지 않다.

```js
const s = 'Hello';
console.log(s.toUpperCase(), s); // HELLO Hello (원래 문자열은 그대로)
```

<br/>

## 읽는 법
method는 메서드로 쓰고 읽는다. 강세는 첫 음절 "메"에 둔다(사전 원문 대조는 확인 필요). 둘째 음절의 o가 약하게 "어"에 가깝게 소리 나서 메서드로 쓴다. 철자대로 "메소드"라고도 흔히 쓴다. 표준국어대사전 표기는 메서드다(확인 필요).

<br/>

## 이 용어가 나오는 노트
- [문자열](../../../JavaScript/문자열(String)/README.md)은 문자열을 자르는 두 메서드를 다룬다
- [클래스](../../../JavaScript/클래스(Class)/README.md)의 메서드 절은 메서드가 prototype에 한 번만 있다는 점을 다룬다
- [HTTP 메서드와 상태 코드](../../../CS_Basic/WEB/HTTP%20메서드와%20상태%20코드(HTTP%20Methods%20and%20Status%20Codes)/README.md)는 HTTP의 메서드를 다룬다

[용어집 목차](../../README.md)
