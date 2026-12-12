## 이 장에서 다루는 것
- 애자일 개발이 돌아가는 방식과 코드를 운영에 내보내는 과정에서 자주 나오는 용어 12개를 정리한다
- 01장이 프로젝트 전체의 시간표라면, 이 장은 그 안에서 매일, 매주 일이 돌아가는 방식과 배포를 다룬다
- QA는 언제 테스트할 빌드가 넘어오는지, 무엇을 "끝났다"고 보는지, 배포가 잘못되면 어떻게 되돌리는지를 알아야 테스트 일정과 범위를 정할 수 있다

<br/>

## 애자일로 일할 때
짧은 주기로 일을 나눠 되풀이하는 방식의 용어다.

- [스프린트(Sprint)](./스프린트(Sprint)/README.md) : 길이를 정해 되풀이하는 짧은 개발 주기
- [백로그(Backlog)](./백로그(Backlog)/README.md) : 앞으로 할 일을 우선순위대로 늘어놓은 목록
- [칸반(Kanban)](./칸반(Kanban)/README.md) : 할 일을 카드로 만들어 단계별 칸에서 옮기며 흐름을 보는 방식
- [데일리 스크럼(Daily Scrum)](./데일리%20스크럼(Daily%20Scrum)/README.md) : 매일 15분 안에 진행 상황과 막힌 점을 맞추는 짧은 회의
- [회고(Retrospective)](./회고(Retrospective)/README.md) : 일한 방식을 돌아보고 다음에 바꿀 점을 정하는 회의
- [DoD(Definition of Done)](./DoD(Definition%20of%20Done)/README.md) : 일이 끝났다고 말하려면 채워야 할 팀 공통 기준

<br/>

## 출시하고 배포할 때
코드를 합치고, 출시를 준비하고, 운영에 내보내고, 문제가 나면 대응하는 과정의 용어다.

- [CI/CD](./CI-CD(Continuous%20Integration%20and%20Continuous%20Delivery)/README.md) : 자주 합치고 자동으로 빌드, 테스트, 배포하는 흐름
- [스테이징(Staging)](./스테이징(Staging)/README.md) : 운영과 똑같이 꾸며 운영 직전 마지막 확인을 하는 환경
- [코드 프리즈(Code Freeze)](./코드%20프리즈(Code%20Freeze)/README.md) : 출시 전 꼭 필요한 버그 수정 말고는 코드 변경을 받지 않는 단계
- [카나리 배포(Canary Deployment)](./카나리%20배포(Canary%20Deployment)/README.md) : 새 버전을 일부에 먼저 내보내고 비율을 늘려 가는 배포
- [롤백(Rollback)](./롤백(Rollback)/README.md) : 문제가 난 새 버전 대신 이전 정상 버전으로 되돌리는 일
- [핫픽스(Hotfix)](./핫픽스(Hotfix)/README.md) : 운영 중 급한 문제를 정기 배포를 기다리지 않고 바로 고쳐 내보내는 긴급 수정

<br/>

[목차](../README.md) | [이전 장: IT 일정 용어](../01_IT%20일정%20용어(IT%20Schedule%20Terms)/README.md) | [다음 장: 좋은 TC 점검 12가지](../03_좋은%20TC%20점검%2012가지(Good%20Test%20Case%20Checklist)/README.md)
