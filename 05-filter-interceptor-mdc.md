# 5강. 필터(Filter), 인터셉터(Interceptor)와 MDC 로깅

> **한 줄 요약**: "모든 API 요청마다 로그 ID(`traceId`)를 찍고, 로그인 안 한 사용자를 막고 싶다!" 컨트롤러 50개에 똑같은 `if`문을 복사하지 말고, 요청이 들어오는 **길목(Filter / Interceptor)**에서 한 번에 처리하세요!

---

## 1. 공통 관심사(Cross-Cutting Concern)와 실행 순서

### 🛫 일상 비유: 공항 검색대
- **필터(`Filter`)**: **공항 입구 보안 검색대** (톰캣/서블릿 레벨 — 스프링에 들어가기 전에 모든 요청을 제일 먼저 검사!)
- **인터셉터(`HandlerInterceptor`)**: **탑승 게이트 티켓 검사** (스프링 MVC 레벨 — 어떤 컨트롤러 메서드가 실행되는지까지 알고 정교하게 검사!)

```mermaid
flowchart LR
    REQ["HTTP 요청"] --> F["1. Filter<br/>(서블릿 영역: 인코딩, MDC 로그)"]
    F --> DS["2. DispatcherServlet"]
    DS --> I["3. Interceptor<br/>(스프링 영역: 로그인·권한 체크)"]
    I --> C["4. Controller"]
```

| 비교 항목 | 필터 (`jakarta.servlet.Filter`) | 인터셉터 (`HandlerInterceptor`) |
| :--- | :--- | :--- |
| **관리 주체** | 서블릿 컨테이너 (톰캣) | 스프링 MVC (`DispatcherServlet`) |
| **적용 경로 설정** | 단순 URL 패턴 (`/*`) | 매우 정교한 경로 패턴 (`excludePathPatterns("/api/login", "/h2-console/**")`) |
| **예외 처리 연계** | `@RestControllerAdvice` 밖에서 동작 | `@RestControllerAdvice` 안에서 깔끔하게 처리 가능! |
| **실무 추천 용도** | **전역 MDC `traceId` 로깅**, CORS, 보안(Spring Security) | **로그인/권한 체크**, API 실행 시간 측정 등 스프링 특화 공통 로직 |

---

## 🧪 직접 따라 치는 실습: 요청별 UUID를 자동 출력하는 `TraceIdFilter` (MDC)

스프링 기본편 9강에서 잠깐 이야기했던 **실무 최강 로깅 기법(`Filter + MDC`)**을 지금 직접 구현해 봅시다!

### 1) `src/main/java/com/beancafe/web/common/filter/TraceIdFilter.java`
```java
package com.beancafe.web.common.filter;

import jakarta.servlet.*;
import jakarta.servlet.http.HttpServletRequest;
import lombok.extern.slf4j.Slf4j;
import org.slf4j.MDC;
import org.springframework.stereotype.Component;

import java.io.IOException;
import java.util.UUID;

@Slf4j
@Component // 스프링 부트가 Filter 타입 빈을 자동으로 서블릿 필터에 등록해 줍니다!
public class TraceIdFilter implements Filter {

    @Override
    public void doFilter(ServletRequest request, ServletResponse response, FilterChain chain)
            throws IOException, ServletException {

        HttpServletRequest httpReq = (HttpServletRequest) request;
        String traceId = UUID.randomUUID().toString().substring(0, 8);
        long startTime = System.currentTimeMillis();

        // ✅ 1. 현재 스레드 전용 MDC 주머니(ThreadLocal)에 traceId 저장!
        MDC.put("traceId", traceId);
        try {
            log.info("[{}] --> {} {}", traceId, httpReq.getMethod(), httpReq.getRequestURI());
            chain.doFilter(request, response); // 다음 필터 또는 컨트롤러 실행!
        } finally {
            long elapsed = System.currentTimeMillis() - startTime;
            log.info("[{}] <-- 완료 ({}ms)", traceId, elapsed);
            // ✅ 2. 스레드 풀 오염 방지를 위해 응답 종료 시 반드시 MDC 비우기!
            MDC.clear();
        }
    }
}
```

### 2) `HandlerInterceptor` 맛보기 (`ApiLogInterceptor.java` & `WebConfig.java`)
```java
package com.beancafe.web.common.interceptor;

import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import lombok.extern.slf4j.Slf4j;
import org.springframework.web.servlet.HandlerInterceptor;

@Slf4j
public class ApiKeyCheckInterceptor implements HandlerInterceptor {

    @Override
    public boolean preHandle(HttpServletRequest request, HttpServletResponse response, Object handler) {
        String apiKey = request.getHeader("X-API-KEY");
        log.info("인터셉터 검사 URI={}, X-API-KEY={}", request.getRequestURI(), apiKey);
        // true를 반환하면 컨트롤러 진행, false를 반환하면 여기서 차단!
        return true;
    }
}
```
```java
package com.beancafe.web.common.config;

import com.beancafe.web.common.interceptor.ApiKeyCheckInterceptor;
import org.springframework.context.annotation.Configuration;
import org.springframework.web.servlet.config.annotation.InterceptorRegistry;
import org.springframework.web.servlet.config.annotation.WebMvcConfigurer;

@Configuration
public class WebConfig implements WebMvcConfigurer {
    @Override
    public void addInterceptors(InterceptorRegistry registry) {
        registry.addInterceptor(new ApiKeyCheckInterceptor())
                .addPathPatterns("/api/**")               // /api/ 아래만 적용!
                .excludePathPatterns("/api/hello");       // 단, /api/hello는 제외!
    }
}
```

### 👀 실행 확인
`http://localhost:8080/api/menus`를 새로고침할 때마다 콘솔에 요청별 고유 8자리 ID와 소요 시간이 깔끔하게 찍힙니다!
```text
[a3f91b2c] --> GET /api/menus
인터셉터 검사 URI=/api/menus, X-API-KEY=null
[a3f91b2c] <-- 완료 (12ms)
```

---

## 🔥 2. 심화 (Deep Dive): 왜 `MDC.clear()`를 `finally`에 넣어야 할까? & `ArgumentResolver`

### 2-1. `MDC.clear()`를 빼먹으면 벌어지는 일
- `MDC` 내부는 **스레드 개인 주머니(`ThreadLocal`)**입니다.
- 톰캣은 스레드를 재사용(스레드 풀)하므로, `finally { MDC.clear(); }`를 안 적으면 **예외가 터졌을 때 이전 요청의 `traceId`가 다음 손님 로그에 그대로 남아** 장애 추적이 엉망이 됩니다!

### 2-2. 실무 꿀기능: `HandlerMethodArgumentResolver`
컨트롤러마다 `@LoginUser Long memberId`처럼 **현재 로그인한 회원 정보를 파라미터로 쏙 주입**받고 싶다면?
스프링 MVC의 **`ArgumentResolver`**를 구현해 `WebMvcConfigurer.addArgumentResolvers()`에 등록하면, 컨트롤러가 HTTP 헤더나 세션을 직접 꺼내 보지 않아도 깔끔하게 파라미터로 받을 수 있습니다!

---

## ✅ 3. 핵심 요약 & 자가 점검 퀴즈

### 핵심 요약
1. **Filter**는 서블릿 입구(전역 로깅/인코딩/보안), **Interceptor**는 스프링 MVC 내부(정교한 URL 패턴별 인증/권한 체크)에 사용한다.
2. 실무 요청 추적 로깅은 `@Scope("request")` 대신 **`Filter + MDC` + `finally { MDC.clear(); }`**가 표준이다.
3. 인터셉터의 `preHandle()`에서 `false`를 반환(또는 예외 throw)하면 컨트롤러가 실행되지 않고 즉시 차단된다.

### 퀴즈
1. **Q1**: HTTP 요청이 들어왔을 때 `Filter`, `DispatcherServlet`, `Interceptor`, `Controller` 4가지의 실행 순서는?
2. **Q2**: `TraceIdFilter`에서 `MDC.clear()`를 `try` 블록 안이 아닌 `finally` 블록에 작성해야 하는 이유는?

<details>
<summary>정답 및 해설 보기</summary>

1. **`Filter` → `DispatcherServlet` → `Interceptor` → `Controller`** 순서입니다.
2. 컨트롤러 실행 중 **예외(Exception)가 발생하더라도 반드시 `MDC.clear()`가 실행**되어야 톰캣 스레드 풀의 다음 요청이 오염되지 않기 때문입니다.

</details>

---
👉 다음 강의: [6강. 데이터베이스 연동과 JPA 시작 (`@Entity`와 영속성 컨텍스트)](./06-jpa-and-persistence.md)
