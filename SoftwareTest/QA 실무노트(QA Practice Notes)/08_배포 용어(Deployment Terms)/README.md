## 이 장에서 다루는 것
- 출시 준비부터 배포, 배포 이후까지 QA가 실제로 쓰는 배포 용어 9개를 정리한다
- 이 가운데 스테이징, 핫픽스, 롤백은 [02장 개발 프로세스 용어](../02_개발%20프로세스%20용어(Development%20Process%20Terms)/README.md)에 이미 있어서 그쪽으로 연결하고, 나머지 6개를 이 장에 새로 정리한다
- 용어마다 폴더가 하나씩 있고, 아래 목록에서 바로 들어갈 수 있다

![QA가 실제로 쓰는 배포 용어 9가지 요약 이미지](./deployment-terms.png)

<br/>

## 준비
무엇을 내보낼지 만들고, 내보내기 전에 확인하는 단계의 용어다.

- [빌드(Build)](./빌드(Build)/README.md) : 소스 코드를 설치할 수 있는 파일로 만든 것
- [버전(Version)](./버전(Version)/README.md) : 출시할 때마다 붙는 번호
- [스테이징(Staging)](../02_개발%20프로세스%20용어(Development%20Process%20Terms)/스테이징(Staging)/README.md) : 운영 직전에 테스트하는 서버 (02장)

<br/>

## 배포
만든 것을 내보내고 사용자에게 공개하는 단계의 용어다.

- [배포와 릴리스(Deploy and Release)](./배포와%20릴리스(Deploy%20and%20Release)/README.md) : 빌드를 올리는 일과 사용자에게 공개하는 일
- [스토어 심사(App Review)](./스토어%20심사(App%20Review)/README.md) : 앱을 스토어에 공개하기 전에 받는 검토
- [서버 점검(Maintenance)](./서버%20점검(Maintenance)/README.md) : 서버 작업을 위해 서비스를 잠시 멈추는 것

<br/>

## 배포 이후
배포한 뒤 문제가 생기거나 예전 버전을 정리할 때의 용어다.

- [핫픽스(Hotfix)](../02_개발%20프로세스%20용어(Development%20Process%20Terms)/핫픽스(Hotfix)/README.md) : 운영 중 급한 문제를 바로 고쳐 내보내는 긴급 수정 (02장)
- [롤백(Rollback)](../02_개발%20프로세스%20용어(Development%20Process%20Terms)/롤백(Rollback)/README.md) : 문제가 생긴 배포를 이전 버전으로 되돌리는 것 (02장)
- [강제 업데이트(Force Update)](./강제%20업데이트(Force%20Update)/README.md) : 낮은 버전 앱의 사용을 막고 업데이트하게 하는 것

<br/>

[목차](../README.md) | [이전 장: 좋은 버그 리포트 체크 12가지](../07_좋은%20버그%20리포트%20체크%2012가지(Bug%20Report%20Checklist)/README.md) | [다음 장: 인프라 용어](../09_인프라%20용어(Infrastructure%20Terms)/README.md)
