# 🚀 스프링 실전 중급편 (HTTP · Spring MVC · JPA · 트랜잭션)

> **스프링 핵심 원리 - 기본편**에서 배운 DI·컨테이너·프록시 위에, 실제 서비스를 만들기 위해 꼭 필요한 **웹 API(HTTP/Spring MVC), 검증·예외 처리, DB 저장(JPA), 트랜잭션, 테스트, 인증 기초**를 한 번에 완성하는 실전 중급 강의입니다.

---

## 🎯 이 강의를 끝내면 할 수 있는 것

1. 콘솔/테스트에서만 돌던 **BeanCafe**를 브라우저와 앱에서 호출할 수 있는 **진짜 REST API 서버(`beancafe-web`)**로 완성합니다.
2. 메모리 `HashMap` 대신 **실제 관계형 DB(H2/MySQL)와 Spring Data JPA**로 데이터를 안전하게 저장하고 조회합니다.
3. 이 강의를 완주하자마자 곧바로 **나만의 1차 백엔드 실전 프로젝트**를 혼자 설계하고 구현할 수 있습니다!

---

## 🗺️ 전체 커리큘럼 & 학습 로드맵

```mermaid
flowchart TD
    M1["1강. HTTP 웹 기본 지식<br/>(메서드·상태코드·JSON)"] --> M2["2강. 서블릿과 DispatcherServlet<br/>(Spring MVC 동작 흐름)"]
    M2 --> M3["3강. REST API 설계 & DTO<br/>(@RestController·record DTO)"]
    M3 --> M4["4강. 검증과 전역 예외 처리<br/>(@Valid·@RestControllerAdvice)"]
    M4 --> M5["5강. 필터·인터셉터와 MDC 로깅<br/>(공통 관심사 분리)"]
    M5 --> M6["6강. JPA 시작과 영속성 컨텍스트<br/>(@Entity·Dirty Checking)"]
    M6 --> M7["7강. Spring Data JPA & 연관관계<br/>(LAZY·N+1·fetch join)"]
    M7 --> M8["8강. @Transactional 완전 정복<br/>(ACID·프록시 함정 TOP 3)"]
    M8 --> M9["9강. 실전 테스트 전략<br/>(Mockito·MockMvc·@DataJpaTest)"]
    M9 --> M10["10강. 인증·인가 기초<br/>(세션 vs JWT·BCrypt)"]
    M10 --> M11["부록. 1차 프로젝트 가이드 & 면접 Q&A"]
```

| 챕터 | 제목 | 핵심 입문 키워드 | 🔥 심화 (Deep Dive) 키워드 |
| :--- | :--- | :--- | :--- |
| **1강** | [HTTP 웹 기본 지식](./01-http-basics.md) | URI, GET/POST/PUT/PATCH/DELETE, 상태코드 | 멱등성(Idempotency), Stateless, CORS 기초 |
| **2강** | [서블릿과 DispatcherServlet](./02-mvc-architecture.md) | 톰캣 멀티스레드, 프론트 컨트롤러 패턴 | `HandlerMapping`, `HandlerAdapter`, Jackson `HttpMessageConverter` |
| **3강** | [REST API 설계와 DTO](./03-rest-api-and-dto.md) | `@RestController`, `@PathVariable`, `@RequestBody`, DTO | Entity 노출 금지 이유, REST 네이밍, Java `record` |
| **4강** | [검증과 전역 예외 처리](./04-validation-and-exception.md) | `@Valid`, `@NotBlank`, `@RestControllerAdvice` | 커스텀 예외 계층 설계, 일관된 `ErrorResponse` |
| **5강** | [필터·인터셉터와 MDC 로깅](./05-filter-interceptor-mdc.md) | `Filter`, `HandlerInterceptor`, `MDC` traceId | 실행 순서 비교, `ArgumentResolver` 맛보기 |
| **6강** | [JPA 시작과 영속성 컨텍스트](./06-jpa-and-persistence.md) | ORM, H2 DB, `@Entity`, `@Id` | 1차 캐시, 쓰기 지연, 변경 감지(Dirty Checking) |
| **7강** | [Spring Data JPA와 연관관계](./07-spring-data-jpa-relations.md) | `JpaRepository`, 쿼리 메서드, `@ManyToOne(LAZY)` | 지연 로딩 프록시, **N+1 문제**와 `fetch join` |
| **8강** | [`@Transactional` 완전 정복](./08-transaction-deep-dive.md) | ACID, 원자성, 커밋/롤백, `readOnly = true` | 프록시 함정 TOP 3 (내부 호출·Checked 예외·`private`) |
| **9강** | [실전 테스트 전략](./09-testing-strategy.md) | 단위 테스트, `MockMvc`, `@DataJpaTest` | 테스트 피라미드, `@Transactional` 롤백 주의점 |
| **10강** | [인증·인가 기초 (세션 vs JWT)](./10-auth-session-jwt.md) | 쿠키/세션 vs JWT, `BCrypt` 해시 | Access/Refresh Token 전략, 보안 체크리스트 |
| **부록** | [1차 프로젝트 가이드 & 면접 Q&A](./11-project-guide-and-interview.md) | 프로젝트 주제·ERD·API 설계 템플릿 | 실무 중급 백엔드 기술 면접 Q&A 15선 |

---

## 🛠️ 중급 실습 프로젝트 (`beancafe-web`) 준비하기

Spring Initializr에서 새 프로젝트 **`beancafe-web`** (Java 21, Gradle - Groovy)을 만들고 아래 5개 종속성을 추가하세요!

### `build.gradle` 핵심 종속성
```groovy
dependencies {
    implementation 'org.springframework.boot:spring-boot-starter-web'        // 1~5강: Spring MVC, 톰캣, Jackson
    implementation 'org.springframework.boot:spring-boot-starter-validation' // 4강: @Valid 입력값 검증
    implementation 'org.springframework.boot:spring-boot-starter-data-jpa'   // 6~8강: JPA + Hibernate
    runtimeOnly 'com.h2database:h2'                                          // 6~9강: 설치 없는 인메모리 DB

    compileOnly 'org.projectlombok:lombok'
    annotationProcessor 'org.projectlombok:lombok'
    testImplementation 'org.springframework.boot:spring-boot-starter-test'
}
```

### `src/main/resources/application.yml` 초기 설정
```yaml
spring:
  datasource:
    url: jdbc:h2:mem:beancafe;DB_CLOSE_DELAY=-1
    driver-class-name: org.h2.Driver
    username: sa
    password:
  h2:
    console:
      enabled: true   # http://localhost:8080/h2-console 로 DB 테이블 직접 확인!
  jpa:
    hibernate:
      ddl-auto: create-drop  # 개발/학습용: 실행 시 테이블 자동 생성
    show-sql: true           # 실행되는 SQL을 콘솔에 출력!
    properties:
      hibernate:
        format_sql: true     # SQL을 보기 좋게 줄바꿈 출력
```
