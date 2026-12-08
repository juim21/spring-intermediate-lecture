# 2강. 서블릿에서 스프링 MVC까지 (`DispatcherServlet`)

> **한 줄 요약**: 스프링 부트를 켜면 내장 **톰캣(WAS)**이 수많은 요청을 **스레드 풀**로 받아내고, 스프링 MVC의 사령탑인 **`DispatcherServlet`**이 알맞은 내 `@RestController` 메서드를 찾아 실행하고 결과를 JSON으로 자동 변환해 돌려줍니다!

---

## 1. 내장 톰캣(WAS)과 스레드 풀

우리가 `BeancafeWebApplication`의 `main()`을 실행하면 내장 **톰캣(Tomcat)** 웹 서버가 8080 포트에서 손님을 기다립니다.
- 손님이 100명 동시에 `/api/menus`에 접속하면?
- 톰캣은 미리 만들어 둔 **스레드 풀(Thread Pool, 기본 최대 200개)**에서 놀고 있는 직원(스레드)을 1명씩 배정해 동시에 요청을 처리하고, 응답이 끝나면 스레드를 풀에 반납합니다!
- *(덕분에 매 요청마다 스레드를 새로 만드는 비용을 아끼고, 1만 명이 몰려도 서버가 죽지 않고 대기열에서 버팁니다!)*

---

## 2. 스프링 MVC의 심장: `DispatcherServlet` 동작 흐름

옛날에는 URL마다 서블릿 클래스를 따로 만들고 HTTP 문자열을 개발자가 직접 파싱했습니다.
스프링 MVC는 **단 하나의 정문 안내 데스크(`DispatcherServlet` = 프론트 컨트롤러)**가 모든 요청을 먼저 받아 처리합니다!

```mermaid
flowchart LR
    Client["1. 클라이언트<br/>GET /api/hello"] --> DS["2. DispatcherServlet<br/>(정문 안내 데스크)"]
    DS -->|"3. 누구 담당이지?"| HM["HandlerMapping<br/>(@GetMapping 지도)"]
    DS -->|"4. 대신 실행해 줘!"| HA["HandlerAdapter<br/>(실행 도우미)"]
    HA -->|"5. 메서드 호출"| CTRL["6. 내 @RestController<br/>hello() -> 객체 반환"]
    CTRL -->|"7. 객체를 JSON으로 변환!"| HMC["HttpMessageConverter<br/>(Jackson)"]
    HMC -->|"8. JSON HTTP 응답"| Client
```

### 🏨 일상 비유: 대형 호텔 프런트 데스크
1. 손님(HTTP 요청)이 호텔 정문(**`DispatcherServlet`**)에 도착!
2. 프런트 직원이 **부서 안내표(`HandlerMapping`)**를 보고 *"아, `/api/hello`는 `HelloController` 담당이네!"* 확인.
3. 담당 부서 연결 직원(**`HandlerAdapter`**)을 통해 내 컨트롤러 메서드를 실행.
4. 내 컨트롤러가 자바 객체(`MenuResponse`)를 반환하면, 번역가(**`HttpMessageConverter` / Jackson**)가 자동으로 **`{"name":"아메리카노","price":4500}` JSON 문자열**로 번역해서 손님에게 전달!

---

## 🧪 직접 따라 치는 실습: 첫 REST API 컨트롤러 띄우기

> 📁 파일 위치: `src/main/java/com/beancafe/web/HelloController.java`

```java
package com.beancafe.web;

import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;

import java.util.Map;

@RestController // @Controller + @ResponseBody: 반환값을 HTML 화면이 아닌 JSON 데이터로 바로 응답!
public class HelloController {

    @GetMapping("/api/hello")
    public Map<String, Object> hello(@RequestParam(defaultValue = "손님") String name) {
        System.out.println("현재 처리 스레드 = " + Thread.currentThread().getName());
        return Map.of(
                "message", "안녕하세요, " + name + "님! BeanCafe에 오신 걸 환영합니다.",
                "status", "OPEN"
        );
    }
}
```

### 실행 및 확인
1. `BeancafeWebApplication` 실행(▶)
2. 브라우저에서 **`http://localhost:8080/api/hello?name=김스프링`** 접속!
3. 화면에 JSON이 깔끔하게 뜨고, IntelliJ 콘솔에 `현재 처리 스레드 = http-nio-8080-exec-1`처럼 **톰캣 스레드 풀 이름**이 찍히는 걸 확인해 보세요!

---

## 🔥 3. 심화 (Deep Dive): `@ResponseBody`와 `HttpMessageConverter` (Jackson)의 비밀

### 3-1. 왜 자바 객체를 그대로 `return` 했는데 JSON이 될까?
- `@RestController` 안에 들어있는 **`@ResponseBody`**가 붙어 있으면, `DispatcherServlet`은 HTML 파일(View)을 찾지 않고 **`HttpMessageConverter`** 목록을 뒤집니다.
- 반환 타입이 `String`이면 `StringHttpMessageConverter`가, 일반 자바 객체(`Map`, `DTO`, `record`)이면 **`MappingJackson2HttpMessageConverter` (Jackson 라이브러리)**가 선택되어 객체를 JSON으로 직렬화(Serialize)합니다!
- **초보자 자주 나는 실수**: Jackson은 자바 객체를 JSON으로 바꿀 때 **`getter` 메서드(또는 `record` 컴포넌트)**를 읽습니다! 만약 DTO 클래스에 `@Getter`를 빼먹으면 `406 Not Acceptable` 또는 빈 `{}` JSON이 내려오는 함정에 빠집니다!

### 3-2. 톰캣 스레드 풀과 동시성 (`server.tomcat.threads.max`)
- 기본값은 `max = 200`입니다. 동시에 200개 요청을 처리하고, 초과 요청은 `accept-count`(기본 100) 큐에서 대기합니다.
- Java 21 + Spring Boot 3.2+에서는 `spring.threads.virtual.enabled: true` 한 줄만 켜면 무거운 OS 스레드 대신 초경량 **가상 스레드(Virtual Threads)**로 수만 개의 I/O 요청을 거뜬히 처리할 수도 있습니다!

---

## ✅ 4. 핵심 요약 & 자가 점검 퀴즈

### 핵심 요약
1. 톰캣은 **스레드 풀**로 다수의 HTTP 요청을 동시에 처리한다.
2. 스프링 MVC는 **`DispatcherServlet`**이 모든 요청을 받아 `HandlerMapping` → `HandlerAdapter` → 내 컨트롤러 순으로 연결한다.
3. `@RestController`는 반환된 자바 객체를 **Jackson(`HttpMessageConverter`)**이 자동으로 JSON으로 변환해 응답한다.

### 퀴즈
1. **Q1**: `@Controller`와 `@RestController`의 차이는 무엇인가?
2. **Q2**: `@RestController`에서 일반 DTO 객체를 반환했는데 JSON 변환 에러(`No serializer found...`)가 났다면, DTO 클래스에 가장 먼저 확인해 봐야 할 것은?

<details>
<summary>정답 및 해설 보기</summary>

1. `@RestController` = `@Controller` + `@ResponseBody`. `@Controller`는 기본적으로 HTML 뷰 이름을 찾고, `@RestController`는 반환값을 HTTP 본문(JSON 등)으로 직접 응답합니다.
2. **`public getter` 메서드(`@Getter`) 유무**! Jackson은 기본적으로 `public` getter를 통해 필드를 읽어 JSON으로 변환합니다.

</details>

---
👉 다음 강의: [3강. 스프링 MVC 핵심 — REST API 설계와 DTO](./03-rest-api-and-dto.md)
