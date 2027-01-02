---
layout: post
title: "Spring Security (8) - OncePerRequestFilter로 JWT 인증 필터 만들기"
date: 2027-01-02 16:11:43 +0900
categories: ["Spring", "Spring Security"]
tags: ["spring security", "onceperrequestfilter", "jwt", "bearer token", "custom filter", "addfilterafter"]
---

Spring Security (7)에서는 로그인에 성공한 회원에게 `accessToken`을 발급했다. 하지만 그 토큰을 헤더에 넣어 보내도 회원 API는 열리지 않았다. 서버에 토큰을 읽는 코드가 없기 때문이다.

4편에서 인증 필터의 임무를 한 문장으로 정리했다. 자격 증명을 검증하고, `Authentication`을 만들어, `SecurityContextHolder`에 넣는 것이다. 이번 글에서는 `Authorization: Bearer <토큰>` 헤더의 JWT를 검증하는 필터를 직접 만들고, 보안 필터 체인의 알맞은 위치에 끼워 넣는다.

---

## 1. 만들 것 한눈에 보기

코드를 두 조각으로 나눈다.

| 클래스 | 책임 |
| --- | --- |
| `JwtProvider` | 토큰 문자열을 검증하고 안에 담긴 클레임을 꺼낸다 (7편의 클래스에 메서드 추가) |
| `JwtAuthenticationFilter` | 요청 헤더에서 토큰을 꺼내고, 검증 결과를 `SecurityContextHolder`에 넣는다 |

필터가 서명 검증까지 직접 하지 않고 `JwtProvider`에 맡기는 이유는, 토큰을 만드는 쪽과 검증하는 쪽이 같은 키와 같은 규칙을 써야 하기 때문이다. 두 일을 한 클래스에 모아 두면 어긋날 일이 없다.

요청 하나가 처리되는 흐름은 다음과 같다.

```
요청 ──▶ JwtAuthenticationFilter
           1. Authorization 헤더에서 Bearer 토큰을 꺼낸다
           2. JwtProvider로 서명과 만료 시각을 검증하고 클레임을 꺼낸다
           3. 클레임으로 Authentication을 만들어 SecurityContextHolder에 넣는다
           4. 다음 필터로 넘긴다
        ──▶ ... ──▶ AuthorizationFilter (3편의 규칙으로 판단) ──▶ 컨트롤러
```

---

## 2. `JwtProvider`에 검증 추가하기

7편의 `JwtProvider`에 토큰을 검증하는 메서드를 추가한다.

```java
public Claims parse(String token) {
    return Jwts.parser()
            .verifyWith(key)
            .build()
            .parseSignedClaims(token)
            .getPayload();
}
```

`verifyWith(key)`는 발급할 때 쓴 것과 같은 키로 서명을 확인하겠다는 뜻이다. `parseSignedClaims`가 실제 검증을 수행하고, 통과하면 payload에 담긴 클레임(`Claims`)을 돌려준다. 검증에 실패하면 값을 돌려주지 않고 예외를 던진다.

| 상황 | 던져지는 예외 |
| --- | --- |
| 만료 시각(`exp`)이 지났다 | `ExpiredJwtException` |
| 서명이 맞지 않는다 (내용이 바뀌었거나 다른 키로 만들었다) | `SignatureException` |
| JWT 형식이 아니다 | `MalformedJwtException` |

세 예외 모두 `JwtException`의 하위 타입이다. 만료 검사를 따로 호출하지 않았다는 점을 눈여겨보자. `exp` 클레임이 있으면 라이브러리가 서명과 함께 확인한다.

---

## 3. `JwtAuthenticationFilter` 작성하기

필터는 `OncePerRequestFilter`를 상속해 만든다. Spring이 제공하는 필터 기반 클래스로, 요청 하나에 대해 필터가 한 번만 실행되도록 보장하고 `HttpServletRequest`·`HttpServletResponse` 타입의 파라미터를 바로 받을 수 있게 해 준다. 구현할 메서드는 `doFilterInternal` 하나다.

```java
public class JwtAuthenticationFilter extends OncePerRequestFilter {

    private static final String BEARER_PREFIX = "Bearer ";

    private final JwtProvider jwtProvider;

    public JwtAuthenticationFilter(JwtProvider jwtProvider) {
        this.jwtProvider = jwtProvider;
    }

    @Override
    protected void doFilterInternal(HttpServletRequest request,
                                    HttpServletResponse response,
                                    FilterChain filterChain) throws ServletException, IOException {
        String header = request.getHeader(HttpHeaders.AUTHORIZATION);

        if (header != null && header.startsWith(BEARER_PREFIX)) {
            String token = header.substring(BEARER_PREFIX.length());

            try {
                Claims claims = jwtProvider.parse(token);

                SecurityContext context = SecurityContextHolder.createEmptyContext();
                context.setAuthentication(toAuthentication(claims));
                SecurityContextHolder.setContext(context);
            } catch (JwtException | IllegalArgumentException e) {
                // 검증에 실패한 토큰은 인증 정보를 넣지 않고 넘긴다
            }
        }

        filterChain.doFilter(request, response);
    }

    private Authentication toAuthentication(Claims claims) {
        String username = claims.get("username", String.class);
        String role = claims.get("role", String.class);

        return UsernamePasswordAuthenticationToken.authenticated(
                username, null, List.of(new SimpleGrantedAuthority("ROLE_" + role)));
    }
}
```

코드를 순서대로 읽어 보자.

1. `Authorization` 헤더를 읽는다. 값은 `Bearer eyJhbGciOi...` 같은 형태다.
2. `Bearer `로 시작하면 그 뒤의 문자열만 잘라 토큰으로 삼는다.
3. `jwtProvider.parse(token)`으로 검증한다. 통과하면 클레임에서 아이디와 역할을 꺼내 4편에서 본 "인증이 끝난 `Authentication`"을 만들고, 세 줄로 `SecurityContextHolder`에 넣는다.
4. **어떤 경우든** `filterChain.doFilter(...)`로 다음 필터에 넘긴다.

권한 이름은 클레임의 `role` 앞에 `ROLE_`을 붙여 만든다. 6편의 `MemberDetails`와 같은 규칙이고, 3편의 `hasRole("ADMIN")`이 확인하는 이름과 맞는다. principal에는 우선 아이디 문자열을 넣었다.

이 글에서는 가장 단순한 형태로 시작한다. 헤더가 없거나 토큰이 틀려도 이 필터는 요청을 막지 않고, 인증 정보를 넣지 않은 채 넘긴다. 그러면 4편에서 본 대로 익명 사용자로 처리되고, 막을지 말지는 맨 뒤의 `AuthorizationFilter`가 3편의 규칙으로 결정한다.

이렇게 역할을 나누면 `permitAll()`인 `/api/health`는 토큰 없이도 통과하고, 보호된 경로만 거부된다. 필터 안에 "이 경로는 검사하지 않는다" 같은 예외 목록을 따로 둘 필요가 없다. **인증 필터는 "누구인지"만 알아내고, 허용 여부는 인가 규칙 한 곳에서 관리한다.**

세션을 쓰지 않는 서버이므로 인증 정보를 어딘가에 저장하는 코드도 없다. 4편에서 본 대로 요청이 끝나면 `FilterChainProxy`가 컨텍스트를 비우고, 다음 요청은 다시 이 필터에서 토큰으로 인증된다.

---

## 4. 체인에 필터 끼워 넣기

`SecurityConfig`에 필터를 등록한다. 3편과 달라진 곳은 `// 추가` 주석을 단 두 군데, 메서드 파라미터 `jwtProvider`와 `addFilterAfter` 한 줄이다. 5~7편에서 추가한 `PasswordEncoder`, `AuthenticationManager` 빈과 `@EnableConfigurationProperties`는 그대로 둔다.

```java
@Bean
public SecurityFilterChain apiSecurityFilterChain(HttpSecurity http,
                                                  JwtProvider jwtProvider) throws Exception { // 추가
    http
        .authorizeHttpRequests(authorize -> authorize
            .dispatcherTypeMatchers(DispatcherType.ERROR).permitAll()
            .requestMatchers("/api/health").permitAll()
            .requestMatchers(HttpMethod.POST, "/api/members").permitAll()
            .requestMatchers("/api/auth/**").permitAll()
            .requestMatchers("/api/admin/**").hasRole("ADMIN")
            .requestMatchers("/api/members/**").authenticated()
            .anyRequest().denyAll()
        )
        .csrf(csrf -> csrf.disable())
        .sessionManagement(session -> session
            .sessionCreationPolicy(SessionCreationPolicy.STATELESS)
        )
        .formLogin(form -> form.disable())
        .httpBasic(basic -> basic.disable())
        .logout(logout -> logout.disable())
        .addFilterAfter(new JwtAuthenticationFilter(jwtProvider), LogoutFilter.class); // 추가

    return http.build();
}
```

### 어디에 넣을 것인가

`HttpSecurity`는 직접 만든 필터를 넣는 메서드를 세 가지 제공한다. 모두 Spring Security가 알고 있는 필터 클래스를 기준점으로 삼는다.

| 메서드 | 위치 |
| --- | --- |
| `addFilterBefore(filter, 기준.class)` | 기준 필터 바로 앞 |
| `addFilterAfter(filter, 기준.class)` | 기준 필터 바로 뒤 |
| `addFilterAt(filter, 기준.class)` | 기준 필터와 같은 자리 |

인증 필터는 `AuthorizationFilter`보다 반드시 앞에 있어야 한다. 인가를 판단하는 시점에 `SecurityContextHolder`가 이미 채워져 있어야 하기 때문이다. 공식 문서는 직접 만든 인증 필터의 위치로 `LogoutFilter` 뒤를 안내한다. 그 지점이면 인증 정보를 불러오는 `SecurityContextHolderFilter` 같은 앞쪽 필터들이 이미 실행된 뒤다.

이 설정에서 `logout`은 꺼져 있어 `LogoutFilter`가 체인에 없지만, 기준점은 Spring Security가 정해 둔 필터 순서표의 자리를 가리키므로 그대로 쓸 수 있다. 실제 위치는 2편에서 켠 DEBUG 로그의 필터 목록으로 확인한다.

다른 자료에서는 `addFilterBefore(필터, UsernamePasswordAuthenticationFilter.class)`도 자주 보인다. 그 자리도 `AuthorizationFilter`보다 앞이므로 동작은 같다.

### 필터를 빈으로 등록하지 않은 이유

필터를 `new`로 직접 만들어 넘긴 것은 의도한 것이다. `JwtAuthenticationFilter`에 `@Component`를 붙여 빈으로 만들면 문제가 생길 수 있다.

Spring Boot는 `Filter` 타입의 빈을 발견하면 서블릿 컨테이너의 필터로 자동 등록한다. 2편의 그림으로 보면 보안 필터 체인 **안**에 한 번, 체인 **바깥**의 컨테이너 필터로 또 한 번, 같은 필터가 두 번 다른 순서로 실행될 수 있다. 그래서 보안 필터는 보통 빈으로 만들지 않는다. 대신 필터가 필요로 하는 `JwtProvider`를 빈으로 두고, 설정 메서드에서 주입받아 필터에 넘겼다.

꼭 빈으로 만들어야 한다면 `FilterRegistrationBean`으로 그 필터의 컨테이너 등록을 꺼야 한다(`setEnabled(false)`).

---

## 5. 동작 확인하기

애플리케이션을 다시 실행한다. 메모리 DB라 회원이 사라졌으므로 일반 회원을 다시 가입시키고, 관리자와 일반 회원으로 각각 로그인해 토큰을 변수에 담아 둔다.

```bash
curl -s -X POST http://localhost:8080/api/members \
  -H "Content-Type: application/json" \
  -d '{"username":"member1","password":"pass1234"}'

ADMIN_TOKEN=$(curl -s -X POST http://localhost:8080/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username":"admin","password":"admin1234"}' \
  | sed 's/.*"accessToken":"\([^"]*\)".*/\1/')

MEMBER_TOKEN=$(curl -s -X POST http://localhost:8080/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username":"member1","password":"pass1234"}' \
  | sed 's/.*"accessToken":"\([^"]*\)".*/\1/')
```

`sed` 부분은 응답 JSON에서 `accessToken` 값만 잘라 내는 명령이다. 이제 토큰을 바꿔 가며 호출해 본다.

```bash
# 관리자 토큰으로 관리자 API → 200, ["member-1","member-2"]
curl -i -H "Authorization: Bearer $ADMIN_TOKEN" http://localhost:8080/api/admin/members

# 회원 토큰으로 회원 API → 200, {"message":"내 정보"}
curl -i -H "Authorization: Bearer $MEMBER_TOKEN" http://localhost:8080/api/members/me

# 관리자 토큰으로 회원 API → 200 (authenticated()는 역할을 따지지 않는다)
curl -i -H "Authorization: Bearer $ADMIN_TOKEN" http://localhost:8080/api/members/me

# 회원 토큰으로 관리자 API → 403
curl -i -H "Authorization: Bearer $MEMBER_TOKEN" http://localhost:8080/api/admin/members
```

첫 번째 요청에서는 4편에서 `AdminMemberController`에 추가한 로그에 `admin`이 찍힌다. 필터가 넣은 `Authentication`이 컨트롤러까지 전달된 것이다. 네 번째 요청은 인증은 됐지만 `ROLE_ADMIN`이 없어 거부된다. 1편에서 정리한 인가 실패, `403`이 맞다.

다만 토큰이 없거나 틀린 경우의 응답은 아직 기대와 다르다.

```bash
curl -i http://localhost:8080/api/members/me                                        # 403
curl -i -H "Authorization: Bearer wrong-token" http://localhost:8080/api/members/me   # 403
```

누구인지 확인하지 못한 요청이므로 `401`이 나와야 하는데 `403`이 나온다. 응답 본문도 우리가 정한 형식이 아니라 Spring Boot의 기본 오류 형식이다.

---

## 6. 토큰만 보고 인증한다는 것

이 필터는 요청을 처리하면서 **DB를 조회하지 않는다.** 아이디와 역할을 토큰의 클레임에서 꺼내 그대로 믿는다. 서명이 맞으면 서버가 발급한 내용 그대로라는 뜻이므로 믿어도 된다. 요청마다 회원 테이블을 조회하지 않아도 된다는 점이 JWT를 쓰는 큰 이유다.

대신 감수해야 하는 것이 있다. 토큰은 발급된 순간의 정보를 담고 있다. 발급 뒤에 회원의 역할이 바뀌거나 회원이 탈퇴해도, 이미 나간 토큰은 만료될 때까지 예전 내용으로 통과한다.

| 방식 | 장점 | 단점 |
| --- | --- | --- |
| 토큰의 클레임만 사용 (이 글의 방식) | 요청마다 DB 조회가 없다 | 역할 변경·탈퇴가 토큰이 만료될 때까지 반영되지 않는다 |
| 필터에서 매번 회원을 조회 | 항상 최신 상태로 판단한다 | 모든 요청에 조회가 한 번씩 붙는다 |

다른 자료에서는 필터 안에서 `UserDetailsService.loadUserByUsername`을 호출하는 두 번째 방식도 자주 보인다. 이 시리즈는 첫 번째 방식을 쓰고, 반영이 늦어지는 시간을 줄이기 위해 `accessToken`의 유효 시간을 짧게 둔다.

---

## 7. 정리

JWT 인증 필터는 `OncePerRequestFilter`를 상속해 `doFilterInternal`에서 헤더의 토큰을 꺼내고, `JwtProvider`로 서명과 만료 시각을 검증한 뒤, 클레임으로 만든 `Authentication`을 `SecurityContextHolder`에 넣고 다음 필터로 넘긴다. 이 글의 필터는 토큰이 없거나 틀려도 직접 막지 않고 넘기므로, 허용 여부는 `AuthorizationFilter`가 인가 규칙 한 곳에서 판단한다.

필터는 `addFilterAfter`로 `AuthorizationFilter`보다 앞, 공식 문서가 안내하는 `LogoutFilter` 뒤에 넣는다. 필터를 빈으로 등록하면 서블릿 컨테이너에도 등록되어 두 번 실행될 수 있으므로 `new`로 만들어 `HttpSecurity`에만 넘긴다.

이제 로그인해서 받은 토큰으로 API가 열리고 역할이 맞지 않으면 `403`으로 거부된다. 필터가 DB를 조회하지 않고 토큰의 내용만으로 인증한다는 점, 그래서 유효 시간을 짧게 둔다는 점도 기억해 둔다.

---

참고:
- [Spring Security Reference - Servlet Architecture (Adding Filters to the Filter Chain)](https://docs.spring.io/spring-security/reference/servlet/architecture.html)
- [Spring Security Reference - Servlet Authentication Architecture](https://docs.spring.io/spring-security/reference/servlet/authentication/architecture.html)
- [Spring Security Reference - Authentication Persistence and Session Management](https://docs.spring.io/spring-security/reference/servlet/authentication/session-management.html)
- [Spring Framework API - OncePerRequestFilter](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/web/filter/OncePerRequestFilter.html)
- [JJWT - GitHub README (Reading a JWT)](https://github.com/jwtk/jjwt)
