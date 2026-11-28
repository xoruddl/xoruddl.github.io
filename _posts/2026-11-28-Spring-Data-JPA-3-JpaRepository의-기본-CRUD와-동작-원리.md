---
layout: post
title: "Spring Data JPA (3) - JpaRepository의 기본 CRUD와 동작 원리"
date: 2026-11-28 18:25:45 +0900
categories: ["Spring", "Spring Data JPA"]
tags: ["spring-data-jpa", "jpa", "hibernate", "jparepository", "simplejparepository", "crud", "transactional"]
---

2편에서 `MemberRepository`를 선언하고 `save`로 회원을 저장했다. 메서드를 하나도 쓰지 않은 인터페이스인데 `save`, `findById`, `deleteById` 같은 메서드를 바로 쓸 수 있었다.

이번 글에서는 이 기본 CRUD 메서드들을 하나씩 호출하면서, 1편에서 이름만 본 **`SimpleJpaRepository`** 안에서 각 메서드가 어떤 `EntityManager` 호출과 SQL로 바뀌는지 따라간다. 코드는 Spring Data JPA 4.0 버전의 `SimpleJpaRepository`를 읽기 쉽게 줄여서 인용한다.

---

## 1. 개요

이번 글에서 확인할 질문은 다음과 같다.

- `JpaRepository`에는 어떤 메서드가 어디서부터 내려오는가?
- `save`는 언제 INSERT이고 언제 SELECT가 추가로 나가는가?
- `findById`는 왜 `Optional`을 돌려주고, 왜 SELECT가 안 나갈 때도 있는가?
- `deleteById`는 왜 DELETE 전에 SELECT를 하는가?
- 기본 CRUD 메서드에는 트랜잭션이 어떻게 걸려 있는가?

---

## 2. JpaRepository는 여러 인터페이스를 쌓은 것이다

`JpaRepository`는 혼자 정의된 인터페이스가 아니라, Spring Data 공통 모듈의 인터페이스 여러 개를 상속한 결과다.

```
Repository<T, ID>                       ← 표시용 인터페이스(메서드 없음)
  ├─ CrudRepository<T, ID>              ← save, findById, count, delete ...
  │    └─ ListCrudRepository<T, ID>     ← 반환 타입을 Iterable 대신 List로
  └─ PagingAndSortingRepository<T, ID>  ← findAll(Sort), findAll(Pageable)
       └─ ListPagingAndSortingRepository<T, ID>

JpaRepository<T, ID>                    ← 위 List 계열 + JPA 전용 메서드
  extends ListCrudRepository, ListPagingAndSortingRepository, QueryByExampleExecutor
```

계층마다 담당하는 것이 다르다.

| 인터페이스 | 소속 | 대표 메서드 |
| --- | --- | --- |
| `Repository` | Spring Data Commons | 없음. "이 인터페이스는 저장소다"라는 표시 |
| `CrudRepository` | Spring Data Commons | `save`, `findById`, `existsById`, `count`, `deleteById` |
| `ListCrudRepository` | Spring Data Commons | `findAll()`이 `List`를 반환 |
| `PagingAndSortingRepository` | Spring Data Commons | `findAll(Sort)`, `findAll(Pageable)` |
| `JpaRepository` | Spring Data JPA | `flush`, `saveAndFlush`, `deleteAllInBatch`, `getReferenceById` |

위쪽 인터페이스들은 JPA를 모른다. MongoDB용 Spring Data를 써도 같은 `CrudRepository`를 쓴다. `flush`처럼 JPA에서만 의미가 있는 메서드만 `JpaRepository`에 따로 있다.

이 모든 인터페이스의 구현을 한 클래스가 맡는다. 그것이 `SimpleJpaRepository`다.

---

## 3. 예제 준비

2편의 `Member`, `MemberRepository`, `application.yml`을 그대로 쓴다. 테스트에는 `EntityManager`도 함께 주입한다.

```java
@SpringBootTest
@Transactional
class MemberRepositoryCrudTest {

    @PersistenceContext
    EntityManager em;

    @Autowired
    MemberRepository memberRepository;

    Member kim;

    @BeforeEach
    void setUp() {
        kim = memberRepository.save(new Member("kim", "kim@example.com", 20));
        memberRepository.save(new Member("lee", "lee@example.com", 25));
        memberRepository.save(new Member("park", "park@example.com", 30));

        em.flush();
        em.clear();
    }
}
```

`setUp`의 마지막 두 줄은 SQL을 눈으로 보기 위한 장치다. 이 시리즈에서 계속 쓰니 의미를 짚어 둔다.

- `em.flush()`: 영속성 컨텍스트에 모아 둔 변경을 지금 바로 SQL로 보낸다.
- `em.clear()`: 영속성 컨텍스트에 보관된 엔티티를 모두 비운다.

`clear`를 하지 않으면 다음 조회가 데이터베이스까지 가지 않고 보관된 엔티티를 그대로 돌려줄 수 있다. 그러면 "조회했는데 SELECT가 안 보이는" 상황이 된다. 5장에서 바로 이 현상을 본다. 테스트 메서드가 끝나면 `@Transactional` 때문에 모두 롤백된다.

---

## 4. save: isNew로 persist와 merge를 나눈다

`SimpleJpaRepository.save`의 코드는 다음과 같다.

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

`entityInformation`은 엔티티의 id 필드, 버전 필드 같은 메타 정보를 들고 있는 객체다. `isNew`가 `true`면 새 엔티티로 보고 `persist`, `false`면 이미 데이터베이스에 있는 엔티티로 보고 `merge`를 호출한다.

| 호출 | 하는 일 | 반환값 |
| --- | --- | --- |
| `persist(entity)` | 넘긴 객체 자체를 영속성 컨텍스트에 등록 | 넘긴 객체 그대로 |
| `merge(entity)` | 같은 id의 엔티티를 찾아(없으면 SELECT) 넘긴 객체의 값을 복사 | **영속성 컨텍스트가 관리하는 다른 객체** |

`merge`의 반환값이 넘긴 객체와 다를 수 있다는 점이 중요하다. 그래서 `save`를 쓸 때는 습관적으로 **반환값을 받아서 쓰는 것**이 안전하다.

```java
Member saved = memberRepository.save(member);   // 이후에는 saved를 사용
```

그러면 `isNew`는 무엇을 기준으로 판단할까? 이 질문은 7장에서 따로 다룬다. 기본 규칙만 먼저 말하면, **id가 `null`이면 새 엔티티**다. `Member`는 `Long id`에 `IDENTITY` 전략을 쓰므로 `new Member(...)`의 id는 항상 `null`이고, `save`는 항상 `persist`를 호출한다. 2편에서 본 INSERT가 그 결과다.

---

## 5. findById: em.find와 Optional

`findById`는 내부에서 `EntityManager.find`를 호출하고, 결과를 `Optional`로 감싼다.

```java
public Optional<T> findById(ID id) {
    return Optional.ofNullable(entityManager.find(getDomainClass(), id));
}
```

`em.find`는 해당 id의 행이 없으면 `null`을 돌려준다. Spring Data는 이 `null`을 그대로 넘기지 않고 `Optional`로 감싸서, 호출하는 쪽이 "없을 수도 있다"는 사실을 타입으로 알게 만든다.

```java
@Test
void findById() {
    Member found = memberRepository.findById(kim.getId())
            .orElseThrow(() -> new IllegalArgumentException("회원이 없습니다."));

    assertThat(found.getName()).isEqualTo("kim");
    assertThat(memberRepository.findById(999L)).isEmpty();
}
```

실행하면 SELECT가 두 번 나간다.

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
```

`m1_0`은 Hibernate가 붙인 테이블 별칭이다. 999번 회원은 없으므로 두 번째 조회는 빈 `Optional`이 된다.

### 5.1 SELECT가 안 나가는 경우

이번에는 `setUp`에서 `em.clear()`를 하지 않았다고 생각해 보자. 그러면 `findById`를 호출해도 SELECT가 나가지 않는다.

`em.find`는 데이터베이스에 가기 전에 **영속성 컨텍스트부터 확인한다.** 같은 트랜잭션에서 이미 `persist`했거나 조회한 엔티티가 있으면 그 객체를 바로 돌려준다. 이것을 영속성 컨텍스트의 **1차 캐시**라고 부른다. 1편에서 같은 id로 두 번 `find`하면 같은 인스턴스가 나온다고 한 것도 이 때문이다.

```java
Member a = memberRepository.findById(kim.getId()).get();  // SELECT 실행
Member b = memberRepository.findById(kim.getId()).get();  // SELECT 없음, 1차 캐시에서 반환

assertThat(a).isSameAs(b);
```

1차 캐시는 트랜잭션(정확히는 영속성 컨텍스트) 하나 안에서만 유효하다. 애플리케이션 전체가 공유하는 캐시가 아니다.

`JpaRepository`에는 `getReferenceById`라는 비슷한 메서드도 있다. 이 메서드는 `em.getReference`를 호출해서 SELECT 없이 **프록시** 객체를 먼저 돌려준다.

---

## 6. findAll과 count: JPQL 문자열로 조회한다

`findAll()`과 `count()`는 id 하나로 찾는 것이 아니라 테이블 전체가 대상이다. 이때 `SimpleJpaRepository`는 **JPQL**이라는 객체 지향 쿼리를 만들어 실행한다. JPQL은 5편에서 자세히 다루고, 여기서는 "테이블이 아니라 엔티티를 대상으로 쓰는 쿼리 언어"라고만 알아 두자.

```java
@Test
void findAllAndCount() {
    List<Member> members = memberRepository.findAll();
    long count = memberRepository.count();

    assertThat(members).hasSize(3);
    assertThat(count).isEqualTo(3);
}
```

`findAll()`이 실행하는 SQL은 조건이 없는 SELECT다.

```sql
    select
        m1_0.id,
        m1_0.age,
        m1_0.email,
        m1_0.name 
    from
        member m1_0
```

`count()`는 Spring Data JPA 내부에서 `select count(*) from Member x` 형태의 JPQL을 만들고, Hibernate가 이것을 SQL로 바꾼다.

```sql
    select
        count(*) 
    from
        member m1_0
```

JPQL의 `Member`는 테이블 이름이 아니라 **엔티티 이름**이다. Hibernate가 매핑 정보를 보고 실제 테이블 `member`로 번역한다. 이 "엔티티 기준 쿼리 → SQL" 번역이 4편 쿼리 메서드와 5편 `@Query`의 기초가 된다.

`findAll()`은 이름 그대로 **모든 행**을 가져온다. 학습용 데이터 3건이면 괜찮지만, 실제 테이블에 수십만 건이 있으면 메모리를 크게 차지한다. 실무에서는 페이징을 사용한다.

---

## 7. deleteById: 먼저 조회하고 지운다

`deleteById`의 코드는 생각보다 단순하다. 조회해서 있으면 지운다.

```java
@Transactional
public void deleteById(ID id) {
    findById(id).ifPresent(this::delete);
}

@Transactional
public void delete(T entity) {
    if (entityInformation.isNew(entity)) {
        return;
    }
    if (entityManager.contains(entity)) {
        entityManager.remove(entity);
        return;
    }
    // 영속성 컨텍스트에 없는 객체면 조회 후 merge해서 지운다 (생략)
}
```

JPA의 `em.remove`는 **영속성 컨텍스트가 관리하는 엔티티**만 지울 수 있다. 그래서 id만 받은 `deleteById`는 먼저 `findById`로 엔티티를 영속성 컨텍스트에 올린 뒤 `remove`를 호출한다. 이런 구조 때문에 SQL이 두 번 나간다.

```java
@Test
void deleteById() {
    memberRepository.deleteById(kim.getId());
    em.flush();

    assertThat(memberRepository.count()).isEqualTo(2);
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

    delete 
    from
        member 
    where
        id=?
```

여기서 살펴볼 점이 두 가지 있다.

- **DELETE는 `remove` 시점이 아니라 flush 시점에 나간다.** 2편의 INSERT와 달리 DELETE는 쓰기 지연 대상이다. 테스트에서 `em.flush()`를 지우면 DELETE 로그 없이 롤백으로 끝날 수도 있다. 다만 위 테스트처럼 `count()` 같은 JPQL 쿼리를 실행하면, Hibernate는 쿼리 결과가 정확하도록 쿼리 직전에 자동으로 flush하기도 한다.
- **없는 id를 지우면 아무 일도 일어나지 않는다.** `findById`가 빈 `Optional`을 돌려주므로 `delete`가 호출되지 않는다. Spring Data JPA 3.0 이전 버전에서는 이 경우 `EmptyResultDataAccessException`을 던졌기 때문에, 예전 글에서는 다른 설명을 볼 수 있다.

---

## 8. isNew의 판단 기준과 merge가 부르는 SELECT

4장에서 미뤄 둔 `isNew`의 규칙을 정리하면 다음과 같다. Spring Data JPA는 위에서부터 차례로 확인한다.

| 순서 | 조건 | 새 엔티티로 보는 경우 |
| --- | --- | --- |
| 1 | 엔티티가 `Persistable` 인터페이스를 구현 | 엔티티의 `isNew()`가 `true`를 반환할 때 |
| 2 | 래퍼 타입(`Long`, `Integer` 등) `@Version` 필드가 있음 | 버전 값이 `null`일 때 |
| 3 | 그 외 | id가 `null`일 때 (기본 타입 `long` id라면 `0`일 때) |

`Member`처럼 id를 데이터베이스가 만드는 엔티티는 3번 규칙으로 문제없이 동작한다. 문제는 **id를 애플리케이션이 직접 정하는 엔티티**다. 예를 들어 쿠폰 코드를 기본 키로 쓰는 엔티티를 생각해 보자. 이 절에서만 쓰는 예제다.

```java
@Entity
public class Coupon {

    @Id
    private String code;      // @GeneratedValue 없음: 직접 할당

    private int discount;

    protected Coupon() {
    }

    public Coupon(String code, int discount) {
        this.code = code;
        this.discount = discount;
    }
}
```

`new Coupon("WELCOME", 1000)`을 `save`하면 id인 `code`가 이미 `"WELCOME"`으로 채워져 있다. id가 `null`이 아니므로 `isNew`는 `false`가 되고, `save`는 `persist`가 아니라 `merge`를 호출한다.

`merge`는 "이미 있는 엔티티에 값을 덮어쓰는" 연산이므로, 먼저 그 엔티티를 찾아야 한다. 영속성 컨텍스트에 없으니 데이터베이스를 조회하고, 행이 없으면 그제야 새 엔티티로 등록한다. 결과적으로 새 쿠폰 하나를 저장하는데 SQL이 두 번 나간다.

```sql
    select
        c1_0.code,
        c1_0.discount 
    from
        coupon c1_0 
    where
        c1_0.code=?

    insert 
    into
        coupon
        (discount, code) 
    values
        (?, ?)
```

데이터가 많지 않을 때는 티가 나지 않지만, 대량으로 저장할 때는 건마다 불필요한 SELECT가 붙는다. 해결 방법은 `isNew` 판단을 직접 알려 주는 것이다.

### 8.1 Persistable로 새 엔티티 여부를 직접 알려 주기

표의 1번 규칙을 사용한다. 엔티티가 `Persistable`을 구현하면 Spring Data JPA는 id 대신 엔티티의 `isNew()`를 믿는다.

```java
@Entity
public class Coupon implements Persistable<String> {

    @Id
    private String code;

    private int discount;

    @Transient
    private boolean isNew = true;

    protected Coupon() {
    }

    public Coupon(String code, int discount) {
        this.code = code;
        this.discount = discount;
    }

    @Override
    public String getId() {
        return code;
    }

    @Override
    public boolean isNew() {
        return isNew;
    }

    @PostPersist
    @PostLoad
    void markNotNew() {
        this.isNew = false;
    }
}
```

- `@Transient`: 이 필드는 테이블 열과 매핑하지 않는다는 뜻이다.
- 새로 만든 객체는 `isNew = true`이므로 `save`가 `persist`를 호출하고, SELECT 없이 INSERT만 나간다.
- `@PostPersist`, `@PostLoad`는 JPA가 저장 직후, 조회 직후에 호출하는 콜백이다. 이미 저장되었거나 조회해 온 엔티티는 `false`가 된다.

`@Version` 필드를 래퍼 타입으로 두는 2번 규칙으로도 같은 효과를 낼 수 있다.

---

## 9. SimpleJpaRepository에 걸린 @Transactional

지금까지 인용한 코드에는 `@Transactional`이 붙어 있었다. 클래스 선언부를 보면 전체 구조가 보인다.

```java
@Repository
@Transactional(readOnly = true)
public class SimpleJpaRepository<T, ID> implements JpaRepositoryImplementation<T, ID> {

    public Optional<T> findById(ID id) { ... }        // 클래스의 readOnly = true 적용

    @Transactional
    public <S extends T> S save(S entity) { ... }     // 메서드의 @Transactional이 우선

    @Transactional
    public void deleteById(ID id) { ... }
}
```

클래스에는 `readOnly = true`, 데이터를 바꾸는 메서드에는 별도로 `@Transactional`이 붙어 있다. 메서드에 붙은 설정이 클래스 설정보다 우선한다.

| 메서드 종류 | 적용되는 설정 | 의미 |
| --- | --- | --- |
| `findById`, `findAll`, `count` 등 조회 | `@Transactional(readOnly = true)` | 읽기 전용 트랜잭션 |
| `save`, `delete`, `deleteById` 등 변경 | `@Transactional` | 일반 읽기·쓰기 트랜잭션 |

`readOnly = true`는 단순한 표시가 아니다. Spring 레퍼런스에 따르면 Hibernate와 함께 쓸 때 flush 모드가 `MANUAL`로 설정되어, 트랜잭션이 끝날 때 변경 감지를 건너뛴다. JDBC 드라이버에도 읽기 전용이라는 힌트가 전달된다.

이 설정에서 기억할 점은 두 가지다.

- **이미 트랜잭션이 있으면 거기에 참여한다.** 기본 전파 방식이 `REQUIRED`이기 때문이다. 이번 글의 테스트처럼 바깥에 `@Transactional`이 있으면, 각 메서드는 새 트랜잭션을 만들지 않고 테스트의 트랜잭션 하나를 함께 쓴다. 그래서 `save`한 엔티티를 `findById`가 1차 캐시에서 꺼낼 수 있었다.
- **바깥 트랜잭션이 없으면 메서드마다 트랜잭션이 따로 열리고 닫힌다.** 이때는 `findById`로 받은 엔티티의 값을 바꿔도 이미 트랜잭션이 끝난 뒤라 저장되지 않는다. 그래서 여러 저장소 호출을 묶어야 하는 서비스 계층 메서드에는 직접 `@Transactional`을 붙인다.

한 가지 더 있다. 이 설정은 `SimpleJpaRepository`가 **구현한** 메서드에만 적용된다. 다음 글에서 `MemberRepository`에 직접 선언할 쿼리 메서드에는 기본 트랜잭션 설정이 붙지 않는다. Spring Data JPA 레퍼런스도 선언한 쿼리 메서드를 트랜잭션 안에서 실행하려면 저장소 인터페이스에 `@Transactional`을 붙이라고 안내한다.

---

## 10. 정리

`JpaRepository`는 `CrudRepository`, `PagingAndSortingRepository` 같은 Spring Data 공통 인터페이스에 JPA 전용 메서드를 더한 것이고, 이 모든 메서드의 구현은 `SimpleJpaRepository`가 맡는다. `save`는 `isNew` 판단으로 `persist`와 `merge`를 나누고, `findById`는 `em.find` 결과를 `Optional`로 감싸며, `findAll`과 `count`는 JPQL을 만들어 실행한다. `deleteById`는 엔티티를 먼저 조회한 뒤 `remove`하고, DELETE는 flush 시점에 나간다.

`isNew`는 기본적으로 id가 `null`인지로 판단한다. id를 직접 할당하는 엔티티는 항상 "새 엔티티가 아니다"로 판단되어 `merge`가 호출되고, 저장할 때마다 SELECT가 추가로 나간다. 이때는 `Persistable`을 구현하거나 래퍼 타입 `@Version`을 두어 새 엔티티 여부를 정확히 알려 준다.

`SimpleJpaRepository`는 클래스에 `@Transactional(readOnly = true)`, 변경 메서드에 `@Transactional`이 붙어 있어 바깥 트랜잭션이 있으면 참여하고, 없으면 메서드 단위로 트랜잭션을 연다. 조회 결과가 1차 캐시에서 나오는지, 변경이 저장되는지는 결국 이 트랜잭션 범위에 달려 있다.

---

참고:
- [Spring Data JPA Reference - Persisting Entities](https://docs.spring.io/spring-data/jpa/reference/jpa/entity-persistence.html)
- [Spring Data JPA Reference - Transactionality](https://docs.spring.io/spring-data/jpa/reference/jpa/transactions.html)
- [Spring Data JPA - SimpleJpaRepository 소스 코드](https://github.com/spring-projects/spring-data-jpa/blob/main/spring-data-jpa/src/main/java/org/springframework/data/jpa/repository/support/SimpleJpaRepository.java)
- [Hibernate ORM User Guide - Persistence Context](https://docs.jboss.org/hibernate/orm/current/userguide/html_single/Hibernate_User_Guide.html#pc)
- [Jakarta Persistence Specification](https://jakarta.ee/specifications/persistence/)
