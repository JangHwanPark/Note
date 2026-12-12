## 이징이란 ?
- 애니메이션이 진행되는 동안 빠르기가 어떻게 바뀌는지를 정하는 것이다
- 처음에 천천히 출발해 빨라지거나(ease-in), 빠르게 출발해 천천히 서거나(ease-out), 둘 다 하는(ease-in-out) 식으로 고른다. GSAP에서는 이름 뒤에 `.in`, `.out`, `.inOut` 을 붙인다
- GSAP에서는 트윈에 `ease: "power2.out"` 처럼 이름을 넘겨 정한다

### 이징 (Easing)
ease의 사전적 의미는 편함, 완화다. 동사로는 누그러뜨리다, 살살 움직이다이다. easing은 그 명사형이다.

애니메이션에서는 움직임의 처음이나 끝을 누그러뜨려 갑자기 출발하거나 서지 않게 하는 것을 말한다. 지금은 넓게 쓰여 빠르기의 변화를 정하는 함수 전체를 이징이라고 부른다. 일정한 빠르기로만 움직이는 것은 linear(선형) 또는 GSAP에서 `"none"` 이다.

자동차 운전과 같다. 같은 거리를 가도 출발할 때 가속 페달을 천천히 밟고 설 때 브레이크를 서서히 밟으면 부드럽게 느껴진다. 이징은 그 가속과 감속의 모양이다.

<br/>

## 왜 알아야 할까
같은 거리, 같은 시간이어도 이징에 따라 느낌이 완전히 달라진다. 현실의 물체는 갑자기 최고 속도로 출발하거나 갑자기 서지 않기 때문에, 이징이 없으면 움직임이 기계처럼 보인다. 반대로 스크롤 양에 애니메이션을 묶는 [스크럽](../스크럽(Scrub)/README.md)에서는 손으로 조종하는 느낌을 내려고 일부러 `ease: "none"` 을 쓰기도 한다.

<br/>

## 읽는 법
easing은 이징으로 쓰고 읽는다. ease는 "이즈"이고 s가 z 소리라 "이싱"이 아니라 "이징"이다. ease-in은 이즈 인, ease-out은 이즈 아웃이라고 읽는다.

<br/>

## 이 용어가 나오는 노트
- [이징](../../../Libraries/GSAP/02_이징(Easing)/README.md)은 이징이 동작하는 방식과 GSAP의 이징 계열을 다룬다
- [애니메이션 종류](../../../Libraries/GSAP/03_애니메이션%20종류(Animation%20Types)/README.md)
- [스크롤 시점 애니메이션](../../../Libraries/GSAP/10_스크롤%20시점%20애니메이션(Scroll-triggered%20Animation)/README.md)은 `scrub` 과 함께 `ease: "none"` 을 쓰는 이유를 다룬다
- [트랜지션과 애니메이션](../../../Markup_Style/CSS/트랜지션과%20애니메이션(Transition%20and%20Animation)/README.md)의 타이밍 함수 절은 CSS의 `ease`, `ease-in`, `ease-out` 같은 속도 곡선을 다룬다
- [Canvas와 GSAP](../../../Markup_Style/Canvas/Canvas와%20GSAP(Canvas%20and%20GSAP)/README.md)은 Canvas 그림을 움직일 때도 이징을 그대로 쓰는 예를 다룬다

[용어집 목차](../../README.md)
