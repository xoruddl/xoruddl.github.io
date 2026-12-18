---
layout: post
title: "Spring Data JPA (9) - @Transactional과 영속성 컨텍스트의 범위"
date: 2026-12-18 18:25:51 +0900
categories: ["Spring", "Spring Data JPA"]
tags: ["spring-data-jpa", "jpa", "hibernate", "transactional", "persistence-context", "osiv"]
---
영속성 컨텍스트가 1차 캐시, 동일성 보장, 쓰기 지연, 변경 감지를 제공한다는 것을 봤다. 그런데 이 기능은 모두 "같은 영속성 컨텍스트 안에서"라는 조건이 붙는다. 그렇다면 영속성 컨텍스트는 언제 만들어지고 언제 사라질까.

Spring에서 그 답은 `@Transactional`에 있다. 이번 글에서는 `@Transactional`이 붙은 메서드를 호출할 때 내부에서 무슨 일이 일어나는지 따라가고, 트랜잭션 밖에서는 무엇이 달라지는지, `readOnly = true`가 실제로 무엇을 바꾸는지, 그리고 Spring Boot의 OSIV 설정까지 정리한다.

---

## 1. 개요

Spring에서 JPA를 쓸 때의 기본 규칙은 한 문장으로 요약된다. **영속성 컨텍스트의 생존 범위는 트랜잭션의 범위와 같다.** 트랜잭션이 시작될 때 `EntityManager`(와 그 안의 영속성 컨텍스트)가 만들어지고, 트랜잭션이 끝날 때 닫힌다.

이 규칙을 알면 "왜 서비스 밖에서는 변경이 반영되지 않는지", "왜 같은 ID를 조회했는데 다른 객체가 나오는지" 같은 상황을 설명할 수 있다.

예제는 지금까지처럼 테스트 클래스에서 실행하되, 트랜잭션 유무를 비교하기 위해 일부 테스트는 `@Transactional` 없이 작성한다.

---

## 2. @Transactional 메서드를 호출하면 일어나는 일

### 2.1 트랜잭션 프록시가 호출을 가로챈다

`@Transactional`이 붙은 빈을 다른 빈에 주입하면, 실제로 주입되는 것은 원래 객체가 아니라 Spring이 만든 **프록시(proxy)** 다. 1편에서 본 저장소 프록시와 같은 원리로, 메서드 호출을 가로채 앞뒤에 추가 작업을 끼워 넣는 대리 객체다.

8편의 `MemberService.rename`을 호출하면 흐름은 다음과 같다.

```
호출부
  │ memberService.rename(1L, "lee")
  ▼
MemberService 프록시 (TransactionInterceptor)
  │ 1. JpaTransactionManager에게 트랜잭션 시작 요청
  │    → 새 EntityManager 생성 (영속성 컨텍스트 생성)
  │    → DB 커넥션을 얻어 트랜잭션 시작
  │    → EntityManager를 현재 스레드에 바인딩
  ▼
실제 MemberService.rename 실행
  │ findById → changeName
  ▼
MemberService 프록시
  │ 2. 정상 종료면 커밋 요청
  │    → flush (변경 감지 → UPDATE)
  │    → DB 커밋
  │ 3. EntityManager 닫기 (영속성 컨텍스트 종료)
  ▼
호출부로 반환
```

Spring Boot에서 JPA를 사용하면 트랜잭션 매니저로 `JpaTransactionManager`가 등록된다. 이 매니저가 트랜잭션을 시작할 때 `EntityManagerFactory`에서 새 `EntityManager`를 만들고, 트랜잭션 동기화 저장소(`TransactionSynchronizationManager`)를 통해 **현재 스레드에 묶어 둔다.** 같은 스레드에서 실행되는 코드는 트랜잭션이 끝날 때까지 이 `EntityManager`를 공유한다.

예외가 발생해 롤백되는 경우에는 flush 없이 롤백하고, 마찬가지로 `EntityManager`를 닫는다. Spring의 기본 규칙에서 롤백 대상은 런타임 예외(`RuntimeException`)와 `Error`이고, 체크 예외는 기본적으로 커밋된다.

### 2.2 주입받은 EntityManager는 진짜가 아니다

지금까지 테스트에서 `@PersistenceContext EntityManager em`으로 `EntityManager`를 주입받았다. 그런데 2.1에서 `EntityManager`는 트랜잭션마다 새로 만들어진다고 했다. 테스트 클래스나 저장소 같은 싱글톤 빈에 주입된 `em` 필드 하나가 어떻게 트랜잭션마다 다른 `EntityManager`가 될 수 있을까.

답은 주입된 객체도 **프록시**라는 것이다. Spring이 주입하는 것은 **공유 EntityManager 프록시(shared EntityManager)** 이고, 이 프록시는 메서드가 호출될 때마다 다음 일을 한다.

1. 현재 스레드에 바인딩된 트랜잭션의 `EntityManager`가 있는지 찾는다.
2. 있으면 그 `EntityManager`에 호출을 그대로 넘긴다.
3. 없으면(트랜잭션 밖이면) 4장에서 볼 별도 규칙으로 처리한다.

```java
System.out.println(em.getClass());
// 직접 만든 적 없는 프록시 클래스 이름이 출력된다
```

덕분에 `EntityManager` 자체는 스레드 안전하지 않지만, 공유 프록시는 여러 스레드가 동시에 사용해도 된다. 각 스레드의 호출이 그 스레드의 트랜잭션에 묶인 진짜 `EntityManager`로 따로 전달되기 때문이다. `SimpleJpaRepository`가 가진 `EntityManager`도 같은 공유 프록시다.

---

## 3. 영속성 컨텍스트의 범위는 트랜잭션이다

### 3.1 같은 트랜잭션이면 같은 영속성 컨텍스트

`@Transactional` 테스트 메서드 안에서는 테스트 메서드 전체가 하나의 트랜잭션이다. 그래서 저장소를 여러 번 호출해도 모두 같은 영속성 컨텍스트를 사용하고, 같은 ID는 같은 인스턴스로 나온다. 7편에서 확인한 `a == b`가 이 경우다.

`SimpleJpaRepository`의 메서드에도 `@Transactional`이 붙어 있지만, 기본 전파 속성이 `REQUIRED`(이미 진행 중인 트랜잭션이 있으면 거기에 참여)이므로 새 트랜잭션을 만들지 않고 바깥 트랜잭션에 합류한다.

### 3.2 트랜잭션이 없으면 호출마다 영속성 컨텍스트가 다르다

이번에는 테스트에서 `@Transactional`을 빼고 같은 실험을 해 본다.

```java
@SpringBootTest
class NoTransactionTest {

    @Autowired
    MemberRepository memberRepository;

    @AfterEach
    void cleanUp() {
        memberRepository.deleteAll(); // 롤백되지 않으므로 직접 정리한다
    }

    @Test
    void 트랜잭션_밖에서는_조회할_때마다_다른_인스턴스() {
        Member saved = memberRepository.save(new Member("kim", "kim@example.com", 20));

        Member a = memberRepository.findById(saved.getId()).orElseThrow();
        Member b = memberRepository.findById(saved.getId()).orElseThrow();

        assertThat(a).isNotSameAs(b);
    }
}
```

로그에는 SELECT가 두 번 나간다. 바깥 트랜잭션이 없으므로 `findById` 호출 하나하나가 `SimpleJpaRepository`의 `@Transactional`로 **각자의 트랜잭션**을 열고 닫는다. 트랜잭션이 다르니 영속성 컨텍스트도 다르고, 1차 캐시와 동일성 보장이 호출 사이에 이어지지 않는다. 반환된 `a`와 `b`는 트랜잭션이 끝나는 순간 준영속 상태가 된다.

`@Transactional`이 없는 테스트는 롤백되지 않고 실제로 커밋된다는 점도 주의하자. 그래서 위 예제는 `@AfterEach`에서 데이터를 직접 지운다.

변경 감지도 같은 이유로 동작하지 않는다.

```java
@Test
void 트랜잭션_밖에서는_변경_감지가_없다() {
    Member saved = memberRepository.save(new Member("kim", "kim@example.com", 20));

    Member member = memberRepository.findById(saved.getId()).orElseThrow();
    member.changeName("lee");   // member는 이미 준영속 → UPDATE 없음

    Member reloaded = memberRepository.findById(saved.getId()).orElseThrow();
    assertThat(reloaded.getName()).isEqualTo("kim");
}
```

그래서 "조회 → 수정"은 반드시 하나의 트랜잭션 안에서 해야 한다. 8편의 `MemberService.rename`처럼 서비스 메서드에 `@Transactional`을 붙이는 것이 일반적인 구조다.

---

## 4. 트랜잭션 밖에서 EntityManager를 쓰면

공유 EntityManager 프록시는 트랜잭션이 없을 때 호출 종류에 따라 다르게 동작한다.

| 호출                                          | 트랜잭션 밖에서의 동작                                              |
| --------------------------------------------- | ------------------------------------------------------------------- |
| `persist`, `merge`, `remove`, `flush` | `TransactionRequiredException` 발생                               |
| `find`, JPQL 조회                           | 임시 `EntityManager`를 만들어 실행하고 바로 닫는다. 결과는 준영속 |

3.2의 `NoTransactionTest`에 `@PersistenceContext EntityManager em`을 추가로 주입했다고 가정하고 확인해 보자.

```java
@Test
void 트랜잭션_없이_persist하면_예외() {
    assertThatThrownBy(() -> em.persist(new Member("kim", "kim@example.com", 20)))
        .isInstanceOf(TransactionRequiredException.class);
}
```

변경 작업을 막는 이유는 쓰기 지연 때문이다. 트랜잭션이 없으면 flush할 커밋 시점이 없으므로, `persist`한 내용이 언제 DB에 반영될지 보장할 수 없다. 조회는 허용하지만, 영속성 컨텍스트가 호출 직후 닫히므로 결과 엔티티는 관리되지 않는다.

`memberRepository.save(...)`가 트랜잭션 없이도 동작했던 것은 `SimpleJpaRepository`의 `save`에 `@Transactional`이 붙어 있어 메서드 안에서 트랜잭션을 직접 열기 때문이다.

---

## 5. 전파 속성에 따라 영속성 컨텍스트도 달라진다

트랜잭션이 중첩되면 영속성 컨텍스트도 전파 속성을 따라간다.

| 전파 속성             | 트랜잭션                              | 영속성 컨텍스트                          |
| --------------------- | ------------------------------------- | ---------------------------------------- |
| `REQUIRED` (기본값) | 진행 중인 트랜잭션에 참여             | 바깥과 같은 것을 공유                    |
| `REQUIRES_NEW`      | 바깥 트랜잭션을 잠시 멈추고 새로 시작 | 새 `EntityManager`, 새 영속성 컨텍스트 |

`REQUIRES_NEW`로 실행한 메서드 안에서 조회한 엔티티는, 같은 ID라도 바깥 트랜잭션의 엔티티와 다른 인스턴스다. 서로의 1차 캐시와 변경 사항도 공유하지 않는다. 로그 기록처럼 바깥 트랜잭션과 독립적으로 커밋해야 하는 작업에 쓰인다.

---

## 6. readOnly = true가 실제로 바꾸는 것

조회만 하는 서비스 메서드에는 흔히 `@Transactional(readOnly = true)`를 붙인다. 이름만 보면 "쓰기를 막는 옵션" 같지만, JPA 환경에서 실제로 바뀌는 것은 영속성 컨텍스트의 동작이다.

Spring Framework의 `HibernateJpaDialect`는 읽기 전용 트랜잭션을 시작할 때 다음 설정을 적용한다.

- Hibernate 세션의 flush 모드를 `MANUAL`로 바꾼다. 8편에서 봤듯이 `MANUAL`은 `flush()`를 직접 호출할 때만 flush하는 모드이므로, 커밋할 때도 자동 flush가 일어나지 않는다.
- 세션을 **기본 읽기 전용(default read-only)** 으로 설정한다. 이후 로딩되는 엔티티는 읽기 전용으로 관리되며, Hibernate는 읽기 전용 엔티티의 변경 감지를 하지 않는다. Hibernate 문서는 이 경우 스냅샷을 유지할 필요가 없어 메모리를 아낄 수 있다고 설명한다.

결과적으로 읽기 전용 트랜잭션 안에서 엔티티 값을 바꿔도 UPDATE가 나가지 않는다.

```java
@Service
public class MemberQueryService {

    private final MemberRepository memberRepository;

    public MemberQueryService(MemberRepository memberRepository) {
        this.memberRepository = memberRepository;
    }

    @Transactional(readOnly = true)
    public Member renameInReadOnly(Long memberId, String newName) {
        Member member = memberRepository.findById(memberId).orElseThrow();
        member.changeName(newName);   // 값은 바뀌지만
        return member;                // 커밋 시 flush가 없어 UPDATE는 나가지 않는다
    }
}
```

대량의 엔티티를 조회만 하는 화면에서는 flush와 스냅샷 비교 비용이 사라져 이득이 있다. 또 설정에 따라 JDBC 커넥션에도 읽기 전용 힌트가 전달될 수 있는데, 이 힌트를 어떻게 활용하는지는 데이터베이스와 드라이버마다 다르다.

`SimpleJpaRepository`가 클래스 수준에 `@Transactional(readOnly = true)`를 붙이고, `save`·`delete` 같은 변경 메서드에만 `@Transactional`을 다시 붙이는 것도 같은 이유다. 다만 바깥에 쓰기 트랜잭션이 이미 있으면 저장소 메서드는 그 트랜잭션에 참여하므로, 조회 메서드의 `readOnly`가 바깥 트랜잭션의 설정을 바꾸지는 않는다.

> `readOnly = true`는 "실수로 변경해도 반영되지 않게 하는" 안전장치이자 최적화 힌트다. 변경 자체를 금지하는 기능은 아니므로, 수정이 필요한 메서드에 붙이면 변경이 조용히 사라지는 버그가 된다.

---

## 7. 같은 클래스 안에서 호출하면 트랜잭션이 적용되지 않는다

트랜잭션은 프록시가 호출을 가로챌 때만 시작된다. 그런데 같은 클래스의 메서드가 자기 자신의 다른 메서드를 호출하면, 그 호출은 프록시를 거치지 않고 `this`로 바로 간다. 이를 **자기 호출(self-invocation)** 문제라고 한다.

```java
@Service
public class MemberService {

    public void renameAll(List<Long> ids, String newName) {   // @Transactional 없음
        for (Long id : ids) {
            rename(id, newName);   // this.rename → 프록시를 거치지 않는다
        }
    }

    @Transactional
    public void rename(Long memberId, String newName) {
        Member member = memberRepository.findById(memberId).orElseThrow();
        member.changeName(newName);
    }
    // 생성자, 필드 생략
}
```

외부에서 `renameAll`을 호출하면 `rename`의 `@Transactional`은 적용되지 않는다. `findById`는 저장소 자체의 트랜잭션으로 실행되고, 반환된 `member`는 곧바로 준영속이 되어 `changeName`이 반영되지 않는다. 바깥 메서드(`renameAll`)에 `@Transactional`을 붙이거나, 트랜잭션이 필요한 메서드를 별도 빈으로 분리해 해결한다.

---

## 8. OSIV: 영속성 컨텍스트를 요청 끝까지 연다

지금까지의 규칙은 "트랜잭션이 끝나면 영속성 컨텍스트도 닫힌다"였다. 그런데 Spring Boot 웹 애플리케이션의 기본 설정은 이 규칙을 조금 바꾼다. **OSIV(Open Session In View, Spring에서는 Open EntityManager In View)** 때문이다.

Spring Boot는 웹 애플리케이션에서 기본적으로 `OpenEntityManagerInViewInterceptor`를 등록한다. 이 인터셉터는 **HTTP 요청이 들어올 때 `EntityManager`를 만들어 스레드에 바인딩하고, 응답이 끝날 때 닫는다.** 그 사이에 시작되는 트랜잭션은 새 `EntityManager`를 만들지 않고 이미 열려 있는 것을 사용한다.

```
OSIV 켜짐 (기본값)
요청 시작 ─────────────────── 영속성 컨텍스트 ──────────────────── 응답 끝
            컨트롤러 → [ 서비스 트랜잭션 ] → 컨트롤러 → JSON 변환/뷰 렌더링

OSIV 꺼짐
            컨트롤러 → [ 서비스 트랜잭션 = 영속성 컨텍스트 ] → 컨트롤러 → ...
```

OSIV가 켜져 있으면 트랜잭션이 끝난 뒤 컨트롤러나 뷰에서도 엔티티가 영속성 컨텍스트에 남아 있다. 그래서 지연 로딩이 컨트롤러에서도 동작한다. 트랜잭션은 이미 끝났으므로 여기서 값을 바꿔도 flush되지는 않는다.

편리한 대신 대가가 있다. 요청이 끝날 때까지 영속성 컨텍스트가 열려 있고, 그 안에서 한 번 얻은 DB 커넥션도 응답이 끝날 때까지 붙잡고 있을 수 있다. 트래픽이 많으면 커넥션 풀이 부족해질 수 있고, 컨트롤러나 JSON 변환 중에 예상하지 못한 SQL이 나가기도 한다. 이런 이유로 Spring Boot는 이 값을 명시하지 않으면 시작할 때 `spring.jpa.open-in-view is enabled by default`로 시작하는 경고 로그를 남긴다.

끄려면 설정을 명시한다.

```yaml
spring:
  jpa:
    open-in-view: false
```

끄면 영속성 컨텍스트가 다시 트랜잭션 범위로 돌아온다. 이 경우 트랜잭션 밖에서 지연 로딩을 시도하면 `LazyInitializationException`이 발생하므로, 필요한 데이터를 서비스 계층에서 미리 조회해 두어야 한다. 그 방법은 fetch join과 DTO 조회에서 다룬다.

> 이 시리즈의 예제는 웹 요청 없이 테스트에서 실행하므로 OSIV가 적용되지 않는다. OSIV는 웹 요청을 처리하는 인터셉터라서, `@SpringBootTest`에서 서비스나 저장소를 직접 호출하면 지금까지 설명한 트랜잭션 범위 규칙이 그대로 적용된다.

---

## 9. 정리

Spring에서 `@Transactional` 메서드를 호출하면 프록시가 `JpaTransactionManager`로 트랜잭션을 시작하고, 이때 새 `EntityManager`(영속성 컨텍스트)를 만들어 현재 스레드에 바인딩한다. 주입받은 `EntityManager`는 이 스레드에 바인딩된 진짜 `EntityManager`로 호출을 넘기는 공유 프록시다. 커밋할 때 flush가 일어나고, 트랜잭션이 끝나면 `EntityManager`도 닫혀 엔티티는 준영속이 된다.

그래서 1차 캐시, 동일성 보장, 변경 감지는 트랜잭션 하나 안에서만 이어진다. 트랜잭션이 없으면 저장소 호출마다 영속성 컨텍스트가 달라지고, `persist` 같은 변경 작업은 예외가 난다. `readOnly = true`는 flush 모드를 `MANUAL`로 바꾸고 엔티티를 읽기 전용으로 관리해 변경 감지를 생략한다. 웹 애플리케이션에서는 기본으로 켜진 OSIV가 영속성 컨텍스트를 요청 끝까지 늘리므로, 커넥션 사용과 지연 로딩 위치를 고려해 켤지 끌지 정해야 한다.

---

참고:

- [Spring Framework Reference - Transaction Management](https://docs.spring.io/spring-framework/reference/data-access/transaction.html)
- [Spring Framework Reference - JPA (Shared EntityManager)](https://docs.spring.io/spring-framework/reference/data-access/orm/jpa.html)
- [Spring Data JPA Reference - Transactionality](https://docs.spring.io/spring-data/jpa/reference/jpa/transactions.html)
- [Hibernate ORM User Guide - Read-only entities](https://docs.jboss.org/hibernate/orm/current/userguide/html_single/Hibernate_User_Guide.html)
- [Jakarta Persistence Specification - Persistence Context Lifetime](https://jakarta.ee/specifications/persistence/)
- [Spring Boot Reference - SQL Databases (Open EntityManager in View)](https://docs.spring.io/spring-boot/reference/data/sql.html)
