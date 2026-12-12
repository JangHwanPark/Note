## 인터페이스란 ?
- 서로 다른 두 부분이 맞닿아 무언가를 주고받는 자리다
- 소프트웨어에서는 한쪽이 다른 쪽을 쓸 때 무엇을 넘기고 무엇을 돌려받는지 정해 둔 약속을 말한다
- 설계에서는 시스템을 어떤 덩어리로 나눌지([아키텍처](../아키텍처(Architecture)/README.md))와 함께, 덩어리끼리 어디서 어떻게 만날지(인터페이스)를 정한다

### 인터페이스 (Interface)
사전적 의미는 경계면, 접점이다. 두 물체나 공간이 맞닿아 이루는 면을 말한다. 기름과 물이 만나는 면이 그 예다(Merriam-Webster interface). inter-(사이)와 face(면)를 합친 말로, 19세기 후반에 처음 쓰였다. Merriam-Webster는 1882년, Online Etymology Dictionary는 1874년(확인 필요)으로 적는다. 컴퓨터에서 쓰는 뜻은 1960년대에 퍼졌다(Online Etymology Dictionary interface).

공학적으로는 독립된 두 시스템이 만나 서로 작용하고 소통하는 자리를 말한다(Merriam-Webster interface). 두 물체 사이의 면이라는 원래 뜻이 이어진다. 한쪽은 접점 너머가 어떻게 생겼는지 몰라도, 접점에 정해 둔 대로만 주고받으면 된다.

방과 방을 잇는 문과 같다. 문의 위치와 크기가 그대로면 옆방 가구를 바꿔도 이쪽 방은 고칠 것이 없다.

<br/>

## 왜 알아야 할까
인터페이스를 미리 정해 두면 여러 사람이 각자 맡은 부분을 따로 만들고 나중에 맞출 수 있다. [설계](../../../CS_Basic/설계(Design)/README.md) 노트가 설계를 미리 하는 이유 중 하나로 드는 것이 이것이다. 반대로 코드를 다 쓴 뒤 인터페이스를 바꾸면, 그 인터페이스를 쓰는 모든 곳을 함께 고쳐야 한다.

같은 말이 자리마다 조금씩 다른 것을 가리킨다.
- 프로그램끼리 기능을 쓰도록 정해 둔 인터페이스는 [API](../API(Application%20Programming%20Interface)/README.md)라고 부른다
- 사람이 프로그램을 쓰는 화면은 사용자 인터페이스(UI, User Interface)라고 부른다
- TypeScript에서는 객체가 어떤 모양이어야 하는지 적는 문법 이름이 `interface` 다

모두 두 쪽이 만나는 자리의 약속이라는 점은 같다.

<br/>

## 읽는 법
interface는 인터페이스로 쓰고 읽는다. 강세는 첫 음절 "인"에 둔다(사전 원문 대조는 확인 필요). face는 얼굴의 페이스와 같은 말이다.

<br/>

## 이 용어가 나오는 노트
- [설계](../../../CS_Basic/설계(Design)/README.md)는 설계의 정의에 나오는 아키텍처와 인터페이스를 방과 문에 빗대 설명한다
- [클라이언트-서버 구조 프론트엔드 관점](../../../CS_Basic/클라이언트-서버%20구조%20프론트엔드%20관점(Frontend)/README.md)의 API 절은 인터페이스의 사전적 의미를 경계면, 접점으로 풀이한다
- [REST API 설계 원칙](../../../CS_Basic/WEB/REST%20API%20설계%20원칙(REST%20API%20Design%20Principles)/README.md)은 REST의 핵심인 균일한 인터페이스(Uniform Interface)를 다룬다
- [제네릭](../../../TypeScript/제네릭(Generics)/README.md)의 제네릭 인터페이스 절은 TypeScript `interface` 에 타입 매개변수를 붙이는 예를 다룬다

[용어집 목차](../../README.md)
