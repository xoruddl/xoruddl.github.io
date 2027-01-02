---
layout: post
title: "Spring Security (11) - 필터 예외와 @RestControllerAdvice, 공통 오류 형식 유지하기"
date: 2027-01-02 16:11:46 +0900
categories: ["Spring", "Spring Security"]
tags: ["spring security", "restcontrolleradvice", "authenticationentrypoint", "exceptiontranslationfilter", "onceperrequestfilter", "오류 처리"]
---

Spring Security (10)에서는 `AuthenticationEntryPoint`와 `AccessDeniedHandler`를 등록해 `401`과 `403`을 나누고 응답 본문을 공통 형식으로 맞췄다. 다만 토큰이 틀렸든 만료됐든 없든, 로그인에 실패했든 모두 "인증이 필요합니다."라는 같은 응답이 나갔다.

이번 글에서는 직접 만든 필터 안에서 실패를 처리하는 방법을 다룬다. 그리고 Spring MVC에서 익숙한 `@RestControllerAdvice`가 보안 필터의 오류를 왜 처리하지 못하는지, 그 상황에서 오류 형식을 하나로 유지하려면 어떻게 하는지 정리한다.

---

## 1. 틀린 토큰을 그냥 넘기면 생기는 문제

8편의 `JwtAuthenticationFilter`는 토큰 검증에 실패해도 인증 정보를 넣지 않고 다음 필터로 넘긴다. 그래서 틀린 토큰을 보낸 요청은 익명으로 처리되고, 10편의 진입점을 거쳐 `401`이 된다. 결과 코드는 맞지만 아쉬운 점이 있다.

- 클라이언트는 토큰을 안 보낸 것인지, 틀린 토큰을 보낸 것인지, **만료된** 토큰을 보낸 것인지 구분할 수 없다. 만료라면 토큰을 다시 받으면 되고, 위조되거나 깨진 토큰이라면 다시 로그인해야 한다. 응답이 같으면 클라이언트가 다음 행동을 정할 수 없다.
- 틀린 토큰을 보낸 요청도 `permitAll()` 경로는 통과한다. 자격 증명이 잘못됐다는 신호를 서버가 무시하는 셈이다.

그래서 8편에서 정한 "어떤 경우든 다음 필터로 넘긴다"는 동작을 일부 수정한다. **토큰을 보냈는데 그 토큰이 검증에 실패했다면** 필터가 그 자리에서 `401`로 끝낸다. 토큰을 아예 보내지 않은 요청은 지금처럼 넘겨서 인가 규칙에 맡긴다. 허용 여부를 인가 규칙 한 곳에서 판단한다는 원칙은 그대로이고, "보낸 자격 증명이 틀렸다"는 인증 단계의 실패만 인증 필터가 직접 처리하는 것이다.

---

## 2. 필터에서 바로 `401`로 끝내기

필터가 10편에서 만든 진입점을 생성자에서 함께 받아 직접 사용하도록 바꾼다.

```java
public class JwtAuthenticationFilter extends OncePerRequestFilter {

    private static final String BEARER_PREFIX = "Bearer ";

    private final JwtProvider jwtProvider;
    private final AuthenticationEntryPoint entryPoint;

    public JwtAuthenticationFilter(JwtProvider jwtProvider, AuthenticationEntryPoint entryPoint) {
        this.jwtProvider = jwtProvider;
        this.entryPoint = entryPoint;
    }

    @Override
    protected boolean shouldNotFilter(HttpServletRequest request) {
        return request.getRequestURI().startsWith("/api/auth/");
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
            } catch (ExpiredJwtException e) {
                reject(request, response, new CredentialsExpiredException("만료된 토큰입니다."));
                return; // 다음 필터로 넘기지 않고 여기서 끝낸다
            } catch (JwtException | IllegalArgumentException e) {
                reject(request, response, new BadCredentialsException("유효하지 않은 토큰입니다."));
                return;
            }
        }

        filterChain.doFilter(request, response);
    }

    private void reject(HttpServletRequest request,
                        HttpServletResponse response,
                        AuthenticationException exception) throws ServletException, IOException {
        SecurityContextHolder.clearContext();
        entryPoint.commence(request, response, exception);
    }

    private Authentication toAuthentication(Claims claims) {
        LoginMember loginMember = new LoginMember(
                Long.valueOf(claims.getSubject()),
                claims.get("username", String.class),
                Role.valueOf(claims.get("role", String.class)));

        return UsernamePasswordAuthenticationToken.authenticated(
                loginMember, null,
                List.of(new SimpleGrantedAuthority("ROLE_" + loginMember.role().name())));
    }
}
```

달라진 부분은 세 곳이다.

**`catch` 블록.** 검증에 실패하면 진입점을 호출해 `401` 응답을 쓰고, `filterChain.doFilter(...)`를 호출하지 않은 채 `return`한다. 2편에서 본 대로 필터가 다음 단계로 넘기지 않으면 요청은 거기서 끝난다. 8편에서 본 `ExpiredJwtException`은 만료를 뜻하므로 따로 잡아 `CredentialsExpiredException`으로, 나머지 실패는 `BadCredentialsException`으로 바꿔 진입점에 넘긴다. 둘 다 Spring Security의 `AuthenticationException` 하위 타입이다.

**`shouldNotFilter`.** `OncePerRequestFilter`가 제공하는 메서드로, `true`를 돌려주면 그 요청에는 이 필터가 실행되지 않는다. `/api/auth/**`는 로그인처럼 토큰 없이 호출하는 API다. 만료된 `accessToken`을 습관적으로 헤더에 붙여 보내는 클라이언트도 이 API들은 쓸 수 있어야 하므로 검사에서 뺀다.

**생성자의 `entryPoint`.** 필터가 응답을 직접 만들지 않고 10편의 진입점에 맡기기 위해 받는다.

### 진입점이 예외에 따라 다른 응답을 쓰게 하기

10편의 진입점은 어떤 예외가 와도 같은 응답을 썼다. 필터가 넘겨준 예외 타입을 보고 코드와 메시지를 고르도록 `commence`를 바꾼다.

```java
@Override
public void commence(HttpServletRequest request,
                     HttpServletResponse response,
                     AuthenticationException authException) throws IOException {
    ErrorResponse body;
    if (authException instanceof CredentialsExpiredException) {
        body = new ErrorResponse("TOKEN_EXPIRED", "만료된 토큰입니다.");
    } else if (authException instanceof BadCredentialsException) {
        body = new ErrorResponse("INVALID_TOKEN", "유효하지 않은 토큰입니다.");
    } else {
        body = new ErrorResponse("UNAUTHORIZED", "인증이 필요합니다.");
    }

    response.setHeader(HttpHeaders.WWW_AUTHENTICATE, "Bearer");
    errorWriter.write(response, HttpStatus.UNAUTHORIZED, body);
}
```

상태 코드는 셋 다 `401`이고 `code`만 다르다. 클라이언트는 `TOKEN_EXPIRED`를 받았을 때만 토큰 재발급을 시도하면 된다.

마지막으로 `SecurityConfig`에서 필터를 만들 때 진입점을 함께 넘긴다. 10편 설정에서 `addFilterAfter` 한 줄만 바뀐다.

```java
.addFilterAfter(new JwtAuthenticationFilter(jwtProvider, entryPoint), LogoutFilter.class);
```

---

## 3. 왜 예외를 던지지 않고 진입점을 직접 호출할까

필터에서 `throw new BadCredentialsException(...)`으로 예외를 던지면 더 간단해 보인다. 하지만 그렇게 하면 기대한 응답이 나오지 않는다.

10편에서 본 대로 `ExceptionTranslationFilter`는 **자기 뒤에서 실행된 것**이 던진 예외를 받아 응답으로 바꾼다. 그런데 우리 필터는 8편에서 `LogoutFilter` 뒤, 즉 `ExceptionTranslationFilter`보다 **앞**에 넣었다.

```
... ──▶ JwtAuthenticationFilter ──▶ ... ──▶ ExceptionTranslationFilter ──▶ AuthorizationFilter ──▶ 컨트롤러
              │ 여기서 던진 예외는                      ▲
              │ 이 필터가 받을 수 없다                   └ 자기 뒤에서 던진 예외만 받는다
              ▼
        서블릿 컨테이너까지 올라간다
```

앞쪽 필터에서 던진 예외는 아무도 응답으로 바꿔 주지 않은 채 서블릿 컨테이너까지 올라가고, 결국 서버 오류(`500`)로 처리될 수 있다. 그래서 필터가 같은 진입점 객체를 직접 호출했다. 이렇게 하면 "토큰 없음"은 `ExceptionTranslationFilter`를 거쳐, "틀린 토큰"은 우리 필터에서 바로 처리되지만 **응답을 만드는 객체는 하나**라서 형식이 항상 같다.

10편에서 로그인 실패 예외가 `ExceptionTranslationFilter`에 잡혔던 것도 같은 원리다. 컨트롤러는 그 필터보다 뒤에서 실행된다.

---

## 4. `@RestControllerAdvice`는 왜 필터의 오류를 처리하지 못할까

Spring MVC로 API를 만들어 봤다면 오류 응답은 `@RestControllerAdvice`에 모아 두는 것이 익숙할 것이다. 그런데 거기에 `AccessDeniedException`이나 `AuthenticationException` 처리 메서드를 만들어도 토큰 없음, 틀린 토큰, 역할 부족 같은 오류에는 호출되지 않는다.

이유는 위치다. `@RestControllerAdvice`의 `@ExceptionHandler`는 `DispatcherServlet` **안에서** 동작한다. 요청에 맞는 컨트롤러를 찾거나 실행하다가 예외가 나면 `DispatcherServlet`이 이를 예외 처리기들에 넘기고, 그중 하나가 `@ExceptionHandler` 메서드를 호출하는 구조다.

반면 보안 필터는 2편에서 본 대로 `DispatcherServlet`보다 **앞**에 있다. 필터에서 요청이 거부되면 요청은 `DispatcherServlet`에 들어가지도 않으므로 그 안의 예외 처리기가 관여할 기회가 없다.

```
요청 ──▶ [ 보안 필터 체인 ] ──▶ [ DispatcherServlet ──▶ 컨트롤러 ]
          여기서 난 실패는            여기서 난 예외만
          EntryPoint / Handler가     @RestControllerAdvice가 처리
          처리
```

| 실패가 난 위치 | 응답을 만드는 곳 |
| --- | --- |
| 보안 필터 체인 (토큰 검증, 인가) | `AuthenticationEntryPoint`, `AccessDeniedHandler` |
| `DispatcherServlet` 안 (라우팅, 요청 본문 변환, 컨트롤러 실행) | `@RestControllerAdvice`의 `@ExceptionHandler` |

---

## 5. 두 경로가 같은 응답 형식을 쓰게 하기

오류 응답을 만드는 경로는 두 갈래로 나뉠 수밖에 없다. 대신 두 갈래가 **같은 응답 객체**를 쓰게 하면 클라이언트 입장에서는 차이가 없다. 10편의 `ErrorResponse`를 컨트롤러 쪽 예외 처리기도 그대로 반환한다.

이 서버에서 컨트롤러 안쪽에서 나는 예외는 두 가지가 있었다. 5편의 아이디 중복과 7편의 로그인 실패다.

```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(DuplicateUsernameException.class)
    public ResponseEntity<ErrorResponse> handleDuplicateUsername(DuplicateUsernameException e) {
        return ResponseEntity.status(HttpStatus.CONFLICT)
                .body(new ErrorResponse("DUPLICATE_USERNAME", "이미 사용 중인 아이디입니다."));
    }

    @ExceptionHandler(BadCredentialsException.class)
    public ResponseEntity<ErrorResponse> handleLoginFailure(BadCredentialsException e) {
        return ResponseEntity.status(HttpStatus.UNAUTHORIZED)
                .body(new ErrorResponse("LOGIN_FAILED", "아이디 또는 비밀번호가 올바르지 않습니다."));
    }
}
```

로그인 실패는 `AuthService`가 호출한 `AuthenticationManager`에서, 즉 컨트롤러 실행 중에 난 예외다. `DispatcherServlet` 안에서 발생했으므로 `@RestControllerAdvice`가 받을 수 있다. 10편에서는 받아 주는 처리기가 없어 이 예외가 필터까지 올라갔지만, 이제 여기서 먼저 처리되어 로그인에 알맞은 메시지로 응답한다.

경로는 둘이지만 클라이언트가 받는 JSON의 모양은 `{"code": ..., "message": ...}`로 같다. 새로운 오류 코드를 추가할 때는 그 오류가 어느 경로에서 나는지 먼저 확인하고, 해당 경로의 처리기에 추가한다.

> `@PreAuthorize` 같은 메서드 단위 보안을 쓰면 `AccessDeniedException`이 컨트롤러 실행 중, 즉 `DispatcherServlet` 안에서 발생한다. 이때 `@RestControllerAdvice`에 `Exception` 전체를 잡는 처리기가 있으면 보안 예외를 먼저 가로채 `500`으로 응답할 수 있으니 주의한다. 이 시리즈는 메서드 단위 보안을 다루지 않는다.

---

## 6. 동작 확인하기

```bash
curl -i http://localhost:8080/api/members/me
# 401  {"code":"UNAUTHORIZED","message":"인증이 필요합니다."}

curl -i -H "Authorization: Bearer wrong-token" http://localhost:8080/api/members/me
# 401  {"code":"INVALID_TOKEN","message":"유효하지 않은 토큰입니다."}

curl -i -H "Authorization: Bearer wrong-token" http://localhost:8080/api/health
# 401  {"code":"INVALID_TOKEN","message":"유효하지 않은 토큰입니다."}

curl -i -X POST http://localhost:8080/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username":"admin","password":"wrong"}'
# 401  {"code":"LOGIN_FAILED","message":"아이디 또는 비밀번호가 올바르지 않습니다."}
```

세 번째 요청을 보자. `/api/health`는 `permitAll()` 경로지만, 틀린 토큰을 보냈기 때문에 이제는 필터에서 거절된다. 토큰 없이 호출하면 예전처럼 `200`이다.

만료된 토큰의 응답을 확인하려면 7편의 설정을 잠시 `jwt.access-token-validity=10s`로 바꾸고, 로그인한 뒤 10초를 기다렸다가 호출한다.

```bash
curl -i -H "Authorization: Bearer $MEMBER_TOKEN" http://localhost:8080/api/members/me
# 401  {"code":"TOKEN_EXPIRED","message":"만료된 토큰입니다."}
```

| 상황 | 처리하는 곳 | 응답 |
| --- | --- | --- |
| 토큰 없음 | `ExceptionTranslationFilter` → `ApiAuthenticationEntryPoint` | `401 UNAUTHORIZED` |
| 틀린 토큰 | `JwtAuthenticationFilter` → `ApiAuthenticationEntryPoint` | `401 INVALID_TOKEN` |
| 만료된 토큰 | `JwtAuthenticationFilter` → `ApiAuthenticationEntryPoint` | `401 TOKEN_EXPIRED` |
| 역할 부족 | `ExceptionTranslationFilter` → `ApiAccessDeniedHandler` | `403 FORBIDDEN` |
| 로그인 실패 | `DispatcherServlet` → `GlobalExceptionHandler` | `401 LOGIN_FAILED` |
| 아이디 중복 | `DispatcherServlet` → `GlobalExceptionHandler` | `409 DUPLICATE_USERNAME` |

공개 경로에서 틀린 토큰을 거절할지는 정책의 문제다. 이 시리즈는 "보낸 자격 증명이 틀리면 거절한다"는 쪽을 택했다. 공개 경로에서는 토큰을 무시하고 싶다면 `shouldNotFilter`에 그 경로를 더하면 된다.

---

## 7. 정리

직접 만든 필터는 `ExceptionTranslationFilter`보다 앞에 있으므로, 그 안에서 예외를 던지면 응답으로 바뀌지 않고 서블릿 컨테이너까지 올라간다. 그래서 틀린 토큰이나 만료된 토큰 같은 실패는 필터가 진입점을 직접 호출해 응답을 쓰고, 다음 필터로 넘기지 않은 채 끝낸다. 진입점은 넘겨받은 예외 타입에 따라 `TOKEN_EXPIRED`와 `INVALID_TOKEN`을 구분해 응답한다.

`@RestControllerAdvice`는 `DispatcherServlet` 안에서 난 예외만 처리한다. 보안 필터는 그보다 앞에서 동작하므로 토큰 검증과 인가의 실패는 진입점과 거부 처리기가 응답을 만든다. 반대로 로그인 실패처럼 컨트롤러 실행 중에 난 예외는 `@RestControllerAdvice`가 받을 수 있다. 경로가 둘로 나뉘는 것은 피할 수 없으니, 두 경로가 같은 `ErrorResponse`를 쓰게 해서 클라이언트가 받는 형식을 하나로 유지한다.

---

참고:
- [Spring Security Reference - Servlet Architecture (Handling Security Exceptions)](https://docs.spring.io/spring-security/reference/servlet/architecture.html)
- [Spring Framework Reference - Exceptions](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-servlet/exceptionhandlers.html)
- [Spring Framework Reference - Controller Advice](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-controller/ann-advice.html)
- [Spring Framework API - OncePerRequestFilter](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/web/filter/OncePerRequestFilter.html)
