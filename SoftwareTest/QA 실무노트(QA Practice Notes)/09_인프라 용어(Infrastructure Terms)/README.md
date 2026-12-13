## 이 장에서 다루는 것
- 서비스가 돌아가는 바탕인 서버, 네트워크, 운영에서 QA도 알아야 하는 인프라 용어 9개를 정리한다
- 인프라를 직접 다루지 않아도, 이 말들을 알면 환경 문제와 제품 결함을 가르고 개발자와 운영 담당에게 정확히 물을 수 있다
- 이 가운데 DNS와 CDN은 [04장 네트워크 용어](../04_네트워크%20용어(Network%20Terms)/README.md)에 이미 있어서 그쪽으로 연결하고, 나머지 7개를 이 장에 새로 정리한다

![QA도 알아야 하는 인프라 용어 9가지 요약 이미지](./infrastructure-terms.png)

<br/>

## 서버
요청을 받아 처리하는 쪽과, 그것을 어디에 두고 어떻게 나누는지에 관한 용어다.

- [서버(Server)](./서버(Server)/README.md) : 요청을 받아 처리하고 결과를 돌려주는 컴퓨터
- [클라우드(Cloud Computing)](./클라우드(Cloud%20Computing)/README.md) : 서버 같은 컴퓨터 자원을 인터넷으로 빌려 쓰는 방식
- [로드 밸런서(Load Balancer)](./로드%20밸런서(Load%20Balancer)/README.md) : 요청을 여러 서버에 나눠 보내는 장치

<br/>

## 네트워크
요청이 서버까지 찾아가고, 빠르고 안전하게 오가게 하는 용어다.

- [DNS(Domain Name System)](../04_네트워크%20용어(Network%20Terms)/DNS(Domain%20Name%20System)/README.md) : 도메인 이름을 IP 주소로 바꿔 주는 체계 (04장)
- [CDN(Content Delivery Network)](../04_네트워크%20용어(Network%20Terms)/CDN(Content%20Delivery%20Network)/README.md) : 파일을 사용자와 가까운 서버에서 보내 주는 서비스 (04장)
- [SSL 인증서(SSL and TLS Certificate)](./SSL%20인증서(SSL%20and%20TLS%20Certificate)/README.md) : HTTPS 연결에서 사이트가 진짜임을 보증하는 증명서

<br/>

## 운영
서비스를 빠르고 안정적으로 유지하는 데 쓰는 용어다.

- [캐시(Cache)](./캐시(Cache)/README.md) : 한 번 가져온 데이터를 가까운 곳에 잠시 저장해 두는 것
- [모니터링(Monitoring)](./모니터링(Monitoring)/README.md) : 서버와 서비스의 상태를 지켜보고 문제를 알리는 일
- [스케일 아웃(Scale-out)](./스케일%20아웃(Scale-out)/README.md) : 서버 대수를 늘려 처리 능력을 키우는 방법

<br/>

[목차](../README.md) | [이전 장: 배포 용어](../08_배포%20용어(Deployment%20Terms)/README.md) | [다음 장: 테스트 원칙 12가지](../10_테스트%20원칙%2012가지(Testing%20Principles)/README.md)
