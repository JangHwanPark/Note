## 이 장에서 다루는 것
- 성능 테스트 결과를 읽거나 성능 기준을 정하는 회의에서 자주 만나는 용어 12개를 정리한다
- 기능 테스트가 기능이 동작하는지를 본다면, 성능 테스트는 많은 사람이 함께 써도 빠르고 안정적인지를 본다. 이 말들을 알면 결과 보고서를 읽고, 어디서 무엇이 문제인지 리포트에 적을 수 있다
- 용어마다 폴더가 하나씩 있고, 아래 목록에서 바로 들어갈 수 있다. 부하를 주는 도구는 [JMeter 부하 테스트](../../JMeter%20부하%20테스트(JMeter%20Load%20Testing)/README.md)에 정리했다

![QA가 알아야 할 성능 테스트 용어 12가지 요약 이미지](./performance-testing-terms.png)

<br/>

## 얼마나 빠르고 많이 처리하나
성능을 숫자로 적을 때 쓰는 기본 지표다.

- [응답 시간(Response Time)](./응답%20시간(Response%20Time)/README.md) : 요청을 보내고 응답을 다 받을 때까지 걸린 시간
- [TPS(Transactions Per Second)](./TPS(Transactions%20Per%20Second)/README.md) : 1초에 처리한 트랜잭션 수
- [동시 접속자(Concurrent Users)](./동시%20접속자(Concurrent%20Users)/README.md) : 같은 시간대에 접속해 있는 사용자 수
- [처리량(Throughput)](./처리량(Throughput)/README.md) : 단위 시간 동안 처리한 일의 양

<br/>

## 어떻게 부하를 주나
부하를 주는 모양에 따라 나뉘는 테스트 종류다.

| 종류 | 부하를 주는 방식 | 알아내려는 것 |
|---|---|---|
| [부하 테스트](./부하%20테스트(Load%20Test)/README.md) | 예상되는 평소와 최대 수준을 건다 | 정한 기준을 지키는지 |
| [스트레스 테스트](./스트레스%20테스트(Stress%20Test)/README.md) | 예상을 넘어 계속 올린다 | 어디서 무너지는지, 무너진 뒤 회복되는지 |
| [스파이크 테스트](./스파이크%20테스트(Spike%20Test)/README.md) | 짧은 시간에 갑자기 크게 올렸다 내린다 | 순간 몰림을 버티는지 |
| [내구성 테스트](./내구성%20테스트(Soak%20Test)/README.md) | 평소 수준을 몇 시간 이상 유지한다 | 시간이 지나야 드러나는 문제 |

네 가지 모두 같은 도구로 부하를 주는 모양만 바꾼 것이고, 이름과 경계는 조직마다 조금씩 다르게 쓰인다.

<br/>

## 결과를 읽을 때
테스트 결과에서 원인과 한계를 찾을 때 쓰는 용어다.

- [병목(Bottleneck)](./병목(Bottleneck)/README.md) : 전체를 느리게 만드는 가장 좁은 지점
- [임계점(Breaking Point)](./임계점(Breaking%20Point)/README.md) : 성능이 급격히 무너지기 시작하는 부하
- [에러율(Error Rate)](./에러율(Error%20Rate)/README.md) : 전체 요청 가운데 실패한 비율
- [리소스 사용률(Resource Utilization)](./리소스%20사용률(Resource%20Utilization)/README.md) : CPU, 메모리 같은 서버 자원을 쓰는 비율

<br/>

[목차](../README.md) | [이전 장: 온보딩 12가지](../05_온보딩%2012가지(Onboarding%20Checklist)/README.md) | [다음 장: 좋은 버그 리포트 체크 12가지](../07_좋은%20버그%20리포트%20체크%2012가지(Bug%20Report%20Checklist)/README.md)
