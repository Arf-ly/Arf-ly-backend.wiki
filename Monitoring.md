## 개요

이 프로젝트는 **Prometheus + Grafana**로 메트릭을, **Loki + Grafana Alloy**로 로그를 관측합니다. 현재는 **로컬 개발 환경 기준으로만 구성**돼 있으며, 운영 서버 반영은 아직 진행되지 않았습니다.

| 도구 | 역할 |
|---|---|
| [Prometheus](https://prometheus.io/) | 앱 메트릭 수집 및 저장 (시계열 DB) |
| [Grafana](https://grafana.com/) | 메트릭/로그 시각화 대시보드 |
| [Loki](https://grafana.com/oss/loki/) | 로그 저장 및 검색 |
| [Grafana Alloy](https://grafana.com/docs/alloy/) | 로그 수집기 |

## 아키텍처

```mermaid
flowchart LR
    App[Spring Boot App] -->|/actuator/prometheus 스크랩| Prometheus
    App -->|로그 파일 기록| LogFile[logs/app.log]
    LogFile -->|tailing| Alloy
    Alloy -->|push| Loki
    Prometheus --> Grafana
    Loki --> Grafana
```

- Prometheus가 앱의 `/actuator/prometheus` 엔드포인트를 15초 주기로 직접 스크랩합니다 (Pull 방식)
- 앱은 로그를 콘솔뿐 아니라 `logs/app.log`에도 ECS(JSON) 형식으로 남기고, Alloy가 이 파일을 읽어 Loki로 전송합니다 (Push 방식)
- Grafana는 Prometheus와 Loki 둘 다 데이터소스로 연결돼 있으며, 관련 대시보드는 Provisioning 기반으로 컨테이너가 뜰 때 자동으로 생성됩니다

## 로컬에서 실행하기

```bash
mise run monitoring
```

앱 자체는 별도로 실행해야 합니다.

```bash
./gradlew bootRun --args='--spring.profiles.active=dev --firebase.key-path=src/main/resources/firebase/firebase-admin-key.json'
```

## 접속 정보

| 서비스 | 주소 | 계정 |
|---|---|---|
| Grafana | http://localhost:3000 | `admin` / `admin` |
| Prometheus | http://localhost:9090 | 없음 |
| Loki | http://localhost:3100 | 없음 (API만 제공, UI 없음) |
| Alloy | http://localhost:12345 | 없음 (파이프라인 상태 확인용) |

## 대시보드

Grafana에 접속하면 아래 두 대시보드가 자동으로 등록돼 있습니다.

- **JVM (Micrometer)** — 힙/논힙 메모리, GC, CPU, 스레드, HTTP 요청량/에러율/응답시간
- **Application Logs** — 로그량 추이(레벨별), 에러 개수, 실시간 로그 스트림, ERROR 전용 로그, 레벨별 비율

## 로그 보존 정책

로그 파일이 무한정 쌓이는 것을 방지하기 위해 아래 정책으로 자동 관리됩니다.

| 항목 | 값 |
|---|---|
| 파일 분할 기준 | 10MB |
| 보관 기간 | 30일 |
| 전체 용량 상한 | 500MB (초과 시 오래된 파일부터 삭제) |

## 참고 사항

- 관측 스택은 앱 동작에 필수가 아니므로 `mise run setup`(최초 세팅)에는 포함되지 않고, 필요할 때 `mise run monitoring`으로 별도 실행합니다.
- 현재 설정은 로컬 환경(앱이 컨테이너 밖에서 직접 실행되는 구조) 기준입니다. 운영 서버는 앱도 컨테이너로 도는 구조라 Prometheus 스크랩 대상, Alloy 로그 수집 방식(파일 tailing → Docker 로그 직접 수집)이 달라져야 하며, 아직 반영 전입니다.
