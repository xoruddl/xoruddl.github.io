---
layout: post
title: "Spring Security (5) - 회원가입과 PasswordEncoder로 비밀번호 저장하기"
date: 2027-01-02 16:11:40 +0900
categories: ["Spring", "Spring Security"]
tags: ["spring security", "passwordencoder", "bcrypt", "회원가입", "비밀번호", "인증"]
---

Spring Security (4)에서는 인증된 사용자 정보가 `SecurityContextHolder`에 담긴다는 것을 살펴봤다. 그런데 아직 이 서버에는 인증할 대상이 없다. 로그인하려면 먼저 아이디와 비밀번호를 가진 회원이 저장되어 있어야 한다.

이번 글에서는 회원가입 API를 만든다. 핵심은 비밀번호를 저장하는 방식이다. 비밀번호를 그대로 저장하면 안 되는 이유와, Spring Security의 `PasswordEncoder`로 안전하게 저장하는 방법을 정리한다.

---

## 1. 회원을 저장할 준비

회원을 DB에 저장하기 위해 Spring Data JPA와 H2를 추가한다. H2는 애플리케이션 안에서 메모리로 동작하는 DB라서 따로 설치할 것이 없다.

```groovy
dependencies {
    implementation 'org.springframework.boot:spring-boot-starter-data-jpa'
    runtimeOnly 'com.h2database:h2'
}
```

회원은 아이디(`username`), 비밀번호(`password`), 역할(`role`)을 가진다. Spring Security가 로그인 아이디를 `username`이라고 부르므로 필드 이름을 맞췄다.

```java
public enum Role {
    USER, ADMIN
}
```

```java
@Entity
public class Member {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, unique = true)
    private String username;

    @Column(nullable = false)
    private String password;

    @Enumerated(EnumType.STRING)
    @Column(nullable = false)
    private Role role;

    protected Member() {
    }

    public Member(String username, String password, Role role) {
        this.username = username;
        this.password = password;
        this.role = role;
    }

    public Long getId() {
        return id;
    }

    public String getUsername() {
        return username;
    }

    public String getPassword() {
        return password;
    }

    public Role getRole() {
        return role;
    }
}
```

```java
public interface MemberRepository extends JpaRepository<Member, Long> {

    Optional<Member> findByUsername(String username);

    boolean existsByUsername(String username);
}
```

> 메모리 DB이므로 애플리케이션을 다시 시작하면 회원이 모두 사라진다. 학습용 구성이고, 실제 서비스에서는 MySQL이나 PostgreSQL 같은 DB에 저장한다.

---

## 2. 비밀번호를 그대로 저장하면 안 되는 이유

회원이 입력한 비밀번호를 `password` 컬럼에 그대로 넣으면 구현은 간단하다. 하지만 DB가 유출되는 순간 모든 회원의 비밀번호가 그대로 드러난다.

그래서 비밀번호는 **해시**로 바꿔 저장한다. 서버는 원래 비밀번호를 몰라도 된다. 로그인할 때 입력받은 값을 같은 방식으로 계산해, 저장된 결과와 맞는지만 확인하면 된다.

비밀번호용 해시에는 두 가지 성질이 더 필요하다.

| 성질 | 이유 |
| --- | --- |
| 회원마다 다른 무작위 값(**salt**)을 섞는다 | 같은 비밀번호라도 저장되는 결과가 달라져, 미리 계산해 둔 해시 목록으로 한꺼번에 알아낼 수 없다 |
| 일부러 느리게 계산한다 | 공격자가 후보 비밀번호를 하나씩 넣어 보는 속도를 떨어뜨린다 |

이 두 성질을 갖춘 대표적인 알고리즘이 **BCrypt**다. 직접 구현할 필요는 없고, Spring Security가 `PasswordEncoder`라는 인터페이스로 제공한다.

---

## 3. `PasswordEncoder` 빈 등록하기

`PasswordEncoder`에는 메서드가 두 개 있다고 보면 된다.

| 메서드 | 하는 일 | 쓰는 때 |
| --- | --- | --- |
| `encode(비밀번호)` | 비밀번호를 해시로 바꾼다 | 회원가입 |
| `matches(입력값, 저장된 해시)` | 입력값이 저장된 해시와 맞는지 확인한다 | 로그인 |

3편의 `SecurityConfig`에 빈을 하나 추가한다.

```java
@Bean
public PasswordEncoder passwordEncoder() {
    return PasswordEncoderFactories.createDelegatingPasswordEncoder();
}
```

`createDelegatingPasswordEncoder()`는 Spring Security가 권장하는 기본 인코더를 만들어 준다. 현재 기본 알고리즘은 BCrypt다. 이 인코더로 같은 비밀번호를 두 번 바꿔 보면 다음과 같은 결과가 나온다.

```java
String first = passwordEncoder.encode("pass1234");
String second = passwordEncoder.encode("pass1234");

// first  : {bcrypt}$2a$10$Vq0m5y...   (실행할 때마다 달라진다)
// second : {bcrypt}$2a$10$e9Tq2W...   (first와 다른 값이 나온다)

passwordEncoder.matches("pass1234", first);   // true
passwordEncoder.matches("pass1234", second);  // true
passwordEncoder.matches("wrong", first);      // false
```

눈여겨볼 점은 세 가지다.

- 같은 비밀번호인데 결과가 다르다. 호출할 때마다 새 salt를 만들기 때문이다. salt는 결과 문자열 안에 함께 들어 있어 따로 저장할 필요가 없다.
- 결과가 달라도 `matches`는 둘 다 `true`다. 그래서 로그인할 때는 `encode`한 결과끼리 `equals`로 비교하면 안 되고 반드시 `matches`를 써야 한다.
- 맨 앞의 `{bcrypt}`는 어떤 알고리즘으로 만든 해시인지 적어 둔 표시다. 나중에 더 강한 알고리즘으로 바꾸더라도, 예전 회원의 해시는 이 표시를 보고 예전 방식으로 검증할 수 있다.

다른 자료에서는 `new BCryptPasswordEncoder()`를 빈으로 등록하는 코드도 자주 보인다. 동작은 같고 `{bcrypt}` 표시만 붙지 않는다.

---

## 4. 회원가입 서비스와 API

아이디가 이미 있으면 가입을 거절해야 한다. 이때 던질 예외를 먼저 만든다. `@ResponseStatus`를 붙여 두면 이 예외가 처리되지 않고 올라갔을 때 Spring MVC가 `409 Conflict`로 응답한다.

```java
@ResponseStatus(HttpStatus.CONFLICT)
public class DuplicateUsernameException extends RuntimeException {

    public DuplicateUsernameException(String username) {
        super("이미 사용 중인 아이디입니다: " + username);
    }
}
```

서비스는 아이디 중복을 확인하고, 비밀번호를 `encode`한 뒤 저장한다.

```java
@Service
public class MemberService {

    private final MemberRepository memberRepository;
    private final PasswordEncoder passwordEncoder;

    public MemberService(MemberRepository memberRepository, PasswordEncoder passwordEncoder) {
        this.memberRepository = memberRepository;
        this.passwordEncoder = passwordEncoder;
    }

    @Transactional
    public Member signUp(String username, String rawPassword) {
        if (memberRepository.existsByUsername(username)) {
            throw new DuplicateUsernameException(username);
        }

        String encodedPassword = passwordEncoder.encode(rawPassword);
        return memberRepository.save(new Member(username, encodedPassword, Role.USER));
    }
}
```

`Member`에 들어가는 값은 `rawPassword`가 아니라 `encodedPassword`다. 회원가입으로 만들어지는 회원의 역할은 항상 `USER`다. 요청 본문으로 역할을 받지 않으므로 누군가 스스로 관리자가 될 수 없다.

3편에서 만든 `MemberController`에 회원가입 API를 추가한다.

```java
@RestController
public class MemberController {

    public record SignUpRequest(String username, String password) {
    }

    public record MemberResponse(Long id, String username, Role role) {

        public static MemberResponse from(Member member) {
            return new MemberResponse(member.getId(), member.getUsername(), member.getRole());
        }
    }

    private final MemberService memberService;

    public MemberController(MemberService memberService) {
        this.memberService = memberService;
    }

    @PostMapping("/api/members")
    @ResponseStatus(HttpStatus.CREATED)
    public MemberResponse signUp(@RequestBody SignUpRequest request) {
        Member member = memberService.signUp(request.username(), request.password());
        return MemberResponse.from(member);
    }

    @GetMapping("/api/members/me")
    public Map<String, String> me() {
        return Map.of("message", "내 정보");
    }
}
```

응답에는 `MemberResponse`를 쓴다. `Member`를 그대로 반환하면 비밀번호 해시까지 JSON에 실려 나가기 때문이다. 해시라 해도 응답에 내보낼 이유가 없다.

이 API는 3편에서 `requestMatchers(HttpMethod.POST, "/api/members").permitAll()`로 열어 두었으므로 설정을 더 고칠 것은 없다.

---

## 5. 관리자 계정 준비하기

회원가입으로는 `USER`만 만들 수 있으므로 관리자 계정은 다른 방법으로 넣어야 한다. 예제에서는 애플리케이션이 시작할 때 관리자 계정을 하나 만든다.

```java
@Component
public class AdminInitializer implements ApplicationRunner {

    private final MemberRepository memberRepository;
    private final PasswordEncoder passwordEncoder;

    public AdminInitializer(MemberRepository memberRepository, PasswordEncoder passwordEncoder) {
        this.memberRepository = memberRepository;
        this.passwordEncoder = passwordEncoder;
    }

    @Override
    public void run(ApplicationArguments args) {
        if (!memberRepository.existsByUsername("admin")) {
            memberRepository.save(
                    new Member("admin", passwordEncoder.encode("admin1234"), Role.ADMIN));
        }
    }
}
```

`ApplicationRunner`는 애플리케이션이 다 뜬 직후에 한 번 실행되는 코드를 넣는 자리다. 관리자 비밀번호도 `encode`를 거쳐 저장한다는 점은 같다.

> 학습용으로 단순화한 부분이다. 실제 서비스에서는 관리자 아이디와 비밀번호를 코드에 적지 않는다. 운영 DB에 직접 등록하거나, 초기 비밀번호를 환경 변수로 주입하고 첫 로그인 때 바꾸게 한다.

---

## 6. 동작 확인하기

애플리케이션을 실행하고 회원을 하나 가입시킨다.

```bash
curl -i -X POST http://localhost:8080/api/members \
  -H "Content-Type: application/json" \
  -d '{"username":"member1","password":"pass1234"}'
# 201  {"id":2,"username":"member1","role":"USER"}
```

`id`가 `2`인 것은 시작할 때 만들어진 관리자가 `1`번이기 때문이다. 응답에 비밀번호는 없다. 같은 요청을 한 번 더 보내면 아이디가 겹쳐 거절된다.

```bash
curl -i -X POST http://localhost:8080/api/members \
  -H "Content-Type: application/json" \
  -d '{"username":"member1","password":"pass1234"}'
# 409
```

`409` 응답의 본문은 Spring Boot의 기본 오류 형식이다. 이 응답은 3편에서 설명한 `/error`로의 내부 전달을 거쳐 만들어진다. `dispatcherTypeMatchers(DispatcherType.ERROR).permitAll()` 규칙이 없었다면 `409` 대신 보안 오류가 나갔을 것이다.

가입은 됐지만 이 회원으로 할 수 있는 일은 아직 없다. 아이디와 비밀번호를 확인하는 로그인이 없기 때문이다.

---

## 7. 정리

비밀번호는 원래 값을 되돌릴 수 없는 해시로 바꿔 저장한다. Spring Security의 `PasswordEncoder`는 회원가입 때 `encode`로 해시를 만들고, 로그인 때 `matches`로 입력값을 확인한다. BCrypt는 호출할 때마다 salt가 달라 같은 비밀번호도 매번 다른 결과가 나오므로, 비교는 항상 `matches`로 한다.

회원가입 서비스는 아이디 중복을 확인한 뒤 해시된 비밀번호와 `USER` 역할로 회원을 저장한다. 응답에는 비밀번호가 빠진 별도의 객체를 쓰고, 역할은 요청으로 받지 않는다.

---

참고:
- [Spring Security Reference - Password Storage](https://docs.spring.io/spring-security/reference/features/authentication/password-storage.html)
- [Spring Security API - PasswordEncoder](https://docs.spring.io/spring-security/reference/api/java/org/springframework/security/crypto/password/PasswordEncoder.html)
- [Spring Boot Reference - SQL Databases](https://docs.spring.io/spring-boot/reference/data/sql.html)
- [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html)
