# Build and Profiles

For building **this** project. Consumers need none of it; see [[Getting Started]].

## Requirements

* **JDK 25** to build: the main classes compile with `--release 17`, the tests with `--release 25`. A different
  default JDK fails at `testCompile` with `release version 25 not supported`; point `JAVA_HOME` at a 25.
* Maven through the wrapper, `./mvnw`.

```shell
./mvnw verify                 # Jakarta EE 11, AssertJ 3.27.7
./mvnw -P jakartaee-10 verify # Jakarta EE 10
./mvnw site                   # target/site, with the Javadoc under Project Reports
```

## Jakarta EE generations

One generation at a time, chosen by a profile. Each pins the platform BOM — which pins `jakarta.validation-api` —
and the Hibernate Validator and Expressly lines aligned with it, plus the `jinahya-validation-*-NN` test utilities of
that generation.

| Profile | `jakarta.validation-api` | Hibernate Validator | Expressly |
|---|---|---|---|
| `jakartaee-11` (default) | 3.1.1 | 9.1.x | 6.0.x |
| `jakartaee-10` | 3.0.2 | 8.0.x | 5.0.x |

One source tree serves both: 3.1 adds nothing this library uses. Naming any profile on the command line turns off
`jakartaee-11`'s `activeByDefault`, so combine a generation explicitly with other profiles.

## AssertJ 4

The main classes compile against AssertJ 3.27.7, which every consumer can run. AssertJ 4 is the target: the
`assertj-4` profile runs the whole build on 4.0.0-M1. 4.0.0-M1 is binary incompatible with 3.x, but not in the
members this library calls, so the jar built on 3.x runs on either.

```shell
./mvnw -P jakartaee-11,assertj-4 verify
```

The default moves to 4.x once 4.0.0 is released ([#20](https://github.com/jinahya/assertj-validation/issues/20)).

## Dependencies of the build

| | Scope | Why |
|---|---|---|
| `jakarta.validation-api` | provided | the API extended; the consumer has its own |
| `assertj-core` | provided | the API extended; the consumer has its own |
| Hibernate Validator, Expressly | test | the provider the tests validate through; nothing in `src/main` names an implementation |
| `jinahya-validation-utils-NN`, `jinahya-validation-test-utils-NN` | test | validator helpers for the tests, pinned directly by `version.io.github.jinahya.jinahya-validation` |
| JUnit 5, Mockito, Lombok, Logback | test | test tooling; Lombok is on the test annotation-processor path only |

JUnit stays on 5.x until `mockito-junit-jupiter` declares JUnit 6.

## Updating versions

`versions-maven-plugin` ignores pre-releases, and each `jakartaee-NN` profile pins its three generation properties to a
major range, so `versions:update-properties` offers patch releases inside the generation and never moves it:

```shell
./mvnw versions:display-property-updates
./mvnw -P jakartaee-10 versions:display-property-updates
```

Moving a generation is a deliberate edit of the profile.

## CI

[`.github/workflows/maven.yml`](https://github.com/jinahya/assertj-validation/blob/develop/.github/workflows/maven.yml),
on every push and pull request to `develop`:

* `./mvnw verify` on JDK 25 for `jakartaee-11`, `jakartaee-10`, and each with `assertj-4`; the Javadoc is checked
  with warnings as errors on `jakartaee-11`;
* a consumer compiled and run on **Java 17** against the packaged jar, on the class path
  ([`.ci/java17`](https://github.com/jinahya/assertj-validation/tree/develop/.ci/java17)) and on the module path
  ([`.ci/jpms`](https://github.com/jinahya/assertj-validation/tree/develop/.ci/jpms)), for AssertJ 3.27.7 and
  4.0.0-M1 against Jakarta Validation 3.0 and 3.1.
