---
layout: post
title: "Spring Data JPA (15) - N+1 문제는 왜 생기는가"
date: 2026-12-28 18:25:58 +0900
categories: ["Spring", "Spring Data JPA"]
tags: ["spring-data-jpa", "jpa", "hibernate", "n+1", "lazy-loading", "batch-fetch"]
---

이전에 `Member`, `Team`, `Post`를 연관관계로 연결했다. 객체 그래프를 따라 `member.getTeam().getName()`처럼 자연스럽게 탐색할 수 있게 된 대신, 이제는 **코드 한 줄이 SQL 몇 개로 바뀌는지** 눈으로 확인하지 않으면 성능 문제가 숨어 버린다.

이 글에서는 JPA를 쓰면 거의 반드시 한 번은 만나는 **N+1 문제**를 직접 재현하고, 왜 생기는지를 원리부터 정리한다. 해결 방법의 본격적인 내용은 다음 글에서 다루고, 이번 글에서는 원인을 정확히 이해해본다.

---

## 1. 개요

**N+1 문제**는 "목록을 가져오는 쿼리 1번"을 실행했는데, 그 결과 N건마다 연관된 데이터를 가져오는 쿼리가 **추가로 N번** 실행되는 현상이다. 합쳐서 1 + N번이라 N+1이라고 부른다.

회원이 3명일 때는 쿼리 4번이라 티가 나지 않는다. 하지만 회원 목록 화면에서 1,000명을 보여 주면 쿼리가 1,001번 나간다. 코드에는 반복문 하나와 getter 호출만 있으므로, SQL 로그를 보지 않으면 원인을 찾기 어렵다.

---

## 2. 실험 데이터 준비

2편부터 켜 둔 SQL 로그(`logging.level.org.hibernate.SQL: debug`)를 그대로 사용한다. 팀 두 개와 회원 세 명을 저장한다. kim과 lee는 teamA, park은 teamB 소속이다.

```java
@SpringBootTest
@Transactional
class NPlusOneTest {

    @Autowired MemberRepository memberRepository;
    @Autowired TeamRepository teamRepository;
    @Autowired EntityManager em;

    @BeforeEach
    void setUp() {
        Team teamA = teamRepository.save(new Team("teamA"));
        Team teamB = teamRepository.save(new Team("teamB"));

        Member kim = new Member("kim", "kim@example.com", 20);
        Member lee = new Member("lee", "lee@example.com", 30);
        Member park = new Member("park", "park@example.com", 40);
        kim.changeTeam(teamA);
        lee.changeTeam(teamA);
        park.changeTeam(teamB);
        memberRepository.saveAll(List.of(kim, lee, park));

        em.flush();
        em.clear();
    }
}
```

마지막의 `em.flush()`와 `em.clear()`가 중요하다. 8편에서 본 것처럼 `flush()`는 쌓인 변경을 DB에 반영하고, `clear()`는 영속성 컨텍스트를 비운다. 이렇게 해 두어야 이후 조회가 1차 캐시가 아니라 **실제 DB 조회**로 이어지고, 그 SQL이 로그에 찍힌다.

---

## 3. N+1 재현: 회원 목록에서 팀 이름 출력하기

회원 전체를 조회한 뒤 각 회원의 팀 이름을 출력해 본다. 화면에 "회원 이름 - 팀 이름" 목록을 보여 주는 상황이다.

```java
@Test
void nPlusOne() {
    List<Member> members = memberRepository.findAll();

    for (Member member : members) {
        System.out.println(member.getName() + " - " + member.getTeam().getName());
    }
}
```

로그를 보면 SQL이 한 번에 끝나지 않는다.

```sql
-- (1) findAll(): 회원 목록 조회
select
    m1_0.id,
    m1_0.age,
    m1_0.email,
    m1_0.name,
    m1_0.status,
    m1_0.team_id
from
    member m1_0

-- (2) kim.getTeam().getName(): teamA 조회
select
    t1_0.id,
    t1_0.name
from
    team t1_0
where
    t1_0.id=?

-- (3) park.getTeam().getName(): teamB 조회
select
    t1_0.id,
    t1_0.name
from
    team t1_0
where
    t1_0.id=?
```

첫 번째 SELECT는 `member` 테이블만 읽는다. 결과 행에는 `team_id` 값만 있고 팀 이름은 없다. 그래서 팀 이름이 필요한 순간마다 `team` 테이블을 다시 조회한다.

### 3.1 왜 쿼리가 4번이 아니라 3번인가

회원이 3명인데 팀 조회는 2번만 나갔다. kim과 lee가 같은 teamA에 속해 있기 때문이다.

1. `findAll()`이 회원 3명을 만들 때, `team` 필드에는 13편에서 본 **프록시**가 들어간다. 이 프록시는 `team_id` 값만 알고 있는 빈 껍데기다.
2. 같은 영속성 컨텍스트 안에서 같은 ID의 엔티티는 하나만 존재한다. 그래서 kim과 lee의 `team` 필드는 **같은 teamA 프록시 객체**를 가리킨다.
3. kim에서 `getName()`을 호출하면 프록시가 초기화되며 SELECT가 나간다. lee 차례에는 이미 초기화된 같은 프록시이므로 SQL이 나가지 않는다.

즉 영속성 컨텍스트가 일종의 캐시 역할을 해서, 팀이 겹칠수록 추가 쿼리가 줄어든다. 반대로 회원 1,000명이 모두 서로 다른 팀에 속해 있으면 1 + 1,000번이 그대로 나간다. **최악의 경우 N번**이라는 점이 문제다.

---

## 4. LAZY라서 생기는 문제일까

13편에서 `@ManyToOne(fetch = FetchType.LAZY)`로 지연 로딩을 설정했다. 그렇다면 "즉시 로딩(EAGER)으로 바꾸면 처음부터 같이 가져오니까 해결되지 않을까?"라는 생각이 든다. 직접 바꿔서 확인해 본다.

```java
@ManyToOne(fetch = FetchType.EAGER)   // 실험용으로 잠시 변경
@JoinColumn(name = "team_id")
private Team team;
```

같은 테스트에서 `findAll()`만 호출해도 다음 SQL이 나간다. 반복문을 돌기도 전이다.

```sql
-- (1) 회원 목록 조회
select
    m1_0.id,
    m1_0.age,
    m1_0.email,
    m1_0.name,
    m1_0.status,
    m1_0.team_id
from
    member m1_0

-- (2) 즉시 로딩: teamA 조회
select
    t1_0.id,
    t1_0.name
from
    team t1_0
where
    t1_0.id=?

-- (3) 즉시 로딩: teamB 조회
select
    t1_0.id,
    t1_0.name
from
    team t1_0
where
    t1_0.id=?
```

쿼리 수가 똑같다. 달라진 것은 **추가 쿼리가 나가는 시점**뿐이다.

| 로딩 전략 | 추가 SELECT가 나가는 시점 | 총 쿼리 수 |
| --- | --- | --- |
| LAZY | `member.getTeam().getName()`처럼 프록시를 처음 사용할 때 | 1 + (서로 다른 팀 수) |
| EAGER | `findAll()`이 회원 목록을 받아 온 직후 | 1 + (서로 다른 팀 수) |

오히려 EAGER가 더 나쁘다. 팀 이름이 필요 없는 화면에서도 무조건 추가 쿼리가 나가기 때문이다. 확인이 끝났으면 다시 `LAZY`로 되돌린다.

> `@ManyToOne`과 `@OneToOne`은 JPA 기본값이 EAGER다. 그래서 연관관계에는 항상 `fetch = FetchType.LAZY`를 명시하는 것이 실무에서 권장되는 습관이다.

---

## 5. 원리: JPQL은 fetch 전략을 보지 않고 번역된다

EAGER인데도 왜 처음부터 조인해서 가져오지 않을까? `findAll()`이 내부에서 무엇을 실행하는지 보면 이해된다.

`SimpleJpaRepository.findAll()`은 결국 JPQL(정확히는 같은 의미의 Criteria 쿼리)로 다음을 실행한다.

```sql
select m from Member m
```

Hibernate는 이 JPQL을 SQL로 **글자 그대로 번역**한다. JPQL에 쓰인 것은 `Member`뿐이므로 SQL도 `member` 테이블만 조회한다. 이 번역 단계에서 `team` 필드가 EAGER인지 LAZY인지는 SQL 모양에 영향을 주지 않는다.

fetch 전략이 쓰이는 것은 **결과를 엔티티로 만든 다음**이다.

1. JPQL을 SQL로 번역해 실행한다. → `select ... from member`
2. 결과 행으로 `Member` 엔티티 3개를 만든다. 각 `team` 필드에는 `team_id` 값만 있다.
3. 이제 매핑 정보를 확인한다.
   - EAGER면 "지금 바로 채워야 한다"고 판단하고, 영속성 컨텍스트에 없는 팀마다 SELECT를 실행한다.
   - LAZY면 프록시를 넣어 두고 넘어간다. 나중에 프록시를 사용할 때 SELECT를 실행한다.

반면 `em.find(Member.class, 1L)`처럼 ID로 한 건을 조회할 때는 사정이 다르다. 이때는 Hibernate가 SQL을 직접 만들기 때문에 EAGER 연관관계를 조인으로 한 번에 가져올 수 있다. 그래서 "단건 조회에서는 조인으로 잘 가져오는데, 목록 조회만 하면 쿼리가 쏟아진다"는 현상이 생긴다.

| 조회 방법 | SQL을 만드는 기준 | EAGER 연관관계 처리 |
| --- | --- | --- |
| `em.find()` / `findById()` | 엔티티 매핑 정보 | Hibernate가 조인으로 함께 조회할 수 있음 |
| JPQL (`findAll`, 쿼리 메서드, `@Query`) | 작성된 JPQL 문장 | JPQL 실행 후 별도 SELECT로 채움 |

4편에서 본 쿼리 메서드(`findByName` 등)도 결국 JPQL로 만들어지므로 같은 규칙을 따른다. 즉 N+1은 LAZY냐 EAGER냐의 문제가 아니라, **"JPQL이 연관 엔티티를 같이 가져오라고 말하지 않았다"** 는 데서 생긴다.

---

## 6. 컬렉션 쪽에서도 똑같이 생긴다

12편에서 만든 양방향 연관관계의 반대편, `Team.members` 컬렉션에서도 같은 일이 일어난다. 팀 목록을 조회하고 팀마다 소속 회원 수를 출력해 본다.

```java
@Test
void nPlusOneOnCollection() {
    List<Team> teams = teamRepository.findAll();

    for (Team team : teams) {
        System.out.println(team.getName() + " : " + team.getMembers().size());
    }
}
```

```sql
-- (1) 팀 목록 조회
select
    t1_0.id,
    t1_0.name
from
    team t1_0

-- (2) teamA.getMembers().size()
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
    m1_0.team_id=?

-- (3) teamB.getMembers().size()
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
    m1_0.team_id=?
```

`@OneToMany`는 기본값이 LAZY라서, `team.getMembers()`에는 아직 초기화되지 않은 **컬렉션 래퍼**(Hibernate의 `PersistentBag`)가 들어 있다. `size()`처럼 내용을 실제로 들여다보는 순간 그 팀의 회원을 조회한다. 컬렉션은 팀마다 내용이 다르므로 3.1처럼 영속성 컨텍스트 덕을 볼 여지도 없다. 팀이 N개면 정확히 N번이 추가된다.

연관관계 탐색이 다음처럼 중첩되면 더 심해진다.

```java
for (Team team : teamRepository.findAll()) {          // 1번
    for (Member member : team.getMembers()) {          // 팀마다 1번
        System.out.println(member.getPosts().size());  // 회원마다 1번
    }
}
```

팀 10개, 팀마다 회원 100명이면 1 + 10 + 1,000번이다. 연관관계를 따라 탐색하는 깊이만큼 N이 곱해진다.

---

## 7. 완화책 하나: 배치 페치로 N번을 IN 한 번으로 묶기

N+1의 근본 해결은 "처음부터 같이 가져오라"고 쿼리에 알려 주는 것이고, 이것이 다음 글의 fetch join이다. 그 전에 설정 하나로 쿼리 수를 크게 줄이는 방법이 있다. **배치 페치(batch fetch)** 다.

아이디어는 간단하다. 프록시나 컬렉션을 하나 초기화할 때, 영속성 컨텍스트에 있는 **아직 초기화되지 않은 같은 종류의 프록시·컬렉션들의 ID를 모아서** 한 번에 조회한다.

`application.yml`에 전역 설정을 추가한다.

```yaml
spring:
  jpa:
    properties:
      hibernate:
        default_batch_fetch_size: 100
```

`spring.jpa.properties.*` 아래에 적은 값은 Hibernate 설정으로 그대로 전달된다. 다시 6장의 컬렉션 테스트를 실행하면 SQL이 이렇게 바뀐다.

```sql
-- (1) 팀 목록 조회
select
    t1_0.id,
    t1_0.name
from
    team t1_0

-- (2) teamA.getMembers() 초기화 시점에 teamA, teamB의 회원을 한 번에 조회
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

teamA의 컬렉션을 초기화할 때, Hibernate가 영속성 컨텍스트에서 아직 초기화되지 않은 teamB의 컬렉션도 찾아 함께 채운다. 1 + N이 **1 + (N / 100을 올림한 수)** 로 줄어든다. 3장의 `member.getTeam()` 프록시에도 똑같이 적용된다.

> 위 SQL은 이해를 돕기 위해 `in (?, ?)` 형태로 적었다. Hibernate 버전과 DB에 따라 ID 목록을 배열 파라미터 하나로 넘기는 형태(예: `array_contains(?, ...)`, `= any(?)`)로 보일 수도 있다. 어느 쪽이든 "여러 ID를 한 번에 조회한다"는 의미는 같다.

전역 설정 대신 특정 연관관계에만 적용하려면 Hibernate의 `@BatchSize`를 쓴다.

```java
import org.hibernate.annotations.BatchSize;

@Entity
public class Team {
    // ...
    @BatchSize(size = 100)
    @OneToMany(mappedBy = "team")
    private List<Member> members = new ArrayList<>();
}
```

`@BatchSize`는 JPA 표준이 아니라 Hibernate 전용 애노테이션이다. 엔티티에 Hibernate 의존이 생기는 것을 피하고 싶다면 전역 설정 쪽이 깔끔하다.

배치 페치는 쿼리 수를 줄여 주지만, 여전히 "처음 쿼리 + 추가 쿼리" 구조다. 화면에 필요한 데이터를 **한 번의 쿼리**로 가져오고 싶다면 쿼리 자체에 연관관계를 함께 가져오라고 지시해야 한다.

---

## 8. N+1을 발견하는 습관

N+1은 코드만 봐서는 잘 보이지 않는다. 그래서 다음 습관이 중요하다.

- 개발 중에는 SQL 로그를 켜 두고, 목록 조회 코드를 실행한 뒤 **같은 모양의 SELECT가 반복되는지** 본다.
- 반복문 안에서 연관 엔티티의 getter를 호출하는 코드는 일단 의심한다.
- 테스트 데이터를 1~2건만 넣으면 문제가 드러나지 않는다. 서로 다른 팀에 속한 회원을 여러 명 넣어 확인한다.

> 운영 환경에서는 SQL 로그를 모두 켜 두기 어렵다. 실무에서는 APM 도구나 Hibernate 통계(`hibernate.generate_statistics`) 등으로 요청당 쿼리 수를 관찰하는 방법을 함께 쓴다.

---

## 9. 정리

N+1 문제는 목록을 조회하는 쿼리 1번 뒤에, 결과 N건의 연관 엔티티를 채우기 위한 쿼리가 최대 N번 더 나가는 현상이다. LAZY에서는 프록시나 컬렉션을 처음 사용할 때, EAGER에서는 JPQL 실행 직후에 추가 쿼리가 나간다. 즉 로딩 전략은 쿼리가 나가는 **시점**만 바꿀 뿐, 쿼리 수를 줄여 주지 않는다.

원인은 JPQL이 작성된 문장 그대로 SQL로 번역되고, fetch 전략은 그 결과로 엔티티를 만든 뒤에야 적용된다는 데 있다.`default_batch_fetch_size`나 `@BatchSize`를 쓰면 추가 쿼리를 IN 조회로 묶어 크게 줄일 수 있다.

---

참고:
- [Hibernate ORM User Guide - Fetching](https://docs.jboss.org/hibernate/orm/current/userguide/html_single/Hibernate_User_Guide.html#fetching)
- [Hibernate ORM User Guide - Batch fetching](https://docs.jboss.org/hibernate/orm/current/userguide/html_single/Hibernate_User_Guide.html#fetching-batch)
- [Jakarta Persistence Specification](https://jakarta.ee/specifications/persistence/)
- [Spring Boot Reference - SQL Databases (Spring Data JPA)](https://docs.spring.io/spring-boot/reference/data/sql.html)
