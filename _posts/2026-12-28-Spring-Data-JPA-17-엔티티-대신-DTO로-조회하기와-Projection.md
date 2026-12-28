---
layout: post
title: "Spring Data JPA (17) - 엔티티 대신 DTO로 조회하기와 Projection"
date: 2026-12-28 18:26:00 +0900
categories: ["Spring", "Spring Data JPA"]
tags: ["spring-data-jpa", "jpa", "hibernate", "dto", "projection", "jpql", "osiv"]
---

지금까지는 Repository에서 엔티티를 조회하고, 그 엔티티를 테스트 코드에서 바로 사용했다. 하지만 실제 애플리케이션에서 조회 결과는 대부분 API 응답이나 화면으로 나간다. 이때 엔티티를 그대로 내보내면 여러 문제가 생긴다.

이번 글에서는 엔티티 대신 **DTO(Data Transfer Object, 계층 사이에 데이터를 실어 나르기 위한 단순한 객체)** 로 조회하는 방법을 정리한다. JPQL의 생성자 표현식과 Spring Data JPA의 **Projection**이 각각 어떤 SQL을 만들고, 내부에서 결과 객체를 어떻게 만드는지 살펴본다.

---

## 1. 개요

엔티티를 조회하면 테이블의 모든 열을 가져와 영속성 컨텍스트에 등록하고, 변경 감지를 위한 스냅샷까지 만든다. 화면에 회원 이름과 팀 이름만 필요하다면 이 작업은 대부분 낭비다. 또 엔티티를 API 응답으로 그대로 내보내면 엔티티 구조가 곧 API 스펙이 된다.

DTO로 조회하면 **필요한 열만 SELECT**하고, 결과를 **영속성 컨텍스트가 관리하지 않는 단순한 객체**로 받는다. 이 글에서는 15·16편의 예제 데이터(kim, lee는 teamA, park은 teamB)를 그대로 사용한다.

---

## 2. 엔티티를 API로 바로 반환하면 생기는 문제

먼저 간단한 컨트롤러로 상황을 만든다. Spring Boot 4에서 Spring MVC를 쓰려면 `spring-boot-starter-webmvc` 의존성을 추가한다.

```groovy
dependencies {
    implementation 'org.springframework.boot:spring-boot-starter-webmvc'
}
```

회원 목록을 엔티티 그대로 반환하는 컨트롤러다.

```java
@RestController
public class MemberController {

    private final MemberRepository memberRepository;

    public MemberController(MemberRepository memberRepository) {
        this.memberRepository = memberRepository;
    }

    @GetMapping("/members")
    public List<Member> members() {
        return memberRepository.findAll();   // 엔티티를 그대로 반환
    }
}
```

이 코드에는 네 가지 문제가 있다.

1. **노출**: `email`, `status`처럼 응답에 넣지 않아야 할 필드까지 모두 JSON으로 나간다. 엔티티에 필드를 추가하면 의도하지 않아도 응답에 추가된다.
2. **결합**: `name` 필드를 `username`으로 바꾸는 순간 API 응답의 키도 바뀐다. 엔티티는 DB 구조에 맞춰 바뀌어야 하는데, API 스펙에 묶여 마음대로 바꿀 수 없게 된다.
3. **지연 로딩과 직렬화**: JSON 변환기(Jackson)는 getter를 모두 호출한다. `getTeam()`에는 13편의 프록시가 들어 있어서, 직렬화 도중 지연 로딩이 일어나거나 프록시 내부 필드 때문에 직렬화 오류가 난다. `Member.posts` → `Post.member` → `Member.posts`처럼 양방향 관계는 서로를 끝없이 참조해 무한 재귀에 빠질 수도 있다.
4. **숨은 N+1**: 직렬화 중 지연 로딩이 성공하면 회원마다 팀·게시글 조회가 나간다. 15편의 N+1이 컨트롤러 밖, JSON 변환 단계에서 조용히 일어난다.

### 2.1 직렬화 중 지연 로딩이 가능한 이유: OSIV

9편에서 영속성 컨텍스트는 보통 트랜잭션 범위와 함께 끝난다고 했다. 그런데 컨트롤러에서 반환한 엔티티를 직렬화하는 시점은 서비스의 트랜잭션이 이미 끝난 뒤다. 그런데도 지연 로딩이 되는 이유가 **OSIV(Open Session In View)** 다.

OSIV는 HTTP 요청이 들어올 때 영속성 컨텍스트를 열고, **응답이 끝날 때까지** 닫지 않는 방식이다. Spring Boot는 웹 애플리케이션에서 이 설정(`spring.jpa.open-in-view`)을 기본으로 켜 두며, 값을 명시하지 않으면 애플리케이션 시작 시 경고 로그를 남긴다.

| OSIV | 컨트롤러·직렬화 단계의 지연 로딩 | DB 커넥션 점유 |
| --- | --- | --- |
| 켜짐(기본) | 동작함 | 요청 시작부터 응답 끝까지 |
| 꺼짐 | 예외 발생(초기화되지 않은 프록시 접근) | 트랜잭션이 끝나면 반환 |

OSIV가 켜져 있으면 편하지만, 요청이 길어질수록 커넥션을 오래 붙잡고 지연 로딩이 어디서 일어나는지 추적하기 어렵다. 끄려면 다음처럼 설정한다.

```yaml
spring:
  jpa:
    open-in-view: false
```

OSIV를 끄든 켜든, **트랜잭션 안에서 필요한 데이터를 모두 DTO로 옮겨 반환**하면 위 문제가 한꺼번에 사라진다. 이제 그 방법을 본다.

---

## 3. JPQL 생성자 표현식으로 DTO 조회하기

먼저 응답용 DTO를 `record`로 만든다. `record`는 생성자, getter, `equals`/`hashCode`를 자동으로 갖는 불변 데이터 클래스다.

```java
package com.example.jpa.member;

public record MemberResponse(Long id, String name, String teamName) {
}
```

JPQL에서 `select new 패키지명.클래스명(...)`이라고 쓰면, 조회 결과로 엔티티 대신 그 클래스의 객체를 만든다. 이를 **생성자 표현식(constructor expression)** 이라고 한다.

```java
public interface MemberRepository extends JpaRepository<Member, Long> {

    @Query("select new com.example.jpa.member.MemberResponse(m.id, m.name, t.name) " +
           "from Member m join m.team t")
    List<MemberResponse> findMemberResponses();
}
```

```sql
select
    m1_0.id,
    m1_0.name,
    t1_0.name
from
    member m1_0
join
    team t1_0
        on t1_0.id=m1_0.team_id
```

SELECT 절에 필요한 세 열만 들어갔다. 16편의 fetch join이 회원과 팀의 모든 열을 가져온 것과 비교하면 차이가 크다. Hibernate는 결과 행마다 `new MemberResponse(1L, "kim", "teamA")`처럼 생성자를 호출해 객체를 만든다.

여기서 일반 `join`을 썼다는 점에 주목하자. 16편에서 일반 join은 "연관 엔티티를 채우지 않는다"고 했다. 지금은 엔티티를 만들지 않고 `t.name` 값만 꺼내므로 fetch join이 필요 없다. 실제로 JPQL에서 엔티티가 아닌 값을 조회할 때 `join fetch`를 쓰면 오류가 난다. fetch join은 "엔티티를 채울 때" 쓰는 문법이기 때문이다.

> 생성자 표현식에는 JPA 표준상 패키지 이름까지 포함한 전체 클래스 이름을 적는다. 문자열이 길어지는 것이 단점이고, 오타는 애플리케이션 시작 시점의 쿼리 검증에서 발견된다.

서비스는 트랜잭션 안에서 DTO를 받아 그대로 반환한다.

```java
@Service
@Transactional(readOnly = true)
public class MemberService {

    private final MemberRepository memberRepository;

    public MemberService(MemberRepository memberRepository) {
        this.memberRepository = memberRepository;
    }

    public List<MemberResponse> findMembers() {
        return memberRepository.findMemberResponses();
    }
}
```

컨트롤러는 Repository 대신 서비스를 주입받아 DTO를 반환하도록 바꾼다.

```java
@RestController
public class MemberController {

    private final MemberService memberService;

    public MemberController(MemberService memberService) {
        this.memberService = memberService;
    }

    @GetMapping("/members")
    public List<MemberResponse> members() {
        return memberService.findMembers();
    }
}
```

이제 응답에는 `id`, `name`, `teamName`만 나가고, 엔티티 구조가 바뀌어도 `MemberResponse`만 유지하면 API는 그대로다.

---

## 4. 인터페이스 기반 Projection

Spring Data JPA는 JPQL을 쓰지 않고도 일부 값만 조회하는 **Projection** 기능을 제공한다. Projection은 "엔티티의 일부 속성만 투영해서 본다"는 뜻이다. 가장 간단한 방식은 원하는 속성의 getter만 가진 인터페이스를 선언하는 것이다.

```java
public interface MemberNameOnly {
    String getName();
}
```

```java
List<MemberNameOnly> findByAgeGreaterThan(int age);
```

반환 타입만 `MemberNameOnly`로 바꿨다.

```sql
select
    m1_0.name
from
    member m1_0
where
    m1_0.age>?
```

### 4.1 내부 동작: 프록시와 필요한 열만 SELECT

`MemberNameOnly`는 인터페이스이므로 구현 클래스가 없다. Spring Data JPA는 다음 순서로 동작한다.

1. 반환 타입 `MemberNameOnly`의 getter를 분석해 필요한 속성이 `name` 하나임을 파악한다.
2. 쿼리를 만들 때 SELECT 절을 `m.name`만으로 제한한다. 결과는 엔티티가 아니라 값 묶음(튜플)으로 받는다.
3. 결과 행마다 `MemberNameOnly`를 구현한 **프록시 객체**를 만들고, `getName()` 호출을 튜플의 `name` 값으로 연결한다.

```java
MemberNameOnly result = memberRepository.findByAgeGreaterThan(10).get(0);
System.out.println(result.getName());    // kim
System.out.println(result.getClass());   // jdk.proxy...$Proxy... 형태의 프록시 클래스
```

이처럼 모든 getter가 엔티티 속성과 1:1로 대응하는 Projection을 **닫힌 Projection(closed projection)** 이라고 한다. Spring Data가 필요한 속성을 미리 다 알 수 있으므로 SELECT 절을 최적화할 수 있다.

### 4.2 열린 Projection은 엔티티 전체를 가져온다

getter에 `@Value`로 SpEL 식을 쓰면 값을 조합할 수 있다. `target`은 조회된 엔티티를 가리킨다.

```java
public interface MemberSummary {

    @Value("#{target.name + ' (' + target.age + ')'}")
    String getSummary();
}
```

`MemberNameOnly`를 반환하는 메서드와 파라미터가 같으므로 이름을 다르게 짓는다. 4편에서 본 것처럼 `find`와 `By` 사이의 단어(`Summary`)는 쿼리 조건에 영향을 주지 않는다.

```java
List<MemberSummary> findSummaryByAgeGreaterThan(int age);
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
where
    m1_0.age>?
```

이번에는 모든 열을 가져왔다. SpEL 식이 엔티티의 어떤 속성을 쓸지 Spring Data가 미리 알 수 없기 때문에, 일단 **엔티티 전체를 조회**한 뒤 프록시가 식을 계산한다. 이런 Projection을 **열린 Projection(open projection)** 이라고 한다. 편하지만 SELECT 최적화는 사라진다.

중첩 Projection도 가능하다. 예를 들어 `TeamInfo getTeam()`처럼 연관 엔티티를 또 다른 인터페이스로 받을 수 있다. 다만 공식 문서에 따르면 쿼리 메서드에서 조인이 필요한 중첩 속성은 **연관 엔티티 전체를 조인해 가져오므로**, 열을 줄이는 효과가 떨어진다.

---

## 5. 클래스 기반 Projection (DTO record)

인터페이스 대신 `record`나 일반 클래스를 반환 타입으로 써도 된다. 생성자 파라미터 이름이 엔티티 속성 이름과 같아야 한다.

```java
public record MemberNameDto(String name, String email) {
}
```

```java
List<MemberNameDto> findDtoByName(String name);
```

```sql
select
    m1_0.name,
    m1_0.email
from
    member m1_0
where
    m1_0.name=?
```

이 경우 Spring Data JPA는 3장에서 손으로 쓴 것과 같은 **생성자 표현식**을 쿼리 메서드에서 만들어 사용한다. 프록시가 생기지 않고 진짜 `MemberNameDto` 객체가 만들어진다. 생성자가 여러 개면 어떤 것을 써야 할지 알 수 없으므로, 생성자를 하나만 두거나 `@PersistenceCreator`로 사용할 생성자를 표시해야 한다.

`@Query`에서 `select m from Member m`처럼 엔티티를 조회하면서 반환 타입을 DTO로 선언한 경우, 현재 Spring Data JPA 문서는 이 쿼리를 생성자 표현식으로 바꿔 주는 기능을 설명한다. 다만 이미 `select new ...`를 쓴 쿼리는 건드리지 않고, DTO에 맞는 생성자가 없으면 실패한다. 동작을 분명히 하고 싶다면 3장처럼 생성자 표현식을 직접 쓰는 편이 읽기 쉽다.

| 방식 | 결과 객체 | SELECT 열 | 특징 |
| --- | --- | --- | --- |
| JPQL 생성자 표현식 | 실제 DTO 객체 | 지정한 값만 | 조인·연관 값 자유롭게 조합 |
| 닫힌 인터페이스 Projection | 프록시 | getter에 대응하는 속성만 | 쿼리 메서드에 반환 타입만 지정 |
| 열린 인터페이스 Projection | 프록시 | 엔티티 전체 | SpEL로 값 조합, 최적화 없음 |
| 클래스(record) Projection | 실제 DTO 객체 | 생성자 파라미터 속성만 | 프록시 없음, 중첩 Projection 불가 |

---

## 6. 동적 Projection: 호출할 때 타입 고르기

같은 조건인데 화면마다 필요한 모양이 다르다면, 반환 타입을 파라미터로 받을 수 있다.

```java
<T> List<T> findByName(String name, Class<T> type);
```

```java
List<Member> entities = memberRepository.findByName("kim", Member.class);
List<MemberNameOnly> names = memberRepository.findByName("kim", MemberNameOnly.class);
List<MemberNameDto> dtos = memberRepository.findByName("kim", MemberNameDto.class);
```

Spring Data JPA는 `Class` 타입 파라미터를 쿼리 조건이 아니라 **Projection 타입 지정**으로 해석한다. 호출할 때 넘긴 타입에 따라 4·5장의 방식 중 하나로 SQL과 결과 객체를 만든다. 엔티티를 반환하는 `findByName(String)`이 이미 있어도 파라미터가 다르므로 오버로딩으로 공존할 수 있다.

---

## 7. DTO는 영속성 컨텍스트가 관리하지 않는다

DTO로 조회한 결과는 엔티티가 아니므로 영속성 컨텍스트에 등록되지 않는다. 그래서 변경 감지도 일어나지 않는다.

```java
@Test
void dtoIsNotManaged() {
    List<MemberResponse> responses = memberRepository.findMemberResponses();
    // record라 값을 바꿀 수도 없고, 바꿀 수 있는 DTO라 해도 DB에는 반영되지 않는다

    List<MemberNameOnly> names = memberRepository.findByAgeGreaterThan(10);
    em.flush();   // UPDATE가 나가지 않는다
}
```

엔티티를 조회했을 때와 비교하면 차이가 분명하다.

| 구분 | 엔티티 조회 | DTO 조회 |
| --- | --- | --- |
| 영속성 컨텍스트 등록 | 됨 | 안 됨 |
| 스냅샷(변경 감지용) | 만듦 | 만들지 않음 |
| 값 변경 후 flush | UPDATE 실행 | 아무 일도 없음 |
| 지연 로딩 | 가능(프록시) | 해당 없음 |

**조회는 DTO, 수정은 엔티티**로 역할을 나누는 것이 자연스럽다. 화면에 보여 줄 목록은 DTO로 필요한 열만 가져오고, 데이터를 바꿀 때는 엔티티를 조회해 변경 감지에 맡긴다.

---

## 8. 정리

엔티티를 API 응답으로 그대로 내보내면 불필요한 필드가 노출되고, 엔티티와 API 스펙이 묶이며, 직렬화 중 지연 로딩과 N+1이 숨어서 일어난다. OSIV가 켜져 있으면 이 지연 로딩이 동작하는 대신 DB 커넥션을 응답이 끝날 때까지 붙잡는다. 트랜잭션 안에서 필요한 값을 DTO로 옮겨 반환하면 이 문제들이 함께 정리된다.

DTO 조회 방법은 여러 가지다. JPQL 생성자 표현식은 필요한 값만 SELECT해 실제 DTO를 만들고, 인터페이스 Projection은 Spring Data가 프록시를 만들어 결과를 연결한다. 닫힌 Projection은 필요한 열만 조회하지만 열린 Projection은 엔티티 전체를 조회한다. record 기반 Projection은 생성자 표현식으로 실제 객체를 만들며, `Class<T>` 파라미터로 호출 시점에 타입을 고를 수도 있다. 어느 방식이든 결과는 영속성 컨텍스트 밖의 객체이므로 변경 감지가 일어나지 않는다.

---

참고:
- [Spring Data JPA Reference - Projections](https://docs.spring.io/spring-data/jpa/reference/repositories/projections.html)
- [Spring Boot Reference - SQL Databases (Open EntityManager in View)](https://docs.spring.io/spring-boot/reference/data/sql.html)
- [Hibernate ORM User Guide - HQL and JPQL](https://docs.jboss.org/hibernate/orm/current/userguide/html_single/Hibernate_User_Guide.html#query-language)
- [Jakarta Persistence Specification](https://jakarta.ee/specifications/persistence/)
