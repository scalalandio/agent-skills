---
name: chimney-custom-integration
description: >-
  Making own or third-party types work in every Chimney derivation instead of one Transformer per pair:
  generic implicit Transformer/PartialTransformer for smart constructors and newtype libraries (scala-newtype
  Coercible, Monix newtypes HasBuilder/HasExtractor, refined Validate/refineV) and the
  io.scalaland.chimney.integrations type classes - DefaultValue (enableDefaultValues for types you cannot edit),
  OptionalValue (custom Option, matchingSome), TotallyBuildIterable/PartiallyBuildIterable (custom collections,
  everyItem), TotallyBuildMap/PartiallyBuildMap (everyMapKey/everyMapValue), TotalOuterTransformer/
  PartialOuterTransformer, partial.AsResult for custom error types. Also library integrations as ServiceLoader macro
  extensions: Hearth StandardMacroExtension (IsValueType, IsCollection, META-INF/services) and Chimney's
  ChimneyMacroExtension SPI (registerSpecialCase, deriveInner), their precedence, and Hearth instead of
  chimney-macro-commons.
license: Apache-2.0
metadata:
  library: chimney
  library-version: "2.1.1"
---

# Integrating your own types with Chimney

How to teach Chimney about types it cannot handle out of the box, so that `transformInto` / `transformIntoPartial` /
`patchUsing`, recursive derivation and DSL paths (`everyItem`, `matchingSome`, ...) all work with them.

Version: written for Chimney 2.1.1 (built on Hearth 0.4.4). Check the version in the user's build (`build.sbt` /
`build.mill` / `project.scala` `//> using dep`); if it differs, prefer the docs for that version:
<https://chimney.readthedocs.io/en/2.1.1/cookbook/#integrations> (replace 2.1.1 with the version used). Before
writing anything, check whether `chimney-integrations` already covers the type (Java, Cats, ScalaPB, Enumz, Neotype,
Refined4s, ZIO Prelude).

## Choosing a mechanism

| Situation | Use |
|---|---|
| One concrete pair `Foo => Bar` that derivation cannot do | a plain `implicit val Transformer[Foo, Bar]` / `PartialTransformer` (see `chimney-transformations`) |
| A family of types with a common type class (smart constructors, newtype/refined libraries) | a generic `implicit def` `Transformer`/`PartialTransformer` derived from that type class (below) |
| A type that needs a default for `.enableDefaultValues` but has none | `integrations.DefaultValue[T]` |
| Your own `Option`-like type | `integrations.OptionalValue[Opt, A]` |
| Your own collection without `scala.collection.Factory` / not an `Iterable` | `TotallyBuildIterable` (or `PartiallyBuildIterable` if construction can fail) |
| Your own map type | `TotallyBuildMap` / `PartiallyBuildMap` |
| `F[A] => G[B]` where the outer shape is known to succeed (e.g. non-empty to non-empty) or needs custom rules | `TotalOuterTransformer` / `PartialOuterTransformer` |
| Your own error type, to use `.asResult` | `partial.AsResult[F]`, plus your own `.asMyType` extension |
| A **library** whose users should get support with no import | a separate artifact with a Hearth `StandardMacroExtension` (shape: value type, option, collection, map) or a Chimney `ChimneyMacroExtension` (pair-specific, engine-aware) |

The `integrations` type classes are always supported, have the highest priority after user `Transformer`s, and work
in the same compilation unit. Macro extensions must be **pre-compiled in a separate module**: `ServiceLoader` loads
compiled classes at macro-expansion time. In exchange they need no import, generate leaner code, and (for Hearth
extensions) serve every Hearth-based macro library, not only Chimney.

All of these work for `Transformer`s, `PartialTransformer`s and `Patcher`s.

## Precedence during derivation

1. user-provided implicit `Transformer` / `PartialTransformer`, which always wins.
2. `io.scalaland.chimney.integrations` implicits (`TotalOuterTransformer`, `PartialOuterTransformer` and the type
   classes above).
3. `ChimneyMacroExtension` handlers (pair-specific). They sit below the implicit rules and above Chimney's structural
   rules.
4. Chimney's own built-in rules (`Option`, `Either`, collections, `AnyVal`, case classes, sealed traits, ...).
5. Hearth providers: Hearth built-ins such as Java collections, and `StandardMacroExtension`s registered with
   `ServiceLoader`.

So a user can always override an integration for one pair with an explicit implicit.

## Generic implicits for smart constructors and newtypes

A plain generic implicit is enough when a common type class already exists. Construction that can fail needs a
`PartialTransformer`:

```scala
import io.scalaland.chimney.{PartialTransformer, Transformer, partial}

trait SmartConstructor[From, To] { def parse(from: From): Either[String, To] }

implicit def smartConstructedPartial[From, To](implicit sc: SmartConstructor[From, To]): PartialTransformer[From, To] =
  PartialTransformer[From, To](value => partial.Result.fromEitherString(sc.parse(value)))
```

Ready-made recipes (verified in the 2.1.1 docs):

```scala
// scala-newtype (Scala 2, -Ymacro-annotations). Coercible does not validate: use only over already-validated types
import io.estatico.newtype.Coercible
implicit def newTypeTransformer[From, To](implicit coercible: Coercible[From, To]): Transformer[From, To] = coercible(_)

// Monix newtypes
import monix.newtypes._
implicit def unwrapNewType[Outer, Inner](implicit extractor: HasExtractor.Aux[Outer, Inner]): Transformer[Outer, Inner] =
  extractor.extract(_)
implicit def wrapNewType[Inner, Outer](implicit builder: HasBuilder.Aux[Outer, Inner]): PartialTransformer[Inner, Outer] =
  PartialTransformer[Inner, Outer](value =>
    partial.Result.fromEitherString(builder.build(value).left.map(_.toReadableString))
  )

// refined
import eu.timepit.refined.refineV
import eu.timepit.refined.api.{Refined, Validate}
implicit def extractRefined[T, R]: Transformer[T Refined R, T] = _.value
implicit def validateRefined[T, R](implicit validate: Validate.Plain[T, R]): PartialTransformer[T, T Refined R] =
  PartialTransformer[T, T Refined R](value => partial.Result.fromEitherString(refineV[R](value)))
```

Downsides of generic implicits compared with the `integrations` type classes and extensions: they do not cooperate
with DSL paths into the wrapped value (e.g. `.withFieldConst(_.everyItem.x, ...)` through your collection). You also
need a separate implicit per pair of container types.

## `integrations` type classes: quick reference

Signatures at 2.1.1, all in `io.scalaland.chimney.integrations`:

```scala
trait DefaultValue[Value] { def provide(): Value }

trait OptionalValue[Optional, Value] {
  def empty: Optional
  def of(value: Value): Optional            // should treat null as empty, like Option.apply
  def fold[A](oa: Optional, onNone: => A, onSome: Value => A): A
}

trait TotallyBuildIterable[Collection, Item] {
  def totalFactory: scala.collection.Factory[Item, Collection]
  def iterator(collection: Collection): Iterator[Item]
}
trait PartiallyBuildIterable[Collection, Item] {
  def partialFactory: scala.collection.Factory[Item, partial.Result[Collection]]
  def iterator(collection: Collection): Iterator[Item]
}
trait TotallyBuildMap[Mapp, Key, Value] extends TotallyBuildIterable[Mapp, (Key, Value)]
trait PartiallyBuildMap[Mapp, Key, Value] extends PartiallyBuildIterable[Mapp, (Key, Value)]

trait TotalOuterTransformer[From, To, InnerFrom, InnerTo] {
  def transformWithTotalInner(src: From, inner: InnerFrom => InnerTo): To
  def transformWithPartialInner(src: From, failFast: Boolean, inner: InnerFrom => partial.Result[InnerTo]): partial.Result[To]
}
trait PartialOuterTransformer[From, To, InnerFrom, InnerTo] {
  def transformWithTotalInner(src: From, failFast: Boolean, inner: InnerFrom => InnerTo): partial.Result[To]
  def transformWithPartialInner(src: From, failFast: Boolean, inner: InnerFrom => partial.Result[InnerTo]): partial.Result[To]
}
```

What each one unlocks:

- `DefaultValue[T]`: `.enableDefaultValues` / `.enableDefaultValueOfType[T]` fill any unmatched constructor parameter
  of type `T`, even when the class has no default for it. Default values still have to be **enabled**.
- `OptionalValue`: conversion to and from `Option` (and other optionals), automatic wrapping, safe unwrapping in
  `PartialTransformer`s, and `.matchingSome` in paths.
- `*BuildIterable`: conversion to and from every other supported collection, and `.everyItem` in paths.
  `PartiallyBuildIterable` validates once all items are in the builder (e.g. non-empty), so only
  `transformIntoPartial` can build it.
- `*BuildMap`: in addition, errors are reported on map keys (`keys(k)` / `(k)` instead of `(0)._1` / `(0)._2`), and
  `.everyMapKey` / `.everyMapValue` work in paths.
- `TotalOuterTransformer`: a **total** outer conversion with any (total or partial) inner conversion that Chimney
  derives recursively. Example: `NonEmptyList[A] => NonEmptyVector[B]`, which `PartiallyBuildIterable` alone could
  only do partially. Supports `.everyItem`.
- `PartialOuterTransformer`: an outer conversion that can fail on its own (e.g. "exactly 2 items expected").

Complete, runnable implementations of each (`MyOptional`, `MyCollection`, `NonEmptyCollection`, `MyMap`,
`NonEmptyMap`, `NonEmptyList => NonEmptyVector`, `NonEmptyList => TwoItemVector`) are in
[type-classes.md](type-classes.md).

## Custom error types (`partial.AsResult`)

`.asResult` comes from `import io.scalaland.chimney.partial.syntax._` and is built in for `Option`,
`Either[String, A]`, `Either[partial.Result.Errors, A]` and `Try`. For your own `F[A]`, provide an
`implicit partial.AsResult[F]`:

```scala
import io.scalaland.chimney.partial

case class MyErrorType[A](value: Either[List[String], A])

implicit val myErrorTypeAsResult: partial.AsResult[MyErrorType] = new partial.AsResult[MyErrorType] {
  def asResult[A](r: MyErrorType[A]): partial.Result[A] = r.value match {
    case Right(value)        => partial.Result.fromValue(value)
    case Left(head :: tails) => partial.Result.fromErrorStrings(head, tails: _*)
    case Left(Nil)           => partial.Result.fromEmpty
  }
}

// the other direction is an ordinary extension method, named .asMyErrorType by convention
implicit class MyErrorTypeResultOps[A](private val result: partial.Result[A]) extends AnyVal {
  def asMyErrorType: MyErrorType[A] = result.asEitherErrorPathMessageStrings match {
    case Right(value) => MyErrorType(Right(value))
    case Left(errors) => MyErrorType(Left(errors.map(_._2).toList))
  }
}
```

`chimney-cats` provides exactly this for `Validated` (see `chimney-integrations`).

## Library integrations as macro extensions

Use these when you maintain a library and want support to work just by putting your artifact on the classpath, with
no import:

- **Hearth `StandardMacroExtension`**: registers providers for type *shapes*: `IsValueType` (wrappers, optionally
  with a smart constructor returning `Either[String, A]`, which then serves `PartialTransformer`s), `IsOption`,
  `IsCollection`, `IsMap`, ... Value types registered this way do **not** need `.enableNonAnyValWrappers`. One
  provider serves Chimney, Kindlings and any other Hearth-based macro library. Register it in
  `META-INF/services/hearth.std.StandardMacroExtension`.
- **Chimney `ChimneyMacroExtension`** (`io.scalaland.chimney.integrations.ChimneyMacroExtension`, public since **2.1.1**; it was `private[chimney]` in 2.0.0 and 2.1.0):
  registers `SpecialCaseHandler`s for **pairs** `(From, To)`. Use it when the conversion is pair-specific, has several
  partners, or has a total/partial asymmetry. It is also the tool when the outer layer is yours but inner values
  should be **derived recursively** by Chimney (`deriveInner`, for any number of inner values). Register it in
  `META-INF/services/io.scalaland.chimney.integrations.ChimneyMacroExtension`.

Module layout, full examples of both, and the cross-compilation caveats are in
[macro-extensions.md](macro-extensions.md). For Hearth itself (providers, `Expr.quote`, cross-quotes, testing), use
the skills of the `hearth` plugin: `hearth-standard-extensions`, `hearth-macro-extensions`, `hearth-cross-quotes`,
`hearth-getting-started`. For writing a whole new macro library, use Hearth directly. `chimney-macro-commons` is
retired and superseded by Hearth.

## Gotchas

- **A generic `implicit def ...(implicit t: Transformer[A, B]): Transformer[F[A], F[B]]` does not derive the inner
  `A => B`.** It also breaks `.everyItem` overrides. Prefer `TotallyBuildIterable` / `TotalOuterTransformer`, which
  let Chimney derive the inner transformation and keep DSL paths working.
- **`DefaultValue[T]` has no visible effect**: default values must be enabled (`.enableDefaultValues`,
  `.enableDefaultValueOfType[T]`, or a scoped `TransformerConfiguration`). The default also applies to **every**
  unmatched constructor parameter of type `T` in that scope. Keep the implicit's scope narrow.
- **`PartiallyBuildIterable` target fails with a "can't derive" error under `transformInto`**: a partially built
  collection can only be the target of `transformIntoPartial`. Add a `TotalOuterTransformer` for pairs where you know
  construction cannot fail.
- **Not sure whether your type is treated as a collection, optional or value type**: turn on `.enableMacrosLogging`
  or `import io.scalaland.chimney.debug._`. The log shows which rule handled it (see `chimney-troubleshooting`).
- **Macro extension not picked up**: it is in the same module as the code being derived, the services file is missing
  or has a typo in the fully-qualified class name, or the jar is only on the runtime classpath. It must be compiled
  beforehand and be on the compile classpath of the derivation site. Hearth skips an extension jar it cannot load, for
  example when the Scala 3 TASTy is newer than the user's compiler. Build Scala 3 extensions with the oldest Scala 3
  your users run; for Chimney 2.x that is 3.9.0.
- **Hearth version mismatch**: an extension compiled against a different Hearth than the one Chimney uses can fail to
  load or link. Chimney 2.1.1 depends on Hearth 0.4.4. Depend on the same version (`"com.kubuszok" %% "hearth" %
  "0.4.4"`) and keep one Hearth version on the classpath.
- **Scala 2 cross-quotes referencing companions of your own module's classes** may not resolve at the downstream
  expansion site (hearth#320). Route those calls through a plain helper `object`, fully qualified inside the quote.
  Inside `Expr.quote` on Scala 2, also avoid package-object or Java-`enum` **constants** (e.g. `TimeUnit.SECONDS`) and
  use a method instead, e.g. `Duration.fromNanos(...)`.
- **Do not name the `SpecialCaseContext` implicit parameter `ctx`**: it shadows the extension's `ctx` that
  `import ctx.*` relies on.
- **`ChimneyEngineExtensionApi` lives under `io.scalaland.chimney.internal.compiletime...`** but, like
  `ChimneyMacroExtension`, it is public API meant for third-party integrations.
