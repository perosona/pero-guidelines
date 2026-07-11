# DDD (Domain-Driven Design) 가이드

도메인 모델은 **JPA와 직접 매핑**
별도의 ORM 매핑 레이어(Mapper) 없이 Entity가 도메인 객체 역할을 동시 수행

---

## 도메인 모델 구성 요소

```
domain/
├── model/
│   └── BaseEntity.kt          # 공통 JPA 매핑 베이스
├── {domain}/
│   ├── {Domain}.kt            # Aggregate Root (Entity)
│   ├── exception/             # 도메인 예외
│   └── service/               # 도메인 서비스 (선택)
└── types/
    ├── {ValueType}.kt         # Value Object (@Embeddable)
    └── exception/             # Value Object 유효성 예외
```

---

## BaseEntity — 공통 JPA 베이스

모든 Entity는 `BaseEntity`를 상속합니다.

```kotlin
@MappedSuperclass
@EntityListeners(AuditingEntityListener::class)
class BaseEntity {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    @Column(name = "id", nullable = false, insertable = false, updatable = false)
    val id: Long? = null

    @CreatedDate
    lateinit var createdAt: LocalDateTime

    @LastModifiedDate
    lateinit var updatedAt: LocalDateTime

    var deletedAt: LocalDateTime? = null

    fun remove() {
        this.deletedAt = LocalDateTime.now()
    }
}
```

- `id`는 DB 자동 생성 (`IDENTITY` 전략), Kotlin `val`로 선언 (insertable/updatable = false)
- Soft Delete: `deletedAt`으로 처리 (`remove()` 호출)
- JPA Auditing 활성화 필요: `@EnableJpaAuditing` (Application 클래스)

---

## Entity (Aggregate Root)

도메인 Entity는 JPA `@Entity`와 도메인 규칙을 함께 담습니다.

```kotlin
@Entity
@Table(
    name = "members",
    uniqueConstraints = [UniqueConstraint(columnNames = ["email"])],
)
@EntityListeners(EncryptionEntityListener::class)   // 필요 시 EntityListener 추가
class Member(
    @Embedded private val nickname: Nickname,
    @Embedded private val email: Email,
    @Embedded val password: Password,
) : BaseEntity() {

    companion object {
        fun create(nickname: Nickname, email: Email, password: Password): Member {
            return Member(nickname = nickname, email = email, password = password)
        }
    }
}
```

**규칙**:
- `@Entity` + `@Table(name = "테이블명")`
- Value Object는 `@Embedded`로 합성
- 생성 로직은 `companion object.create()` 팩토리 메서드로 캡슐화
- 도메인 행동 메서드를 Entity 내부에 정의 (도메인 로직 응집)
- `class` (not `data class`) — JPA 프록시 호환성

**@Entity 클래스 JPA 요구사항**:
- 기본 생성자 필요 (Kotlin JPA 플러그인이 자동 생성)
- `open` 키워드 필요 (Kotlin JPA 플러그인이 자동 적용)
- `id` 필드 필수 (`BaseEntity`에서 상속)

---

## Value Object (@Embeddable)

핵심 가치: **자체 유효성 검증** + **의미 있는 타입**으로 원시값 포장

```kotlin
@Embeddable
data class Email(
    @Column(name = "email", nullable = false, length = 200)
    private val value: String,
) {
    init {
        if (!EMAIL_REGEX.toRegex().matches(value)) {
            throw InvalidEmailException(value)
        }
    }
}
```

**규칙**:
- `@Embeddable` + `data class`
- `@Column`으로 DB 컬럼 매핑 직접 지정
- `init {}` 블록에서 유효성 검증 → 유효하지 않으면 즉시 예외
- 생성자를 통해서만 생성 가능 (불변성 보장)

**람다 팩토리 함수** — 가독성을 위한 최상위 함수 패턴:
```kotlin
fun Email(value: () -> String) = Email(value = value())

// 사용 시
Email { "user@example.com" }
Email { rawEmailString }
```

**중첩 Value Object** — `@AttributeOverride`로 컬럼명 재정의:
```kotlin
@Embeddable
data class Period(
    @AttributeOverride(name = "value", column = Column(name = "start_at", nullable = false))
    val startAt: Time,
    @AttributeOverride(name = "value", column = Column(name = "end_at", nullable = false))
    val endAt: Time,
)
```

---

## Value Object 예외

Value Object 유효성 위반은 도메인 예외로 처리:

```kotlin
// domain/types/exception/
class InvalidEmailException(email: String) : AcompliDomainException(
    message = "'$email'은 유효한 이메일 형식이 아닙니다."
)

class InvalidNameException(min: Int, max: Int) : AcompliDomainException(
    message = "이름은 ${min}자 이상 ${max}자 이하여야 합니다."
)
```

모두 `AcompliDomainException` (HTTP 422) 상속.

---

## 도메인 서비스

Entity 단독으로 수행하기 어려운 **여러 도메인 객체 간 협력 로직**을 담습니다.

```kotlin
@Service
class MemberDomainService {

    fun validateDuplicateMember(member: Member?) {
        if (member == null) return
        throw DuplicateMemberException()
    }
}
```

**사용 기준**:
- 단일 Entity에 속하지 않는 도메인 규칙
- 여러 Aggregate 간 조정이 필요한 로직
- 순수 도메인 로직 (외부 의존 없음)

**사용하지 않아야 할 곳**:
- 단순 CRUD → Application Service에서 직접 처리
- 인프라 의존 로직 → Output Port로 추상화

---

## Entity 내 도메인 행동

상태 변경 메서드는 Entity 내부에 정의합니다:

```kotlin
class Member(...) : BaseEntity() {

    fun changeNickname(newNickname: Nickname) {
        this.nickname = newNickname
    }

    fun deactivate() {
        this.remove()   // BaseEntity.remove() 호출
    }
}
```

---

## JPA 매핑 전략 요약

| 패턴 | 어노테이션 | 예시 |
|------|-----------|------|
| Entity | `@Entity`, `@Table` | `Member`, `Advertise` |
| 공통 필드 상속 | `@MappedSuperclass` | `BaseEntity` |
| Value Object 합성 | `@Embeddable`, `@Embedded` | `Email`, `Nickname` |
| 중첩 Value Object | `@AttributeOverride` | `Period` |
| 유니크 제약 | `@UniqueConstraint` | `members.email` |
| EntityListener | `@EntityListeners` | 암호화 처리 |
| Auditing | `@CreatedDate`, `@LastModifiedDate` | `BaseEntity` |

---

## Entity에서 JPA 컬럼 매핑 규칙

- 컬럼명: `snake_case` (DB 표준)
- 테이블명: 복수형 (`members`, `advertises`, `challenges`)
- `nullable = false` 명시 (DDL 생성 및 의도 명확화)
- `length` 지정 (문자열 타입)
- PK: `id`, `GenerationType.IDENTITY` (MySQL AUTO_INCREMENT)

```kotlin
@Embeddable
data class Title(
    @Column(name = "title", nullable = false, length = 200)
    val value: String,
)
```

---

## 암호화 필드 — @Encrypt

민감 데이터 필드에 `@Encrypt`를 붙이면 `@PrePersist` / `@PreUpdate` 시 자동 암호화됩니다.

```kotlin
@Embeddable
data class Password(
    @Encrypt                                            // 암호화 대상 마킹
    @Column(name = "password", nullable = false, length = 200)
    val value: String,
) {
    init {
        if (!PASSWORD_REGEX.toRegex().matches(value)) {
            throw InvalidPasswordException(...)
        }
    }
}
```

암호화 흐름:
```
Entity 저장 시
    → EncryptionEntityListener.@PrePersist
    → 필드 재귀 탐색 (@Encrypt 어노테이션 탐지)
    → EncryptServiceProvider.encryptService.encrypt(value)
    → Argon2 해시 저장
```

`@Encrypt`는 Value Object 필드에도 적용 가능 (재귀 탐색).

---

## 패키지 구조 예시 — Member 도메인

```
domain/member/
├── Member.kt                      # Aggregate Root (@Entity)
├── exception/
│   └── DuplicateMemberException.kt
└── service/
    └── MemberDomainService.kt

domain/types/
├── Email.kt                       # @Embeddable
├── Nickname.kt                    # @Embeddable
├── Password.kt                    # @Embeddable (@Encrypt)
└── exception/
    ├── InvalidEmailException.kt
    ├── InvalidNameException.kt
    └── InvalidPasswordException.kt
```

---

## 새 Entity 추가 체크리스트

1. Value Object 정의 (`@Embeddable` + `init` 유효성 검증 + 예외 클래스)
2. Entity 정의 (`@Entity` + `@Table` + `BaseEntity` 상속 + `@Embedded` 합성)
3. 팩토리 메서드 `companion object.create()` 추가
4. 필요 시 DomainService 정의
5. Liquibase 마이그레이션 (`./gradlew generateMigration`)

---

## 금지 사항

- Entity에 `@Transactional` 사용 금지 — 트랜잭션은 Application Service 계층에서 관리
- Entity에서 Repository 직접 호출 금지 — Output Port를 통해야 함
- `data class`로 Entity 정의 금지 — JPA 프록시 문제 및 `equals/hashCode` 오작동
- Value Object에 setter 노출 금지 — `val`로 불변성 유지
- 유효성 검증 로직을 Application Service에 두지 않기 — Value Object `init`에서 처리
