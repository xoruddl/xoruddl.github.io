---
layout: post
title: "Spring Data JPA (8) - 변경 감지와 flush, save 없이 UPDATE가 나가는 이유"
date: 2026-12-18 18:25:50 +0900
categories: ["Spring", "Spring Data JPA"]
tags: ["spring-data-jpa", "jpa", "hibernate", "dirty-checking", "flush", "persistence-context"]
---

JPA를 처음 쓰면 가장 신기하면서도 불안한 장면이 있다. 회원을 조회해서 이름만 바꿨을 뿐인데, `save`를 호출하지 않아도 UPDATE가 나간다.

```java
Member member = memberRepository.findById(id).orElseThrow();
member.changeName("lee");
// save 호출 없음 → 그런데 UPDATE가 나간다
```

이번 글에서는 이 동작의 정체인 **변경 감지(dirty checking)** 가 어떻게 동작하는지, 그리고 변경 내용이 데이터베이스로 가는 순간인 **flush**가 언제 일어나는지 정리한다. 7편의 영속성 컨텍스트와 쓰기 지연을 이어서 사용한다.

---

## 1. 개요

7편에서 영속성 컨텍스트는 엔티티를 (타입, ID) 키로 보관하고, SQL을 모았다가 flush 때 보낸다고 했다. 그런데 `remove`나 `persist`는 개발자가 메서드를 호출하니 영속성 컨텍스트가 할 일을 알 수 있다. 반면 `member.changeName("lee")`는 평범한 자바 메서드 호출이라, JPA는 이 호출이 일어났다는 사실을 직접 전달받지 못한다.

그런데도 UPDATE가 나가는 이유는 영속성 컨텍스트가 **처음 읽었을 때의 상태를 기억해 두었다가, flush 시점에 현재 상태와 비교**하기 때문이다. 이 비교가 변경 감지다. 원리를 알면 "언제 UPDATE가 나가는지", "왜 어떤 경우에는 안 나가는지"를 예측할 수 있다.

예제는 7편과 같은 테스트 클래스(`@SpringBootTest` + `@Transactional`, `EntityManager` 주입)를 사용한다.

---

## 2. save 없이 UPDATE가 나가는 실험

먼저 현상을 로그로 확인한다. 회원을 저장하고 영속성 컨텍스트를 비운 뒤, 다시 조회해서 이름만 바꾼다.

```java
@Test
void 영속_엔티티의_값만_바꿔도_UPDATE가_나간다() {
    Member saved = memberRepository.save(new Member("kim", "kim@example.com", 20));
    em.flush();
    em.clear();

    Member member = memberRepository.findById(saved.getId()).orElseThrow();
    member.changeName("lee");
    System.out.println("=== changeName 호출 끝 ===");

    em.flush();
    System.out.println("=== flush 끝 ===");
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
=== changeName 호출 끝 ===
update
    member 
set
    age=?,
    email=?,
    name=? 
where
    id=?
=== flush 끝 ===
```

두 가지를 확인할 수 있다.

- UPDATE는 `changeName`을 호출한 순간이 아니라 **flush 시점**에 나갔다.
- `save`를 호출한 적이 없다.

테스트에서 `em.flush()`를 직접 호출한 이유도 짚어 두자. 테스트의 `@Transactional`은 메서드가 끝나면 **롤백**한다. 롤백할 때는 flush가 일어나지 않으므로, `em.flush()`가 없으면 UPDATE 로그 자체가 보이지 않는다. 운영 코드에서는 트랜잭션이 커밋되면서 자동으로 flush된다.

---

## 3. 변경 감지는 스냅샷 비교다

### 3.1 읽을 때 사본을 남긴다

Hibernate는 엔티티를 영속성 컨텍스트에 넣을 때(조회 결과로 만들 때, `persist`할 때) 그 시점의 필드 값을 **따로 복사해 둔다.** 이 사본을 **스냅샷(snapshot)** 이라고 부른다. 엔티티 인스턴스와 스냅샷은 별개의 저장 공간이다.

```
영속성 컨텍스트
┌──────────────┬─────────────────────────────┬──────────────────────────────┐
│ 키            │ 엔티티 인스턴스 (현재 값)        │ 스냅샷 (로딩 시점 값)             │
├──────────────┼─────────────────────────────┼──────────────────────────────┤
│ (Member, 1L) │ name=lee, email=kim@...,    │ name=kim, email=kim@...,     │
│              │ age=20                      │ age=20                       │
└──────────────┴─────────────────────────────┴──────────────────────────────┘
```

`member.changeName("lee")`는 엔티티 인스턴스의 `name` 필드만 바꾼다. 스냅샷은 그대로 `kim`이다.

### 3.2 flush 때 비교한다

flush가 시작되면 Hibernate는 영속성 컨텍스트의 영속 엔티티를 하나씩 꺼내 **현재 값과 스냅샷을 필드 단위로 비교**한다. 다른 값이 하나라도 있으면 그 엔티티를 "변경됨(dirty)"으로 표시하고, UPDATE 작업을 7편의 `ActionQueue`에 넣은 뒤 SQL로 보낸다.

flush의 흐름을 순서대로 적으면 다음과 같다.

1. 영속 엔티티마다 현재 값과 스냅샷을 비교한다(변경 감지).
2. 변경된 엔티티의 UPDATE 작업을 `ActionQueue`에 추가한다.
3. `ActionQueue`에 쌓인 INSERT, UPDATE, DELETE를 SQL로 바꿔 데이터베이스에 보낸다.
4. 스냅샷을 현재 값으로 갱신한다. 그래서 같은 변경으로 UPDATE가 두 번 나가지 않는다.

`changeName("kim")`처럼 원래와 같은 값을 다시 넣으면 비교 결과가 같으므로 UPDATE는 나가지 않는다. 변경 감지는 "setter가 호출되었는가"가 아니라 **"값이 달라졌는가"** 를 본다.

> Hibernate는 엔티티 클래스의 바이트코드를 조작해 필드 변경을 직접 추적하는 방식(bytecode enhancement)도 지원한다. 별도 설정이 필요한 기능이고, Spring Boot 기본 설정에서는 이 글의 스냅샷 비교 방식으로 동작한다.

### 3.3 UPDATE에 모든 열이 들어가는 이유

2장의 로그를 다시 보면 이름만 바꿨는데 `age`, `email`, `name`이 모두 SET 절에 들어 있다. Hibernate는 기본적으로 **엔티티의 모든 열을 갱신하는 UPDATE**를 사용한다.

모든 열을 넣으면 엔티티마다 UPDATE 문장 모양이 하나로 고정된다. Hibernate는 애플리케이션 시작 시점에 이 문장을 미리 만들어 재사용할 수 있고, 데이터베이스도 같은 모양의 문장을 반복 실행하므로 실행 계획을 재사용하기 쉽다.

열이 아주 많은 테이블에서 바뀐 열만 갱신하고 싶다면 Hibernate의 `@DynamicUpdate`를 엔티티에 붙일 수 있다. 다만 매번 문장을 새로 만들어야 하므로, 특별한 이유가 없으면 기본 방식을 그대로 쓴다.

### 3.4 변경 감지는 영속 엔티티에만 적용된다

스냅샷은 영속성 컨텍스트에 들어 있으므로, **영속 상태가 아닌 엔티티는 비교 대상이 아니다.** 7편의 준영속 엔티티에서 `changeName`을 호출해도 UPDATE가 나가지 않았던 이유가 이것이다.

```java
@Test
void 준영속_엔티티는_변경_감지가_안_된다() {
    Member saved = memberRepository.save(new Member("kim", "kim@example.com", 20));
    em.flush();
    em.clear();                // saved는 준영속

    saved.changeName("lee");
    em.flush();                // UPDATE 없음
}
```

트랜잭션이 끝난 뒤의 엔티티도 마찬가지로 준영속이다. 컨트롤러에서 엔티티를 받아 값을 바꿨는데 반영되지 않는다면, 그 엔티티가 영속 상태인지부터 확인해야 한다.

---

## 4. flush는 무엇이고 무엇이 아닌가

**flush**는 영속성 컨텍스트의 변경 내용을 SQL로 만들어 **데이터베이스에 보내는 동작**이다. 이름 때문에 오해하기 쉬운 점이 두 가지 있다.

| 오해 | 실제 |
| --- | --- |
| flush하면 커밋된다 | 아니다. SQL만 보내고 트랜잭션은 그대로다. 롤백하면 함께 취소된다 |
| flush하면 영속성 컨텍스트가 비워진다 | 아니다. 엔티티는 그대로 영속 상태로 남는다. 비우는 것은 `clear`다 |

flush는 "메모리에 모아 둔 변경을 DB와 **동기화**한다"는 뜻이다. SQL은 이미 데이터베이스에 도착했지만 아직 커밋되지 않았으므로, 같은 트랜잭션 안에서는 변경된 값이 보이고 다른 트랜잭션에서는 (격리 수준에 따라) 보이지 않는다.

---

## 5. flush가 일어나는 세 시점

JPA 기본 설정에서 flush는 다음 세 경우에 일어난다.

| 시점 | 누가 호출하는가 | 이유 |
| --- | --- | --- |
| 트랜잭션 커밋 직전 | 트랜잭션 매니저 | 커밋 전에 변경 내용을 모두 DB에 보내야 커밋에 포함된다 |
| JPQL 쿼리 실행 직전 | Hibernate | 쿼리 결과에 아직 보내지 않은 변경이 반영되어야 한다 |
| `em.flush()` 직접 호출 | 개발자 | 테스트에서 SQL을 확인하거나, 특정 시점에 DB 반영이 필요할 때 |

Spring Data JPA의 `JpaRepository`에는 `flush()`와 `saveAndFlush()` 메서드도 있다. 둘 다 내부에서 `em.flush()`를 호출한다.

커밋 시점의 flush는 직관적이다. 두 번째인 JPQL 실행 전 flush는 조금 더 설명이 필요하다.

---

## 6. 왜 JPQL 실행 전에 flush하는가

### 6.1 flush하지 않으면 생기는 문제

이름을 바꾼 직후 같은 트랜잭션에서 JPQL로 그 이름을 검색하는 상황을 생각해 보자.

```java
@Test
void JPQL_실행_전에_자동으로_flush된다() {
    Member saved = memberRepository.save(new Member("kim", "kim@example.com", 20));
    em.flush();
    em.clear();

    Member member = em.find(Member.class, saved.getId());
    member.changeName("lee");          // 아직 메모리에서만 바뀜

    System.out.println("=== JPQL 실행 ===");
    List<Member> result = em.createQuery(
            "select m from Member m where m.name = :name", Member.class)
        .setParameter("name", "lee")
        .getResultList();

    assertThat(result).hasSize(1);
}
```

JPQL은 1차 캐시를 보지 않고 SQL로 바뀌어 데이터베이스에서 실행된다. 만약 flush 없이 SELECT만 보낸다면, 데이터베이스에는 아직 이름이 `kim`이므로 결과가 0건이 된다. 같은 트랜잭션 안에서 내가 방금 바꾼 값이 쿼리에 안 보이는, 앞뒤가 맞지 않는 결과다.

그래서 JPA 명세는 기본 flush 모드에서 쿼리 결과에 영속성 컨텍스트의 변경이 반영되도록 정하고 있다. Hibernate는 이를 위해 쿼리를 실행하기 전에 flush한다. 로그를 보면 UPDATE가 SELECT보다 먼저 나간다.

```sql
=== JPQL 실행 ===
update
    member 
set
    age=?,
    email=?,
    name=? 
where
    id=?
select
    m1_0.id,
    m1_0.age,
    m1_0.email,
    m1_0.name 
from
    member m1_0 
where
    m1_0.name=?
```

5편의 `@Query`와 4편의 쿼리 메서드도 결국 JPQL로 실행되므로 똑같이 동작한다.

### 6.2 em.find는 flush하지 않는다

`em.find(Member.class, id)`는 쿼리 실행 전 flush가 필요 없다. 먼저 1차 캐시를 확인하고, 영속 엔티티가 있으면 그 인스턴스(변경된 값이 담긴)를 그대로 돌려주기 때문이다. 메모리의 최신 값을 돌려주므로 DB와 동기화할 이유가 없다.

### 6.3 Hibernate는 관련 있는 쿼리 앞에서만 flush한다

Hibernate는 JPQL마다 무조건 flush하지 않는다. 쿼리가 사용하는 테이블과 `ActionQueue`에 쌓인 변경 작업의 테이블이 **겹칠 때만** flush한다. `member`만 바뀐 상태에서 `team`만 조회하는 JPQL을 실행하면, 결과에 영향이 없으므로 flush를 미룬다.

반면 네이티브 SQL 쿼리는 Hibernate가 어떤 테이블을 읽는지 분석하지 않는다. Hibernate 문서에 따르면 JPA의 `EntityManager` API로 네이티브 쿼리를 실행하면 실행 전에 항상 flush한다.

---

## 7. FlushModeType: AUTO와 COMMIT

flush 시점은 **flush 모드**로 바꿀 수 있다. JPA 명세가 정한 값은 두 가지다.

| 모드 | 동작 |
| --- | --- |
| `FlushModeType.AUTO` (기본값) | 커밋 직전과, 쿼리 결과에 영향을 줄 수 있는 쿼리 실행 직전에 flush |
| `FlushModeType.COMMIT` | 커밋 직전에만 flush. 쿼리 실행 전에는 flush를 보장하지 않는다 |

`EntityManager` 단위로 설정할 수 있다.

```java
em.setFlushMode(FlushModeType.COMMIT);
```

`COMMIT` 모드에서 6.1의 테스트를 실행하면, JPQL 실행 전에 UPDATE가 나가지 않을 수 있으므로 검색 결과가 0건이 될 수 있다. flush 횟수를 줄여 성능을 얻는 대신 쿼리 결과의 일관성을 개발자가 책임지는 모드다. 특별한 이유가 없다면 기본값인 `AUTO`를 그대로 쓴다.

Hibernate에는 JPA 명세 밖의 모드로 `MANUAL`도 있다. 개발자가 `flush()`를 직접 호출할 때만 flush한다. `@Transactional(readOnly = true)`가 Spring에서 이 모드를 활용한다.

---

## 8. 그래서 save는 언제 호출하는가

변경 감지를 알고 나면 "영속 엔티티를 수정할 때는 `save`가 필요 없다"는 결론이 나온다. 그렇다면 수정 후에 `save`를 호출하면 어떻게 될까.

```java
Member member = memberRepository.findById(id).orElseThrow();
member.changeName("lee");
memberRepository.save(member);  // 호출해도 결과는 같다
```

7편에서 본 것처럼 `save`는 ID가 있는 엔티티에 `em.merge`를 호출한다. `member`는 이미 영속 상태이므로 `merge`는 별도 SELECT 없이 그 엔티티를 그대로 돌려준다. UPDATE는 여전히 flush 때 변경 감지로 한 번만 나간다.

| 상황 | `save` 필요 여부 | 이유 |
| --- | --- | --- |
| 새 엔티티 저장 | 필요 | 비영속 엔티티를 영속 상태로 만들어야 INSERT 대상이 된다 |
| 트랜잭션 안에서 조회한 엔티티 수정 | 불필요 | 영속 상태이므로 변경 감지가 처리한다 |
| 트랜잭션 밖에서 받은(준영속) 엔티티 수정 | `merge`가 일어남 | 모든 필드를 덮어쓰므로 주의가 필요하다 |

실무에서는 수정 기능을 "ID로 조회 → 엔티티 메서드로 값 변경 → 트랜잭션 종료" 흐름으로 작성하는 경우가 많다. 준영속 객체를 `merge`하는 방식은 값이 비어 있는 필드까지 `null`로 덮어쓸 수 있어 위험하기 때문이다.

```java
@Service
@Transactional
public class MemberService {

    private final MemberRepository memberRepository;

    public MemberService(MemberRepository memberRepository) {
        this.memberRepository = memberRepository;
    }

    public void rename(Long memberId, String newName) {
        Member member = memberRepository.findById(memberId).orElseThrow();
        member.changeName(newName);
        // 메서드가 끝나면 커밋 → flush → 변경 감지 → UPDATE
    }
}
```

이 방식은 저장소를 "자바 컬렉션처럼" 다루는 것과 비슷하다. `List`에서 꺼낸 객체의 값을 바꿀 때 다시 `list.add`를 호출하지 않는 것처럼, 영속성 컨텍스트에서 꺼낸 엔티티도 값만 바꾸면 된다.

---

## 9. 정리

변경 감지는 영속성 컨텍스트가 엔티티를 보관할 때 남긴 **스냅샷**과 현재 값을 flush 시점에 비교하는 방식으로 동작한다. 값이 달라진 엔티티에 대해서만 UPDATE를 만들고, Hibernate는 기본적으로 모든 열을 갱신하는 고정된 UPDATE 문장을 사용한다. 스냅샷이 영속성 컨텍스트에 있으므로 준영속 엔티티는 변경 감지 대상이 아니다.

flush는 변경을 DB에 보내는 동작일 뿐 커밋이나 `clear`가 아니며, 기본 모드(`AUTO`)에서 커밋 직전, 관련된 JPQL 실행 직전, `em.flush()` 호출 시에 일어난다. JPQL 전에 flush하는 이유는 메모리에서만 바뀐 값이 쿼리 결과에 빠지는 불일치를 막기 위해서다. 그래서 트랜잭션 안에서 조회한 엔티티는 `save` 없이 값만 바꾸면 커밋 시점에 UPDATE가 나간다.

---

참고:
- [Jakarta Persistence Specification - Synchronization to the Database](https://jakarta.ee/specifications/persistence/)
- [Hibernate ORM User Guide - Flushing](https://docs.jboss.org/hibernate/orm/current/userguide/html_single/Hibernate_User_Guide.html#flushing)
- [Spring Data JPA Reference - Persisting Entities](https://docs.spring.io/spring-data/jpa/reference/jpa/entity-persistence.html)
- [Spring Boot Reference - SQL Databases (Spring Data JPA)](https://docs.spring.io/spring-boot/reference/data/sql.html)
