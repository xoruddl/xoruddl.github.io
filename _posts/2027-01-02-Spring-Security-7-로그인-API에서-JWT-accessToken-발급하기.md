---
layout: post
title: "Spring Security (7) - 로그인 API에서 JWT accessToken 발급하기"
date: 2027-01-02 16:11:42 +0900
categories: ["Spring", "Spring Security"]
tags: ["spring security", "jwt", "jjwt", "accesstoken", "로그인", "인증"]
---

Spring Security (6)에서는 `AuthenticationManager`로 아이디와 비밀번호를 검증할 수 있게 됐다. 검증에 성공한 다음에는 "이 사람은 로그인했다"는 사실을 이후 요청에서도 알아볼 방법이 필요하다.

3편에서 세션을 쓰지 않기로 했으므로, 서버는 로그인에 성공한 회원에게 **토큰**을 발급하고 회원은 이후 요청마다 그 토큰을 보낸다. 이번 글에서는 토큰 형식으로 가장 널리 쓰이는 JWT를 간단히 이해하고, 로그인 API에서 `accessToken`을 발급한다.

---

## 1. JWT는 서명이 붙은 문자열이다

**JWT**(JSON Web Token)는 점(`.`)으로 구분된 세 부분으로 이루어진 문자열이다.

```
eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiIxIiwicm9sZSI6IkFETUlOIn0.Xk3p...
└──── header ──────┘ └──────────── payload ───────────┘ └ signature ┘
```

| 부분 | 내용 |
| --- | --- |
| header | 어떤 알고리즘으로 서명했는지 |
| payload | 토큰에 담은 정보. 항목 하나하나를 **클레임(claim)** 이라고 부른다 |
| signature | header와 payload를 서버의 비밀 키로 서명한 값 |

서버는 토큰을 받으면 같은 비밀 키로 서명을 다시 계산해 본다. payload가 한 글자라도 바뀌었거나 다른 키로 만든 토큰이면 서명이 맞지 않는다. 그래서 서버는 **토큰을 어디에도 저장해 두지 않고도**, 받은 토큰이 자신이 발급한 그대로인지 확인할 수 있다.

알아 둘 점이 두 가지 있다.

- payload는 암호화된 것이 아니다. Base64로 인코딩돼 있을 뿐이라 누구나 풀어서 읽을 수 있다. 비밀번호 같은 민감한 값은 담지 않는다.
- 발급된 토큰은 만료 시각이 될 때까지 유효하다. 서버가 저장하지 않으므로 중간에 하나만 골라 무효로 만들기 어렵다. 그래서 `accessToken`의 유효 시간은 짧게 잡는다.

이 시리즈의 `accessToken`에는 다음 클레임을 담는다.

| 클레임 | 값 | 뜻 |
| --- | --- | --- |
| `sub` | 회원 번호 | 이 토큰의 주인 (subject) |
| `username` | 아이디 | |
| `role` | `USER` 또는 `ADMIN` | |
| `iat` | 발급 시각 | issued at |
| `exp` | 만료 시각 | expiration |

---

## 2. 의존성과 설정값

JWT를 만들고 검증하는 데는 `jjwt` 라이브러리를 쓴다.

```groovy
dependencies {
    implementation 'io.jsonwebtoken:jjwt-api:0.13.0'
    runtimeOnly 'io.jsonwebtoken:jjwt-impl:0.13.0'
    runtimeOnly 'io.jsonwebtoken:jjwt-jackson:0.13.0'
}
```

코드에서 직접 쓰는 것은 `jjwt-api`뿐이고 나머지 둘은 실행할 때만 필요하다.

서명에 쓸 비밀 키와 유효 시간은 설정에서 읽는다. `application.yaml`에 추가한다.

```yaml
jwt:
  secret: 3q2+7wAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA=
  access-token-validity: 30m
```

비밀 키는 32바이트(256비트) 이상의 무작위 값을 Base64로 적은 것이다. 위 값은 형식을 보여 주는 예시이므로 그대로 쓰지 말고 다음 명령으로 새로 만든다.

```bash
openssl rand -base64 32
```

이 값을 자바 객체로 받는 클래스를 만든다. `access-token-validity`는 `accessTokenValidity` 필드에 연결되고, `30m`은 30분을 뜻하는 `Duration`으로 바뀐다.

```java
@ConfigurationProperties("jwt")
public record JwtProperties(String secret, Duration accessTokenValidity) {
}
```

`SecurityConfig`에 애노테이션을 하나 붙여 이 클래스를 등록한다.

```java
@Configuration
@EnableWebSecurity
@EnableConfigurationProperties(JwtProperties.class)
public class SecurityConfig {
    // ...
}
```

> 비밀 키를 아는 사람은 누구든 관리자 토큰을 만들어 낼 수 있다. 실제 서비스에서는 설정 파일에 적어 저장소에 올리지 않고, 환경 변수나 비밀 관리 도구로 주입한다.

---

## 3. 토큰을 만드는 `JwtProvider`

토큰 발급을 맡는 클래스다.

```java
@Component
public class JwtProvider {

    private final SecretKey key;
    private final Duration accessTokenValidity;

    public JwtProvider(JwtProperties properties) {
        this.key = Keys.hmacShaKeyFor(Decoders.BASE64.decode(properties.secret()));
        this.accessTokenValidity = properties.accessTokenValidity();
    }

    public String createAccessToken(Long memberId, String username, Role role) {
        Instant now = Instant.now();

        return Jwts.builder()
                .subject(String.valueOf(memberId))
                .claim("username", username)
                .claim("role", role.name())
                .issuedAt(Date.from(now))
                .expiration(Date.from(now.plus(accessTokenValidity)))
                .signWith(key)
                .compact();
    }
}
```

- 생성자에서 Base64 문자열을 풀어 서명용 키 객체로 만든다. 키가 32바이트보다 짧으면 `Keys.hmacShaKeyFor`가 예외를 던져 애플리케이션이 시작되지 않는다.
- `subject`, `issuedAt`, `expiration`은 1장의 `sub`, `iat`, `exp` 클레임을 채운다. `claim(...)`으로는 직접 정한 이름의 클레임을 넣는다.
- `signWith(key)`가 서명을 붙이고 `compact()`가 최종 문자열을 만든다. 키 길이에 맞는 알고리즘(여기서는 HS256)은 라이브러리가 고른다.

---

## 4. 로그인 서비스와 API

로그인은 두 단계다. 6편에서 준비한 `AuthenticationManager`로 아이디·비밀번호를 검증하고, 성공하면 `JwtProvider`로 토큰을 만든다.

```java
@Service
public class AuthService {

    private final AuthenticationManager authenticationManager;
    private final JwtProvider jwtProvider;

    public AuthService(AuthenticationManager authenticationManager, JwtProvider jwtProvider) {
        this.authenticationManager = authenticationManager;
        this.jwtProvider = jwtProvider;
    }

    public String login(String username, String password) {
        Authentication authentication = authenticationManager.authenticate(
                UsernamePasswordAuthenticationToken.unauthenticated(username, password));

        MemberDetails member = (MemberDetails) authentication.getPrincipal();

        return jwtProvider.createAccessToken(
                member.getMemberId(), member.getUsername(), member.getRole());
    }
}
```

`authenticate`가 돌려준 `Authentication`의 principal은 6편에서 만든 `MemberDetails`다. 여기서 회원 번호, 아이디, 역할을 꺼내 토큰에 담는다. 아이디나 비밀번호가 틀리면 `authenticate`에서 예외가 나므로 토큰을 만드는 줄까지 오지 않는다.

이 서비스는 `SecurityContextHolder`에 아무것도 넣지 않는다. 로그인 요청 자체는 토큰을 만들어 돌려주면 끝이고, 인증 정보가 필요한 것은 그 토큰을 들고 오는 **다음 요청들**이기 때문이다.

컨트롤러는 요청을 받아 서비스에 넘기고 토큰을 JSON으로 돌려준다.

```java
@RestController
public class AuthController {

    public record LoginRequest(String username, String password) {
    }

    public record TokenResponse(String accessToken) {
    }

    private final AuthService authService;

    public AuthController(AuthService authService) {
        this.authService = authService;
    }

    @PostMapping("/api/auth/login")
    public TokenResponse login(@RequestBody LoginRequest request) {
        return new TokenResponse(authService.login(request.username(), request.password()));
    }
}
```

`/api/auth/**`는 3편에서 `permitAll()`로 열어 두었다. 로그인은 아직 토큰이 없는 사람이 호출하는 API이기 때문이다.

---

## 5. 동작 확인하기

5편에서 만든 관리자 계정으로 로그인한다.

```bash
curl -i -X POST http://localhost:8080/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username":"admin","password":"admin1234"}'
# 200  {"accessToken":"eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiIxIiwidXNlcm5hbWUiOi..."}
```

받은 토큰에서 가운데 부분(payload)만 잘라 Base64로 풀어 보면 담긴 내용이 그대로 보인다. [jwt.io](https://jwt.io) 같은 사이트에 붙여 넣어도 된다.

```json
{
  "sub": "1",
  "username": "admin",
  "role": "ADMIN",
  "iat": 1798873902,
  "exp": 1798875702
}
```

`exp`에서 `iat`을 빼면 1800초, 설정한 30분이다. 비밀 키 없이도 내용이 읽힌다는 점을 직접 확인할 수 있다. 읽을 수는 있어도 고칠 수는 없다. `role`을 바꾸면 서명이 맞지 않게 된다.

비밀번호를 틀리게 보내면 토큰이 발급되지 않는다.

```bash
curl -i -X POST http://localhost:8080/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username":"admin","password":"wrong"}'
# 403
```

아직 미완성인 부분이 두 가지 있다.

- 로그인 실패의 응답이 `401`이 아니라 `403`이다. 3편에서 본 것과 같은 이유로, 인증을 요구하는 방법을 아직 등록하지 않았기 때문이다.
- 발급받은 토큰을 헤더에 넣어 보내도 `/api/members/me`는 여전히 `403`이다. 요청에 담긴 토큰을 확인하는 필터가 없어서, 서버는 아직 이 토큰을 읽지 않는다.

---

## 6. 정리

JWT는 header, payload, signature로 이루어진 문자열이다. 서버는 비밀 키로 서명을 검증해 토큰이 자신이 발급한 그대로인지 확인하므로 토큰을 저장해 둘 필요가 없다. payload는 누구나 읽을 수 있으니 민감한 값은 담지 않고, 만료 전에 무효로 만들기 어려우니 유효 시간을 짧게 둔다.

로그인 API는 `AuthenticationManager`로 아이디와 비밀번호를 검증하고, 돌려받은 principal(`MemberDetails`)에서 회원 번호와 역할을 꺼내 `accessToken`을 만든다. 토큰을 만드는 일은 `JwtProvider`가, 서명 키와 유효 시간은 `JwtProperties`가 맡는다.

---

참고:
- [RFC 7519 - JSON Web Token (JWT)](https://datatracker.ietf.org/doc/html/rfc7519)
- [JJWT - GitHub README](https://github.com/jwtk/jjwt)
- [Spring Security Reference - Servlet Authentication Architecture](https://docs.spring.io/spring-security/reference/servlet/authentication/architecture.html)
- [Spring Boot Reference - Type-safe Configuration Properties](https://docs.spring.io/spring-boot/reference/features/external-config.html)
