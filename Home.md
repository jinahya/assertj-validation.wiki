# assertj-validation

An [AssertJ](https://assertj.github.io/doc/) extension for [Jakarta Validation](https://beanvalidation.org/): fluent
assertions that **run** validation (beans, property values, methods, constructors) and assertions that **inspect** what
validation produced (violations, paths, nodes, metadata descriptors, the exception).

```java
import static com.github.jinahya.assertj.validation.ValidationAssertions.*;

assertThatBean(user).isValid();
assertThatProperty("").isNotValidFor(User.class, "name");
assertThatConstraintViolationException(thrown).hasViolationOn("name");
```

| | |
|---|---|
| Coordinates | `io.github.jinahya:assertj-validation` |
| Module | `com.github.jinahya.assertj.validation` |
| Java | 17+ at runtime |
| Jakarta Validation | 3.0, 3.1 (provided) |
| AssertJ | 3.27.7+; 4.0.0-M1 tested (provided) |

This wiki describes the `develop` branch, **0.7.0**. Upgrading from 0.6? See [[Migrating from 0.6]].

## Pages

**Start**
* [[Getting Started]] — dependencies, the three entry-point styles, a first test

**Running validation**
* [[Validating Beans]] — `assertThatBean`: whole beans, single properties, groups, the violations
* [[Validating Values]] — `assertThatProperty`: a value against a property, without a bean
* [[Executable Validation]] — method parameters and return values, constructors
* [[Validator Lifecycle]] — which validator runs, and who closes it

**Inspecting results**
* [[Inspecting Violations]] — sets of violations, a single violation, `ConstraintViolationException`
* [[Paths and Nodes]] — property paths and the eight node kinds
* [[Metadata]] — bean, property, executable, parameter and other descriptors
* [[InstanceOf Factories]] — `asInstanceOf(...)` for every produced type

**Using it**
* [[Failure Messages]] — what a failure says, and how `as(..)` / `withFailMessage(..)` apply
* [[Soft Assertions]] — `SoftAssertions.proxy(..)` and `check(..)`
* [[Module Path]] — running on JPMS

**Reference**
* [[Class Hierarchy]] — the abstract/concrete pairs and what extends what
* [[Build and Profiles]] — building this project, Jakarta EE generations, AssertJ 4
* [[Known Limitations]]
* [[Migrating from 0.6]]
