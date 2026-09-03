## 사전 준비

- [mise](https://mise.jdx.dev/) — Java/Node/lefthook/Redis 버전 관리
- [Docker](https://www.docker.com/) — 로컬 Postgres 실행용

## 1. 최초 세팅

```bash
mise run setup
```

한 줄로 아래가 전부 자동으로 처리됩니다.

- Java, Node, lefthook, Redis 설치 (`mise install`)
- commitlint 등 npm 패키지 설치 (`npm install`)
- Git 훅 연결 (`lefthook install`)
- `.env.example`을 복사해 `.env` 생성 (이미 있으면 덮어쓰지 않음)

## 2. `.env` 값 채우기

생성된 `.env`에 값을 채워야 합니다. 항목에 따라 성격이 다릅니다.

### 자유롭게 정해도 되는 값
로컬 전용이라 아무 값이나 넣어도 동작합니다.

| 변수 | 설명 |
|---|---|
| `DB_USER`, `DB_PASSWORD`, `DB_NAME` | 로컬 Postgres 계정 정보 (아래 3번의 docker-compose와 같은 값이면 됨) |
| `ACCESS_SECRET`, `REFRESH_SECRET`, `PASSWORD_RESET_SECRET` | JWT 서명용 시크릿 (로컬에서 로그인 테스트만 되면 되므로 임의 문자열 가능) |
| `ACCESS_EXPIRATION`, `REFRESH_EXPIRATION`, `PASSWORD_RESET_EXPIRATION` | 토큰 만료 시간(분) |
| `TEST_USER_ID`, `TEST_USER_PASSWORD` | 테스트 계정 |

### 팀에서 실제 값을 받아야 하는 것
외부 서비스에 실제로 등록된 값이라 임의로 만들 수 없습니다. 

| 변수 | 용도 |
|---|---|
| `GOOGLE_CLIENT_ID`, `GOOGLE_SECRET`, `GOOGLE_TYPE` | 구글 OAuth |
| `KAKAO_CLIENT_ID`, `KAKAO_SECRET` | 카카오 OAuth |
| `NAVER_CLIENT_ID`, `NAVER_SECRET` | 네이버 OAuth |
| `AWS_ACCESS_KEY`, `AWS_SECRET_KEY`, `S3_BUCKET_NAME` | 파일 업로드(S3) |
| `GOOGLE_MAP_KEY` | 병원 지도 기능 |
| `AI_MODEL_ADDRESS` | 사내 AI 진단 모델 서버 주소 |
| `OPENAI_ACCESS_KEY` | 관리법 생성(OpenAI) |
| `FIREBASE_LOCAL_KEY_PATH` | 아래 4번 참고 |

### 로컬 개발에는 필요 없는 값
`DOCKER_USERNAME`, `FIREBASE_PROD_KEY_PATH`는 배포 파이프라인 전용이라 로컬에서는 비워둬도 됩니다.

## 3. DB / Redis 실행

```bash
docker compose up -d postgres
redis-server --daemonize yes
```

## 4. Firebase 로컬 키 파일

팀에서 `firebase-admin-key.json`을 받아 아래 경로에 둡니다.

```
src/main/resources/firebase/firebase-admin-key.json
```

`.env`의 `FIREBASE_LOCAL_KEY_PATH`가 이 경로를 가리키도록 설정돼 있으면 됩니다.

## 5. 앱 실행

```bash
./gradlew bootRun --args='--spring.profiles.active=dev'
```

## 6. 정상 동작 확인

```bash
curl http://localhost:8080/actuator/health
# {"groups":["liveness","readiness"],"status":"UP"}
```
