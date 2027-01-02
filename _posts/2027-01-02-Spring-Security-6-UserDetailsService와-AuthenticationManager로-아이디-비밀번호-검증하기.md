---
layout: post
title: "Spring Security (6) - UserDetailsService와 AuthenticationManager로 아이디·비밀번호 검증하기"
date: 2027-01-02 16:11:41 +0900
categories: ["Spring", "Spring Security"]
tags: ["spring security", "userdetailsservice", "userdetails", "authenticationmanager", "daoauthenticationprovider", "인증"]
---

Spring Security (5)에서는 회원가입을 만들고 비밀번호를 해시로 저장했다. 이제 로그인할 때 "입력한 아이디와 비밀번호가 저장된 회원과 맞는가"를 확인해야 한다.

회원을 조회해 `passwordEncoder.matches`를 직접 호출해도 되지만, Spring Security에는 이 검증을 맡는 구조가 이미 있다. 4편에서 이름만 소개한 `AuthenticationManager`다. 이번 글에서는 우리 회원 테이블을 이 구조에 연결하고, 아이디·비밀번호 검증이 어떤 순서로 일어나는지 살펴본다. 로그인 API는 이 글에서 준비한 것을 사용해 다음 단계에서 만든다.

---

## 1. 검증에 참여하는 구성 요소

아이디·비밀번호 검증에는 네 가지가 참여한다.

```
AuthenticationManager.authenticate(아이디, 비밀번호)
   │
   ▼
DaoAuthenticationProvider
   │  ① UserDetailsService.loadUserByUsername(아이디)   → 저장된 회원 정보(UserDetails)
   │  ② PasswordEncoder.matches(입력 비밀번호, 저장된 해시)
   ▼
인증이 끝난 Authentication (실패하면 예외)
```

| 구성 요소 | 역할 | 누가 만드는가 |
| --- | --- | --- |
| `AuthenticationManager` | 인증 요청을 받는 창구 | Spring Security 제공, 빈으로 등록 |
| `DaoAuthenticationProvider` | 아이디로 사용자를 찾고 비밀번호를 비교한다 | Spring Security 제공 |
| `UserDetailsService` | 아이디로 사용자 정보를 찾아 온다 | **직접 구현** |
| `PasswordEncoder` | 비밀번호를 비교한다 | 5편에서 등록 |

Spring Security는 비교하는 절차는 알지만 우리 회원이 어느 테이블에 어떤 모양으로 저장돼 있는지는 모른다. 그 부분을 알려 주는 것이 `UserDetailsService`이고, 우리가 직접 만들 것은 이것 하나다.

---

## 2. `UserDetails`: Spring Security가 이해하는 사용자 모양

`UserDetailsService`는 `UserDetails`라는 타입을 돌려줘야 한다. `UserDetails`는 Spring Security가 검증에 필요한 값(아이디, 비밀번호 해시, 권한)을 꺼낼 수 있게 정해 둔 인터페이스다. 우리 `Member`는 이 인터페이스를 모르므로 둘 사이를 이어 주는 클래스를 만든다.

Spring Security가 제공하는 기본 구현체 `User`를 상속하면 필요한 메서드가 이미 채워져 있다. 여기에 회원 번호와 역할만 더한다.

```java
public class MemberDetails extends User {

    private final Long memberId;
    private final Role role;

    public MemberDetails(Member member) {
        super(member.getUsername(),
              member.getPassword(),
              List.of(new SimpleGrantedAuthority("ROLE_" + member.getRole().name())));
        this.memberId = member.getId();
        this.role = member.getRole();
    }

    public Long getMemberId() {
        return memberId;
    }

    public Role getRole() {
        return role;
    }
}
```

`super(...)`에 넘기는 세 값이 각각 아이디, 비밀번호 해시, 권한 목록이다. 권한 이름은 역할 앞에 `ROLE_`을 붙여 만든다. 3편에서 `hasRole("ADMIN")`이 `ROLE_ADMIN`을 확인한다고 했던 것과 맞추기 위해서다.

`Member` 엔티티가 `UserDetails`를 직접 구현하게 하는 코드도 자주 보인다. 그렇게 하면 클래스는 하나 줄지만 엔티티가 Spring Security에 묶인다. 여기서는 둘을 나눴다.

---

## 3. `UserDetailsService` 구현하기

아이디로 회원을 찾아 `MemberDetails`로 감싸 돌려준다. 구현할 메서드는 `loadUserByUsername` 하나다.

```java
@Service
public class MemberUserDetailsService implements UserDetailsService {

    private final MemberRepository memberRepository;

    public MemberUserDetailsService(MemberRepository memberRepository) {
        this.memberRepository = memberRepository;
    }

    @Override
    public UserDetails loadUserByUsername(String username) throws UsernameNotFoundException {
        return memberRepository.findByUsername(username)
                .map(MemberDetails::new)
                .orElseThrow(() -> new UsernameNotFoundException("회원을 찾을 수 없습니다."));
    }
}
```

이 메서드는 **비밀번호를 비교하지 않는다.** 아이디에 해당하는 회원을 찾아 돌려주기만 한다. 비교는 이 결과를 받은 `DaoAuthenticationProvider`가 `PasswordEncoder`로 한다. 회원이 없으면 `UsernameNotFoundException`을 던지는 것이 약속이다.

---

## 4. `AuthenticationManager` 빈 등록하기

이제 부품을 조립해 `AuthenticationManager`를 빈으로 등록한다. `SecurityConfig`에 추가한다.

```java
@Bean
public AuthenticationManager authenticationManager(UserDetailsService userDetailsService,
                                                   PasswordEncoder passwordEncoder) {
    DaoAuthenticationProvider provider = new DaoAuthenticationProvider(userDetailsService);
    provider.setPasswordEncoder(passwordEncoder);
    return new ProviderManager(provider);
}
```

- `DaoAuthenticationProvider`에 방금 만든 `MemberUserDetailsService`와 5편의 `PasswordEncoder`를 넣는다.
- `ProviderManager`는 `AuthenticationManager`의 기본 구현체다. 넘겨받은 provider에게 인증을 맡긴다.

이 빈을 등록하고 애플리케이션을 다시 실행하면 달라지는 것이 하나 있다. 1편부터 시작 로그에 보이던 `Using generated security password`가 사라진다. Spring Boot는 사용자를 찾는 방법이 하나도 없을 때만 기본 사용자 `user`를 만드는데, 이제 우리가 그 방법을 직접 제공했기 때문이다.

---

## 5. 검증이 일어나는 순서

다음은 로그인 API가 하게 될 호출이다. 아이디와 비밀번호를 "아직 확인되지 않은 `Authentication`"에 담아 넘기고, 확인이 끝난 `Authentication`을 돌려받는다.

```java
Authentication request =
        UsernamePasswordAuthenticationToken.unauthenticated("member1", "pass1234");

Authentication result = authenticationManager.authenticate(request);
```

4편에서는 `authenticated(...)`로 확인이 끝난 객체를 바로 만들었다. 여기서 쓰는 `unauthenticated(...)`는 반대로 "이 값이 맞는지 확인해 달라"는 요청을 만든다. 호출 한 줄 안에서 다음 일이 순서대로 일어난다.

1. `ProviderManager`가 요청을 `DaoAuthenticationProvider`에 넘긴다.
2. provider가 `loadUserByUsername("member1")`을 호출한다. 우리 서비스가 DB에서 회원을 찾아 `MemberDetails`를 돌려준다.
3. provider가 `passwordEncoder.matches("pass1234", 저장된 해시)`로 비밀번호를 비교한다.
4. 맞으면 확인이 끝난 `Authentication`을 만들어 돌려준다.

돌려받은 `result`에는 다음 값이 들어 있다.

| 항목 | 값 |
| --- | --- |
| `getPrincipal()` | 우리 서비스가 돌려준 `MemberDetails` 객체 |
| `getCredentials()` | `null` (검증이 끝나면 비밀번호를 지운다) |
| `getAuthorities()` | `[ROLE_USER]` |

principal이 `MemberDetails`라는 점이 중요하다. 로그인 API에서는 이 객체를 꺼내 회원 번호와 역할을 알아낼 수 있다.

### 실패하면 예외가 난다

검증에 실패하면 `authenticate`는 값을 돌려주지 않고 예외를 던진다.

| 상황 | 던져지는 예외 |
| --- | --- |
| 비밀번호가 틀렸다 | `BadCredentialsException` |
| 그런 아이디의 회원이 없다 | `BadCredentialsException` |

회원이 없을 때 우리 서비스는 `UsernameNotFoundException`을 던졌는데, 바깥에서 받는 예외는 `BadCredentialsException`이다. `DaoAuthenticationProvider`가 바꿔서 던지기 때문이다. "아이디가 없다"와 "비밀번호가 틀렸다"를 구분해 알려 주면, 공격자가 어떤 아이디가 가입돼 있는지 알아낼 수 있다. 그래서 두 경우를 같은 예외로 합친다.

두 예외 모두 `AuthenticationException`의 하위 타입이다.

---

## 6. 직접 비교하지 않고 맡기는 이유

서비스에서 회원을 조회해 `passwordEncoder.matches`를 직접 호출하는 코드도 흔하고, 동작도 한다. `AuthenticationManager`에 맡기면 다음을 따로 챙기지 않아도 된다.

- 아이디가 없는 경우와 비밀번호가 틀린 경우를 같은 실패로 처리한다.
- 아이디가 없을 때도 비밀번호 비교에 걸리는 만큼의 시간을 쓴다. 응답 시간의 차이로 가입된 아이디를 추측하는 것을 어렵게 한다.
- 검증이 끝난 뒤 `Authentication`에서 비밀번호를 지운다.
- 나중에 계정 잠금이나 비활성화 같은 상태를 추가하면 `UserDetails`의 값만으로 검사된다.

직접 만들 부분은 "우리 회원을 어떻게 찾는가"뿐이고, 나머지 절차는 검증된 구현을 그대로 쓰는 것이다.

---

## 7. 정리

아이디·비밀번호 검증은 `AuthenticationManager`에 맡긴다. 그 안에서 `DaoAuthenticationProvider`가 `UserDetailsService`로 사용자를 찾고 `PasswordEncoder`로 비밀번호를 비교한다. 우리가 구현하는 것은 회원 테이블에서 사용자를 찾아 `UserDetails`로 돌려주는 `UserDetailsService` 하나다.

`authenticate`에 확인되지 않은 `Authentication`을 넘기면, 성공했을 때는 principal에 `UserDetails`가 담긴 `Authentication`이 돌아오고 실패했을 때는 `BadCredentialsException`이 난다. 아이디가 없는 경우도 같은 예외로 합쳐져, 어떤 아이디가 존재하는지 드러나지 않는다.

---

참고:
- [Spring Security Reference - Username/Password Authentication](https://docs.spring.io/spring-security/reference/servlet/authentication/passwords/index.html)
- [Spring Security Reference - DaoAuthenticationProvider](https://docs.spring.io/spring-security/reference/servlet/authentication/passwords/dao-authentication-provider.html)
- [Spring Security Reference - UserDetailsService](https://docs.spring.io/spring-security/reference/servlet/authentication/passwords/user-details-service.html)
- [Spring Security Reference - Servlet Authentication Architecture](https://docs.spring.io/spring-security/reference/servlet/authentication/architecture.html)
- [Spring Boot Reference - Spring Security](https://docs.spring.io/spring-boot/reference/web/spring-security.html)
