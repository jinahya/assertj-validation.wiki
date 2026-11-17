# Validator Lifecycle

Every assertion that runs validation ([[Validating Beans]], [[Validating Values]], [[Executable Validation]]) picks
its validator in one of three ways. None of them keeps a resource past the call.

| Configured | What runs | Who closes what |
|---|---|---|
| nothing (default) | a `ValidatorFactory` built with `Validation.buildDefaultValidatorFactory()` for **this one call** | the assertion closes it before returning |
| `usingValidator(validator)` | that validator, as-is | you own it |
| `usingValidatorFactory(factory)` | `factory.getValidator()`, per call | you own the factory; **the assertion never closes it** |

`usingValidator` and `usingValidatorFactory` are alternatives: the last call wins, and passing `null` to either falls
back to the default. Both are configuration, like `targetingGroups`, and apply to every following call on the same
assertion object.

## The default costs a factory per call

Building a factory scans the classpath and parses `META-INF/validation.xml`. That is fine for a handful of tests; a
large suite should share one:

```java
class UserTest {

    static ValidatorFactory factory;

    @BeforeAll static void open()  { factory = Validation.buildDefaultValidatorFactory(); }
    @AfterAll  static void close() { factory.close(); }

    @Test void valid() {
        assertThatBean(new User("Jane", 28)).usingValidatorFactory(factory).isValid();
    }
}
```

or, scoped to a test:

```java
try (ValidatorFactory factory = Validation.buildDefaultValidatorFactory()) {
    assertThatBean(user).usingValidatorFactory(factory).isValid();
    assertThatBean(user).usingValidator(factory.getValidator()).isValid();
}
```

## When to pass a `Validator`

A validator cannot give back its factory, so `usingValidator` is the only way in for:

* a validator customised through `factory.usingContext()` (a message interpolator, a clock provider, ...);
* a validator injected by a framework, e.g. Spring's `LocalValidatorFactoryBean` or a CDI `@Inject Validator`;
* a test double.

## Closed factories

Closing a factory ends the life of every validator taken from it; the specification forbids using those afterwards.
Do not keep a `factory.getValidator()` beyond the factory's `close()`.
