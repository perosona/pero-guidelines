# Kotlin Code Style

Based on the [official Kotlin coding conventions](https://kotlinlang.org/docs/coding-conventions.html).

## Naming

### Packages & Classes
```kotlin
// Packages: lowercase, no underscores
org.example.project

// Classes & objects: UpperCamelCase
class DeclarationProcessor { }
object EmptyDeclarationProcessor : DeclarationProcessor() { }
```

### Functions & Properties
```kotlin
// Functions: lowerCamelCase
fun processDeclarations() { }
var declarationCount = 1

// Constants: SCREAMING_SNAKE_CASE
const val MAX_COUNT = 8
val USER_NAME_FIELD = "UserName"

// Backing properties
class C {
    private val _elementList = mutableListOf<Element>()
    val elementList: List<Element> get() = _elementList
}
```

### Acronyms
- 2글자: 모두 대문자 → `IOStream`
- 3글자 이상: 첫 글자만 대문자 → `XmlFormatter`, `HttpInputStream`

### Test Method Names
```kotlin
@Test fun `정상 - 회원가입하면 저장된다`() { }
@Test fun `예외 - 중복 이메일로 가입하면 예외가 발생한다`() { }
```

---

## Formatting

### Indentation
- **4 spaces** (탭 사용 금지)
- 여는 중괄호는 줄 끝, 닫는 중괄호는 별도 줄

### 클래스 헤더
```kotlin
// 파라미터마다 한 줄 + trailing comma
class Person(
    id: Int,
    name: String,
    surname: String,
) : Human(id, name) { }
```

### 함수
```kotlin
// 표현식 바디 선호
fun foo(): Int = 1

// 파라미터가 많으면 줄바꿈
fun longMethod(
    argument: ArgumentType = defaultValue,
    argument2: AnotherArgumentType,
): ReturnType { }
```

### import 사용 필수
클래스 참조 시 반드시 `import`로 선언하고 단순 클래스명 사용. `_root_ide_package_` 접두사나 fully qualified name 사용 금지:
```kotlin
// Good
import com.acompli.domain.category.service.CategoryDomainService
val sut = CategoryDomainService()

// Bad
val sut = _root_ide_package_.com.acompli.domain.category.service.CategoryDomainService()
val sut = com.acompli.domain.category.service.CategoryDomainService()
```

### if 블록 중괄호
단일 구문이어도 항상 중괄호 사용:
```kotlin
// Good
if (member != null) {
    throw DuplicateMemberException()
}

// Bad
if (member != null) throw DuplicateMemberException()
```

### 체인 호출
```kotlin
// . 또는 ?. 를 다음 줄 앞에 배치
val result = owner
    ?.firstChild!!
    .siblings(forward = true)
    .filter { it > 10 }
```

### 람다
```kotlin
// 중괄호와 화살표 주위 공백
list.filter { it > 10 }

// 여러 줄 람다: 파라미터를 첫 줄에
appendCommaSeparated(properties) { prop ->
    val value = prop.get(obj)
}
```

### Trailing Comma
선언부에서 사용 권장 (diff 가독성 향상):
```kotlin
fun foo(
    x: Int,
    y: Int,   // trailing comma
) { }

val list = listOf(
    "red",
    "green",  // trailing comma
)
```

### 수정자(Modifier) 순서
```
public/protected/private/internal
expect/actual
final/open/abstract/sealed/const
external → override → lateinit → tailrec
vararg → suspend → inner
enum/annotation/fun → companion
inline/value → infix → operator → data
```

---

## Idioms

### 불변성 우선
```kotlin
val x = 5           // var 대신 val 사용
val list = listOf() // mutableListOf 대신 listOf 사용
```

### 기본값 파라미터
```kotlin
// 오버로딩 대신 기본값 사용
fun foo(a: String = "a") { }
```

### 조건 표현식
```kotlin
// 표현식으로 사용
return if (x) {
    foo()
} else {
    bar()
}

// when: 3가지 이상 분기
when (x) {
    0 -> "zero"
    1 -> "one"
    else -> "many"
}

// 이진 분기: if/else
if (x == null) {
    ...
} else {
    ...
}
```

### Nullable Boolean
```kotlin
if (value == true) { 
    ...
}
if (value == false) { 
    ...
}
```

### 루프 대신 고차 함수 선호
```kotlin
list.filter { it > 10 }.map { it * 2 }

// 반열린 범위
for (i in 0..<n) {
    ...
}   // 권장
for (i in 0..n - 1) {
    ...
} // 비권장
```

### 문자열
```kotlin
// 템플릿 사용
"Hello $name, you have ${children.size} children"

// 멀티라인
val text = """
    |Line 1
    |Line 2
""".trimMargin()
```

### 함수 vs 프로퍼티
다음 조건에서는 프로퍼티 선호:
- 예외를 던지지 않음
- 계산 비용이 저렴하거나 캐시됨
- 객체 상태가 바뀌지 않으면 동일 결과 반환

### Named Arguments
```kotlin
// 언제나 사용
drawSquare(x = 10, y = 10, width = 100, height = 100, fill = true)
```

---

## 문서화

```kotlin
// 긴 KDoc
/**
 * Returns the absolute value of the given [number].
 *
 * @param number the number whose absolute value to return
 */
fun abs(number: Int): Int { }

// 짧은 KDoc
/** Returns the size of the collection. */
val size: Int
```

- `@param`/`@return` 대신 본문의 `[참조]` 인라인 링크 선호
- public API에는 KDoc 필수

---

## 불필요한 구문 제거

```kotlin
// Unit 반환형 생략
fun foo() { 
    
}  // ": Unit" 불필요

// 세미콜론 생략

// 단순 변수: 중괄호 없이 템플릿
"$name"       // 권장
"${name}"     // 불필요
```

