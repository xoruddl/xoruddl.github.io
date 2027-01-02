---
layout: post
title: "Spring MVC (1) - Spring MVC가 해결하는 문제: 서블릿과 프런트 컨트롤러"
date: 2027-01-02 23:46:58 +0900
categories: ["Spring", "Spring MVC"]
tags: ["spring-mvc", "servlet", "dispatcherservlet", "front-controller", "tomcat", "spring-boot"]
---

Spring Boot로 API를 만드는 예제를 찾아보면 대부분 이런 코드로 시작한다. 메서드 하나에 애노테이션 몇 개를 붙였을 뿐인데 `GET /members/1` 요청에 JSON 응답이 나간다.

```java
@RestController
@RequestMapping("/members")
public class MemberController {

    private final MemberRepository memberRepository;

    public MemberController(MemberRepository memberRepository) {
        this.memberRepository = memberRepository;
    }

    @GetMapping("/{id}")
    public Member findById(@PathVariable Long id) {
        return memberRepository.findById(id);
    }
}
```

편리하지만 이 코드에는 설명되지 않은 부분이 많다. `findById` 메서드는 누가 호출하는가? URL에 들어 있던 문자열 `"1"`은 어떻게 `Long` 타입 `id`가 되는가? 반환한 `Member` 객체는 누가 JSON으로 바꾸는가? 이 과정을 모르면 나중에 "왜 404가 나오지?", "왜 파라미터가 `null`로 들어오지?", "왜 내가 만든 예외 처리가 동작하지 않지?" 같은 상황에서 원인을 찾기 어렵다.

이 시리즈는 Spring Boot 4.x를 기준으로 `Member`라는 회원 API 하나에서 시작해, Spring MVC를 쓰는 방법과 그 아래에서 동작하는 원리를 함께 정리한다. 첫 글에서는 코드를 많이 쓰기보다 **Spring MVC가 없으면 웹 요청을 어떻게 처리해야 하는지**, 그리고 **Spring MVC가 그 위에 어떤 구조를 올렸는지**를 먼저 잡는다.

---

## 1. 시리즈에서 사용할 예제

시리즈 전체에서 회원을 뜻하는 `Member`를 예제로 사용한다. 회원은 이름, 이메일, 나이를 가진다.

```java
public record Member(Long id, String name, String email, Integer age) {
}
```

이 회원을 조회하고 등록하는 API를 만들어 간다.

| 요청 | 하는 일 |
| --- | --- |
| `GET /members/{id}` | 회원 한 명 조회 |
| `GET /members` | 회원 목록 조회 |
| `POST /members` | 회원 등록 |

회원은 데이터베이스가 아니라 메모리에 저장한다. 이 시리즈의 관심사는 데이터를 저장하는 방법이 아니라 **HTTP 요청이 자바 메서드 호출로 바뀌고, 반환값이 다시 HTTP 응답으로 바뀌는 과정**이기 때문이다.

---

## 2. Spring MVC 없이 회원을 조회하면

자바에서 HTTP 요청을 처리하는 표준 기술은 **서블릿(Servlet)** 이다. 서블릿은 "HTTP 요청을 받아 응답을 만드는 자바 클래스"이고, 표준의 정식 이름은 **Jakarta Servlet**이다. 패키지 이름은 `jakarta.servlet`을 쓴다.

서블릿은 혼자 실행되지 않는다. Tomcat 같은 **서블릿 컨테이너**가 서블릿 객체를 만들어 보관하다가, 요청이 들어오면 URL에 맞는 서블릿의 메서드를 호출한다. 네트워크 연결을 받고 HTTP 메시지를 해석하는 일은 컨테이너가 하고, 개발자는 해석된 요청을 가지고 응답을 만드는 부분만 작성한다.

Spring MVC 없이 서블릿만으로 회원 조회를 만들면 다음과 같다. 요청은 `GET /members?id=1` 형태로 받는다고 하자.

```java
@WebServlet("/members")
public class MemberServlet extends HttpServlet {

    private final MemberRepository memberRepository = new MemberRepository();

    @Override
    protected void doGet(HttpServletRequest request, HttpServletResponse response)
            throws IOException {

        // 1. 요청 파라미터 꺼내기
        String idParam = request.getParameter("id");
        if (idParam == null) {
            response.sendError(HttpServletResponse.SC_BAD_REQUEST);
            return;
        }

        // 2. 문자열을 필요한 타입으로 변환
        Long id;
        try {
            id = Long.parseLong(idParam);
        } catch (NumberFormatException e) {
            response.sendError(HttpServletResponse.SC_BAD_REQUEST);
            return;
        }

        // 3. 실제로 하려던 일
        Member member = memberRepository.findById(id);
        if (member == null) {
            response.sendError(HttpServletResponse.SC_NOT_FOUND);
            return;
        }

        // 4. 객체를 응답 본문으로 변환
        response.setContentType("application/json");
        response.setCharacterEncoding("UTF-8");
        response.getWriter().write("""
                {"id": %d, "name": "%s", "email": "%s", "age": %d}
                """.formatted(member.id(), member.name(), member.email(), member.age()));
    }
}
```

`@WebServlet("/members")`는 "`/members` 요청이 오면 이 서블릿을 호출하라"고 컨테이너에 알려 주는 표시다. `HttpServletRequest`에는 컨테이너가 해석한 요청 정보가 들어 있고, `HttpServletResponse`에 쓴 내용이 클라이언트로 나간다.

동작에는 문제가 없다. 하지만 40줄 가까운 코드 중에서 실제로 하려던 일은 `memberRepository.findById(id)` 한 줄이다.

---

## 3. 서블릿만 쓸 때 반복되는 일

2장의 코드에서 비즈니스 로직이 아닌 부분을 분류하면 다음과 같다.

- **요청 값 꺼내기와 타입 변환**: HTTP 요청의 값은 모두 문자열이다. `getParameter`로 꺼내고, `Long.parseLong`으로 바꾸고, 실패했을 때의 응답까지 직접 작성한다.
- **응답 만들기**: 콘텐츠 타입과 인코딩을 지정하고, 객체의 필드를 하나씩 꺼내 JSON 문자열을 조립한다. `Member`에 필드가 추가되면 이 문자열도 고쳐야 한다.
- **오류 응답**: 값이 없을 때, 형식이 틀릴 때, 대상이 없을 때의 응답을 메서드마다 작성한다.

회원 등록, 회원 목록 조회를 추가하면 같은 종류의 코드가 서블릿마다 다시 나온다. 더 큰 문제는 **모든 요청에 공통으로 적용할 일을 둘 곳이 없다**는 점이다.

| 하고 싶은 일 | 서블릿만 쓸 때 |
| --- | --- |
| 모든 오류 응답을 같은 JSON 형식으로 통일 | 서블릿마다 같은 코드를 넣어야 한다 |
| JSON 변환 방식을 한 번에 바꾸기 | 응답을 만드는 모든 곳을 찾아 고쳐야 한다 |
| URL과 처리 코드의 대응 관계 파악 | 서블릿 클래스를 하나씩 열어 봐야 한다 |

요청이 서블릿으로 곧바로 들어가기 때문에, 서블릿들 **앞에서** 공통으로 무언가를 해 줄 자리가 없는 것이 원인이다.

---

## 4. 프런트 컨트롤러: 입구를 하나로 모은다

해결 방법은 입구를 하나로 모으는 것이다. 서블릿 하나가 **모든 요청을 먼저 받고**, 공통 작업을 처리한 뒤, 요청에 맞는 처리 코드에 일을 넘긴다. 이 구조를 **프런트 컨트롤러(front controller) 패턴**이라고 부른다.

직접 만들어 보면 구조가 잘 보인다. 먼저 요청을 실제로 처리하는 코드의 모양을 인터페이스로 정한다. 이렇게 요청을 처리하는 객체를 **핸들러(handler)** 라고 부른다.

```java
public interface Handler {
    Object handle(HttpServletRequest request) throws Exception;
}
```

핸들러는 `HttpServletResponse`를 받지 않는다. 결과 객체를 반환하기만 하면, 응답으로 바꾸는 일은 프런트 컨트롤러가 맡는다. 회원 조회 핸들러는 다음과 같다.

```java
public class MemberFindHandler implements Handler {

    private final MemberRepository memberRepository;

    public MemberFindHandler(MemberRepository memberRepository) {
        this.memberRepository = memberRepository;
    }

    @Override
    public Object handle(HttpServletRequest request) {
        Long id = Long.parseLong(request.getParameter("id"));
        return memberRepository.findById(id);
    }
}
```

이제 모든 요청을 받는 서블릿을 만든다. `@WebServlet("/*")`는 모든 경로의 요청을 이 서블릿이 받는다는 뜻이다.

```java
@WebServlet("/*")
public class FrontControllerServlet extends HttpServlet {

    private final Map<String, Handler> handlers = new HashMap<>();

    @Override
    public void init() {
        MemberRepository memberRepository = new MemberRepository();
        handlers.put("GET /members", new MemberFindHandler(memberRepository));
    }

    @Override
    protected void service(HttpServletRequest request, HttpServletResponse response)
            throws IOException {

        // 1. 요청을 처리할 핸들러 찾기
        String key = request.getMethod() + " " + request.getRequestURI();
        Handler handler = handlers.get(key);
        if (handler == null) {
            response.sendError(HttpServletResponse.SC_NOT_FOUND);
            return;
        }

        try {
            // 2. 핸들러 실행
            Object result = handler.handle(request);

            // 3. 반환값을 응답으로 변환
            writeJson(response, result);
        } catch (Exception e) {
            // 4. 예외를 한곳에서 처리
            response.sendError(HttpServletResponse.SC_INTERNAL_SERVER_ERROR);
        }
    }

    private void writeJson(HttpServletResponse response, Object result) throws IOException {
        // 객체를 JSON으로 바꿔 응답 본문에 쓴다 (구현 생략)
    }
}
```

3장의 문제가 어떻게 달라졌는지 보자.

- URL과 핸들러의 대응 관계가 `handlers` 한곳에 모였다.
- JSON 변환은 `writeJson` 한 군데에만 있다. 방식을 바꾸려면 여기만 고치면 된다.
- 예외 처리도 `catch` 블록 한 군데에 있다. 모든 핸들러의 오류 응답 형식이 자동으로 같아진다.

핸들러에는 `Long.parseLong(request.getParameter("id"))`가 아직 남아 있다. 이것까지 프런트 컨트롤러가 대신해 주면, 핸들러는 `Long id`를 받아 `Member`를 돌려주는 평범한 메서드가 된다. 글 맨 앞의 `findById(@PathVariable Long id)`가 바로 그 모양이다.

---

## 5. Spring MVC의 프런트 컨트롤러, DispatcherServlet

Spring MVC는 4장의 구조를 완성도 있게 구현한 프레임워크다. Spring MVC에서 프런트 컨트롤러 역할을 하는 클래스가 **`DispatcherServlet`** 이다. 이름 그대로 요청을 알맞은 곳으로 보내 주는(dispatch) 서블릿이다.

`DispatcherServlet`은 특별한 존재가 아니라 **서블릿**이다. 상속 관계를 따라 올라가면 2장에서 직접 상속했던 `HttpServlet`이 나온다.

```
HttpServlet                 ← 서블릿 표준 (jakarta.servlet.http)
    └─ HttpServletBean
        └─ FrameworkServlet
            └─ DispatcherServlet    ← Spring MVC
```

서블릿 컨테이너 입장에서 Spring MVC 애플리케이션은 "모든 요청을 받는 서블릿이 하나 등록된 애플리케이션"이다. 컨트롤러가 수십 개여도 컨테이너가 호출하는 서블릿은 `DispatcherServlet` 하나다.

### 5.1 일을 나눠 맡는 구성 요소

4장의 `FrontControllerServlet`은 핸들러 찾기, 실행, 응답 변환, 예외 처리를 `service` 메서드 안에서 모두 직접 했다. `DispatcherServlet`은 이 일들을 직접 하지 않고 **각각 전담 객체에 맡긴다**.

![DispatcherServlet이 HandlerMapping, HandlerAdapter, HttpMessageConverter, HandlerExceptionResolver에 일을 나눠 맡기는 구조](/assets/img/posts/2027-01-02-Spring-MVC-1-Spring-MVC가-해결하는-문제-서블릿과-프런트-컨트롤러/dispatcher-servlet-structure.png)

그림의 각 객체를 4장 코드의 주석 번호와 대응시키면 다음과 같다.

| 4장의 단계 | Spring MVC에서 맡는 객체 | 하는 일 |
| --- | --- | --- |
| 1. 핸들러 찾기 | `HandlerMapping` | 요청 URL과 HTTP 메서드를 보고 처리할 컨트롤러 메서드를 찾는다 |
| 2. 핸들러 실행 | `HandlerAdapter` | 찾은 컨트롤러 메서드를 실제로 호출한다 |
| (핸들러 안의 값 꺼내기) | `HandlerMethodArgumentResolver` | 요청에서 값을 꺼내 메서드 파라미터 타입에 맞게 만들어 준다 |
| 3. 반환값을 응답으로 | `HttpMessageConverter` | 반환한 객체를 JSON 같은 응답 본문으로 바꾼다 |
| 4. 예외 처리 | `HandlerExceptionResolver` | 처리 중 발생한 예외를 응답으로 바꾼다 |

글 맨 앞에서 던진 질문의 답이 이 표에 들어 있다. `findById` 메서드는 `HandlerAdapter`가 호출하고, 문자열 `"1"`은 `HandlerMethodArgumentResolver`가 `Long`으로 바꿔 넣어 주며, 반환한 `Member`는 `HttpMessageConverter`가 JSON으로 바꾼다.

역할이 객체로 나뉘어 있기 때문에 필요한 부분만 바꾸거나 추가할 수 있다. 예를 들어 "로그인한 회원 정보를 컨트롤러 파라미터로 바로 받고 싶다"면 `HandlerMethodArgumentResolver`를 하나 추가하면 되고, 나머지 흐름은 손대지 않아도 된다. 각 구성 요소는 이후 글에서 하나씩 자세히 다룬다.

### 5.2 왜 이름이 MVC인가

**MVC**는 Model, View, Controller의 앞 글자다. 화면이 있는 애플리케이션에서 역할을 셋으로 나누는 설계 방식이다.

| 역할 | 맡는 일 |
| --- | --- |
| Controller | 요청을 받아 무엇을 할지 결정하고, 결과 데이터를 준비한다 |
| Model | 화면에 보여 줄 데이터를 담는다 |
| View | Model의 데이터로 HTML 같은 화면을 만든다 |

Spring MVC는 원래 서버가 HTML 화면을 만들어 돌려주는 방식을 중심으로 설계되었다. 컨트롤러가 데이터를 Model에 담고 뷰 이름을 반환하면, 뷰가 HTML을 만들어 응답한다.

JSON을 돌려주는 REST API에서는 View가 쓰이지 않는다. 컨트롤러가 반환한 객체를 `HttpMessageConverter`가 곧바로 응답 본문으로 바꾼다. `@RestController`는 "이 컨트롤러의 반환값은 뷰 이름이 아니라 응답 본문이다"라는 표시다. 이 시리즈는 REST API를 중심으로 진행하고, 뷰를 사용하는 흐름은 3부에서 한 번 다룬다.

---

## 6. 전체 계층 구조

`GET /members/1` 요청 하나가 지나가는 길을 순서대로 쌓으면 다음과 같다.

```
클라이언트
    │  GET /members/1
    ▼
Tomcat (서블릿 컨테이너)             ← 연결 수락, HTTP 메시지 해석
    │  HttpServletRequest, HttpServletResponse 생성
    ▼
DispatcherServlet                    ← Spring MVC의 프런트 컨트롤러
    │  ① HandlerMapping: MemberController.findById 찾기
    │  ② HandlerAdapter: 파라미터를 준비해 메서드 호출
    ▼
MemberController.findById(1L)        ← 개발자가 작성한 코드
    │  Member 반환
    ▼
DispatcherServlet
    │  ③ HttpMessageConverter: Member → JSON
    ▼
Tomcat → 클라이언트
    {"id":1,"name":"kim","email":"kim@example.com","age":20}
```

| 계층 | 맡는 일 | 없으면 개발자가 할 일 |
| --- | --- | --- |
| Spring MVC (`DispatcherServlet`) | 핸들러 찾기, 파라미터 준비, 응답 변환, 예외 처리 | URL마다 서블릿을 만들고 변환 코드를 반복 작성 |
| 서블릿 (표준) | 요청과 응답을 다루는 표준 인터페이스 제공 | 특정 서버 제품의 API에 직접 의존 |
| Tomcat (서블릿 컨테이너) | 네트워크 연결, HTTP 해석, 서블릿 호출 | 소켓을 열고 HTTP 메시지를 직접 해석 |

Spring Boot에서는 Spring MVC용 웹 스타터 하나를 추가하면 Spring MVC, 내장 Tomcat, JSON 변환 라이브러리가 함께 들어온다. 세 가지가 모두 있어야 위 흐름이 완성되기 때문이다. 스타터 설정과 `DispatcherServlet`이 Tomcat에 등록되는 과정은 다음 글에서 확인한다.

---

## 7. Spring MVC를 써도 서블릿은 사라지지 않는다

마지막으로 짚어 둘 점이 있다. Spring MVC는 서블릿을 **직접 쓰지 않게** 해 줄 뿐, 서블릿을 **대체하는** 기술이 아니다. 모든 요청은 여전히 서블릿 컨테이너를 거쳐 `DispatcherServlet`이라는 서블릿으로 들어온다.

그래서 컨트롤러 메서드에서도 필요하면 서블릿의 요청 객체를 그대로 받을 수 있다.

```java
@GetMapping("/{id}")
public Member findById(@PathVariable Long id, HttpServletRequest request) {
    String userAgent = request.getHeader("User-Agent");
    return memberRepository.findById(id);
}
```

이 구조를 알고 있으면 문제가 생겼을 때 어느 층의 일인지 구분할 수 있다. 요청이 `DispatcherServlet`에 도착하기 전에 거절되었다면 Tomcat이나 서블릿 필터를 봐야 하고, 도착했는데 컨트롤러를 찾지 못했다면 `HandlerMapping`을, 컨트롤러는 실행되었는데 응답이 이상하다면 `HttpMessageConverter`를 봐야 한다.

> 컨트롤러에서 `HttpServletRequest`를 직접 받는 방식은 서블릿과 Spring MVC의 관계를 보여 주기 위한 예시다. 실제 코드에서는 `@RequestHeader` 같은 애노테이션으로 필요한 값만 받는 편이 테스트하기 쉽고 의도가 잘 드러난다.

---

## 8. 정리

서블릿은 HTTP 요청을 자바 코드로 처리하는 표준이지만, 서블릿만으로 개발하면 요청 값을 꺼내 변환하고 응답을 조립하는 코드가 서블릿마다 반복되고, 모든 요청에 공통으로 적용할 일을 둘 곳이 없다. 프런트 컨트롤러 패턴은 입구를 서블릿 하나로 모아 이 문제를 해결한다. 공통 작업은 입구에서 처리하고, 요청마다 달라지는 일만 핸들러에 맡긴다.

Spring MVC의 `DispatcherServlet`이 바로 그 프런트 컨트롤러다. `DispatcherServlet`은 일을 직접 하지 않고 `HandlerMapping`, `HandlerAdapter`, `HandlerMethodArgumentResolver`, `HttpMessageConverter`, `HandlerExceptionResolver`에 나눠 맡긴다. 컨트롤러 메서드가 단순해 보이는 것은 이 객체들이 앞뒤에서 일을 해 주기 때문이므로, 이상한 동작을 만나면 어느 객체가 맡은 단계에서 일어난 일인지부터 구분하면 된다.

---

참고:
- [Jakarta Servlet Specification](https://jakarta.ee/specifications/servlet/)
- [Spring Framework Reference - DispatcherServlet](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-servlet.html)
- [Spring Framework Reference - Special Bean Types](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-servlet/special-bean-types.html)
- [Spring Boot Reference - Servlet Web Applications](https://docs.spring.io/spring-boot/reference/web/servlet.html)
