---
layout: post
title: "Spring MVC (2) - 프로젝트 설정과 첫 컨트롤러, 내장 Tomcat에 DispatcherServlet이 등록되는 과정"
date: 2027-01-03 01:12:04 +0900
categories: ["Spring", "Spring MVC"]
tags: ["spring-mvc", "spring-boot", "dispatcherservlet", "tomcat", "auto-configuration", "restcontroller"]
---

Spring MVC (1) 글에서 Spring MVC 애플리케이션은 서블릿 컨테이너 입장에서 "모든 요청을 받는 서블릿 `DispatcherServlet`이 하나 등록된 애플리케이션"이라고 정리했다. 그런데 Spring Boot 프로젝트에는 Tomcat을 설치한 적도, `DispatcherServlet`을 등록하는 코드를 쓴 적도 없다. `main` 메서드를 실행했을 뿐인데 8080 포트가 열리고 컨트롤러가 요청을 받는다.

이번 글에서는 시리즈 내내 사용할 프로젝트를 만들고 첫 컨트롤러를 실행한 다음, **의존성 하나를 추가한 것만으로 Tomcat이 뜨고 `DispatcherServlet`이 등록되는 과정**을 로그와 함께 따라간다.

---

## 1. 개요

이번 글에서 만드는 것은 다음과 같다.

- Gradle 프로젝트와 의존성 설정
- 회원을 뜻하는 `Member`, 메모리에 회원을 보관하는 `MemberRepository`
- 회원을 조회하는 `MemberController` (`GET /members/{id}`, `GET /members`)

코드를 실행한 뒤에는 두 가지 질문에 답한다. "Tomcat과 `DispatcherServlet`은 누가 만들어 연결하는가?", "`DispatcherServlet`은 언제 일할 준비를 마치는가?"

---

## 2. 프로젝트 만들기

[start.spring.io](https://start.spring.io)에서 다음과 같이 선택해 프로젝트를 만든다.

| 항목 | 값 |
| --- | --- |
| Project | Gradle - Groovy |
| Language | Java 21 |
| Spring Boot | 4.x 중 최신 안정 버전 |
| Group / Artifact | `com.example` / `mvc` |
| Dependencies | Spring Web |

생성된 `build.gradle`은 다음과 같다. Spring Boot 버전 숫자는 프로젝트를 만든 시점의 최신 버전으로 바뀌어 있을 수 있다.

```groovy
plugins {
    id 'java'
    id 'org.springframework.boot' version '4.2.1'
    id 'io.spring.dependency-management' version '1.1.7'
}

group = 'com.example'
version = '0.0.1-SNAPSHOT'

java {
    toolchain {
        languageVersion = JavaLanguageVersion.of(21)
    }
}

repositories {
    mavenCentral()
}

dependencies {
    implementation 'org.springframework.boot:spring-boot-starter-webmvc'
    testImplementation 'org.springframework.boot:spring-boot-starter-webmvc-test'
    testRuntimeOnly 'org.junit.platform:junit-platform-launcher'
}

tasks.named('test') {
    useJUnitPlatform()
}
```

직접 추가한 의존성은 `spring-boot-starter-webmvc` 하나다. **스타터(starter)** 는 어떤 기능에 필요한 라이브러리 묶음을 한 번에 가져오는 의존성이다. 이 스타터가 가져오는 것을 `./gradlew dependencies --configuration runtimeClasspath`로 확인하면 Spring MVC (1) 글의 계층 구조에 필요한 세 가지가 모두 들어 있다.

| 들어오는 것 | 역할 |
| --- | --- |
| `spring-webmvc` | `DispatcherServlet`을 포함한 Spring MVC 본체 |
| `spring-boot-starter-tomcat` → `tomcat-embed-core` | 애플리케이션 안에서 실행되는 내장 Tomcat(서블릿 컨테이너) |
| `spring-boot-starter-jackson` → `jackson-databind` | 객체를 JSON으로 바꾸는 라이브러리 Jackson |
| `spring-boot-webmvc` | 위 부품들을 조립해 주는 Spring Boot의 자동 설정 |

> Spring Boot 3까지는 이 스타터의 이름이 `spring-boot-starter-web`이었다. Spring Boot 4에서 기능별로 모듈이 나뉘면서 Spring MVC용 스타터는 `spring-boot-starter-webmvc`, 테스트용은 `spring-boot-starter-webmvc-test`가 되었다. 예전 자료의 `build.gradle`과 이름이 다른 것은 이 때문이다.

---

## 3. application.yml

`src/main/resources/application.properties`를 지우고 같은 위치에 `application.yml`을 만든다. 지금은 애플리케이션 이름만 둔다.

```yaml
spring:
  application:
    name: mvc
```

포트를 따로 지정하지 않았으므로 내장 Tomcat은 기본값인 8080 포트를 쓴다. 이 파일에는 이후 글에서 로그 레벨 같은 설정을 조금씩 추가한다.

---

## 4. Member와 MemberRepository

패키지는 시리즈 전체에서 `com.example.mvc`를 루트로 한다. 이번 글에서 만드는 파일의 위치는 다음과 같다.

```
com.example.mvc
├─ MvcApplication
└─ member
   ├─ controller   MemberController
   ├─ repository   MemberRepository
   └─ domain       Member
```

`MvcApplication`은 프로젝트를 만들 때 함께 생성된 클래스다. 손대지 않지만 7장에서 다시 보게 되므로 내용을 확인해 둔다.

```java
package com.example.mvc;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class MvcApplication {

    public static void main(String[] args) {
        SpringApplication.run(MvcApplication.class, args);
    }

}
```

먼저 회원을 나타내는 `Member`를 만든다. 값을 담기만 하는 클래스이므로 `record`로 선언한다.

```java
package com.example.mvc.member.domain;

public record Member(Long id, String name, String email, Integer age) {
}
```

다음은 회원을 보관하는 `MemberRepository`다. 데이터베이스 대신 `Map`에 저장하고, 애플리케이션이 시작될 때 예제 회원 두 명을 넣어 둔다.

```java
package com.example.mvc.member.repository;

import com.example.mvc.member.domain.Member;
import org.springframework.stereotype.Repository;

import java.util.Comparator;
import java.util.List;
import java.util.Map;
import java.util.Optional;
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.atomic.AtomicLong;

@Repository
public class MemberRepository {

    private final Map<Long, Member> store = new ConcurrentHashMap<>();
    private final AtomicLong sequence = new AtomicLong();

    public MemberRepository() {
        save("kim", "kim@example.com", 20);
        save("lee", "lee@example.com", 30);
    }

    public Member save(String name, String email, Integer age) {
        Member member = new Member(sequence.incrementAndGet(), name, email, age);
        store.put(member.id(), member);
        return member;
    }

    public Optional<Member> findById(Long id) {
        return Optional.ofNullable(store.get(id));
    }

    public List<Member> findAll() {
        return store.values().stream()
                .sorted(Comparator.comparing(Member::id))
                .toList();
    }
}
```

`save`는 `sequence`에서 다음 번호를 받아 `id`로 쓰고, 저장된 `Member`를 돌려준다. 그래서 생성자에서 넣은 `kim`은 `id` 1, `lee`는 `id` 2가 된다. `findAll`은 `id` 오름차순으로 정렬해 반환한다.

`HashMap`과 `long` 대신 `ConcurrentHashMap`과 `AtomicLong`을 쓴 데는 이유가 있다. `MemberRepository` 객체는 애플리케이션에 하나뿐인데, 요청은 여러 스레드에서 동시에 들어온다. 여러 스레드가 함께 써도 안전한 자료 구조를 골라 둔 것이다.

> 메모리 저장소는 웹 계층에 집중하기 위한 학습용 단순화다. 애플리케이션을 다시 시작하면 데이터가 처음 상태로 돌아간다. 실제 서비스에서는 데이터베이스에 저장한다.

---

## 5. MemberController

이제 요청을 받는 컨트롤러를 만든다.

```java
package com.example.mvc.member.controller;

import com.example.mvc.member.domain.Member;
import com.example.mvc.member.repository.MemberRepository;
import org.springframework.http.HttpStatus;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;
import org.springframework.web.server.ResponseStatusException;

import java.util.List;

@RestController
@RequestMapping("/members")
public class MemberController {

    private final MemberRepository memberRepository;

    public MemberController(MemberRepository memberRepository) {
        this.memberRepository = memberRepository;
    }

    @GetMapping("/{id}")
    public Member findById(@PathVariable Long id) {
        return memberRepository.findById(id)
                .orElseThrow(() -> new ResponseStatusException(HttpStatus.NOT_FOUND, "회원을 찾을 수 없습니다."));
    }

    @GetMapping
    public List<Member> findAll() {
        return memberRepository.findAll();
    }
}
```

애노테이션이 하는 일을 Spring MVC (1) 글의 구성 요소와 연결해 보면 다음과 같다.

| 애노테이션 | 의미 | 이 표시를 읽는 쪽 |
| --- | --- | --- |
| `@RestController` | 이 클래스는 컨트롤러이고, 반환값은 응답 본문이다 | `HandlerMapping`, `HandlerAdapter` |
| `@RequestMapping("/members")` | 이 클래스의 메서드는 모두 `/members`로 시작하는 경로를 맡는다 | `HandlerMapping` |
| `@GetMapping("/{id}")` | `GET /members/{id}` 요청을 이 메서드가 처리한다 | `HandlerMapping` |
| `@PathVariable` | 경로의 `{id}` 자리에 온 값을 이 파라미터에 넣는다 | `HandlerMethodArgumentResolver` |

애노테이션은 스스로 아무 일도 하지 않는다. "이 메서드는 이런 요청을 맡는다"는 **표시**일 뿐이고, 그 표시를 읽어 실제로 동작하는 것은 `DispatcherServlet`과 함께 일하는 객체들이다.

회원이 없을 때는 `ResponseStatusException`을 던진다. "이 예외는 이 상태 코드의 응답으로 바꿔 달라"는 뜻을 담은 Spring의 예외다. 예외가 응답으로 바뀌는 과정은 예외 처리를 다루는 글에서 자세히 본다.

> 실무에서는 보통 컨트롤러와 리포지토리 사이에 비즈니스 로직을 담는 서비스 계층을 둔다. 이 시리즈는 웹 계층의 동작에 집중하기 위해 컨트롤러가 `MemberRepository`를 직접 사용한다.

---

## 6. 실행하고 요청 보내기

프로젝트 루트에서 애플리케이션을 실행한다.

```bash
./gradlew bootRun
```

로그의 마지막 부분에 다음과 같은 줄이 보이면 성공이다.

```
o.s.boot.tomcat.TomcatWebServer          : Tomcat initialized with port 8080 (http)
o.apache.catalina.core.StandardService   : Starting service [Tomcat]
o.apache.catalina.core.StandardEngine    : Starting Servlet engine: [Apache Tomcat/11.0.30]
o.s.boot.tomcat.TomcatWebServer          : Tomcat started on port 8080 (http) with context path '/'
com.example.mvc.MvcApplication           : Started MvcApplication in 0.575 seconds (process running for 0.762)
```

다른 터미널에서 회원 한 명을 조회한다. `-i`는 응답 헤더까지 보여 주는 옵션이다.

```bash
curl -i localhost:8080/members/1
```

```
HTTP/1.1 200
Content-Type: application/json
Content-Length: 56

{"id":1,"name":"kim","email":"kim@example.com","age":20}
```

JSON으로 바꾸는 코드를 쓰지 않았는데 `Member`가 JSON이 되었고, `Content-Type`도 `application/json`으로 지정되었다. 목록 조회도 확인한다.

```bash
curl localhost:8080/members
```

```
[{"id":1,"name":"kim","email":"kim@example.com","age":20},{"id":2,"name":"lee","email":"lee@example.com","age":30}]
```

없는 회원을 조회하면 `ResponseStatusException`에 지정한 404가 응답된다.

```bash
curl -i localhost:8080/members/99
```

```
HTTP/1.1 404
Content-Type: application/json

{"timestamp":"2027-01-02T16:08:32.752Z","status":404,"error":"Not Found","path":"/members/99"}
```

응답 본문은 Spring Boot가 만들어 주는 기본 오류 형식이다. 예외에 넣은 메시지 "회원을 찾을 수 없습니다."는 본문에 보이지 않는데, Spring Boot가 기본적으로 오류 메시지를 응답에 포함하지 않기 때문이다. 오류 응답의 형식을 직접 정하는 방법은 예외 처리를 다루는 글에서 본다.

---

## 7. Tomcat과 DispatcherServlet은 누가 연결하는가

실행 결과는 Spring MVC (1) 글의 계층 구조 그대로다. Tomcat이 요청을 받고, `DispatcherServlet`이 `MemberController`를 호출했다. 이제 이 구조를 조립한 쪽을 찾아보자.

### 7.1 main 메서드가 Tomcat을 만든다

전통적인 방식에서는 Tomcat을 먼저 설치해 실행하고, 그 안에 애플리케이션을 배포했다. Spring Boot는 방향이 반대다. **애플리케이션이 먼저 실행되고, 애플리케이션이 Tomcat을 만들어 띄운다.** Tomcat이 라이브러리로 애플리케이션 안에 들어 있어서 **내장(embedded) Tomcat**이라고 부른다.

`SpringApplication.run`이 호출되면 Spring Boot는 클래스패스에 서블릿과 Spring MVC가 있는 것을 보고 이 애플리케이션을 "서블릿 기반 웹 애플리케이션"으로 판단한다. 이때 사용하는 스프링 컨테이너가 `ServletWebServerApplicationContext`이고, 이 컨테이너는 빈을 준비하는 도중에 웹 서버를 만든다.

```java
// ServletWebServerApplicationContext를 단순화한 코드
private void createWebServer() {
    ServletWebServerFactory factory = getWebServerFactory();   // TomcatServletWebServerFactory
    this.webServer = factory.getWebServer(getSelfInitializer());
}
```

`ServletWebServerFactory`는 웹 서버를 만드는 공장이다. Tomcat 스타터가 들어 있으므로 구현체는 `TomcatServletWebServerFactory`이고, 이 객체가 Tomcat을 생성한다. 6장 로그의 `Tomcat initialized with port 8080`이 이 시점에 출력된다.

`getWebServer`에 함께 넘기는 `getSelfInitializer()`가 중요하다. "Tomcat이 시작될 때 이 작업을 실행해 달라"고 맡기는 콜백이고, 서블릿 등록이 이 안에서 일어난다.

### 7.2 자동 설정이 DispatcherServlet을 빈으로 만든다

등록하려면 먼저 `DispatcherServlet` 객체가 있어야 한다. 이 객체는 `spring-boot-webmvc` 모듈의 **자동 설정** 클래스 `DispatcherServletAutoConfiguration`이 만든다. 자동 설정은 "클래스패스에 이런 라이브러리가 있으면 이런 빈을 등록한다"는 규칙을 미리 작성해 둔 설정 클래스다.

```java
// DispatcherServletAutoConfiguration을 단순화한 코드
@AutoConfiguration
@ConditionalOnWebApplication(type = Type.SERVLET)
@ConditionalOnClass(DispatcherServlet.class)
public final class DispatcherServletAutoConfiguration {

    @Bean(name = "dispatcherServlet")
    DispatcherServlet dispatcherServlet(WebMvcProperties webMvcProperties) {
        return new DispatcherServlet();
    }

    @Bean(name = "dispatcherServletRegistration")
    DispatcherServletRegistrationBean dispatcherServletRegistration(
            DispatcherServlet dispatcherServlet, WebMvcProperties webMvcProperties) {
        DispatcherServletRegistrationBean registration = new DispatcherServletRegistrationBean(
                dispatcherServlet, webMvcProperties.getServlet().getPath());           // 기본값 "/"
        registration.setName("dispatcherServlet");
        registration.setLoadOnStartup(webMvcProperties.getServlet().getLoadOnStartup()); // 기본값 -1
        return registration;
    }
}
```

`@ConditionalOnClass(DispatcherServlet.class)`는 "클래스패스에 `DispatcherServlet` 클래스가 있을 때만 이 설정을 적용한다"는 조건이다. 스타터를 추가했기 때문에 조건이 충족되었다. 여기서 만들어지는 빈은 두 개다.

| 빈 | 타입 | 역할 |
| --- | --- | --- |
| `dispatcherServlet` | `DispatcherServlet` | 프런트 컨트롤러 그 자체 |
| `dispatcherServletRegistration` | `DispatcherServletRegistrationBean` | "이 서블릿을 이 경로에 등록해 달라"는 등록 정보 |

`DispatcherServlet`은 `new`로 만든 평범한 스프링 빈이다. 빈이기 때문에 스프링 컨테이너에 있는 `HandlerMapping`, `HandlerAdapter` 같은 다른 빈들을 나중에 찾아 쓸 수 있다.

### 7.3 등록 정보가 Tomcat에 서블릿을 등록한다

Spring MVC (1) 글의 서블릿은 `@WebServlet("/members")`로 자신을 컨테이너에 알렸다. 서블릿 표준에는 애노테이션 말고도 코드로 서블릿을 등록하는 방법이 있는데, `ServletContext.addServlet`이다. `ServletContext`는 서블릿 컨테이너가 웹 애플리케이션 하나에 대해 제공하는 객체다.

`DispatcherServletRegistrationBean`은 이 방법을 사용한다. 7.1의 콜백이 실행되면 Spring Boot는 컨테이너에서 서블릿·필터 등록 정보 빈을 모두 찾아 하나씩 실행한다.

```java
// ServletRegistrationBean을 단순화한 코드
ServletRegistration.Dynamic registration = servletContext.addServlet("dispatcherServlet", this.servlet);
registration.addMapping("/");
registration.setLoadOnStartup(-1);
```

이 과정은 로그로 확인할 수 있다. 실행할 때 `org.springframework.boot.web.servlet` 로거를 `DEBUG`로 올린다.

```bash
./gradlew bootRun --args='--logging.level.org.springframework.boot.web.servlet=DEBUG'
```

```
o.s.b.w.s.ServletContextInitializerBeans : Mapping filters: characterEncodingFilter urls=[/*] order=-2147483648, formContentFilter urls=[/*] order=-9900, requestContextFilter urls=[/*] order=-105
o.s.b.w.s.ServletContextInitializerBeans : Mapping servlets: dispatcherServlet urls=[/]
```

`dispatcherServlet`이 `/`에 매핑되었다. 서블릿 표준에서 `/` 매핑은 **기본 서블릿(default servlet)** 을 뜻한다. 다른 서블릿이 맡지 않은 요청은 모두 이 서블릿으로 간다는 의미인데, 등록된 서블릿이 `DispatcherServlet` 하나뿐이므로 결과적으로 모든 요청이 `DispatcherServlet`으로 들어온다. 윗줄에 함께 보이는 필터들은 Spring Boot가 기본으로 등록하는 서블릿 필터로, 같은 방식으로 Tomcat에 등록된다.

전체 과정을 순서대로 정리하면 다음과 같다.

```
SpringApplication.run(MvcApplication.class)
    │
    ▼
ServletWebServerApplicationContext 생성, 빈 정의 읽기
    │  DispatcherServletAutoConfiguration
    │    ├─ dispatcherServlet              (DispatcherServlet)
    │    └─ dispatcherServletRegistration  (DispatcherServletRegistrationBean)
    ▼
createWebServer()
    │  TomcatServletWebServerFactory가 내장 Tomcat 생성
    ▼
Tomcat 시작 → 콜백 실행
    │  servletContext.addServlet("dispatcherServlet", dispatcherServlet), 매핑 "/"
    ▼
나머지 빈 생성 (MemberRepository, MemberController, HandlerMapping, ...)
    ▼
8080 포트로 요청 수신 시작
```

---

## 8. DispatcherServlet은 첫 요청 때 초기화된다

서블릿에는 생명주기가 있다. 컨테이너는 서블릿을 사용하기 전에 `init` 메서드를 한 번 호출해 준비할 기회를 준다. 이 호출 시점을 정하는 값이 7.2에서 본 `loadOnStartup`이다. 0 이상이면 컨테이너가 시작할 때, 음수면 그 서블릿으로 가는 **첫 요청이 왔을 때** 초기화한다. Spring Boot의 기본값은 -1이다.

6장에서 첫 번째 `curl`을 보냈을 때 애플리케이션 로그에는 다음 세 줄이 찍혔다.

```
[nio-8080-exec-1] o.a.c.c.C.[Tomcat].[localhost].[/]       : Initializing Spring DispatcherServlet 'dispatcherServlet'
[nio-8080-exec-1] o.s.web.servlet.DispatcherServlet        : Initializing Servlet 'dispatcherServlet'
[nio-8080-exec-1] o.s.web.servlet.DispatcherServlet        : Completed initialization in 1 ms
```

스레드 이름이 `main`이 아니라 `nio-8080-exec-1`이다. 애플리케이션을 시작한 스레드가 아니라 **첫 요청을 처리하던 Tomcat 스레드**가 초기화를 수행했다는 뜻이다. 두 번째 요청부터는 이 로그가 나오지 않는다.

초기화 때 `DispatcherServlet`이 하는 일은 자신이 일을 맡길 객체들을 스프링 컨테이너에서 찾아 필드에 담아 두는 것이다.

```java
// DispatcherServlet.initStrategies
protected void initStrategies(ApplicationContext context) {
    initMultipartResolver(context);
    initLocaleResolver(context);
    initHandlerMappings(context);
    initHandlerAdapters(context);
    initHandlerExceptionResolvers(context);
    initRequestToViewNameTranslator(context);
    initViewResolvers(context);
    initFlashMapManager(context);
}
```

`initHandlerMappings`는 컨테이너에서 `HandlerMapping` 타입의 빈을 모두 찾아 순서대로 정렬해 목록으로 보관하고, `initHandlerAdapters`와 `initHandlerExceptionResolvers`도 같은 방식으로 동작한다. Spring MVC (1) 글에서 본 "일을 나눠 맡는 객체들"이 이 시점에 `DispatcherServlet`과 연결된다. 이 객체들 자체는 애플리케이션이 시작될 때 이미 빈으로 만들어져 있었고, 초기화는 찾아서 연결만 하기 때문에 1ms 만에 끝난다.

첫 요청이 조금이라도 느려지는 것을 피하고 싶다면 시작할 때 초기화하도록 바꿀 수 있다.

```yaml
spring:
  mvc:
    servlet:
      load-on-startup: 1
```

이렇게 설정하고 실행하면 같은 세 줄이 `main` 스레드에서, `Tomcat started on port 8080` 로그보다 먼저 출력된다. 이 시리즈에서는 기본값을 그대로 둔다.

---

## 9. 정리

`spring-boot-starter-webmvc` 하나를 추가하면 Spring MVC, 내장 Tomcat, Jackson, 그리고 이들을 조립하는 자동 설정이 함께 들어온다. `main` 메서드가 실행되면 스프링 컨테이너(`ServletWebServerApplicationContext`)가 `TomcatServletWebServerFactory`로 Tomcat을 만들고, `DispatcherServletAutoConfiguration`이 등록한 `DispatcherServletRegistrationBean`이 `DispatcherServlet`을 `/` 경로에 등록한다. 개발자가 쓰지 않은 코드가 사라진 것이 아니라 자동 설정 안에 들어 있는 것이다.

`DispatcherServlet`은 스프링 빈이면서 동시에 Tomcat에 등록된 서블릿이다. 첫 요청이 오면 Tomcat이 `init`을 호출하고, `DispatcherServlet`은 컨테이너에서 `HandlerMapping`, `HandlerAdapter`, `HandlerExceptionResolver` 등을 찾아 연결한다. 이후의 모든 요청은 이렇게 준비된 객체들을 거쳐 처리된다.

다음 글에서는 준비를 마친 `DispatcherServlet`이 `GET /members/1` 요청 하나를 받아 응답을 내보낼 때까지 어떤 순서로 일하는지, `doDispatch` 메서드를 단계별로 따라간다.

---

참고:
- [Spring Boot Reference - Servlet Web Applications](https://docs.spring.io/spring-boot/reference/web/servlet.html)
- [Spring Boot Reference - Build Systems: Starters](https://docs.spring.io/spring-boot/reference/using/build-systems.html#using.build-systems.starters)
- [Spring Boot Reference - Embedded Web Servers](https://docs.spring.io/spring-boot/how-to/webserver.html)
- [Spring Framework Reference - DispatcherServlet](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-servlet.html)
- [Spring Framework Reference - Special Bean Types](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-servlet/special-bean-types.html)
