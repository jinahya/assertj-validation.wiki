# Getting Started

## Dependencies

```xml
<dependency>
  <groupId>io.github.jinahya</groupId>
  <artifactId>assertj-validation</artifactId>
  <version><!-- see Maven Central --></version>
  <scope>test</scope>
</dependency>
```

The two APIs it sits between are **provided**: the consumer brings its own AssertJ and Jakarta Validation API, at
versions of its choosing. Running validation also needs a provider. For Jakarta EE 11:

```xml
<dependency>
  <groupId>org.assertj</groupId>
  <artifactId>assertj-core</artifactId>
  <version>3.27.7</version>
  <scope>test</scope>
</dependency>
<dependency>
  <groupId>jakarta.validation</groupId>
  <artifactId>jakarta.validation-api</artifactId>
  <version>3.1.1</version>
  <scope>provided</scope>
</dependency>
<dependency>
  <groupId>org.hibernate.validator</groupId>
  <artifactId>hibernate-validator</artifactId>
  <version>9.1.4.Final</version>
  <scope>test</scope>
</dependency>
<dependency>
  <groupId>org.glassfish.expressly</groupId>
  <artifactId>expressly</artifactId>
  <version>6.0.0</version>
  <scope>test</scope>
</dependency>
```

For Jakarta EE 10, use `jakarta.validation-api` 3.0.2, Hibernate Validator 8.0.x and Expressly 5.0.x.

If every assertion is handed a validator of your own (see [[Validator Lifecycle]]), the default provider is never
looked up, but whatever built your validator must still be on the classpath.

## Three ways in

All three expose the same entry points; pick the one your test style uses.

```java
// 1. static imports
import static com.github.jinahya.assertj.validation.ValidationAssertions.*;
assertThatBean(user).isValid();

// 2. BDD style: each assertThatXxx is thenXxx
import static com.github.jinahya.assertj.validation.ValidationBDDAssertions.*;
thenBean(user).isValid();

// 3. a mixin interface, for test classes that prefer no static imports
class UserTest implements WithValidationAssertions {
    @Test void valid() { assertThatBean(user).isValid(); }
}
```

Static-importing both `ValidationAssertions.*` and AssertJ's `Assertions.*` is fine; the one shared name,
`assertThatPath`, resolves by argument type (`jakarta.validation.Path` vs `java.nio.file.Path`).

## The model used throughout this wiki

```java
interface Junior {}
interface Senior {}

class User {
    @NotBlank
    String name;

    @Max(0x7F)
    @PositiveOrZero
    @Min(value = 60, groups = Senior.class)
    @Max(value = 59, groups = Junior.class)
    int age;
}
```

## A first test

```java
@Test
void user() {
    assertThatBean(new User("Jane", 28)).isValid();
    assertThatBean(new User(null, 28)).isNotValid();
    assertThatBean(new User("Jane", 28)).targetingGroups(Senior.class).isNotValid();

    assertThatProperty(" ").isNotValidFor(User.class, "name");

    assertThatBean(new User(null, -1))
            .extractingViolations()
            .extracting(v -> v.getPropertyPath().toString())
            .containsExactlyInAnyOrder("name", "age");
}
```

Next: [[Validating Beans]].
