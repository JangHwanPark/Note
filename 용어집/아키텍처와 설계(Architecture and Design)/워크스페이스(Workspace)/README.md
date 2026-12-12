## 워크스페이스란 ?
- 패키지 매니저가 한 저장소 안의 여러 [패키지](../패키지(Package)/README.md)를 한 묶음으로 다루게 하는 기능이다
- pnpm에서는 저장소 루트에 `pnpm-workspace.yaml` 을 두고, 거기 적은 경로 아래 폴더를 각각 패키지로 본다
- npm과 yarn도 워크스페이스를 지원한다. 둘은 별도 파일 대신 루트 `package.json` 의 `workspaces` 필드에 경로를 적는다(npm 문서 package.json workspaces, Yarn 문서 Workspaces). npm은 7부터 지원한다고 알려져 있고(확인 필요), npm CLI v7.24.2 문서에 이 필드가 실려 있다
- [모노레포](../모노레포(Monorepo)/README.md)를 만들 때 쓴다

### 워크스페이스 (Workspace)
work(일)와 space(공간)를 붙인 말로, 사전적 의미는 일하는 공간, 작업 공간이다. Merriam-Webster는 한 사람이 특정한 일을 하는 공간이라는 뜻으로 1881년에 처음 쓰였다고 적는다(Merriam-Webster workspace). Online Etymology Dictionary는 컴퓨터에서 작업 내용을 담아 두는 공간이라는 뜻을 1959년(확인 필요)으로 적는다(Online Etymology Dictionary workspace).

공학적으로는 편집기와 패키지 매니저에서 가리키는 것이 다르다. 편집기에서는 함께 열어 두고 작업하는 폴더와 설정의 묶음을 말한다(확인 필요). 패키지 매니저에서는 함께 설치하고 서로 이어 쓰는 패키지들의 묶음을 말한다. 여러 패키지가 한 작업 공간을 나눠 쓴다는 점이 이름에 담겨 있다.

공방과 같다. 목수, 칠장이가 각자 자기 작업대를 쓰지만 같은 공방 안에 있어서, 옆 작업대에서 만든 부품을 밖에 주문하지 않고 바로 가져다 쓴다.

<br/>

## 어떻게 동작할까
pnpm은 `pnpm-workspace.yaml` 의 `packages` 에 적은 경로를 보고 어떤 폴더가 패키지인지 안다.

```yaml
packages:
  - apps/*
  - packages/*
```

앱에서 같은 저장소의 패키지를 가져다 쓸 때는 `--workspace` 를 붙여 추가한다. 모노레포 노트의 예는 아래와 같다.

```bash
pnpm --filter web add @my/ui --workspace
```

모노레포 노트는 pnpm 10.23.0 기본 설정에서 `@my/ui` 의 `version` 이 `1.0.0` 일 때 `apps/web/package.json` 에 `"@my/ui": "workspace:*"` 가 들어가는 것을 확인했다. `workspace:` 는 배포된 버전이 아니라 저장소 안의 코드를 쓴다는 표시다. `workspace:*` 와 `workspace:^` 중 무엇이 들어갈지는 `save-workspace-protocol` 설정과 패키지의 `version` 에 따라 달라진다.

`workspace:` 프로토콜은 pnpm과 Yarn 2 이상이 지원한다(pnpm 문서 Workspace, Yarn 문서 Protocols). Yarn 1에는 이 프로토콜이 없고, npm도 이해하지 못해 `workspace:` 가 적힌 `package.json` 을 설치하면 `EUNSUPPORTEDPROTOCOL` 오류를 낸다는 보고가 있다(npm 쪽 동작은 확인 필요). pnpm은 배포할 때 이 표시를 일반 버전으로 바꿔 준다(pnpm 문서 Workspace).

<br/>

## 읽는 법
workspace는 워크스페이스로 쓰고 읽는다. 강세는 첫 음절 "워크"에 둔다(사전 원문 대조는 확인 필요).

<br/>

## 이 용어가 나오는 노트
- [모노레포](../../../Architecture/모노레포(Monorepo)/README.md)는 `pnpm-workspace.yaml` 을 만들고 `--workspace` 로 공통 패키지를 추가하는 순서를 다룬다
- [Playwright](../../../SoftwareTest/Playwright/README.md)는 pnpm 워크스페이스에서 `--filter web` 으로 `web` 패키지를 골라 테스트를 돌리는 명령을 다룬다

[용어집 목차](../../README.md)
