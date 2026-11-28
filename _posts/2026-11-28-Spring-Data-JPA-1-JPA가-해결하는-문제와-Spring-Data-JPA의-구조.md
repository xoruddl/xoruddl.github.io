---
layout: post
title: "Spring Data JPA (1) - JPA가 해결하는 문제와 Spring Data JPA의 구조"
date: 2026-11-28 18:02:58 +0900
categories: ["Spring", "Spring Data JPA"]
tags: ["spring-data-jpa", "jpa", "hibernate", "orm", "entitymanager", "repository"]
---

Spring Boot로 데이터베이스를 다루는 예제를 찾아보면 대부분 이런 코드로 시작한다. 인터페이스 하나를 선언했을 뿐인데 저장과 조회가 된다.

```java
public interface MemberRepository extends JpaRepository<Member, Long> {
}
```

편리하지만, 이 한 줄 뒤에서 무슨 일이 일어나는지 모르면 나중에 "왜 `save`를 안 했는데 UPDATE가 나가지?", "왜 쿼리가 100번 나가지?" 같은 상황을 만났을 때 원인을 찾기 어렵다. 이 시리즈는 Spring Boot 4.x를 기준으로 `Member`라는 회원 엔티티 하나에서 시작해, Spring Data JPA를 쓰는 방법과 그 아래에서 동작하는 원리를 함께 정리한다.

첫 글에서는 코드를 많이 쓰기보다 **JPA가 왜 필요한지**, 그리고 **JPA, Hibernate, Spring Data JPA가 각각 어떤 층을 맡는지** 구조를 먼저 잡는다.

---

## 1. 시리즈에서 사용할 예제

시리즈 전체에서 회원을 뜻하는 `Member`를 예제로 사용한다. 데이터베이스에는 다음 `member` 테이블이 있다고 가정한다.

```sql
create table member (
    id     bigint primary key auto_increment,
    name   varchar(50)  not null,
    email  varchar(100) not null,
    age    int
);
```

자바 쪽에서는 같은 정보를 객체로 표현한다.

```java
public class Member {
    private Long id;
    private String name;
    private String email;
    private Integer age;
    // 생성자, getter 생략
}
```

테이블의 한 행(row)과 객체 하나가 대응한다. 문제는 이 둘 사이를 **누가, 어떻게 옮기느냐**다.

---

## 2. JPA 없이 회원을 저장하고 조회하면

JPA 없이 Spring의 `JdbcTemplate`으로 회원을 저장하고 조회하는 코드를 써 보면 다음과 같다.

```java
@Repository
public class JdbcMemberRepository {

    private final JdbcTemplate jdbcTemplate;

    public JdbcMemberRepository(JdbcTemplate jdbcTemplate) {
        this.jdbcTemplate = jdbcTemplate;
    }

    public void save(Member member) {
        jdbcTemplate.update(
            "insert into member (name, email, age) values (?, ?, ?)",
            member.getName(), member.getEmail(), member.getAge()
        );
    }

    public Member findById(Long id) {
        return jdbcTemplate.queryForObject(
            "select id, name, email, age from member where id = ?",
            (rs, rowNum) -> new Member(
                rs.getLong("id"),
                rs.getString("name"),
                rs.getString("email"),
                rs.getInt("age")
            ),
            id
        );
    }
}
```

동작에는 문제가 없다. 하지만 이 코드에는 반복되는 일이 섞여 있다.

- **객체 → SQL 파라미터 변환**: `member.getName()`, `member.getEmail()`을 하나씩 꺼내 `?` 자리에 넣는다.
- **결과 행 → 객체 변환**: `rs.getString("name")`처럼 열을 하나씩 읽어 객체를 다시 조립한다.
- **필드 변경의 전파**: `Member`에 `phone` 필드를 추가하면 INSERT, SELECT, 매핑 코드를 모두 찾아 고쳐야 한다.

엔티티가 `Member` 하나일 때는 견딜 만하지만, 테이블이 수십 개가 되면 코드 대부분이 "객체와 행을 옮겨 담는 코드"가 된다. 비즈니스 로직보다 변환 코드를 관리하는 데 더 많은 시간을 쓰게 된다.

---

## 3. 근본 원인은 객체와 테이블의 생각 방식이 다르다는 것

반복 코드만이 문제라면 코드 생성기로 해결할 수도 있다. 더 근본적인 문제는 객체와 관계형 데이터베이스가 데이터를 **다른 방식으로 표현한다**는 점이다. 이를 **패러다임 불일치(object-relational impedance mismatch)** 라고 부른다.

대표적인 차이 세 가지를 회원 예제로 보면 다음과 같다.

| 관점 | 객체 | 테이블 |
| --- | --- | --- |
| 관계 표현 | 참조: `member.getTeam()` | 외래 키: `member.team_id` |
| 관계 방향 | 참조가 있는 쪽에서만 이동 가능 | 조인으로 양쪽 모두 조회 가능 |
| 같다는 판단 | 같은 인스턴스인가(`==`) | 기본 키 값이 같은가 |
| 상속 | `extends`로 표현 | 상속 개념이 없음 |

예를 들어 회원이 팀에 소속된다면, 객체는 `Member`가 `Team` 객체를 **참조**로 들고 있는 것이 자연스럽다. 테이블은 `member` 행이 `team_id`라는 **숫자 값**을 들고 있고, 팀 정보가 필요하면 조인한다. JDBC로 직접 다루면 개발자가 매번 "참조 ↔ 외래 키"를 손으로 번역해야 한다.

같다는 판단도 다르다. JDBC 코드에서 같은 ID로 `findById`를 두 번 호출하면, 쿼리 결과로 `new Member(...)`를 두 번 만들기 때문에 서로 다른 객체가 나온다.

```java
Member a = repository.findById(1L);
Member b = repository.findById(1L);

System.out.println(a == b); // false
```

데이터베이스 입장에서는 같은 회원인데, 자바 입장에서는 다른 객체다. 결국 개발자가 객체를 객체답게 설계할수록 SQL로 번역하는 부담이 커지고, 반대로 번역을 쉽게 하려면 객체가 테이블 모양을 닮아 간다.

---

## 4. ORM: 번역을 프레임워크에 맡긴다

**ORM(Object-Relational Mapping)** 은 이 번역 작업을 프레임워크가 대신하는 방식이다. 개발자는 "이 클래스는 이 테이블에, 이 필드는 이 열에 대응한다"는 **매핑 정보**만 알려 주고, SQL 생성과 결과 변환은 프레임워크가 맡는다.

자바 진영에서 ORM의 표준이 **JPA**다. 현재 정식 이름은 **Jakarta Persistence**이고(예전 이름은 Java Persistence API), 패키지 이름도 `jakarta.persistence`를 쓴다.

매핑 정보는 애노테이션으로 표시한다. 1장의 `Member`에 애노테이션을 붙이면 다음과 같다. 자세한 설정은 다음 글에서 다루고, 여기서는 "클래스에 매핑 정보를 붙인다"는 점만 본다.

```java
@Entity
public class Member {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;
    private String email;
    private Integer age;
}
```

`@Entity`는 "이 클래스는 테이블과 매핑되는 객체(엔티티)다"라는 표시이고, `@Id`는 기본 키에 해당하는 필드를 가리킨다. 이 정보가 있으면 ORM은 `Member` 객체를 보고 `insert into member (name, email, age) values (?, ?, ?)`를 스스로 만들 수 있다.

### 4.1 JPA는 명세이고, Hibernate는 구현체다

여기서 많이 헷갈리는 지점이 있다. **JPA 자체는 동작하는 코드가 아니다.** JPA는 "ORM이라면 이런 인터페이스와 애노테이션을 제공해야 한다"고 정한 **명세(specification)** 다. `@Entity`, `EntityManager` 같은 것은 모두 명세가 정의한 이름이다.

실제로 SQL을 만들고 JDBC를 호출하는 코드는 **구현체**가 가지고 있다. 가장 널리 쓰이는 구현체가 **Hibernate**이고, Spring Boot도 기본 구현체로 Hibernate를 사용한다.

| 구분 | 역할 | 예 |
| --- | --- | --- |
| JPA(명세) | 인터페이스와 애노테이션, 동작 규칙을 정의 | `@Entity`, `EntityManager`, JPQL |
| Hibernate(구현체) | 명세를 실제로 구현해 SQL을 만들고 실행 | `Session`, SQL 생성기, 방언(Dialect) |

JDBC와 JDBC 드라이버의 관계와 비슷하다. 코드는 표준 인터페이스에 맞춰 쓰고, 실제 동작은 클래스패스에 있는 구현체가 담당한다.

### 4.2 JPA의 중심, EntityManager

JPA 명세에서 엔티티를 저장하고 조회하는 핵심 인터페이스가 **`EntityManager`** 다. Spring Data JPA 없이 JPA만 사용하면 회원 저장소는 이렇게 작성한다.

```java
@Repository
public class JpaMemberRepository {

    @PersistenceContext
    private EntityManager em;

    public void save(Member member) {
        em.persist(member);
    }

    public Member findById(Long id) {
        return em.find(Member.class, id);
    }

    public void delete(Member member) {
        em.remove(member);
    }
}
```

2장의 JDBC 코드와 비교하면 SQL 문자열과 `rs.getString(...)` 같은 변환 코드가 사라졌다. `persist`에 객체를 넘기면 Hibernate가 매핑 정보를 읽어 INSERT를 만들고, `find`에 클래스와 ID를 넘기면 SELECT를 실행한 뒤 결과를 `Member` 객체로 만들어 준다.

3장에서 본 동일성 문제도 달라진다. 하나의 트랜잭션 안에서 같은 ID로 `em.find`를 두 번 호출하면 **같은 인스턴스**가 돌아온다.

```java
Member a = em.find(Member.class, 1L);
Member b = em.find(Member.class, 1L);

System.out.println(a == b); // true (같은 트랜잭션 안에서)
```

`EntityManager`가 한 번 조회한 엔티티를 내부에 보관해 두었다가 다시 돌려주기 때문이다. 이 보관 장소를 **영속성 컨텍스트(persistence context)** 라고 부른다. JPA의 거의 모든 동작 원리가 여기에 걸려 있어서 2부에서 따로 자세히 다룬다. 지금은 "`EntityManager`는 SQL을 바로 실행하는 도구가 아니라, 엔티티를 관리하는 중간 계층을 가지고 있다" 정도만 기억해 두면 된다.

---

## 5. Spring Data JPA: 저장소 코드마저 없앤다

4.2의 `JpaMemberRepository`도 충분히 짧지만, 엔티티가 늘어나면 `save`, `findById`, `delete`를 가진 거의 똑같은 클래스가 엔티티마다 생긴다. `Member`든 `Team`이든 바뀌는 것은 **엔티티 타입과 ID 타입**뿐이다.

**Spring Data JPA**는 이 반복을 없앤다. 개발자는 엔티티 타입과 ID 타입만 담은 인터페이스를 선언한다.

```java
public interface MemberRepository extends JpaRepository<Member, Long> {
}
```

`JpaRepository<Member, Long>`은 "`Member` 엔티티를, `Long` 타입 ID로 다루는 저장소"라는 뜻이다. 구현 클래스를 쓰지 않았는데도 다른 빈에서 주입받아 바로 사용할 수 있다.

```java
memberRepository.save(member);
Optional<Member> found = memberRepository.findById(1L);
```

### 5.1 구현 클래스는 누가 만드는가

인터페이스는 혼자서 실행될 수 없으므로, 어딘가에 구현 객체가 있어야 한다. 그 일을 하는 것이 Spring Data JPA다.

1. 애플리케이션이 시작될 때 Spring Data JPA가 `Repository`를 상속한 인터페이스를 찾는다.
2. 찾은 인터페이스마다 **프록시(proxy) 객체**를 만들어 스프링 빈으로 등록한다. 프록시는 인터페이스를 구현한 대리 객체로, 들어온 메서드 호출을 다른 객체에 넘겨준다.
3. `save`, `findById` 같은 공통 메서드 호출은 Spring Data JPA가 미리 만들어 둔 기본 구현 클래스 **`SimpleJpaRepository`** 로 전달된다.

주입받은 객체의 클래스를 출력해 보면 직접 만든 적 없는 프록시 클래스가 나온다.

```java
System.out.println(memberRepository.getClass());
// class jdk.proxy2.$Proxy123 처럼 JDK 동적 프록시 클래스 이름이 출력된다
```

### 5.2 SimpleJpaRepository는 결국 EntityManager를 호출한다

`SimpleJpaRepository`의 `save`를 단순화해 보면 다음과 같다.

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

새 엔티티면 `persist`, 이미 있는 엔티티면 `merge`를 호출한다. `findById`도 내부에서 `entityManager.find(...)`를 호출한다. 즉 Spring Data JPA는 JPA를 대체하는 기술이 아니라, **4.2에서 직접 쓰던 `EntityManager` 코드를 대신 써 주는 계층**이다.

`isNew` 판단 기준과 `merge`의 동작은 이후 글에서 다룬다. 이 판단이 어긋나면 의도하지 않은 SELECT가 추가로 나가기도 해서, 원리를 알아 둘 가치가 있는 부분이다.

---

## 6. 전체 계층 구조

지금까지 나온 기술을 호출 순서대로 쌓으면 다음과 같다.

```
MemberService
    │  memberRepository.save(member)
    ▼
MemberRepository (프록시)            ← Spring Data JPA
    │  SimpleJpaRepository.save
    ▼
EntityManager                        ← JPA 명세 (jakarta.persistence)
    │  em.persist(member)
    ▼
Hibernate                            ← JPA 구현체
    │  SQL 생성: insert into member ...
    ▼
JDBC → DB 드라이버 → 데이터베이스
```

| 계층 | 맡는 일 | 없으면 개발자가 할 일 |
| --- | --- | --- |
| Spring Data JPA | 저장소 구현 자동 생성, 메서드 이름으로 쿼리 생성 | 엔티티마다 `EntityManager` 저장소 클래스 작성 |
| JPA(명세) | 표준 인터페이스와 매핑 규칙 제공 | 특정 구현체 API에 직접 의존 |
| Hibernate | SQL 생성, 결과를 객체로 변환, 엔티티 관리 | SQL 작성과 행 ↔ 객체 변환 |
| JDBC | 데이터베이스 연결과 SQL 전송 | (항상 필요) |

Spring Boot에서 `spring-boot-starter-data-jpa` 스타터 하나를 추가하면 Spring Data JPA, JPA API, Hibernate가 함께 들어오는 것도 이 구조 때문이다. 세 계층이 함께 있어야 동작한다.

---

## 7. JPA를 써도 SQL은 사라지지 않는다

마지막으로 짚어 둘 점이 있다. JPA는 SQL을 **직접 쓰지 않게** 해 줄 뿐, SQL을 **실행하지 않는** 것이 아니다. 맨 아래에서는 여전히 JDBC로 SQL이 나간다.

그래서 JPA를 사용할수록 실제로 어떤 SQL이 실행되는지 확인하는 습관이 중요하다.

> 학습 단계에서는 SQL 로그를 켜 두고 모든 쿼리를 보는 것이 좋다. 운영 환경에서는 로그 양과 민감 정보 노출 때문에 SQL 로그를 끄거나 수준을 낮춰 두는 것이 일반적이다.

---

## 8. 정리

객체는 참조로 관계를 맺고 인스턴스로 같음을 판단하지만, 테이블은 외래 키와 기본 키로 같은 일을 한다. 이 차이 때문에 JDBC로 직접 다루면 객체와 행을 옮겨 담는 번역 코드가 계속 늘어난다. ORM은 매핑 정보를 바탕으로 이 번역을 프레임워크에 맡기는 방식이고, 자바의 ORM 표준 명세가 JPA, 대표 구현체가 Hibernate다.

Spring Data JPA는 그 위에 한 층을 더 올린다. 개발자가 저장소 인터페이스만 선언하면 시작 시점에 프록시를 만들고, 호출을 `SimpleJpaRepository`로 넘겨 결국 `EntityManager`를 호출한다. 편리함은 모두 아래 계층의 동작 위에 서 있으므로, 이상한 동작을 만나면 어느 층에서 일어난 일인지부터 구분하면 된다.

---

참고:
- [Jakarta Persistence Specification](https://jakarta.ee/specifications/persistence/)
- [Hibernate ORM Documentation](https://hibernate.org/orm/documentation/)
- [Spring Data JPA Reference - Core Concepts](https://docs.spring.io/spring-data/jpa/reference/repositories/core-concepts.html)
- [Spring Boot Reference - SQL Databases (Spring Data JPA)](https://docs.spring.io/spring-boot/reference/data/sql.html)
