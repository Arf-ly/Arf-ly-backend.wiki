## 개요

코드 스타일은 **Spotless**가 자동으로 정리하고, 잠재적 버그로 이어질 수 있는 패턴은 **Checkstyle**이 검사합니다. 커밋할 때 lefthook의 `pre-commit` 훅에서 포맷팅 → 린트 순서로 자동 실행됩니다.

## 포맷터 (Spotless)

| 규칙 | 내용 |
|---|---|
| `palantir-java-format` | 4칸 들여쓰기 기반 포맷 (Google 스타일의 2칸 대신 채택) |
| `importOrder` | import 순서 통일 |
| `removeUnusedImports` | 사용하지 않는 import 자동 제거 |
| `trimTrailingWhitespace` | 줄 끝 공백 제거 |
| `endWithNewline` | 파일 끝 개행 보장 |
| `formatAnnotations` | 어노테이션이 여러 개일 때 줄바꿈 정리 |
| `ratchetFrom origin/main` | `main` 대비 변경된 파일만 검사 (기존 코드 전체 재포맷 방지) |

포맷 위반은 커밋 시 **자동으로 고쳐지고 재스테이징**됩니다 (`spotlessApply`).

## 린터 (Checkstyle)

스타일 강제보다는, **컴파일은 되지만 런타임에 조용히 잘못 동작할 수 있는 패턴**을 잡는 데 초점을 둡니다.

| 규칙 | 잡아내는 문제 |
|---|---|
| `EmptyCatchBlock` | 예외를 잡고 아무 처리도 안 하는 코드 |
| `IllegalCatch` | `catch (Exception e)`처럼 지나치게 넓은 예외 처리 |
| `EqualsHashCode` | `equals()`만 오버라이드하고 `hashCode()`는 안 맞춘 경우 |
| `FallThrough` | switch문에서 `break` 누락으로 다음 case까지 실행되는 것 |
| `MissingSwitchDefault` | switch문에 `default`가 없어 예외 케이스를 놓치는 것 |
| `StringLiteralEquality` | 문자열을 `==`로 비교 (참조 비교라 값이 같아도 false 가능) |
| `InnerAssignment` | 조건문 안에서 대입 (`==`를 `=`로 오타 낸 경우 등) |
| `ModifiedControlVariable` | for문 루프 변수를 body 안에서 직접 수정 |
| `CovariantEquals` | `equals(Object)`가 아닌 특정 타입으로 오버로딩해서 실제로는 오버라이드가 안 되는 경우 |

의도적으로 넓게 예외를 잡아야 하는 경우(배치 루프 등)는 주석으로 예외 처리합니다.

```java
// CHECKSTYLE:OFF: IllegalCatch -- 파일 하나가 실패해도 나머지 처리는 계속돼야 함
} catch (Exception e) {
    ...
}
// CHECKSTYLE:ON: IllegalCatch
```

## 실행 방법

```bash
mise run lint
```

또는 커밋할 때 자동으로 실행됩니다 (lefthook `pre-commit`).

## 사용 스택

| 도구 | 역할 |
|---|---|
| [Spotless](https://github.com/diffplug/spotless) | 코드 포맷터 (palantir-java-format 기반) |
| [Checkstyle](https://checkstyle.org/) | 정적 분석 린터 |
