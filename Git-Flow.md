# Git Flow

## 개요
이 프로젝트는 **GitHub Flow** 전략을 사용합니다. `main` 브랜치 하나만 항상 배포 가능한 상태로 유지하고, 모든 작업은 `main`에서 갈라져 나온 짧은 수명의 브랜치에서 진행한 뒤 PR로 다시 `main`에 합류합니다.

## 브랜치 구조

- **`main`** — 항상 배포 가능한 상태를 유지하는 유일한 영구 브랜치
- **`{type}/작업-내용`** — 기능 개발용 임시 브랜치 (작업 완료 후 삭제)

```mermaid
gitGraph
   commit
   commit
   branch feat/example
   checkout feat/example
   commit
   commit
   checkout main
   merge feat/example
   commit
   branch fix/example
   checkout fix/example
   commit
   checkout main
   merge fix/example
```

## 브랜치 타입 접두사

| 접두사 | 용도 | 예시 |
|---|---|---|
| `feat/` | 새로운 기능 추가 | `feat/checkstyle` |
| `fix/` | 버그 수정 | `fix/login-redirect` |
| `refactor/` | 동작 변화 없는 코드 개선 | `refactor/user-service` |
| `chore/` | 빌드, 설정, 도구 등 코드 외적인 변경 | `chore/update-deps` |
| `docs/` | 문서 작업 | `docs/api-guide` |
| `test/` | 테스트 코드 추가/수정 | `test/user-service` |

브랜치 이름은 케밥 케이스(kebab-case)를 따릅니다.

## 작업 흐름

1. **개발**: `main`에서 새 브랜치 생성, 작업 후 커밋 (Commit Convention 준수)
2. **PR**: `main`으로 PR 생성, PR 템플릿 사용, `mise run lint`/`mise run test` 통과 확인
3. **머지**: 리뷰 승인 후 **Merge commit** 방식으로 병합

## 핵심 규칙

- 브랜치 네이밍: `{타입}/케밥-케이스-이름`
- 머지 방식: Merge commit (PR의 커밋 이력을 그대로 유지)
- 머지 후 브랜치는 삭제
