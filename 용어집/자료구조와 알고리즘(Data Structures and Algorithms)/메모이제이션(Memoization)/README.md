## 메모이제이션이란 ?
- 함수의 결과를 입력별로 기록해 두고, 같은 입력이 다시 오면 계산하지 않고 기록에서 꺼내 쓰는 기법이다
- 같은 계산을 여러 번 하는 재귀 함수를 빠르게 만들 때 쓴다. 동적 프로그래밍의 탑다운 방식이 이 기법을 쓴다
- 시간을 아끼는 대신 기록을 담아 둘 메모리를 더 쓴다

### 메모이제이션 (Memoization)
memo는 memorandum(메모, 비망록)을 줄인 말이고, memorandum은 라틴어로 기억되어야 할 것이라는 뜻이다. memoization은 memo에 무엇으로 만든다는 -ize와 명사형 -ation이 붙은 말로, 메모로 만들어 두기라는 뜻이다. memorization(암기)과 철자가 비슷하지만 r이 없는 다른 단어다.

이 말은 영국의 컴퓨터 과학자 Donald Michie가 1968년 Nature에 실은 논문 "'Memo' Functions and Machine Learning"의 메모 함수(memo function)에서 나왔다고 알려져 있다(Nature 218권, 19-22쪽). 이 논문은 프로그램이 경험에서 배워 스스로 빨라지는, 결과를 외워 두는 기능을 제안했다.

공학적으로는 함수 호출의 결과를 표에 적어 두는 일이다. 시험공부 때 한 번 푼 문제의 답을 노트 여백에 적어 두면, 같은 문제가 또 나왔을 때 다시 풀지 않고 여백을 보면 되는 것과 같다.

<br/>

## 어떻게 동작할까
피보나치 수를 재귀로 구하면 fib(5)를 구하려고 fib(3)을 두 번, fib(2)를 세 번 계산한다. 메모이제이션은 fib(3)을 처음 계산할 때 결과를 배열이나 Map에 적어 두고, 두 번째부터는 적어 둔 값을 바로 돌려준다. 이렇게 하면 같은 입력은 한 번씩만 계산한다.

<br/>

## 읽는 법
memoization은 메모이제이션으로 쓰고 읽는다. 강세는 "제이"에 둔다(사전 원문 대조는 확인 필요).

<br/>

## 이 용어가 나오는 노트
- [동적 프로그래밍](../../../Algorithm/동적%20프로그래밍(Dynamic%20Programming)/README.md)의 탑다운 절
- [재귀 함수](../../../JavaScript/재귀%20함수(Recursive%20Function)/README.md)는 메모이제이션을 TODO에 이어서 정리할 주제로 적어 두었다
- [useMemo와 useCallback](../../../React/useMemo와%20useCallback(useMemo%20and%20useCallback)/README.md)은 React에서 계산 결과를 기억해 두는 방법을 다룬다

[용어집 목차](../../README.md)
