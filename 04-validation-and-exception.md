# 4강. 입력값 검증(`@Valid`)과 전역 예외 처리

> **한 줄 요약**: 클라이언트가 메뉴 이름을 비워두거나 가격에 `-99999`원을 보낼 때, 컨트롤러마다 `if`문을 도배하지 말고 **Bean Validation(`@Valid`)**으로 자동 검증하고, **`@RestControllerAdvice`** 한곳에서 모든 에러를 깔끔한 JSON으로 통일해 응답합니다!

---

## 1. Bean Validation (`@Valid`) — 애노테이션만으로 자동 검증!

컨트롤러마다 `if (name == null || name.isBlank()) ... if (price < 0) ...`을 적으면 코드가 금방 지저분해집니다.
DTO 필드 위에 검증 규칙 애노테이션만 붙이고 컨트롤러 파라미터 앞에 **`@Valid`**만 달아주면 끝!

| 애노테이션 | 역할 | 적용 타입 |
| :--- | :--- | :--- |
| **`@NotBlank`** | `null`, `""`, `"   "`(공백만) 모두 차단! ⭐ | `String` |
| **`@NotNull`** | `null`만 차단 (`""`는 통과) | 모든 참조형 |
| **`@Min(100)` / `@Max(100000)`** | 숫자 최솟값 / 최댓값 제한 | 숫자 |
| **`@Positive`** | 양수(`> 0`)만 허용 | 숫자 |
| **`@Email`** | 이메일 형식 검사 | `String` |
| **`@Size(min = 2, max = 30)`** | 문자열 길이 / 리스트 크기 제한 | `String`, `List` |

```java
public record MenuCreateRequest(
        @NotBlank(message = "메뉴 이름은 필수입니다.")
        String name,

        @Min(value = 100, message = "메뉴 가격은 100원 이상이어야 합니다.")
        int price
) {}
```

---

## 2. 전역 예외 처리 (`@RestControllerAdvice` + `@ExceptionHandler`)

### 🏥 일상 비유: 아파트 중앙 고객센터
각 집(컨트롤러 50개)에서 `try-catch`로 에러를 따로따로 처리하면 응답 형식이 제각각이 됩니다.
**`@RestControllerAdvice`**는 모든 컨트롤러에서 던져진 예외를 **중앙 고객센터 한곳에서 가로채서 일관된 JSON 에러 포맷**으로 바꿔주는 마법사입니다!

```mermaid
flowchart LR
    C1["MenuController<br/>(예외 발생!)"] --> ADV["@RestControllerAdvice<br/>GlobalExceptionHandler"]
    C2["OrderController<br/>(예외 발생!)"] --> ADV
    ADV -->|"검증 실패"| R1["400 Bad Request + JSON"]
    ADV -->|"메뉴 없음"| R2["404 Not Found + JSON"]
    ADV -->|"예상 못한 버그"| R3["500 Server Error + 안전한 메시지"]
```

---

## 🧪 직접 따라 치는 실습: 검증 + 커스텀 예외 + 전역 에러 핸들러 완성

### 1) 공통 에러 응답 DTO & 커스텀 예외 (`common/error/`)
```java
package com.beancafe.web.common.error;

import java.time.LocalDateTime;

public record ErrorResponse(
        String code,
        String message,
        LocalDateTime timestamp
) {
    public static ErrorResponse of(String code, String message) {
        return new ErrorResponse(code, message, LocalDateTime.now());
    }
}
```
```java
package com.beancafe.web.common.error;

public class MenuNotFoundException extends RuntimeException {
    public MenuNotFoundException(Long id) {
        super("메뉴를 찾을 수 없습니다. id=" + id);
    }
}
```

### 2) 전역 예외 처리기 (`GlobalExceptionHandler.java`)
```java
package com.beancafe.web.common.error;

import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.MethodArgumentNotValidException;
import org.springframework.web.bind.annotation.ExceptionHandler;
import org.springframework.web.bind.annotation.RestControllerAdvice;

@RestControllerAdvice
public class GlobalExceptionHandler {

    // 1. @Valid 입력값 검증 실패 -> 400 Bad Request
    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<ErrorResponse> handleValidation(MethodArgumentNotValidException e) {
        String errorMessage = e.getBindingResult().getFieldErrors().stream()
                .map(err -> err.getField() + ": " + err.getDefaultMessage())
                .findFirst()
                .orElse("잘못된 입력값입니다.");
        return ResponseEntity.badRequest().body(ErrorResponse.of("INVALID_INPUT", errorMessage));
    }

    // 2. 메뉴 없음 예외 -> 404 Not Found
    @ExceptionHandler(MenuNotFoundException.class)
    public ResponseEntity<ErrorResponse> handleNotFound(MenuNotFoundException e) {
        return ResponseEntity.status(HttpStatus.NOT_FOUND)
                .body(ErrorResponse.of("MENU_NOT_FOUND", e.getMessage()));
    }

    // 3. 그 외 예상치 못한 모든 서버 에러 -> 500 (내부 스택트레이스는 숨기고 로그만 남김!)
    @ExceptionHandler(Exception.class)
    public ResponseEntity<ErrorResponse> handleUnexpected(Exception e) {
        e.printStackTrace(); // 실무에서는 log.error("예상치 못한 오류", e); 사용!
        return ResponseEntity.status(HttpStatus.INTERNAL_SERVER_ERROR)
                .body(ErrorResponse.of("INTERNAL_ERROR", "서버 내부 오류가 발생했습니다."));
    }
}
```

### 3) `MenuController`에 `@Valid` & 예외 적용 후 테스트!
```java
@PostMapping
public ResponseEntity<MenuResponse> create(@Valid @RequestBody MenuCreateRequest request) {
    ...
}

@GetMapping("/{id}")
public ResponseEntity<MenuResponse> findOne(@PathVariable Long id) {
    MenuResponse menu = store.get(id);
    if (menu == null) throw new MenuNotFoundException(id); // ✅ 그냥 던지면 GlobalExceptionHandler가 404 JSON 반환!
    return ResponseEntity.ok(menu);
}
```
```bash
# 잘못된 입력 전송 테스트 -> 400 JSON 응답 확인!
curl -i -X POST http://localhost:8080/api/menus \
  -H "Content-Type: application/json" \
  -d '{"name":"   ","price":-500}'
```
```text
HTTP/1.1 400 Bad Request
{"code":"INVALID_INPUT","message":"name: 메뉴 이름은 필수입니다.","timestamp":"..."}
```

---

## 🔥 3. 심화 (Deep Dive): 커스텀 비즈니스 예외 계층 & 왜 `RuntimeException`을 상속할까?

### 3-1. `ErrorCode` Enum + 공통 `BusinessException` 패턴 (실무 표준!)
예외 클래스가 100개로 늘어나는 것을 막기 위해, 실무에서는 `ErrorCode` enum 하나에 에러 코드·HTTP 상태·메시지를 모아두고 공통 `BusinessException(ErrorCode)` 1개로 관리하는 패턴을 가장 많이 씁니다!
```java
public enum ErrorCode {
    MENU_NOT_FOUND(HttpStatus.NOT_FOUND, "M001", "메뉴를 찾을 수 없습니다."),
    INSUFFICIENT_POINT(HttpStatus.BAD_REQUEST, "O001", "포인트가 부족합니다.");
    ...
}
```

### 3-2. 왜 커스텀 예외는 `Exception`이 아니라 `RuntimeException`을 상속할까?
1. `Exception`(Checked 예외)을 상속하면 호출하는 모든 메서드 선언부에 `throws ...`가 덕지덕지 붙어 코드가 오염됩니다.
2. **8강에서 배울 스프링 `@Transactional`은 기본적으로 `RuntimeException`(Unchecked 예외)이 터졌을 때만 DB를 자동 롤백**해 줍니다!

---

## ✅ 4. 핵심 요약 & 자가 점검 퀴즈

### 핵심 요약
1. DTO에 `@NotBlank`, `@Min` 등을 붙이고 컨트롤러에 **`@Valid`**를 추가하면 자동 검증된다.
2. **`@RestControllerAdvice`**와 **`@ExceptionHandler`**로 모든 API 에러 응답을 하나의 JSON 포맷으로 통일한다.
3. 실무 커스텀 예외는 반드시 **`RuntimeException`**을 상속한다.

### 퀴즈
1. **Q1**: `@NotNull`과 `@NotBlank`의 차이는? (예: 사용자가 `"   "` 공백 3칸을 보냈을 때)
2. **Q2**: `500 Internal Server Error` 응답 본문에 자바 예외 스택 트레이스(코드 파일명/라인 번호)를 그대로 내려주면 왜 위험할까?

<details>
<summary>정답 및 해설 보기</summary>

1. `@NotNull`은 `"   "`을 `null`이 아니므로 통과시키지만, **`@NotBlank`는 `null`, 빈 문자열 `""`, 공백만 있는 `"   "`을 모두 차단**합니다.
2. 서버 내부 패키지 구조, DB 종류, SQL 쿼리 등 민감한 시스템 정보가 해커에게 그대로 노출되는 **보안 취약점**이 되기 때문입니다!

</details>

---
👉 다음 강의: [5강. 필터(Filter), 인터셉터(Interceptor)와 MDC 로깅](./05-filter-interceptor-mdc.md)
