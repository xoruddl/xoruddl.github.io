---
layout: post
title: "Spring Data JPA (7) - 영속성 컨텍스트와 엔티티 생명주기"
date: 2026-12-18 18:25:49 +0900
categories: ["Spring", "Spring Data JPA"]
tags: ["spring-data-jpa", "jpa", "hibernate", "persistence-context", "entitymanager", "entity-lifecycle"]
---

이 글에서는 영속성 컨텍스트가 무엇을 보관하고, 그 덕분에 어떤 일이 가능해지는지 정리한다. 그리고 엔티티가 영속성 컨텍스트에 들어가고 나오는 과정, 즉 **엔티티 생명주기**를 `persist`, `detach`, `clear`, `remove`, `merge`와 함께 살펴본다.

---

## 1. 개요

영속성 컨텍스트는 "엔티티를 영구 저장하는 환경"이라는 뜻의 이름이지만, 실제로 떠올리기 쉬운 모양은 **`EntityManager`가 내부에 들고 있는 엔티티 보관함**이다. `EntityManager`로 조회하거나 저장한 엔티티는 곧바로 버려지지 않고 이 보관함에 들어간다.

이 보관함이 있기 때문에 JPA는 같은 엔티티를 다시 조회하지 않고, 같은 행을 같은 객체로 돌려주며, SQL을 모았다가 한꺼번에 보낼 수 있다. 변경 감지도 이 보관함 위에서 동작한다.

이 글의 예제는 2편에서 만든 `Member` 엔티티와, `@SpringBootTest` + `@Transactional` 테스트 클래스를 그대로 사용한다. 내부 동작을 보기 위해 `EntityManager`를 직접 주입받는다.

```java
@SpringBootTest
@Transactional
class PersistenceContextTest {

    @PersistenceContext
    EntityManager em;

    @Autowired
    MemberRepository memberRepository;
}
```

테스트의 `@Transactional`은 메서드가 끝나면 기본적으로 롤백한다. 그래서 각 테스트는 서로의 데이터에 영향을 주지 않는다.

---

## 2. 영속성 컨텍스트는 (타입, ID)를 키로 쓰는 Map이다

영속성 컨텍스트를 가장 단순하게 그리면, 키가 **(엔티티 타입, 식별자)** 이고 값이 **엔티티 인스턴스**인 Map이다.

```
영속성 컨텍스트 (트랜잭션 하나에 하나)
┌──────────────────────────────┬──────────────────────────┐
│ 키: (엔티티 타입, ID)           │ 값: 엔티티 인스턴스           │
├──────────────────────────────┼──────────────────────────┤
│ (Member, 1L)                 │ Member@1a2b {name=kim}   │
│ (Member, 2L)                 │ Member@3c4d {name=lee}   │
└──────────────────────────────┴──────────────────────────┘
```

키에 타입이 들어가는 이유는 `Member`의 1번과 `Team`의 1번이 서로 다른 엔티티이기 때문이다. 같은 타입 안에서는 ID가 행을 구분하므로, (타입, ID) 한 쌍이 데이터베이스의 행 하나를 정확히 가리킨다.

실제 Hibernate 내부 구현은 이보다 복잡하다. Hibernate는 `Session`(JPA의 `EntityManager`를 구현한 객체)마다 `PersistenceContext`라는 객체를 두고, 엔티티 외에도 로딩 당시의 상태 사본(스냅샷), 엔티티 상태 정보 등을 함께 보관한다. 그래도 "키로 찾으면 엔티티가 나오는 Map"이라는 그림으로 대부분의 동작을 설명할 수 있다.

중요한 점은 **영속성 컨텍스트가 `EntityManager` 하나에 하나씩 생긴다**는 것이다. Spring에서는 보통 트랜잭션이 시작될 때 `EntityManager`가 만들어지고 트랜잭션이 끝날 때 닫히므로, 실질적으로 **트랜잭션 하나에 영속성 컨텍스트 하나**라고 생각하면 된다.

---

## 3. 1차 캐시: 이미 있으면 SELECT하지 않는다

`em.find(Member.class, id)`를 호출하면 Hibernate는 데이터베이스로 가기 전에 먼저 영속성 컨텍스트를 확인한다.

1. (Member, id) 키로 영속성 컨텍스트를 찾는다.
2. 있으면 그 인스턴스를 바로 돌려준다. SQL은 나가지 않는다.
3. 없으면 SELECT를 실행하고, 결과로 만든 엔티티를 영속성 컨텍스트에 넣은 뒤 돌려준다.

이 보관함을 데이터베이스 앞에 놓인 캐시로 볼 수 있어서 **1차 캐시(first-level cache)** 라고 부른다. 같은 ID로 두 번 조회해 확인해 보자.

```java
@Test
void 같은_ID를_두_번_조회하면_SELECT는_한_번() {
    Member saved = memberRepository.save(new Member("kim", "kim@example.com", 20));
    em.flush();
    em.clear(); // 영속성 컨텍스트를 비워서 다음 조회가 DB로 가게 만든다

    System.out.println("=== 첫 번째 조회 ===");
    Member first = em.find(Member.class, saved.getId());
    System.out.println("=== 두 번째 조회 ===");
    Member second = em.find(Member.class, saved.getId());
}
```

`em.flush()`와 `em.clear()`는 뒤에서 설명한다. 지금은 "저장한 내용을 DB에 보내고 보관함을 비운다" 정도로 이해하면 된다. 실행하면 SELECT는 첫 번째 조회에서만 나간다.

```sql
=== 첫 번째 조회 ===
select
    m1_0.id,
    m1_0.age,
    m1_0.email,
    m1_0.name 
from
    member m1_0 
where
    m1_0.id=?
=== 두 번째 조회 ===
```

두 번째 조회는 영속성 컨텍스트에서 끝났다. Spring Data JPA의 `memberRepository.findById(id)`도 내부에서 `em.find`를 호출하므로 똑같이 동작한다.

다만 1차 캐시는 성능 향상 효과가 크지 않다. 트랜잭션이 끝나면 영속성 컨텍스트도 사라지기 때문에, 한 요청 안에서 같은 엔티티를 여러 번 조회할 때만 이득이 있다.

> JPQL이나 쿼리 메서드(`findByName` 등)는 1차 캐시를 먼저 확인하지 않는다. 조건으로 행을 찾아야 하므로 SQL은 항상 실행된다. 다만 결과 행의 ID가 이미 영속성 컨텍스트에 있으면, 새 객체를 만들지 않고 보관 중인 인스턴스를 돌려준다.

---

## 4. 동일성 보장: 같은 행은 같은 객체다

영속성 컨텍스트에서는 (타입, ID)마다 인스턴스를 하나만 보관하므로, 같은 영속성 컨텍스트 안에서는 항상 같은 인스턴스가 나온다.

```java
@Test
void 같은_영속성_컨텍스트에서는_같은_인스턴스() {
    Member saved = memberRepository.save(new Member("kim", "kim@example.com", 20));
    em.flush();
    em.clear();

    Member a = em.find(Member.class, saved.getId());
    Member b = memberRepository.findById(saved.getId()).orElseThrow();
    List<Member> list = em.createQuery("select m from Member m where m.name = 'kim'", Member.class)
                          .getResultList();

    assertThat(a).isSameAs(b);
    assertThat(a).isSameAs(list.get(0));
}
```

`em.find`, `findById`, JPQL처럼 조회 방법이 달라도 결과는 같은 인스턴스다. JPQL은 SELECT를 실행하지만, 결과 행의 ID가 (Member, 1L)로 이미 보관되어 있으므로 Hibernate는 행 데이터로 새 객체를 만들지 않고 기존 인스턴스를 돌려준다.

이 성질을 **동일성 보장(identity guarantee)** 이라고 한다. 같은 행을 가리키는 객체가 하나뿐이므로, 한쪽에서 바꾼 값이 다른 쪽에서 안 보이는 혼란이 생기지 않는다. 데이터베이스의 격리 수준으로 치면 같은 트랜잭션 안에서 "같은 행을 다시 읽어도 같은 값"인 반복 가능한 읽기(repeatable read)를 애플리케이션 계층에서 제공하는 셈이다.

---

## 5. 쓰기 지연: SQL을 모았다가 flush 때 보낸다

영속성 컨텍스트는 조회뿐 아니라 쓰기에도 끼어든다. `em.remove(member)`를 호출해도 DELETE가 즉시 나가지 않는다. Hibernate는 "이 엔티티를 지워야 한다"는 작업을 `ActionQueue`라는 내부 대기열에 쌓아 두고, **flush** 시점에 대기열의 작업을 SQL로 바꿔 한꺼번에 보낸다. 이를 **쓰기 지연(transactional write-behind)** 이라고 한다.

**flush**는 영속성 컨텍스트에 쌓인 변경 내용을 데이터베이스에 SQL로 보내는 동작이다. 트랜잭션 커밋 직전에 자동으로 일어나고, `em.flush()`로 직접 호출할 수도 있다.

```java
@Test
void 삭제는_flush_때_DELETE로_나간다() {
    Member kim = memberRepository.save(new Member("kim", "kim@example.com", 20));
    Member lee = memberRepository.save(new Member("lee", "lee@example.com", 25));

    em.remove(kim);
    em.remove(lee);
    System.out.println("=== remove 호출 끝, flush 전 ===");

    em.flush();
    System.out.println("=== flush 끝 ===");
}
```

```sql
=== remove 호출 끝, flush 전 ===
delete 
from
    member 
where
    id=?
delete 
from
    member 
where
    id=?
=== flush 끝 ===
```

DELETE 두 개가 `remove` 호출 시점이 아니라 flush 시점에 나갔다. 커밋 전까지 SQL을 모아 두면 다음과 같은 장점이 있다.

- 트랜잭션이 롤백되면 애초에 보낼 필요가 없던 SQL을 보내지 않는다.
- 같은 종류의 SQL을 모아 JDBC 배치(batch)로 묶어 보낼 수 있다.
- 데이터베이스에 행 잠금이 걸리는 시간을 커밋 직전으로 줄일 수 있다.

### 5.1 그런데 INSERT는 바로 나간다

같은 실험을 저장으로 해 보면 결과가 다르다. `memberRepository.save(...)`(내부에서 `em.persist`)를 호출하는 순간 INSERT가 바로 나간다.

```java
@Test
void IDENTITY_전략에서는_persist_시점에_INSERT() {
    System.out.println("=== persist 전 ===");
    em.persist(new Member("park", "park@example.com", 30));
    System.out.println("=== persist 후 ===");
}
```

```sql
=== persist 전 ===
insert 
into
    member
    (age, email, name, id) 
values
    (?, ?, ?, default)
=== persist 후 ===
```

원인은 `Member`의 ID 전략인 `GenerationType.IDENTITY`에 있다. IDENTITY는 ID를 데이터베이스의 자동 증가(auto increment) 기능으로 만든다. 그런데 영속성 컨텍스트는 (타입, ID)를 키로 엔티티를 보관해야 하므로, `persist` 시점에 ID를 알아야 한다. ID를 알려면 INSERT를 실제로 실행해 보는 수밖에 없어서, IDENTITY 전략에서는 INSERT만 쓰기 지연에서 빠진다.

다른 ID 전략에서는 INSERT도 쓰기 지연 대상이 된다.

---

## 6. 엔티티의 네 가지 상태

엔티티 객체는 영속성 컨텍스트와의 관계에 따라 네 가지 상태 중 하나에 있다.

| 상태 | 뜻 | 영속성 컨텍스트가 관리하는가 |
| --- | --- | --- |
| 비영속(new / transient) | `new`로 막 만든 객체. JPA와 아무 관계가 없다 | 아니오 |
| 영속(managed) | 영속성 컨텍스트에 들어가 관리되는 상태 | 예 |
| 준영속(detached) | 영속 상태였다가 영속성 컨텍스트에서 분리된 상태 | 아니오 |
| 삭제(removed) | 삭제가 예약된 상태. flush 때 DELETE가 나간다 | 예(삭제 예정) |

상태 사이를 오가는 메서드를 그림으로 그리면 다음과 같다.

```
              new Member(...)
                    │
                    ▼
            ┌───────────────┐
            │ 비영속(new)     │
            └───────────────┘
                    │ persist
                    ▼
  find / JPQL  ┌───────────────┐   detach / clear / close   ┌───────────────┐
 ────────────▶ │  영속(managed) │ ─────────────────────────▶ │ 준영속(detached)│
               │               │ ◀───────────────────────── │               │
               └───────────────┘      merge (사본이 영속)      └───────────────┘
                 │         ▲
          remove │         │ persist
                 ▼         │
            ┌───────────────┐
            │ 삭제(removed)  │ ── flush ──▶ DELETE
            └───────────────┘
```

**영속 상태**만 영속성 컨텍스트의 혜택을 받는다는 점이 핵심이다. 1차 캐시, 동일성 보장, 쓰기 지연, 변경 감지와 지연 로딩은 모두 영속 상태의 엔티티에만 적용된다.

---

## 7. 상태를 바꾸는 메서드

### 7.1 persist: 비영속 → 영속

`persist`는 비영속 객체를 영속성 컨텍스트에 넣는다. 위에서 봤듯이 IDENTITY 전략에서는 이때 INSERT가 실행되고, 데이터베이스가 만든 ID가 객체의 `id` 필드에 채워진다.

```java
Member member = new Member("kim", "kim@example.com", 20); // 비영속
em.persist(member);                                        // 영속

assertThat(member.getId()).isNotNull();
assertThat(em.contains(member)).isTrue();
```

`em.contains(entity)`는 그 인스턴스가 현재 영속성 컨텍스트에서 관리되는지 알려 준다.

### 7.2 detach와 clear: 영속 → 준영속

`em.detach(entity)`는 엔티티 하나를, `em.clear()`는 영속성 컨텍스트 전체를 비운다. `EntityManager`가 닫힐 때도 그 안의 모든 엔티티가 준영속이 된다.

```java
@Test
void clear_후에는_다시_SELECT하고_다른_인스턴스가_나온다() {
    Member saved = memberRepository.save(new Member("kim", "kim@example.com", 20));
    Long id = saved.getId();

    em.clear();
    assertThat(em.contains(saved)).isFalse(); // saved는 준영속

    Member found = em.find(Member.class, id);  // SELECT 실행
    assertThat(found).isNotSameAs(saved);
}
```

`clear` 이후 `find`는 영속성 컨텍스트가 비어 있으므로 SELECT를 실행하고, 결과로 **새 인스턴스**를 만든다. `saved`는 여전히 메모리에 있고 필드 값도 그대로지만, 더 이상 관리되지 않는 객체다.

준영속 엔티티의 값을 바꾸면 어떻게 될까. 영속성 컨텍스트가 그 객체를 모르므로, `saved.changeName("lee")`를 호출해도 UPDATE는 나가지 않는다. 이 차이가 왜 생기는지는 변경 감지에서 설명한다.

이 시리즈의 예제에서 `em.flush()` 다음에 `em.clear()`를 자주 호출하는 이유도 여기 있다. flush로 SQL을 보낸 뒤 영속성 컨텍스트를 비워야, 다음 조회가 1차 캐시에서 끝나지 않고 실제 SELECT를 실행해 DB에 저장된 값을 보여 주기 때문이다.

### 7.3 remove: 영속 → 삭제

`remove`는 영속 엔티티를 삭제 상태로 바꾸고, DELETE를 flush 시점까지 미룬다. **영속 상태**의 엔티티만 넘길 수 있고, 준영속 엔티티를 넘기면 `IllegalArgumentException`이 발생한다.

Spring Data JPA의 `delete(entity)`가 내부에서 엔티티를 먼저 확인하는 것도 이 규칙 때문이다. `SimpleJpaRepository.delete`는 넘어온 엔티티가 영속 상태가 아니면 ID로 다시 조회해 영속 상태로 만든 뒤 `remove`를 호출한다.

### 7.4 merge: 준영속 → 영속(사본)

`merge`는 준영속 엔티티의 값을 영속성 컨텍스트에 반영한다. 이름 때문에 "넘긴 객체가 다시 영속 상태가 된다"고 오해하기 쉽지만, 실제 동작은 다르다.

1. 넘겨받은 엔티티의 ID로 영속성 컨텍스트를 찾는다. 없으면 SELECT로 조회해 영속 엔티티를 만든다.
2. 넘겨받은 엔티티의 필드 값을 그 **영속 엔티티**에 복사한다.
3. 영속 엔티티를 반환한다. 넘겨받은 객체는 여전히 준영속이다.

```java
@Test
void merge는_영속_사본을_돌려준다() {
    Member saved = memberRepository.save(new Member("kim", "kim@example.com", 20));
    em.flush();
    em.clear();                         // saved는 준영속

    saved.changeName("lee");            // 준영속 객체 수정 (아직 아무 일도 없다)
    Member merged = em.merge(saved);    // SELECT 후 값 복사

    assertThat(merged).isNotSameAs(saved);
    assertThat(em.contains(merged)).isTrue();
    assertThat(em.contains(saved)).isFalse();

    em.flush();                         // UPDATE member set ... name='lee'
}
```

```sql
select
    m1_0.id,
    m1_0.age,
    m1_0.email,
    m1_0.name 
from
    member m1_0 
where
    m1_0.id=?
update
    member 
set
    age=?,
    email=?,
    name=? 
where
    id=?
```

`merge` 시점에 SELECT가 나가 영속 엔티티를 만들고, 값이 복사된 결과가 flush 때 UPDATE로 나갔다. 그래서 `merge`를 쓴 뒤에는 **반환값**을 계속 사용해야 한다. 넘긴 객체를 계속 수정하면 그 변경은 반영되지 않는다.

`merge`는 모든 필드를 덮어쓴다는 점도 주의해야 한다. 준영속 객체에서 값이 비어 있는 필드가 있으면 그 `null`도 그대로 복사된다.

### 7.5 Spring Data JPA의 save와 연결하기

1편에서 본 `SimpleJpaRepository.save`를 다시 보면 이제 의미가 잘 이해된다.

```java
@Transactional
public <S extends T> S save(S entity) {
    if (entityInformation.isNew(entity)) {
        entityManager.persist(entity);
        return entity;
    } else {
        return entityManager.merge(entity);
    }
}
```

새 엔티티(ID가 `null`)면 `persist`로 비영속 → 영속으로 바꾸고, ID가 있으면 `merge`로 처리한다. `save`가 반환값을 가지는 이유가 바로 `merge`가 사본을 돌려주기 때문이다. 습관적으로 `member = memberRepository.save(member);`처럼 반환값을 받아 쓰는 것이 안전하다.

ID를 직접 할당하는 엔티티는 `save`할 때 ID가 이미 있으므로 `isNew`가 `false`가 되어 `merge`로 간다. 그러면 저장 전에 불필요한 SELECT가 한 번 더 나간다. 이 시리즈의 `Member`처럼 ID를 데이터베이스가 만들게 하면 이 문제를 만나지 않는다.

---

## 8. 정리

영속성 컨텍스트는 `EntityManager`가 가진 엔티티 보관함이고, (엔티티 타입, ID)를 키로 인스턴스를 하나씩 보관하는 Map으로 그릴 수 있다. 이미 보관 중인 엔티티는 SELECT 없이 돌려주고(1차 캐시), 같은 행은 항상 같은 인스턴스로 돌려주며(동일성 보장), INSERT·UPDATE·DELETE는 `ActionQueue`에 모았다가 flush 때 보낸다(쓰기 지연). 단, IDENTITY 전략에서는 ID를 얻기 위해 INSERT가 `persist` 시점에 바로 실행된다.

엔티티는 비영속, 영속, 준영속, 삭제 네 상태를 오가며, 영속성 컨텍스트의 기능은 **영속 상태**에만 적용된다. `detach`·`clear`는 엔티티를 준영속으로 만들고, `merge`는 넘긴 객체가 아니라 영속 상태의 **사본**을 돌려준다. Spring Data JPA의 `save`도 이 두 메서드 위에서 동작한다.
