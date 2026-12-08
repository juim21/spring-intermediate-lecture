# 8강. 트랜잭션(`@Transactional`) 완전 정복

> **한 줄 요약**: 손님이 포인트 4,500원을 차감하고 커피를 주문하는 도중에 갑자기 서버 에러가 터졌다면? **포인트 차감도 없던 일로 되돌려야(Rollback)** 합니다! **"모두 성공(Commit)하거나, 모두 취소(Rollback)한다"**를 애노테이션 하나로 보장하는 것이 바로 **`@Transactional`**입니다!

---

## 1. 트랜잭션이 왜 필요할까? (원자성: All or Nothing)

### 💸 일상 비유: 카페 포인트 결제
주문 메서드 안에 DB 작업 2개가 들어 있습니다:
1. `member.usePoint(4500)` → **회원 포인트 4,500원 차감** (성공!)
2. `orderRepository.save(order)` → **주문 저장 중 💥 예외 발생!**

- **트랜잭션이 없으면**: 주문은 실패했는데 **손님 포인트만 4,500원 증발**하는 대참사 발생!
- **`@Transactional`을 붙이면**: 2번에서 예외가 터지는 순간 스프링이 **1번 포인트 차감까지 통째로 자동 롤백(원상 복구)**해 줍니다!

---

## 2. `@Transactional` 기본 사용법 & `readOnly = true` 꿀팁

```java
package com.beancafe.web.order;

import com.beancafe.web.member.Member;
import com.beancafe.web.member.MemberRepository;
import lombok.RequiredArgsConstructor;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.util.List;

@Service
@RequiredArgsConstructor
@Transactional(readOnly = true) // ✅ 클래스 기본은 '읽기 전용'으로 설정 (조회 성능 최적화!)
public class CafeOrderService {

    private final MemberRepository memberRepository;
    private final CafeOrderRepository orderRepository;

    // ✅ 쓰기(등록/수정/삭제) 메서드에만 @Transactional 덮어쓰기 (readOnly = false)
    @Transactional
    public Long placeOrder(Long memberId, String menuName, int price, boolean forceFail) {
        Member member = memberRepository.findById(memberId)
                .orElseThrow(() -> new IllegalArgumentException("회원 없음"));

        // 1. 포인트 차감 (JPA 변경 감지로 UPDATE 예약!)
        member.usePoint(price);

        // 2. 도중에 장애 발생 시뮬레이션!
        if (forceFail) {
            throw new RuntimeException("결제 서버 통신 장애 발생!");
        }

        // 3. 주문 저장
        CafeOrder saved = orderRepository.save(new CafeOrder(member, menuName, price));
        return saved.getId();
    }

    // 클래스의 @Transactional(readOnly = true) 자동 적용!
    public List<CafeOrder> findAllOrders() {
        return orderRepository.findAllWithMember();
    }
}
```

### ⚡ `@Transactional(readOnly = true)`가 왜 좋을까?
1. JPA가 조회한 엔티티의 **변경 감지(Dirty Checking) 스냅샷을 만들지 않아 메모리와 CPU를 절약**합니다.
2. 실무에서 **쓰기 DB(Master)와 읽기 DB(Replica)를 분리**했을 때, `readOnly = true` 메서드는 자동으로 읽기 전용 DB로 트래픽을 분산시킬 수 있습니다!

---

## 🧪 직접 따라 치는 실습: 주문 실패 시 포인트 자동 롤백 눈으로 확인하기

> 📁 파일 위치: `src/test/java/com/beancafe/web/order/CafeOrderServiceTest.java`

```java
package com.beancafe.web.order;

import com.beancafe.web.member.Member;
import com.beancafe.web.member.MemberRepository;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;

import static org.assertj.core.api.Assertions.assertThat;
import static org.assertj.core.api.Assertions.assertThatThrownBy;

@SpringBootTest
class CafeOrderServiceTest {

    @Autowired MemberRepository memberRepository;
    @Autowired CafeOrderService orderService;

    @Test
    @DisplayName("주문 도중 예외가 발생하면 차감되었던 회원 포인트가 원래대로 롤백된다!")
    void rollbackPointWhenOrderFails() {
        // given: 포인트 10,000원 가진 회원 저장
        Member saved = memberRepository.save(new Member("이단골", 10000));

        // when: 주문 도중 강제로 RuntimeException 발생!
        assertThatThrownBy(() ->
                orderService.placeOrder(saved.getId(), "카페라떼", 5000, true)
        ).isInstanceOf(RuntimeException.class);

        // then: DB에서 다시 조회해도 포인트가 5,000원이 아니라 그대로 10,000원! (롤백 성공!)
        Member afterFail = memberRepository.findById(saved.getId()).orElseThrow();
        System.out.println("롤백 후 포인트 = " + afterFail.getPoint());
        assertThat(afterFail.getPoint()).isEqualTo(10000);
    }
}
```

---

## 🔥 3. 심화 (Deep Dive): `@Transactional` 프록시 동작과 실무 대형 함정 TOP 3!

기본편 9강에서 배운 **프록시(가짜 대역)**가 여기서 그대로 등장합니다!
스프링은 `@Transactional`이 붙은 서비스 빈을 **CGLIB 프록시로 감싸서**, 메서드 실행 전에 `트랜잭션 시작` → 실행 후 성공이면 `커밋`, 예외면 `롤백` 코드를 대신 실행해 줍니다!

```mermaid
flowchart LR
    CTRL["OrderController"] --> PROXY["CafeOrderService$$CGLIB (프록시)<br/>1. 트랜잭션 시작<br/>3. 커밋 또는 롤백!"]
    PROXY -->|"2. 진짜 메서드 호출"| REAL["진짜 CafeOrderService.placeOrder()"]
```

이 프록시 원리 때문에 **실무에서 99% 한 번은 밟는 함정 3가지**가 생깁니다:

### 함정 1: 💥 내부 호출 (Self-Invocation) — 트랜잭션이 아예 안 먹힘!
```java
public void outer() {
    this.inner(); // ❌ 프록시를 안 거치고 '진짜 자기 자신(this)'을 직접 호출 -> @Transactional 무시됨!!
}

@Transactional
public void inner() { ... }
```
- **해결**: 트랜잭션이 필요한 `inner()`를 **별도 서비스 클래스로 분리**해서 주입받아 호출하세요!

### 함정 2: 💥 `Checked Exception`은 기본으로 롤백되지 않는다!
- 스프링 `@Transactional`은 **`RuntimeException`과 `Error`일 때만 자동 롤백**하고, `IOException` 같은 Checked 예외는 기본으로 **커밋**해 버립니다!
- **해결**: 커스텀 예외는 `RuntimeException`을 상속하거나, Checked 예외도 롤백해야 한다면 `@Transactional(rollbackFor = Exception.class)`를 명시하세요!

### 함정 3: 💥 `private` 메서드에는 `@Transactional`이 동작하지 않는다!
- CGLIB 프록시는 클래스를 상속해서 메서드를 오버라이딩해야 하므로, **`private` 메서드는 오버라이딩 불가 → 트랜잭션 무시!** 반드시 `public` 메서드에 붙이세요!

---

## ✅ 4. 핵심 요약 & 자가 점검 퀴즈

### 핵심 요약
1. `@Transactional`은 내부 DB 작업이 **모두 성공(Commit)하거나, 예외 시 모두 취소(Rollback)**되도록 보장한다.
2. 클래스에 `@Transactional(readOnly = true)`, 쓰기 메서드에만 `@Transactional`을 붙이는 것이 실무 정석이다.
3. 프록시 방식이므로 **내부 호출(`this.method()`), `private` 메서드, Checked Exception** 3가지 함정을 반드시 주의해야 한다!

### 퀴즈
1. **Q1**: 서비스 클래스 안에서 트랜잭션이 없는 `methodA()`가 같은 클래스의 `@Transactional`이 붙은 `methodB()`를 직접 호출(`this.methodB()`)하면 트랜잭션이 적용될까?
2. **Q2**: 조회 전용 서비스 메서드에 `@Transactional(readOnly = true)`를 붙이면 어떤 이점이 있는가?

<details>
<summary>정답 및 해설 보기</summary>

1. **적용되지 않습니다!** 스프링 AOP 프록시를 거치지 않고 실제 객체(`this`)의 메서드를 직접 호출하기 때문입니다(Self-Invocation 함정).
2. JPA가 변경 감지용 스냅샷을 만들지 않아 **성능·메모리가 최적화**되며, Master/Replica DB 구조에서 **읽기 전용 DB로 자동 라우팅**할 수 있습니다.

</details>

---
👉 다음 강의: [9강. 실전 테스트 전략 (단위 · 슬라이스 · 통합 테스트)](./09-testing-strategy.md)
