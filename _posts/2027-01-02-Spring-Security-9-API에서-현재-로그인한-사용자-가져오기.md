---
layout: post
title: "Spring Security (9) - API에서 현재 로그인한 사용자 가져오기"
date: 2027-01-02 16:11:44 +0900
categories: ["Spring", "Spring Security"]
tags: ["spring security", "authenticationprincipal", "principal", "securitycontextholder", "현재 사용자", "인증"]
---

Spring Security (8)에서는 JWT 인증 필터를 만들어 토큰으로 API를 호출할 수 있게 됐다. 그런데 `GET /api/members/me`는 아직 누가 호출하든 `{"message":"내 정보"}`라는 같은 값을 돌려준다. "내 정보"를 돌려주려면 컨트롤러가 **지금 요청을 보낸 회원이 누구인지** 알아야 한다.

그 정보는 이미 있다. 필터가 `SecurityContextHolder`에 넣어 둔 `Authentication`이다. 이번 글에서는 컨트롤러와 서비스에서 이 값을 꺼내 쓰는 방법을 단계별로 살펴보고, 회원 번호를 바로 받을 수 있도록 principal을 다듬는다.

---

## 1. 방법 1: `Authentication`을 파라미터로 받기

4편에서 본 방법이다. 컨트롤러 메서드에 `Authentication` 타입의 파라미터를 선언하면 Spring MVC가 현재 요청의 `Authentication`을 넣어 준다.

```java
@GetMapping("/api/members/me")
public Map<String, String> me(Authentication authentication) {
    return Map.of("username", authentication.getName());
}
```

8편의 필터는 principal에 아이디 문자열을 넣었으므로 `getName()`은 그 아이디를 돌려준다.

```bash
curl -H "Authorization: Bearer $MEMBER_TOKEN" http://localhost:8080/api/members/me
# {"username":"member1"}
```

동작은 하지만 아쉬운 점이 두 가지 있다.

- 컨트롤러가 알고 싶은 것은 "회원"인데 받는 것은 `Authentication`이다. 필요한 값을 매번 꺼내야 한다.
- 꺼낼 수 있는 것이 아이디뿐이다. 회원을 조회하거나 다른 테이블과 연결할 때는 보통 회원 번호(`id`)가 필요한데, 지금은 아이디로 회원을 한 번 더 찾아야 한다.

---

## 2. principal에 회원 정보를 담기

두 번째 문제부터 해결한다. 4편에서 principal은 "사용자를 식별하는 값"이고 단순한 문자열이 아니어도 된다고 했다. 회원 번호, 아이디, 역할을 묶은 객체를 만들어 principal로 쓴다.

```java
public record LoginMember(Long id, String username, Role role) {
}
```

7편에서 토큰의 `sub` 클레임에 회원 번호를 넣어 두었다. 8편 필터의 `toAuthentication`이 이 값까지 꺼내 `LoginMember`를 만들도록 바꾼다.

```java
private Authentication toAuthentication(Claims claims) {
    LoginMember loginMember = new LoginMember(
            Long.valueOf(claims.getSubject()),
            claims.get("username", String.class),
            Role.valueOf(claims.get("role", String.class)));

    return UsernamePasswordAuthenticationToken.authenticated(
            loginMember, null,
            List.of(new SimpleGrantedAuthority("ROLE_" + loginMember.role().name())));
}
```

달라진 것은 `authenticated(...)`의 첫 번째 인자다. 문자열 대신 `LoginMember`를 넘긴다. 권한 목록은 그대로다.

6편의 `MemberDetails`와 역할이 비슷해 보이지만 쓰이는 곳이 다르다.

| 클래스 | 만들어지는 때 | 담는 것 | 만드는 재료 |
| --- | --- | --- | --- |
| `MemberDetails` | 로그인할 때 | 아이디, **비밀번호 해시**, 권한, 회원 번호 | DB의 회원 |
| `LoginMember` | 로그인 이후의 요청마다 | 회원 번호, 아이디, 역할 | 토큰의 클레임 |

`MemberDetails`는 비밀번호를 비교하기 위한 객체라서 해시를 들고 있어야 한다. 로그인 이후의 요청에는 비밀번호가 필요 없고, 토큰에 담겨 있지도 않다. 그래서 컨트롤러에 전달할 값만 가진 가벼운 객체를 따로 둔다.

> principal을 객체로 바꾸면 `authentication.getName()`은 더 이상 아이디를 돌려주지 않는다. principal이 문자열도 `UserDetails`도 아니면 `getName()`은 그 객체의 `toString()` 결과를 돌려주기 때문이다. 4편에서 `AdminMemberController`에 넣은 로그도 아이디 대신 `LoginMember[id=1, ...]` 형태로 찍힌다. 아래 방법으로 principal을 직접 받으면 이 문제가 없다.

---

## 3. 방법 2: `@AuthenticationPrincipal`로 principal 받기

이제 첫 번째 문제를 해결한다. 파라미터에 `@AuthenticationPrincipal`을 붙이면 `Authentication` 전체가 아니라 그 안의 **principal만** 꺼내서 넣어 준다.

`MemberService`에 회원을 번호로 찾는 메서드를 추가하고, 컨트롤러가 실제 회원 정보를 돌려주게 한다.

```java
@Transactional(readOnly = true)
public Member getMember(Long id) {
    return memberRepository.findById(id)
            .orElseThrow(() -> new IllegalArgumentException("회원을 찾을 수 없습니다."));
}
```

```java
@GetMapping("/api/members/me")
public MemberResponse me(@AuthenticationPrincipal LoginMember loginMember) {
    Member member = memberService.getMember(loginMember.id());
    return MemberResponse.from(member);
}
```

컨트롤러는 `Authentication`이 무엇인지 몰라도 된다. "로그인한 회원"을 파라미터로 받아 회원 번호를 바로 쓴다.

```bash
curl -H "Authorization: Bearer $MEMBER_TOKEN" http://localhost:8080/api/members/me
# {"id":2,"username":"member1","role":"USER"}

curl -H "Authorization: Bearer $ADMIN_TOKEN" http://localhost:8080/api/members/me
# {"id":1,"username":"admin","role":"ADMIN"}
```

같은 API인데 토큰에 따라 다른 회원의 정보가 나온다. 요청 본문이나 경로에 회원 번호를 받지 않았다는 점이 중요하다. 회원 번호를 `GET /api/members/2`처럼 요청에서 받으면 다른 사람의 번호를 넣어 볼 수 있지만, 토큰에서 꺼낸 번호는 호출한 사람이 바꿀 수 없다.

### 로그인하지 않은 요청에서는 `null`이다

`@AuthenticationPrincipal LoginMember`는 principal의 타입이 `LoginMember`일 때만 값을 넣어 준다. 4편에서 본 익명 사용자의 principal은 `"anonymousUser"`라는 문자열이므로 타입이 맞지 않고, 이때 파라미터에는 `null`이 들어온다.

`/api/members/me`는 `authenticated()` 규칙이 있어 익명 요청이 컨트롤러까지 오지 않는다. 하지만 `permitAll()`로 열어 둔 API에서 이 애노테이션을 쓰면 `null`을 받을 수 있다.

```java
@GetMapping("/api/health")
public Map<String, String> health(@AuthenticationPrincipal LoginMember loginMember) {
    String who = (loginMember == null) ? "guest" : loginMember.username();
    return Map.of("status", "ok", "user", who);
}
```

"로그인했으면 이름을 보여 주고 아니면 손님으로 대한다" 같은 API에서는 이 성질을 그대로 이용하면 된다. 반대로 로그인이 꼭 필요한 API라면 `null` 검사를 컨트롤러에 넣지 말고 인가 규칙에서 `authenticated()`로 막는다.

---

## 4. 방법 3: 전용 애노테이션 만들기

`@AuthenticationPrincipal LoginMember`를 컨트롤러마다 반복하는 대신, 이를 감싼 애노테이션을 만들 수 있다.

```java
@Target(ElementType.PARAMETER)
@Retention(RetentionPolicy.RUNTIME)
@AuthenticationPrincipal
public @interface CurrentMember {
}
```

```java
@GetMapping("/api/members/me")
public MemberResponse me(@CurrentMember LoginMember loginMember) {
    return MemberResponse.from(memberService.getMember(loginMember.id()));
}
```

동작은 방법 2와 완전히 같다. 이름이 의도를 더 잘 드러내고, 컨트롤러 코드에서 Spring Security의 애노테이션이 보이지 않게 된다는 차이만 있다. 공식 문서도 이 방식을 안내한다. API가 몇 개 없다면 방법 2로 충분하다.

---

## 5. 관리자 API도 실제 데이터로 바꾸기

3편부터 고정된 목록을 돌려주던 관리자 API도 실제 회원 목록을 돌려주게 한다. 누가 조회했는지 로그로 남긴다.

```java
@RestController
public class AdminMemberController {

    private static final Logger log = LoggerFactory.getLogger(AdminMemberController.class);

    private final MemberRepository memberRepository;

    public AdminMemberController(MemberRepository memberRepository) {
        this.memberRepository = memberRepository;
    }

    @GetMapping("/api/admin/members")
    public List<MemberResponse> members(@AuthenticationPrincipal LoginMember loginMember) {
        log.info("회원 목록 조회: {}", loginMember.username());
        return memberRepository.findAll().stream()
                .map(MemberResponse::from)
                .toList();
    }
}
```

이 컨트롤러 안에는 "관리자인지 확인하는" 코드가 없다. 3편의 `hasRole("ADMIN")` 규칙이 먼저 걸러 주므로, 여기까지 온 요청은 이미 관리자의 요청이다. 컨트롤러는 **누구인지**만 받아 쓰고, **해도 되는지**는 인가 규칙에 맡긴다.

---

## 6. 서비스 계층에서는 어떻게 가져오나

컨트롤러가 아닌 곳에서도 현재 사용자가 필요할 때가 있다. 방법은 두 가지다.

**파라미터로 넘겨받는다.** 컨트롤러가 받은 값을 서비스 메서드의 인자로 전달한다.

```java
memberService.getMember(loginMember.id());
```

**`SecurityContextHolder`에서 직접 꺼낸다.** 4편에서 본 대로 같은 스레드 안이라면 어디서든 조회할 수 있다.

```java
Authentication authentication = SecurityContextHolder.getContext().getAuthentication();
LoginMember loginMember = (LoginMember) authentication.getPrincipal();
```

기본은 첫 번째 방법을 쓴다. 메서드 시그니처만 봐도 무엇이 필요한지 드러나고, 테스트할 때 값을 넘기기만 하면 된다. 두 번째 방법은 서비스가 보이지 않는 곳에서 값을 가져오므로, 인증 정보가 없는 상황(스케줄러, 다른 스레드)에서 호출되면 예상하지 못한 오류가 난다. 익명 요청이면 principal이 문자열이라 위 코드의 형 변환도 실패한다.

두 번째 방법은 작성자나 수정자를 자동으로 기록하는 공통 기능처럼, 모든 메서드에 인자를 추가하기 어려운 곳에 한정해 쓴다.

---

## 7. 방법 비교와 정리

| 방법 | 컨트롤러가 받는 것 | 적합한 경우 |
| --- | --- | --- |
| `Authentication` 파라미터 | 인증 정보 전체 | 권한 목록 등 principal 외의 값도 필요할 때 |
| `@AuthenticationPrincipal LoginMember` | principal 객체 | 대부분의 API |
| `@CurrentMember LoginMember` | principal 객체 | 같은 선언이 여러 컨트롤러에 반복될 때 |
| `SecurityContextHolder` 직접 조회 | 인증 정보 전체 | 인자를 넘기기 어려운 공통 기능 |

네 방법 모두 같은 곳, 필터가 `SecurityContextHolder`에 넣어 둔 `Authentication`에서 값을 가져온다. 그래서 컨트롤러에서 무엇을 받을 수 있는지는 **필터가 principal에 무엇을 넣었는지**로 정해진다. 이 글에서는 principal을 아이디 문자열에서 `LoginMember`로 바꿔 회원 번호를 바로 받을 수 있게 했다.

회원 번호는 요청에서 받지 않고 토큰에서 꺼낸 principal의 값을 쓴다. 호출한 사람이 바꿀 수 없는 값이기 때문이다. 그리고 컨트롤러는 누구인지만 받아 쓰고, 호출해도 되는지는 인가 규칙에 맡긴다.

---

참고:
- [Spring Security Reference - Spring MVC Integration (@AuthenticationPrincipal)](https://docs.spring.io/spring-security/reference/servlet/integrations/mvc.html)
- [Spring Security Reference - Servlet Authentication Architecture](https://docs.spring.io/spring-security/reference/servlet/authentication/architecture.html)
- [Spring Security Reference - Anonymous Authentication](https://docs.spring.io/spring-security/reference/servlet/authentication/anonymous.html)
- [Spring Security API - AuthenticationPrincipal](https://docs.spring.io/spring-security/reference/api/java/org/springframework/security/core/annotation/AuthenticationPrincipal.html)
