## 스케줄러란 ?
- 할 일과 그 일을 맡을 자리를 짝지어, 누가 언제 어디서 할지 정하는 부분이다
- 운영체제의 스케줄러는 다음에 CPU를 받을 작업을 고르고, 쿠버네티스의 kube-scheduler는 새 [파드](../파드(Pod)/README.md)를 어느 [노드](../노드(Node)/README.md)에 둘지 고른다
- kube-scheduler는 배정만 하고 실행은 하지 않는다. 실행은 그 노드의 kubelet이 맡는다

### 스케줄러 (Scheduler)
스케줄(Schedule)의 사전적 의미는 일정표다. 라틴어 scheda(파피루스 한 조각)의 작은말 schedula에서 왔고, 영어에서는 처음에 글이 적힌 쪽지, 꼬리표라는 뜻이었다. 열차 시간표라는 뜻으로는 1863년 철도에서 쓴 기록이 있다(Online Etymology Dictionary schedule, Merriam-Webster schedule). scheduler는 여기에 -er이 붙어 일정을 짜는 이라는 뜻이다.

공학적으로는 할 일을 어떤 차례로 어느 자원에 맡길지 정하는 프로그램이나 부분을 말한다. 누구 차례인지, 어디로 보낼지 일정을 짜는 역할이라 이 이름이 붙었다.

식당 입구의 안내 직원과 같다. 손님(파드)이 오면 자리가 남은 테이블 가운데 가장 알맞은 곳을 골라 안내만 하고, 음식을 내는 일은 그 테이블 담당(kubelet)이 한다.

<br/>

## 어떻게 동작할까
kube-scheduler는 아직 노드가 정해지지 않은 파드를 찾으면 두 단계로 노드를 고른다(kubernetes.io kube-scheduler).

1. 거르기(Filtering). 파드를 둘 수 있는 노드만 남긴다. 예를 들어 파드가 요청(requests)한 CPU와 메모리를 그 노드가 더 받아 줄 수 있는지 본다. 남는 노드가 없으면 그 파드는 아직 배정되지 못하고 기다린다.
2. 점수 매기기(Scoring). 남은 노드마다 점수를 매겨 가장 높은 노드를 고른다.

고른 결과는 kube-apiserver에 알리고, 공식 문서는 이 과정을 바인딩(binding)이라고 부른다(kubernetes.io kube-scheduler).

운영체제의 스케줄러와는 정하는 횟수가 다르다. 운영체제 스케줄러는 같은 작업에 CPU를 주었다가 뺏기를 계속 되풀이한다. kube-scheduler는 파드마다 한 번 노드를 정하고, 파드는 끝날 때까지 그 노드에 머문다(kubernetes.io Viewing Pods and Nodes).

<br/>

## 읽는 법
scheduler는 스케줄러로 쓰고 읽는다. 강세는 첫 음절 "스케"에 둔다. 영국 영어에서는 셰줄러에 가깝게 읽기도 한다(사전 원문 대조는 확인 필요).

<br/>

## 이 용어가 나오는 노트
- [컨트롤 플레인 구성 요소](../../../K8S/컨트롤%20플레인%20구성%20요소(Control%20Plane%20Components)/README.md)는 kube-scheduler의 역할과, 모든 노드에서 도는 kubelet과의 차이를 문제 풀이로 다룬다
- [컨텍스트 스위칭](../../../CS_Basic/컨텍스트%20스위칭(Context%20Switching)/README.md)의 스케줄러 절은 운영체제가 다음에 CPU를 받을 작업을 고르는 스케줄러를 다룬다
- [코루틴과 async-await](../../../CS_Basic/코루틴과%20async-await(Coroutine%20and%20async-await)/README.md)는 제너레이터로 아주 작은 스케줄러를 만들어 본다

[용어집 목차](../../README.md)
