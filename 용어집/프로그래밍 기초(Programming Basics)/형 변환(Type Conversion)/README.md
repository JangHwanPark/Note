## 형 변환이란 ?
- 값의 자료형을 다른 자료형으로 바꾸는 것이다. 문자열 `"10"` 을 숫자 `10` 으로 바꾸는 식이다
- 파이썬에서는 `int()`, `float()`, `str()` 처럼 바꾸려는 자료형 이름을 함수처럼 불러 바꾼다
- 코드에 직접 적어 바꾸는 명시적 변환(Explicit Conversion)과, 언어가 연산 중에 알아서 바꾸는 암묵적 변환(Implicit Conversion)이 있다. 암묵적 변환은 강제 변환(Type Coercion)이라고도 부른다

### 형 (Type)
사전적 의미는 유형, 종류다. 그리스어 typos(때려서 찍은 자국, 모양)에서 왔다(Online Etymology Dictionary type, 확인 필요). 공학적으로는 값이 어떤 종류인지, 그래서 어떤 연산을 할 수 있는지를 정한 것으로, 자료형이라고도 한다.

### 변환 (Conversion)
convert의 사전적 의미는 바꾸다, 개종시키다이다. 라틴어 convertere(돌려놓다, 바꾸다)에서 왔고, com-과 vertere(돌리다)가 합쳐진 말이다(Merriam-Webster convert, Online Etymology Dictionary conversion). conversion은 그 명사다.

공학적으로 형 변환은 같은 내용을 다른 자료형의 값으로 새로 만들어 내는 일이다. 환전과 같다. 1만 원을 달러로 바꾸면 손에 쥔 것은 다른 돈이 되고, 그 나라에서 쓸 수 있는 방식도 달라진다. 센트 아래 잔돈은 버려지듯 바꾸는 중에 일부가 사라질 수도 있다. `int(3.9)` 가 3이 되는 것이 그런 경우다.

<br/>

## 왜 알아야 할까
자료형마다 할 수 있는 연산이 다르다. 파이썬은 문자열과 숫자를 바로 더하지 못하게 막으므로, 명시적 변환으로 한쪽을 맞춰 준다.

```python
"10" + 5          # TypeError: can only concatenate str (not "int") to str
int("10") + 5     # 15
str(10) + "5"     # '105' (문자열끼리 이어 붙인다)
int(3.9)          # 3 (반올림이 아니라 소수점 아래를 버린다)
```

특히 `input()` 은 숫자를 입력해도 문자열을 돌려주므로, 입력받은 값으로 계산하려면 `int(input())` 처럼 형 변환을 거쳐야 한다.

바꿀 수 없으면 에러가 난다. 값의 모양이 맞지 않으면 `ValueError`, 자료형 자체가 맞지 않으면 `TypeError` 다. 소수점이 있는 문자열은 `int()` 로 바로 바꿀 수 없으니 `float()` 를 쓴다.

```python
int("abc")        # ValueError: invalid literal for int() with base 10: 'abc'
int("3.5")        # ValueError: invalid literal for int() with base 10: '3.5'
float("3.5")      # 3.5
int(None)         # TypeError: int() argument must be a string, a bytes-like object or a real number, not 'NoneType'
```

위 결과는 Python 3.13.18에서 실행해 확인했다.

### 언어마다 다르다
같은 식이어도 언어가 암묵적 변환을 하느냐에 따라 결과가 다르다. 자바스크립트는 `"10" + 5` 를 오류 없이 `'105'` 로 계산한다(Node.js v22.23.5에서 실행해 확인). 숫자 5를 문자열로 암묵적으로 바꿔 이어 붙이기 때문이다. 어느 쪽이 맞다기보다, 쓰는 언어가 어떻게 하는지 알아야 의도하지 않은 변환을 피할 수 있다. 암묵적 변환과 강한 타입, 약한 타입의 관계는 [정적 타입과 동적 타입](../../../CS_Basic/정적%20타입과%20동적%20타입(Static%20and%20Dynamic%20Typing)/README.md)의 강한 타입과 약한 타입 절에 있다.

<br/>

## 읽는 법
type conversion은 타입 컨버전으로 읽는다. conversion의 강세는 둘째 음절 "버"에 둔다(사전 원문 대조는 확인 필요). 형변환, 타입 변환이라고도 쓴다.

<br/>

## 이 용어가 나오는 노트
- [자료형](../../../Python/03_자료형(Data%20Type)/README.md)의 형 변환 절은 `int()`, `float()`, `str()` 의 사용과 실패하는 경우를 다룬다
- [정적 타입과 동적 타입](../../../CS_Basic/정적%20타입과%20동적%20타입(Static%20and%20Dynamic%20Typing)/README.md)의 암묵적 변환 절은 암묵적 변환과 명시적 변환을 구분하고 언어별 차이를 다룬다
- [입력과 출력](../../../Python/06_입력과%20출력(Input%20and%20Output)/README.md)의 항상 문자열로 돌려준다 절은 `input()` 의 결과를 숫자로 바꾸는 이유를 다룬다

[용어집 목차](../../README.md)
