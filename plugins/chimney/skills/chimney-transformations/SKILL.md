---
name: chimney-transformations
description: >-
  Chimney total Transformer derivation (import io.scalaland.chimney.dsl._) - transformInto, into[To].transform,
  Transformer.derive, Transformer.define...buildTransformer - and supported shapes: case classes, POJOs and Java Beans
  (enableBeanGetters, enableBeanSetters), enableDefaultValues, enableOptionDefaultsToNone, tuples, AnyVal and wrappers
  (enableNonAnyValWrappers), sealed traits, Scala 3 enums, Java enums, Option, Either, collections, Maps, generics,
  singletons. Overrides withFieldConst, withFieldComputed, withFieldComputedFrom, withFieldRenamed, withFieldUnused,
  selectors matching / matchingSome / everyItem, forAll, withSealedSubtypeHandled, withSealedSubtypeRenamed,
  withEnumCaseHandled, withConstructor, withFallback (merging sources), TransformedNamesComparison, custom implicit
  Transformers, recursive types. Use when mapping DTOs to domain models or on "Chimney can't derive transformation
  from", "no accessor named", "can't transform coproduct instance".
license: Apache-2.0
metadata:
  library: chimney
  library-version: "2.1.2"
---

# Chimney total transformations

Chimney generates code converting a value of a **source** type (`From`) into a **target** type (`To`). A total
`Transformer[From, To]` handles every input value (`To` is returned directly). This skill covers derivation of total
transformers, every shape Chimney supports out of the box and how to customize it. Fallible conversions
(`partial.Result`, `Option` unwrapping, smart constructors, `withField*Partial`) live in
`chimney-partial-transformations`.

**Version:** written for Chimney 2.1.2. Check the version in the user's build (`build.sbt` / `build.mill` /
`project.scala` `//> using dep`); if it differs, prefer the docs for that version:
https://chimney.readthedocs.io/en/2.1.2/supported-transformations/ (replace `2.1.2` with the version used).

Related skills: setup in `chimney-getting-started`; flags in implicit config, automatic vs semiautomatic derivation,
derivation policy in `chimney-flags-and-derivation`; Java collections / cats / protobuf in `chimney-integrations`;
own optional/collection/smart-constructor types in `chimney-custom-integration`; compile errors and macro logging in
`chimney-troubleshooting`; `Patcher` in `chimney-patching`; recipes in `chimney-cookbook`.

Supporting files (load when needed):

- [overrides.md](overrides.md) - every `withField*` / `withSealedSubtype*` / `withConstructor*` / `forAll` override,
  path selectors and their rules.
- [flags.md](flags.md) - every flag with its default, scoping (`withSourceFlag`/`withTargetFlag`, implicit config),
  name-matching predicates (`TransformedNamesComparison`, custom predicates).
- [shapes.md](shapes.md) - detailed rules per shape: classes/POJOs/Beans, constructor fallbacks, tuples, `AnyVal`,
  wrappers, `sealed`/`enum`/Java `enum`, `Option`, `Either`, collections, generics, singletons, custom constructors.
- [merging.md](merging.md) - merging several sources with `withFallback`/`withFallbackFrom` and merge strategies.

## Entry points

```scala
import io.scalaland.chimney.dsl._            // all extension methods (recommended)
import io.scalaland.chimney.Transformer      // for .derive / .define

source.transformInto[Target]                 // use an implicit Transformer, or derive one
source.into[Target].transform                // same, but inlined code (no Transformer allocated)
source.into[Target].withFieldConst(_.x, 1).transform   // customized, inlined

implicit val t: Transformer[Source, Target] = Transformer.derive[Source, Target]          // reusable instance
implicit val t2: Transformer[Source, Target] =
  Transformer.define[Source, Target].withFieldConst(_.x, 1).buildTransformer              // reusable, customized
t.transform(source)
```

- `Transformer.derive` is also the implicit/`given` in `Transformer`'s companion, so automatic derivation works
  without any extra import (Chimney 2.x has no `io.scalaland.chimney.auto._`).
- Selective imports: `io.scalaland.chimney.syntax._` (only `transformInto`/`transformIntoPartial`/`patchUsing`,
  using type classes) and `io.scalaland.chimney.inlined._` (only `into`/`intoPartial`/`using`).
- `source.into[Target]...` / `Transformer.define[...]...` can be turned into the partial builder with `.partial`
  (`Transformer.definePartial[From, To]` also exists).

## How Chimney decides (order of rules)

For the top-level pair and recursively for every nested pair (field, subtype, element, ...):

1. **Implicit** `Transformer[A, B]` in scope - used first, so you can override any built-in rule. Skipped for the
   top-level pair when you pass any override (`withField*`, `withSealedSubtype*`, `withConstructor*`, `withFallback*`)
   or an explicit flag in `.into[...]`, and always skipped at the top level of `.derive`/`.define` (that is what makes
   recursive instances safe).
2. **Upcasting** - if `A <: B` the value is reused as is (also skipped when overrides are present).
3. Built-in rules: singletons, `Option`, `Either`, collections/`Array`s/maps, `AnyVal`, `sealed`/`enum`, classes,
   tuples, ... (see [shapes.md](shapes.md)).

If no rule matches, compilation fails with `Chimney can't derive transformation from X to Y` and a list of failing
fields/subtypes - add an override, a flag or an implicit for the reported pair.

## Supported shapes at a glance

| Source -> Target | Out of the box | Opt-in / customize |
|---|---|---|
| any `A` -> supertype of `A` | upcast (identity) | `=:=`/`<:<` evidence: `enableTypeConstraintEvidence` |
| class with `val`s -> class with public constructor | match constructor params (and setters) by **name** | `enableMethodAccessors`, `enableInheritedAccessors`, `enableBeanGetters`, `enableBeanSetters`, overrides |
| missing target field | compile error | `withFieldConst`/`Computed`/`Renamed`, `enableDefaultValues`, `enableDefaultValueOfType[T]`, `enableOptionDefaultsToNone`, `withFallback` |
| target param of type `Unit`, literal type, `case object` / parameterless Scala 3 `case` | filled automatically | - |
| tuple <-> class/tuple | match by **position** | same overrides with `_._1` etc. |
| `AnyVal` <-> its inner value / other `AnyVal` | unwrap / wrap / rewrap | - |
| single-`val` non-`AnyVal` wrapper <-> inner value | - | `enableNonAnyValWrappers` |
| `sealed` / Scala 3 `enum` / Java `enum` -> same kinds | subtypes matched by **name**, non-flat (protobuf `oneof`-like) wrappers unwrapped | `withSealedSubtypeRenamed`, `withSealedSubtypeHandled`, `enableCustomSubtypeNameComparison` |
| `Option[A]` -> `Option[B]`, `A` -> `Option[B]` | yes | `Option[A]` -> `B` only in partial transformers |
| `Either[L, R]` -> `Either[L2, R2]`, `Left`/`Right` -> `Either` | yes | - |
| `Iterable`/`Array` -> any collection with a `Factory`/`Array`, maps as collections of pairs | yes | `java.util` collections: `chimney-integrations` |
| `::[A]` -> `::[B]` (non-empty `List`, since 2.1.2) | yes | other collections -> `::` only in partial transformers |
| anything -> literal singleton type / `case object` | yes (`Unit` and `None.type` excluded) | - |
| type without usable constructor (smart constructor, opaque type, trait) | - | `withConstructor`, `withConstructorTo` |
| `A` with implicit conversion to `B` | - | `enableImplicitConversions` |

## Common patterns

```scala
case class UserDto(id: Long, name: String, email: String, tags: List[String])
case class User(id: Long, fullName: String, email: String, tags: Vector[String], active: Boolean)

dto.into[User]
  .withFieldRenamed(_.name, _.fullName)        // source field -> target field
  .withFieldConst(_.active, true)              // constant
  .transform
// List -> Vector, same-named fields matched automatically

dto.into[User]
  .withFieldComputed(_.fullName, d => d.name.trim)            // from the whole source
  .withFieldComputedFrom(_.email)(_.email, _.toLowerCase)     // from a part of the source
  .withFieldConst(_.active, true)
  .transform
```

Nested paths and selectors work on both sides:

```scala
nested.into[NestedTarget]
  .withFieldRenamed(_.foo, _.bar)
  .withFieldRenamed(_.foo.b, _.bar.c)                         // nested rename
  .withFieldConst(_.items.everyItem.flag, false)              // inside a collection
  .withFieldConst(_.maybe.matchingSome.flag, false)           // inside an Option
  .withFieldConst(_.result.matchingRight.flag, false)         // inside an Either
  .withFieldConst(_.byId.everyMapValue.flag, false)           // map values (everyMapKey for keys)
  .withFieldConst(_.shape.matching[Shape.Circle].r, 1.0)      // one subtype of an ADT
  .transform
```

Same override for every occurrence of a nested pair (instead of one path per occurrence):

```scala
outer.into[Outer2].forAll[Inner1, Inner2].withFieldRenamed(_.name, _.imie).transform
```

Sealed hierarchies / enums:

```scala
(src: Source).into[Target]
  .withSealedSubtypeRenamed[Source.Baz, Target.Bar]            // alias: withEnumCaseRenamed
  .withSealedSubtypeHandled[Source.Legacy.type](_ => Target.Foo) // alias: withEnumCaseHandled
  .transform
```

Opt-in fallbacks for missing fields:

```scala
src.into[Target].enableDefaultValues.transform            // use constructor defaults
src.into[Target].enableDefaultValueOfType[Long].transform // only defaults of type Long
src.into[Target].enableOptionDefaultsToNone.transform     // missing Option fields become None
src.into[Target].withTargetFlag(_.extraId).enableDefaultValues.transform // only for one field
```

Reusable instances, including recursive types (nested occurrences call the instance itself):

```scala
case class Foo(a: Int, b: Option[Foo])
case class Bar(a: Int, b: Option[Bar])
implicit val fooToBar: Transformer[Foo, Bar] = Transformer.derive[Foo, Bar]
// or Transformer.define[Foo, Bar].withFieldComputed(_.a, _.a * 2).buildTransformer
```

Hand-written instances are picked up everywhere (nested fields, `Option`s, collections, map keys, subtypes):

```scala
implicit val intToString: Transformer[Int, String] = _.toString
Foo(12).transformInto[Bar]                     // Bar("12") if Bar.a: String
List(Foo(10) -> 20).transformInto[Map[Bar, String]]
```

Flags for a whole scope (Scala 2 / Scala 3 syntax; details in `chimney-flags-and-derivation`):

```scala
implicit val cfg = TransformerConfiguration.default.enableBeanGetters.enableDefaultValues      // Scala 2
transparent inline given TransformerConfiguration[?] =
  TransformerConfiguration.default.enableBeanGetters.enableDefaultValues                       // Scala 3
```

## Gotchas

- **`StackOverflowError` / `NullPointerException` at runtime** from
  `implicit val t: Transformer[Foo, Bar] = foo => foo.transformInto[Bar]` (or `.into[Bar].transform` without
  overrides): the implicit summons itself. Use `Transformer.derive[Foo, Bar]` or `Transformer.define[Foo, Bar]...
  .buildTransformer`, which do not look up an implicit for the top-level pair.
- **Recursive data types fail to compile with `into`/`transformInto`** - inlined code cannot recurse. Define an
  `implicit val` with `Transformer.derive`/`define` (see above) and then call `transformInto`.
- **My implicit is ignored** - any `withField*`/`withSealedSubtype*`/`withConstructor*`/`withFallback*` override or
  explicit flag on `.into[...]` makes Chimney derive the top-level pair instead of using the implicit (it could not
  apply the override otherwise). Flags from an implicit `TransformerConfiguration` do not disable the implicit.
- **Override silently not applied on upcast** - if `From <: To`, plain `transformInto` just upcasts; overrides force
  derivation. Merging with `withFallback` also does not happen when `From <: To`.
- **`no accessor named x in source type Foo`** - add `withFieldRenamed`/`withFieldConst`/`withFieldComputed`, or enable
  a source of values; the error suffix suggests which flag (`.enableMethodAccessors`, `.enableInheritedAccessors`,
  `.enableDefaultValues`, `.enableOptionDefaultsToNone`, `.enableDefaultValueOfType[T]`). Before 2.1.2 the hint
  wrongly said `.enableDefaultValueForType`; the method is **`.enableDefaultValueOfType[T]`**.
- **Default value not used although enabled** - a source field with a matching name always wins; if converting it
  fails, derivation fails instead of falling back to the default. Defaults rank above `enableOptionDefaultsToNone`.
- **Class with setters: `derivation from source: Source to Target is not supported`** - targets with `set*` methods or
  public `var`s need `.enableBeanSetters` (also needed for Scala.js `js.Object`s with `var`s). Unmatched setters need
  `.enableIgnoreUnmatchedBeanSetters`; non-`Unit` setters (fluent builders) are ignored unless
  `.enableNonUnitBeanSetters`. The cheatsheet calls the flag `enableBeanSettersIgnoreUnmatched` - the real method is
  `enableIgnoreUnmatchedBeanSetters`.
- **`Option[A]` -> `A` does not compile with `Transformer`** - unwrapping can fail; use `transformIntoPartial` /
  `intoPartial` (`chimney-partial-transformations`) or provide the value with an override.
- **`case class Wrapper(value: String)` is not unwrapped** - only `AnyVal`s are; enable `.enableNonAnyValWrappers`.
  An `AnyVal` with a `private val` / `private` constructor is treated as a regular class.
- **`can't transform coproduct instance Foo.X to Bar`** - a source subtype has no same-named target subtype. Use
  `withSealedSubtypeRenamed`, `withSealedSubtypeHandled`, an implicit for that subtype, or
  `enableCustomSubtypeNameComparison`. Two subtypes with the same simple name (in different nested objects) are
  always ambiguous and must be handled manually.
- **Scala 2 + Java enum: `withSealedSubtypeHandled[ColorJ.Black.type](f)` catches every value** - Scala 2 widens Java
  enum value types. Pass a lambda with an explicitly typed parameter instead:
  `.withSealedSubtypeHandled { (b: ColorJ.Black.type) => ... }`. Scala 3 is not affected.
- **Ascribe the parent type when converting an ADT value**: `(Foo.Baz(1): Foo).transformInto[Bar]`, as the docs do;
  otherwise the source type is the subtype `Foo.Baz`.
- **`withConstructor` lambda does not match fields** - parameters are matched by **name**, so pass an eta-expanded
  method (`Bar.make _`) or a lambda with all parameter names and types; max 22 parameters (also on Scala 3). It applies
  only to the top-level target - use `withConstructorTo(_.path)` for a nested one.
- **Selectors must be literal lambdas** like `_.a.b` - a reference to a function value is rejected.
- **Custom `TransformedNamesComparison` "not found"** - it must be an `object` (top level or inside another object),
  compiled in an **earlier module** than the code using it (the macro loads it from the classpath; REPLs may fail).
- **Implicit conversions are not used** unless `.enableImplicitConversions` is set.
- **`sealed trait` changes not seen after incremental compilation** - Zinc can serve stale subclass lists; `clean`
  and recompile.

## Links

- Supported transformations: https://chimney.readthedocs.io/en/2.1.2/supported-transformations/
- Cheat sheet: https://chimney.readthedocs.io/en/2.1.2/cheatsheet/
- DSL sources: https://github.com/scalalandio/chimney/tree/2.1.2/chimney/src/main/scala-2/io/scalaland/chimney/dsl
  (Scala 3: `.../scala-3/...`), flags: https://github.com/scalalandio/chimney/blob/2.1.2/chimney/src/main/scala/io/scalaland/chimney/dsl/TransformerTargetFlagsDsl.scala
