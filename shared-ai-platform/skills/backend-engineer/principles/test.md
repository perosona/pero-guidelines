아래에 제공하는 "테스트 대상 코드"를 기준으로 컴파일 가능한 Kotlin 테스트 코드를 생성해줘.

[테스트 대상 코드 규칙]

- 테스트 대상은 아래에 명시된 클래스 1개이다
- 해당 클래스의 public method를 기준으로 테스트를 작성한다
- 생성자, 필드, private method는 테스트 대상이 아니다
- 필요한 의존성(Port)은 Mock으로 대체한다

[환경]

- Kotlin
- JUnit5
- MockK

[테스트 대상 유형]

- Application Service(*ApplicationService.kt) 또는 Domain Service(*DomainService.kt)
- (Controller / Adapter / Config 클래스는 테스트 대상 아님)

[Mocking 규칙]

- Out Port(Repository, External API, Event Publisher 등)만 Mock
- Entity / Value Object / Aggregate Root는 Mock 금지
- Mock 사용은 최소화

[테스트 범위]

- 성공 시나리오 최소 1개
- 실패 시나리오 1~3개 반드시 포함
    - 중복 데이터
    - 리소스 없음
    - 비즈니스 규칙 위반
    - 외부 Port 실패 (해당되는 경우)

[테스트 스타일]

- Given / When / Then 구조 명확히 분리
- 정상/예외 prefix + 테스트 메서드명은 행위 + 결과 기반으로 작성
  예) `예외 - 이미 존재하는 이메일로 회원가입하면 예외가 발생한다`
  예) `정상 - 존재하지 않는 이메일로 회원가입하면 성공한다`
- 하나의 테스트에서는 하나의 행위만 검증
- displayName은 작성하지 않는다.

[Assertion 규칙]

- assertTrue / assertFalse 남용 금지
- 의미 있는 도메인 값 사용
- try-catch 기반 테스트 금지
- 가능한 경우 AssertJ 또는 kotest matcher 사용

[Spring 관련]

- @SpringBootTest 사용 금지
- Spring Context 로딩 없이 단위 테스트로 작성
- @ExtendWith(MockitoExtension::class) 또는 MockK 기준

[Kotlin 주의사항]

- lateinit var 남용 금지
- 불필요한 @BeforeEach 금지

[출력 규칙]

- 설명, 해설, 주석 없이 테스트 코드만 출력
- 컴파일 가능한 단일 테스트 파일로 출력

[테스트 대상 코드]

- 아래에 테스트하고 싶은 클래스 전체 코드를 그대로 붙여넣을 것
- import, package 포함
- 의존하는 인터페이스(Port)가 있으면 함께 포함해도 됨

