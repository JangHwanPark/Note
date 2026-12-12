## 표준 출력이란 ?
- 프로그램이 따로 파일을 열지 않아도 처음부터 연결되어 있는 출력 통로다. 줄여서 stdout이라고 쓴다
- 따로 정하지 않으면 터미널 화면으로 가고, 파일이나 다른 프로그램으로 돌려보낼 수도 있다
- 짝이 되는 입력 통로는 [표준 입력](../표준%20입력(Standard%20Input)/README.md)이고, 오류 메시지를 따로 내보내는 통로는 표준 에러(Standard Error, stderr)다

### 표준 출력 (Standard Output)
standard는 기준, 모두가 따르는 본보기이고 output은 밖으로(out) 내놓은(put) 것, 내보냄이다. 표준이라는 말의 어원은 [표준 입력](../표준%20입력(Standard%20Input)/README.md) 항목에 적었다.

공학적으로 표준 출력의 표준은 모든 프로그램이 기본으로 갖는 출력 자리라는 뜻이다. 유닉스 계열 운영체제는 이 통로에 1번(파일 디스크립터)을 붙인다. Node.js에서는 이 통로가 `process.stdout` [스트림](../스트림(Stream)/README.md)이다.

가게의 출구와 같다. 가게 주인(프로그램)은 물건을 출구로 내보내기만 하고, 그 앞에 손님(터미널)이 있는지 택배 트럭(파일, 다른 프로그램)이 있는지는 신경 쓰지 않는다.

<br/>

## 어떻게 동작할까
```bash
node app.js            # 터미널 화면에 나온다
node app.js > out.txt  # out.txt 파일로 간다
node app.js | sort     # sort 프로그램의 표준 입력으로 넘어간다
```

프로그램은 세 경우 모두 똑같이 표준 출력에 쓸 뿐이고, 어디로 갈지는 실행하는 쪽이 정한다. 코딩 테스트 채점 서버도 답을 표준 출력으로 받는다.

<br/>

## 읽는 법
standard output은 스탠더드 아웃풋으로 읽는다. stdout은 "스탠더드 아웃" 또는 "에스티디 아웃"이라고 읽는다.

<br/>

## 이 용어가 나오는 노트
- [콘솔 출력](../../../JavaScript/콘솔%20출력(console.log%20and%20process.stdout.write)/README.md)은 표준 출력에 쓰는 두 방법과 출력이 많을 때 빠르게 쓰는 법을 다룬다
- [입력 받기](../../../Algorithm/입력%20받기(Reading%20Input)/README.md)
- [입력과 출력](../../../Python/06_입력과%20출력(Input%20and%20Output)/README.md)은 표준 출력에 쓰는 파이썬 `print()` 와 `sep`, `end` 를 다룬다

[용어집 목차](../../README.md)
