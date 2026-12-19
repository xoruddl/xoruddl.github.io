---
layout: post
title: "Spring Data JPA (13) - 지연 로딩과 프록시"
date: 2026-12-18 18:25:56 +0900
categories: ["Spring", "Spring Data JPA"]
tags: ["spring-data-jpa", "jpa", "hibernate", "lazy-loading", "proxy", "fetch-type", "lazyinitializationexception"]
---

11편에서 `@ManyToOne(fetch = FetchType.LAZY)`로 설정한 회원을 조회하면, 팀 SELECT가 `getTeam().getName()`을 호출하는 순간까지 미뤄지는 것을 봤다. 그런데 `member.getTeam()`은 분명 무언가를 돌려줬다. 팀을 아직 조회하지 않았는데 그 객체는 어디서 왔을까?

답은 **프록시**다. 이번 글에서는 Hibernate가 프록시를 어떻게 만들고, 언제 초기화하는지, 그리고 프록시 때문에 생기는 함정과 `LazyInitializationException`이 왜 나는지 정리한다.

---

## 1. 개요

**지연 로딩(lazy loading)** 은 연관된 엔티티를 실제로 사용할 때까지 조회를 미루는 방식이다. 이를 구현하려면 "아직 조회하지 않았지만 일단 자리를 채워 둘 객체"가 필요하다. Hibernate는 이 자리를 **프록시(proxy)**, 즉 진짜 엔티티처럼 보이는 대리 객체로 채운다.

프록시의 동작을 알면 다음 질문에 답할 수 있다.

- `getId()`를 호출했는데 왜 SELECT가 안 나갈까?
- `getClass()`를 출력하면 왜 `Team`이 아닐까?
- 트랜잭션 밖에서 연관 엔티티에 접근하면 왜 예외가 날까?

---

## 2. 프록시 확인하기

먼저 실제로 프록시가 들어 있는지 확인한다. 11편과 같이 `kim`이 `teamA`에 속해 있고, `em.clear()`로 영속성 컨텍스트를 비운 상태에서 시작한다.

```java
Member member = memberRepository.findById(memberId).orElseThrow();
Team team = member.getTeam();

System.out.println("class = " + team.getClass());
System.out.println("id = " + team.getId());
System.out.println("--- 이름 조회 전 ---");
System.out.println("name = " + team.getName());
```

```sql
select m1_0.id, m1_0.age, m1_0.email, m1_0.name, m1_0.status, m1_0.team_id
from member m1_0
where m1_0.id=?
```

```
class = class com.example.jpa.team.Team$HibernateProxy$...
id = 1
--- 이름 조회 전 ---
```

```sql
select t1_0.id, t1_0.name
from team t1_0
where t1_0.id=?
```

```
name = teamA
```

세 가지를 확인할 수 있다.

1. `team`의 클래스 이름은 `Team`이 아니라 `Team$HibernateProxy...` 형태다. 뒤에 붙는 접미사는 Hibernate 버전에 따라 다르다.
2. `getId()`는 SQL 없이 값을 돌려줬다.
3. `getName()`을 호출하는 순간 `team` SELECT가 나갔다.

---

## 3. 프록시의 구조

### 3.1 런타임에 만들어지는 하위 클래스

`Team$HibernateProxy...`는 우리가 작성한 클래스가 아니다. Hibernate가 애플리케이션 실행 중에 바이트코드 생성 라이브러리(Byte Buddy)로 **`Team`을 상속한 클래스**를 만든 것이다. 상속이므로 `Team` 타입 변수에 그대로 담을 수 있고, 호출하는 쪽은 진짜 `Team`인지 프록시인지 구분하지 않고 쓸 수 있다.

프록시는 개념적으로 이렇게 생겼다.

```java
// 실제 생성 코드가 아니라 동작을 이해하기 위한 개념 코드
class TeamProxy extends Team {

    private final Long id;   // 프록시를 만들 때 알고 있는 식별자
    private Team target;     // 진짜 엔티티, 처음에는 null

    @Override
    public Long getId() {
        return id;           // 식별자는 이미 알고 있으니 조회하지 않는다
    }

    @Override
    public String getName() {
        if (target == null) {
            target = /* 영속성 컨텍스트에 요청 → select ... from team where id=? */;
        }
        return target.getName(); // 진짜 엔티티에 위임
    }
}
```

`member` 행을 읽으면 `team_id` 값은 알 수 있다. Hibernate는 이 값만 가진 프록시를 만들어 `member.team` 필드에 넣는다. 식별자 외의 메서드가 처음 호출되면 영속성 컨텍스트를 통해 진짜 엔티티를 조회하고(**프록시 초기화**), 이후 호출은 그 엔티티에 위임한다. 프록시 자신이 데이터를 갖는 것이 아니라, 진짜 엔티티를 가리키는 참조를 갖는다는 점이 중요하다.

### 3.2 엔티티 설계에 주는 제약

프록시가 상속으로 만들어지기 때문에 엔티티 클래스에는 몇 가지 제약이 생긴다.

| 제약 | 이유 |
| --- | --- |
| 클래스를 `final`로 만들지 않는다 | `final` 클래스는 상속할 수 없어 프록시를 만들 수 없다 |
| 메서드를 `final`로 만들지 않는다 | 오버라이드하지 못한 메서드는 초기화 없이 빈 프록시 필드를 읽게 된다 |
| 인자 없는 생성자를 `protected` 이상으로 둔다 | 프록시(하위 클래스)가 부모 생성자를 호출해야 한다 |

2편부터 `Member`에 `protected Member() {}`를 둔 이유 중 하나가 이것이다.

---

## 4. findById와 getReferenceById

프록시는 지연 로딩에서만 생기는 것이 아니다. 직접 프록시를 요청할 수도 있다.

| 메서드 | 내부 호출 | SQL 시점 | 없는 ID일 때 |
| --- | --- | --- | --- |
| `findById(id)` | `em.find()` | 즉시 SELECT | `Optional.empty()` |
| `getReferenceById(id)` | `em.getReference()` | 프록시를 반환하고, 초기화될 때 SELECT | 초기화 시점에 `EntityNotFoundException` |

```java
Team ref = teamRepository.getReferenceById(teamId);
System.out.println("class = " + ref.getClass());
System.out.println("--- 아직 SQL 없음 ---");
System.out.println("name = " + ref.getName());
```

```
class = class com.example.jpa.team.Team$HibernateProxy$...
--- 아직 SQL 없음 ---
```

```sql
select t1_0.id, t1_0.name from team t1_0 where t1_0.id=?
```

`getReferenceById`는 `em.getReference()`를 호출해 SELECT 없이 프록시만 돌려준다. 이 프록시는 해당 ID가 데이터베이스에 정말 있는지 아직 확인하지 않은 상태다. 그래서 없는 ID라도 프록시는 만들어지고, 나중에 초기화할 때 예외가 난다.

### 4.1 언제 쓸까: 외래 키만 필요할 때

`getReferenceById`가 유용한 경우는 연관관계를 설정할 때다. 회원의 팀을 바꾸는 데 필요한 것은 팀의 **식별자뿐**이다. 11편에서 본 것처럼 Hibernate는 참조 객체에서 ID만 꺼내 `team_id`에 넣기 때문이다.

```java
Member member = memberRepository.findById(memberId).orElseThrow();
member.changeTeam(teamRepository.getReferenceById(teamBId));
em.flush();
```

```sql
select m1_0.id, m1_0.age, m1_0.email, m1_0.name, m1_0.status, m1_0.team_id
from member m1_0
where m1_0.id=?

update member
set age=?, email=?, name=?, status=?, team_id=?
where id=?
```

`findById`로 팀을 가져왔다면 `team` SELECT가 하나 더 나갔을 것이다.

단, 위 SQL은 11편처럼 `changeTeam`이 `this.team`만 바꾸는 경우의 결과다. 12편의 편의 메서드는 기존 팀과 새 팀의 `getMembers()`를 건드리므로, 그 과정에서 프록시와 컬렉션이 초기화되어 SELECT가 더 나갈 수 있다. 프록시를 쓸 때는 호출하는 메서드가 초기화를 일으키는지 의식해야 한다.

---

## 5. 프록시 때문에 생기는 함정

### 5.1 같은 영속성 컨텍스트에서는 같은 객체를 유지한다

7편에서 영속성 컨텍스트는 같은 ID에 대해 같은 인스턴스를 보장한다고 했다. 프록시가 끼어도 이 보장은 유지된다.

```java
Team ref = em.getReference(Team.class, teamId);   // 먼저 프록시
Team found = em.find(Team.class, teamId);         // 나중에 find

System.out.println(ref == found);                 // true
System.out.println(found.getClass());             // Team$HibernateProxy$...
```

먼저 프록시가 영속성 컨텍스트에 등록되면, 이후 `em.find()`도 **그 프록시를 돌려준다**. 반대로 진짜 엔티티를 먼저 조회했다면 `getReference()`도 프록시가 아닌 진짜 엔티티를 돌려준다. 즉 코드 순서에 따라 같은 메서드가 프록시를 줄 수도, 진짜 객체를 줄 수도 있다. 그래서 "이 객체는 반드시 진짜 엔티티다"라는 가정을 하면 안 된다.

### 5.2 getClass() 비교와 필드 직접 접근

프록시는 `Team`의 하위 클래스이므로 `instanceof Team`은 `true`지만, `getClass() == Team.class`는 `false`다. IDE가 만들어 주는 `equals`는 보통 `getClass()`를 비교하므로, 진짜 엔티티와 프록시를 비교하면 같은 팀인데도 `false`가 나온다.

```java
@Override
public boolean equals(Object o) {
    if (this == o) return true;
    if (!(o instanceof Team other)) return false;      // getClass() 대신 instanceof
    return id != null && id.equals(other.getId());     // 필드 대신 getter
}

@Override
public int hashCode() {
    return Team.class.hashCode(); // 프록시와 진짜 엔티티가 같은 값을 내도록 고정
}
```

비교할 때 `other.id`처럼 필드에 직접 접근하지 않고 `other.getId()`를 쓴 것도 이유가 있다. 프록시 객체의 필드는 채워져 있지 않고, 값은 메서드를 통해 진짜 엔티티에서 가져와야 하기 때문이다.

---

## 6. LazyInitializationException

프록시 초기화는 혼자 할 수 없다. 3장의 개념 코드에서 보았듯 **영속성 컨텍스트에 요청**해서 진짜 엔티티를 가져온다. 그런데 영속성 컨텍스트가 이미 닫혔다면 어떻게 될까?

테스트 클래스에서 `@Transactional`을 빼고 실행해 본다.

```java
@SpringBootTest
class LazyLoadingTest {

    @Autowired MemberRepository memberRepository;

    @Test
    void accessAfterTransaction() {
        Member member = memberRepository.findById(memberId).orElseThrow();
        // findById의 트랜잭션은 이미 끝났다

        member.getTeam().getName(); // 예외 발생
    }
}
```

```
org.hibernate.LazyInitializationException:
  could not initialize proxy [com.example.jpa.team.Team#1] - no Session
```

9편에서 본 것처럼 Spring에서 영속성 컨텍스트의 범위는 기본적으로 트랜잭션과 같다. 테스트 메서드에 트랜잭션이 없으면 `findById`는 `SimpleJpaRepository`에 붙은 자신의 트랜잭션 안에서만 실행되고, 메서드가 끝나면 영속성 컨텍스트도 닫힌다. 이후 `getName()`이 프록시를 초기화하려 하지만 요청할 곳(Hibernate의 `Session`)이 없어 예외가 난다. 메시지의 `no Session`이 바로 그 뜻이다.

### 6.1 해결 방향

| 방법 | 설명 |
| --- | --- |
| 트랜잭션 안에서 필요한 데이터를 모두 읽는다 | 서비스 메서드에 `@Transactional`을 두고, 그 안에서 연관 엔티티까지 사용한다 |
| 처음부터 함께 조회한다 | fetch join이나 `@EntityGraph`로 필요한 연관 엔티티를 한 번에 가져온다 |
| DTO로 변환해 반환한다 | 트랜잭션 안에서 필요한 값만 DTO에 담아 내보낸다 |

---

## 7. EAGER를 쓰지 않는 이유

`LazyInitializationException`이 번거로우니 아예 `FetchType.EAGER`로 바꾸고 싶어질 수 있다. 하지만 즉시 로딩은 더 큰 문제를 가져온다.

### 7.1 JPQL에서는 추가 SELECT가 된다

`Member.team`을 EAGER로 바꾸고 회원 전체를 조회해 본다. 회원 `kim`, `lee`는 `teamA`, `park`은 `teamB`에 속해 있다고 하자.

```java
List<Member> members = memberRepository.findAll();
```

```sql
select m1_0.id, m1_0.age, m1_0.email, m1_0.name, m1_0.status, m1_0.team_id
from member m1_0

select t1_0.id, t1_0.name from team t1_0 where t1_0.id=?   -- teamA
select t1_0.id, t1_0.name from team t1_0 where t1_0.id=?   -- teamB
```

`findAll()`은 JPQL `select m from Member m`을 실행한다. JPQL은 작성한 그대로 SQL로 번역되므로 먼저 `member`만 조회한다. 그다음 Hibernate가 "팀은 즉시 로딩해야 한다"는 설정을 보고, 결과에 등장한 팀마다 SELECT를 추가로 보낸다. 회원 조회 1번에 팀 조회가 N번 붙는 이 현상이 **N+1 문제**다.

### 7.2 예측할 수 없는 SQL

EAGER는 같은 엔티티를 조회해도 경로에 따라 SQL 모양이 달라진다. `em.find()`는 조인 한 번, JPQL은 추가 SELECT 여러 번이 된다. 연관관계가 EAGER로 연쇄되어 있으면 엔티티 하나를 조회했는데 생각지 못한 테이블까지 줄줄이 읽는다. 또 EAGER는 매핑에 고정된 설정이라, "이 화면에서만 팀이 필요 없다"고 끌 수 없다.

반대로 LAZY를 기본으로 두면 SQL은 항상 "조회한 엔티티의 테이블 하나"로 단순해지고, 함께 필요한 경우에만 fetch join으로 명시적으로 가져오면 된다. 그래서 모든 연관관계를 LAZY로 두는 것이 실무의 일반적인 권장 사항이다. `@ManyToOne`, `@OneToOne`은 기본값이 EAGER이므로 반드시 `fetch = FetchType.LAZY`를 적어야 한다.

---

## 8. 정리

지연 로딩은 프록시로 구현된다. Hibernate는 실행 중에 엔티티를 상속한 클래스를 만들고, 외래 키에서 읽은 식별자만 담아 연관 필드에 넣어 둔다. 식별자 외의 메서드가 처음 호출되면 영속성 컨텍스트에 진짜 엔티티 조회를 요청하고, 이후 호출은 진짜 엔티티에 위임한다. `getReferenceById`는 같은 프록시를 직접 받는 방법으로, 외래 키만 설정할 때 불필요한 SELECT를 줄여 준다.

프록시는 엔티티를 상속하므로 `getClass()` 비교 대신 `instanceof`를, 필드 직접 접근 대신 getter를 써야 한다. 초기화는 영속성 컨텍스트가 살아 있어야만 가능하므로, 트랜잭션이 끝난 뒤 접근하면 `LazyInitializationException`이 난다. 그렇다고 EAGER로 바꾸면 JPQL에서 N+1 문제와 예측할 수 없는 SQL을 얻으므로, 연관관계는 LAZY로 두고 필요한 곳에서만 함께 조회한다.

---

참고:
- [Jakarta Persistence Specification](https://jakarta.ee/specifications/persistence/)
- [Jakarta Persistence API - EntityManager#getReference](https://jakarta.ee/specifications/persistence/3.2/apidocs/jakarta.persistence/jakarta/persistence/entitymanager#getReference(java.lang.Class,java.lang.Object))
- [Hibernate ORM User Guide - Fetching](https://docs.jboss.org/hibernate/orm/current/userguide/html_single/Hibernate_User_Guide.html#fetching)
- [Spring Data JPA API - JpaRepository](https://docs.spring.io/spring-data/jpa/docs/current/api/org/springframework/data/jpa/repository/JpaRepository.html)
