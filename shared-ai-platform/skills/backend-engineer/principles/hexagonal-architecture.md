# Hexagonal Architecture (Ports & Adapters) 가이드

**Hexagonal Architecture** 기반
외부 세계(HTTP, DB, 외부 API)와 비즈니스 로직 명확히 분리, 테스트 용이성과 유지보수성 확보

---

## 디렉토리 구조

```
com.acompli/
├── adapter/
│   ├── in/                              # 외부 요청 수신 (Controller, Request/Response DTO)
│   │   ├── annotation/                  # @MemberId 등 커스텀 파라미터 어노테이션
│   │   ├── interceptor/                 # AuthInterceptor, AuthContext, WebConfig
│   │   └── web/                         # HTTP 요청 처리 ({Domain}ApiAdapter)
│   │       └── {domain}/
│   │           ├── {Domain}ApiAdapter.kt
│   │           ├── request/             # HTTP 요청 DTO
│   │           └── response/            # HTTP 응답 DTO
│   └── out/                             # 외부 시스템 호출 (DB, FCM 등 구현체)
│       ├── authentication/              # PasetoClient (토큰 발급/검증)
│       ├── encrypt/                     # EncryptClient, Argon2PasswordEncoder
│       ├── email/                       # EmailSenderAdapter
│       └── persistence/                 # JPA 저장소
│           └── {domain}/
│               ├── {Domain}JpaRepository.kt    # Spring Data JPA 인터페이스
│               └── {Domain}Repository.kt       # Output Port 구현체
├── application/                         # UseCase, Command/Query/Result (트랜잭션 경계)
│   ├── command/                         # 상태 변경 요청 DTO
│   │   └── {domain}/
│   │       └── {Domain}Command.kt
│   ├── query/                           # 조회 요청 DTO
│   │   └── {domain}/
│   │       └── {Domain}Query.kt
│   ├── result/                          # 반환 데이터 DTO
│   │   └── {domain}/
│   │       └── {Domain}Result.kt
│   ├── usecase/                         # Inbound Port 인터페이스
│   │   └── {domain}/
│   │       └── {Behavior}Usecase.kt
│   └── service/                         # Usecase 구현체 (Application Services)
│       └── {domain}/
│           ├── {Behavior}{Domain}ApplicationService.kt
│           └── exception/               # 애플리케이션 예외
├── domain/                              # 비즈니스 로직, Port/out 인터페이스, 도메인 이벤트 (외부 의존 없음)
│   ├── {domain}/
│   │   ├── {Domain}.kt                  # Entity (JPA 매핑 포함)
│   │   ├── exception/                   # 도메인 예외
│   │   ├── event/                       # 도메인 이벤트
│   │   └── service/                     # {Domain}DomainService
│   ├── model/
│   │   └── BaseEntity.kt               # 공통 JPA 베이스 엔티티
│   ├── types/                           # Value Object (@Embeddable)
│   └── port/
│       └── out/                         # 앱이 외부에 요청하는 인터페이스 (Output Ports)
│           └── {domain}/
│               ├── {Domain}CommandPort.kt
│               └── {Domain}QueryPort.kt
└── shared/                              # 예외, 상수 등 전역 공통
    ├── annotation/                      # @Encrypt 등
    ├── config/                          # EncryptionConfig
    ├── constant/                        # StatusCode
    └── exception/                       # AcompliException 계층
```

---

## 의존성 방향

```
adapter/in → application/usecase → application/service → domain/port/out ← adapter/out
                                            ↓
                                         domain
```

- `domain`은 어디에도 의존하지 않는다 (JPA 어노테이션은 허용)
- `domain/port/out` 방향만 허용 — `adapter`는 `domain`을 직접 참조하지 않는다
- `application/service`는 `domain`과 `domain/port/out`에만 의존
- `adapter/in`은 `application/usecase`와 `application/command|query|result` DTO에만 의존
- `adapter/out`은 `domain/port/out`과 `domain`에만 의존

---

## 요청 흐름

```
HTTP Request
    ↓
{Domain}ApiAdapter          # Request DTO → Command/Query
    ↓
{Behavior}Usecase           # 인터페이스 (application/usecase)
    ↓
{Behavior}ApplicationService # 비즈니스 오케스트레이션 (application/service)
    ↓
Output Port 인터페이스       # 추상화 (domain/port/out)
    ↓
Repository / Client         # 실제 구현체 (adapter/out)
```

---

## 계층별 책임

### adapter/in — Controller (ApiAdapter)

- HTTP 요청을 받아 `Command` / `Query`로 변환
- Usecase 호출 후 결과를 HTTP 응답으로 변환
- 비즈니스 로직 없음, 변환 로직만

```kotlin
@RestController
@RequestMapping("/api/v1/guest")
class GuestApiAdapter(
    private val signUpUsecase: SignUpUsecase,
) {
    @PostMapping("/sign-up")
    fun signUp(@RequestBody request: SignUpRequest): ResponseEntity<SignUpResponse> {
        val (email, password, confirmPassword) = request
        val result = signUpUsecase.execute(
            SignUpCommand(email = email, password = password, confirmPassword = confirmPassword)
        )
        return ResponseEntity.ok(SignUpResponse(userId = result.userId))
    }
}
```

**Request/Response DTO 위치**: `adapter/in/web/{domain}/request/`, `response/`

---

### application/command|query|result — Command / Query / Result

- 앱 경계로 들어오는 데이터 전달 객체
- 순수 data class (비즈니스 로직 없음)
- 복잡한 생성 로직은 `companion object.from()` 패턴 사용

```kotlin
// command/ — 상태 변경 요청
data class SignUpCommand(
    val email: String,
    val password: String,
    val confirmPassword: String,
)

// query/ — 조회 요청
data class SignInQuery(val email: String, val password: String)

// result/ — 반환 데이터
data class SignInResult(val token: String)
```

---

### application/usecase — Usecase 인터페이스

- 비즈니스 유스케이스를 나타내는 인터페이스
- `{Behavior}Usecase` 명명 규칙
- `execute()` 단일 메서드

```kotlin
interface SignUpUsecase {
    fun execute(command: SignUpCommand): SignUpResult
}
```

---

### application/service — Application Service

- Usecase 인터페이스 구현
- 비즈니스 오케스트레이션: Domain + Output Port 조합
- 트랜잭션 관리 (`@Transactional`)
- `@Service` 어노테이션

```kotlin
@Service
class SignUpApplicationService(
    private val saveMemberPort: SaveMemberPort,
    private val findMemberPort: FindMemberPort,
    private val memberDomainService: MemberDomainService,
) : SignUpUsecase {

    @Transactional
    override fun execute(command: SignUpCommand): SignUpResult {
        memberDomainService.validateDuplicateMember(
            member = findMemberPort.findBy(Email { command.email })
        )
        val member = saveMemberPort.save(
            Member.create(email = Email { command.email }, password = Password { command.password })
        )
        return SignUpResult(userId = member.id!!)
    }
}
```

- 쓰기: `@Transactional`
- 읽기: `@Transactional(readOnly = true)`

---

### domain/port/out — Output Port 인터페이스

- 앱이 외부에 요청하는 추상화 (저장, 조회, 토큰 발급 등)
- `domain` 패키지 내에 위치 — 도메인이 필요로 하는 외부 인터페이스를 도메인이 소유

```kotlin
interface SaveMemberPort {
    fun save(member: Member): Member
}

interface FindMemberPort {
    fun findBy(email: Email): Member?
}
```

---

### adapter/out — Repository (Persistence Adapter)

- Output Port 구현체
- `{Domain}JpaRepository` (Spring Data JPA 인터페이스) + `{Domain}Repository` (Port 구현 어댑터) 2파일 구조
- `@Repository` 어노테이션

```kotlin
interface MemberJpaRepository : JpaRepository<Member, Long> {
    fun findByEmail(email: Email): Member?
}

@Repository
class MemberRepositoryAdapter(
    private val memberJpaRepository: MemberJpaRepository,
) : SaveMemberPort, FindMemberPort {

    override fun save(member: Member): Member = memberJpaRepository.save(member)

    override fun findBy(email: Email): Member? = memberJpaRepository.findByEmail(email)
}
```

---

## 네이밍 컨벤션 요약

| 계층 | 명명 규칙 | 예시 |
|------|----------|------|
| Controller | `{Domain}ApiAdapter` | `GuestApiAdapter` |
| Usecase | `{Behavior}Usecase` | `SignUpUsecase` |
| Application Service | `{Behavior}{Domain}ApplicationService` | `SignUpApplicationService` |
| Command | `{Domain}Command` | `SignUpCommand` |
| Query | `{Domain}Query` | `SignInQuery` |
| Result | `{Domain}Result` | `SignInResult`, `SignUpResult` |
| Output Port | `{Behavior}{Domain}Port` | `SaveMemberPort`, `FindMemberPort` |
| JPA Repository | `{Domain}JpaRepository` | `MemberJpaRepository` |
| Persistence Adapter | `{Domain}Repository` | `MemberRepositoryAdapter` |
| Domain Service | `{Domain}DomainService` | `MemberDomainService` |

---

## 예외 처리

```
AcompliException(code: Int, message: String)
├── AcompliDomainException(message)    → 422 비즈니스 규칙 위반
├── AcompliNotFoundException(message)  → 404 리소스 없음
└── AcompliForbiddenException()        → 403 권한 없음
```

- 도메인 규칙 위반: `domain/{domain}/exception/`에 정의
- 애플리케이션 예외: `application/service/{domain}/exception/`에 정의
- `GlobalControllerAdvice`가 `AcompliException`을 HTTP 응답으로 변환

---

## 인증 흐름

```
HTTP Request (Authorization: Bearer <token>)
    ↓
AuthInterceptor.preHandle()       # 토큰 추출 & 검증
    ↓
AuthContext.setUserId(memberId)   # ThreadLocal에 저장
    ↓
Controller 메서드(@MemberId Long memberId)
    ↓
MemberIdArgumentResolver          # @MemberId → AuthContext.userId()
```

- `/api/v1/guest/**` 경로는 인증 제외 (WebConfig)
- `AuthContext`는 요청 종료 시 자동 정리

---

## 새 도메인 추가 체크리스트

도메인 `{Domain}` 추가 시 생성 순서:

1. **domain**: `{Domain}.kt` (Entity) + Value Types + `domain/port/out/{domain}/` 인터페이스
2. **application/command|query|result**: `{Domain}Command.kt`, `{Domain}Query.kt`, `{Domain}Result.kt`
3. **application/usecase**: `{Behavior}Usecase.kt`
4. **application/service**: `{Behavior}{Domain}ApplicationService.kt`
5. **adapter/out**: `{Domain}JpaRepository.kt`, `{Domain}Repository.kt`
6. **adapter/in/web**: `{Domain}ApiAdapter.kt` + request/, response/ DTO

