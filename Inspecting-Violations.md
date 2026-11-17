# Inspecting Violations

These assertions take what validation **produced**. They run no validation themselves, so they have no groups and no
validator to configure.

## A set of violations

`assertThatConstraintViolations(Set<? extends ConstraintViolation<T>>)` — the type `validate` and its siblings return
— and `assertThatIterableOfConstraintViolations(Iterable<...>)` return an
`AbstractIterableOfConstraintViolationsAssert<?, T>`. It is an AssertJ `AbstractIterableAssert` whose element
assertion is a `ConstraintViolationAssert<T>`, so the whole iterable vocabulary applies and element navigation lands
on the violation assertion below:

```java
Set<ConstraintViolation<User>> violations = validator.validate(new User(null, -1));

assertThatConstraintViolations(violations)
        .hasSize(2)
        .filteredOn(v -> v.getPropertyPath().toString().equals("name"))
        .singleElement()
        .hasMessageTemplate("{jakarta.validation.constraints.NotBlank.message}")
        .hasInvalidValue(null);

assertThatConstraintViolations(violations)
        .extracting(ConstraintViolation::getMessageTemplate)
        .contains("{jakarta.validation.constraints.PositiveOrZero.message}");
```

`first()`, `last()`, `element(int)` and `singleElement()` all return a `ConstraintViolationAssert<T>`. There are no
path- or template-specific shortcuts on the set yet ([#13](https://github.com/jinahya/assertj-validation/issues/13)):
use `filteredOn` / `extracting`.

From a bean, `assertThatBean(bean).extractingViolations()` gets the same assertion without calling the validator
yourself; see [[Validating Beans]].

## One violation

`assertThatConstraintViolation(ConstraintViolation<T>)` returns an
`AbstractConstraintViolationAssert<?, ConstraintViolation<T>, T>`. For each attribute of the violation there is a
checking method and a navigating one (`extracting...`). A checking method's failure names the attribute that
differed (see [[Failure Messages]]).

| Attribute | Check | Navigate |
|---|---|---|
| `message` | `hasMessage(String)` | — |
| `messageTemplate` | `hasMessageTemplate(String)` | `extractingMessageTemplate()` |
| `invalidValue` | `hasInvalidValue(Object)` | `extractingInvalidValue()` |
| `rootBean` | `hasRootBean(T)`, `doesNotHaveRootBean()` | `extractingRootBean()` |
| `rootBeanClass` | `hasRootBeanClass(Class<T>)` | `extractingRootBeanClass()` |
| `leafBean` | `hasLeafBean(Object)`, `doesNotHaveLeafBean()` | `extractingLeafBean()` |
| `executableParameters` | `hasExecutableParameters(Object[])`, `hasNoExecutableParameters()` | `extractingExecutableParameters()` |
| `executableReturnValue` | `hasExecutableReturnValue(Object)`, `hasNoExecutableReturnValue()` | `extractingExecutableReturnValue()` |
| `propertyPath` | — | `extractingPropertyPath()` → [[Paths and Nodes]] |
| `constraintDescriptor` | — | `extractingConstraintDescriptor()` → [Metadata](Metadata#constraint-descriptors) |
| `unwrap(Class)` | `isEqualToWhenUnwrappedAs(Class, Object)` | `extractingAsUnwrapped(Class, AssertFactory)` |

Prefer `hasMessageTemplate` to `hasMessage`: the interpolated message depends on the default locale and on any
`MessageInterpolator`; the template is what the constraint declares.

```java
assertThatConstraintViolation(violation)
        .hasMessageTemplate("{jakarta.validation.constraints.NotBlank.message}")
        .hasRootBeanClass(User.class)
        .hasInvalidValue(null)
        .extractingPropertyPath()
        .hasSize(1)
        .extractingPropertyNode(0)
        .hasName("name");
```

Most `extracting...` methods also have an overload taking an AssertJ `AssertFactory`, for a more specific
assertion, e.g. `extractingRootBean(UserAssert::new)` or `extractingPropertyPath(MyPathAssert::new)`. The value-typed
ones (`extractingInvalidValue`, `extractingLeafBean`, `extractingExecutableReturnValue`, ...) take an extractor too,
so the value can be typed: `extractingInvalidValue(v -> (String) v.getInvalidValue(), InstanceOfAssertFactories.STRING)`.

## `ConstraintViolationException`

`assertThatConstraintViolationException(ConstraintViolationException)` returns an
`AbstractConstraintViolationExceptionAssert<?>`, which is an AssertJ throwable assertion (`hasMessageContaining`,
`hasCauseInstanceOf`, ... all apply), plus:

| Method | |
|---|---|
| `hasViolationOn(String)` | at least one violation whose `propertyPath.toString()` equals the argument, e.g. `"name"` or `"greet.arg0"` |
| `extractingConstraintViolations()` | a collection assertion on `getConstraintViolations()` |

Use it when a framework, not the test, triggers validation — a Spring `@Validated` service, a CDI interceptor, JPA
lifecycle validation:

```java
ConstraintViolationException thrown = catchThrowableOfType(
        ConstraintViolationException.class, () -> service.register(new User(null, 0)));

assertThatConstraintViolationException(thrown)
        .hasViolationOn("register.arg0.name")
        .extractingConstraintViolations()
        .hasSize(1);
```
