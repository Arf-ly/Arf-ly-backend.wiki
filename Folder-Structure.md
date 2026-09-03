## 개요

계층(controller/service/...) 기준이 아니라 **도메인(기능) 기준으로 먼저 나누고**, 그 안에서 계층별로 다시 나누는 구조입니다.

```
src/main/java/com/capstone/arfly
 ├─ common          # 여러 도메인이 공통으로 쓰는 코드
 ├─ member          # 회원/인증
 ├─ pet             # 반려동물
 ├─ community       # 커뮤니티(게시글/댓글)
 ├─ diagnosis       # AI 피부 진단
 ├─ hospital        # 동물병원 조회
 ├─ iot             # IoT 기기/센서 데이터
 ├─ walkRecord      # 산책 기록
 ├─ notification    # 알림(FCM, 복약 알림)
 └─ ad              # 광고
```

## 도메인 패키지 내부 구조

대부분의 도메인 패키지는 아래 5개 하위 패키지로 구성됩니다 (해당하는 것만 존재, 전부 필수는 아님).

```
{domain}
 ├─ controller   # HTTP 요청/응답 처리
 ├─ service      # 비즈니스 로직
 ├─ repository   # DB 접근 (Spring Data JPA)
 ├─ domain       # 엔티티
 └─ dto          # 요청/응답 객체
```

| 계층 | 책임 |
|---|---|
| `controller` | HTTP 요청을 받아 `service`를 호출하고, 응답을 반환. 비즈니스 로직을 직접 담지 않음 |
| `service` | 실제 비즈니스 로직, 트랜잭션 경계 |
| `repository` | `JpaRepository`를 상속한 인터페이스, DB 쿼리 |
| `domain` | JPA 엔티티. 도메인 규칙(예: 상태 변경 메서드)을 엔티티 안에 두는 걸 권장 |
| `dto` | 계층 간 데이터 전달 객체. 엔티티를 API 응답에 직접 노출하지 않기 위해 사용 |

## `common` 패키지

여러 도메인에서 공통으로 쓰는 코드가 모입니다. **특정 도메인 하나에만 관련된 코드는 여기 두지 않습니다.**

| 하위 패키지 | 내용 |
|---|---|
| `auth` | JWT 필터 등 인증 관련 |
| `config` | Security, Swagger, Firebase 등 설정 클래스 |
| `constant` | 여러 도메인이 공유하는 상수 |
| `domain` | 여러 도메인이 공유하는 엔티티 (예: 파일) |
| `dto` | 공통 응답 형식 등 |
| `exception` | `BusinessException`, `ErrorCode`, 전역 예외 핸들러 |
| `init` | 앱 시작 시 초기 데이터 세팅 (`CommandLineRunner`) |
| `repository` | 공통 엔티티에 대한 repository |
| `service` | 여러 도메인이 공유하는 서비스 (예: S3 업로더) |
| `util` | 유틸리티 클래스 |

## 새 코드를 어디에 둘지 판단하는 기준

- **한 도메인에서만 쓰는 코드** → 해당 도메인 패키지 (`community`, `pet` 등)
- **두 개 이상의 도메인이 같이 쓰는 코드** → `common`
- 애매하면 일단 도메인 패키지에 두고, 실제로 다른 도메인에서도 필요해지는 시점에 `common`으로 옮기는 걸 권장합니다 (미리 공통화하지 않기).

## DTO 네이밍

요청은 `~Request`(또는 `~RequestDto`), 응답은 `~Response`(또는 `~ResponseDto`) 접미사를 붙입니다. 기존 코드에 두 스타일이 섞여 있는데, 새로 작성하는 코드는 `~Request` / `~Response` 형태를 우선 권장합니다.
