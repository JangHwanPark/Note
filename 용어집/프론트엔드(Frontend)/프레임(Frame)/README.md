## 프레임이란 ?
- 애니메이션이나 영상을 이루는 정지 화면 한 장이다
- 화면은 정지 화면을 빠르게 바꿔 보여 주고, 사람 눈은 이것을 움직임으로 느낀다
- 브라우저에서는 `requestAnimationFrame` 이 다음 프레임을 그리기 직전에 함수를 한 번 불러 준다

### 프레임 (Frame)
사전적 의미는 틀, 뼈대, 액자다. 동사 frame은 고대 영어 framian(쓸모 있다, 도움이 되다)에서 왔고, 중세 영어에서 준비하다, 집을 지으려고 목재를 다듬다라는 뜻으로 좁아졌다. 영화 필름에 이어진 그림 한 장을 프레임이라고 부른 기록은 1916년부터 있다(Online Etymology Dictionary frame).

공학적으로는 화면에 한 번 그려지는 그림 한 장을 말한다. 필름의 칸 하나하나가 틀에 끼운 사진처럼 보이는 데서 온 이름으로 설명된다(확인 필요).

플립북(종이 귀퉁이에 그림을 그려 빠르게 넘기는 책)과 같다. 종이 한 장이 프레임 하나이고, 빠르게 넘기면 그림이 움직이는 것처럼 보인다.

<br/>

## 어떻게 동작할까
```js
let frameId;
function animate() {
  // 1. 상태 계산(update)
  // 2. 지우고 다시 그리기(draw)
  frameId = requestAnimationFrame(animate);
}
frameId = requestAnimationFrame(animate);
```

`animate` 가 끝에서 자신을 다시 예약하므로, 화면이 바뀔 때마다 한 번씩 그리는 반복이 된다. 1초에 몇 번 불리는지는 화면 주사율에 따라 다르다. 반복은 `cancelAnimationFrame(frameId)` 로 멈춘다. 멈추지 않으면 그 화면(컴포넌트)이 사라진 뒤에도 계산과 그리기가 계속된다.

CSS 노트에서 쓰는 "한 프레임 만에 바뀐다"는 말은 중간 과정 없이 다음 그림에서 바로 바뀐다는 뜻이다. 트랜지션은 이 변화를 여러 프레임에 나눠 보여 준다.

키프레임(Keyframe)은 프레임 가운데 움직임의 중요한 순간을 정해 둔 것이고, 그 사이 프레임은 [보간](../보간(Interpolation)/README.md)으로 채운다.

<br/>

## 읽는 법
frame은 프레임으로 쓰고 읽는다. 한 음절 단어다. requestAnimationFrame은 리퀘스트 애니메이션 프레임이다.

<br/>

## 이 용어가 나오는 노트
- [Canvas 애니메이션 유형](../../../Markup_Style/Canvas/Canvas%20애니메이션%20유형(Canvas%20Animation%20Types)/README.md)은 매 프레임 상태를 계산하고 지운 뒤 다시 그리는 뼈대를 다룬다
- [Canvas와 GSAP](../../../Markup_Style/Canvas/Canvas와%20GSAP(Canvas%20and%20GSAP)/README.md)은 `requestAnimationFrame` 반복과 `cancelAnimationFrame` 으로 정리하는 이유, GSAP의 `onUpdate` 로 값이 바뀐 프레임에만 그리는 방법을 다룬다
- [트랜지션과 애니메이션](../../../Markup_Style/CSS/트랜지션과%20애니메이션(Transition%20and%20Animation)/README.md)은 트랜지션이 없을 때 한 프레임 만에 바뀌는 경우와 키프레임을 다룬다

[용어집 목차](../../README.md)
