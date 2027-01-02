---
layout: post
title: "Spring Security (12) - refreshToken으로 accessToken 재발급하고 로그아웃하기"
date: 2027-01-02 16:11:47 +0900
categories: ["Spring", "Spring Security"]
tags: ["spring security", "jwt", "refreshtoken", "accesstoken", "로그아웃", "토큰 재발급"]
---

Spring Security (11)에서는 만료된 `accessToken`을 보낸 요청에 `401`과 `TOKEN_EXPIRED` 코드를 응답하도록 했다. 그런데 `accessToken`의 유효 시간은 30분이다. 지금 상태로는 회원이 30분마다 아이디와 비밀번호를 다시 입력해야 한다.

유효 시간을 늘리면 편해지지만, 7편에서 본 대로 JWT는 만료 전에 무효로 만들기 어려워서 유효 시간이 길수록 탈취됐을 때의 피해가 커진다. 이 문제를 푸는 것이 `refreshToken`이다. 이번 글에서는 `refreshToken`을 발급해 `accessToken`을 재발급하는 API와 로그아웃 API를 만든다.

---

## 1. 토큰을 두 개로 나누는 이유

로그인할 때 성격이 다른 토큰 두 개를 함께 발급한다.

| | `accessToken` | `refreshToken` |
| --- | --- | --- |
| 용도 | API를 호출할 때 인증 | 새 `accessToken`을 받을 때만 사용 |
| 유효 시간 | 짧다 (30분) | 길다 (14일) |
| 전송되는 곳 | 모든 API 요청 | 재발급·로그아웃 API에만 |
| 서버의 검증 | 서명만 확인 (DB 조회 없음) | DB에 저장된 값과 대조 |
| 중간에 무효화 | 어렵다 | DB에서 지우면 된다 |

`accessToken`은 매 요청에 실려 다니므로 노출될 기회가 많다. 대신 수명이 짧아 탈취돼도 곧 쓸모없어진다. `refreshToken`은 수명이 길지만 가끔만 전송되고, 서버가 DB에 저장해 두므로 **언제든 지워서 무효로 만들 수 있다.** 두 토큰이 서로의 약점을 보완한다.

---

## 2. `refreshToken`을 저장할 엔티티

`refreshToken`은 DB에 저장한다. 어느 회원의 것인지와 만료 시각을 함께 기록한다.

```java
@Entity
public class RefreshToken {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, unique = true)
    private String token;

    @Column(nullable = false)
    private Long memberId;

    @Column(nullable = false)
    private Instant expiresAt;

    protected RefreshToken() {
    }

    public RefreshToken(String token, Long memberId, Instant expiresAt) {
        this.token = token;
        this.memberId = memberId;
        this.expiresAt = expiresAt;
    }

    public boolean isExpired(Instant now) {
        return expiresAt.isBefore(now);
    }

    public Long getMemberId() {
        return memberId;
    }
}
```

```java
public interface RefreshTokenRepository extends JpaRepository<RefreshToken, Long> {

    Optional<RefreshToken> findByToken(String token);
}
```

유효 시간은 7편의 설정에 항목을 하나 더해 읽는다.

```yaml
jwt:
  secret: 3q2+7wAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA=
  access-token-validity: 30m
  refresh-token-validity: 14d   # 추가
```

```java
@ConfigurationProperties("jwt")
public record JwtProperties(String secret, Duration accessTokenValidity, Duration refreshTokenValidity) {
}
```

### `refreshToken`은 JWT가 아니어도 된다

이 글에서 `refreshToken`은 JWT가 아니라 **의미 없는 무작위 문자열**로 만든다. JWT의 장점은 서버가 저장하지 않고도 검증할 수 있다는 것인데, `refreshToken`은 어차피 DB에서 찾아 확인한다. 회원 번호와 만료 시각도 DB의 행에 있으므로 토큰 안에 정보를 담을 이유가 없다. 추측할 수 없을 만큼 길고 무작위이기만 하면 된다.

다른 자료에서는 `refreshToken`도 JWT로 만들고 Redis에 저장하는 구성을 자주 볼 수 있다. 저장해 두고 대조한다는 원리는 같다.

> 학습용으로 단순화한 부분이다. 실제 서비스에서는 `refreshToken`을 그대로 저장하지 않고 해시해서 저장하는 편이 안전하다. DB가 유출돼도 저장된 값으로 바로 토큰을 재발급받을 수 없게 하기 위해서다.

---

## 3. 발급, 사용, 폐기를 맡는 `RefreshTokenService`

```java
@Service
public class RefreshTokenService {

    private final RefreshTokenRepository refreshTokenRepository;
    private final Duration validity;
    private final SecureRandom secureRandom = new SecureRandom();

    public RefreshTokenService(RefreshTokenRepository refreshTokenRepository, JwtProperties properties) {
        this.refreshTokenRepository = refreshTokenRepository;
        this.validity = properties.refreshTokenValidity();
    }

    @Transactional
    public String issue(Long memberId) {
        byte[] bytes = new byte[32];
        secureRandom.nextBytes(bytes);
        String token = Base64.getUrlEncoder().withoutPadding().encodeToString(bytes);

        refreshTokenRepository.save(new RefreshToken(token, memberId, Instant.now().plus(validity)));
        return token;
    }

    @Transactional
    public Long use(String token) {
        RefreshToken refreshToken = refreshTokenRepository.findByToken(token)
                .orElseThrow(InvalidRefreshTokenException::new);

        if (refreshToken.isExpired(Instant.now())) {
            throw new InvalidRefreshTokenException();
        }

        refreshTokenRepository.delete(refreshToken);
        return refreshToken.getMemberId();
    }

    @Transactional
    public void revoke(String token) {
        refreshTokenRepository.findByToken(token)
                .ifPresent(refreshTokenRepository::delete);
    }
}
```

| 메서드 | 하는 일 |
| --- | --- |
| `issue` | 무작위 토큰을 만들어 저장하고 돌려준다 |
| `use` | 토큰이 저장돼 있고 만료되지 않았는지 확인한 뒤, **삭제하고** 주인의 회원 번호를 돌려준다 |
| `revoke` | 토큰을 삭제한다 |

`issue`는 `SecureRandom`으로 32바이트를 뽑아 URL에 써도 안전한 Base64 문자열로 바꾼다. `SecureRandom`은 보안 용도로 쓸 수 있는, 예측하기 어려운 난수를 만든다. 일반 `Random`은 쓰면 안 된다.

`use`가 토큰을 확인하고 나서 삭제한다는 점이 중요하다. `refreshToken`은 **한 번만 쓸 수 있다.** 이유는 5장에서 설명한다.

토큰이 없거나 만료됐을 때 던지는 예외는 다음과 같다.

```java
public class InvalidRefreshTokenException extends RuntimeException {

    public InvalidRefreshTokenException() {
        super("유효하지 않은 refreshToken입니다.");
    }
}
```

---

## 4. 로그인, 재발급, 로그아웃 API

7편의 `AuthService`를 고친다. 로그인할 때 토큰 두 개를 함께 돌려주고, 재발급과 로그아웃 메서드를 추가한다. 응답 객체는 컨트롤러 안에 있던 `TokenResponse`를 별도 파일로 꺼내 필드를 하나 더한다.

```java
public record TokenResponse(String accessToken, String refreshToken) {
}
```

```java
@Service
public class AuthService {

    private final AuthenticationManager authenticationManager;
    private final JwtProvider jwtProvider;
    private final RefreshTokenService refreshTokenService;
    private final MemberService memberService;

    public AuthService(AuthenticationManager authenticationManager,
                       JwtProvider jwtProvider,
                       RefreshTokenService refreshTokenService,
                       MemberService memberService) {
        this.authenticationManager = authenticationManager;
        this.jwtProvider = jwtProvider;
        this.refreshTokenService = refreshTokenService;
        this.memberService = memberService;
    }

    public TokenResponse login(String username, String password) {
        Authentication authentication = authenticationManager.authenticate(
                UsernamePasswordAuthenticationToken.unauthenticated(username, password));

        MemberDetails member = (MemberDetails) authentication.getPrincipal();
        return issueTokens(member.getMemberId(), member.getUsername(), member.getRole());
    }

    @Transactional
    public TokenResponse refresh(String refreshToken) {
        Long memberId = refreshTokenService.use(refreshToken);
        Member member = memberService.getMember(memberId);
        return issueTokens(member.getId(), member.getUsername(), member.getRole());
    }

    public void logout(String refreshToken) {
        refreshTokenService.revoke(refreshToken);
    }

    private TokenResponse issueTokens(Long memberId, String username, Role role) {
        String accessToken = jwtProvider.createAccessToken(memberId, username, role);
        String refreshToken = refreshTokenService.issue(memberId);
        return new TokenResponse(accessToken, refreshToken);
    }
}
```

`refresh`의 흐름은 세 줄이다. 받은 `refreshToken`을 사용 처리해 회원 번호를 얻고, 그 번호로 **회원을 DB에서 다시 조회한** 뒤, 새 토큰 두 개를 발급한다.

회원을 다시 조회하는 데는 이유가 있다. 8편에서 `accessToken`은 발급된 순간의 역할을 담고 있어 이후의 변경이 반영되지 않는다고 했다. 재발급할 때 최신 회원 정보로 토큰을 만들면, 역할이 바뀐 회원은 늦어도 다음 재발급 때(최대 30분 뒤) 새 역할이 담긴 토큰을 받는다.

컨트롤러에는 API 두 개를 추가한다.

```java
@RestController
public class AuthController {

    public record LoginRequest(String username, String password) {
    }

    public record RefreshRequest(String refreshToken) {
    }

    private final AuthService authService;

    public AuthController(AuthService authService) {
        this.authService = authService;
    }

    @PostMapping("/api/auth/login")
    public TokenResponse login(@RequestBody LoginRequest request) {
        return authService.login(request.username(), request.password());
    }

    @PostMapping("/api/auth/refresh")
    public TokenResponse refresh(@RequestBody RefreshRequest request) {
        return authService.refresh(request.refreshToken());
    }

    @PostMapping("/api/auth/logout")
    @ResponseStatus(HttpStatus.NO_CONTENT)
    public void logout(@RequestBody RefreshRequest request) {
        authService.logout(request.refreshToken());
    }
}
```

세 API 모두 `/api/auth/**` 아래에 있다. 3편에서 이 경로를 `permitAll()`로 열었고, 11편에서 토큰 필터가 이 경로를 건너뛰게 했다. 재발급은 `accessToken`이 만료된 상태에서 호출하는 API이므로 `accessToken`을 요구하면 안 된다. 요청이 정당한지는 본문의 `refreshToken`으로 확인한다.

마지막으로 11편의 `GlobalExceptionHandler`에 처리기를 하나 추가해, 잘못된 `refreshToken`에도 공통 형식으로 응답한다.

```java
@ExceptionHandler(InvalidRefreshTokenException.class)
public ResponseEntity<ErrorResponse> handleInvalidRefreshToken(InvalidRefreshTokenException e) {
    return ResponseEntity.status(HttpStatus.UNAUTHORIZED)
            .body(new ErrorResponse("INVALID_REFRESH_TOKEN", "다시 로그인해 주세요."));
}
```

---

## 5. 재발급할 때 `refreshToken`도 바꾸는 이유

재발급하면 `accessToken`만 새로 주면 될 것 같은데, 위 코드는 `refreshToken`도 지우고 새로 발급한다. 이를 **토큰 교체(rotation)** 라고 한다.

`refreshToken`이 14일 동안 같은 값이라면, 한 번 탈취된 토큰으로 공격자가 14일 내내 `accessToken`을 받아 낼 수 있다. 쓸 때마다 바꾸면 상황이 달라진다.

- 탈취된 토큰은 정상 사용자가 먼저 재발급을 받는 순간 쓸모없어진다.
- 반대로 공격자가 먼저 쓰면 정상 사용자의 재발급이 실패한다. 사용자는 다시 로그인하게 되고, 서버에는 "이미 사용된 토큰으로 재발급을 시도했다"는 흔적이 남는다.

어느 쪽이든 탈취된 토큰의 수명이 다음 재발급까지로 줄어든다.

---

## 6. 동작 확인하기

로그인하면 토큰 두 개가 함께 온다.

```bash
curl -s -X POST http://localhost:8080/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username":"member1","password":"pass1234"}'
# {"accessToken":"eyJhbGciOi...","refreshToken":"q3Zk1v...A"}
```

받은 `refreshToken`을 변수에 담아 재발급을 요청한다. `Authorization` 헤더는 붙이지 않는다.

```bash
REFRESH_TOKEN=q3Zk1v...A   # 위 응답의 refreshToken 값

curl -i -X POST http://localhost:8080/api/auth/refresh \
  -H "Content-Type: application/json" \
  -d "{\"refreshToken\":\"$REFRESH_TOKEN\"}"
# 200  {"accessToken":"eyJhbGciOi...","refreshToken":"Xw8rT2...g"}
```

새 `accessToken`과 함께 `refreshToken`도 다른 값으로 바뀌어 온다. 같은 요청을 한 번 더 보내면 이미 사용된 토큰이라 거절된다.

```bash
curl -i -X POST http://localhost:8080/api/auth/refresh \
  -H "Content-Type: application/json" \
  -d "{\"refreshToken\":\"$REFRESH_TOKEN\"}"
# 401  {"code":"INVALID_REFRESH_TOKEN","message":"다시 로그인해 주세요."}
```

로그아웃은 새로 받은 `refreshToken`을 보내 지운다. 그 뒤에는 그 토큰으로 재발급받을 수 없다.

```bash
curl -i -X POST http://localhost:8080/api/auth/logout \
  -H "Content-Type: application/json" \
  -d '{"refreshToken":"Xw8rT2...g"}'
# 204
```

---

## 7. 클라이언트의 흐름과 로그아웃의 한계

클라이언트는 다음 순서로 동작한다.

```
1. 로그인            → accessToken, refreshToken을 받아 보관한다
2. API 호출          → Authorization 헤더에 accessToken을 담는다
3. 401 TOKEN_EXPIRED → /api/auth/refresh에 refreshToken을 보낸다
4. 재발급 성공        → 두 토큰을 모두 새 값으로 바꾸고, 실패했던 요청을 다시 보낸다
5. 재발급 실패 (401)  → 보관한 토큰을 지우고 로그인 화면으로 보낸다
6. 로그아웃          → /api/auth/logout에 refreshToken을 보내고, 보관한 토큰을 지운다
```

11편에서 만료된 토큰과 틀린 토큰의 오류 코드를 나눈 이유가 3번이다. 클라이언트는 `TOKEN_EXPIRED`일 때만 재발급을 시도한다.

로그아웃에는 알아 둘 한계가 있다. 로그아웃이 지우는 것은 `refreshToken`뿐이다. 이미 발급된 `accessToken`은 서버가 저장하지 않으므로 지울 수 없고, **만료될 때까지(최대 30분) 계속 유효하다.**

| 로그아웃 이후 | 결과 |
| --- | --- |
| 지운 `refreshToken`으로 재발급 | 실패한다 |
| 아직 만료되지 않은 `accessToken`으로 API 호출 | 성공한다 |

그래서 클라이언트가 로그아웃할 때 보관한 `accessToken`을 스스로 지우는 것이 전제다. 로그아웃 즉시 `accessToken`까지 막아야 한다면, 로그아웃된 토큰의 목록을 서버에 저장해 두고 필터에서 매번 확인하는 방법(차단 목록)을 쓴다. 다만 이렇게 하면 요청마다 저장소를 조회하게 되어 8편에서 얻은 장점이 줄어든다. 이 시리즈는 `accessToken`의 유효 시간을 짧게 두는 것으로 대신한다.

> 이 예제는 회원 한 명이 여러 개의 `refreshToken`을 가질 수 있다. 휴대폰과 노트북에서 각각 로그인한 상태를 허용하는 구성이고, 로그아웃은 요청에 담긴 토큰 하나만 지운다. "모든 기기에서 로그아웃"이 필요하면 그 회원의 `refreshToken`을 전부 지우면 된다. 만료된 토큰이 테이블에 쌓이지 않도록 주기적으로 지우는 작업도 실제 서비스에서는 필요하다.

---

## 8. 정리

`accessToken`은 짧게, `refreshToken`은 길게 유효하다. `accessToken`은 서명만으로 검증해 빠르지만 중간에 무효로 만들 수 없고, `refreshToken`은 DB에 저장해 대조하므로 지우면 바로 무효가 된다. `refreshToken`은 DB에서 찾아 확인하므로 JWT일 필요 없이 무작위 문자열이면 충분하다.

재발급 API는 `refreshToken`을 확인하고 지운 뒤, 회원을 다시 조회해 새 토큰 두 개를 발급한다. 쓸 때마다 `refreshToken`을 바꾸면 탈취된 토큰의 수명이 줄어든다. 로그아웃은 `refreshToken`을 지워 더 이상 재발급받지 못하게 하는 것이고, 이미 발급된 `accessToken`은 만료될 때까지 유효하다는 한계가 있다.

---

참고:
- [RFC 6749 - The OAuth 2.0 Authorization Framework (Refresh Token)](https://datatracker.ietf.org/doc/html/rfc6749#section-1.5)
- [RFC 9700 - Best Current Practice for OAuth 2.0 Security (Refresh Token Protection)](https://datatracker.ietf.org/doc/html/rfc9700)
- [OWASP JSON Web Token Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/JSON_Web_Token_for_Java_Cheat_Sheet.html)
- [Java API - SecureRandom](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/security/SecureRandom.html)
