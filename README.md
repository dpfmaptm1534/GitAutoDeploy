# GitAutoDeploy

**Lightweight continuous deployment for legacy Java applications**

`Windows Batch` · `Git` · `Maven` · `Tomcat` · `Java`

Windows 환경의 전자정부프레임워크/Spring Java 애플리케이션을 대상으로 Git 변경 확인, WAR 빌드 및 Tomcat 배포를 자동화한 스크립트입니다.

## Architecture

```mermaid
flowchart LR
  Git["Git master branch"] --> Poll["Change detection"]
  Poll --> Pull["Git pull"]
  Pull --> Maven["Maven · WAR build"]
  Maven --> Tomcat["Tomcat deployment"]
```

## Deployment modes

| Script | Behavior |
| :--- | :--- |
| [continuousDeploy.bat](continuousDeploy.bat) | 최초 1회 배포 후 반복적으로 master 변경 사항 확인(기본 5초). 변경 시 pull, WAR 생성 및 배포. |
| [oneOffDeploy.bat](oneOffDeploy.bat) | 1회 배포 방식. Windows 작업 스케줄러 등으로 실행 가능. |

## Environment

- Windows · Git · Java · Maven · Tomcat 8.5
- 전자정부프레임워크 3.1 / Spring
- 공통 master 브랜치와 개인 작업 브랜치를 사용하는 워크플로를 가정합니다.

## Configuration and operation

실행 전 배치 파일의 저장소, Maven, Tomcat 및 파일 경로가 사용 환경과 일치하는지 확인하세요. 운영 서버에 직접 실행하면 배포 및 서비스 상태에 영향을 줄 수 있으므로 먼저 테스트 환경에서 검증하고 기존 배포본을 보관하세요.

## Limitations

- 반복 모드는 CMD 창이 실행된 상태여야 합니다.
- 기존 백그라운드 실행 실험에서는 CMD 프로세스가 중복 생성되거나 오류 확인이 어려운 문제가 있었습니다.
- 테스트·승인·롤백을 갖춘 일반적인 CI/CD 플랫폼이 아닌, 당시 레거시 Windows 환경에 맞춘 자동화 방식입니다.
