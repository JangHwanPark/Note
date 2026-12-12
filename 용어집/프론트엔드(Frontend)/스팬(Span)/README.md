## 스팬이란 ?
- 어떤 것이 걸쳐 차지하는 길이나 범위다
- CSS 그리드에서는 아이템 하나가 줄이나 열을 몇 개 차지할지를 정하는 말로 쓴다. Tailwind의 `row-span-*`, `col-span-*` 가 이것이다
- HTML의 `<span>` 요소, 표의 `colspan` 속성에도 같은 영어 단어가 쓰인다

### 스팬 (Span)
사전적 의미는 뼘이다. 손을 쫙 폈을 때 엄지 끝부터 새끼손가락 끝까지의 거리를 말한다. 고대 영어 spann에서 왔다(Merriam-Webster span). 여기서 두 지점 사이의 거리, 다리 기둥 사이의 길이, 기간처럼 걸쳐 있는 범위라는 뜻으로 넓어졌다.

공학적으로는 무언가가 걸쳐 차지하는 범위를 말한다. 그리드에서 `span 2` 는 아이템이 칸 두 개에 걸친다는 뜻이다.

주차장과 같다. 승용차는 칸 하나에 서지만, 큰 버스는 칸 두 개에 걸쳐 선다. 나머지 차들은 남은 칸에 차례로 선다.

<br/>

## 어떻게 동작할까
`col-span-2` 는 `grid-column: span 2 / span 2` 를 만들어 아이템이 열 두 개를 차지하게 하고, `row-span-2` 는 줄 두 개를 차지하게 한다. [Tailwind 그리드 정렬](../../../Markup_Style/CSS/Tailwind%20그리드%20정렬(Tailwind%20Grid%20Alignment)/README.md) 노트에서 `row-span-2` 아이템의 높이는 두 줄과 그 사이 간격(gap)을 더한 128px이었다.

`-full` 은 조심해서 쓴다. `row-span-full` 은 `grid-row: 1 / -1` 을 만드는데, `-1` 은 `grid-rows-*` 로 직접 정한 그리드의 마지막 선(격자선, Grid Line)을 뜻한다. 줄(행)이 아니라 줄과 줄 사이를 나누는 선이다. 그래서 줄 수를 정하지 않은 그리드에서는 한 줄만 차지했다.

<br/>

## 읽는 법
span은 스팬으로 쓰고 읽는다. 한 음절 단어다. colspan은 콜스팬, rowspan은 로우스팬이다.

<br/>

## 이 용어가 나오는 노트
- [Tailwind 그리드 정렬](../../../Markup_Style/CSS/Tailwind%20그리드%20정렬(Tailwind%20Grid%20Alignment)/README.md)의 칸 여러 개 차지하기 절은 `row-span-*`, `col-span-*` 와 `-full` 이 한 줄만 차지하는 경우를 다룬다

[용어집 목차](../../README.md)
