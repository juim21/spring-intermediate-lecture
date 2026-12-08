# 10강. 인증·인가 기초 (세션 vs JWT & 비밀번호 암호화)

> **한 줄 요약**: HTTP는 원래 요청이 끝나면 손님을 잊어버립니다(Stateless). **"이 요청이 로그인한 김단골 님이 보낸 게 맞는지(인증)"**를 유지하는 두 가지 대표 방식 — **세션(Session)**과 **JWT(토큰)**의 원리와 비밀번호 안전한 저장법을 명확히 정리합니다!

---

## 1. 인증(Authentication) vs 인가(Authorization)

- **인증 (Authentication — 401)**: *"당신은 누구신가요?"* → 아이디/비밀번호로 로그인 확인!
- **인가 (Authorization — 403)**: *"당신에게 이 권한이 있나요?"* → 일반 회원이 관리자 메뉴 삭제하려 할 때 차단!

---

## 2. 로그인 상태를 유지하는 2가지 대표 방식: 세션 vs JWT

### 🎫 일상 비유: 놀이공원 손목띠 vs VIP 출입증
| 비교 항목 | 세션(Session) + 쿠키 방식 | JWT (JSON Web Token) 방식 |
| :--- | :--- | :--- |
| **비유** | **보관함 번호표(쿠키)** — 서버 금고(세션)에 회원 정보를 보관하고 손님에겐 번호표만 줌 | **위조 방지 도장이 찍힌 출입증(토큰)** — 출입증 안에 회원 ID/권한이 적혀 있고 서버 비밀키로 서명! |
| **서버 메모리** | 접속자가 늘면 서버(또는 Redis)에 세션 저장 공간 필요 | **서버에 저장 안 함 (Stateless)** → 서버가 여러 대로 늘어나도 확장 쉬움! |
| **강제 로그아웃** | 서버에서 세션 지우면 **즉시 강제 로그아웃 가능 ✅** | 이미 발급된 토큰은 만료 전까지 취소가 까다로움 (→ 만료 시간을 짧게!) |
| **어디서 많이 쓰나?** | 전통적 웹 사이트, 관리자 페이지 | **모바일 앱(iOS/Android), SPA(React/Vue) + REST API ⭐** |

### JWT 구조 (점 `.` 2개로 나뉜 3덩어리!)
`Header(알고리즘) . Payload(회원ID, 만료시간) . Signature(비밀키 서명)`
> ⚠️ **초보자 최대 착각 주의**: `Payload`는 암호화가 아니라 단순 Base64 인코딩이라 **누구나 열어볼 수 있습니다!** 절대 비밀번호나 주민번호 같은 민감정보를 JWT 안에 넣으면 안 됩니다! *(서명 `Signature` 덕분에 누군가 내용을 변조하면 서버가 즉시 위조를 탐지합니다.)*

---

## 3. 비밀번호는 절대 평문으로 DB에 저장하지 마라! (`BCrypt`)

- ❌ `member.password = "123456";` → DB가 털리면 모든 회원 비밀번호가 그대로 노출!
- ✅ **단방향 해시 암호화(`BCrypt`)**:
  - 암호화는 되지만 **원래 비밀번호로 복호화(되돌리기)는 수학적으로 불가능!**
  - 로그인할 때는 사용자가 입력한 비밀번호를 똑같이 해시해서 DB의 해시값과 일치하는지(`matches`)만 비교합니다.
  - 게다가 `BCrypt`는 매번 랜덤 소금(**Salt**)을 섞어 똑같은 `"1234"`도 매번 완전히 다른 암호문으로 저장해 안전합니다!

---

## 🧪 직접 따라 치는 실습: 세션 기반 초간단 로그인 API + 인터셉터 인증 체크

> 5강에서 만든 인터셉터와 합쳐서, **로그인한 손님만 `/api/orders`를 호출**할 수 있게 연결해 봅시다!

```java
// 1. 로그인 컨트롤러: LoginController.java
package com.beancafe.web.auth;

import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpSession;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

import java.util.Map;

@RestController
@RequestMapping("/api/auth")
public class LoginController {

    public record LoginRequest(String username, String password) {}

    @PostMapping("/login")
    public ResponseEntity<Map<String, String>> login(@RequestBody LoginRequest req,
                                                     HttpServletRequest httpReq) {
        // 실습용 간단 검증 (실무에서는 DB 조회 + BCryptPasswordEncoder.matches() 사용!)
        if (!"beancafe".equals(req.username()) || !"1234".equals(req.password())) {
            return ResponseEntity.status(401).body(Map.of("message", "아이디 또는 비밀번호가 틀렸습니다."));
        }

        // ✅ 세션 생성 후 로그인 사용자 이름 저장 -> 브라우저는 JSESSIONID 쿠키 자동 보관!
        HttpSession session = httpReq.getSession(true);
        session.setAttribute("LOGIN_USER", req.username());
        return ResponseEntity.ok(Map.of("message", "로그인 성공!", "user", req.username()));
    }

    @PostMapping("/logout")
    public ResponseEntity<Map<String, String>> logout(HttpServletRequest httpReq) {
        HttpSession session = httpReq.getSession(false);
        if (session != null) session.invalidate(); // 세션 즉시 파기!
        return ResponseEntity.ok(Map.of("message", "로그아웃 완료"));
    }
}
```

```java
// 2. 로그인 체크 인터셉터: LoginCheckInterceptor.java
package com.beancafe.web.auth;

import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import jakarta.servlet.http.HttpSession;
import org.springframework.web.servlet.HandlerInterceptor;

public class LoginCheckInterceptor implements HandlerInterceptor {

    @Override
    public boolean preHandle(HttpServletRequest request, HttpServletResponse response, Object handler)
            throws Exception {
        HttpSession session = request.getSession(false);
        if (session == null || session.getAttribute("LOGIN_USER") == null) {
            response.setStatus(HttpServletResponse.SC_UNAUTHORIZED); // 401!
            response.setContentType("application/json;charset=UTF-8");
            response.getWriter().write("{\"code\":\"UNAUTHORIZED\",\"message\":\"로그인이 필요합니다.\"}");
            return false; // ❌ 컨트롤러 진입 차단!
        }
        return true; // ✅ 통과!
    }
}
```

---

## 🔥 4. 심화 (Deep Dive): 실무 JWT 운영 공식 — Access Token + Refresh Token

실무에서 모바일 앱/프론트엔드에 JWT를 쓸 때는 토큰을 **2개**로 나눕니다:
1. **Access Token (단기 출입증 — 유효기간 15분~1시간)**:
   - 모든 API 요청 헤더(`Authorization: Bearer <token>`)에 담아 보냅니다.
   - 탈취당해도 30분 뒤 자동 만료되어 피해를 최소화합니다.
2. **Refresh Token (재발급 교환권 — 유효기간 7~14일)**:
   - 안전하게 **HttpOnly 쿠키**나 보안 저장소에 보관하고, 서버 DB/Redis에도 저장해 둡니다.
   - Access Token이 만료되면 Refresh Token으로 조용히 새 Access Token을 재발급받습니다! (강제 로그아웃 시 서버의 Refresh Token을 삭제!)

---

## ✅ 5. 핵심 요약 & 자가 점검 퀴즈

### 핵심 요약
1. **인증(401)**은 신원 확인, **인가(403)**는 권한 확인이다.
2. **세션**은 서버 상태 저장·즉시 로그아웃에 유리하고, **JWT**는 Stateless 확장성·모바일/SPA REST API에 유리하다.
3. 비밀번호는 반드시 **`BCrypt`** 같은 단방향 해시로 암호화해 저장한다.

### 퀴즈
1. **Q1 (O/X)**: JWT 토큰은 암호화되어 있으므로 Payload 안에 사용자의 비밀번호를 넣어두어도 안전하다.
2. **Q2**: 로그인하지 않은 사용자가 인증이 필요한 API를 호출했을 때 인터셉터가 반환해야 할 올바른 HTTP 상태 코드는?

<details>
<summary>정답 및 해설 보기</summary>

1. **X**: JWT Payload는 단순 Base64 인코딩이라 누구나 디코딩해서 읽을 수 있습니다! 민감 정보는 절대 넣으면 안 됩니다.
2. **`401 Unauthorized`**입니다.

</details>

---
👉 마지막 부록: [부록. 1차 실전 프로젝트 설계 가이드 & 중급 면접 Q&A 15선](./11-project-guide-and-interview.md)
