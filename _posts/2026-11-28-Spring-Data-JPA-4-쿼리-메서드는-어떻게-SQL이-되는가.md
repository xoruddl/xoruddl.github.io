---
layout: post
title: "Spring Data JPA (4) - 쿼리 메서드는 어떻게 SQL이 되는가"
date: 2026-11-28 18:25:46 +0900
categories: ["Spring", "Spring Data JPA"]
tags: ["spring-data-jpa", "jpa", "hibernate", "query-method", "parttree", "jpql"]
---

Spring Data JPA에서는 조회를 **메서드 이름만 선언해서** 만들 수 있다. 이것을 **쿼리 메서드(query method)**, 메서드 이름에서 쿼리를 만들어 내는 기능을 **쿼리 파생(query derivation)** 이라고 부른다. 이번 글에서는 `findByName`이라는 이름 하나가 어떤 단계를 거쳐 SQL이 되는지 따라간다.

---

## 1. 개요

이번 글에서 확인할 내용은 다음과 같다.

- 메서드 이름은 **언제**, **누가** 해석하는가
- 이름은 어떤 규칙으로 쪼개지고, 어떤 JPQL과 SQL이 되는가
- 자주 쓰는 키워드와 반환 타입
- 이름을 잘못 쓰면 왜 애플리케이션이 시작조차 되지 않는가
- 쿼리 메서드로 하기 어려운 일

---

## 2. 첫 번째 쿼리 메서드

`MemberRepository`에 메서드 두 개를 선언한다. 구현은 쓰지 않는다.

```java
package com.example.jpa.member;

import java.util.List;
import org.springframework.data.jpa.repository.JpaRepository;

public interface MemberRepository extends JpaRepository<Member, Long> {

    List<Member> findByName(String name);

    List<Member> findByNameAndAgeGreaterThan(String name, Integer age);
}
```

테스트에서 호출해 본다. 3편과 같이 회원 세 명(kim 20살, lee 25살, park 30살)을 넣고 `flush`, `clear`한 뒤 조회한다.

```java
@SpringBootTest
@Transactional
class MemberQueryMethodTest {

    @PersistenceContext
    EntityManager em;

    @Autowired
    MemberRepository memberRepository;

    @BeforeEach
    void setUp() {
        memberRepository.save(new Member("kim", "kim@example.com", 20));
        memberRepository.save(new Member("lee", "lee@example.com", 25));
        memberRepository.save(new Member("park", "park@example.com", 30));
        em.flush();
        em.clear();
    }

    @Test
    void findByNameAndAgeGreaterThan() {
        List<Member> result = memberRepository.findByNameAndAgeGreaterThan("lee", 20);

        assertThat(result).extracting(Member::getName).containsExactly("lee");
    }
}
```

로그에는 다음 SQL이 찍힌다.

```sql
    select
        m1_0.id,
        m1_0.age,
        m1_0.email,
        m1_0.name 
    from
        member m1_0 
    where
        m1_0.name=? 
        and m1_0.age>?
binding parameter (1:VARCHAR) <- [lee]
binding parameter (2:INTEGER) <- [20]
```

메서드 이름의 `Name`은 `name` 열에, `And`는 `and`에, `AgeGreaterThan`은 `age > ?`에 대응한다. 메서드 파라미터는 선언 순서대로 `?`에 바인딩되었다. 이제 이 번역이 어떻게 일어나는지 보자.

---

## 3. 메서드 이름은 애플리케이션 시작 시점에 해석된다

중요한 사실부터 말하면, 메서드 이름 해석은 **메서드를 호출할 때가 아니라 애플리케이션이 시작될 때** 일어난다. 1편에서 Spring Data JPA가 시작 시점에 저장소 인터페이스의 프록시를 만든다고 했는데, 그 과정에서 함께 처리된다.

```
애플리케이션 시작
  └─ MemberRepository 프록시 생성
       └─ 인터페이스에 선언된 메서드마다 "쿼리 객체"를 준비
            ① @Query가 붙어 있나?               → 있으면 그 쿼리 사용 (5편)
            ② 이름이 맞는 Named Query가 있나?  → 있으면 그 쿼리 사용
            ③ 둘 다 없으면 메서드 이름에서 쿼리 파생
                 메서드 이름 → PartTree → JPQL

메서드 호출 시점
  └─ 준비된 JPQL에 파라미터를 바인딩해 실행 → Hibernate가 SQL로 번역 → JDBC 실행
```

`findByName`에는 `@Query`도 Named Query도 없으므로 ③으로 간다. Named Query는 엔티티에 `@NamedQuery`로 이름 붙인 쿼리를 미리 정의해 두는 방식인데, 요즘은 거의 쓰지 않고 5편의 `@Query`를 주로 쓴다.

여기서 등장하는 계층을 1편의 구조도에 맞춰 보면 다음과 같다.

| 단계 | 담당 | 결과물 |
| --- | --- | --- |
| 메서드 이름 분석 | Spring Data Commons의 `PartTree` | 조건 목록(속성, 비교 방식) |
| 쿼리 생성 | Spring Data JPA | JPQL |
| SQL 번역과 실행 | Hibernate | 데이터베이스 방언에 맞는 SQL |

Spring Data JPA 4.0부터는 파생 쿼리를 **JPQL 문자열**로 만든다. 그 전 버전은 JPA의 Criteria API로 쿼리 객체를 조립했는데, Spring Data 팀은 문자열 JPQL이 Hibernate에서 더 잘 캐시되고 실행 성능도 좋아서 방식을 바꿨다고 릴리스 노트에서 설명한다. 어느 방식이든 결과 SQL은 크게 다르지 않다.

---

## 4. PartTree: 메서드 이름을 쪼개는 규칙

`PartTree`는 메서드 이름을 **주어(subject)** 와 **조건(predicate)** 두 부분으로 나눈다. 경계는 첫 번째 `By`다.

```
find  Distinct  Top3  By  NameAndAgeGreaterThan  OrderByAgeDesc
└──── 주어(subject) ───┘   └───────── 조건(predicate) ─────────┘
```

주어 부분은 "무엇을 할 것인가"를 정한다.

| 주어 접두어 | 의미 |
| --- | --- |
| `find…By`, `read…By`, `get…By`, `query…By`, `search…By`, `stream…By` | 조회 |
| `count…By` | 개수 조회 |
| `exists…By` | 존재 여부 조회 |
| `delete…By`, `remove…By` | 조회 후 삭제 |
| `…First<n>…`, `…Top<n>…` | 결과를 앞에서 n개로 제한 |
| `…Distinct…` | 중복 제거 |

`find`와 `By` 사이에 들어가는 다른 단어는 무시된다. `findMembersByName`과 `findByName`은 같은 쿼리가 된다.

조건 부분은 `And`, `Or`로 나뉘고, 각 조각은 다시 **속성 이름**과 **비교 키워드**로 나뉜다.

```
NameAndAgeGreaterThan
  ├─ Name            → 속성 name,  비교 방식: 같음 (기본값)
  └─ AgeGreaterThan  → 속성 age,   비교 방식: GreaterThan (>)
```

여기서 속성 이름은 **테이블 열 이름이 아니라 엔티티의 필드(속성) 이름**이다. `PartTree`는 `Name`의 첫 글자를 소문자로 바꾼 `name`이 `Member`에 있는지 확인한다. 데이터베이스 열 이름이 `member_name`이었더라도 메서드 이름에는 엔티티 필드 이름을 쓴다.

이렇게 분석한 결과로 Spring Data JPA가 만드는 JPQL은 개념적으로 다음과 같다. 실제 내부 별칭이나 파라미터 표기는 조금 다를 수 있다.

```sql
select m from Member m where m.name = ?1 and m.age > ?2
```

이 JPQL을 Hibernate가 매핑 정보로 번역한 결과가 2장의 SQL이다. `Member`는 `member` 테이블로, `m.name`은 `m1_0.name` 열로 바뀌었다.

---

## 5. 자주 쓰는 키워드

Spring Data JPA 레퍼런스의 키워드 표에서 자주 쓰는 것만 추렸다. `Member` 기준 예제와 함께 Hibernate가 만드는 SQL 조건을 적었다.

| 키워드 | 메서드 예 | SQL 조건 |
| --- | --- | --- |
| (없음), `Is`, `Equals` | `findByName(String name)` | `name = ?` |
| `And` / `Or` | `findByNameOrEmail(...)` | `name = ? or email = ?` |
| `Not` | `findByNameNot(String name)` | `name <> ?` |
| `LessThan` / `LessThanEqual` | `findByAgeLessThan(Integer age)` | `age < ?` / `age <= ?` |
| `GreaterThan` / `GreaterThanEqual` | `findByAgeGreaterThanEqual(Integer age)` | `age >= ?` |
| `Between` | `findByAgeBetween(Integer from, Integer to)` | `age between ? and ?` |
| `IsNull` / `IsNotNull` | `findByAgeIsNull()` | `age is null` |
| `In` / `NotIn` | `findByNameIn(Collection<String> names)` | `name in (?, ?, ...)` |
| `Like` | `findByNameLike(String pattern)` | `name like ?` (`%`는 직접 넣음) |
| `StartingWith` / `EndingWith` / `Containing` | `findByEmailEndingWith(String suffix)` | `email like ?` (`%`를 자동으로 붙임) |
| `IgnoreCase` | `findByNameIgnoreCase(String name)` | `upper(name) = upper(?)` |
| `OrderBy…Asc/Desc` | `findByAgeGreaterThanOrderByAgeDesc(Integer age)` | `... order by age desc` |

몇 가지는 동작을 알아 둘 필요가 있다.

### 5.1 Like 계열은 바인딩 값을 가공한다

`Like`는 넘긴 문자열을 그대로 쓰므로 `findByNameLike("ki%")`처럼 `%`를 직접 넣어야 한다. 반면 `StartingWith`, `EndingWith`, `Containing`은 Spring Data가 값에 `%`를 붙여 바인딩한다.

```java
List<Member> result = memberRepository.findByEmailEndingWith("@example.com");
```

```sql
    where
        m1_0.email like ? escape '\'
binding parameter (1:VARCHAR) <- [%@example.com]
```

바인딩 값 앞에 `%`가 붙었다. `escape '\'`는 사용자가 넘긴 값 안에 `%`나 `_`가 들어 있을 때 와일드카드가 아니라 글자 그대로 검색되도록 Spring Data가 이스케이프 처리를 해 두었다는 뜻이다.

### 5.2 null을 넘기면 = 대신 is null이 된다

`findByName(null)`을 호출하면 `name = null`이 아니라 `name is null` 조건이 만들어진다. SQL에서 `= null`은 항상 참이 아니어서 아무것도 찾지 못하기 때문에, Spring Data가 바꿔 준다. 반대로 "값이 null이면 조건을 빼고 싶다"는 동작은 쿼리 메서드로 표현할 수 없다. 10장에서 다시 본다.

---

## 6. 반환 타입에 따라 실행 방식이 달라진다

같은 조건이라도 반환 타입을 무엇으로 선언하느냐에 따라 Spring Data JPA가 쿼리를 실행하는 방식이 달라진다.

```java
public interface MemberRepository extends JpaRepository<Member, Long> {

    List<Member> findByName(String name);              // 0건 이상

    Optional<Member> findByEmail(String email);        // 0건 또는 1건

    long countByAgeGreaterThan(Integer age);           // 개수

    boolean existsByEmail(String email);               // 존재 여부

    List<Member> findTop2ByOrderByAgeDesc();           // 앞에서 2건
}
```

| 반환 타입 | 결과가 없을 때 | 결과가 2건 이상일 때 |
| --- | --- | --- |
| `List<Member>` | 빈 리스트 | 모두 담아 반환 |
| `Optional<Member>` | `Optional.empty()` | `IncorrectResultSizeDataAccessException` |
| `Member` | `null` | `IncorrectResultSizeDataAccessException` |
| `long` (`count…By`) | `0` | - |
| `boolean` (`exists…By`) | `false` | - |

단건 반환 타입을 선언했는데 2건 이상이 조회되면 예외가 난다. "이메일은 회원마다 하나"처럼 **데이터가 정말 하나뿐이라고 보장되는 조건**에만 단건 타입을 쓴다. 단건은 `null`을 다루기 쉬운 `Optional`로 받는 편이 3편의 `findById`와도 일관된다.

`count`와 `exists`는 회원 엔티티를 가져오지 않고 필요한 값만 조회한다. `countByAgeGreaterThan(20)`은 다음과 같은 개수 쿼리가 된다.

```sql
    select
        count(m1_0.id) 
    from
        member m1_0 
    where
        m1_0.age>?
```

`existsByEmail`은 전체 행을 세지 않고, 조건에 맞는 행을 1건만 찾으면 멈추도록 결과 개수를 제한해서 실행한다. 존재 여부만 궁금할 때 `count…By`로 개수를 센 뒤 `> 0`을 비교하는 것보다 `exists…By`가 낫다.

`Top2`, `First2`처럼 결과 개수를 제한하면 SQL에 개수 제한 구문이 붙는다. H2에서는 다음처럼 `fetch first ? rows only`로 표현된다. MySQL 같은 다른 데이터베이스에서는 Hibernate 방언에 따라 `limit ?`처럼 다른 문법이 된다.

```sql
    select
        m1_0.id,
        m1_0.age,
        m1_0.email,
        m1_0.name 
    from
        member m1_0 
    order by
        m1_0.age desc 
    fetch
        first ? rows only
```

---

## 7. 이름이 틀리면 애플리케이션이 시작되지 않는다

3장에서 메서드 이름은 시작 시점에 해석된다고 했다. 이 설계의 가장 큰 장점이 여기서 드러난다. 오타를 낸 메서드를 하나 추가해 보자.

```java
List<Member> findByNam(String name);   // name을 nam으로 잘못 씀
```

테스트를 실행하면 테스트 메서드가 하나도 실행되지 않고, 스프링 컨테이너가 뜨는 단계에서 실패한다. 오류 원인을 따라 내려가면 다음 메시지가 보인다.

```
org.springframework.data.mapping.PropertyReferenceException: No property 'nam' found for type 'Member'
```

`PartTree`가 `Nam`을 `nam` 속성으로 해석했는데 `Member`에 그런 필드가 없어서 실패한 것이다. 메시지에 비슷한 이름의 속성을 함께 제안해 주기도 한다.

이 실패가 **호출 시점이 아니라 시작 시점**에 난다는 것이 중요하다. 문자열로 SQL을 쓰는 방식은 그 쿼리를 실제로 실행해 봐야 오타를 발견한다. 쿼리 메서드는 애플리케이션을 띄우는 것만으로 모든 메서드 이름이 검증된다. 엔티티의 필드 이름을 바꿨는데 쿼리 메서드 이름을 고치지 않았다면, 배포 전에 테스트를 한 번만 돌려도 바로 드러난다.

비교 키워드를 잘못 붙였을 때도 마찬가지다. 예를 들어 `findByAgeGreaterThen`처럼 `Than`을 `Then`으로 쓰면, `PartTree`는 `GreaterThen`을 비교 키워드로 인식하지 못하고 속성 경로의 일부로 해석하려 하다가, 그런 속성이 없으므로 역시 `PropertyReferenceException`으로 실패한다.

---

## 8. 연관된 엔티티의 속성으로도 찾을 수 있다

속성 이름은 점(`.`)으로 이어지는 경로가 될 수도 있다. `Member`에 `Team`을 연결하면 다음과 같은 메서드도 쓸 수 있다.

```java
List<Member> findByTeamName(String teamName);   // member.team.name
```

`PartTree`는 `TeamName`을 보고 먼저 `teamName` 속성을 찾고, 없으면 `team` 속성 안의 `name`으로 해석한다. 생성되는 SQL에는 `member`와 `team`의 조인이 들어간다. 이름이 애매하면 `findByTeam_Name`처럼 밑줄로 경계를 명시할 수 있다. 

---

## 9. delete…By는 조회한 뒤 한 건씩 지운다

쿼리 메서드로 삭제도 할 수 있다.

```java
long deleteByAgeLessThan(Integer age);   // 삭제한 건수를 반환
```

이름만 보면 `delete from member where age < ?` 한 문장이 나갈 것 같지만, 실제로는 3편의 `deleteById`와 같은 방식으로 동작한다. 조건에 맞는 회원을 먼저 SELECT로 가져오고, 가져온 엔티티마다 `em.remove`를 호출한다. 그래서 flush 시점에 DELETE 문이 **삭제 대상 건수만큼** 나간다.

엔티티를 하나씩 지우는 이유는 JPA가 삭제할 때 해야 하는 일이 있기 때문이다. 영속성 컨텍스트에서 엔티티를 제거하고, `cascade` 같은 연관 처리를 실행하려면 엔티티 객체가 필요하다.

삭제 쿼리 메서드는 트랜잭션 안에서 호출해야 한다. 3편에서 본 것처럼 인터페이스에 직접 선언한 쿼리 메서드에는 기본 트랜잭션 설정이 붙지 않으므로, 호출하는 서비스 메서드나 테스트에 `@Transactional`이 있어야 한다.

---

## 10. 쿼리 메서드의 한계

쿼리 메서드는 편하지만 모든 쿼리를 이름으로 표현할 수는 없다.

- **이름이 길어진다.** 조건이 세 개를 넘어가면 `findByNameAndAgeGreaterThanAndEmailEndingWithOrderByAgeDesc`처럼 읽기 어려운 이름이 된다.
- **동적 조건을 표현할 수 없다.** 검색 화면에서 "이름을 입력했을 때만 이름 조건을 넣는다" 같은 쿼리는 메서드 이름이 고정되어 있어 만들 수 없다. 5.2에서 본 것처럼 `null`을 넘기면 조건이 빠지는 것이 아니라 `is null`이 된다.
- **복잡한 쿼리는 표현할 수 없다.** 조인 방식 지정, `group by`, 서브쿼리, 특정 열만 조회하는 경우 등은 이름 규칙에 없다.

| 상황 | 권장 방법 |
| --- | --- |
| 조건이 1~2개인 단순 조회 | 쿼리 메서드 |
| 조건이 많거나 조인·집계가 필요한 조회 | `@Query`와 JPQL |
| 필요한 열만 조회 | DTO·Projection |
| 실행할 때마다 조건이 달라지는 검색 | Specification이나 Querydsl 같은 별도 도구 |

이름으로 표현하기 어려운 순간이 오면 억지로 이름을 늘리지 말고 `@Query`로 넘어가는 편이 낫다.

---

## 11. 정리

쿼리 메서드는 애플리케이션 시작 시점에 해석된다. Spring Data JPA는 저장소 프록시를 만들면서 메서드마다 `@Query`, Named Query 순으로 찾고, 둘 다 없으면 메서드 이름을 `PartTree`로 분석해 JPQL을 만든다. 메서드를 호출하면 이 JPQL에 파라미터가 바인딩되고, Hibernate가 매핑 정보를 바탕으로 데이터베이스에 맞는 SQL로 번역해 실행한다.

`PartTree`는 첫 `By`를 기준으로 주어와 조건을 나누고, 조건은 `And`, `Or`와 비교 키워드로 쪼갠다. 이름에 쓰는 것은 열 이름이 아니라 엔티티 속성 이름이며, 반환 타입에 따라 목록, 단건, 개수, 존재 여부로 실행 방식이 달라진다. 이름이 틀리면 `PropertyReferenceException`으로 시작 단계에서 실패하므로 오타가 배포 전에 드러난다.

다만 동적 조건이나 복잡한 쿼리는 이름 규칙으로 표현할 수 없고, `delete…By`처럼 이름에서 기대한 것과 다른 SQL이 나가는 경우도 있다. 생성된 SQL을 로그로 확인하는 습관이 여기서도 필요하다.

다음 글에서는 메서드 이름 대신 `@Query`로 JPQL을 직접 작성하고, JPQL이 SQL과 무엇이 다른지 살펴본다.

---

참고:
- [Spring Data JPA Reference - JPA Query Methods](https://docs.spring.io/spring-data/jpa/reference/jpa/query-methods.html)
- [Spring Data JPA Reference - Defining Query Methods](https://docs.spring.io/spring-data/jpa/reference/repositories/query-methods-details.html)
- [Spring Data 2025.1 Release Notes](https://github.com/spring-projects/spring-data-commons/wiki/Spring-Data-2025.1-Release-Notes)
- [Hibernate ORM User Guide - Hibernate Query Language](https://docs.jboss.org/hibernate/orm/current/userguide/html_single/Hibernate_User_Guide.html#query-language)
- [Jakarta Persistence Specification](https://jakarta.ee/specifications/persistence/)
