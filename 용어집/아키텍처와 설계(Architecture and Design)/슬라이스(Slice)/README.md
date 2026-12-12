## 슬라이스란 ?
- 사전적으로는 얇게 썬 한 조각이다
- FSD에서는 한 [레이어](../레이어(Layer)/README.md) 안을 비즈니스 [도메인](../도메인(Domain)/README.md)별로 나눈 폴더를 말한다. `user`, `study-room`, `auth` 같은 폴더가 슬라이스다
- pages, widgets, features, entities 네 레이어가 슬라이스를 가진다. app과 shared는 보통 슬라이스 없이 바로 [세그먼트](../세그먼트(Segment)/README.md)로 나눈다

### 슬라이스 (Slice)
사전적 의미는 얇게 썬 조각이다. 빵 한 조각, 피자 한 조각을 a slice라고 한다. 고대 프랑스어 esclice(쪼갠 조각)에서 왔고, 그 동사 esclicier는 쪼개다, 산산조각 내다라는 뜻이다(Online Etymology Dictionary slice, 원문 페이지는 직접 열지 못해 확인 필요).

공학적으로는 큰 것을 한 기준으로 잘라 낸 한 부분을 말한다. FSD라는 이름의 Feature-Sliced도 앱을 기능 단위로 잘라 둔다는 뜻이다. 레이어가 코드를 책임에 따라 가로로 자른다면, 슬라이스는 한 레이어를 도메인에 따라 세로로 자른다.

서랍장의 칸막이와 같다. 서랍 한 칸(레이어) 안을 칸막이로 양말, 속옷, 수건처럼 종류별로 나눠 두면 필요한 것을 한곳에서 찾는다.

<br/>

## 어떻게 동작할까
FSD에서는 같은 레이어의 슬라이스끼리 서로 가져다 쓰지 않는다. 예를 들어 `features/auth` 와 `features/study-room` 은 서로를 가져다 쓰면 안 된다. 두 기능을 함께 써야 하면 더 위 레이어(widgets나 pages)에서 조합한다. 그래서 한 슬라이스를 고치거나 지워도 같은 층의 다른 슬라이스가 깨지지 않는다.

<br/>

## 읽는 법
slice는 슬라이스로 쓰고 읽는다. 강세는 하나뿐인 음절에 있고, i는 "아이" 소리다.

<br/>

## 이 용어가 나오는 노트
- [FSD](../../../Architecture/FSD(Feature-Sliced%20Design)/README.md)의 슬라이스 절과 가져다 쓰는 규칙 절

[용어집 목차](../../README.md)
