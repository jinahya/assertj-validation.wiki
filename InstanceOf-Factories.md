# InstanceOf Factories

`ValidationInstanceOfAssertFactories` holds an AssertJ
[`InstanceOfAssertFactory`](https://www.javadoc.io/doc/org.assertj/assertj-core/latest/org/assertj/core/api/InstanceOfAssertFactory.html)
for every type validation **produces**, for `asInstanceOf(..)` and AssertJ's own `extracting(.., factory)`. As in
AssertJ's `InstanceOfAssertFactories`, non-generic types are constants and generic ones are methods.

```java
import static com.github.jinahya.assertj.validation.ValidationInstanceOfAssertFactories.*;

assertThat(thrown)
        .asInstanceOf(CONSTRAINT_VIOLATION_EXCEPTION)
        .hasViolationOn("name");

assertThat(violations)
        .first(constraintViolation())
        .hasMessageTemplate("{jakarta.validation.constraints.NotBlank.message}");

assertThat(violation)
        .extracting(ConstraintViolation::getPropertyPath, ValidationInstanceOfAssertFactories.PATH)
        .hasSize(1);
```

`PATH` needs qualifying when AssertJ's `Assertions.*` is static-imported too: `Assertions` inherits AssertJ's own
`InstanceOfAssertFactories.PATH`, for `java.nio.file.Path`, and the bare name is ambiguous.

| Factory | Assertion |
|---|---|
| `constraintViolation()` | `AbstractConstraintViolationAssert` |
| `constraintDescriptor()` | `AbstractConstraintDescriptorAssert` |
| `CONSTRAINT_VIOLATION_EXCEPTION` | `AbstractConstraintViolationExceptionAssert` |
| `PATH` | `AbstractPathAssert` |
| `NODE` | `AbstractNodeAssert` |
| `BEAN_NODE`, `PROPERTY_NODE`, `METHOD_NODE`, `CONSTRUCTOR_NODE`, `PARAMETER_NODE`, `CROSS_PARAMETER_NODE`, `RETURN_VALUE_NODE`, `CONTAINER_ELEMENT_NODE` | the typed node assertions |
| `BEAN_DESCRIPTOR`, `PROPERTY_DESCRIPTOR`, `METHOD_DESCRIPTOR`, `CONSTRUCTOR_DESCRIPTOR`, `PARAMETER_DESCRIPTOR`, `RETURN_VALUE_DESCRIPTOR`, `CROSS_PARAMETER_DESCRIPTOR`, `CONTAINER_ELEMENT_TYPE_DESCRIPTOR`, `GROUP_CONVERSION_DESCRIPTOR` | the descriptor assertions |

## What has none

The assertions that **run** validation (bean, property value, constructor) and the set of violations have no factory:
they are where a test starts, not values met while navigating, and a factory would have to fix the root bean type.
Use their entry points.

## Node factories check the kind

The `..._NODE` factories check `Path.Node.getKind()`, because the `instanceof` test `asInstanceOf` performs cannot
tell nodes apart: Hibernate Validator's node class implements every `Path.Node` subtype at once. Without the check,
`asInstanceOf(PROPERTY_NODE)` would accept a method node and fail later, from inside the provider.

A node of the wrong kind fails at once, but that failure cannot carry a description or overriding message set on the
assertion `asInstanceOf` was called on: AssertJ applies that state only after the factory returns. For a described
failure, navigate from the path instead:

```java
assertThatPath(path).as("case 42").extractingMethodNode(0);   // fails as "[case 42] ..."
```

A node factory accepts a `null` node, as AssertJ's own factories do.
