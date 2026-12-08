# 9강. 실전 테스트 전략 (단위 · 슬라이스 · 통합 테스트)

> **한 줄 요약**: 매번 서버를 켜서 `curl`이나 Postman으로 손으로 확인하면 100개 API가 쌓였을 때 감당이 안 됩니다! **상황에 맞는 테스트 도구 3가지(Mockito 단위 테스트 · `@WebMvcTest` · `@DataJpaTest` / `@SpringBootTest`)**를 골라 쓰는 실전 전략을 익힙니다.

---

## 1. 스프링 테스트 4가지 종류 한눈에 비교

| 테스트 종류 | 어노테이션 | 띄우는 범위 | 실행 속도 | 언제 쓰나요? |
| :--- | :--- | :--- | :---: | :--- |
| **순수 단위 테스트** | `@ExtendWith(MockitoExtension.class)` | 스프링 안 띄움! (순수 자바) | ⚡ 0.05초 | 비즈니스 로직·도메인 규칙 빠르게 검증 |
| **웹 슬라이스 테스트** | `@WebMvcTest(MenuController.class)` | 컨트롤러 + `@Valid` + 예외 핸들러만! | 🟢 0.5초 | API URL, JSON 직렬화, `@Valid` 400 응답 검증 |
| **JPA 슬라이스 테스트** | `@DataJpaTest` | Repository + H2 DB만! | 🟢 0.8초 | 쿼리 메서드, `JOIN FETCH` SQL 정확성 검증 |
| **통합 테스트** | `@SpringBootTest` | 앱 전체 빈 전부 실행! | 🐢 3~5초 | 핵심 시나리오(트랜잭션 롤백 등) 끝까지 검증 |

---

## 🧪 직접 따라 치는 실습: `MockMvc`로 컨트롤러 & `@Valid` 검증 자동화

서버를 8080 포트로 직접 띄우지 않고도, **가짜 HTTP 요청(`MockMvc`)**을 쏴서 상태 코드(`201`, `400`)와 JSON 응답 필드를 자동으로 검증해 봅시다!

> 📁 파일 위치: `src/test/java/com/beancafe/web/menu/MenuControllerTest.java`

```java
package com.beancafe.web.menu;

import com.fasterxml.jackson.databind.ObjectMapper;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.web.servlet.WebMvcTest;
import org.springframework.http.MediaType;
import org.springframework.test.web.servlet.MockMvc;

import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.post;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.*;

@WebMvcTest(MenuController.class) // ✅ MenuController + GlobalExceptionHandler만 가볍게 로딩!
class MenuControllerTest {

    @Autowired MockMvc mockMvc;           // 가짜 HTTP 요청 발사기!
    @Autowired ObjectMapper objectMapper; // 자바 객체 -> JSON 문자열 변환기!

    @Test
    @DisplayName("정상 메뉴 등록 요청 시 201 Created와 생성된 JSON을 반환한다")
    void createMenuSuccess() throws Exception {
        MenuCreateRequest req = new MenuCreateRequest("아이스 아메리카노", 4500);

        mockMvc.perform(post("/api/menus")
                        .contentType(MediaType.APPLICATION_JSON)
                        .content(objectMapper.writeValueAsString(req)))
                .andExpect(status().isCreated())               // 201 확인!
                .andExpect(jsonPath("$.name").value("아이스 아메리카노"))
                .andExpect(jsonPath("$.price").value(4500));
    }

    @Test
    @DisplayName("메뉴 이름이 비어있으면 @Valid가 차단해 400 Bad Request를 반환한다")
    void createMenuValidationFail() throws Exception {
        MenuCreateRequest badReq = new MenuCreateRequest("   ", -100);

        mockMvc.perform(post("/api/menus")
                        .contentType(MediaType.APPLICATION_JSON)
                        .content(objectMapper.writeValueAsString(badReq)))
                .andExpect(status().isBadRequest())            // 400 확인!
                .andExpect(jsonPath("$.code").value("INVALID_INPUT"));
    }
}
```
*(참고: 만약 `MenuController`가 `MenuService`를 주입받도록 바꿨다면, `@WebMvcTest` 안에서 `@MockitoBean MenuService menuService;`로 가짜 서비스를 꽂아주면 됩니다!)*

---

## 🔥 2. 심화 (Deep Dive): 테스트 피라미드와 `@Transactional` 테스트 함정

### 2-1. 테스트 피라미드 (왜 전부 `@SpringBootTest`로 짜면 안 될까?)
- 프로젝트에 테스트가 300개인데 전부 `@SpringBootTest`면 테스트 한 번 돌리는 데 5분이 걸려 결국 아무도 테스트를 안 돌리게 됩니다!
- **실무 황금 비율**: **빠른 순수 단위 테스트 (70%) + 슬라이스 테스트 `@WebMvcTest`/`@DataJpaTest` (20%) + 핵심 통합 테스트 `@SpringBootTest` (10%)**!

### 2-2. ⚠️ 테스트 메서드에 `@Transactional` 붙일 때 주의점!
- JUnit 테스트 메서드 위에 `@Transactional`을 붙이면 테스트가 끝난 뒤 DB를 자동으로 롤백해 줘서 편리합니다.
- **함정**: 테스트 전체가 하나의 트랜잭션으로 묶여 버리기 때문에, **실제 서비스 코드에 `@Transactional`을 깜빡 빼먹었는데도 테스트가 거짓으로 통과해 버리는 사고**가 날 수 있습니다!
- 그래서 8강 실습(`CafeOrderServiceTest`)처럼 트랜잭션 커밋/롤백 자체를 검증할 때는 테스트 메서드에 `@Transactional`을 붙이지 말고, `@AfterEach`에서 `deleteAll()`로 정리하는 것이 정확합니다.

---

## ✅ 3. 핵심 요약 & 자가 점검 퀴즈

### 핵심 요약
1. **단위 테스트**로 비즈니스 로직을 빠르게, **`@WebMvcTest` (`MockMvc`)**로 API 입출력·검증을, **`@DataJpaTest`**로 DB 쿼리를 검증한다.
2. `@SpringBootTest`는 전체를 띄워 느리므로 핵심 통합 시나리오에만 집중한다.

### 퀴즈
1. **Q1**: `@WebMvcTest(MenuController.class)` 테스트를 돌렸는데 `MenuService` 빈을 찾을 수 없다는 에러가 났다. 어떻게 해결해야 할까?
2. **Q2**: HTTP 서버를 직접 띄우지 않고 컨트롤러에 가짜 `GET`/`POST` 요청을 보내 응답 JSON까지 검증할 수 있는 스프링 테스트 도구는?

<details>
<summary>정답 및 해설 보기</summary>

1. `@WebMvcTest`는 웹 계층만 띄우고 `@Service` 빈은 등록하지 않으므로, 테스트 클래스에 **`@MockitoBean` (구 `@MockBean`)으로 가짜 `MenuService`를 등록**해 주어야 합니다.
2. **`MockMvc`**입니다.

</details>

---
👉 다음 강의: [10강. 인증·인가 기초 (세션 vs JWT & 비밀번호 암호화)](./10-auth-session-jwt.md)
