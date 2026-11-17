# Validating Beans

`assertThatBean(Object)` returns an `AbstractBeanAssert<?, ACTUAL>`. It runs
[`Validator.validate`](https://jakarta.ee/specifications/bean-validation/3.1/apidocs/jakarta.validation/jakarta/validation/validator#validate(T,java.lang.Class...))
and `Validator.validateProperty` on the actual bean, and (see [[Executable Validation]]) method validation on it.

Every method below fails with an `AssertionError` when the actual bean is `null`.

## Whole bean

```java
assertThatBean(new User("Jane", 28)).isValid();
assertThatBean(new User(null, 0)).isNotValid();
```

| Method | Passes when |
|---|---|
| `isValid()` | `validate(actual, groups)` is empty |
| `isValid(Consumer<Set<ConstraintViolation<T>>>)` | same, handing the violations to the consumer first |
| `isNotValid()` | `validate(actual, groups)` is not empty |
| `isNotValid(Consumer<Set<ConstraintViolation<T>>>)` | same, handing the violations to the consumer first |

`@Valid` cascades as the specification says: a `@Valid` field's own constraints are validated as part of the bean.

## One property

```java
assertThatBean(new User(null, 0)).hasValidProperty("age");
assertThatBean(new User(null, 0)).doesNotHaveValidProperty("name");
```

| Method | Passes when |
|---|---|
| `hasValidProperty(String)` | `validateProperty(actual, name, groups)` is empty |
| `hasValidProperty(String, Consumer<...>)` | same, handing the violations to the consumer first |
| `doesNotHaveValidProperty(String)` | `validateProperty(actual, name, groups)` is not empty |

`validateProperty` does **not** follow `@Valid`, by specification: `hasValidProperty("user")` checks the constraints
on the `user` property itself (e.g. `@NotNull`), not those inside the `User`.

## The bean as a property value

`AbstractBeanAssert` extends [`AbstractPropertyAssert`](Validating-Values), so a bean can also be checked as the
value of another type's property:

```java
assertThatBean(new User("Jane", 28))
        .isValid()
        .isValidFor(JuniorRegistration.class, "user")
        .isNotValidFor(SeniorRegistration.class, "user");
```

## Groups

`targetingGroups(Class<?>...)` sets the groups for every following call on the same assertion. With none set, the
`Default` group is used. Each call **replaces** the groups; `targetingGroups()` with no argument, or `null`, clears
them back to `Default`. A `null` element is an `IllegalArgumentException`.

```java
assertThatBean(new User("Jane", 59))
        .isValid()
        .targetingGroups(Junior.class).isValid()
        .targetingGroups(Senior.class).isNotValid()
        .targetingGroups().isValid();          // back to Default
```

## Getting at the violations

Two ways, for two intents.

**Consumer overloads** assert validity *and* hand over the set. The consumer is called **before** the check, with an
unmodifiable view which may be empty, so it also runs when the assertion then fails; what it throws propagates and
the check is skipped.

```java
assertThatBean(new User(null, 0)).isNotValid(violations ->
        assertThatConstraintViolations(violations)
                .singleElement()
                .hasMessageTemplate("{jakarta.validation.constraints.NotBlank.message}"));
```

**`extractingViolations()`** asserts nothing about validity; it validates with the configured validator and groups
and returns an assertion on the resulting set (see [[Inspecting Violations]]). The returned assertion keeps this
assertion's description, overriding message and representation.

```java
assertThatBean(new User(null, -1))
        .extractingViolations()
        .hasSize(2)
        .extracting(v -> v.getPropertyPath().toString())
        .containsExactlyInAnyOrder("name", "age");
```

The negative methods (`doesNotHaveValidProperty`, `isNotValidFor`, ...) take no consumer
([#12](https://github.com/jinahya/assertj-validation/issues/12)); use `extractingViolations()` or the
`isNotValid(Consumer)` overload instead.

## Choosing the validator

`usingValidator(Validator)` and `usingValidatorFactory(ValidatorFactory)` apply to every assertion here. See
[[Validator Lifecycle]].
