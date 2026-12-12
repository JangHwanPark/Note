## 모노레포란 ?
- 여러 애플리케이션과 공통 패키지를 [저장소](../../협업과%20오픈%20소스(Collaboration%20and%20Open%20Source)/저장소(Repository)/README.md) 하나에 함께 두고 관리하는 방식이다
- 앱마다 저장소를 따로 두는 방식은 폴리레포(Polyrepo)라고 부른다
- 자바스크립트 모노레포에서는 저장소는 하나지만 그 안의 프로젝트가 각자 `package.json` 을 가진 독립된 [패키지](../패키지(Package)/README.md)로 나뉜다

### 모노레포 (Monorepo)
mono와 repo를 붙인 말이다. mono-는 하나, 홀로라는 뜻의 그리스어 monos에서 온 접두사다(Dictionary.com mono-, Wiktionary mono-). monorail(모노레일), monologue(독백)에도 같은 mono-가 들어 있다. repo는 저장소를 뜻하는 repository의 줄임말이다. 합치면 말 그대로 저장소 하나다. 이 합성어를 누가 언제 처음 썼는지는 확인 필요다.

공학적으로는 웹 앱, 관리자 앱, 공통 UI 패키지처럼 서로 관련된 프로젝트를 한 저장소에 두는 구조를 말한다. 이름의 하나는 저장소가 하나라는 뜻이지, 프로젝트가 하나라는 뜻이 아니다. 모든 코드를 한 덩어리로 묶은 프로그램(모놀리스, Monolith)과 헷갈리기 쉬운데 다른 말이다.

한 건물 안에 여러 가게가 입점한 상가와 같다. 가게마다 간판과 장부는 따로지만, 전기와 수도 같은 공용 설비는 함께 쓴다.

<br/>

## 왜 알아야 할까
여러 앱이 공통 코드를 함께 쓸 때 저장소가 나뉘어 있으면, 공통 코드를 고칠 때마다 패키지를 배포하고 각 앱에서 버전을 올려야 한다. 모노레포에서 공통 패키지를 소스 그대로 가져다 쓰게 해 두었다면, 공통 패키지를 고치는 즉시 같은 저장소의 앱이 그 코드를 쓴다. 변경 하나가 여러 앱에 미치는 영향을 커밋 하나, PR 하나로 확인할 수 있다.

대신 저장소가 커지면 설치와 빌드가 느려지고, 어느 패키지가 어느 패키지에 의존하는지 관리해야 한다. 그래서 도구를 나눠 쓴다. 패키지끼리 잇는 일은 패키지 매니저의 [워크스페이스](../워크스페이스(Workspace)/README.md)가 맡고, 빌드 결과를 캐시해 다시 빌드할 일을 줄이는 일은 Turborepo 같은 빌드 도구가 맡는다.

<br/>

## 읽는 법
monorepo는 모노레포로 쓰고 읽는다. 영어로는 모노리포에 가깝게 소리 나기도 한다. 강세 위치는 사전에서 찾지 못해 확인 필요다. polyrepo는 폴리레포다.

<br/>

## 이 용어가 나오는 노트
- [모노레포](../../../Architecture/모노레포(Monorepo)/README.md)는 pnpm workspace로 모노레포를 만드는 순서와 Turborepo, Changesets를 다룬다
- [아키텍처 종류](../../../Architecture/아키텍처%20종류(Architecture%20Types)/README.md)는 모노레포를 코드베이스 [아키텍처](../아키텍처(Architecture)/README.md)로 분류한다
- [TanStack Query 첫 기여 회고](../../../OpenSource/TanStack%20Query/README.md)는 큰 오픈 소스 모노레포에 처음 기여한 경험을 다룬다
- [Playwright](../../../SoftwareTest/Playwright/README.md)는 pnpm 모노레포에서 `--filter` 로 앱 하나를 골라 테스트를 돌리는 명령을 다룬다

[용어집 목차](../../README.md)
