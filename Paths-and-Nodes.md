# Paths and Nodes

## Paths

`assertThatPath(Path)` returns an `AbstractPathAssert<?>`; from a violation, `extractingPropertyPath()` gets the same.
A path is an iterable of nodes, so the assertion implements AssertJ's `EnumerableAssert`:

| | |
|---|---|
| size | `isEmpty()`, `isNotEmpty()`, `isNullOrEmpty()`, `hasSize(int)`, `hasSizeGreaterThan(int)`, `hasSizeBetween(int, int)`, `hasSameSizeAs(..)`, ... |
| all nodes | `nodes()` — an AssertJ `ListAssert<Path.Node>`, for everything else (`extracting`, `containsExactly`, comparators) |
| one node | `extractingNode(int)` and `extracting<Kind>Node(int)`, below |
| one node, in a chain | `hasNodeSatisfying(int, Consumer)` and `has<Kind>NodeSatisfying(int, Consumer)` |

`usingElementComparator(..)` and `usingDefaultElementComparator()` throw `UnsupportedOperationException`; configure
comparators on `nodes()` instead.

```java
// validator.validate(registration) where registration.user.name is blank
assertThatPath(violation.getPropertyPath())
        .hasSize(2)
        .hasPropertyNodeSatisfying(0, n -> n.hasName("user"))
        .hasPropertyNodeSatisfying(1, n -> n.hasName("name"));

assertThatPath(violation.getPropertyPath())
        .nodes()
        .extracting(Path.Node::getName)
        .containsExactly("user", "name");
```

### Navigating to a node

For each [`ElementKind`](https://jakarta.ee/specifications/bean-validation/3.1/apidocs/jakarta.validation/jakarta/validation/elementkind)
there is a typed pair:

| Kind | Navigate | In a chain |
|---|---|---|
| any | `extractingNode(int)` | `hasNodeSatisfying(int, Consumer)` |
| `BEAN` | `extractingBeanNode(int)` | `hasBeanNodeSatisfying(int, Consumer)` |
| `PROPERTY` | `extractingPropertyNode(int)` | `hasPropertyNodeSatisfying(int, Consumer)` |
| `METHOD` | `extractingMethodNode(int)` | `hasMethodNodeSatisfying(int, Consumer)` |
| `CONSTRUCTOR` | `extractingConstructorNode(int)` | `hasConstructorNodeSatisfying(int, Consumer)` |
| `PARAMETER` | `extractingParameterNode(int)` | `hasParameterNodeSatisfying(int, Consumer)` |
| `CROSS_PARAMETER` | `extractingCrossParameterNode(int)` | `hasCrossParameterNodeSatisfying(int, Consumer)` |
| `RETURN_VALUE` | `extractingReturnValueNode(int)` | `hasReturnValueNodeSatisfying(int, Consumer)` |
| `CONTAINER_ELEMENT` | `extractingContainerElementNode(int)` | `hasContainerElementNodeSatisfying(int, Consumer)` |

* A negative index is an `IllegalArgumentException`.
* No node at the index, or a node of another kind, is an **assertion failure** through the path assertion, carrying
  its description and message. The kind is checked with `getKind()`, not `instanceof`: Hibernate Validator's node
  class implements every `Path.Node` subtype at once.
* The consumer of `has...NodeSatisfying` receives an *assertion* on the node, not the node.
* Each `extracting...Node` also has an overload taking an `AssertFactory`, for your own node assertion type.

## Nodes

`assertThatNode(Path.Node)` returns an `AbstractNodeAssert<?, Path.Node>`; each kind has its own entry point too
(`assertThatPropertyNode(Path.PropertyNode)`, ...). Every node assertion has, for each attribute, a check, a
`...Satisfying(Consumer)` form and an `extracting...` form:

| Attribute | Checks |
|---|---|
| `name` | `hasName(String)`, `doesNotHaveName()` |
| `kind` | `hasKind(ElementKind)` |
| `index` | `hasIndex(Integer)`, `doesNotHaveIndex()` |
| `key` | `hasKey(Object)`, `doesNotHaveKey()` |
| `inIterable` | `isInIterable()`, `isNotInIterable()` |

The typed node assertions add what their kind carries:

| Node assertion | Adds |
|---|---|
| `AbstractBeanNodeAssert`, `AbstractPropertyNodeAssert`, `AbstractContainerElementNodeAssert` | `hasContainerClass(Class)`, `doesNotHaveContainerClass()`, `hasTypeArgumentIndex(Integer)`, `doesNotHaveTypeArgumentIndex()` (from `HasContainerClass`, `HasTypeArgumentIndex`) |
| `AbstractMethodNodeAssert`, `AbstractConstructorNodeAssert` | `hasParameterTypes(Class...)`, `extractingParameterTypes()` (from `HasParameterTypes`) |
| `AbstractParameterNodeAssert` | `hasParameterIndex(Integer)`, `doesNotHaveParameterIndex()` (from `HasParameterIndex`) |
| `AbstractCrossParameterNodeAssert`, `AbstractReturnValueNodeAssert` | nothing beyond the common attributes |

### Containers

```java
class Team {
    List<@NotBlank String> members;
}
// members[1] is blank
assertThatPath(violation.getPropertyPath())
        .hasPropertyNodeSatisfying(0, n -> n.hasName("members"))
        .hasContainerElementNodeSatisfying(1, n -> n
                .hasName("<list element>")
                .isInIterable()
                .hasIndex(1)
                .hasContainerClass(List.class)
                .hasTypeArgumentIndex(0));
```

Node names such as `<list element>` and the exact split between nodes are the provider's; the above is Hibernate
Validator's.

### Executables

```java
// validateParameters(greeter, greet, new Object[]{"", 1})
assertThatPath(violation.getPropertyPath())
        .hasMethodNodeSatisfying(0, n -> n.hasName("greet").hasParameterTypes(String.class, int.class))
        .hasParameterNodeSatisfying(1, n -> n.hasName("arg0").hasParameterIndex(0));
```
