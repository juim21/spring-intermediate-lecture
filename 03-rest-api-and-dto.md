# 3강. 스프링 MVC 핵심 — REST API 설계와 DTO

> **한 줄 요약**: 클라이언트가 보낸 데이터를 받는 3가지 방법(`@PathVariable`, `@RequestParam`, `@RequestBody`)과 응답을 제어하는 `ResponseEntity`, 그리고 실무 철칙인 **DTO 분리(Java `record`)**를 익혀 BeanCafe 메뉴 API를 직접 완성합니다!

---

## 1. 클라이언트가 서버로 데이터를 보내는 3가지 통로

| 방식 | 요청 예시 | 컨트롤러에서 받는 어노테이션 | 언제 쓰나요? |
| :--- | :--- | :--- | :--- |
| **경로 변수** | `GET /api/menus/3` | `@PathVariable Long id` | 특정 리소스 1개 지목 (ID 등) |
| **쿼리 파라미터** | `GET /api/menus?category=COFFEE&page=1` | `@RequestParam String category` | 검색, 필터링, 정렬, 페이징 |
| **HTTP Body (JSON)** | `POST /api/menus` + `{"name":"라떼","price":5000}` | `@RequestBody MenuCreateRequest req` | 생성(`POST`), 수정(`PUT`/`PATCH`) 데이터 |

---

## 2. ⭐ 실무 철칙: 컨트롤러에서 도메인 객체(Entity) 대신 'DTO'를 써라!

**DTO (Data Transfer Object)** = "API 요청과 응답 전용으로 데이터를 담아 나르는 택배 상자"

- ❌ **Entity(예: `Member`)를 API에 그대로 반환하면 터지는 참사**:
  1. **보안 사고**: `Member` 안에 있는 `password` 필드까지 JSON으로 통째로 노출됨!
  2. **API 스펙 깨짐**: DB 컬럼명 `name`을 `username`으로 바꿨더니 프론트엔드 앱이 전부 에러남!
- ✅ **해결책**: 요청용(`MenuCreateRequest`)과 응답용(`MenuResponse`) **DTO를 따로 만들고**, Java 16+/21의 **`record`**를 쓰면 코드가 단 1줄로 끝납니다!

```java
// 요청용 DTO (생성자, getter, equals, toString 자동 생성!)
public record MenuCreateRequest(String name, int price) {}

// 응답용 DTO
public record MenuResponse(Long id, String name, int price) {}
```

---

## 🧪 직접 따라 치는 실습: BeanCafe 메뉴 CRUD REST API 완성

> 📁 패키지: `src/main/java/com/beancafe/web/menu/`
> 아직 DB(6강)를 배우기 전이므로 우선 메모리 `ConcurrentHashMap`으로 CRUD API 전체를 완성해 봅니다!

### 1) `MenuCreateRequest.java` & `MenuResponse.java`
```java
package com.beancafe.web.menu;

public record MenuCreateRequest(String name, int price) {}
```
```java
package com.beancafe.web.menu;

public record MenuResponse(Long id, String name, int price) {}
```

### 2) `MenuController.java`
```java
package com.beancafe.web.menu;

import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

import java.util.List;
import java.util.Map;
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.atomic.AtomicLong;

@RestController
@RequestMapping("/api/menus") // 공통 URL prefix!
public class MenuController {

    private final Map<Long, MenuResponse> store = new ConcurrentHashMap<>();
    private final AtomicLong sequence = new AtomicLong(1);

    // 1. 메뉴 등록 (POST /api/menus) -> 201 Created
    @PostMapping
    public ResponseEntity<MenuResponse> create(@RequestBody MenuCreateRequest request) {
        Long id = sequence.getAndIncrement();
        MenuResponse saved = new MenuResponse(id, request.name(), request.price());
        store.put(id, saved);
        return ResponseEntity.status(HttpStatus.CREATED).body(saved);
    }

    // 2. 메뉴 전체 조회 + 키워드 검색 (GET /api/menus?keyword=라떼) -> 200 OK
    @GetMapping
    public ResponseEntity<List<MenuResponse>> findAll(
            @RequestParam(required = false) String keyword) {
        List<MenuResponse> result = store.values().stream()
                .filter(m -> keyword == null || m.name().contains(keyword))
                .toList();
        return ResponseEntity.ok(result);
    }

    // 3. 메뉴 단건 조회 (GET /api/menus/1) -> 200 OK or 404 Not Found
    @GetMapping("/{id}")
    public ResponseEntity<MenuResponse> findOne(@PathVariable Long id) {
        MenuResponse menu = store.get(id);
        if (menu == null) {
            return ResponseEntity.notFound().build();
        }
        return ResponseEntity.ok(menu);
    }

    // 4. 메뉴 삭제 (DELETE /api/menus/1) -> 204 No Content
    @DeleteMapping("/{id}")
    public ResponseEntity<Void> delete(@PathVariable Long id) {
        store.remove(id);
        return ResponseEntity.noContent().build();
    }
}
```

### 3) 터미널 `curl`로 직접 테스트해 보기!
```bash
# 1. 메뉴 등록 (201 Created 확인!)
curl -i -X POST http://localhost:8080/api/menus \
  -H "Content-Type: application/json" \
  -d '{"name":"아이스 아메리카노","price":4500}'

# 2. 전체 조회
curl -i http://localhost:8080/api/menus

# 3. 1번 단건 조회
curl -i http://localhost:8080/api/menus/1
```

---

## 🔥 4. 심화 (Deep Dive): 실무 REST API 설계 센스 & `ResponseEntity`

### 4-1. 왜 그냥 `MenuResponse`를 반환하지 않고 `ResponseEntity<MenuResponse>`로 감쌀까?
- 그냥 객체를 반환하면 HTTP 상태 코드가 무조건 `200 OK`로 고정됩니다.
- **`ResponseEntity`**를 쓰면 **상태 코드(`201 Created`, `204 No Content`, `404 Not Found`)와 커스텀 HTTP 헤더(`Location: /api/menus/1`)**까지 자유롭게 제어할 수 있습니다!

### 4-2. 실무 REST URL 설계 체크리스트
- ✅ 복수형 명사 사용: `/api/menus`, `/api/orders` (`/api/getMenu` ❌)
- ✅ 소문자 + 하이픈(`-`) 사용: `/api/order-items` (`/api/order_items` ❌)
- ✅ 계층 관계 표현: 특정 회원의 주문 목록 → `GET /api/members/{memberId}/orders`

---

## ✅ 5. 핵심 요약 & 자가 점검 퀴즈

### 핵심 요약
1. 경로의 ID는 `@PathVariable`, 검색/페이징은 `@RequestParam`, JSON 본문은 `@RequestBody`로 받는다.
2. API 요청/응답에는 반드시 **전용 DTO(`record`)**를 사용해 도메인 내부 구조와 보안을 보호한다.
3. `ResponseEntity`로 정확한 HTTP 상태 코드(`200`, `201`, `204`, `404`)를 내려준다.

### 퀴즈
1. **Q1**: `POST /api/menus` 요청에서 JSON 본문을 받으려고 하는데 `@RequestBody`를 깜빡 빼먹으면 어떤 일이 생길까?
2. **Q2**: `GET /api/menus/5?currency=KRW` 요청에서 `5`와 `KRW`를 각각 어떤 어노테이션으로 받아야 하는가?

<details>
<summary>정답 및 해설 보기</summary>

1. 스프링이 JSON 본문을 읽지 않고 URL 쿼리 파라미터(`@ModelAttribute`)에서 찾으려 하므로, 모든 필드가 `null` 또는 `0`으로 들어옵니다!
2. `5`는 **`@PathVariable`**, `KRW`는 **`@RequestParam`**으로 받습니다.

</details>

---
👉 다음 강의: [4강. 입력값 검증(`@Valid`)과 전역 예외 처리](./04-validation-and-exception.md)
