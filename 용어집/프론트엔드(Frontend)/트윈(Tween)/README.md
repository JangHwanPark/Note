## 트윈이란 ?
- 시작 값과 끝 값을 주면 그 사이 값을 시간에 맞춰 계산해 채워 주는 애니메이션 하나다
- GSAP에서는 `gsap.to()`, `gsap.from()`, `gsap.fromTo()` 가 돌려주는 객체가 트윈이고, 이 객체로 재생, 멈춤, 되감기를 한다
- 트윈 여러 개를 시간 순서대로 묶은 것이 [타임라인](../타임라인(Timeline)/README.md)이다

### 트윈 (Tween)
between(사이)에서 온 말이다. 애니메이션 업계에서 시작 그림과 끝 그림 사이를 채워 넣는 일을 가리켰고, 이 일을 인비트위닝(inbetweening)이라고도 한다. 주요 장면(키프레임)은 선임 작가가 그리고, 그 사이 그림은 다른 작가가 채워 넣는 방식에서 나온 말이다(사이 그림 작업 방식의 세부는 확인 필요).

공학적으로는 사이 그림을 사람이 아니라 프로그램이 계산해 주는 것이다. 출발지와 도착지만 알려 주면 길은 내비게이션이 계산하는 것과 같다. 개발자는 처음 값과 끝 값, 걸리는 시간만 정하고, 그 사이 매 순간의 값은 GSAP이 계산한다.

<br/>

## 왜 알아야 할까
GSAP의 거의 모든 기능은 트윈 위에 있다. 속도 변화를 정하는 [이징](../이징(Easing)/README.md), 반복(`repeat`, `yoyo`), 시간 차(`stagger`)는 모두 트윈 하나에 붙이는 설정이다. 트윈이 객체라는 점을 알면, 변수에 담아 두었다가 나중에 멈추거나 되감는 코드도 이해하기 쉽다.

<br/>

## 읽는 법
tween은 트윈으로 쓰고 읽는다. 한 음절 단어다. tw는 "트" 다음에 입술을 둥글게 모아 "우"를 짧게 붙이는 소리라 "트윈"에 가깝다.

<br/>

## 이 용어가 나오는 노트
- [GSAP 메서드](../../../Libraries/GSAP/01_GSAP%20메서드(GSAP%20Methods)/README.md)는 `to()`, `from()`, `fromTo()` 의 차이를 다룬다
- [애니메이션 종류](../../../Libraries/GSAP/03_애니메이션%20종류(Animation%20Types)/README.md)
- [캐러셀 슬라이드](../../../Libraries/GSAP/07_캐러셀%20슬라이드(Carousel)/README.md), [프로그래스 바 애니메이션](../../../Libraries/GSAP/08_프로그래스%20바%20애니메이션(Progress%20Bar%20Animation)/README.md)은 CSS `transition` 대신 트윈을 쓴다
- [Canvas와 GSAP](../../../Markup_Style/Canvas/Canvas와%20GSAP(Canvas%20and%20GSAP)/README.md)의 GSAP과 Canvas 함께 쓰기 절은 트윈이 끝나면 다시 그리기도 멈추게 하는 방법을 다룬다

[용어집 목차](../../README.md)
