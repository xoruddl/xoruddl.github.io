---
layout: post
title: "Spring Security (13) - 인터셉터와 Security 필터의 차이 이해하기"
date: 2027-01-02 16:11:48 +0900
categories: ["Spring", "Spring Security"]
tags: ["spring security", "handlerinterceptor", "filter", "dispatcherservlet", "error dispatch", "인증"]
---

지금까지 토큰 인증을 보안 필터로 구현했다. 그런데 Spring MVC만으로도 비슷한 일을 할 수 있다. `HandlerInterceptor`에서 토큰을 검사하는 방식이고, Spring Security를 도입하기 전의 프로젝트에서 흔히 볼 수 있다.

두 방식은 "컨트롤러 앞에서 토큰을 검사한다"는 점에서 같아 보이지만 검사가 일어나는 **위치**가 다르고, 그 차이가 응답 코드와 오류 처리 경로까지 바꾼다. 이번 글에서는 같은 예제를 인터셉터로 구현했다고 가정하고 필터 방식과 비교한다. 인터셉터 인증을 Security 필터로 옮길 때 무엇이 달라지는지 미리 알아 두기 위한 글이다.

---

## 1. 인터셉터로 구현하면 이런 모양이다

`HandlerInterceptor`는 Spring MVC가 제공하는 기능으로, 컨트롤러 메서드가 실행되기 직전(`preHandle`)과 직후에 끼어들 수 있다. `preHandle`이 `false`를 반환하거나 예외를 던지면 컨트롤러는 호출되지 않는다.

비교를 위해 8편의 필터와 같은 일을 하는 인터셉터를 만들어 보면 다음과 같다. 7~8편의 `JwtProvider`를 그대로 사용한다.

```java
@Component
public class JwtInterceptor implements HandlerInterceptor {

    private static final String BEARER_PREFIX = "Bearer ";

    private final JwtProvider jwtProvider;

    public JwtInterceptor(JwtProvider jwtProvider) {
        this.jwtProvider = jwtProvider;
    }

    @Override
    public boolean preHandle(HttpServletRequest request, HttpServletResponse response, Object handler) {
        if (!(handler instanceof HandlerMethod)) {
            return true; // 컨트롤러 메서드가 아닌 핸들러(정적 리소스 등)는 검사하지 않는다
        }

        String header = request.getHeader(HttpHeaders.AUTHORIZATION);
        if (header == null || !header.startsWith(BEARER_PREFIX)) {
            throw new UnauthorizedException("인증이 필요합니다.");
        }

        try {
            Claims claims = jwtProvider.parse(header.substring(BEARER_PREFIX.length()));
            request.setAttribute("memberId", Long.valueOf(claims.getSubject()));
            return true;
        } catch (JwtException | IllegalArgumentException e) {
            throw new UnauthorizedException("유효하지 않은 토큰입니다.");
        }
    }
}
```

`UnauthorizedException`은 이 예시를 위해 만든 평범한 `RuntimeException`이다. 첫 번째 `if`는 인터셉터 인증 코드에서 자주 보이는 형태로, 컨트롤러 메서드(`HandlerMethod`)가 아닌 핸들러는 그냥 통과시킨다. 이 한 줄이 3장에서 응답 코드 차이를 만든다. 인터셉터는 적용할 경로와 함께 Spring MVC 설정에 등록한다.

```java
@Configuration
public class WebConfig implements WebMvcConfigurer {

    private final JwtInterceptor jwtInterceptor;

    public WebConfig(JwtInterceptor jwtInterceptor) {
        this.jwtInterceptor = jwtInterceptor;
    }

    @Override
    public void addInterceptors(InterceptorRegistry registry) {
        registry.addInterceptor(jwtInterceptor)
                .addPathPatterns("/api/admin/**", "/api/members/**");
    }
}
```

간단하고, 예외를 던지면 `@RestControllerAdvice`가 받아 주니 오류 형식을 맞추기도 쉽다. 작은 프로젝트에서 이 방식을 택하는 이유다. 다만 위 코드에는 빠진 것이 있다. 회원가입(`POST /api/members`)은 같은 경로 패턴에 걸리므로 HTTP 메서드를 보고 예외로 빼야 하고, 관리자 역할 확인도 인터셉터를 경로별로 나누거나 그 안에서 경로를 직접 비교해 구현해야 한다.

---

## 2. 가장 큰 차이: 어디에서 실행되는가

2편에서 본 요청 흐름에 인터셉터의 자리를 더해 보자.

```
요청
 │
 ▼
[ 서블릿 필터 ]  ← Spring Security는 여기서 인증·인가를 끝낸다
 │
 ▼
[ DispatcherServlet ]
 │  ① 요청을 처리할 핸들러(컨트롤러 메서드)를 찾는다   ← 라우팅
 │  ② 인터셉터 preHandle                             ← 인터셉터 인증은 여기
 │  ③ 컨트롤러 인자를 준비한다 (요청 본문 파싱, 검증)
 │  ④ 컨트롤러 메서드 실행
 ▼
응답
```

필터는 `DispatcherServlet` **바깥**에서, 인터셉터는 **안**에서 실행된다. 더 정확히는, 인터셉터는 `DispatcherServlet`이 **이 요청을 처리할 핸들러를 찾은 뒤**에야 그 핸들러에 딸려 실행된다.

| 단계 | Security 필터 방식 | 인터셉터 방식 |
| --- | --- | --- |
| 인증 검사 시점 | 라우팅 **전** | 라우팅 **후** |
| 요청 본문 파싱 | 인증 검사 뒤 | 인증 검사 뒤 |
| 검사 범위 | 체인이 맡은 모든 요청 | 핸들러가 정해지고, 등록한 경로 패턴에 맞는 요청 |
| 실패 응답을 만드는 곳 | `AuthenticationEntryPoint`, `AccessDeniedHandler` | `@RestControllerAdvice` |

요청 본문 파싱(③)은 두 방식 모두 인증 검사보다 뒤에 일어난다. 토큰 없이 깨진 JSON을 보내면 어느 쪽이든 본문 오류(`400`)보다 인증 오류가 먼저 응답된다. 달라지는 것은 ①, 라우팅과의 순서다.

---

## 3. 없는 경로의 응답이 `404`에서 `401`로 바뀐다

인터셉터에서 필터로 옮긴 뒤 가장 먼저 눈에 띄는 변화다. 토큰 없이 존재하지 않는 경로를 호출해 보자.

```bash
curl -i http://localhost:8080/api/admin/nope
```

**Security 필터 방식**에서는 `401`이다. `AuthorizationFilter`는 컨트롤러가 무엇이 있는지 모른다. 아는 것은 3편에서 적은 경로 패턴뿐이다. `/api/admin/nope`은 `/api/admin/**` 패턴에 맞고 `ADMIN` 역할이 필요한데 요청은 익명이므로 거부한다. 요청은 `DispatcherServlet`에 도달하지 못했으니, 그 경로에 컨트롤러가 있는지 없는지는 확인된 적조차 없다.

**인터셉터 방식**에서는 순서가 반대다. `DispatcherServlet`이 먼저 핸들러를 찾고, 인터셉터는 그 결과에 따라 실행된다. 그래서 인증 없이도 라우팅 단계의 응답이 나갈 수 있다.

- 없는 경로: Spring Boot 기본 설정에서는 어떤 컨트롤러에도 맞지 않는 요청을 정적 리소스 처리기가 받는다. 1장의 인터셉터는 `HandlerMethod`가 아닌 핸들러를 통과시키므로, 정적 리소스 처리기가 파일을 찾지 못해 `404`를 응답한다.
- 지원하지 않는 HTTP 메서드: 경로는 맞는데 메서드가 맞지 않으면 핸들러를 찾는 단계에서 `405`가 결정된다. 인터셉터는 호출되지도 않는다.

| 토큰 없는 요청 | 인터셉터 방식 | Security 필터 방식 |
| --- | --- | --- |
| 없는 경로 `GET /api/admin/nope` | `404` | `401` |
| 지원하지 않는 메서드 `DELETE /api/admin/members` | `405` | `401` |
| 있는 경로 `GET /api/admin/members` | `401` | `401` |

인터셉터에 `HandlerMethod` 확인이 없다면 정적 리소스 처리기에도 인터셉터가 실행되어 없는 경로가 `401`이 될 수 있다. 인터셉터 방식의 결과는 이렇게 인터셉터를 어떻게 작성했는지에 따라 달라지고, 필터 방식의 결과는 경로 패턴만으로 정해진다.

올바른 토큰을 보내면 두 방식의 결과는 다시 같아진다. 필터 방식에서도 인가를 통과한 요청은 `DispatcherServlet`으로 들어가 `404`나 `405`를 받는다.

```bash
curl -i -H "Authorization: Bearer $ADMIN_TOKEN" http://localhost:8080/api/admin/nope   # 404
```

### 이 변화는 버그가 아니다

필터 방식의 동작은 보안 관점에서 오히려 낫다. 인증하지 않은 호출자가 `404`와 `401`의 차이로 어떤 경로가 실제로 존재하는지 알아낼 수 없기 때문이다. 다만 동작이 바뀐 것은 사실이므로, 옮길 때 다음을 점검한다.

- 인증 없이 `404`나 `405`를 기대하던 테스트와 클라이언트 코드
- 응답 코드 비율로 알림을 거는 모니터링 (`404`가 줄고 `401`이 늘어난다)
- 어떤 규칙에도 없는 경로의 응답. 3편에서 마지막을 `denyAll()`로 닫았으므로 `/unknown` 같은 경로는 익명이면 `401`, 인증된 사용자면 `403`이다

---

## 4. 오류 응답이 만들어지는 경로가 다르다

인터셉터에서 던진 예외는 `DispatcherServlet` 안에서 발생하므로 컨트롤러의 예외와 같은 길을 간다. `@RestControllerAdvice`에 `UnauthorizedException` 처리 메서드 하나만 두면 끝이다.

필터 방식에서는 11편에서 본 대로 이 길을 쓸 수 없다. 요청이 `DispatcherServlet`에 들어가기 전에 끝나기 때문이다. 그래서 옮길 때 해야 할 일이 생긴다.

- `@RestControllerAdvice`에 있던 인증 오류 응답을 `AuthenticationEntryPoint`와 `AccessDeniedHandler`로 옮긴다.
- 두 경로가 같은 응답 객체(10편의 `ErrorResponse`)를 쓰게 해서 형식을 맞춘다.
- 인터셉터가 `request.setAttribute(...)`로 넘기던 사용자 정보는 `SecurityContextHolder`에 넣고, 컨트롤러에서는 9편처럼 `@AuthenticationPrincipal`로 받는다.

---

## 5. 내부 오류 전달(`ERROR` 디스패치)도 검사 대상이 된다

3편에서 설명을 미뤄 둔 규칙을 다시 볼 차례다.

```java
.dispatcherTypeMatchers(DispatcherType.ERROR).permitAll()
```

Spring Boot는 처리되지 않은 예외나 오류 상태가 생기면 요청을 서블릿 컨테이너 내부에서 `/error` 경로로 다시 보내 오류 응답 본문을 만든다. 이 내부 전달을 `ERROR` 디스패치라고 한다. 인터셉터 방식에서는 인터셉터를 `/error`에 등록하지 않았으니 신경 쓸 일이 없었다.

Spring Security는 다르다. 보안 필터 체인은 `ERROR` 디스패치에도 적용되고, 인가 규칙도 다시 검사한다. 공식 문서는 첫 요청에서 만든 인증 정보가 이후 디스패치로 이어지더라도 미묘한 차이 때문에 예상치 못한 접근 거부가 생길 수 있다고 경고한다. 위 규칙이 없을 때 관리자 토큰으로 없는 경로를 호출하면 예를 들어 다음 순서로 일이 벌어질 수 있다.

1. 첫 요청은 인가를 통과하고, `DispatcherServlet`이 핸들러를 찾지 못해 `404`로 결정한다.
2. 오류 응답을 만들기 위해 `/error`로 내부 전달이 일어난다.
3. 보안 필터 체인이 다시 실행된다. `OncePerRequestFilter`는 기본적으로 오류 디스패치에서는 실행되지 않으므로 우리 토큰 필터는 건너뛴다. 세션에도 저장하지 않으므로(3편), 요청은 인증 정보가 없는 익명 상태로 평가된다.
4. `/error`는 어떤 허용 규칙에도 없어 `denyAll()`에 걸린다. 클라이언트는 `404` 대신 `401`을 받는다.

올바른 토큰을 보냈는데 `401`이 돌아오니 원인을 찾기 어렵다. `ERROR` 디스패치를 허용하는 규칙이 이 문제를 막는다. 공식 문서도 같은 형태의 규칙을 예시로 보여 준다.

이 규칙을 두면 `404` 응답은 Spring Boot의 기본 오류 형식으로 나간다. 이것까지 `ErrorResponse` 형식으로 맞추고 싶다면, 없는 경로에서 Spring MVC가 던지는 예외(`NoHandlerFoundException`, 정적 리소스 처리기가 받은 경우 `NoResourceFoundException`)를 11편의 `GlobalExceptionHandler`에서 처리한다. 이 예외들은 `DispatcherServlet` 안에서 발생하므로 `@RestControllerAdvice`가 받을 수 있다.

---

## 6. 무엇을 선택할 것인가

Spring Framework 공식 문서는 인터셉터가 보안 계층으로 이상적이지 않다고 명시한다. 인터셉터에 등록한 경로 패턴과 컨트롤러의 실제 경로 매칭이 어긋날 여지가 있기 때문이며, Spring Security나 서블릿 필터 체인에 통합된 방식을 가능한 한 앞 단계에 적용하라고 권한다.

| 관점 | 인터셉터 | Security 필터 |
| --- | --- | --- |
| 구현 난이도 | 낮다. Spring MVC 지식만으로 충분하다 | 필터 체인과 예외 처리 구조를 이해해야 한다 |
| 보호 범위 | 등록한 경로의 핸들러만 | 체인이 맡은 모든 요청 |
| 규칙이 빠졌을 때 | 등록하지 않은 경로는 열린다 | `denyAll()`로 닫아 둘 수 있다 |
| 역할 기반 인가 | 직접 구현 | `hasRole` 등 제공되는 규칙 사용 |
| 오류 처리 | `@RestControllerAdvice` 한 곳 | 진입점·거부 처리기를 따로 구성 |
| 테스트 지원 | 직접 구성 | `spring-security-test` 제공 |

인터셉터는 로깅이나 요청 추적처럼 컨트롤러 실행에 딸린 부가 작업에 잘 맞는다. "이 요청을 받아도 되는가"를 결정하는 일은 가능한 한 앞에서, 빠뜨린 경로가 열리지 않는 방식으로 처리하는 편이 안전하다.

---

## 7. 정리

인터셉터는 `DispatcherServlet`이 핸들러를 찾은 뒤에 실행되고, Security 필터는 `DispatcherServlet`에 들어가기 전에 실행된다. 이 위치 차이 때문에 필터 방식에서는 라우팅보다 인증·인가가 먼저 일어나, 토큰 없이 없는 경로를 호출했을 때의 응답이 `404`에서 `401`로 바뀐다.

오류 응답 경로도 달라진다. 인터셉터의 예외는 `@RestControllerAdvice`가 처리하지만 필터의 실패는 `AuthenticationEntryPoint`와 `AccessDeniedHandler`가 처리한다. 또 Spring Security는 `/error`로의 내부 전달에도 인가 규칙을 적용하므로 `ERROR` 디스패치를 허용하는 규칙이 필요하다.

옮기는 작업은 코드 위치만 바꾸는 일이 아니라 응답 코드와 오류 경로가 함께 바뀌는 일이다.

이 글로 시리즈를 마친다. 돌아보면 흐름은 하나로 이어진다. 회원은 암호화된 비밀번호로 저장되고(5편), 로그인 API가 `AuthenticationManager`로 아이디와 비밀번호를 확인해 토큰을 발급한다(6·7편). 이후 요청은 `DispatcherServlet`보다 앞에 있는 보안 필터 체인을 지나며(2편), 토큰 필터가 `SecurityContextHolder`에 `Authentication`을 넣으면(4·8편) `AuthorizationFilter`가 경로별 규칙으로 판단하고(3편), 컨트롤러는 `@AuthenticationPrincipal`로 지금 누가 호출했는지를 받는다(9편). 실패는 `401`이나 `403` 응답이 되고(10·11편), `accessToken`이 만료되면 `refreshToken`으로 다시 발급받는다(12편). 이 구조를 알고 있으면 처음 보는 보안 설정도 "어떤 필터가 어느 자리에서 무엇을 하는가"로 풀어 읽을 수 있다.

---

참고:
- [Spring Framework Reference - Interception](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-servlet/handlermapping-interceptor.html)
- [Spring Framework Reference - MVC Config: Interceptors](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-config/interceptors.html)
- [Spring Framework Reference - DispatcherServlet Processing](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-servlet/sequence.html)
- [Spring Framework Reference - Exceptions](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-servlet/exceptionhandlers.html)
- [Spring Security Reference - Authorize HttpServletRequests](https://docs.spring.io/spring-security/reference/servlet/authorization/authorize-http-requests.html)
- [Spring Framework API - OncePerRequestFilter](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/web/filter/OncePerRequestFilter.html)
