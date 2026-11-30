# Chimney 2.1.2 transformer flags reference

Flags change what derivation may use. Every `enableX` has a `disableX` counterpart (to switch off a flag enabled in
an implicit config). They work on `into[...]`, `intoPartial[...]`, `Transformer.define`, `PartialTransformer.define`
and `TransformerConfiguration.default`.

```scala
source.into[Target].enableDefaultValues.transform
Transformer.define[Source, Target].enableBeanGetters.buildTransformer

// whole scope, including automatic derivation (Scala 2):
implicit val cfg = TransformerConfiguration.default.enableBeanGetters.enableBeanSetters
// Scala 3 (a plain `given` without a type does not compile):
transparent inline given TransformerConfiguration[?] =
  TransformerConfiguration.default.enableBeanGetters.enableBeanSetters
```

Project-wide defaults via scalac options and more about configs: `chimney-flags-and-derivation`.

## Reading source values

| Flag (default off unless noted) | Effect |
|---|---|
| `enableMethodAccessors` | read nullary `def`s without type parameters that are not Bean getters (`def a`, `def b()`) - may run side effects |
| `enableInheritedAccessors` | read `val`s inherited from supertypes (combine with method/Bean flags for inherited `def`s/getters) |
| `enableBeanGetters` | read `getX()` (and `isX()` returning `Boolean`) as `x` |
| `enableTypeConstraintEvidence` | use implicit `A =:= B` / `A <:< B` in scope as a conversion |
| `enableImplicitConversions` | use implicit conversions `A => B` in scope |

## Writing target values

| Flag (default off) | Effect |
|---|---|
| `enableBeanSetters` | after calling the constructor, call unary `setX(x)` methods returning `Unit` **and assign public `var`s** (also Scala.js `js.Object` `var`s). Without it a target with setters fails to derive |
| `enableIgnoreUnmatchedBeanSetters` | setters with no matching source value or override are skipped (setter counterpart of default values) |
| `enableNonUnitBeanSetters` | also treat non-`Unit` `setX` (fluent builders returning `this`) as setters; otherwise they are silently ignored |

## Filling missing constructor arguments

Priority for each target parameter: explicit override -> matching source field (a failed conversion fails the
derivation, it does not fall back) -> fallback sources (`withFallback`) -> default value (if enabled) -> `None` (if
enabled). `Unit`, literal singleton types, `case object`s and parameterless Scala 3 `case`s are always filled
(`None.type` is excluded).

| Flag (default off) | Effect |
|---|---|
| `enableDefaultValues` | use constructor default values |
| `enableDefaultValueOfType[T]` | use default values only for parameters of type `T` (error hints before 2.1.2 called it `enableDefaultValueForType` - wrong name) |
| `enableOptionDefaultsToNone` | missing `Option` parameters become `None` (a default value, when enabled, wins) |

## Wrappers, `Option`, conflicts

| Flag | Default | Effect |
|---|---|---|
| `enableNonAnyValWrappers` | off | treat any class with a single public `val` constructor param as a wrapper (wrap/unwrap like `AnyVal`) - useful for ScalaPB. Types registered via integrations do not need it |
| `enablePartialUnwrapsOption` / `disablePartialUnwrapsOption` | **on** | partial transformers unwrap `Option[A]` into `A` (failing on `None`) |
| `enableImplicitConflictResolution(PreferTotalTransformer)` / `(PreferPartialTransformer)` | off (= compile error on conflict) | which implicit to use when both `Transformer` and `PartialTransformer` exist for a pair (partial derivation) |

## Merging (`withFallback`)

| Flag | Values |
|---|---|
| `enableOptionFallbackMerge(S)` | `SourceOrElseFallback`, `FallbackOrElseSource` |
| `enableEitherFallbackMerge(S)` | `SourceOrElseFallback`, `FallbackOrElseSource` |
| `enableCollectionFallbackMerge(S)` | `SourceAppendFallback`, `FallbackAppendSource` |

Default for all three: take only the source value. See [merging.md](merging.md).

## Name matching

| Flag | Default comparison |
|---|---|
| `enableCustomFieldNameComparison(c)` | `TransformedNamesComparison.BeanAware` (`x` matches `x`, `getX`, `isX`, `setX`; whether getters/setters are used is still controlled by the Bean flags) |
| `enableCustomSubtypeNameComparison(c)` | `TransformedNamesComparison.StrictEquality` |

Built-in comparisons (`io.scalaland.chimney.dsl.TransformedNamesComparison`, imported with `dsl._`):

- `StrictEquality` - identical strings;
- `BeanAware` - identical, or identical after dropping `is`/`get`/`set` and lower-casing the first letter;
- `CaseInsensitiveEquality` - `equalsIgnoreCase`;
- `CamelSnakeCaseEquality` - identical after converting `snake_case` to `camelCase`;
- `IgnorePrefix(prefix)` - an abstract class: `case object FooNames extends TransformedNamesComparison.IgnorePrefix("Foo")`
  makes source `FooBar` match target `Bar` (protobuf enums repeating the enum name).

```scala
foo.into[Bar].enableCustomFieldNameComparison(TransformedNamesComparison.CaseInsensitiveEquality).transform
(e: Proto).into[Domain].enableCustomSubtypeNameComparison(FooNames).transform
```

A predicate can make matching ambiguous (e.g. source has both `val name` and `def getName` with Bean getters on, or
target parameters `names` and `setNames`); resolve with explicit `withField*` overrides or `StrictEquality`. The field
comparison is also used to match overrides to parameters.

### Custom predicate

```scala
package your.organization
import io.scalaland.chimney.dsl._

case object PermissiveNamesComparison extends TransformedNamesComparison {
  private def normalize(name: String): String = {
    val n = if (name.startsWith("is")) name.drop(2)
            else if (name.startsWith("get") || name.startsWith("set")) name.drop(3)
            else name
    n.replaceAll("[-_]", "")
  }
  def namesMatch(fromName: String, toName: String): Boolean =
    normalize(fromName).equalsIgnoreCase(normalize(toName))
}
```

Requirements (the macro instantiates it from the classpath): it is an `object`; top-level or nested only in other
`object`s (not in a class/trait/method); compiled in a module **before** the module using it. REPL use may fail.

## Policies (strict mapping)

| Flag | Fails when | Escape hatch |
|---|---|---|
| `enableUnusedFieldPolicyCheck(FailOnIgnoredSourceVal)` | a source field is not used | `.withFieldUnused(_.field)` |
| `enableUnmatchedSubtypePolicyCheck(FailOnUnmatchedTargetSubtype)` | a target subtype is never produced | `.withSealedSubtypeUnmatched(_.matching[T])` / `.withEnumCaseUnmatched(...)` |

(The cheatsheet before 2.1.2 called the second one `enableUnmatchedSubtypePolicy` - the real name ends with `Check`.)

## Debugging

`enableMacrosLogging` / `disableMacrosLogging` - print the derivation log and generated code; global only (cannot
be scoped to a field). See `chimney-troubleshooting`.

## Scoping flags

`.withTargetFlag(_.path).<flag>` / `.withSourceFlag(_.path).<flag>` apply a flag to one path only:

```scala
User(1, "Adam", None).into[User2ID].withTargetFlag(_.extraID).enableDefaultValues.transform
Option(foo).into[Option[Bar]].withTargetFlag(_.matchingSome.e).enableOptionDefaultsToNone.transform
```

- flags controlling how a constructor argument/setter gets its value (accessors, getters, setters, defaults,
  `None`, field name comparison) are **target** flags;
- flags controlling how a source subtype is matched (subtype name comparison, unmatched-subtype policy) are
  **source** flags;
- a name comparison set on a path applies to everything under that path;
- `enableMacrosLogging` is global only.
