---
layout: post
title: "Spring Data JPA (2) - 프로젝트를 설정하고 Member 엔티티 저장하기"
date: 2026-11-28 18:25:44 +0900
categories: ["Spring", "Spring Data JPA"]
tags: ["spring-data-jpa", "jpa", "hibernate", "spring-boot", "h2", "entity", "identity"]
---

목표는 단순히 "저장이 된다"를 확인하는 것이 아니다. **코드 한 줄이 어떤 SQL로 바뀌어 언제 데이터베이스로 나가는지**를 로그로 보는 환경을 만드는 것이 이번 글의 핵심이다. 이 환경은 시리즈 끝까지 그대로 사용한다.

---

## 1. 개요

이번 글에서 만드는 것은 다음과 같다.

- Gradle 프로젝트와 의존성 설정
- H2 메모리 데이터베이스와 SQL 로그 설정
- `Member` 엔티티와 `MemberRepository`
- 회원을 저장하는 테스트와, 그때 출력되는 INSERT 로그

마지막에는 로그를 보면서 두 가지 질문에 답한다. "왜 `persist`를 호출하자마자 INSERT가 나가는가?", "왜 엔티티에는 기본 생성자가 필요한가?"

---

## 2. 프로젝트 만들기

[start.spring.io](https://start.spring.io)에서 다음과 같이 선택해 프로젝트를 만든다.

| 항목 | 값 |
| --- | --- |
| Project | Gradle - Groovy |
| Language | Java 21 |
| Spring Boot | 4.x 중 최신 안정 버전 |
| Group / Artifact | `com.example` / `jpa` |
| Dependencies | Spring Data JPA, H2 Database |

생성된 `build.gradle`은 다음과 같은 모양이다. Spring Boot 버전 숫자는 프로젝트를 만든 시점의 최신 버전으로 바뀌어 있을 수 있다.

```groovy
plugins {
    id 'java'
    id 'org.springframework.boot' version '4.0.0'
    id 'io.spring.dependency-management' version '1.1.7'
}

group = 'com.example'
version = '0.0.1-SNAPSHOT'

java {
    toolchain {
        languageVersion = JavaLanguageVersion.of(21)
    }
}

repositories {
    mavenCentral()
}

dependencies {
    implementation 'org.springframework.boot:spring-boot-starter-data-jpa'
    runtimeOnly 'com.h2database:h2'
    testImplementation 'org.springframework.boot:spring-boot-starter-test'
    testRuntimeOnly 'org.junit.platform:junit-platform-launcher'
}

tasks.named('test') {
    useJUnitPlatform()
}
```

의존성별 역할은 다음과 같다.

| 의존성 | 들어오는 것 |
| --- | --- |
| `spring-boot-starter-data-jpa` | Spring Data JPA, Jakarta Persistence API, Hibernate, 커넥션 풀(HikariCP) |
| `com.h2database:h2` | 자바로 만든 데이터베이스. 메모리 모드로 띄우면 별도 설치가 필요 없다 |
| `spring-boot-starter-test` | JUnit, AssertJ, 스프링 테스트 지원 |

`h2`를 `runtimeOnly`로 둔 이유는 코드에서 H2 클래스를 직접 쓰지 않기 때문이다. 애플리케이션은 JDBC와 JPA 인터페이스에만 의존하고, H2 드라이버는 실행할 때만 클래스패스에 있으면 된다.

패키지는 시리즈 전체에서 `com.example.jpa`를 루트로 하고, 그 아래 `member`, `team`, `post`, `common`을 둔다. 이번 글에서는 `member`만 사용한다.

---

## 3. application.yml: H2와 SQL 로그 설정

`src/main/resources/application.properties`를 지우고 `application.yml`을 만든다. 이 설정이 시리즈 전체의 기준이다.

```yaml
spring:
  datasource:
    url: jdbc:h2:mem:testdb
    username: sa
    password:
  jpa:
    hibernate:
      ddl-auto: create
    properties:
      hibernate:
        format_sql: true

logging:
  level:
    org.hibernate.SQL: debug
    org.hibernate.orm.jdbc.bind: trace
```

설정 하나하나가 무엇을 하는지 보면 다음과 같다.

| 설정 | 의미 |
| --- | --- |
| `spring.datasource.url` | `jdbc:h2:mem:testdb`는 `testdb`라는 이름의 메모리 데이터베이스. 애플리케이션이 종료되면 사라진다 |
| `spring.jpa.hibernate.ddl-auto: create` | 시작할 때 엔티티 매핑을 보고 테이블을 지우고 다시 만든다 |
| `hibernate.format_sql: true` | 로그에 찍히는 SQL을 줄바꿈과 들여쓰기로 정리한다 |
| `logging.level.org.hibernate.SQL: debug` | Hibernate가 실행하는 SQL을 로거로 출력한다 |
| `logging.level.org.hibernate.orm.jdbc.bind: trace` | SQL의 `?` 자리에 실제로 바인딩된 값을 출력한다 |

`spring.jpa.show-sql: true`라는 설정도 있지만, 이것은 로거를 거치지 않고 표준 출력(`System.out`)에 바로 찍는다. 로그 레벨로 켜고 끌 수 있도록 `org.hibernate.SQL` 로거를 쓰는 편이 낫다. 바인딩 값 로그 카테고리 `org.hibernate.orm.jdbc.bind`는 Hibernate 6 이후의 이름이다. 예전 글에서 보이는 `org.hibernate.type.descriptor.sql`은 Hibernate 5 시절의 이름이다.

> `ddl-auto: create`와 바인딩 값 로그는 학습용 설정이다. 운영 환경에서는 테이블을 자동으로 지우는 `create`를 쓰면 안 되고(보통 `validate`나 `none`과 별도 마이그레이션 도구를 쓴다), 바인딩 값 로그는 개인정보가 그대로 남을 수 있어 끈다.

---

## 4. Member 엔티티 만들기

`com.example.jpa.member` 패키지에 `Member`를 만든다. 시리즈 내내 이 모양을 기준으로 필드를 조금씩 추가해 나간다.

```java
package com.example.jpa.member;

import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;

@Entity
public class Member {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;
    private String email;
    private Integer age;

    protected Member() {
    }

    public Member(String name, String email, Integer age) {
        this.name = name;
        this.email = email;
        this.age = age;
    }

    public void changeName(String name) {
        this.name = name;
    }

    public Long getId() {
        return id;
    }

    public String getName() {
        return name;
    }

    public String getEmail() {
        return email;
    }

    public Integer getAge() {
        return age;
    }
}
```

각 애노테이션과 설계 선택의 의미는 다음과 같다.

- `@Entity`: 이 클래스가 JPA가 관리하는 엔티티라는 표시다. 테이블 이름은 따로 지정하지 않으면 클래스 이름에서 정해진다.
- `@Id`: 기본 키에 해당하는 필드다. `@Id`를 **필드**에 붙였기 때문에 Hibernate는 getter가 아니라 필드에 직접 접근해 값을 읽고 쓴다(필드 접근 방식).
- `@GeneratedValue(strategy = GenerationType.IDENTITY)`: 기본 키 값을 애플리케이션이 정하지 않고, 데이터베이스의 자동 증가 기능에 맡긴다. 5장에서 이 선택이 INSERT 시점에 어떤 영향을 주는지 본다.
- `protected Member() {}`: JPA가 사용할 기본 생성자다. 6장에서 이유를 설명한다.
- setter 없음: 이름 변경처럼 허용할 변경만 `changeName` 같은 의도가 드러나는 메서드로 연다. 아무 곳에서나 값을 바꿀 수 없으니, 엔티티가 언제 바뀌는지 추적하기 쉽다.

`Integer age`처럼 래퍼 타입을 쓴 것은 나이를 입력하지 않은 회원을 `null`로 표현하기 위해서다. `int`로 선언하면 값이 없을 때도 `0`이 들어가서 "나이 0"과 "나이 모름"을 구분할 수 없다.

같은 패키지에 저장소 인터페이스도 만든다.

```java
package com.example.jpa.member;

import org.springframework.data.jpa.repository.JpaRepository;

public interface MemberRepository extends JpaRepository<Member, Long> {
}
```

### 4.1 애플리케이션을 띄우면 테이블이 만들어진다

`ddl-auto: create` 설정 덕분에 애플리케이션(또는 테스트)이 시작될 때 Hibernate가 `Member` 매핑을 읽고 DDL을 실행한다. 로그에는 다음과 같은 SQL이 찍힌다.

```sql
    drop table if exists member cascade

    create table member (
        age integer,
        id bigint generated by default as identity,
        email varchar(255),
        name varchar(255),
        primary key (id)
    )
```

`Long id`는 `bigint`, `String`은 `varchar(255)`, `Integer`는 `integer`로 매핑되었다. `id`에는 `generated by default as identity`가 붙었는데, 이것이 H2에서 "값을 넣지 않으면 데이터베이스가 자동 증가 값을 채운다"는 뜻이다. `IDENTITY` 전략을 고른 결과다.

열 순서가 필드 선언 순서와 다른 것은 신경 쓰지 않아도 된다. Hibernate가 내부 규칙에 따라 정렬해 출력할 뿐이고, 동작에는 영향이 없다.

---

## 5. 회원 저장하기

이제 회원을 저장해 본다. 시리즈의 예제는 웹 화면 없이 **테스트 클래스**에서 실행한다. `src/test/java/com/example/jpa/member`에 테스트를 만든다.

먼저 1편에서 본 `EntityManager`로 직접 저장한다. Spring Data JPA가 결국 이 코드를 호출한다는 점을 눈으로 확인하기 위해서다.

```java
package com.example.jpa.member;

import jakarta.persistence.EntityManager;
import jakarta.persistence.PersistenceContext;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.transaction.annotation.Transactional;

import static org.assertj.core.api.Assertions.assertThat;

@SpringBootTest
@Transactional
class MemberSaveTest {

    @PersistenceContext
    EntityManager em;

    @Autowired
    MemberRepository memberRepository;

    @Test
    void persistWithEntityManager() {
        Member member = new Member("kim", "kim@example.com", 20);

        System.out.println("=== persist 호출 전, id = " + member.getId());
        em.persist(member);
        System.out.println("=== persist 호출 후, id = " + member.getId());

        assertThat(member.getId()).isNotNull();
    }

    @Test
    void saveWithRepository() {
        Member member = new Member("lee", "lee@example.com", 25);

        Member saved = memberRepository.save(member);

        assertThat(saved).isSameAs(member);
        assertThat(saved.getId()).isNotNull();
    }
}
```

테스트에 붙은 애노테이션의 역할은 다음과 같다.

| 애노테이션 | 역할 |
| --- | --- |
| `@SpringBootTest` | 실제 애플리케이션처럼 스프링 컨테이너 전체를 띄운다. `application.yml`도 그대로 적용된다 |
| `@Transactional` | 각 테스트 메서드를 트랜잭션 안에서 실행하고, 끝나면 **롤백**한다 |
| `@PersistenceContext` | 현재 트랜잭션에 맞는 `EntityManager`를 주입한다 |

테스트의 `@Transactional`은 기본적으로 커밋하지 않고 롤백한다는 점을 기억해 두자. 테스트끼리 데이터가 섞이지 않게 해 주는 장치인데, 뒤에서 보듯 이 때문에 "SQL이 아예 안 나가는" 상황도 생긴다.

### 5.1 INSERT 로그 읽기

`persistWithEntityManager`를 실행하면 콘솔에 다음 순서로 로그가 찍힌다.

```
=== persist 호출 전, id = null
    insert 
    into
        member
        (age, email, name, id) 
    values
        (?, ?, ?, default)
binding parameter (1:INTEGER) <- [20]
binding parameter (2:VARCHAR) <- [kim@example.com]
binding parameter (3:VARCHAR) <- [kim]
=== persist 호출 후, id = 1
```

실제 로그에는 앞에 시각, 스레드, 로거 이름이 붙지만 여기서는 생략했다. 읽을 것은 세 가지다.

1. INSERT 문은 개발자가 쓰지 않았다. Hibernate가 `Member`의 매핑 정보를 보고 만들었다.
2. `?` 자리에 들어간 실제 값은 `binding parameter` 줄로 확인할 수 있다. `org.hibernate.orm.jdbc.bind: trace` 설정 덕분이다.
3. `id` 자리에는 값 대신 `default`가 들어갔고, **`persist` 호출 전에는 `null`이던 id가 호출 직후 `1`이 되었다.**

`saveWithRepository`를 실행해도 같은 모양의 INSERT가 나간다. 1편에서 본 대로 `save`가 새 엔티티에 대해 `em.persist`를 호출하기 때문이다. `save`가 넘겨받은 객체를 그대로 돌려준다는 것도 `isSameAs` 검증으로 확인할 수 있다. `save`의 내부 동작은 다음 글에서 더 자세히 본다.

---

## 6. 왜 persist를 호출하자마자 INSERT가 나가는가

3번 관찰이 이번 글에서 가장 중요한 부분이다. 사실 JPA의 기본 동작은 "`persist`를 호출하면 바로 INSERT"가 **아니다.**

`persist`는 원래 엔티티를 **영속성 컨텍스트**에 등록하는 일만 한다. 1편에서 잠깐 본 영속성 컨텍스트는 `EntityManager`가 엔티티를 보관하는 장소다. SQL은 모아 두었다가 트랜잭션이 커밋되기 직전처럼 정해진 시점에 한꺼번에 보낸다. 이 "모아 두었다가 보내는 시점"을 **flush**라고 하고, 이 방식을 **쓰기 지연(write-behind)** 이라고 부른다. flush는 8편에서 자세히 다룬다.

문제는 영속성 컨텍스트가 엔티티를 **기본 키로 구분해서 보관한다**는 점이다. 보관하려면 키, 즉 id 값이 있어야 한다.

| 전략 | id 값을 정하는 주체 | `persist` 시점에 id를 알 수 있나 | INSERT 시점 |
| --- | --- | --- | --- |
| 직접 할당 (`@GeneratedValue` 없음) | 애플리케이션 | 이미 알고 있다 | flush 때 |
| `SEQUENCE` | 데이터베이스 시퀀스 | 시퀀스 값을 먼저 조회해서 알 수 있다 | flush 때 |
| `IDENTITY` | 데이터베이스 자동 증가 | **INSERT를 해 봐야 안다** | **`persist` 즉시** |

`IDENTITY` 전략에서는 데이터베이스가 행을 넣는 순간에 id가 정해진다. Hibernate가 id를 알아내는 방법은 INSERT를 실행하고, 데이터베이스가 만든 키 값을 JDBC로 돌려받는 것뿐이다. 그래서 `IDENTITY`를 쓰는 엔티티는 쓰기 지연을 포기하고 `persist` 시점에 INSERT를 바로 실행한다. 로그에서 `persist 호출 전`과 `persist 호출 후` 사이에 INSERT가 끼어 있던 이유가 이것이다.

이 차이는 테스트에서도 드러난다. 만약 `Member`가 `SEQUENCE`나 직접 할당 방식이었다면, 위 테스트는 INSERT 로그 없이 끝날 수 있다. INSERT는 flush 때 나가는데, 테스트 트랜잭션은 커밋하지 않고 롤백으로 끝나므로 flush가 일어나지 않기 때문이다. 이런 경우 SQL을 눈으로 확인하려면 테스트 안에서 `em.flush()`를 직접 호출한다. 앞으로의 글에서 `em.flush()`가 자주 나오는 것은 이 때문이다.

---

## 7. 왜 기본 생성자가 필요한가

`Member`에는 쓰지 않을 것 같은 `protected Member() {}`가 있다. 지우면 Hibernate가 엔티티 객체를 만들어야 하는 시점에 "기본 생성자가 없다"는 취지의 오류를 낸다. 명세 위반이므로 동작을 기대하면 안 된다.

이유는 Hibernate가 데이터베이스에서 조회한 결과로 객체를 만드는 방식에 있다. 조회 쿼리 결과를 `Member`로 바꿀 때 Hibernate는 생성자에 어떤 인자를 넣어야 하는지 알지 못한다. 그래서 다음 순서로 객체를 만든다.

1. **인자 없는 생성자**로 빈 `Member` 객체를 만든다(리플렉션 사용).
2. 조회한 열 값을 필드에 하나씩 채워 넣는다(4장의 필드 접근 방식).

Jakarta Persistence 명세도 엔티티 클래스에 `public` 또는 `protected`인 인자 없는 생성자가 있어야 한다고 정하고 있다.

`public`이 아니라 `protected`로 둔 데는 이유가 두 가지 있다.

- **실수 방지**: 애플리케이션 코드에서 `new Member()`로 이름도 이메일도 없는 회원을 만들 수 없게 막는다. 회원은 `new Member("kim", "kim@example.com", 20)`처럼 필요한 값을 넣어서만 만들게 된다.
- **프록시 생성**: Hibernate는 지연 로딩을 위해 엔티티를 **상속한 프록시 클래스**를 만들기도 한다. 자식 클래스가 부모 생성자를 호출하려면 생성자가 `private`이면 안 된다.

같은 이유로 엔티티 클래스를 `final`로 선언하는 것도 피한다. 상속을 막으면 프록시를 만들 수 없다.

---

## 8. 정리

Spring Boot 4.x 프로젝트에 `spring-boot-starter-data-jpa`와 H2를 추가하고, `org.hibernate.SQL`과 `org.hibernate.orm.jdbc.bind` 로그를 켜서 Hibernate가 만드는 SQL과 바인딩 값을 볼 수 있게 했다. `Member` 엔티티에는 `@Entity`, `@Id`, `@GeneratedValue(strategy = GenerationType.IDENTITY)`를 붙였고, `ddl-auto: create`로 시작할 때 테이블이 만들어지는 것도 확인했다.

`em.persist`나 `memberRepository.save`를 호출하면 INSERT가 바로 나가고 id가 채워진다. 하지만 이것은 JPA의 일반적인 동작이 아니라 `IDENTITY` 전략의 특징이다. 영속성 컨텍스트는 엔티티를 id로 보관해야 하는데, `IDENTITY`는 INSERT를 해 봐야 id를 알 수 있어서 쓰기 지연을 포기한다. 다른 전략이라면 INSERT는 flush 때까지 미뤄지고, 롤백되는 테스트에서는 아예 나가지 않을 수도 있다.

엔티티에 `protected` 기본 생성자가 필요한 이유는 Hibernate가 조회 결과로 객체를 만들 때 빈 객체를 먼저 만든 뒤 필드를 채우기 때문이고, 프록시를 만들 때 상속을 사용하기 때문이다.

다음 글에서는 `JpaRepository`가 제공하는 기본 CRUD 메서드를 하나씩 호출하며, `SimpleJpaRepository` 안에서 어떤 `EntityManager` 호출과 SQL로 바뀌는지 따라가 본다.

---

참고:
- [Spring Boot Reference - SQL Databases](https://docs.spring.io/spring-boot/reference/data/sql.html)
- [Spring Data JPA Reference - Getting Started](https://docs.spring.io/spring-data/jpa/reference/jpa/getting-started.html)
- [Hibernate ORM User Guide - Identifier generators](https://docs.jboss.org/hibernate/orm/current/userguide/html_single/Hibernate_User_Guide.html#identifiers-generators)
- [Jakarta Persistence Specification](https://jakarta.ee/specifications/persistence/)
