---
layout: post
title: "Spring Data JPA (12) - 양방향 연관관계와 연관관계의 주인"
date: 2026-12-18 18:25:55 +0900
categories: ["Spring", "Spring Data JPA"]
tags: ["spring-data-jpa", "jpa", "hibernate", "onetomany", "mappedby", "bidirectional", "association"]
---

11편에서 `Member`가 `Team`을 참조하게 만들었다. 이제 `member.getTeam()`은 되지만, 반대로 "`teamA`에 속한 회원 목록"을 객체에서 바로 꺼낼 수는 없다. `Team`에도 회원 목록을 두면 양쪽에서 서로를 찾아갈 수 있는데, 이것이 **양방향 연관관계**다.

양방향은 필드 하나만 추가하면 되는 것처럼 보이지만, 가장 많이 헷갈리는 개념인 **연관관계의 주인**이 여기서 나온다. 이번 글에서는 양방향이 객체와 테이블에서 어떻게 다르게 표현되는지부터 보고, 그 차이 때문에 생기는 함정을 SQL로 확인한다.

---

## 1. 개요

양방향 연관관계를 이해하는 핵심은 한 문장이다. **객체에는 참조가 두 개, 테이블에는 외래 키가 하나**다.

- 객체: `Member.team`과 `Team.members`라는 두 개의 단방향 참조가 있다.
- 테이블: `member.team_id` 외래 키 하나로 양쪽 조회가 모두 가능하다.

참조는 두 개인데 외래 키는 하나이므로, JPA는 "둘 중 어느 쪽 값을 보고 외래 키를 저장할지" 정해야 한다. 그 기준이 되는 쪽을 연관관계의 주인이라고 부른다.

---

## 2. 테이블은 원래 양방향이다

테이블 구조는 11편과 똑같다. 양방향을 만든다고 열이 추가되지 않는다.

```sql
-- 회원 → 팀
select t.* from member m join team t on t.id = m.team_id where m.id = ?;

-- 팀 → 회원
select m.* from team t join member m on m.team_id = t.id where t.id = ?;
```

외래 키 `team_id` 하나만 있으면 조인 방향을 바꿔 양쪽 모두 조회할 수 있다. 테이블에는 처음부터 "방향"이라는 개념이 없다.

객체는 다르다. 참조는 가진 쪽에서만 따라갈 수 있다. `Team`에서 회원을 찾아가려면 `Team`에도 참조 필드가 하나 더 있어야 한다. 그래서 객체의 "양방향"은 사실 **서로 다른 단방향 참조 두 개**를 묶어 부르는 이름이다.

| 구분 | 객체 | 테이블 |
| --- | --- | --- |
| 관계를 표현하는 것 | `Member.team`, `Team.members` (2개) | `member.team_id` (1개) |
| 관계 변경 방법 | 두 참조를 각각 바꿔야 함 | 외래 키 값 하나만 바꾸면 됨 |

---

## 3. mappedBy로 양방향 매핑하기

`Team`에 회원 목록을 추가한다.

```java
@Entity
public class Team {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;

    @OneToMany(mappedBy = "team")
    private List<Member> members = new ArrayList<>();

    protected Team() {}

    public Team(String name) {
        this.name = name;
    }

    public Long getId() { return id; }
    public String getName() { return name; }
    public List<Member> getMembers() { return members; }
}
```

- `@OneToMany`: 팀 하나(One)가 여러 회원(Many)을 가진다는 뜻이다. 11편의 `@ManyToOne`을 반대쪽에서 본 것이다.
- `mappedBy = "team"`: "이 컬렉션은 `Member` 엔티티의 `team` 필드에 의해 이미 매핑되어 있다"는 뜻이다. 즉 외래 키는 저쪽에서 관리하니, 이 필드는 그 관계를 **반대편에서 보여 주기만** 한다.
- `new ArrayList<>()`로 초기화해 두면 새 `Team`에서 `getMembers()`가 `null`을 돌려주지 않는다.

`mappedBy` 값은 테이블 열 이름이 아니라 **상대 엔티티의 필드 이름**이다. `Member`의 필드가 `team`이므로 `"team"`을 쓴다.

컬렉션을 조회하는 SQL도 확인해 보자. `@OneToMany`는 기본이 LAZY이므로 컬렉션에 처음 접근할 때 SELECT가 나간다.

```java
Team team = teamRepository.findById(teamId).orElseThrow();
System.out.println("--- 팀 조회 완료 ---");
System.out.println(team.getMembers().size());
```

```sql
select t1_0.id, t1_0.name from team t1_0 where t1_0.id=?
```

```
--- 팀 조회 완료 ---
```

```sql
select m1_0.team_id, m1_0.id, m1_0.age, m1_0.email, m1_0.name, m1_0.status
from member m1_0
where m1_0.team_id=?
```

컬렉션 조회 조건이 `where team_id=?`다. `members` 필드에 대응하는 열은 따로 없고, 결국 `member.team_id` 외래 키를 반대 방향으로 읽은 것이다. 참고로 영속 상태의 엔티티에서 `members` 필드에는 우리가 넣은 `ArrayList` 대신 Hibernate가 만든 컬렉션 래퍼(`PersistentBag`)가 들어 있다. 이 래퍼가 첫 접근을 감지해 위 SELECT를 실행한다.

---

## 4. 연관관계의 주인: 외래 키를 관리하는 쪽

두 참조 중 **외래 키 값을 결정하는 쪽**을 연관관계의 주인(owner)이라고 한다. 규칙은 다음과 같다.

| 구분 | 연관관계의 주인 | 주인이 아닌 쪽 (inverse) |
| --- | --- | --- |
| 이 예제에서 | `Member.team` | `Team.members` |
| 표시 | `mappedBy` 없음, `@JoinColumn` 사용 | `mappedBy` 지정 |
| 외래 키 INSERT/UPDATE | 이 필드 값을 보고 결정 | **무시됨** |
| 조회 | 가능 | 가능 (읽기 전용) |

주인은 **외래 키가 있는 테이블에 대응하는 엔티티**로 정한다. 외래 키 `team_id`는 `member` 테이블에 있으므로 `Member.team`이 주인이다. 다대일·일대다 관계에서는 항상 "다(Many)" 쪽에 외래 키가 있으니, `@ManyToOne` 쪽이 주인이 된다고 기억하면 된다.

반대로 `Team.members`를 주인으로 정하면 `Team` 엔티티를 변경했는데 `member` 테이블에 UPDATE가 나가는, 코드와 SQL이 어긋나는 상황이 생긴다. 외래 키와 같은 테이블의 엔티티를 주인으로 두면 "이 엔티티를 바꾸면 이 테이블이 바뀐다"는 대응이 유지된다.

---

## 5. 주인이 아닌 쪽에만 넣으면 외래 키가 비어 있다

가장 흔한 실수를 직접 재현해 본다. 팀의 회원 목록에만 회원을 추가하고, 회원 쪽에는 팀을 설정하지 않는다.

```java
@Test
void addOnlyToInverseSide() {
    Team teamA = teamRepository.save(new Team("teamA"));

    Member member = new Member("kim", "kim@example.com", 20);
    teamA.getMembers().add(member);   // 주인이 아닌 쪽만 설정
    memberRepository.save(member);

    em.flush();
    em.clear();

    Member found = memberRepository.findById(member.getId()).orElseThrow();
    System.out.println("team = " + found.getTeam());
}
```

```sql
insert into team (name, id) values (?, default)

insert into member (age, email, name, status, team_id, id)
values (?, ?, ?, ?, ?, default)
-- binding parameter (5:BIGINT) <- [null]
```

```
team = null
```

`team_id`에 `null`이 들어갔다. Hibernate는 INSERT를 만들 때 주인인 `member.team` 필드만 본다. 그 값이 `null`이었으니 외래 키도 `null`이다. `teamA.getMembers()`에 넣은 것은 `mappedBy` 쪽이라 SQL 생성에 전혀 반영되지 않는다.

> 파라미터 바인딩 값까지 보려면 `logging.level.org.hibernate.orm.jdbc.bind: trace`를 추가한다. 학습할 때만 켜 두는 편이 좋다.

### 5.1 반대로 주인 쪽에만 넣으면

이번에는 `member.changeTeam(teamA)`만 호출하고 `teamA.getMembers()`에는 넣지 않는다. 이 경우 외래 키는 정상으로 저장된다. 문제는 **같은 영속성 컨텍스트 안에서** 객체 상태가 어긋난다는 것이다.

```java
Team teamA = teamRepository.save(new Team("teamA"));

Member member = new Member("kim", "kim@example.com", 20);
member.changeTeam(teamA);
memberRepository.save(member);

System.out.println(teamA.getMembers().size()); // 0
```

`flush`를 하든 안 하든 `teamA`는 영속성 컨텍스트에 있는 **같은 객체**이므로, 데이터베이스를 다시 읽지 않는다. 우리가 `members` 리스트에 아무것도 넣지 않았으니 크기는 0이다. `em.clear()` 후 다시 조회하면 그제서야 SELECT로 채워져 1이 된다.

결국 데이터베이스 관점에서는 주인만 설정하면 충분하지만, 객체 관점에서는 **양쪽 모두** 설정해야 코드가 기대대로 동작한다.

---

## 6. 연관관계 편의 메서드

양쪽을 매번 따로 설정하면 언젠가 한쪽을 빠뜨린다. 그래서 한 메서드 안에서 양쪽을 함께 바꾸는 **연관관계 편의 메서드**를 만든다. 11편의 `changeTeam`을 다음처럼 바꾼다.

```java
public void changeTeam(Team team) {
    if (this.team != null) {
        this.team.getMembers().remove(this); // 기존 팀 목록에서 제거
    }
    this.team = team;                        // 주인: 외래 키 결정
    if (team != null) {
        team.getMembers().add(this);         // 반대편: 객체 상태 맞추기
    }
}
```

세 가지 일을 한다.

1. 기존 팀이 있으면 그 팀의 목록에서 자신을 뺀다. 이것을 빠뜨리면 `teamA`에서 `teamB`로 옮긴 뒤에도 `teamA.getMembers()`에 회원이 남아 있다.
2. 주인 필드 `team`을 바꾼다. SQL에 반영되는 것은 이 줄뿐이다.
3. 새 팀의 목록에 자신을 넣어 객체 상태를 맞춘다.

이제 5장 코드를 `member.changeTeam(teamA)` 한 줄로 바꾸면 외래 키도 저장되고, `teamA.getMembers().size()`도 바로 1이 된다.

편의 메서드는 **한쪽에만** 둔다. `Team`에 `addMember`를 만들고 그 안에서 `member.changeTeam(this)`를 부르는 식으로 양쪽이 서로를 부르면 무한 호출에 빠지기 쉽다. 주인인 `Member`에 두는 것이 이해하기 쉽다.

---

## 7. 양방향에서 생기는 무한 순환

양쪽이 서로를 참조하면, 객체를 따라가며 출력하는 코드가 끝나지 않는 문제가 생긴다.

### 7.1 toString

IDE나 Lombok으로 모든 필드를 포함한 `toString`을 만들면 이렇게 된다.

```java
// Member
public String toString() {
    return "Member{id=" + id + ", name=" + name + ", team=" + team + "}";
}

// Team
public String toString() {
    return "Team{id=" + id + ", name=" + name + ", members=" + members + "}";
}
```

`member.toString()` → `team.toString()` → `members` 리스트의 각 `member.toString()` → 다시 `team.toString()`으로 끝없이 돌다가 `StackOverflowError`가 난다. 게다가 LAZY 연관관계를 `toString`이 건드리면 로그 한 줄 찍었을 뿐인데 SELECT가 나가기도 한다.

`toString`에는 연관관계 필드를 넣지 않고 `id`, `name` 같은 단순 값만 포함한다.

### 7.2 JSON 변환

컨트롤러에서 엔티티를 그대로 반환해도 같은 일이 일어난다. JSON 변환 라이브러리(Jackson)는 getter를 따라가며 필드를 출력하므로 `member → team → members → member → ...`를 무한히 따라간다.

애노테이션으로 순환을 끊는 방법도 있지만, 근본적인 해결책은 **엔티티를 API 응답으로 직접 내보내지 않는 것**이다. 화면에 필요한 값만 담은 DTO로 바꿔 반환하면 순환도 생기지 않고, 엔티티 구조가 바뀌어도 API 스펙이 흔들리지 않는다.

---

## 8. 양방향은 필요할 때 추가한다

양방향 연관관계를 추가해도 테이블은 바뀌지 않는다. 얻는 것은 **반대 방향 객체 탐색 기능** 하나뿐이고, 대신 관리할 것이 늘어난다.

- 양쪽 상태를 맞추는 편의 메서드
- `toString`, JSON 변환의 순환 문제
- 실수로 주인이 아닌 쪽만 수정하는 버그

그래서 엔티티를 설계할 때는 **단방향 매핑만으로 먼저 완성**하는 것을 권한다. 11편처럼 `@ManyToOne` 단방향만 있어도 테이블 관계는 모두 표현된다. "팀에 속한 회원"이 필요하면 `memberRepository`에 `findByTeam` 같은 쿼리로 조회할 수 있다. 그 뒤 반대 방향 탐색이 정말 자주 필요하거나, cascade처럼 부모가 자식 컬렉션을 관리해야 할 때 양방향을 추가하면 된다. 추가해도 테이블에 영향이 없으므로 나중에 더하는 비용이 작다.

---

## 9. 정리

양방향 연관관계는 객체에서는 참조 두 개, 테이블에서는 외래 키 하나다. 그래서 JPA는 둘 중 하나를 연관관계의 주인으로 정하고, 주인의 값만 보고 외래 키를 저장한다. 외래 키가 있는 테이블의 엔티티, 다대일에서는 `@ManyToOne` 쪽이 주인이고, 반대편은 `mappedBy`로 표시하는 읽기 전용 필드다.

주인이 아닌 `team.getMembers()`에만 추가하면 외래 키는 `null`로 저장된다. 주인만 설정하면 데이터베이스는 맞지만 같은 영속성 컨텍스트 안의 객체 상태가 어긋난다. 그래서 편의 메서드로 양쪽을 함께 바꾸고, `toString`과 JSON 변환에서는 순환을 피한다. 처음에는 단방향으로 설계하고 필요할 때만 양방향을 더하는 것이 안전하다.

---

참고:
- [Jakarta Persistence Specification](https://jakarta.ee/specifications/persistence/)
- [Jakarta Persistence API - OneToMany](https://jakarta.ee/specifications/persistence/3.2/apidocs/jakarta.persistence/jakarta/persistence/onetomany)
- [Hibernate ORM User Guide - Associations](https://docs.jboss.org/hibernate/orm/current/userguide/html_single/Hibernate_User_Guide.html#associations)
- [Spring Data JPA Reference - JPA Query Methods](https://docs.spring.io/spring-data/jpa/reference/jpa/query-methods.html)
