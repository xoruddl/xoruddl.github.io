---
layout: post
title: "Spring Data JPA (5) - @Query와 JPQL로 직접 쿼리 작성하기"
date: 2026-11-28 18:25:47 +0900
categories: ["Spring", "Spring Data JPA"]
tags: ["spring-data-jpa", "jpa", "hibernate", "jpql", "query", "native-query"]
---

4편에서 본 쿼리 메서드는 조건이 단순할 때 편하지만, 조건이 많아지면 이름이 길어지고 집계나 조인은 이름으로 표현할 수 없었다. 이럴 때는 쿼리를 직접 작성한다.

Spring Data JPA에서는 저장소 메서드에 `@Query`를 붙여 쿼리를 적는다. 이때 적는 언어는 SQL이 아니라 **JPQL**이다. 이번 글에서는 `@Query` 사용법과 함께, JPQL이 SQL과 무엇이 다르고 Hibernate가 이것을 어떻게 SQL로 바꾸는지 살펴본다.

---

## 1. 개요

이번 글에서 확인할 내용은 다음과 같다.

- `@Query`로 JPQL을 작성하는 방법
- JPQL과 SQL의 차이: 테이블이 아니라 엔티티를 대상으로 한다
- 파라미터를 안전하게 바인딩하는 방법
- `@Query`의 JPQL은 언제 검증되는가
- JPQL이 실행될 때 영속성 컨텍스트와 어떻게 맞물리는가
- 네이티브 SQL이 필요할 때

예제는 4편과 같이 회원 세 명(kim 20살, lee 25살, park 30살)을 저장하고 `em.flush()`, `em.clear()`한 상태에서 시작한다.

---

## 2. 첫 번째 @Query

`MemberRepository`에 `@Query`를 붙인 메서드를 추가한다.

```java
package com.example.jpa.member;

import java.util.List;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;

public interface MemberRepository extends JpaRepository<Member, Long> {

    @Query("select m from Member m where m.name = :name and m.age > :age")
    List<Member> findMembers(@Param("name") String name, @Param("age") Integer age);
}
```

`@Query`가 붙으면 Spring Data JPA는 메서드 이름을 해석하지 않는다. `@Query`를 가장 먼저 확인하고, 있으면 그 쿼리를 사용한다. 그래서 메서드 이름을 `findMembers`처럼 자유롭게 지을 수 있다.

```java
@Test
void findMembers() {
    List<Member> result = memberRepository.findMembers("lee", 20);

    assertThat(result).extracting(Member::getName).containsExactly("lee");
}
```

실행하면 4편의 `findByNameAndAgeGreaterThan`과 같은 SQL이 나간다.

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

쿼리 메서드는 Spring Data JPA가 JPQL을 대신 만들어 주는 것이고, `@Query`는 개발자가 JPQL을 직접 쓰는 것이다. 그 뒤로 Hibernate가 JPQL을 SQL로 바꾸는 과정은 같다.

---

## 3. JPQL은 엔티티를 대상으로 하는 쿼리 언어다

JPQL(Jakarta Persistence Query Language)은 Jakarta Persistence 명세가 정의한 쿼리 언어다. 문법은 SQL과 비슷하지만 **대상이 다르다.** SQL은 테이블과 열을 대상으로 하고, JPQL은 엔티티와 엔티티의 필드(속성)를 대상으로 한다.

2장의 쿼리를 SQL과 나란히 놓으면 차이가 보인다.

```sql
-- JPQL: 엔티티 Member, 속성 name, age
select m from Member m where m.name = :name and m.age > :age

-- SQL: 테이블 member, 열 name, age
select m1_0.id, m1_0.age, m1_0.email, m1_0.name
from member m1_0
where m1_0.name = ? and m1_0.age > ?
```

| 구분 | JPQL | SQL |
| --- | --- | --- |
| `from` 뒤에 오는 것 | 엔티티 이름 `Member` | 테이블 이름 `member` |
| 조건에 쓰는 것 | 엔티티 속성 `m.name` | 열 이름 `m1_0.name` |
| `select m` | `Member` 엔티티 객체를 반환 | (해당 문법 없음) 열을 나열해야 함 |
| 별칭 | 반드시 붙인다 (`Member m`) | 생략 가능 |
| 대소문자 | `select`, `from` 같은 키워드는 구분하지 않지만, 엔티티 이름과 속성 이름은 구분한다 | 데이터베이스 설정에 따라 다름 |
| 데이터베이스 종류 | 의존하지 않는다 | 데이터베이스마다 문법 차이가 있다 |

`select m`이 가장 눈에 띄는 차이다. SQL은 가져올 열을 나열하지만, JPQL은 "`Member` 엔티티를 가져와라"라고 쓴다. 어떤 열을 가져와야 `Member` 객체를 만들 수 있는지는 Hibernate가 매핑 정보로 판단해 `m1_0.id, m1_0.age, ...`를 채운다.

엔티티 이름과 테이블 이름이 지금은 같아 보여서 차이가 와닿지 않을 수 있다. 하지만 `@Table(name = "members")`처럼 테이블 이름을 바꾸거나 `@Column(name = "member_name")`으로 열 이름을 바꿔도 JPQL은 **한 글자도 바뀌지 않는다.** JPQL은 자바 코드의 이름에만 의존하고, 실제 테이블 구조와의 연결은 매핑 정보가 맡기 때문이다.

### 3.1 Hibernate가 JPQL을 SQL로 바꾸는 과정

Hibernate는 JPQL을 받으면 다음 순서로 SQL을 만든다.

1. **파싱**: JPQL 문자열을 문법에 맞게 분석한다.
2. **의미 해석**: `Member`가 어떤 엔티티인지, `m.name`이 그 엔티티의 어떤 속성인지 매핑 정보와 대조한다. Hibernate 6부터는 이 결과를 SQM(Semantic Query Model)이라는 내부 모델로 표현한다.
3. **SQL 생성**: 설정된 데이터베이스 방언(Dialect)에 맞춰 테이블, 열 이름으로 바꾼 SQL을 만든다.

2단계에서 매핑 정보와 대조하기 때문에, 존재하지 않는 엔티티나 속성을 쓰면 SQL을 만들기 전에 오류가 난다.

---

## 4. 파라미터 바인딩

### 4.1 이름 기반 파라미터와 위치 기반 파라미터

JPQL에서 값이 들어갈 자리는 두 가지 방식으로 표시한다.

```java
// 이름 기반: :이름
@Query("select m from Member m where m.name = :name")
List<Member> findByNameNamed(@Param("name") String name);

// 위치 기반: ?순서
@Query("select m from Member m where m.name = ?1")
List<Member> findByNamePositional(String name);
```

위치 기반은 파라미터 순서가 바뀌면 의도와 다른 값이 바인딩될 수 있다. 쿼리를 읽을 때도 `?1`이 무엇인지 메서드 선언을 다시 봐야 한다. 그래서 **이름 기반 파라미터**를 쓰는 편이 안전하다.

이름 기반 파라미터는 `@Param("name")`으로 쿼리의 `:name`과 메서드 파라미터를 연결한다.

### 4.2 컬렉션 파라미터

`in` 조건에는 컬렉션을 그대로 넘길 수 있다.

```java
@Query("select m from Member m where m.name in :names")
List<Member> findByNames(@Param("names") Collection<String> names);
```

```java
memberRepository.findByNames(List.of("kim", "park"));
```

```sql
    where
        m1_0.name in (?, ?)
binding parameter (1:VARCHAR) <- [kim]
binding parameter (2:VARCHAR) <- [park]
```

Hibernate가 컬렉션 크기에 맞춰 `?`의 개수를 늘렸다.

---

## 5. @Query의 JPQL은 시작 시점에 검증된다

쿼리 메서드 이름은 시작 시점에 해석되고, 틀리면 애플리케이션이 뜨지 않는다. `@Query`도 마찬가지다.

```java
@Query("select m from Member m where m.nam = :name")   // name을 nam으로 잘못 씀
List<Member> findWrong(@Param("name") String name);
```

테스트를 실행하면 스프링 컨테이너가 뜨는 단계에서 실패한다. 예외를 따라가면 Spring Data JPA가 이 메서드의 쿼리 검증에 실패했다는 메시지와 함께, 원인으로 Hibernate가 `Member`에서 `nam` 속성을 찾지 못했다는 메시지가 나온다.

Spring Data JPA는 저장소 프록시를 만들 때 `@Query`의 JPQL로 `EntityManager.createQuery`를 한 번 호출해 본다. 이때 3.1의 파싱과 의미 해석이 일어나므로, 문법 오류나 존재하지 않는 엔티티·속성이 바로 드러난다. 쿼리 문자열을 직접 쓰더라도 호출해 보기 전에 오류를 잡을 수 있는 것은 JPQL이 SQL이 아니라 **매핑 정보와 대조할 수 있는 언어**이기 때문이다.

---

## 6. 엔티티가 아닌 값도 조회할 수 있다

`select` 뒤에 엔티티 대신 속성이나 집계 함수를 쓰면, 반환 타입도 그에 맞게 선언한다.

```java
@Query("select m.name from Member m where m.age >= :age")
List<String> findNamesByAgeGreaterThanEqual(@Param("age") Integer age);

@Query("select avg(m.age) from Member m")
Double findAverageAge();
```

`findNamesByAgeGreaterThanEqual(25)`이 실행하는 SQL은 필요한 열 하나만 조회한다.

```sql
    select
        m1_0.name 
    from
        member m1_0 
    where
        m1_0.age>=?
```

결과는 `Member` 엔티티가 아니라 `String` 값이다. 이렇게 조회한 값은 영속성 컨텍스트가 관리하지 않는다.

JPQL로는 이 밖에도 `join`, `group by`, `having`, 서브쿼리 등 SQL에서 쓰던 대부분의 표현을 쓸 수 있다.

---

## 7. JPQL은 1차 캐시를 거치지 않고 데이터베이스로 간다

3편에서 `findById`는 데이터베이스에 가기 전에 영속성 컨텍스트의 1차 캐시부터 확인했다. JPQL은 다르다. `name = 'kim'`처럼 조건으로 찾는 쿼리는 어떤 엔티티가 결과에 포함될지 데이터베이스에 물어보기 전에는 알 수 없으므로, **JPQL은 항상 SQL을 실행한다.**

이 성질 때문에 생기는 동작이 두 가지 있다.

**첫째, JPQL 실행 직전에 flush가 일어날 수 있다.** 같은 트랜잭션에서 회원 이름을 바꿨는데 아직 UPDATE가 데이터베이스에 가지 않았다면, JPQL이 옛날 데이터를 읽게 된다. 이를 막기 위해 Hibernate는 기본 설정(flush 모드 `AUTO`)에서 쿼리 결과에 영향을 줄 수 있는 변경을 쿼리 실행 전에 먼저 flush한다.

예제의 `findByName`은 4편에서 선언한 쿼리 메서드다.

```java
Member kim = memberRepository.findByName("kim").get(0);
kim.changeName("kim2");                                  // 아직 UPDATE는 나가지 않음

List<Member> result = memberRepository.findMembers("kim2", 10);
// 로그 순서: UPDATE → SELECT. 결과에 kim2가 포함된다
```

**둘째, 결과에 이미 관리 중인 엔티티가 있으면 그 객체를 돌려준다.** SELECT로 가져온 행의 id가 영속성 컨텍스트에 이미 있으면, Hibernate는 새 객체를 만들지 않고 기존 객체를 결과에 넣는다. 같은 트랜잭션 안에서 같은 id의 회원은 항상 같은 인스턴스라는 성질이 JPQL에서도 지켜진다.

"JPQL은 항상 데이터베이스로 가고, 그 전에 필요한 변경을 먼저 반영한다"를 기억하면 된다.

---

## 8. 네이티브 SQL이 필요할 때

JPQL로 표현할 수 없는 데이터베이스 전용 기능을 써야 할 때는 SQL을 직접 쓸 수 있다. `nativeQuery = true` 속성을 쓰거나, Spring Data JPA가 제공하는 `@NativeQuery`를 쓴다.

```java
@Query(value = "select * from member where name = :name", nativeQuery = true)
List<Member> findByNameNative(@Param("name") String name);

@NativeQuery("select * from member where email like :pattern")
List<Member> findByEmailPatternNative(@Param("pattern") String pattern);
```

네이티브 쿼리에는 엔티티 이름이 아니라 **테이블 이름과 열 이름**을 쓴다. 결과 열을 `Member`로 매핑하는 일은 Hibernate가 하지만, JPQL과 비교하면 잃는 것이 있다.

| 비교 | JPQL (`@Query`) | 네이티브 SQL |
| --- | --- | --- |
| 쓰는 이름 | 엔티티·속성 이름 | 테이블·열 이름 |
| 데이터베이스 의존성 | 없음 (방언이 번역) | 특정 데이터베이스 문법에 묶임 |
| 시작 시점 의미 검증 | 매핑 정보와 대조해 검증 | Hibernate가 의미를 해석하지 않으므로 오타는 실행할 때 드러남 |
| 테이블·열 이름 변경 시 | 수정 불필요 | 쿼리 문자열도 수정해야 함 |

그래서 네이티브 쿼리는 JPQL로 표현할 수 없는 경우에만 제한적으로 쓰고, 기본은 JPQL로 작성한다.

---

## 9. 정리

`@Query`는 메서드 이름 해석 대신 개발자가 직접 쓴 JPQL을 사용하게 한다. JPQL은 SQL과 문법이 비슷하지만 테이블과 열이 아니라 **엔티티와 속성**을 대상으로 하는 언어다. Hibernate는 JPQL을 파싱하고 매핑 정보와 대조한 뒤, 데이터베이스 방언에 맞는 SQL로 바꾼다. 그래서 테이블이나 열 이름이 바뀌어도 JPQL은 그대로 둘 수 있다.

값은 `:name` 같은 이름 기반 파라미터와 `@Param`으로 바인딩한다. 값이 SQL 구조와 분리되어 `PreparedStatement`로 전달되므로 SQL 인젝션을 막을 수 있다. `@Query`의 JPQL은 저장소 프록시를 만들 때 미리 검증되므로, 존재하지 않는 속성을 쓰면 애플리케이션이 시작 단계에서 실패한다.

JPQL은 1차 캐시를 확인하지 않고 항상 SQL을 실행하며, Hibernate는 그 전에 결과에 영향을 줄 변경을 flush한다. 데이터베이스 전용 기능이 필요하면 네이티브 쿼리를 쓸 수 있지만, 이식성과 시작 시점 검증을 잃으므로 꼭 필요할 때만 쓴다.

---

참고:
- [Spring Data JPA Reference - Using @Query](https://docs.spring.io/spring-data/jpa/reference/jpa/query-methods.html#jpa.query-methods.at-query)
- [Hibernate ORM User Guide - Hibernate Query Language](https://docs.jboss.org/hibernate/orm/current/userguide/html_single/Hibernate_User_Guide.html#query-language)
- [Jakarta Persistence Specification - Query Language](https://jakarta.ee/specifications/persistence/)
- [Spring Boot Gradle Plugin Reference - Reacting to the Java Plugin](https://docs.spring.io/spring-boot/gradle-plugin/reacting.html)
