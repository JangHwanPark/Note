## API란 ?
- API(Application Programming Interface)는 프로그램끼리 서로의 기능을 쓰도록 정해 둔 약속된 접점이다
- 웹에서 API라고 하면 보통 HTTP 요청으로 서버의 기능과 데이터를 쓰는 접점을 말한다
- 쓰는 쪽은 상대 내부가 어떻게 만들어졌는지 몰라도, 정해진 요청을 보내면 정해진 모양의 응답을 받는다

### 인터페이스 (Interface)
inter(사이)와 face(면)가 합쳐진 말로, 두 물체가 맞닿는 면, 경계면이라는 뜻이다. Merriam-Webster는 이 단어가 처음 쓰인 때를 1882년으로 적는다(Merriam-Webster interface).

공학적으로는 서로 다른 두 부분이 만나 주고받는 자리를 말한다. 사람과 기계가 만나는 자리는 사용자 인터페이스(UI, User Interface)이고, 프로그램과 프로그램이 만나는 자리가 API다.

### 애플리케이션 프로그래밍 (Application Programming)
application은 응용 프로그램, programming은 프로그램을 짜는 일이다. API는 응용 프로그램을 짜는 사람이 다른 프로그램의 기능을 가져다 쓸 때 쓰는 접점이라는 뜻으로 풀 수 있다.

### API (Application Programming Interface)
식당 메뉴판과 같다. 손님은 주방에서 어떻게 요리하는지 몰라도 메뉴판에 있는 이름으로 주문하면 음식을 받는다. 메뉴판에 없는 것은 주문할 수 없고, 주방이 조리법을 바꿔도 메뉴 이름이 같으면 손님은 신경 쓰지 않아도 된다.

<br/>

## 왜 알아야 할까
API는 약속이라서, 한쪽이 마음대로 바꾸면 그 약속을 믿고 쓰던 쪽이 깨진다. 그래서 주소 짓는 법과 응답 모양을 일정하게 맞춰 두는 편이 좋은데, 웹 API에서 흔히 따르는 기준이 [REST API 설계 원칙](../../CS_Basic/WEB/REST%20API%20설계%20원칙(REST%20API%20Design%20Principles)/README.md)이다. 화면 하나가 여러 API를 불러야 할 때 그 사이에 [BFF](../BFF(Backend%20For%20Frontend)/README.md)를 두기도 한다.

<br/>

## 읽는 법
API는 글자를 하나씩 "에이피아이"라고 읽는다. 풀어 쓴 application programming interface는 애플리케이션 프로그래밍 인터페이스라고 읽는다. interface의 강세는 첫 음절 "인"에 둔다(사전 원문 대조는 확인 필요).

<br/>

## 이 용어가 나오는 노트
- [REST API 설계 원칙](../../CS_Basic/WEB/REST%20API%20설계%20원칙(REST%20API%20Design%20Principles)/README.md)은 API의 주소와 응답을 어떻게 짜는지 다룬다
- [클라이언트-서버 구조 프론트엔드 관점](../../CS_Basic/클라이언트-서버%20구조%20프론트엔드%20관점(Frontend)/README.md)은 API를 메뉴판에 빗대 설명한다
- [BFF](../../Architecture/BFF(Backend%20For%20Frontend)/README.md)는 여러 백엔드 API를 하나로 합치는 계층을 다룬다

[용어집 목차](../README.md)
