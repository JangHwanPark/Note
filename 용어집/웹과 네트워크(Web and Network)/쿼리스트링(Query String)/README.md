## 쿼리스트링이란 ?
- 주소(URL)에서 `?` 다음부터 `#` 앞까지의 부분이다. 같은 자원을 어떤 조건으로 달라고 할지 서버에 알린다
- 보통 `이름=값` 쌍을 `&` 로 이어 쓴다. `?q=키보드&page=2` 라면 검색어는 키보드, 2쪽이라는 뜻이다
- 이 밖에 화면 쪽에서도 쓴다. 검색어, 필터, 정렬, 페이지 번호처럼 새로 고침하거나 공유해도 되살아나야 하는 화면의 조건을 담는다

### 쿼리 (Query)
사전적 의미는 질문, 문의다. 라틴어 quaere(물어라)에서 왔다. quaere는 찾다, 묻다라는 뜻의 동사 quaerere의 명령형이다(Online Etymology Dictionary query, Merriam-Webster quaere).

공학적으로는 원하는 데이터를 달라고 묻는 요청을 말한다. 데이터베이스에 보내는 SQL 문도 쿼리라고 부른다.

### 스트링 (String)
사전적 의미는 끈, 실에 꿴 줄이다. 공학적으로는 글자를 한 줄로 꿰어 놓은 값, 곧 [문자열](../../프로그래밍%20기초(Programming%20Basics)/문자열(String)/README.md)이다. 쿼리스트링은 서버에게 묻는 질문을 주소에 문자열로 적어 붙인 것이다.

도서관 검색대에 내는 신청서와 같다. 어느 도서관(경로)인지는 그대로이고, 신청서 칸에 "소설, 2020년 이후"처럼 조건만 바꿔 적는다. 신청서를 복사해 친구에게 주면 친구도 같은 결과를 받는다.

<br/>

## 어떻게 동작할까
주소에 조건을 담으면 브라우저는 그 주소를 북마크하고, 공유하고, 새로 고침할 수 있다. 그래서 화면을 그릴 때도 쿼리스트링을 읽어 그리면, 버튼을 눌러 왔든 공유받은 주소로 처음 열었든 같은 화면이 나온다. 한글은 그대로 두지 않고 [퍼센트 인코딩](../../../CS_Basic/WEB/퍼센트%20인코딩(Percent-Encoding)/README.md)해서 넣는다.

자바스크립트에서는 `URLSearchParams` 로 읽고 쓴다. MDN은 생성자가 맨 앞의 `?` 하나를 떼어 내고, 없는 이름을 `get()` 으로 찾으면 `null` 을 돌려준다고 쓴다.

```js
const params = new URLSearchParams('?q=키보드&cat=input,audio&page=2');
console.log(params.get('q'));              // 키보드
console.log(params.get('cat').split(',')); // [ 'input', 'audio' ]
console.log(params.get('sort'));           // null
params.set('page', '1');
console.log(params.toString());            // q=%ED%82%A4%EB%B3%B4%EB%93%9C&cat=input%2Caudio&page=1
```

출력은 Node.js v22.23.5에서 실행해 확인했다. `toString()` 결과에서 키보드는 `%ED%82%A4...` 로 인코딩된다. 쉼표는 주소에 그대로 써도 되는 글자지만, `URLSearchParams` 는 HTML 폼이 값을 보내는 방식(폼 방식)을 따라 값을 적으므로 여러 값을 나누려고 쓴 쉼표도 `%2C` 로 바꾼다. 폼 방식은 띄어쓰기도 `%20` 이 아니라 `+` 로 적는다. 자세한 차이는 퍼센트 인코딩 노트에 있다.

페이지를 새로 불러오지 않고 쿼리스트링만 바꾸려면 [방문 기록](../방문%20기록(History)/README.md)의 `pushState` 나 `replaceState` 를 쓴다.

<br/>

## 읽는 법
query string은 쿼리 스트링으로 읽는다. 노트에서는 붙여서 쿼리스트링이라고 쓴다. query의 강세는 첫 음절 "쿼"에 둔다(사전 원문 대조는 확인 필요).

<br/>

## 이 용어가 나오는 노트
- [쿼리스트링](../../../CS_Basic/WEB/쿼리스트링(Query%20String)/README.md)은 쿼리스트링의 생김새와 규칙, 인코딩, 경로와 쿼리스트링 가운데 어디에 넣을지를 다룬다
- [같은 화면에서 주소만 바뀔 때](../../../프론트엔드(Frontend)/같은%20화면에서%20주소만%20바뀔%20때(URL%20Changes%20Within%20a%20Screen)/README.md)의 주소에 무엇을 담을까 절은 검색어, 필터, 정렬, 페이지 번호를 쿼리스트링에 담고 화면을 주소에서 그리는 방법을 다룬다
- [모아서 적용하는 필터](../../../프론트엔드(Frontend)/모아서%20적용하는%20필터(Batch%20Filters%20with%20an%20Apply%20Button)/README.md)는 적용을 누를 때만 쿼리스트링을 바꾸는 방식을 다룬다
- [가격 범위와 슬라이더 필터](../../../프론트엔드(Frontend)/가격%20범위와%20슬라이더%20필터(Price%20Range%20and%20Slider%20Filters)/README.md)의 적용할 때마다 기록 하나 절은 가격 범위를 `?min=...&max=...` 로 담는다
- [무한 스크롤과 더 보기 버튼](../../../프론트엔드(Frontend)/무한%20스크롤과%20더%20보기%20버튼(Infinite%20Scroll%20and%20Load%20More)/README.md)의 주소와 돌아오기 절은 몇 개까지 보았는지를 `?count=20` 처럼 주소에 남긴다

[용어집 목차](../../README.md)
