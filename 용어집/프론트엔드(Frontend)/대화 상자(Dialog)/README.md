## 대화 상자란 ?
- 프로그램이 사용자에게 무언가를 알리거나 묻고, 대답을 받아 다음 일을 하는 창이다
- 결과가 큰 행동을 하기 전에 정말 할지 묻는 것을 확인 대화 상자(Confirmation Dialog)라고 한다
- 뒤의 화면을 막는지는 따로 정한다. 막으면 [모달](../모달(Modal)/README.md) 대화 상자다. HTML에서는 `<dialog>` 요소로 만든다

### 대화 상자 (Dialog)
dialog의 사전적 의미는 대화다. dialogue와 같은 말을 다르게 쓴 철자다. 그리스어 dialogos(대화)에서 왔고, dia-(사이로, 통하여)와 legein(말하다)이 합쳐진 말이다. di-(둘)로 잘못 읽어 두 사람의 대화만 뜻한다고 여기기 쉽지만, 어원으로는 사람 수와 상관이 없다(Online Etymology Dictionary dialogue, Merriam-Webster dialogue).

공학적으로는 프로그램과 사용자가 말을 주고받는 창이다. 프로그램이 질문을 내밀고 사용자가 버튼을 눌러 대답하면 창이 닫히고 프로그램이 그 대답에 따라 다음 일을 한다.

옷 가게 점원이 "다른 치수도 가져다 드릴까요?" 하고 묻는 것과 같다. 손님이 대답하면 점원이 그에 맞춰 다음 일을 한다. 대답하기 전에도 손님은 다른 옷을 계속 둘러볼 수 있다. 대답할 때까지 아무것도 못 하게 막으면 그때부터는 모달이다.

### 확인 (Confirm)
confirm은 라틴어 cōnfirmāre(단단하게 하다, 굳히다)에서 왔다. con-과 firmāre(단단하게 하다)가 합쳐진 말이다. con-의 뜻은 사전마다 조금 다르게 푼다. Wiktionary는 함께(with, together)로, Dictionary.com은 함께, 완전히(together, altogether)로 적는다. 이 말에서 con-을 강조(완전히)로 읽을지 함께로 읽을지는 확인하지 못했다(확인 필요). 확인 대화 상자는 사용자가 내린 결정을 한 번 더 다져 단단하게 만드는 창이라는 뜻이 된다.

<br/>

## 어떻게 동작할까
`<dialog>` 요소는 `showModal()` 로 열면 모달, `show()` 로 열면 모달이 아닌 대화 상자가 된다. 안에 `<form method="dialog">` 를 두면 폼을 제출할 때 대화 상자가 닫히고, 누른 버튼의 `value` 가 `returnValue` 에 들어간다(원본 노트가 MDN을 인용). 원본 노트의 예제는 이것을 [프로미스](../../프로그래밍%20기초(Programming%20Basics)/프로미스(Promise)/README.md)로 감싸, 쓰는 쪽에서 `await` 로 대답을 기다리게 했다.

```js
function confirmDialog() {
  const dlg = document.getElementById('confirm');
  dlg.returnValue = '';   // 지난번 대답이 섞이지 않게 열 때마다 비운다
  dlg.showModal();
  return new Promise((resolve) => {
    dlg.addEventListener('close', () => resolve(dlg.returnValue === 'confirm'), { once: true });
  });
}
```

위 코드는 원본 노트의 예제를 줄인 것으로, 브라우저에서만 돌아가므로 출력은 적지 않았다. `returnValue` 를 비우는 줄은 원본 노트가 Chrome에서 한 번 확인 버튼으로 닫은 대화 상자를 다시 열면 값이 그대로 남아 있는 것을 보고 넣은 것이다.

<br/>

## 왜 알아야 할까
확인 대화 상자는 결과가 심각한 행동 앞에서는 실수를 막아 주지만, 자주 띄우면 사람은 읽지 않고 습관처럼 확인을 누른다. 그래서 흔하고 되돌릴 수 있는 행동에는 묻지 말고 [되돌리기](../되돌리기(Undo)/README.md)를 주고, 확인 대화 상자는 되돌릴 수 없는 행동에 남겨 두는 편이 낫다. 쓸 때는 "정말 하시겠습니까?" 대신 무엇이 사라지는지 구체적으로 쓰고, 버튼에는 "예/아니요" 대신 "파일 2개 영구 삭제"처럼 일어날 일을 동사로 쓴다. 처음 [포커스](../포커스(Focus)/README.md)는 덜 위험한 쪽 버튼에 둔다.

<br/>

## 읽는 법
dialog는 다이얼로그로 읽는다. 강세는 첫 음절 "다이"에 둔다(사전 원문 대조는 확인 필요). confirmation dialog는 컨퍼메이션 다이얼로그다.

<br/>

## 이 용어가 나오는 노트
- [되돌리기와 확인 대화 상자](../../../프론트엔드(Frontend)/되돌리기와%20확인%20대화%20상자(Undo%20and%20Confirmation%20Dialogs)/README.md)는 확인 대화 상자를 언제 쓰는지, 담을 내용과 버튼 글자, 처음 포커스, `<dialog>` 로 만들고 `returnValue` 로 대답을 받는 방법을 다룬다
- [알림과 피드백](../../../프론트엔드(Frontend)/알림과%20피드백(Notifications%20and%20Feedback)/README.md)의 모달 절은 대화 상자의 뜻, `role="dialog"` 와 `role="alertdialog"` 를 다룬다
- [모아서 적용하는 필터](../../../프론트엔드(Frontend)/모아서%20적용하는%20필터(Batch%20Filters%20with%20an%20Apply%20Button)/README.md)의 좁은 화면에서는 대화 상자로 절은 좁은 화면에서 필터를 `<dialog>` 로 띄우고 적용하지 않고 닫으면 버리는 방법을 다룬다

[용어집 목차](../../README.md)
