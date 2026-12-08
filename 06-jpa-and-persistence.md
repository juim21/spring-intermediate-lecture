# 6강. 데이터베이스 연동과 JPA 시작 (`@Entity`와 영속성 컨텍스트)

> **한 줄 요약**: 지금까지 메모리 `HashMap`에 저장한 데이터는 서버를 끄면 전부 증발했습니다! 이제 **JPA(ORM)**를 도입해 자바 객체(`@Entity`)를 마치 자바 컬렉션에 넣듯 **관계형 DB 테이블에 자동 저장·수정·조회**합니다!

---

## 1. 왜 SQL을 직접 다 안 짜고 JPA를 쓸까?

옛날 순수 JDBC 방식은 메뉴 하나 저장할 때도 `INSERT INTO menu ...`, `PreparedStatement`, `ResultSet` 매핑 코드를 수십 줄씩 직접 짜야 했습니다. 필드 하나(`calorie`)를 추가하면 SQL 10군데를 전부 고쳐야 했죠!

**JPA (Java Persistence API)**는 **"자바 객체 ↔ DB 테이블"을 자동으로 통역해 주는 ORM(Object-Relational Mapping) 표준 기술**입니다! (실제 구현체로 **Hibernate**가 기본 동작합니다.)

```mermaid
flowchart LR
    JAVA["자바 엔티티 객체<br/>Menu(id=1, name='아메리카노', price=4500)"] <-->|"JPA (Hibernate)<br/>SQL 자동 생성 & 매핑!"| DB["DB 테이블 (MENU)<br/>| id | name | price |"]
```

---

## 2. `@Entity` 작성 필수 규칙 4가지 (초보자 체크리스트!)

```java
package com.beancafe.web.menu;

import jakarta.persistence.*;
import lombok.AccessLevel;
import lombok.Getter;
import lombok.NoArgsConstructor;

@Entity // ✅ "이 클래스는 DB 테이블과 매핑되는 JPA 엔티티입니다!"
@Getter
@NoArgsConstructor(access = AccessLevel.PROTECTED) // ⭐ JPA 필수: 기본 생성자! (외부 new 방지는 protected)
public class Menu {

    @Id // ✅ 기본 키 (Primary Key)
    @GeneratedValue(strategy = GenerationType.IDENTITY) // ✅ DB가 알아서 1, 2, 3... 자동 번호 증가!
    private Long id;

    @Column(nullable = false, length = 50)
    private String name;

    @Column(nullable = false)
    private int price;

    public Menu(String name, int price) {
        this.name = name;
        this.price = price;
    }

    // ✅ Setter 대신 의미 있는 비즈니스 메서드!
    public void changePrice(int newPrice) {
        if (newPrice < 100) throw new IllegalArgumentException("가격은 100원 이상이어야 합니다.");
        this.price = newPrice;
    }
}
```

### ⚠️ 꼭 기억할 4가지
1. **`@Entity`**와 **`@Id`**는 필수!
2. **기본 생성자(`public` 또는 `protected`)**가 반드시 있어야 함! *(JPA가 DB에서 데이터를 읽어 리플렉션으로 객체를 만들 때 기본 생성자를 호출하기 때문!)*
3. `@GeneratedValue(strategy = GenerationType.IDENTITY)`: MySQL의 `AUTO_INCREMENT`, H2 자동 증가와 매칭!
4. 엔티티에는 무분별한 `@Setter`를 열지 말고 `changePrice()`처럼 **의미 있는 변경 메서드**만 두는 것이 정석입니다.

---

## 🧪 직접 따라 치는 실습: H2 콘솔에서 자동 생성된 테이블 & SQL 눈으로 확인하기

1. `README`에 안내한 `application.yml` 설정과 위 `Menu.java`를 작성한 뒤 `BeancafeWebApplication`을 실행합니다!
2. 콘솔 로그에 Hibernate가 자동으로 날린 **`create table menu (...)`** SQL이 찍히는 걸 확인하세요!
3. 브라우저에서 **`http://localhost:8080/h2-console`** 접속!
   - **JDBC URL**: `jdbc:h2:mem:beancafe` (⚠️ `application.yml`과 똑같이 입력!)
   - **User Name**: `sa` / **Password**: *(비워두기)* → **Connect** 클릭!
4. 왼쪽 목록에 **`MENU` 테이블**이 자동으로 만들어져 있으면 대성공! 🎉

---

## 🔥 3. 심화 (Deep Dive): JPA의 심장 — 영속성 컨텍스트(Persistence Context)

> 💡 **일상 비유: '트랜잭션 동안만 열리는 1차 장바구니(캐시)'**
> JPA는 `save()`나 `find()`를 호출할 때 매번 DB까지 왕복하지 않고, **영속성 컨텍스트(EntityManager 내부 장바구니)**에 엔티티를 먼저 담아 관리합니다!

이 장바구니 덕분에 마법 같은 **3가지 기능**이 공짜로 동작합니다:

1. **1차 캐시 (같은 ID 두 번 조회 시 SQL 1번만!)**:
   - 한 트랜잭션 안에서 `findById(1L)`을 두 번 부르면, 첫 번째만 DB에서 가져와 장바구니에 넣고 두 번째는 **DB에 안 가고 장바구니에서 바로 꺼내 줍니다!**
2. **쓰기 지연 (SQL 모아서 한 번에 전송)**:
   - `save(menu1)`, `save(menu2)`를 하면 바로 DB에 안 쏘고 장바구니에 모아뒀다가, **트랜잭션이 커밋되는 순간 한꺼번에 `INSERT` SQL을 전송**합니다! *(단, `IDENTITY` 전략은 DB에 넣어야 ID를 알 수 있어 `save` 시점에 즉시 `INSERT`됨)*
3. **⭐ 변경 감지 (Dirty Checking — `update()` 메서드가 없는 이유!)**:
   - JPA에는 `repository.update(menu)` 같은 메서드가 없습니다!
   - 트랜잭션 안에서 조회한 엔티티의 값을 `menu.changePrice(5500);`으로 **자바 객체 값만 바꾸면**, 트랜잭션 종료 시 JPA가 **최초 스냅샷과 비교해 바뀐 것을 감지하고 자동으로 `UPDATE menu SET price=5500 WHERE id=1` SQL을 날려줍니다!!**

---

## ✅ 4. 핵심 요약 & 자가 점검 퀴즈

### 핵심 요약
1. JPA(ORM)는 `@Entity` 자바 객체와 DB 테이블을 자동으로 매핑하고 SQL을 생성해 준다.
2. `@Entity` 클래스에는 **`@Id`**와 **`protected` 이상의 기본 생성자**가 반드시 필요하다.
3. 영속성 컨텍스트의 **변경 감지(Dirty Checking)** 덕분에, 트랜잭션 안에서 엔티티 값만 바꾸면 `UPDATE` SQL이 자동으로 실행된다!

### 퀴즈
1. **Q1**: `@Entity` 클래스에 `@NoArgsConstructor(access = AccessLevel.PROTECTED)`를 꼭 붙여주는 이유는?
2. **Q2**: JPA에서 데이터를 수정할 때 `update()` 메서드를 따로 호출하지 않아도 DB에 `UPDATE` SQL이 날아가는 기능을 무엇이라고 부르는가?

<details>
<summary>정답 및 해설 보기</summary>

1. JPA(Hibernate)가 DB 조회 결과를 엔티티 객체로 복원할 때 **기본 생성자가 필수**이며, `protected`로 제한하면 JPA는 쓸 수 있으면서도 개발자가 실수로 빈 `new Menu()`를 호출하는 것을 막을 수 있기 때문입니다.
2. **변경 감지 (Dirty Checking)**입니다.

</details>

---
👉 다음 강의: [7강. Spring Data JPA와 연관관계 핵심 (`LAZY` & N+1 해결)](./07-spring-data-jpa-relations.md)
