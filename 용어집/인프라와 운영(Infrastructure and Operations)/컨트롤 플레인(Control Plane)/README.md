## 컨트롤 플레인이란 ?
- 쿠버네티스 [클러스터](../클러스터(Cluster)/README.md) 전체의 상태를 저장하고, 무엇을 어디에 띄울지 결정하는 관리 계층이다
- 애플리케이션 컨테이너는 워커 [노드](../노드(Node)/README.md)에서 돌고, 컨트롤 플레인은 그 노드들에게 일을 나눠 주고 상태를 지켜본다
- 예전 자료에서는 마스터(Master)라고 불렀고, 지금 공식 문서는 컨트롤 플레인이라는 이름만 쓴다

### 컨트롤 플레인 (Control Plane)
control은 통제, 관리다. 어원은 [컨트롤러](../컨트롤러(Controller)/README.md) 항목에 둔다. plane은 평면이다. 라틴어 planum(평평한 면)에서 왔다(Online Etymology Dictionary plane, Merriam-Webster plane). 평평한 면에서 같은 높이에 놓인 한 층이라는 뜻으로 넓어졌다(확인 필요).

네트워크 장비에서 패킷을 실제로 나르는 층을 데이터 플레인(data plane), 경로를 결정하는 층을 컨트롤 플레인이라고 나눠 부르던 말을 가져왔다고 보는 설명이 많다(확인 필요). 쿠버네티스에서도 결정하는 층(컨트롤 플레인)과 실행하는 층(노드)을 나눈다는 뜻이다. 위아래로 쌓은 층이라기보다 역할로 나눈 층이다.

공항 관제탑과 활주로에 비유할 수 있다. 관제탑은 어느 비행기를 어느 활주로에 보낼지 정하고, 실제로 비행기가 뜨고 내리는 곳은 활주로다.

<br/>

## 어떻게 동작할까
컨트롤 플레인은 구성 요소 여럿이 일을 나눠 맡는다.

| 구성 요소 | 하는 일 |
| --- | --- |
| kube-apiserver | 쿠버네티스 HTTP [API](../../아키텍처와%20설계(Architecture%20and%20Design)/API(Application%20Programming%20Interface)/README.md)를 여는 핵심 서버. 모든 요청이 이곳을 거친다 |
| etcd | API 서버의 모든 데이터를 저장하는 키-값 저장소. 클러스터 상태의 원본이다 |
| kube-scheduler | 노드가 정해지지 않은 파드를 알맞은 노드에 배정한다. [스케줄러](../스케줄러(Scheduler)/README.md) 항목 참고 |
| kube-controller-manager | 여러 [컨트롤러](../컨트롤러(Controller)/README.md)를 실행해 원하는 상태와 실제 상태를 맞춘다 |
| cloud-controller-manager | 클라우드 서비스와 연동한다. 클라우드가 아니면 없는 선택 구성 요소다 |

다른 구성 요소도 kube-apiserver를 통해서만 상태를 읽고 쓴다. 그래서 kube-apiserver가 클러스터의 정문 역할을 한다.

<br/>

## 읽는 법
control plane은 컨트롤 플레인으로 쓰고 읽는다. control의 강세는 둘째 음절 "트롤"에 둔다(사전 원문 대조는 확인 필요). 비행기를 뜻하는 plane과 철자와 소리가 같다.

<br/>

## 이 용어가 나오는 노트
- [컨트롤 플레인 구성 요소](../../../K8S/컨트롤%20플레인%20구성%20요소(Control%20Plane%20Components)/README.md)는 컨트롤 플레인의 뜻과 다섯 구성 요소, 노드 구성 요소와의 차이를 다룬다
- [K8S 목차](../../../K8S/README.md)

[용어집 목차](../../README.md)
