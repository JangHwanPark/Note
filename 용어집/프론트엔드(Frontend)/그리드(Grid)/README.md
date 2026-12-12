## 그리드란 ?
- 화면을 가로세로 줄로 나눠 칸을 만들고, 그 칸에 요소를 하나씩 넣어 배치하는 방식이다
- CSS에서는 부모에 `display: grid` 를 주면 그리드가 되고, Tailwind에서는 `grid` 클래스로 같은 일을 한다
- 칸 안에서 아이템을 어디에 둘지는 [정렬](../정렬(Alignment)/README.md)로, 칸을 몇 개 차지할지는 [스팬](../스팬(Span)/README.md)으로 정한다

### 그리드 (Grid)
사전적 의미는 격자, 석쇠다. 고기를 굽는 석쇠를 뜻하는 gridiron에서 뒤를 잘라 만든 말이다(Merriam-Webster grid). gridiron은 griddle(번철)과 같은 계열의 말인데, 철로 만든 물건이라 iron에 이끌려 철자가 바뀐 것으로 설명된다(Online Etymology Dictionary gridiron, 확인 필요).

공학적으로는 화면을 가로줄(행, row)과 세로줄(열, column)로 나눈 칸의 틀을 말한다. 석쇠의 쇠살이 칸을 나누듯, 그리드는 보이지 않는 선으로 부모를 칸으로 나눈다.

원고지와 같다. 칸이 먼저 그어져 있고, 글자는 한 칸에 하나씩 차례로 들어간다.

<br/>

## 어떻게 동작할까
```html
<div class="grid grid-cols-3">
  <div>1</div>
  <div>2</div>
  <div>3</div>
</div>
```

`grid-cols-3` 은 열을 세 개로 나눈다. 아이템은 첫 칸부터 차례로 채워지고, 넷째 아이템이 오면 다음 줄로 넘어간다. [Tailwind 그리드 정렬](../../../Markup_Style/CSS/Tailwind%20그리드%20정렬(Tailwind%20Grid%20Alignment)/README.md) 노트에서 가로 600px 화면에 띄워 재 보니 칸 하나의 너비가 200px였다.

아무 정렬도 주지 않으면 크기를 따로 정하지 않은 그리드 아이템은 자기 칸을 가득 채운다. 그래서 그리드에서 정렬은 이 늘이기를 멈추고 칸 안의 한쪽에 붙이는 일이 된다.

<br/>

## 읽는 법
grid는 그리드로 쓰고 읽는다. 한 음절 단어다.

<br/>

## 이 용어가 나오는 노트
- [Tailwind 그리드 정렬](../../../Markup_Style/CSS/Tailwind%20그리드%20정렬(Tailwind%20Grid%20Alignment)/README.md)은 그리드 아이템을 칸 안에 정렬하는 클래스와 칸 여러 개를 차지하는 방법을 다룬다
- [세로 가운데 정렬](../../../Markup_Style/CSS/세로%20가운데%20정렬(Vertical%20Centering)/README.md)의 grid로 정렬하기 절은 칸 정렬과 칸 묶음 정렬을 함께 써서 가운데에 두는 예를 다룬다

[용어집 목차](../../README.md)
