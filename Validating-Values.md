# Validating Values

`assertThatProperty(Object)` returns an `AbstractPropertyAssert<?, ACTUAL>`. It checks a **value** against the
constraints of a property of a bean type, without creating the bean, through
[`Validator.validateValue`](https://jakarta.ee/specifications/bean-validation/3.1/apidocs/jakarta.validation/jakarta/validation/validator#validateValue(java.lang.Class,java.lang.String,java.lang.Object,java.lang.Class...)).

```java
assertThatProperty("Jane").isValidFor(User.class, "name");   // passes
assertThatProperty(null  ).isValidFor(User.class, "name");   // fails: @NotBlank
assertThatProperty(""    ).isValidFor(User.class, "name");   // fails
assertThatProperty(" "   ).isValidFor(User.class, "name");   // fails

assertThatProperty(28 ).isValidFor(User.class, "age");       // passes
assertThatProperty(-1 ).isNotValidFor(User.class, "age");    // passes: @PositiveOrZero
assertThatProperty(300).isNotValidFor(User.class, "age");    // passes: @Max(0x7F)
```

| Method | Passes when |
|---|---|
| `isValidFor(Class<T>, String)` | `validateValue(type, property, actual, groups)` is empty |
| `isValidFor(Class<T>, String, Consumer<Set<ConstraintViolation<T>>>)` | same, handing the violations to the consumer first |
| `isNotValidFor(Class<T>, String)` | `validateValue(type, property, actual, groups)` is not empty |

Unlike the bean assertion, the actual value **may be `null`**: `null` is a legitimate value to check against
`@NotNull` or `@NotBlank`. The bean type and property name must not be `null` (`NullPointerException`).

## Groups

Groups work as on [Validating Beans](Validating-Beans#groups):

```java
assertThatProperty(59)
        .isValidFor(User.class, "age")
        .targetingGroups(Junior.class).isValidFor(User.class, "age")
        .targetingGroups(Senior.class).isNotValidFor(User.class, "age");
```

## Limits

* `validateValue` does not follow `@Valid`, by specification: checking a `User` against `Registration.user` checks
  only the constraints declared on `user` (e.g. `@NotNull`), not the `User`'s own.
* An unknown property name is the provider's `IllegalArgumentException`, not an assertion failure.
