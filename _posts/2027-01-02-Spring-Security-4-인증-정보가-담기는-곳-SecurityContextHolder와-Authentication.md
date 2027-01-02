---
layout: post
title: "Spring Security (4) - 인증 정보가 담기는 곳, SecurityContextHolder와 Authentication"
date: 2027-01-02 15:50:02 +0900
categories: ["Spring", "Spring Security"]
tags: ["spring security", "securitycontextholder", "authentication", "grantedauthority", "authenticationmanager", "인증"]
---

Spring Security (3)에서는 `/api/admin/**`에 `hasRole("ADMIN")`이라는 규칙을 걸었다. 그런데 `AuthorizationFilter`는 "이 요청의 사용자가 `ADMIN`인지"를 어떻게 알까? 2편에서 본 것처럼 앞쪽 필터가 사용자를 확인하고 뒤쪽 필터가 판단한다면, 두 필터 사이에 정보를 주고받는 약속된 장소가 있어야 한다.

이번 글에서는 그 장소인 `SecurityContextHolder`와 그 안에 담기는 `Authentication`의 구조를 살펴본다. 뒤에서 토큰 인증 필터를 직접 만들 때, 필터가 해야 할 일이 결국 "이 장소에 올바른 값을 넣는 것"이라는 점을 이해하기 위한 준비다.

---

## 1. 전체 구조: 세 겹의 상자

인증 정보는 세 겹으로 포장되어 있다.

```
SecurityContextHolder
└─ SecurityContext
   └─ Authentication
      ├─ principal    : 누구인가
      ├─ credentials  : 무엇으로 증명했는가
      └─ authorities  : 무엇을 할 수 있는가
```

| 이름 | 역할 |
| --- | --- |
| `SecurityContextHolder` | 현재 요청의 `SecurityContext`를 보관하는 곳 |
| `SecurityContext` | `Authentication` 하나를 담는 상자 |
| `Authentication` | 현재 사용자를 나타내는 객체 |

Spring Security는 `SecurityContextHolder`가 **어떻게 채워졌는지는 따지지 않는다.** 값이 들어 있으면 그것을 현재 인증된 사용자로 취급한다. 그래서 인증 필터의 임무는 단순하게 요약된다. 요청의 자격 증명을 확인하고, 맞다면 `Authentication`을 만들어 여기에 넣는다.

---

## 2. `Authentication`: 현재 사용자를 나타내는 객체

`Authentication`은 세 가지 정보를 담는다.

- **principal**: 사용자를 식별하는 값이다. 아이디·비밀번호 방식에서는 보통 사용자 정보 객체가 들어가지만, 단순한 문자열이어도 된다. 이 글에서는 이해하기 쉽게 `"admin"` 같은 회원의 아이디 문자열을 넣는다.
- **credentials**: 본인임을 증명한 값이다. 보통 비밀번호다. 인증이 끝난 뒤에는 유출되지 않도록 비워 두는 경우가 많다.
- **authorities**: 사용자에게 부여된 권한 목록이다. 다음 장에서 본다.

`Authentication`은 인터페이스이고 인증 방식에 따라 여러 구현체가 있다. 이 시리즈에서는 Spring Security가 제공하는 `UsernamePasswordAuthenticationToken`을 쓴다. 이름은 아이디·비밀번호 방식에서 왔지만, principal과 권한을 담는 범용 구현체로 쓸 수 있다.

다음은 "인증이 끝난" `Authentication`을 만드는 코드다.

```java
Authentication authentication = UsernamePasswordAuthenticationToken.authenticated(
        "admin",                                           // principal
        null,                                              // credentials (보관하지 않는다)
        List.of(new SimpleGrantedAuthority("ROLE_ADMIN"))  // authorities
);
```

`authenticated(...)`는 이름 그대로 "확인이 끝난" 사용자를 만드는 메서드다. `SecurityContextHolder`에는 이렇게 확인이 끝난 `Authentication`을 넣는다.

---

## 3. `GrantedAuthority`: 권한은 문자열 하나

`authorities`는 `GrantedAuthority`의 목록이다. `GrantedAuthority`는 사실상 권한 이름을 나타내는 문자열 하나를 감싼 객체이고, 가장 흔한 구현체가 위에서 쓴 `SimpleGrantedAuthority`다.

3편에서 `hasRole("ADMIN")`이 `ROLE_ADMIN` 권한을 확인한다고 했다. 이제 두 조각이 연결된다.

```
인가 규칙                      Authentication의 authorities
hasRole("ADMIN")     ◀──▶    "ROLE_ADMIN"
hasRole("DEVICE")    ◀──▶    "ROLE_DEVICE"
```

`AuthorizationFilter`는 `SecurityContextHolder`에서 `Authentication`을 꺼내고, 그 `authorities`에 규칙이 요구하는 이름이 있는지 비교한다. 인가 판단의 실체는 이 문자열 비교다.

---

## 4. `SecurityContextHolder`에 넣고 꺼내기

### 넣기

`Authentication`을 현재 요청의 인증 정보로 등록하는 코드는 세 줄이다.

```java
SecurityContext context = SecurityContextHolder.createEmptyContext();
context.setAuthentication(authentication);
SecurityContextHolder.setContext(context);
```

공식 문서는 기존 컨텍스트의 값을 바꾸지 말고 이렇게 빈 컨텍스트를 새로 만들어 교체하라고 권한다.

### 꺼내기

어디서든 같은 스레드 안이라면 현재 사용자를 조회할 수 있다.

```java
Authentication authentication = SecurityContextHolder.getContext().getAuthentication();
String name = authentication.getName();
Collection<? extends GrantedAuthority> authorities = authentication.getAuthorities();
```

컨트롤러에서는 더 간단하다. 메서드 파라미터로 `Authentication`을 선언하면 Spring MVC가 현재 사용자를 넣어 준다. 3편의 `AdminMemberController`에 로그를 한 줄 추가해 보자.

```java
@RestController
public class AdminMemberController {

    private static final Logger log = LoggerFactory.getLogger(AdminMemberController.class);

    @GetMapping("/api/admin/members")
    public List<String> members(Authentication authentication) {
        log.info("회원 목록 조회: {}", authentication.getName());
        return List.of("member-1", "member-2");
    }
}
```

아직은 인증 필터가 없어 이 메서드까지 요청이 도달하지 않는다.

### 요청이 끝나면 지워진다

`SecurityContextHolder`는 기본적으로 `ThreadLocal`, 즉 **스레드마다 따로 가지는 저장 공간**을 사용한다. 서블릿 환경에서는 요청 하나를 스레드 하나가 처리하므로, 필터에서 넣은 값을 같은 요청을 처리하는 컨트롤러와 서비스에서 그대로 꺼낼 수 있다.

스레드는 요청이 끝나면 다른 요청에 재사용된다. 값이 남아 있으면 다음 요청이 엉뚱한 사용자로 처리될 수 있는데, 2편에서 언급한 대로 `FilterChainProxy`가 요청 처리가 끝날 때 컨텍스트를 비워 준다. 직접 지우는 코드를 쓸 필요는 없다.

3편에서 세션을 `STATELESS`로 설정했으므로, 이 서버에서 인증 정보는 요청 하나가 처리되는 동안에만 존재한다. 다음 요청은 다시 토큰으로 처음부터 인증한다.

---

## 5. 인증되지 않은 요청에는 무엇이 들어 있나

토큰 없이 들어온 요청이라고 해서 `Authentication`이 비어 있는 채로 `AuthorizationFilter`에 도착하지는 않는다. 2편의 필터 목록에 있던 `AnonymousAuthenticationFilter`가, 앞선 필터들이 아무것도 넣지 않았을 때 **익명 사용자를 나타내는 `Authentication`** 을 대신 넣어 준다.

익명 사용자와 인증되지 않은 사용자 사이에 개념적인 차이는 없다. "아무도 아닌 상태"를 `null` 대신 객체로 표현해서, 뒤쪽 필터가 값이 없는 경우를 따로 처리하지 않아도 되게 한 것이다. `hasRole("ADMIN")` 규칙은 익명 사용자에게 `ROLE_ADMIN`이 없으니 자연스럽게 거부한다.

### 직접 확인하기

익명 `Authentication`을 눈으로 확인해 보자. 3편 설정에서 `/api/health`는 `permitAll()`이라 토큰 없이도 컨트롤러까지 도달한다. 1편의 `HealthController`에 로그를 한 줄 추가한다.

```java
@RestController
public class HealthController {

    private static final Logger log = LoggerFactory.getLogger(HealthController.class);

    @GetMapping("/api/health")
    public Map<String, String> health() {
        Authentication authentication = SecurityContextHolder.getContext().getAuthentication();
        log.info("현재 사용자: {} {} {}", authentication.getClass().getSimpleName(),
                authentication.getName(), authentication.getAuthorities());
        return Map.of("status", "ok");
    }
}
```

`curl -i http://localhost:8080/api/health`를 호출하면 로그에 `현재 사용자: AnonymousAuthenticationToken anonymousUser [ROLE_ANONYMOUS]`가 찍힌다. 토큰을 보내지 않았는데도 `null`이 아니라 `anonymousUser`라는 이름과 `ROLE_ANONYMOUS` 권한을 가진 익명 `Authentication`이 들어 있다. 이 이름과 권한은 Spring Security의 기본값이다.

익명인지 아닌지는 `401`과 `403`을 가르는 기준이 된다.

---

## 6. 자료에서 만나는 `AuthenticationManager`

Spring Security 자료를 읽다 보면 `AuthenticationManager`라는 이름을 자주 만난다. 자격 증명을 검증하는 과정을 표준화한 것으로, 아직 확인되지 않은 자격 증명을 담은 `Authentication`을 넘기면 검증을 마친 `Authentication`을 돌려준다.

이 시리즈에서는 인증을 두 곳에서 하고, 두 곳의 방식이 다르다.

| 시점 | 확인하는 것 | 방법 |
| --- | --- | --- |
| 로그인할 때 | 아이디와 비밀번호 | `AuthenticationManager`에 맡긴다 |
| 로그인 이후의 요청 | `accessToken` | 필터가 직접 확인해 `SecurityContextHolder`에 넣는다 |

비밀번호 비교는 Spring Security가 이미 잘 만들어 둔 구조를 쓰고, 토큰 확인은 직접 만든다. 1장에서 본 대로 Spring Security는 `SecurityContextHolder`가 어떻게 채워졌는지 따지지 않으므로 두 방식을 함께 써도 문제가 없다.

---

## 7. 정리

인증된 사용자 정보는 `SecurityContextHolder` → `SecurityContext` → `Authentication` 순서로 담긴다. `Authentication`은 누구인지(principal), 무엇으로 증명했는지(credentials), 무엇을 할 수 있는지(authorities)를 가지고, `hasRole("ADMIN")` 같은 인가 규칙은 authorities 안의 `ROLE_ADMIN`이라는 이름과 비교된다.

`SecurityContextHolder`는 스레드 단위로 값을 보관하므로 필터에서 넣은 인증 정보를 컨트롤러에서 꺼낼 수 있고, 요청이 끝나면 `FilterChainProxy`가 비운다. 인증되지 않은 요청에는 익명 사용자를 나타내는 `Authentication`이 들어간다.

결국 인증 필터가 할 일은 "검증하고, `Authentication`을 만들어, `SecurityContextHolder`에 넣는 것"이다.

---

참고:
- [Spring Security Reference - Servlet Authentication Architecture](https://docs.spring.io/spring-security/reference/servlet/authentication/architecture.html)
- [Spring Security Reference - Anonymous Authentication](https://docs.spring.io/spring-security/reference/servlet/authentication/anonymous.html)
- [Spring Security Reference - Authorize HttpServletRequests](https://docs.spring.io/spring-security/reference/servlet/authorization/authorize-http-requests.html)
