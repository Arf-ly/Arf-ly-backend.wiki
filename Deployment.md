## 개요

`main` 브랜치에 push되면 GitHub Actions가 빌드부터 EC2 배포까지 전 과정을 자동으로 수행합니다. 별도의 오케스트레이션 도구 없이 **EC2 인스턴스 하나 + docker-compose**로 운영됩니다.

## 파이프라인 흐름

```mermaid
flowchart LR
    A[main에 push] --> B[GitHub Actions 트리거]
    B --> C[Gradle 빌드]
    C --> D[Docker 이미지 빌드]
    D --> E[Docker Hub에 push]
    E --> F[SSH로 EC2 접속]
    F --> G[docker-compose pull/down/up]
    G --> H[운영 서버 반영 완료]
```

## 단계별 설명

1. **트리거**: `main` 브랜치에 push되면 워크플로우 시작
2. **빌드**: JDK 17로 `./gradlew clean build -x test` 실행 (테스트는 CI에서 생략)
3. **이미지 빌드/푸시**: Dockerfile 기준으로 이미지를 빌드해 Docker Hub에 push
4. **배포**: SSH로 EC2에 접속해 최신 이미지를 pull 받고, 기존 컨테이너를 내린 뒤 다시 올림
5. **정리**: 안 쓰는 이미지 정리

## 실행 환경

| 항목 | 값 |
|---|---|
| 클라우드 | AWS EC2 |
| 인스턴스 타입 | t3.micro (2 vCPU, RAM 1GB) |
| 배포 방식 | docker-compose (`docker-compose.prod.yml`) |

## 컨테이너 구성

| 컨테이너 | 이미지 | 포트 | 역할 |
|---|---|---|---|
| `arfly-server` | 직접 빌드 (Docker Hub push) | 8080 | Spring Boot 애플리케이션 |
| `postgres` | `postgres:15` | 5433 → 5432 | 메인 데이터베이스 |
| `redis` | `redis:latest` | 6379 | JWT 리프레시 토큰, 캐싱 |

앱 컨테이너는 `postgres`, `redis` 컨테이너 이름으로 서로를 찾습니다 (같은 docker-compose 네트워크).

## 참고 사항

- 현재 배포는 **무중단이 아닙니다** — `down` 후 `up`이라 배포 중 짧은 다운타임이 발생합니다.
- 로컬 개발 환경([[Monitoring]] 등)과 운영 환경(`docker-compose.prod.yml`)은 별도로 관리되며, 모니터링(Prometheus/Grafana/Loki)은 아직 운영에 반영되지 않았습니다.
