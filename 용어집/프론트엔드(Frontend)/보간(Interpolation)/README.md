## 보간이란 ?
- 알고 있는 두 값 사이의 값을 계산해 채워 넣는 일이다
- 애니메이션에서는 시작 값과 끝 값만 정하면, 그 사이 매 [프레임](../프레임(Frame)/README.md)의 값을 보간으로 계산한다
- GSAP의 [트윈](../트윈(Tween)/README.md), CSS의 트랜지션과 키프레임 애니메이션이 모두 이 계산 위에 있다

### 보간 (Interpolation)
한자로 補(기울 보)와 間(사이 간)을 쓴다. 사이를 기워 채운다는 뜻이다.

영어 interpolate는 라틴어 interpolare(새것처럼 고치다, 손질하다)에서 왔다. interpolare는 inter-(사이)와 polire(다듬다, 윤을 내다)에서 나온 말이다(Merriam-Webster interpolate). 라틴어 안에서 뜻이 손질하다, 겉모습을 바꾸다, 새 내용을 끼워 넣어 글을 고치다로 옮겨 갔다. 영어에서는 1610년대에 글에 새 내용을 끼워 넣다라는 뜻으로 쓰이기 시작했고, 알고 있는 값들로 모르는 값을 추정한다는 수학의 뜻은 그 뒤에 생겼다(Online Etymology Dictionary interpolate, 수학 뜻이 쓰이기 시작한 시기는 확인 필요).

공학적으로는 두 점 사이의 값을 규칙에 따라 계산하는 일을 말한다. 원래 있던 것 사이에 새것을 끼워 넣는다는 뜻이 그대로 이어진다.

키 기록과 같다. 7살에 120cm, 9살에 130cm였다면 8살 때는 125cm쯤이었을 거라고 짐작한다. 두 기록 사이를 채운 것이 보간이다.

<br/>

## 어떻게 동작할까
가장 단순한 것은 선형 보간(Linear Interpolation)이다. 진행률 t가 0이면 시작 값, 1이면 끝 값을 돌려주고, 그 사이는 같은 비율로 채운다.

```js
function lerp(start, end, t) {
  return start + (end - start) * t;
}
console.log(lerp(0, 200, 0));    // 0
console.log(lerp(0, 200, 0.25)); // 50
console.log(lerp(0, 200, 1));    // 200
```

Node.js v22.23.5에서 실행한 결과다. 함수 이름 lerp는 linear interpolation을 줄인 말이다.

애니메이션에서는 시간이 흐르는 비율을 t로 쓴다. 이 t를 그대로 쓰지 않고 곡선에 한 번 통과시켜 구간마다 빠르기를 바꾸는 것이 [이징](../이징(Easing)/README.md)이다.

Canvas의 형태 변형(Morphing)은 점 여러 개를 한꺼번에 보간한다. 두 도형의 점 개수를 맞춘 뒤, 점마다 처음 위치에서 끝 위치로 보간한다.

<br/>

## 읽는 법
interpolation은 인터폴레이션으로 읽는다. 강세는 넷째 음절 "레이"에 둔다(사전 원문 대조는 확인 필요). 동사 interpolate는 인터폴레이트다.

<br/>

## 이 용어가 나오는 노트
- [Canvas 애니메이션 유형](../../../Markup_Style/Canvas/Canvas%20애니메이션%20유형(Canvas%20Animation%20Types)/README.md)의 형태 변형(Morphing) 유형은 두 도형의 점을 보간해 모양을 바꾼다
- [트랜지션과 애니메이션](../../../Markup_Style/CSS/트랜지션과%20애니메이션(Transition%20and%20Animation)/README.md)은 보간이라는 말은 쓰지 않지만, 트랜지션이 바뀌는 값 사이를 채우고 브라우저가 키프레임 사이를 채우는 과정을 다룬다
- [Canvas와 GSAP](../../../Markup_Style/Canvas/Canvas와%20GSAP(Canvas%20and%20GSAP)/README.md)은 GSAP이 일반 객체의 좌표 값을 시간에 맞춰 바꾸고 그 값으로 다시 그리는 예를 다룬다

[용어집 목차](../../README.md)
