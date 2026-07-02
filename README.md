# KubeReleaseLab

Kubernetes의 기본 리소스와 배포 과정을 직접 구성하고 장애 진단부터 GitOps 기반 배포와 자동 롤백까지 단계적으로 학습하는 프로젝트입니다.

## 프로젝트 목적

단순히 여러 DevOps 도구를 사용하는 데 그치지 않고 각 구성 요소가 어떻게 연결되고 동작하는지 이해하는 것을 목표로 합니다.

- Kubernetes 기본 리소스와 동작 원리 학습
- 배포 및 네트워크 장애 재현과 원인 분석
- 컨테이너 이미지 빌드와 CI 자동화
- GitOps 기반 Kubernetes 배포 구성
- 모니터링 지표를 활용한 안전한 배포와 롤백 실습

## 목표 배포 흐름

```text
Code Push
  → Test
  → Docker Image Build
  → Image Security Scan
  → Container Registry Push
  → GitOps Manifest Update
  → Kubernetes Deployment
  → Canary Analysis
  → Promotion or Rollback
```

## 주요 학습 내용

1. Docker와 로컬 Kubernetes 환경 구성
2. Pod, Deployment, Service 등 기본 리소스 구성
3. Kubernetes 장애 재현 및 트러블슈팅
4. GitHub Actions 기반 CI 구성
5. Argo CD 기반 GitOps 배포
6. Prometheus와 Argo Rollouts 기반 카나리 배포 및 롤백
7. 컨테이너 보안 검사와 운영 문서화

## 예정 기술 스택

| 구분 | 기술 |
| --- | --- |
| Application | Python, FastAPI |
| Container | Docker |
| Kubernetes | kind, kubectl |
| CI | GitHub Actions |
| Container Registry | GitHub Container Registry |
| GitOps CD | Argo CD |
| Progressive Delivery | Argo Rollouts |
| Monitoring | Prometheus, Grafana |
| Security | Trivy |

> 기술 스택과 구성은 학습 및 검증 과정에서 변경될 수 있습니다.

## 진행 상태

현재 프로젝트 환경을 구성하고 있습니다.

구현이 진행되면 실행 방법, 아키텍처, 배포 과정과 트러블슈팅 기록을 추가할 예정입니다.

## 문서

프로젝트 진행에 따라 다음 내용을 정리합니다.

- 로컬 실행 및 Kubernetes 배포 방법
- 시스템 아키텍처와 배포 흐름
- 장애 재현 및 트러블슈팅 과정
- 카나리 배포와 자동 롤백 검증 결과
- 프로젝트의 한계와 개선 방향
