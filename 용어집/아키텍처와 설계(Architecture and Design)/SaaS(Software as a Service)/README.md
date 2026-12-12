## SaaS란 ?
- SaaS(Software as a Service, 서비스형 소프트웨어)는 소프트웨어를 내 컴퓨터에 설치하지 않고, 제공자가 운영하는 것을 인터넷으로 접속해 쓰는 방식이다
- 클라우드 서비스를 나누는 세 모델(SaaS, PaaS, IaaS) 중 사용자가 관리할 것이 가장 적은 모델이다
- 세 모델의 정의는 미국 국립표준기술연구소(NIST)의 클라우드 정의 문서(SP 800-145, 2011년 9월)를 따른다

### 서비스 (Service)
사전적 의미는 남을 위해 해 주는 일, 봉사다. 고대 프랑스어 servise를 거쳐 라틴어 servitium(종살이)에서 왔고, servitium은 servus(종, 노예)에서 나왔다(Online Etymology Dictionary service, Merriam-Webster service). 남의 일을 대신 해 준다는 뜻이 이어져 오늘날의 서비스가 되었다.

### 서비스형 (as a Service)
as a Service는 물건을 파는 대신 그 물건이 하는 일을 서비스로 제공한다는 뜻이다. 소프트웨어에서는 프로그램을 사서 설치하는 대신, 제공자가 돌리고 있는 프로그램을 빌려 쓰는 것을 말한다.

차를 사는 대신 택시를 타는 것과 같다. 정비, 보험, 주유는 택시 회사가 맡고, 승객은 목적지만 말하면 된다.

<br/>

## SaaS, PaaS, IaaS
NIST SP 800-145는 세 모델을 사용자가 무엇을 직접 관리하느냐로 구분한다. 아래로 갈수록 사용자가 관리할 범위가 넓어진다.

| 모델 | 제공하는 것 | 사용자가 관리하는 것 | 예시 |
| --- | --- | --- | --- |
| SaaS(서비스형 소프트웨어) | 완성된 애플리케이션 | 사용자별 설정 정도 | Gmail, Notion, Slack |
| PaaS(Platform as a Service, 서비스형 플랫폼) | 애플리케이션을 올려 돌릴 실행 환경 | 내가 만든 애플리케이션과 그 설정 | Vercel, Heroku |
| IaaS(Infrastructure as a Service, 서비스형 인프라) | 처리 능력, 저장소, 네트워크 같은 기본 컴퓨팅 자원 | 운영체제, 저장소, 배포한 애플리케이션, 일부 네트워크 구성 요소(방화벽 등) | AWS EC2, Google Compute Engine |

예시 열은 NIST 문서가 아니라 흔히 드는 예이고, 실제 서비스는 경계가 섞인 경우가 많다. platform은 단(壇), 발판이고 infrastructure는 infra(아래)와 structure(구조)가 합쳐져 밑바탕 구조라는 뜻이다(확인 필요).

<br/>

## 읽는 법
SaaS는 보통 "사스"라고 한 단어로 읽는다. PaaS는 "파스", IaaS는 "아이아스" 또는 "이아스"로 읽는다(업계에서 흔히 쓰는 발음이고 정해진 표준은 없다, 확인 필요). 우리말로는 중증 급성 호흡기 증후군 SARS와 똑같이 사스라고 적어서 헷갈리기 쉽다.

<br/>

## 이 용어가 나오는 노트
- [SaaS](../../../Architecture/SaaS(Software%20as%20a%20Service)/README.md)는 SaaS를 쓰는 이유와 세 모델의 차이를 다룬다
- [아키텍처 종류](../../../Architecture/아키텍처%20종류(Architecture%20Types)/README.md)

[용어집 목차](../../README.md)
