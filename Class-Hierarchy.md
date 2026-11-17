# Class Hierarchy

Following AssertJ, each assertion is a pair: an `Abstract...Assert<SELF, ...>` holding the methods, generic in its
self type so that subclasses chain with their own type, and a plain, non-final `...Assert` that closes it. The entry
points return the abstract type; the concrete class is what `SoftAssertions.proxy(..)` needs and what you extend.

## Running validation

```text
AbstractAssert (AssertJ)
└── AbstractValidationAssert         targetingGroups, usingValidator, usingValidatorFactory
    ├── AbstractPropertyAssert       isValidFor, isNotValidFor                        → PropertyAssert
    │   └── AbstractBeanAssert       isValid, hasValidProperty, extractingViolations,
    │                                hasValidParameters, hasValidReturnValue          → BeanAssert
    └── AbstractConstructorAssert    hasValidParameters, hasValidReturnValue          → ConstructorAssert
```

## Inspecting results

```text
AbstractIterableAssert (AssertJ)
└── AbstractIterableOfConstraintViolationsAssert                                → IterableOfConstraintViolationsAssert
AbstractThrowableAssert (AssertJ)
└── AbstractConstraintViolationExceptionAssert                                  → ConstraintViolationExceptionAssert
AbstractAssert (AssertJ)
├── AbstractConstraintViolationAssert                                           → ConstraintViolationAssert
├── AbstractConstraintDescriptorAssert                                          → ConstraintDescriptorAssert
├── AbstractPathAssert              (also EnumerableAssert)                     → PathAssert
└── AbstractNodeAssert<SELF, N extends Path.Node>                               → NodeAssert
    ├── AbstractBeanNodeAssert              HasContainerClass, HasTypeArgumentIndex  → BeanNodeAssert
    ├── AbstractPropertyNodeAssert          HasContainerClass, HasTypeArgumentIndex  → PropertyNodeAssert
    ├── AbstractContainerElementNodeAssert  HasContainerClass, HasTypeArgumentIndex  → ContainerElementNodeAssert
    ├── AbstractMethodNodeAssert            HasParameterTypes                        → MethodNodeAssert
    ├── AbstractConstructorNodeAssert       HasParameterTypes                        → ConstructorNodeAssert
    ├── AbstractParameterNodeAssert         HasParameterIndex                        → ParameterNodeAssert
    ├── AbstractCrossParameterNodeAssert                                             → CrossParameterNodeAssert
    └── AbstractReturnValueNodeAssert                                                → ReturnValueNodeAssert
```

`HasContainerClass`, `HasTypeArgumentIndex`, `HasParameterTypes` and `HasParameterIndex` are public interfaces with
default methods, one per node attribute that only some kinds carry.

## Metadata

```text
AbstractAssert (AssertJ)
├── AbstractElementDescriptorAssert
│   ├── AbstractBeanDescriptorAssert                                   → BeanDescriptorAssert
│   ├── AbstractCrossParameterDescriptorAssert                         → CrossParameterDescriptorAssert
│   ├── AbstractExecutableDescriptorAssert
│   │   ├── AbstractMethodDescriptorAssert                             → MethodDescriptorAssert
│   │   └── AbstractConstructorDescriptorAssert                        → ConstructorDescriptorAssert
│   └── AbstractCascadableContainerDescriptorAssert
│       ├── AbstractPropertyDescriptorAssert                           → PropertyDescriptorAssert
│       ├── AbstractParameterDescriptorAssert                          → ParameterDescriptorAssert
│       ├── AbstractReturnValueDescriptorAssert                        → ReturnValueDescriptorAssert
│       └── AbstractContainerElementTypeDescriptorAssert               → ContainerElementTypeDescriptorAssert
└── AbstractGroupConversionDescriptorAssert                            → GroupConversionDescriptorAssert
```

## Entry points

| Type | Style |
|---|---|
| `ValidationAssertions` | `assertThat...(..)` static methods |
| `ValidationBDDAssertions` | `then...(..)` static methods, the same set |
| `WithValidationAssertions` | `assertThat...(..)` default methods, for a test class to implement |
| `ValidationInstanceOfAssertFactories` | `InstanceOfAssertFactory` constants and methods; see [[InstanceOf Factories]] |

## Extending

To add domain checks, extend the abstract class and close it with your own concrete one, as AssertJ's custom
assertions do:

```java
class UserAssert extends AbstractBeanAssert<UserAssert, User> {

    UserAssert(User actual) { super(actual, UserAssert.class); }

    UserAssert isSenior() {
        return targetingGroups(Senior.class).isValid();
    }
}
```
