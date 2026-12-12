## CVE란 ?
- 공개된 [취약점](../취약점(Vulnerability)/README.md)마다 붙이는 공통 식별 번호다. `CVE-연도-번호` 형식으로 쓴다
- 같은 결함을 여러 회사와 도구가 같은 이름으로 부를 수 있게 해 준다
- 번호만 붙일 뿐 심각도를 매기지는 않는다. 심각도는 [CVSS](../CVSS(Common%20Vulnerability%20Scoring%20System)/README.md)가 따로 맡는다

### CVE (Common Vulnerabilities and Exposures)
세 단어로 이루어진 이름이다. common은 공통의, vulnerabilities는 취약점들, exposures는 노출들이라는 뜻이다. 합치면 공통으로 쓰는 취약점과 노출 목록이라는 뜻이 된다.

exposure의 사전적 의미는 드러냄, 노출, 보호 없이 내놓아짐이다. 동사 expose(드러내다, 보호 없이 내놓다)의 명사형이고, expose는 라틴어 exponere(밖에 내놓다, 드러내 보이다)로 거슬러 올라간다. exponere는 ex-(밖으로)와 ponere(놓다)가 합쳐진 말이다(Online Etymology Dictionary expose, Merriam-Webster expose). 보안에서 exposure는 그 자체로 취약점이라 하기는 어렵지만 공격자에게 정보나 발판을 내주는 약점을 가리키는 말로 쓰였다(CVE 용어 정의 원문 대조는 확인 필요).

공학적으로는 1999년에 시작된 CVE 프로그램이 관리하는 취약점 식별 체계를 말한다. MITRE가 운영하고 미국 국토안보부(DHS) 소속 사이버보안·인프라보안청(Cybersecurity and Infrastructure Security Agency, CISA)이 후원해 왔다(CVE 프로그램 소개, MITRE 블로그 A Look at the CVE and CVSS Relationship). 2025년 계약 갱신 논란 이후의 운영 구조는 확인 필요다. 번호를 받은 취약점 하나하나를 CVE 레코드(CVE Record)라고 부른다.

책마다 붙는 국제 표준 도서 번호(ISBN)와 같다. 번호만 대면 어느 서점이나 도서관에서든 같은 책을 가리키지만, 그 책이 좋은 책인지는 번호가 알려 주지 않는다.

<br/>

## 왜 알아야 할까
여러 회사가 같은 결함을 저마다 다른 이름으로 부르면 내가 쓰는 제품이 해당하는지 맞춰 보기 어렵다. CVE 번호가 있으면 공지, 보안 업체 분석, 취약점 점검 도구의 결과를 같은 번호로 묶어 찾을 수 있다.

다만 CVE 번호 하나가 결함 하나를 뜻하지는 않는다. 원격 코드 실행 사태 정리 노트 4장의 PeopleSoft 사건에서 CVE-2026-35273 하나는 실제로 서로 다른 결함 세 개를 엮은 것이었다는 분석이 나왔다. 제작사가 여러 결함을 한 번호로 묶어 고치면, 바깥에서는 공격 경로가 몇 개였는지 알기 어렵다. 반대로 1장에서 Next.js 쪽에 따로 발급된 CVE-2025-66478은 나중에 CVE-2025-55182의 중복으로 정리됐다. 같은 결함에 번호가 둘 붙었다가 하나로 합쳐진 경우다.

<br/>

## 읽는 법
CVE는 알파벳대로 씨브이이라고 읽는다. exposure는 익스포저로 읽고, 강세는 po(포)에 둔다(사전 원문 대조는 확인 필요).

<br/>

## 이 용어가 나오는 노트
- [원격 코드 실행 사태 정리](../../../보안(Security)/원격%20코드%20실행%20사태%20정리(RCE%20Incidents%202025-2026)/README.md)의 먼저 알아둘 용어 절은 CVE, CVSS, KEV를 함께 다루고, 사건 한눈에 보기 표는 네 사건의 CVE 번호를 모아 둔다
- [리액트 서버 컴포넌트 RCE](../../../보안(Security)/원격%20코드%20실행%20사태%20정리(RCE%20Incidents%202025-2026)/01_리액트%20서버%20컴포넌트%20RCE(React2Shell)/README.md)는 중복으로 정리된 CVE와 패치 뒤 이어진 후속 CVE들을 다룬다
- [오라클 PeopleSoft와 EBS](../../../보안(Security)/원격%20코드%20실행%20사태%20정리(RCE%20Incidents%202025-2026)/04_오라클%20PeopleSoft와%20EBS(Oracle)/README.md)는 CVE 하나가 결함 세 개를 엮은 것이었다는 분석을 다룬다

[용어집 목차](../../README.md)
