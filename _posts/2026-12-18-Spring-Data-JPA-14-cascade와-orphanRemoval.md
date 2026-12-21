---
layout: post
title: "Spring Data JPA (14) - cascade와 orphanRemoval"
date: 2026-12-18 18:25:57 +0900
categories: ["Spring", "Spring Data JPA"]
tags: ["spring-data-jpa", "jpa", "hibernate", "cascade", "orphan-removal", "association", "entity-lifecycle"]
---

회원이 게시글을 쓰는 기능을 생각해 보자. 회원을 저장할 때 게시글도 함께 저장하고, 회원을 탈퇴시키면 게시글도 함께 지우고 싶다. 지금까지 배운 방법이라면 `postRepository.save(...)`, `postRepository.delete(...)`를 게시글마다 따로 호출해야 한다.

JPA에는 부모 엔티티에 한 작업을 연관된 자식 엔티티에도 전파하는 **cascade**와, 부모와 관계가 끊긴 자식을 자동으로 삭제하는 **orphanRemoval**이 있다.

---

## 1. 개요

cascade를 이해할 때 가장 먼저 잡아야 할 점은 이것이다. **cascade는 데이터베이스 기능이 아니라 `EntityManager` 작업의 전파다.**

- `em.persist(member)`를 호출하면 `member.posts`의 각 게시글에도 `em.persist`를 호출한 것처럼 동작한다.
- `em.remove(member)`를 호출하면 각 게시글에도 `em.remove`를 호출한 것처럼 동작한다.

즉 Hibernate가 메모리의 객체 그래프를 따라가며 엔티티마다 작업을 적용하고, 그 결과로 엔티티마다 SQL이 나간다. 데이터베이스의 `ON DELETE CASCADE`와는 이름만 비슷할 뿐 동작 방식이 전혀 다르다.

---

## 2. Post 엔티티와 Member.posts

`com.example.jpa.post` 패키지에 게시글 엔티티를 만든다. 외래 키 `member_id`가 `post` 테이블에 있으므로, 12편의 규칙대로 `Post.member`가 연관관계의 주인이다.

```java
package com.example.jpa.post;

import com.example.jpa.member.Member;
import jakarta.persistence.*;

@Entity
public class Post {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String title;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "member_id")
    private Member member;

    protected Post() {}

    public Post(String title) {
        this.title = title;
    }

    public void assignMember(Member member) {
        this.member = member;
    }

    public Long getId() { return id; }
    public String getTitle() { return title; }
    public Member getMember() { return member; }
}
```

`PostRepository`도 다른 저장소와 같은 방식으로 선언한다.

```java
package com.example.jpa.post;

import org.springframework.data.jpa.repository.JpaRepository;

public interface PostRepository extends JpaRepository<Post, Long> {
}
```

`Member`에는 게시글 목록과 편의 메서드를 추가한다. 우선 cascade 없이 시작한다.

```java
@OneToMany(mappedBy = "member")
private List<Post> posts = new ArrayList<>();

public void addPost(Post post) {
    posts.add(post);          // 반대편: 객체 상태 맞추기
    post.assignMember(this);  // 주인: 외래 키 결정
}

public List<Post> getPosts() { return posts; }
```

---

## 3. cascade가 없으면 자식은 저장되지 않는다

회원에게 게시글 두 개를 붙이고 회원만 저장해 본다.

```java
Member member = new Member("kim", "kim@example.com", 20);
member.addPost(new Post("첫 번째 글"));
member.addPost(new Post("두 번째 글"));

memberRepository.save(member);
```

```sql
insert into member (age, email, name, status, team_id, id)
values (?, ?, ?, ?, ?, default)
```

`member` INSERT만 나가고 `post` INSERT는 없다. `save`는 `em.persist(member)`를 호출할 뿐이고, 영속 상태가 된 것은 `member` 하나다. 게시글은 여전히 비영속(transient) 상태라 Hibernate가 관리하지 않으므로 SQL도 만들지 않는다. 게시글을 저장하려면 `postRepository.save(...)`를 각각 호출해야 한다.

---

## 4. cascade = PERSIST: 저장을 전파한다

`Member.posts`에 cascade를 추가한다.

```java
@OneToMany(mappedBy = "member", cascade = CascadeType.PERSIST)
private List<Post> posts = new ArrayList<>();
```

3장의 코드를 그대로 다시 실행한다.

```sql
insert into member (age, email, name, status, team_id, id)
values (?, ?, ?, ?, ?, default)

insert into post (member_id, title, id) values (?, ?, default)
insert into post (member_id, title, id) values (?, ?, default)
```

`em.persist(member)` 한 번으로 게시글까지 저장됐다. Hibernate는 `member`를 영속 상태로 만든 뒤, cascade 설정이 있는 `posts` 컬렉션을 따라가 각 게시글에 같은 persist 작업을 적용한다. 회원이 먼저 저장되어 식별자가 생겼으므로, 게시글 INSERT의 `member_id`에는 그 값이 들어간다.

여기서 외래 키 값이 올바르게 들어간 것은 cascade 덕분이 아니라, `addPost`가 주인인 `post.member`를 설정했기 때문이다. cascade는 "누구를 저장할지"를 전파할 뿐, 외래 키를 무엇으로 채울지는 여전히 12편의 연관관계 주인 규칙을 따른다.

### 4.1 CascadeType의 종류

`CascadeType`의 값은 각각 `EntityManager`의 작업 하나에 대응한다.

| 값 | 전파되는 작업 | 의미 |
| --- | --- | --- |
| `PERSIST` | `em.persist()` | 부모를 저장하면 자식도 저장 |
| `MERGE` | `em.merge()` | 부모를 병합하면 자식도 병합 |
| `REMOVE` | `em.remove()` | 부모를 삭제하면 자식도 삭제 |
| `REFRESH` | `em.refresh()` | 부모를 DB에서 다시 읽으면 자식도 다시 읽음 |
| `DETACH` | `em.detach()` | 부모를 준영속으로 만들면 자식도 준영속 |
| `ALL` | 위의 모든 작업 | 전부 전파 |

여러 개를 함께 지정할 수도 있다(`cascade = {CascadeType.PERSIST, CascadeType.REMOVE}`). Spring Data JPA의 `save`는 새 엔티티면 `persist`, 아니면 `merge`를 호출하므로, 이미 저장된 회원에 게시글을 붙여 `save`하는 흐름까지 고려하면 `MERGE`도 함께 필요해진다. 이 글의 예제는 회원이 게시글의 생명주기를 완전히 책임지는 경우라 아래에서 `ALL`을 사용한다.

---

## 5. cascade = REMOVE: 삭제를 전파한다

이번에는 회원을 삭제해 본다. 먼저 cascade가 `PERSIST`뿐일 때 게시글이 있는 회원을 삭제하면, `member` DELETE가 나가는 순간 `post.member_id`가 가리킬 대상이 없어지므로 외래 키 제약 조건 위반으로 실패한다.

`REMOVE`가 포함되도록 `cascade = CascadeType.ALL`로 바꾸고 다시 실행한다. 저장 후 `em.flush()`, `em.clear()`로 영속성 컨텍스트를 비운 상태에서 시작한다.

```java
Member found = memberRepository.findById(memberId).orElseThrow();
memberRepository.delete(found);
em.flush();
```

```sql
select m1_0.id, m1_0.age, m1_0.email, m1_0.name, m1_0.status, m1_0.team_id
from member m1_0
where m1_0.id=?

select p1_0.member_id, p1_0.id, p1_0.title
from post p1_0
where p1_0.member_id=?

delete from post where id=?
delete from post where id=?
delete from member where id=?
```

SQL을 보면 cascade의 동작 원리가 그대로 드러난다.

1. `em.remove(member)`가 호출되면 Hibernate는 삭제를 전파할 자식을 알아야 한다. 그래서 LAZY였던 `posts` 컬렉션을 **조회해서 초기화**한다.
2. 컬렉션의 게시글마다 `em.remove`를 적용한다.
3. flush 시점에 자식부터 **한 건씩** DELETE를 보내고 마지막에 회원을 삭제한다.

게시글이 1,000개라면 SELECT 후 DELETE가 1,000번 나간다. 엔티티를 하나씩 메모리에 올려 처리하는 방식이기 때문이다. 대량 삭제가 필요하면 벌크 연산을 쓰는 것이 낫다.

### 5.1 데이터베이스의 ON DELETE CASCADE와 비교

| 구분 | JPA cascade | DB `ON DELETE CASCADE` |
| --- | --- | --- |
| 동작 위치 | 애플리케이션(Hibernate) | 데이터베이스 |
| 동작 방식 | 자식을 조회해 엔티티마다 DELETE | 부모 행 삭제 시 DB가 자식 행을 삭제 |
| 영속성 컨텍스트 | 자식 엔티티의 상태도 삭제로 바뀜 | DB가 지운 사실을 알지 못함 |
| 스키마 | 외래 키 정의와 무관 | 외래 키 제약 조건에 정의 |

Hibernate가 생성하는 외래 키 DDL에는 기본적으로 `ON DELETE CASCADE`가 붙지 않는다. `cascade = REMOVE`를 설정해도 스키마는 그대로이고, 삭제는 오직 애플리케이션이 보내는 DELETE로 이루어진다. DB 수준 삭제를 원하면 Hibernate 전용 `@OnDelete` 애노테이션 같은 별도 방법이 있지만, 이 경우 영속성 컨텍스트가 삭제 사실을 모른다는 점을 감안해야 한다.

---

## 6. orphanRemoval: 관계가 끊긴 자식을 삭제한다

회원은 그대로 두고 게시글 하나만 지우고 싶을 때가 있다. 컬렉션에서 빼는 것만으로 삭제되게 하는 옵션이 `orphanRemoval`이다. **고아(orphan)** 란 부모와의 관계가 끊긴 자식 엔티티를 말한다.

먼저 `orphanRemoval` 없이 컬렉션에서 게시글을 빼 본다.

```java
Member found = memberRepository.findById(memberId).orElseThrow();
found.getPosts().remove(0);
em.flush();
```

```sql
select m1_0.id, m1_0.age, m1_0.email, m1_0.name, m1_0.status, m1_0.team_id
from member m1_0
where m1_0.id=?

select p1_0.member_id, p1_0.id, p1_0.title
from post p1_0
where p1_0.member_id=?
```

컬렉션을 초기화하는 SELECT만 나가고 DELETE도 UPDATE도 없다. 12편에서 본 대로 `Member.posts`는 `mappedBy` 쪽이라 이 컬렉션의 변경은 SQL에 반영되지 않는다. 게시글은 데이터베이스에 그대로 남는다.

이제 `orphanRemoval = true`를 추가한다. 이 글에서 최종으로 사용할 매핑이다.

```java
@OneToMany(mappedBy = "member", cascade = CascadeType.ALL, orphanRemoval = true)
private List<Post> posts = new ArrayList<>();
```

같은 코드를 실행하면 flush 시점에 DELETE가 추가된다.

```sql
delete from post where id=?
```

Hibernate는 flush할 때 컬렉션의 현재 내용과 조회 당시 상태를 비교해 빠진 요소를 찾고, 그 요소에 삭제를 적용한다. 변경 감지가 필드 값을 비교하듯, 컬렉션 요소의 변화를 감지하는 것이다.

### 6.1 REMOVE와 orphanRemoval의 차이

| 상황 | `cascade = REMOVE` | `orphanRemoval = true` |
| --- | --- | --- |
| 부모를 삭제 | 자식 삭제 | 자식 삭제 |
| 컬렉션에서 자식을 제거 | 아무 일도 없음 | 자식 삭제 |

부모를 삭제하면 자식도 모두 고아가 되므로, `orphanRemoval = true`만 있어도 부모 삭제 시 자식이 함께 삭제된다. 주로 `cascade = ALL`과 함께 써서 "부모가 자식의 생명주기를 완전히 관리한다"는 뜻을 표현한다.

하나 주의할 점이 있다. `orphanRemoval`이 걸린 컬렉션은 내용을 바꿔야지, `this.posts = new ArrayList<>()`처럼 **컬렉션 객체 자체를 교체하면 안 된다**. Hibernate는 처음 받은 컬렉션 래퍼로 변화를 추적하는데, 그 참조가 사라지면 무엇이 고아가 됐는지 판단할 수 없어 예외를 던진다. 전부 지우려면 `posts.clear()`를 쓴다. 이 글의 `Member`에 `posts` setter를 두지 않은 이유이기도 하다.

---

## 7. 언제 쓰고, 언제 쓰지 말아야 하나

cascade와 orphanRemoval은 다음 두 조건을 **모두** 만족할 때 쓴다.

1. **생명주기가 같다**: 자식은 부모와 함께 생기고, 부모 없이 존재할 이유가 없다.
2. **소유자가 하나다**: 그 자식을 참조하는 엔티티가 부모 하나뿐이다.

이 시리즈의 `Member`-`Post`는 "회원이 탈퇴하면 그 회원의 글도 지운다"는 정책을 가정했기 때문에 조건을 만족한다. 같은 연관관계라도 정책이 "탈퇴해도 글은 남긴다"라면 cascade를 걸면 안 된다. cascade는 기술 선택이 아니라 **도메인 규칙**을 코드로 옮긴 것이다.

### 7.1 쓰면 안 되는 경우

- **Team → Member**: 팀과 회원은 각자 독립적으로 존재한다. `Team.members`에 `cascade = REMOVE`를 걸면 팀 하나를 지웠을 때 소속 회원이 전부 삭제되고, 회원에 걸린 cascade를 따라 그 회원들의 게시글까지 연쇄적으로 사라진다.
- **자식을 다른 엔티티도 참조할 때**: 예를 들어 다른 회원이 게시글을 북마크하는 엔티티가 있다면, 작성자 삭제가 게시글 삭제로 전파되면서 북마크가 가리키던 게시글이 사라진다. 외래 키 위반으로 실패하거나, 다른 사람의 데이터가 의도치 않게 정리된다.
- **`@ManyToOne` 쪽에 거는 경우**: `Post.member`에 `cascade = REMOVE`를 걸면 게시글 하나를 지울 때 작성자 회원이 삭제된다. cascade는 보통 부모 → 자식 방향의 `@OneToMany` 쪽에만 둔다.

판단이 서지 않으면 cascade를 걸지 않고, 자식 저장소로 직접 저장·삭제하는 쪽이 안전하다. 코드가 조금 길어질 뿐 SQL이 어디서 나가는지 명확해진다.

---

## 8. 정리

cascade는 데이터베이스 기능이 아니라 `EntityManager` 작업을 연관 엔티티로 전파하는 기능이다. `PERSIST`는 부모를 저장할 때 자식도 persist하고, `REMOVE`는 부모를 삭제할 때 자식 컬렉션을 조회해 한 건씩 DELETE를 보낸다. 외래 키 값을 정하는 것은 여전히 연관관계의 주인이므로, 편의 메서드로 주인 쪽을 설정하는 일은 cascade와 별개로 필요하다.

orphanRemoval은 부모 컬렉션에서 빠진 자식을 flush 시점에 삭제한다. `mappedBy` 컬렉션에서 요소를 빼는 것만으로는 아무 SQL도 나가지 않기 때문에 생긴 옵션이다. 두 기능 모두 자식의 생명주기가 부모에 완전히 속하고 소유자가 하나일 때만 쓰고, Team-Member처럼 독립적인 엔티티 사이에는 걸지 않는다.

---

참고:
- [Jakarta Persistence Specification](https://jakarta.ee/specifications/persistence/)
- [Jakarta Persistence API - CascadeType](https://jakarta.ee/specifications/persistence/3.2/apidocs/jakarta.persistence/jakarta/persistence/cascadetype)
- [Hibernate ORM User Guide - Cascading entity state transitions](https://docs.jboss.org/hibernate/orm/current/userguide/html_single/Hibernate_User_Guide.html#pc-cascade)
- [Spring Data JPA Reference - Persisting Entities](https://docs.spring.io/spring-data/jpa/reference/jpa/entity-persistence.html)
