## 정렬이란 ?
- 요소를 부모나 자기 칸 안의 어느 위치에 둘지 정하는 일이다
- CSS에서는 `align-*` 계열과 `justify-*` 계열 속성으로 방향을 나눠 정한다. [그리드](../그리드(Grid)/README.md)에서 가로쓰기 문서라면 `align-*` 는 세로, `justify-*` 는 가로다
- 알고리즘의 정렬(sort)과는 다른 말이다. 그쪽은 값을 크기 순서대로 늘어놓는 일이고, 여기서는 alignment, 위치를 맞추는 일이다

### 정렬 (Alignment)
사전적 의미는 가지런히 줄을 맞춰 늘어놓음이다. align은 프랑스어 aligner를 거쳐 고대 프랑스어 alignier(줄 위에 놓다)에서 왔고, à(~에)와 lignier(줄을 긋다)가 합쳐진 말이다. lignier는 라틴어 lineare(곧게 하다, 한 줄로 만들다)에서, lineare는 linea(줄, 선)에서 나왔다(Online Etymology Dictionary align). 영어 line도 같은 linea에서 왔다.

공학적으로는 요소를 기준선이나 기준 공간에 맞춰 두는 일이다. 줄에 맞춘다는 원래 뜻 그대로, 위쪽 선에 붙일지, 가운데 선에 맞출지, 아래쪽 선에 붙일지를 고른다.

책장 칸에 책을 넣는 일과 같다. 칸 크기는 정해져 있고, 책을 칸 왼쪽에 붙일지 가운데 세울지를 고른다.

<br/>

## 어떻게 동작할까
그리드에서는 정렬 대상이 둘로 나뉜다. 모든 아이템에 한 번에 줄 때는 부모에 `align-items`, `justify-items` 를 주고, 아이템 하나만 다르게 둘 때는 그 아이템에 `align-self`, `justify-self` 를 준다. 두 방향을 한 번에 정하는 축약형이 `place-items`, `place-self` 다. Tailwind에서는 `items-*`, `justify-items-*`, `place-items-*` 와 `self-*`, `justify-self-*`, `place-self-*` 클래스가 이 속성들을 만든다.

정렬을 주지 않으면 `align-items` 의 초깃값은 `normal`, `justify-items` 의 초깃값은 `legacy` 다. 그리드에서는 둘 다 늘이기(`stretch`)처럼 동작해 크기를 따로 정하지 않은 아이템이 칸을 가득 채운다(MDN justify-items, MDN Box alignment in grid layout). `place-items-center` 처럼 두 방향에 값을 주면 늘이기를 멈추고 아이템이 내용 크기로 줄어 칸의 가운데에 온다. `items-center` 만 주면 세로만 가운데로 오고 가로는 그대로 칸을 채운다.

<br/>

## 왜 알아야 할까
CSS의 세로 정렬은 방법이 여러 가지라 헷갈리기 쉽다. flex, grid, `position` 과 `transform`, `vertical-align`, `line-height` 가 모두 세로 가운데 정렬에 쓰이지만 기준으로 삼는 공간이 다르다. 무엇을 기준으로 맞추는지(교차축, 칸, 기준이 되는 부모와 자기 크기, 같은 줄의 인라인 요소, 줄 높이)를 알아야 어느 방법이 언제 깨지는지 짐작할 수 있다.

<br/>

## 읽는 법
alignment는 얼라인먼트로 읽는다. g는 소리 나지 않는다. 강세는 둘째 음절 "라인"에 둔다(사전 원문 대조는 확인 필요). align은 얼라인이다.

<br/>

## 이 용어가 나오는 노트
- [세로 가운데 정렬](../../../Markup_Style/CSS/세로%20가운데%20정렬(Vertical%20Centering)/README.md)은 정렬의 정의와 세로 가운데 정렬 방법 다섯 가지, 각 방법이 깨지는 경우를 다룬다
- [Tailwind 그리드 정렬](../../../Markup_Style/CSS/Tailwind%20그리드%20정렬(Tailwind%20Grid%20Alignment)/README.md)은 그리드 칸 안의 정렬 클래스를 세로, 가로, 두 방향으로 나눠 다룬다

[용어집 목차](../../README.md)
