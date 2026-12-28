---
layout: post
title: "Spring Data JPA (16) - fetch join과 @EntityGraph로 N+1 해결하기"
date: 2026-12-28 18:25:59 +0900
categories: ["Spring", "Spring Data JPA"]
tags: ["spring-data-jpa", "jpa", "hibernate", "fetch-join", "entitygraph", "n+1", "jpql"]
---

지난 글에서 N+1 문제가 왜 생기는지 살펴봤다. 핵심은 "JPQL은 작성된 문장 그대로 SQL이 되고, 연관 엔티티는 그 뒤에 따로 채워진다"는 것이었다. 그렇다면 해결 방향도 분명하다. **JPQL 문장 자체에 "연관 엔티티도 같이 가져오라"고 적으면 된다.**

이번 글에서는 그 방법인 **fetch join**과, 같은 일을 애노테이션으로 하는 Spring Data JPA의 **`@EntityGraph`** 를 정리한다. 그리고 컬렉션을 fetch join할 때 생기는 중복, 페이징, 다중 컬렉션 문제까지 원리와 함께 살펴본다.

---

## 1. 개요

**fetch join**은 JPQL에서 `join fetch`라고 적어, 조인한 연관 엔티티를 **조회 결과에 함께 채워 넣으라**고 지시하는 문법이다. SQL에 따로 있는 기능이 아니라 JPQL 전용 기능이며, Hibernate는 이를 일반 SQL 조인과 SELECT 절 확장으로 번역한다.

15편의 예제 데이터(kim, lee는 teamA, park은 teamB)를 그대로 사용한다. 테스트마다 `em.flush()`, `em.clear()`로 영속성 컨텍스트를 비운 상태에서 시작한다.

---

## 2. fetch join으로 회원과 팀을 한 번에 조회하기

`MemberRepository`에 fetch join을 사용하는 메서드를 추가한다.

```java
public interface MemberRepository extends JpaRepository<Member, Long> {

    @Query("select m from Member m join fetch m.team")
    List<Member> findAllWithTeam();
}
```

15편과 같은 반복문으로 팀 이름을 출력해 본다.

```java
@Test
void fetchJoin() {
    List<Member> members = memberRepository.findAllWithTeam();

    for (Member member : members) {
        System.out.println(member.getName() + " - " + member.getTeam().getName());
    }
}
```

SQL은 한 번만 나간다.

```sql
select
    m1_0.id,
    m1_0.age,
    m1_0.email,
    m1_0.name,
    m1_0.status,
    t1_0.id,
    t1_0.name
from
    member m1_0
join
    team t1_0
        on t1_0.id=m1_0.team_id
```

SELECT 절에 `t1_0.id`, `t1_0.name`이 추가된 것이 핵심이다. Hibernate는 한 행에서 회원 열로 `Member`를, 팀 열로 `Team`을 만든다. 그리고 `Member.team` 필드에 **프록시가 아닌 실제 `Team` 엔티티**를 넣는다. 반복문에서 `getTeam().getName()`을 호출해도 이미 채워진 객체이므로 추가 SQL이 없다.

```java
Member member = members.get(0);
System.out.println(member.getTeam().getClass());
// class com.example.jpa.team.Team  ← 프록시 클래스가 아니다
```

`@ManyToOne(fetch = LAZY)` 설정은 그대로다. fetch join은 **이 쿼리에 한해서** 로딩 전략보다 우선한다. 평소에는 LAZY로 두고, 연관 엔티티가 필요한 조회에서만 fetch join을 쓰는 것이 실무에서 많이 쓰는 기본 전략이다.

---

## 3. 일반 join과 무엇이 다른가

그렇다면 `join fetch` 대신 그냥 `join`을 쓰면 어떨까? 직접 비교해 본다.

```java
@Query("select m from Member m join m.team t")
List<Member> findAllJoinTeam();
```

```sql
select
    m1_0.id,
    m1_0.age,
    m1_0.email,
    m1_0.name,
    m1_0.status,
    m1_0.team_id
from
    member m1_0
join
    team t1_0
        on t1_0.id=m1_0.team_id
```

SQL에 조인은 들어갔지만 SELECT 절에는 **회원 열만** 있다. JPQL이 `select m`이라고 회원만 달라고 했기 때문이다. 조인은 이루어졌지만 팀 데이터는 결과로 가져오지 않았으므로, `member.getTeam()`에는 여전히 프록시가 들어 있다. 반복문을 돌리면 15편과 똑같이 팀 조회 SQL이 추가로 나간다.

| 구분 | 일반 join | fetch join |
| --- | --- | --- |
| JPQL | `join m.team t` | `join fetch m.team` |
| SQL의 조인 | 있음 | 있음 |
| SELECT 절 | 회원 열만 | 회원 열 + 팀 열 |
| `member.getTeam()` | 프록시(초기화 안 됨) | 실제 `Team` 엔티티 |
| 주 용도 | 조건 걸기(`where t.name = 'teamA'`) | 연관 엔티티를 함께 로딩 |

일반 join은 "팀 이름이 teamA인 회원만 조회"처럼 **필터링 조건**에 쓰고, fetch join은 **함께 로딩**하는 데 쓴다고 구분하면 된다.

---

## 4. @EntityGraph: JPQL 없이 fetch join 하기

`findAll()`이나 쿼리 메서드처럼 JPQL을 직접 쓰지 않는 메서드에도 연관 엔티티를 함께 가져오고 싶을 때가 있다. 이때 Spring Data JPA의 `@EntityGraph`를 쓴다.

```java
public interface MemberRepository extends JpaRepository<Member, Long> {

    @Override
    @EntityGraph(attributePaths = "team")
    List<Member> findAll();

    @EntityGraph(attributePaths = "team")
    List<Member> findByAgeGreaterThanEqual(int age);
}
```

`attributePaths`에 함께 가져올 필드 이름을 적는다. `findByAgeGreaterThanEqual(20)`을 호출하면 다음 SQL이 나간다.

```sql
select
    m1_0.id,
    m1_0.age,
    m1_0.email,
    m1_0.name,
    m1_0.status,
    t1_0.id,
    t1_0.name
from
    member m1_0
left join
    team t1_0
        on t1_0.id=m1_0.team_id
where
    m1_0.age>=?
```

내부 동작은 이렇다. **엔티티 그래프(entity graph)** 는 JPA 표준 기능으로, "이 조회에서는 이 연관관계까지 로딩하라"는 정보를 쿼리에 힌트로 붙이는 방식이다. Spring Data JPA는 `@EntityGraph`를 보고 JPA의 엔티티 그래프 객체를 만들어 쿼리 힌트로 전달하고, Hibernate는 그 힌트를 보고 fetch join을 추가한다.

fetch join과 다른 점은 **`left join`(외부 조인)** 이라는 것이다. 팀이 없는 회원도 결과에서 빠지지 않는다. 반대로 `join fetch`는 내부 조인이라 팀이 없는 회원은 결과에서 사라진다. 팀이 없는 회원도 포함하려면 JPQL에서 `left join fetch`로 적는다.

| 방식 | 기본 조인 | 장점 |
| --- | --- | --- |
| `join fetch` (JPQL) | 내부 조인 | 쿼리를 직접 제어, 복잡한 조건 가능 |
| `@EntityGraph` | 외부 조인 | 쿼리 메서드·`findAll`에 애노테이션만 추가 |

`@Query`와 `@EntityGraph`를 함께 붙이는 것도 가능하다. 간단한 조회는 `@EntityGraph`, 조건이 복잡하면 `@Query` + `join fetch`로 나눠 쓰면 된다.

---

## 5. 컬렉션 fetch join과 행 중복

이번에는 반대 방향, 팀과 소속 회원 컬렉션을 함께 가져온다.

```java
public interface TeamRepository extends JpaRepository<Team, Long> {

    @Query("select t from Team t join fetch t.members")
    List<Team> findAllWithMembers();
}
```

```sql
select
    t1_0.id,
    m1_0.team_id,
    m1_0.id,
    m1_0.age,
    m1_0.email,
    m1_0.name,
    m1_0.status,
    t1_0.name
from
    team t1_0
join
    member m1_0
        on t1_0.id=m1_0.team_id
```

DB가 돌려주는 결과 행을 그려 보면 문제가 보인다.

| team.id | team.name | member.name |
| --- | --- | --- |
| 1 | teamA | kim |
| 1 | teamA | lee |
| 2 | teamB | park |

일대다 조인을 하면 "일" 쪽(팀) 행이 "다" 쪽(회원) 수만큼 **늘어난다**. teamA는 회원이 2명이라 2행이 된다. SQL 결과는 3행이지만, 우리가 원한 팀은 2개다.

Hibernate 5까지는 이 행 수만큼 `Team` 참조가 그대로 리스트에 담겼다. 같은 teamA 객체가 두 번 들어 있는 리스트가 돌아와서, JPQL에 `distinct`를 붙여 중복을 걸러야 했다.

**Hibernate 6부터는 엔티티 하나를 조회하는 쿼리의 결과에서 같은 엔티티 중복을 자동으로 제거한다.** Spring Boot 4가 사용하는 Hibernate에서도 마찬가지로, `findAllWithMembers()`의 결과 리스트 크기는 2다.

```java
List<Team> teams = teamRepository.findAllWithMembers();
System.out.println(teams.size());                       // 2
System.out.println(teams.get(0).getMembers().size());   // 2 (추가 SQL 없음)
```

여전히 `select distinct t from Team t join fetch t.members`라고 써도 된다. 다만 Hibernate 6부터 `distinct`는 SQL에도 그대로 전달되므로, DB가 행 전체를 비교하는 작업이 추가된다는 점을 알아 두면 된다. **SQL 결과 행이 늘어난다는 사실 자체는 변하지 않는다**는 점이 중요하다. 이것이 다음 장의 페이징 문제로 이어진다.

---

## 6. 컬렉션 fetch join + 페이징은 메모리에서 일어난다

6편에서 본 `Pageable`을 컬렉션 fetch join에 붙여 본다. count 쿼리는 fetch join이 필요 없으므로 따로 지정한다.

```java
@Query(value = "select t from Team t join fetch t.members",
       countQuery = "select count(t) from Team t")
Page<Team> findAllWithMembers(Pageable pageable);
```

```java
Page<Team> page = teamRepository.findAllWithMembers(PageRequest.of(0, 1));
```

결과는 기대대로 팀 1개가 들어 있지만, 로그를 보면 이상한 점이 있다.

```text
WARN  ... HHH90003004: firstResult/maxResults specified with collection fetch; applying in memory
```

```sql
select
    t1_0.id,
    m1_0.team_id,
    m1_0.id,
    m1_0.age,
    m1_0.email,
    m1_0.name,
    m1_0.status,
    t1_0.name
from
    team t1_0
join
    member m1_0
        on t1_0.id=m1_0.team_id
```

SQL에 `limit`(또는 `offset ... fetch first ...`) 같은 페이징 구문이 **없다**. 이유는 5장의 표에 있다. SQL에서 "첫 1행"을 자르면 teamA의 kim 행만 오고 lee가 빠진다. 팀 단위로 1개를 원했는데 행 단위로 자르면 컬렉션이 잘린 채 만들어진다.

그래서 Hibernate는 SQL에서는 **전체 행을 모두 가져오고**, 엔티티를 만든 뒤 **메모리에서** 팀 단위로 잘라 낸다. 팀이 10만 개라면 페이지 하나를 보여 주려고 10만 개 팀과 모든 회원을 메모리에 올린다. 데이터가 커지면 메모리 부족으로 이어질 수 있는 위험한 동작이다.

> 경고를 놓치지 않으려면 Hibernate 설정 `hibernate.query.fail_on_pagination_over_collection_fetch`를 `true`로 두면 된다. 경고 대신 예외가 발생해 개발 단계에서 바로 발견할 수 있다.

반대로 `@ManyToOne` 쪽(`Member` → `Team`)의 fetch join은 행이 늘어나지 않으므로 페이징을 붙여도 SQL에서 정상적으로 페이징된다. **문제는 컬렉션 fetch join에만 있다.**

---

## 7. 컬렉션 두 개는 동시에 fetch join할 수 없다

팀 → 회원 → 회원의 게시글까지 한 번에 가져오고 싶어서 컬렉션 두 개를 fetch join하면 어떻게 될까?

```java
@Query("select t from Team t join fetch t.members m join fetch m.posts")
List<Team> findAllWithMembersAndPosts();
```

이 쿼리는 Hibernate의 `MultipleBagFetchException`으로 실패한다(쿼리를 만들거나 실행하는 시점에 예외가 발생하며, 스프링 예외로 감싸져 보일 수 있다).

```text
org.hibernate.loader.MultipleBagFetchException:
cannot simultaneously fetch multiple bags: [...Team.members, ...Member.posts]
```

**bag**은 Hibernate 용어로 "순서도 없고 중복도 허용하는 컬렉션"이다. 순서 컬럼(`@OrderColumn`) 없이 매핑한 `List`가 bag으로 취급된다. 컬렉션 두 개를 조인하면 행이 곱으로 늘어나는데(회원 수 × 게시글 수), bag은 중복을 허용하므로 Hibernate가 어떤 행이 "진짜 중복"이고 어떤 행이 "조인 때문에 생긴 중복"인지 구분할 수 없다. 그래서 아예 막는다.

`List`를 `Set`으로 바꾸면 예외는 사라지지만, 행이 곱으로 늘어나는 카테시안 곱 문제는 그대로 남는다. 근본적인 해결은 아니다.

---

## 8. 컬렉션은 배치 페치로 해결한다

6장과 7장의 문제를 함께 해결하는 실무 방법은 이렇다.

1. `@ManyToOne`, `@OneToOne`처럼 행이 늘어나지 않는 연관관계는 fetch join한다.
2. 컬렉션은 fetch join하지 않고, 15편에서 본 `default_batch_fetch_size`로 IN 조회를 한다.

```yaml
spring:
  jpa:
    properties:
      hibernate:
        default_batch_fetch_size: 100
```

이제 페이징은 컬렉션 없이 팀만 대상으로 한다.

```java
Page<Team> page = teamRepository.findAll(PageRequest.of(0, 2));

for (Team team : page.getContent()) {
    for (Member member : team.getMembers()) {
        System.out.println(team.getName() + " - " + member.getName());
    }
}
```

```sql
-- (1) 팀만 페이징: SQL에서 정상적으로 잘린다
select
    t1_0.id,
    t1_0.name
from
    team t1_0
offset
    ? rows
fetch
    first ? rows only

-- (2) count 쿼리
select
    count(t1_0.id)
from
    team t1_0

-- (3) 첫 컬렉션 초기화 시점에 페이지 안 팀들의 회원을 한 번에 조회
select
    m1_0.team_id,
    m1_0.id,
    m1_0.age,
    m1_0.email,
    m1_0.name,
    m1_0.status
from
    member m1_0
where
    m1_0.team_id in (?, ?)
```

페이징 구문의 모양(`limit ?` 또는 `offset ? rows fetch first ? rows only`)은 DB 방언에 따라 다르다. 중요한 것은 (1)에서 SQL 수준의 페이징이 되고, (3)에서 컬렉션이 IN 조회 한 번으로 채워진다는 점이다. 쿼리 수는 1 + 1 + 1로 고정되고, 메모리에는 페이지에 필요한 데이터만 올라온다. 7장처럼 컬렉션이 여러 개여도 각각 IN 조회로 채워지므로 `MultipleBagFetchException`도 생기지 않는다.

| 상황 | 권장 방법 |
| --- | --- |
| `@ManyToOne`/`@OneToOne` 함께 조회 | fetch join 또는 `@EntityGraph` |
| 컬렉션 함께 조회, 페이징 없음 | 컬렉션 fetch join 1개까지 가능 |
| 컬렉션 + 페이징 | 컬렉션은 fetch join 하지 않고 배치 페치 |
| 컬렉션 여러 개 | 배치 페치 |

---

## 9. 정리

fetch join은 JPQL에 `join fetch`를 적어 연관 엔티티의 열까지 SELECT 절에 포함시키고, 결과로 프록시가 아닌 실제 엔티티를 채워 넣는 기능이다. 일반 join은 조인만 할 뿐 연관 엔티티를 채우지 않으므로 N+1이 그대로 남는다. JPQL을 쓰지 않는 메서드에는 `@EntityGraph(attributePaths = ...)`로 같은 효과를 낼 수 있으며, 이때는 외부 조인이 사용된다.

컬렉션 fetch join은 SQL 결과 행을 늘린다. Hibernate 6부터는 엔티티 중복을 자동으로 걸러 주지만, 행이 늘어나는 사실은 그대로라서 페이징을 붙이면 전체 데이터를 메모리에 올려 자르는 위험한 동작이 된다. 컬렉션 두 개를 동시에 fetch join하면 `MultipleBagFetchException`이 발생한다. 그래서 ToOne 관계는 fetch join, 컬렉션은 배치 페치라는 조합이 실무의 기본 전략이 된다.

---

참고:
- [Hibernate ORM User Guide - Fetching](https://docs.jboss.org/hibernate/orm/current/userguide/html_single/Hibernate_User_Guide.html#fetching)
- [Hibernate ORM 6.0 Migration Guide](https://docs.jboss.org/hibernate/orm/6.0/migration-guide/migration-guide.html)
- [Spring Data JPA Reference - Query Methods (Using @EntityGraph)](https://docs.spring.io/spring-data/jpa/reference/jpa/query-methods.html)
- [Jakarta Persistence Specification](https://jakarta.ee/specifications/persistence/)
