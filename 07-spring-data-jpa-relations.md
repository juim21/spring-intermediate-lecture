# 7강. Spring Data JPA와 연관관계 핵심

> **한 줄 요약**: **Spring Data JPA**는 `JpaRepository` 인터페이스 딱 3줄만 적으면 구현 클래스를 스프링이 자동 생성해 CRUD를 끝내줍니다! 여기에 실무에서 가장 중요한 **`@ManyToOne(fetch = FetchType.LAZY)`**와 **N+1 문제 해결법**까지 완벽히 잡습니다.

---

## 1. 구현 클래스 없이 끝나는 마법: `JpaRepository`

```java
package com.beancafe.web.menu;

import org.springframework.data.jpa.repository.JpaRepository;
import java.util.List;

// ✅ 구현 클래스를 만들 필요가 전혀 없습니다! 스프링이 실행 시점에 프록시 구현체를 자동 생성해 빈으로 등록!
public interface MenuRepository extends JpaRepository<Menu, Long> {

    // ⭐ 메서드 이름만 규칙대로 지으면 SQL을 자동 생성! (쿼리 메서드)
    // -> SELECT * FROM menu WHERE name LIKE '%keyword%'
    List<Menu> findByNameContaining(String keyword);

    // -> SELECT * FROM menu WHERE price <= ?
    List<Menu> findByPriceLessThanEqual(int maxPrice);
}
```
- `save()`, `findById()`, `findAll()`, `deleteById()`, `count()` 등 기본 CRUD 메서드는 전부 **공짜로 자동 제공**됩니다!

---

## 2. 연관관계 핵심: 회원(`Member`)과 주문(`CafeOrder`) 연결하기

"한 명의 회원(`1`)은 여러 건의 주문(`N`)을 할 수 있다!"
DB 테이블에서는 **`N`쪽(주문 테이블)이 외래 키(`member_id`)**를 가집니다. JPA에서도 똑같이 **`CafeOrder`에 `@ManyToOne`**을 붙입니다!

```java
@Entity
@Getter
@NoArgsConstructor(access = AccessLevel.PROTECTED)
public class Member {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String name;
    private int point;

    public Member(String name, int point) {
        this.name = name;
        this.point = point;
    }

    public void usePoint(int amount) {
        if (this.point < amount) throw new IllegalStateException("포인트가 부족합니다!");
        this.point -= amount;
    }
}
```

```java
@Entity
@Getter
@NoArgsConstructor(access = AccessLevel.PROTECTED)
public class CafeOrder { // 참고: SQL 예약어 'ORDER'와 충돌을 피하기 위해 테이블/클래스명을 CafeOrder로!
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    // ⭐ 실무 절대 철칙: 모든 @ManyToOne / @OneToOne은 무조건 fetch = FetchType.LAZY!
    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "member_id", nullable = false)
    private Member member;

    private String menuName;
    private int totalPrice;

    public CafeOrder(Member member, String menuName, int totalPrice) {
        this.member = member;
        this.menuName = menuName;
        this.totalPrice = totalPrice;
    }
}
```

> ⚠️ **초보자 주의**: 클래스 이름을 `Order`로 만들면 SQL의 `ORDER BY` 예약어와 충돌해 테이블 생성 시 에러가 납니다! 실무에서는 `@Table(name = "orders")` 또는 `CafeOrder`처럼 예약어를 피해 이름을 짓습니다.

---

## 🧪 직접 따라 치는 실습: 연관관계 저장 & `JpaRepository` 조회 테스트

> 📁 파일 위치: `src/test/java/com/beancafe/web/order/CafeOrderRepositoryTest.java`

```java
package com.beancafe.web.order;

import com.beancafe.web.member.Member;
import com.beancafe.web.member.MemberRepository;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.orm.jpa.DataJpaTest;

import static org.assertj.core.api.Assertions.assertThat;

@DataJpaTest // JPA 관련 빈 + 인메모리 H2 DB만 빠르게 띄우는 슬라이스 테스트!
class CafeOrderRepositoryTest {

    @Autowired MemberRepository memberRepository;
    @Autowired CafeOrderRepository orderRepository;

    @Test
    @DisplayName("회원과 주문을 연관관계로 저장하고 조회한다")
    void saveAndFindOrder() {
        // given
        Member member = memberRepository.save(new Member("김단골", 10000));
        CafeOrder savedOrder = orderRepository.save(new CafeOrder(member, "아이스 아메리카노", 4500));

        // when
        CafeOrder found = orderRepository.findById(savedOrder.getId()).orElseThrow();

        // then
        assertThat(found.getMenuName()).isEqualTo("아이스 아메리카노");
        assertThat(found.getMember().getName()).isEqualTo("김단골");
    }
}
```

---

## 🔥 3. 심화 (Deep Dive): 지연 로딩(`LAZY`)과 악명 높은 'N+1 문제' 1분 이해!

### 3-1. 왜 무조건 `fetch = FetchType.LAZY`를 써야 할까?
- `@ManyToOne`의 기본값은 **`EAGER`(즉시 로딩)**입니다! 주문을 1건만 조회해도 내가 쓰지도 않을 `Member` 정보까지 무조건 JOIN해서 끌고 오므로 성능이 망가집니다.
- **`LAZY`(지연 로딩)**를 붙이면:
  1. `orderRepository.findById(1L)`을 호출할 때는 **`CafeOrder`만 딱 조회**하고, `order.member` 자리에는 **가짜 프록시 객체(기본편 9강 원리!)**를 끼워둡니다.
  2. 나중에 실제로 `order.getMember().getName()`을 부르는 순간에만 `SELECT * FROM member WHERE id = ?`를 실행합니다!

### 3-2. 면접 1순위: N+1 문제란? (초쉬운 비유!)
> **상황**: 주문 목록 10건(`findAll()`)을 화면에 뿌리면서 각 주문의 **주문자 이름(`order.getMember().getName()`)**을 출력합니다!
- **벌어지는 일 (N+1 쿼리 폭발 💥)**:
  - ① `findAll()`로 주문 10건을 가져오는 SQL **1번** 실행!
  - ② `for`문을 돌며 `order.getMember().getName()`을 부를 때마다 회원 조회 SQL이 **10번(N번)** 추가로 날아감!
  - 주문이 1,000건이면 **SQL이 1,001번** 날아가며 DB가 뻗어버립니다!

### ✅ 초간단 해결책: JPQL `JOIN FETCH` (한 방 쿼리!)
Repository에 메서드 하나만 추가하면 **주문 + 회원을 단 1번의 SQL JOIN**으로 싹 가져옵니다!
```java
public interface CafeOrderRepository extends JpaRepository<CafeOrder, Long> {
    @Query("select o from CafeOrder o join fetch o.member")
    List<CafeOrder> findAllWithMember(); // ✅ 주문이 1,000건이어도 SQL 딱 1번!
}
```

---

## ✅ 4. 핵심 요약 & 자가 점검 퀴즈

### 핵심 요약
1. `JpaRepository<엔티티, ID타입>`을 상속받으면 구현체 없이 기본 CRUD와 쿼리 메서드가 자동 생성된다.
2. 모든 `@ManyToOne`, `@OneToOne` 연관관계는 반드시 **`fetch = FetchType.LAZY`**로 설정한다.
3. 목록 조회 시 연관 엔티티까지 함께 써야 한다면 **`JOIN FETCH`**로 N+1 문제를 해결한다!

### 퀴즈
1. **Q1**: `@ManyToOne`의 기본 `fetch` 전략은 `LAZY`인가, `EAGER`인가?
2. **Q2**: 주문 50건을 조회한 뒤 각 주문의 회원 이름을 출력했더니 총 51번의 SELECT 쿼리가 실행되었다. 이 현상의 이름과 가장 대표적인 해결법은?

<details>
<summary>정답 및 해설 보기</summary>

1. **`EAGER`(즉시 로딩)**입니다! 그래서 실무에서는 모든 `@ManyToOne`에 반드시 수동으로 `fetch = FetchType.LAZY`를 명시해야 합니다.
2. **N+1 문제**이며, JPQL의 **`JOIN FETCH`** (또는 `@EntityGraph`)를 사용해 1번의 조인 쿼리로 함께 조회하여 해결합니다.

</details>

---
👉 다음 강의: [8강. 트랜잭션(`@Transactional`) 완전 정복](./08-transaction-deep-dive.md)
