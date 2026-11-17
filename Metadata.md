# Metadata

Assertions over the [metadata API](https://jakarta.ee/specifications/bean-validation/3.1/apidocs/jakarta.validation/jakarta/validation/metadata/package-summary),
i.e. what `validator.getConstraintsForClass(Class)` describes. They check **declarations**, not values: useful for
testing that a model, an XML mapping or a programmatic configuration declares what it should.

```java
BeanDescriptor descriptor = validator.getConstraintsForClass(User.class);

assertThatBeanDescriptor(descriptor)
        .isBeanConstrained()
        .hasConstraintsForProperty("name")
        .extractingConstraintsForProperty("age")
        .hasConstraints()
        .isNotCascaded()
        .extractingConstraintDescriptors()
        .hasSize(4);
```

Each descriptor has its own entry point (`assertThatBeanDescriptor`, `assertThatPropertyDescriptor`,
`assertThatMethodDescriptor`, `assertThatConstructorDescriptor`, `assertThatParameterDescriptor`,
`assertThatReturnValueDescriptor`, `assertThatCrossParameterDescriptor`,
`assertThatContainerElementTypeDescriptor`, `assertThatGroupConversionDescriptor`,
`assertThatConstraintDescriptor`) and most are reachable by navigation from the bean descriptor.

## Every element descriptor

`AbstractElementDescriptorAssert` — the base of the bean, property, executable, parameter, return value, cross
parameter and container element type assertions:

| | |
|---|---|
| `hasConstraints()`, `doesNotHaveConstraints()`, `extractingHasConstraints()` | `hasConstraints()` |
| `hasElementClass(Class)`, `extractingElementClass()` | `getElementClass()` |
| `extractingConstraintDescriptors()` | `getConstraintDescriptors()` |
| `extractingConstraintDescriptors(UnaryOperator<ConstraintFinder>)` | `findConstraints()`, configured, e.g. `f -> f.unorderedAndMatchingGroups(Senior.class)` |

## Bean descriptors

| | |
|---|---|
| `isBeanConstrained()`, `isNotBeanConstrained()`, `extractingBeanConstrained()` | `isBeanConstrained()` |
| `hasConstraintsForProperty(String)` | the property is constrained or cascaded |
| `extractingConstraintsForProperty(String)` | → property descriptor assertion |
| `extractingConstrainedProperties()` | `getConstrainedProperties()` |
| `extractingConstraintsForMethod(String, Class...)` | → method descriptor assertion |
| `extractingConstrainedMethods(MethodType, MethodType...)` | `getConstrainedMethods(..)` |
| `extractingConstraintsForConstructor(Class...)` | → constructor descriptor assertion |
| `extractingConstrainedConstructors()` | `getConstrainedConstructors()` |

As in the metadata API, `getConstraintsFor...` returns `null` for an element with nothing to describe, so the
navigated assertion's `actual` is `null` then. Chain `isNotNull()` (or use `hasConstraintsForProperty`) before
asserting on it.

## Properties, parameters and return values

These three are cascadable containers (`AbstractCascadableContainerDescriptorAssert`):

| | |
|---|---|
| `isCascaded()`, `isNotCascaded()`, `extractingCascaded()` | `@Valid` |
| `extractingGroupConversions()`, `doesNotHaveAnyGroupConversion()` | `@ConvertGroup` |
| `extractingConstrainedContainerElementTypes()`, `doesNotHaveAnyConstrainedContainerElementType()` | e.g. `List<@NotBlank String>` |

plus, per type:

* property: `hasPropertyName(String)`, `extractingPropertyName()`;
* parameter: `hasIndex(int)`, `extractingIndex()`, `hasName(String)`, `extractingName()`;
* return value: nothing more.

## Methods and constructors

`AbstractExecutableDescriptorAssert`, for both:

| | |
|---|---|
| `hasName(String)`, `extractingName()` | the method name; a constructor's is its class's simple name |
| `extractingParameterDescriptors()`, `extractingParameterDescriptor(int)` | → parameter descriptor assertions |
| `hasConstrainedParameters()`, `doesNotHaveConstrainedParameters()` | `hasConstrainedParameters()` |
| `extractingCrossParameterDescriptor()` | → cross-parameter descriptor assertion |
| `extractingReturnValueDescriptor()` | → return value descriptor assertion |
| `hasConstrainedReturnValue()`, `doesNotHaveConstrainedReturnValue()` | `hasConstrainedReturnValue()` |

```java
assertThatBeanDescriptor(validator.getConstraintsForClass(Greeter.class))
        .extractingConstraintsForMethod("greet", String.class, int.class)
        .hasConstrainedParameters()
        .hasConstrainedReturnValue()
        .extractingParameterDescriptor(0)
        .hasIndex(0)
        .hasConstraints();
```

## Container element types and group conversions

* `AbstractContainerElementTypeDescriptorAssert`: `hasContainerClass(Class)`, `hasTypeArgumentIndex(Integer)` and
  their `extracting...` forms, plus the cascadable-container methods above.
* `AbstractGroupConversionDescriptorAssert`: `convertsGroup(Class from, Class to)`, `extractingFrom()`,
  `extractingTo()`.

## Constraint descriptors

`assertThatConstraintDescriptor(ConstraintDescriptor<T>)` returns an `AbstractConstraintDescriptorAssert<?, ?, T>`;
from a violation, `extractingConstraintDescriptor()`.

| | |
|---|---|
| `extractingAnnotation()` | the constraint annotation |
| `hasAttribute(String, Object)`, `extractingAttributes()` | `getAttributes()`, e.g. `hasAttribute("value", 127L)` |
| `hasMessageTemplate(String)`, `extractingMessageTemplate()` | `getMessageTemplate()` |
| `extractingGroups()` | `getGroups()` |
| `hasPayload(Class)`, `doesNotHaveAnyPayload()`, `extractingPayload()` | `getPayload()` |
| `hostsConstraintTarget(ConstraintTarget)`, `doesNotHostAnyConstraintTarget()`, `hasValidationAppliesTo(ConstraintTarget)` | `getValidationAppliesTo()` |
| `hasConstraintValidatorClass(..)`, `extractingConstraintValidatorClasses()` | `getConstraintValidatorClasses()` |
| `extractingComposingConstraints()`, `doesNotHaveComposingConstraints()` | `getComposingConstraints()` |
| `isReportedAsSingleViolation()`, `isNotReportedAsSingleViolation()`, `extractingReportAsSingleViolation()` | `@ReportAsSingleViolation` |
| `hasValueUnwrapping(ValidateUnwrappedValue)`, `extractingValueUnwrapping()` | `getValueUnwrapping()` |
| `isEqualToWhenUnwrappedAs(Class, Object)`, `extractingAsUnwrapped(Class, AssertFactory)` | `unwrap(Class)` |

```java
assertThatConstraintViolation(violation)
        .extractingConstraintDescriptor()
        .hasMessageTemplate("{jakarta.validation.constraints.Max.message}")
        .hasAttribute("value", 127L)
        .doesNotHaveComposingConstraints();
```
