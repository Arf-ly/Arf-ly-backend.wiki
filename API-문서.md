## 개요

API 문서는 [springdoc-openapi](https://springdoc.org/)로 자동 생성됩니다. 컨트롤러/DTO 코드에 붙은 어노테이션을 기반으로 문서가 만들어지므로, 별도 문서를 손으로 관리할 필요가 없습니다.

## 접속 주소

| 환경 | 주소 |
|---|---|
| 로컬 | http://localhost:8080/swagger-ui/index.html |
| 운영 | `http://{EC2_HOST}:8080/swagger-ui/index.html` |

원본 OpenAPI 스펙(JSON)은 `/v3/api-docs`에서 확인할 수 있습니다. 두 경로 모두 인증 없이 접근 가능하도록 Security 설정에서 예외 처리돼 있습니다.

## 인증(JWT)이 필요한 API 테스트하기

1. Swagger UI 우측 상단 **Authorize** 버튼 클릭
2. `Bearer {토큰}` 형식이 아니라 **토큰 값만** 입력 (Swagger가 자동으로 `Bearer `를 붙여줍니다)
3. 이후 요청부터는 자동으로 `Authorization` 헤더가 포함됩니다

인증 방식은 `SwaggerConfig`에서 HTTP Bearer(JWT)로 정의돼 있습니다.

## 문서 작성 규칙

컨트롤러와 DTO에 아래 어노테이션을 붙이면 Swagger UI에 자동으로 반영됩니다.

| 어노테이션 | 위치 | 역할 |
|---|---|---|
| `@Tag` | 컨트롤러 클래스 | API 그룹 이름/설명 |
| `@Operation` | 컨트롤러 메서드 | 개별 API 설명 |
| `@Schema` | DTO 필드 | 필드 설명, 예시 값 |

```java
@Tag(name = "회원", description = "회원가입/로그인 관련 API")
@RestController
public class MemberController { ... }
```

```java
public class UpdateUserRequest {
    @Schema(description = "닉네임", example = "구름이집사")
    private String nickname;
}
```

## 참고 사항

- `@Operation`, `@Schema` 등은 필수는 아니지만, 붙여둘수록 Swagger UI에서 API 의도가 명확해집니다. 특히 프론트엔드와 협업할 때 유용합니다.
