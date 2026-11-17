# Known Limitations

What a user is likely to run into in 0.7.0. The
[issue tracker](https://github.com/jinahya/assertj-validation/issues) is the backlog.

## Open issues

* **No consumer on the negative methods** — [#12](https://github.com/jinahya/assertj-validation/issues/12).
  `isNotValidFor`, `doesNotHaveValidProperty`, `doesNotHaveValidParameters` and `doesNotHaveValidReturnValue` take no
  consumer, so they cannot show *which* constraint failed. Use `isNotValid(Consumer)`, `extractingViolations()`, or
  call the validator and use [[Inspecting Violations]].
* **No path or template shortcuts on violation sets** — [#13](https://github.com/jinahya/assertj-validation/issues/13).
  Use `filteredOn` / `extracting`. `hasViolationOn(String)` exists on the exception assertion only.
* **No bean `Condition` for collections** — [#17](https://github.com/jinahya/assertj-validation/issues/17).
  Use `allSatisfy(u -> assertThatBean(u).isValid())`.
* **AssertJ 4 is a milestone profile** — [#20](https://github.com/jinahya/assertj-validation/issues/20), and its
  contract changes are being audited in [#24](https://github.com/jinahya/assertj-validation/issues/24). See
  [[Build and Profiles]].

## By design, or by the specification

* **`@Valid` is not followed** by `hasValidProperty`, `doesNotHaveValidProperty`, `isValidFor` or `isNotValidFor`:
  `validateProperty` and `validateValue` do not cascade.
* **A factory per call by default.** Without `usingValidator` / `usingValidatorFactory`, each validating call builds
  and closes a `ValidatorFactory`. See [[Validator Lifecycle]].
* **Provider exceptions are not assertion failures.** An unknown property name, or a `null` created object for the
  constructor `hasValidReturnValue`, is the provider's `IllegalArgumentException`.
* **`extractingConstraintsFor...` may hold `null`.** The metadata API returns `null` for an element with nothing to
  describe; chain `isNotNull()` or use `hasConstraintsForProperty`. See [[Metadata]].
* **No element comparator on a path.** `AbstractPathAssert.usingElementComparator(..)` and
  `usingDefaultElementComparator()` throw `UnsupportedOperationException`; use `nodes()`.
* **Navigation leaves a soft proxy** on AssertJ 3.x and 4.0.0-M1; wrap such chains in `check(..)`. See
  [[Soft Assertions]].
* **Soft-assertion proxies on the module path** need `--add-reads` and `--add-exports`. See [[Module Path]].
* **Provider-specific detail.** The tests run on Hibernate Validator alone, so what the specification leaves open —
  node names such as `<list element>`, parameter names (`arg0`), `Path` and `Node` `toString()` — is observed on it
  only.
