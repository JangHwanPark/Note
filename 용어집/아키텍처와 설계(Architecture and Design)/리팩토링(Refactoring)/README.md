## 리팩토링이란 ?
- 프로그램이 밖으로 보이는 동작은 그대로 두고, 안쪽 코드 구조만 읽기 쉽고 고치기 쉽게 바꾸는 일이다
- 기능 추가나 버그 수정과는 다르다. 리팩토링 전과 후에 결과가 같아야 한다
- 그래서 리팩토링은 동작이 같은지 확인해 줄 테스트가 있을 때 안전하게 할 수 있다

### 리팩토링 (Refactoring)
re-(다시)와 factor에 -ing가 붙은 말이다. factor의 사전적 의미는 요인, 그리고 수학에서 인수(곱해서 어떤 수를 만드는 수)다. factoring은 인수분해, 곧 하나의 식을 곱셈의 조각으로 나누는 일이다.

Martin Fowler는 이 말이 어디서 왔는지 만든 사람들도 확실히 알지 못했다고 적고, 가장 그럴듯한 설명으로 수학의 인수분해를 든다. 인수분해는 식의 값은 바꾸지 않고 모양만 바꾼다. 리팩토링도 코드의 결과는 바꾸지 않고 구조만 바꾼다(martinfowler.com, Etymology Of Refactoring). 같은 글은 Bill Opdyke가 Ralph Johnson과 당시 유행하던 소프트웨어 팩토리(Software Factory)라는 개념을 이야기하다 이 말이 나왔다고 기억한다는 이야기도 전한다. 이 용어를 처음 깊게 다룬 연구로는 William Opdyke의 1992년 박사 논문(Refactoring Object-Oriented Frameworks)이 꼽힌다(Wikipedia, William Opdyke. 원문 대조는 확인 필요).

방 안의 물건은 하나도 버리지 않고 서랍과 선반을 다시 정리하는 것과 같다. 가진 물건(동작)은 같지만 찾고 넣기(읽고 고치기)가 쉬워진다.

<br/>

## 테스트에서는
테스트 코드도 리팩토링 대상이다. 같은 로그인 절차를 여러 테스트 파일에 복사해 두면, 로그인 화면이 바뀔 때 모든 파일을 고쳐야 한다. 절차형으로 흩어진 테스트 코드를, 페이지마다 요소 찾기와 동작을 클래스 하나에 모으는 POM(Page Object Model) 구조로 옮기는 것이 대표적인 테스트 코드 리팩토링이다. 리팩토링 뒤에도 테스트가 전과 똑같이 통과해야 한다.

<br/>

## 읽는 법
refactoring은 리팩토링이라고 쓰는 경우가 많다. 영어 발음에 더 가까운 표기는 리팩터링이다. 강세는 "팩"에 둔다. 이 레포는 대부분 리팩토링으로 쓰고, 리팩터링으로 쓴 노트도 두 곳 있다.

<br/>

## 이 용어가 나오는 노트
- [POM 리팩토링](../../../SoftwareTest/Playwright/POM%20리팩토링(POM%20Refactoring)/README.md)은 절차형 로그인 코드를 POM으로 바꾼 과정을 다룬다
- [POM(Page Object Model)](../../../SoftwareTest/Playwright/POM(Page%20Object%20Model)/README.md)
- [테스트 자동화](../../../SoftwareTest/테스트%20자동화(Test%20Automation)/README.md)

[용어집 목차](../../README.md)
