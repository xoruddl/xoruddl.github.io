---
layout: post
title: "Spring Data JPA (6) - 페이징과 정렬, Page와 Slice의 차이"
date: 2026-12-15 18:25:48 +0900
categories: ["Spring", "Spring Data JPA"]
tags: ["spring-data-jpa", "jpa", "hibernate", "paging", "pageable", "sort", "slice"]
---

목록은 보통 "한 번에 20개씩" 같은 **페이지 단위**로 가져온다.

Spring Data JPA는 페이징과 정렬을 `Pageable`, `Sort`라는 파라미터 하나로 처리한다. 이번 글에서는 사용법과 함께, 반환 타입을 `Page`로 하느냐 `Slice`로 하느냐에 따라 **실행되는 SQL이 어떻게 달라지는지**를 로그로 비교한다.

---

## 1. 개요

이번 글에서 확인할 내용은 다음과 같다.

- `Sort`, `Pageable`, `PageRequest`의 역할
- 페이징 쿼리가 SQL의 어떤 구문으로 바뀌는가
- `Page`가 추가로 실행하는 count 쿼리
- `Slice`가 `size + 1`건을 가져오는 이유
- `@Query`와 페이징을 함께 쓸 때의 `countQuery`

---

## 2. 예제 데이터

이번 글에서는 페이지가 여러 장 나오도록 회원 다섯 명을 저장한다.

```java
@SpringBootTest
@Transactional
class MemberPagingTest {

    @PersistenceContext
    EntityManager em;

    @Autowired
    MemberRepository memberRepository;

    @BeforeEach
    void setUp() {
        memberRepository.save(new Member("kim", "kim@example.com", 20));
        memberRepository.save(new Member("lee", "lee@example.com", 25));
        memberRepository.save(new Member("park", "park@example.com", 30));
        memberRepository.save(new Member("choi", "choi@example.com", 35));
        memberRepository.save(new Member("jung", "jung@example.com", 40));
        em.flush();
        em.clear();
    }
}
```

---

## 3. Sort, Pageable, PageRequest

먼저 페이징에 쓰는 타입 세 가지를 정리한다.

| 타입 | 역할 | 만드는 방법 |
| --- | --- | --- |
| `Sort` | 정렬 기준. 어떤 속성을 어떤 방향으로 정렬할지 | `Sort.by(Sort.Direction.DESC, "age")` |
| `Pageable` | 페이징 요청을 표현하는 인터페이스. 페이지 번호, 크기, 정렬을 담는다 | 직접 구현하지 않고 `PageRequest` 사용 |
| `PageRequest` | `Pageable`의 기본 구현 | `PageRequest.of(0, 2, Sort.by(...))` |

```java
Sort sort = Sort.by(Sort.Direction.DESC, "age").and(Sort.by("name"));
Pageable pageable = PageRequest.of(0, 2, sort);   // 0번 페이지, 페이지당 2건
```

두 가지를 기억해 두자.

- **페이지 번호는 0부터 시작한다.** `PageRequest.of(0, 2)`가 첫 페이지다.
- **정렬 기준에는 엔티티 속성 이름을 쓴다.** `"age"`는 `Member`의 `age` 필드를 가리키고, 실제 열 이름으로 바꾸는 일은 Hibernate가 한다. 존재하지 않는 속성 이름을 넘기면 `PropertyReferenceException`이 난다. 정렬 값은 실행할 때 넘어오므로, 이 오류는 시작 시점이 아니라 **호출 시점**에 드러난다.

`Sort`만 받는 메서드도 선언할 수 있다.

```java
List<Member> members = memberRepository.findAll(Sort.by(Sort.Direction.DESC, "age"));
```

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
```

---

## 4. Page: 내용과 전체 개수를 함께 돌려준다

`MemberRepository`에 `Pageable`을 받고 `Page`를 반환하는 쿼리 메서드를 선언한다. 쿼리 메서드 규칙에 `Pageable` 파라미터를 하나 더 붙이면 된다.

```java
public interface MemberRepository extends JpaRepository<Member, Long> {

    Page<Member> findByAgeGreaterThanEqual(Integer age, Pageable pageable);
}
```

나이가 20살 이상인 회원을 나이 내림차순으로, 한 페이지에 2명씩 조회한다.

```java
@Test
void page() {
    PageRequest pageable = PageRequest.of(0, 2, Sort.by(Sort.Direction.DESC, "age"));

    Page<Member> page = memberRepository.findByAgeGreaterThanEqual(20, pageable);

    assertThat(page.getContent()).extracting(Member::getName).containsExactly("jung", "choi");
    assertThat(page.getTotalElements()).isEqualTo(5);
    assertThat(page.getTotalPages()).isEqualTo(3);
    assertThat(page.getNumber()).isEqualTo(0);
    assertThat(page.isFirst()).isTrue();
    assertThat(page.hasNext()).isTrue();
}
```

로그를 보면 **SQL이 두 번** 나간다. 첫 번째는 내용을 가져오는 쿼리다.

```sql
    select
        m1_0.id,
        m1_0.age,
        m1_0.email,
        m1_0.name 
    from
        member m1_0 
    where
        m1_0.age>=? 
    order by
        m1_0.age desc 
    fetch
        first ? rows only
```

두 번째는 전체 개수를 세는 **count 쿼리**다.

```sql
    select
        count(m1_0.id) 
    from
        member m1_0 
    where
        m1_0.age>=?
```

### 4.1 페이징은 SQL의 개수 제한 구문이 된다

내용 쿼리의 `fetch first ? rows only`는 "앞에서부터 ?건만 가져온다"는 표준 SQL 구문이고, H2 방언에서 이렇게 출력된다. MySQL처럼 다른 데이터베이스를 쓰면 Hibernate 방언이 `limit ?` 같은 그 데이터베이스의 문법으로 바꾼다. 데이터베이스마다 다른 페이징 문법을 개발자가 신경 쓰지 않아도 되는 것도 Hibernate가 SQL을 만들어 주기 때문이다.

두 번째 페이지(`PageRequest.of(1, 2, ...)`)를 요청하면 건너뛸 행 수가 추가된다.

```sql
    order by
        m1_0.age desc 
    offset
        ? rows 
    fetch
        first ? rows only
```

`offset ?`에는 `페이지 번호 × 페이지 크기`인 2가, `fetch first ?`에는 페이지 크기 2가 들어간다. 첫 페이지에서 `offset`이 없었던 것은 건너뛸 행이 0개라 Hibernate가 생략했기 때문이다.

### 4.2 count 쿼리는 왜 필요한가

`Page`는 `getTotalElements()`(전체 건수)와 `getTotalPages()`(전체 페이지 수)를 제공한다. 화면 아래에 "1 2 3 다음"처럼 페이지 번호를 모두 보여 주려면 이 값이 필요하다. 그런데 내용 쿼리는 2건만 가져오므로 전체가 몇 건인지 알 수 없다. 그래서 Spring Data JPA는 같은 조건으로 count 쿼리를 한 번 더 실행한다. `count…By` 쿼리와 같은 방식이다.

`Page`가 제공하는 주요 메서드는 다음과 같다.

| 메서드 | 의미 | 예제 결과 |
| --- | --- | --- |
| `getContent()` | 현재 페이지의 내용 | jung, choi |
| `getNumber()` | 현재 페이지 번호(0부터) | 0 |
| `getSize()` | 요청한 페이지 크기 | 2 |
| `getTotalElements()` | 전체 건수 | 5 |
| `getTotalPages()` | 전체 페이지 수 | 3 |
| `isFirst()`, `isLast()` | 첫 페이지, 마지막 페이지인가 | true, false |
| `hasNext()` | 다음 페이지가 있는가 | true |

### 4.3 count 쿼리가 생략되는 경우

count 쿼리가 항상 나가는 것은 아니다. Spring Data는 내용 쿼리 결과만으로 전체 건수를 계산할 수 있으면 count 쿼리를 생략한다.

- **첫 페이지인데 가져온 건수가 페이지 크기보다 적을 때**: 전체가 그 건수뿐이다. 예를 들어 `PageRequest.of(0, 10)`으로 5건을 받았다면 전체는 5건이다.
- **마지막 페이지임이 확실할 때**: 내용이 1건 이상이고 페이지 크기보다 적으면, `offset + 가져온 건수`가 전체 건수다.

`PageRequest.of(0, 10, ...)`으로 테스트를 바꿔 실행해 보면, 로그에 count 쿼리 없이 내용 쿼리만 찍히는 것을 확인할 수 있다.

---

## 5. Slice: count 없이 다음 페이지 여부만 안다

모바일 앱의 "더 보기" 버튼이나 무한 스크롤에는 전체 건수가 필요 없다. 다음 페이지가 **있는지 없는지**만 알면 된다. 이럴 때 반환 타입을 `Slice`로 선언한다.

```java
Slice<Member> findSliceByAgeGreaterThanEqual(Integer age, Pageable pageable);
```

```java
@Test
void slice() {
    PageRequest pageable = PageRequest.of(0, 2, Sort.by(Sort.Direction.DESC, "age"));

    Slice<Member> slice = memberRepository.findSliceByAgeGreaterThanEqual(20, pageable);

    assertThat(slice.getContent()).extracting(Member::getName).containsExactly("jung", "choi");
    assertThat(slice.hasNext()).isTrue();
}
```

이번에는 SQL이 **한 번만** 나간다. count 쿼리가 없다.

```sql
    select
        m1_0.id,
        m1_0.age,
        m1_0.email,
        m1_0.name 
    from
        member m1_0 
    where
        m1_0.age>=? 
    order by
        m1_0.age desc 
    fetch
        first ? rows only
```

SQL 모양은 `Page`의 내용 쿼리와 같지만, 바인딩 로그를 보면 차이가 있다. `fetch first ?`에 들어가는 값이 페이지 크기 2가 아니라 **3**이다.

`Slice`는 다음 페이지가 있는지 알기 위해 **요청한 크기보다 1건 더** 가져온다. 3건이 돌아오면 "다음 페이지에 적어도 1건이 더 있다"는 뜻이므로 `hasNext()`가 `true`가 되고, 마지막 1건은 버리고 2건만 `getContent()`로 돌려준다. 2건 이하가 돌아오면 다음 페이지가 없다. count 쿼리 없이 한 번의 SQL로 다음 페이지 여부를 판단하는 방법이다.

`Slice`에는 `getTotalElements()`, `getTotalPages()`가 없다. 실제로 `Page`는 `Slice`를 상속한 인터페이스이고, 전체 개수와 관련된 메서드만 더 가지고 있다.

---

## 6. Page, Slice, List 비교

`Pageable`을 받는 메서드의 반환 타입을 `List`로 선언할 수도 있다. 이 경우 내용만 가져오고, 다음 페이지 여부도 알려 주지 않는다.

```java
List<Member> findListByAgeGreaterThanEqual(Integer age, Pageable pageable);
```

세 반환 타입을 비교하면 다음과 같다.

| 반환 타입 | 실행 SQL | 가져오는 행 수 | 알 수 있는 것 | 어울리는 화면 |
| --- | --- | --- | --- | --- |
| `Page<T>` | 내용 쿼리 + count 쿼리 | `size` | 내용, 전체 건수, 전체 페이지 수 | 페이지 번호가 있는 게시판 |
| `Slice<T>` | 내용 쿼리 | `size + 1` | 내용, 다음 페이지 여부 | 더 보기, 무한 스크롤 |
| `List<T>` | 내용 쿼리 | `size` | 내용 | 상위 n건만 보여 주는 화면 |

count 쿼리는 조건에 맞는 행을 모두 세야 하므로, 데이터가 많고 조건이 복잡하면 내용 쿼리보다 오래 걸리기도 한다. 전체 건수가 꼭 필요하지 않다면 `Slice`가 더 가볍다.

---

## 7. @Query와 페이징: countQuery

`@Query`에도 `Pageable`을 붙일 수 있다.

```java
@Query("select m from Member m where m.age >= :age")
Page<Member> findPageByAge(@Param("age") Integer age, Pageable pageable);
```

`Page`를 반환하려면 count 쿼리가 필요한데, 개발자는 내용 쿼리만 적었다. 이때 Spring Data JPA는 적힌 JPQL을 분석해서 `select m`을 `select count(m)`으로 바꾸는 식으로 count 쿼리를 **자동으로 만든다.** 정렬 조건도 `Pageable`의 `Sort`를 보고 쿼리 뒤에 `order by`를 붙인다.

단순한 쿼리는 이 자동 변환으로 충분하다. 하지만 쿼리가 복잡해지면 자동으로 만든 count 쿼리가 비효율적일 수 있다. 이럴 때는 `countQuery`로 count 쿼리를 직접 지정한다.

```java
@Query(
    value = "select m from Member m where m.age >= :age",
    countQuery = "select count(m) from Member m where m.age >= :age"
)
Page<Member> findPageByAgeWithCount(@Param("age") Integer age, Pageable pageable);
```

`countQuery`도 JPQL이므로 시작 시점에 검증된다.

네이티브 쿼리는 Spring Data JPA가 SQL을 분석하는 데 한계가 있어서, 복잡한 쿼리라면 `countQuery`를 함께 지정해야 한다.

```java
@NativeQuery(
    value = "select * from member where age >= :age",
    countQuery = "select count(*) from member where age >= :age"
)
Page<Member> findPageByAgeNative(@Param("age") Integer age, Pageable pageable);
```

### 7.1 @Query와 Sort

`@Query`에 `Sort`를 넘기면 Spring Data JPA는 정렬 조건을 쿼리 문자열 끝에 덧붙인다. 이때 기본적으로 **속성 경로만 허용**한다. `Sort.by("LENGTH(name)")`처럼 함수가 들어간 정렬은 외부 입력이 쿼리에 섞이는 통로가 될 수 있어 예외를 던진다. 함수 정렬이 꼭 필요하면 `JpaSort.unsafe("LENGTH(name)")`로 의도적으로 허용한다는 것을 드러내야 한다.

---

## 8. 실무에서 함께 알아 둘 것

### 8.1 컨트롤러에서 Pageable 받기

웹 애플리케이션에서는 `PageRequest`를 직접 만들지 않고, 컨트롤러 파라미터로 `Pageable`을 받는 경우가 많다. Spring Data의 웹 지원이 요청 파라미터를 `Pageable`로 바꿔 준다.

```java
@GetMapping("/members")
public Page<MemberResponse> list(Pageable pageable) {
    return memberRepository.findAll(pageable).map(MemberResponse::from);
}
```

`/members?page=0&size=20&sort=age,desc`로 요청하면 `PageRequest.of(0, 20, Sort.by(DESC, "age"))`와 같은 값이 들어온다. `MemberResponse`는 응답용 DTO라고 가정했다. `Page.map`은 페이지 정보는 유지한 채 내용만 다른 타입으로 바꾼다.

`sort` 파라미터를 사용자가 마음대로 보낼 수 있으므로, 정렬을 허용할 속성을 제한하거나 존재하지 않는 속성에 대한 예외를 처리해 두는 것이 좋다.

### 8.2 뒤쪽 페이지일수록 느려지는 offset

`offset ? rows`는 데이터베이스가 앞의 행들을 **실제로 읽고 버린 뒤** 다음 행부터 돌려주는 방식이다. 1000번째 페이지를 요청하면 앞의 수만 행을 읽어야 한다. 페이지 수가 매우 많은 목록에서는 "마지막으로 본 id보다 작은 것부터" 조회하는 방식(키셋 페이징)을 쓰기도 한다.

---

## 9. 정리

페이징은 `Pageable`(보통 `PageRequest.of(페이지, 크기, Sort)`)을 메서드 파라미터로 넘기는 것으로 시작한다. 페이지 번호는 0부터 시작하고, 정렬 기준에는 엔티티 속성 이름을 쓴다. Hibernate는 이것을 데이터베이스 방언에 맞는 개수 제한 구문으로 바꾸며, H2에서는 `offset ? rows fetch first ? rows only`가 된다.

반환 타입에 따라 실행되는 SQL이 달라진다. `Page`는 내용 쿼리와 count 쿼리를 함께 실행해 전체 건수와 페이지 수를 제공하고, 결과만으로 전체 건수를 계산할 수 있으면 count 쿼리를 생략한다. `Slice`는 count 쿼리 없이 `size + 1`건을 가져와 다음 페이지 여부만 판단한다. 전체 건수가 필요 없는 화면이라면 `Slice`가 더 가볍다.

`@Query`와 함께 쓰면 count 쿼리는 자동으로 만들어지지만, 조인이 있는 복잡한 쿼리나 네이티브 쿼리에서는 `countQuery`로 직접 지정하는 편이 안전하다.

---

참고:
- [Spring Data JPA Reference - Paging, Iterating Large Results, Sorting & Limiting](https://docs.spring.io/spring-data/jpa/reference/repositories/query-methods-details.html#repositories.special-parameters)
- [Spring Data JPA Reference - JPA Query Methods](https://docs.spring.io/spring-data/jpa/reference/jpa/query-methods.html)
- [Hibernate ORM User Guide - Hibernate Query Language](https://docs.jboss.org/hibernate/orm/current/userguide/html_single/Hibernate_User_Guide.html#query-language)
- [Spring Boot Reference - SQL Databases](https://docs.spring.io/spring-boot/reference/data/sql.html)
