# Commit Convention

이 프로젝트는 [Conventional Commits](https://www.conventionalcommits.org/) 규칙을 따릅니다. **commitlint**로 커밋 메시지 형식을 검증하고, **lefthook**이 Git 훅(`commit-msg`)을 통해 커밋할 때마다 이 검증을 자동으로 실행합니다. 형식에 맞지 않는 커밋 메시지는 그 자리에서 커밋 자체가 거부됩니다.

## 형식

```
<타입>: <설명>
```

- 타입은 영어 소문자
- 설명은 한글로 작성 (영어 설명도 무방)
- scope는 생략

## 타입

| 타입 | 용도 |
|---|---|
| `feat` | 새로운 기능 추가 |
| `fix` | 버그 수정 |
| `refactor` | 동작 변화 없는 코드 개선 |
| `chore` | 빌드, 설정, 도구 등 코드 외적인 변경 |
| `docs` | 문서 작업 |
| `test` | 테스트 코드 추가/수정 |
| `style` | 코드 포맷팅 등 스타일 변경 (로직 변화 없음) |
| `perf` | 성능 개선 |
| `ci` | CI 설정 변경 |
| `build` | 빌드 시스템, 의존성 변경 |

브랜치 타입 접두사([[Git Flow]] 참고)와 동일한 체계를 씁니다.

## 규칙

- 타입은 위 목록에 정의된 것만 사용 가능 (`type-enum`)
- 타입은 반드시 존재해야 함, 소문자로만 작성 (`type-empty`, `type-case`)
- 설명(subject)은 비어있으면 안 됨 (`subject-empty`)
- 설명 끝에 마침표(`.`)를 붙이지 않음 (`subject-full-stop`)
- 제목 줄은 최대 100자 (`header-max-length`)

## Good Case

```
feat: 로그 대시보드 provisioning 추가
fix: 게시글 좋아요 토글 동시성 이슈 수정
refactor: catch (Exception) 남용 제거 및 구체적 예외 타입으로 전환
chore: checkstyle 위반 검사를 blocking으로 전환
```

## Bad Case

```
foo: 이거 안됨              ← 정의되지 않은 타입 (type-enum 위반)
설명만 있음                  ← 타입 자체가 없음 (type-empty 위반)
feat:                       ← 설명이 비어있음 (subject-empty 위반)
feat: 로그인 기능 추가.       ← 설명 끝에 마침표 (subject-full-stop 위반)
FEAT: 로그인 기능 추가        ← 타입이 대문자 (type-case 위반)
```

## 본문(body)이 필요할 때

한 줄로 설명이 부족하면, 빈 줄 하나 띄우고 상세 내용을 적습니다.

```
feat: Prometheus/Grafana/Loki/Alloy 관측 스택 로컬 환경 구축

- Actuator/Micrometer로 /actuator/prometheus 메트릭 노출
- Grafana에 Prometheus/Loki 데이터소스 및 대시보드 provisioning으로 자동 구성
- Alloy가 앱 로그를 읽어 Loki로 전송하도록 파이프라인 구성
```

## 사용 도구

| 도구 | 역할 |
|---|---|
| [commitlint](https://commitlint.js.org/) | 커밋 메시지 형식 검증 |
| [lefthook](https://github.com/evilmartians/lefthook) | Git 훅 매니저, `commit-msg` 훅에서 commitlint 실행 |
