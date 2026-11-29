---
name: chimney-partial-transformations
description: >-
  Chimney partial (fallible) transformations - PartialTransformer, transformIntoPartial, intoPartial[To].transform /
  transformFailFast, PartialTransformer.derive / define / apply / fromFunction, and the partial.Result API (Value,
  Errors, asOption, asEither, asErrorPathMessages, asEitherErrorPathMessageStrings, fromValue, fromEmpty,
  fromErrorString, fromCatching, fromOption, fromEitherString, traverse, map2, partial.syntax asResult). Partial
  overrides withFieldConstPartial, withFieldComputedPartial, withFieldComputedPartialFrom,
  withSealedSubtypeHandledPartial, withConstructorPartial, withConstructorEither and failFast variants; error paths,
  fail-fast mode, unwrapping Option into required fields (disablePartialUnwrapsOption), smart constructors and
  validation when decoding DTOs/protobuf into domain models, total vs partial implicit priority
  (enableImplicitConflictResolution, PreferTotalTransformer, PreferPartialTransformer), "ambiguous implicits while
  resolving Chimney recursive transformation".
license: Apache-2.0
metadata:
  library: chimney
  library-version: "2.1.1"
---

# Chimney partial transformations

A `PartialTransformer[From, To]` may fail for some inputs: it returns `partial.Result[To]` - either
`partial.Result.Value(to)` or `partial.Result.Errors(...)` holding **all** failures (or the first one in fail-fast
mode), each with a path to the failing field/index/key. Typical use: decoding DTOs / protobuf / JSON models into a
validated domain model ("domain decoder"), while the opposite direction is a total `Transformer` ("domain encoder").

**Version:** written for Chimney 2.1.1. Check the version in the user's build (`build.sbt` / `build.mill` /
`project.scala` `//> using dep`); if it differs, prefer the docs for that version:
https://chimney.readthedocs.io/en/2.1.1/supported-transformations/ (replace `2.1.1` with the version used).

Everything from `chimney-transformations` (shapes, flags, `withFieldConst`/`Computed`/`Renamed`, subtype overrides,
`withConstructor`, `withFallback`, `forAll`, name matching) works unchanged on the partial builders; this skill covers
what is specific to partial transformations. Cats `Validated`/`NonEmptyChain` conversions live in
`chimney-integrations`; custom error types and smart-constructor libraries (refined, iron, ...) in
`chimney-custom-integration`.

Supporting files:

- [result-api.md](result-api.md) - full `partial.Result`, `Errors`, `Error`, `ErrorMessage`, `Path`, `PathElement`,
  `partial.syntax` and `PartialTransformer` companion/combinator reference.
- [partial-overrides.md](partial-overrides.md) - every partial-only override (incl. `*FailFast` variants) with examples.

## Entry points

```scala
import io.scalaland.chimney.dsl._
import io.scalaland.chimney.{partial, PartialTransformer}

val r: partial.Result[Domain] = dto.transformIntoPartial[Domain]           // implicit or derived
dto.transformIntoPartial[Domain](failFast = true)                         // stop at the first error
dto.intoPartial[Domain].withFieldConstPartial(_.x, res).transform          // customized, inlined
dto.intoPartial[Domain].transformFailFast

implicit val pt: PartialTransformer[Dto, Domain] = PartialTransformer.derive[Dto, Domain]
implicit val pt2: PartialTransformer[Dto, Domain] =
  PartialTransformer.define[Dto, Domain].withFieldComputedPartial(_.age, d => parseAge(d.age)).buildTransformer
pt.transform(dto)          // aggregate errors
pt.transformFailFast(dto)  // fail fast; abstract method: transform(src, failFast: Boolean)
```

`Transformer.definePartial[From, To]` equals `PartialTransformer.define`; `src.into[To]...partial` and
`Transformer.define[...]...partial` switch a total builder (keeping its overrides) to the partial one.

Consuming results:

```scala
r.asOption                          // Option[Domain]
r.asEither                          // Either[partial.Result.Errors, Domain]
r.asEitherErrorPathMessageStrings   // Either[Iterable[(String, String)], Domain], e.g. Left(List(("baz.baz", "empty value")))
r.asErrorPathMessages               // Iterable[(String, ErrorMessage)] (empty for Value)
r.fold(onValue = d => ..., onErrors = errs => ...)
r match { case partial.Result.Value(d) => ...; case partial.Result.Errors(_) => ... }
```

## What fails, and when derivation still requires everything

Derivation is still checked at compile time like for `Transformer`: every target field needs a source and every
source subtype a handler. "Partial" adds only these fallible steps:

- **`Option[A]` -> `A`** (nested anywhere): `None` becomes an `EmptyValue` error ("empty value") at that path.
  On by default; `disablePartialUnwrapsOption` turns it off (`enablePartialUnwrapsOption` back on).
- **implicit `PartialTransformer`s** for any nested pair (e.g. `String -> Int` parsing, refined types).
- **partial overrides**: `withFieldConstPartial`, `withFieldComputedPartial(From)`, `withSealedSubtypeHandledPartial`,
  `withConstructorPartial` / `withConstructorEither` (see below).

Everything else (wrapping into `Option`, case classes, collections, ...) cannot fail and is never boxed more than
needed.

```scala
case class Foo(baz: Foo.Baz); object Foo { case class Baz(baz: Option[String]) }
case class Bar(baz: Bar.Baz); object Bar { case class Baz(baz: String) }

Foo(Foo.Baz(None)).transformIntoPartial[Bar].asEitherErrorPathMessageStrings
// Left(List(("baz.baz", "empty value")))
List(Bar(Some("v")), Bar(None)).transformIntoPartial[Vector[Foo]]  // error path "(1).a"
```

## Writing a `PartialTransformer` by hand

```scala
implicit val stringToInt: PartialTransformer[String, Int] =
  PartialTransformer[String, Int](str => partial.Result.fromCatching(str.toInt))  // From => partial.Result[To]

implicit val viaThrowing: PartialTransformer[String, Int] =
  PartialTransformer.fromFunction(_.toInt)                                        // catches exceptions

implicit val viaPf: PartialTransformer[String, Int] =
  PartialTransformer(partial.Result.fromPartialFunction[String, Int] { case s if s.forall(_.isDigit) => s.toInt })

implicit val validated: PartialTransformer[String, Email] = PartialTransformer[String, Email] {
  case ""                    => partial.Result.fromEmpty
  case s if !s.contains("@") => partial.Result.fromErrorString(s"invalid email: $s")
  case s                     => partial.Result.fromValue(Email(s))
}
```

Once in implicit scope it is used for every nested occurrence, and the path is prepended automatically
(`Bar("wrong").transformIntoPartial[Foo]` fails at path `a`). From `Option` / `Either[String, A]` / `Try`, use
`import io.scalaland.chimney.partial.syntax._` and `.asResult` (or `Option#orStringAsResult("msg")`).

## Partial overrides (summary)

| Override | Value |
|---|---|
| `.withFieldConstPartial(_.to, result)` | constant `partial.Result[T]` |
| `.withFieldComputedPartial(_.to, src => result)` | from the whole source |
| `.withFieldComputedPartialFrom(_.from)(_.to, part => result)` | from a part of the source |
| `.withSealedSubtypeHandledPartial[Sub](sub => result)` / `withEnumCaseHandledPartial` | handle one source subtype |
| `.withConstructorPartial(f)` / `.withConstructorPartialTo(_.path)(f)` | smart constructor returning `partial.Result[To]` |
| `.withConstructorEither(f)` / `.withConstructorEitherTo(_.path)(f)` | smart constructor returning `Either[String, To]` |
| `.forAll[A, B].withFieldComputedPartial(_.to, a => result)` | for every nested `A -> B` derivation |
| `...FailFast` variants | function also receives the `failFast: Boolean` |

```scala
dto.intoPartial[User]
  .withFieldComputedPartial(_.age, d => partial.Result.fromCatching(d.age.toInt))
  .withFieldConstPartial(_.role, partial.Result.fromOption(roles.get(dto.roleId)))
  .transform
// a failure is reported at "<computed for _.age>" / "<const for _.role>"

Foo("10").intoPartial[Bar].withConstructorEither(Bar.parse _).transform   // Bar.parse(value: String): Either[String, Bar]
```

All total overrides (`withFieldConst`, `withFieldComputed`, `withFieldRenamed`, ...) are also available. Full
reference with fail-fast-aware variants: [partial-overrides.md](partial-overrides.md).

## Total vs partial implicits

In a partial derivation, for each nested pair Chimney looks for an implicit `PartialTransformer` **or**
`Transformer` (a total one is lifted - it cannot fail), and only then derives. A total derivation cannot use
`PartialTransformer` implicits. If both exist for the same pair, compilation fails:

```
ambiguous implicits while resolving Chimney recursive transformation!
  PartialTransformer[java.lang.String, scala.Int]: stringToIntSafe
  Transformer[java.lang.String, scala.Int]: stringToIntUnsafe
Please eliminate total/partial ambiguity from implicit scope or use enableImplicitConflictResolution/withFieldComputed/withFieldComputedPartial to decide which one should be used.
```

Fix: remove one, override the field explicitly, or pick a preference:

```scala
dto.intoPartial[Domain].enableImplicitConflictResolution(PreferPartialTransformer).transform
implicit val cfg = TransformerConfiguration.default.enableImplicitConflictResolution(PreferTotalTransformer) // Scala 2 scope
```

`PreferTotalTransformer` / `PreferPartialTransformer` come with `import io.scalaland.chimney.dsl._`.

## Fail-fast vs accumulating

- Default (`transform`, `transformIntoPartial[To]`): all errors are collected - fix them all in one run. Errors are
  computed lazily.
- Fail-fast (`transformFailFast`, `transformIntoPartial[To](failFast = true)`, `pt.transformFailFast(src)`): stops at
  the first failure - cheaper when you only need success/failure.
- Your own code combining results takes the flag explicitly: `partial.Result.traverse(it, f, failFast)`,
  `sequence(it, failFast)`, `map2(ra, rb, f, failFast)`, `product(ra, rb, failFast)`.
- `withFieldComputedPartialFailFast`, `withSealedSubtypeHandledPartialFailFast`, `withConstructorPartialFailFast` etc.
  pass the current mode to your function.

## Gotchas

- **`Option[A]` -> `A` fails to compile in a `Transformer`** (`derivation from foo.a: scala.Option[scala.Int] to
  scala.Int is not supported`) - unwrapping exists only in partial transformations; use `transformIntoPartial`, or
  check whether `disablePartialUnwrapsOption` is set in an implicit config.
- **"Partial" does not mean "missing fields are OK"** - a target field without a source is still a compile error;
  provide it with an override (`withFieldConstPartial(_.x, partial.Result.fromEmpty)` if you want a runtime failure).
- **Unhelpful path `""` for top-level failures** - errors from a hand-written transformer used at the top level have
  an empty path; nested usage prepends field/index/key names automatically. In hand-written transformers calling
  other code, prepend yourself: `.prependErrorPath(partial.PathElement.Accessor("b"))`.
- **Computed paths look like `(0) => <computed for _.everyItem.c>`** - errors from `withFieldComputed(Partial)(From)`
  /`withFieldConstPartial` carry the override's target path; that path is "sealed" so derivation does not prepend
  the same fields again inside one transformer (Chimney unseals it when one transformer calls another;
  `partial.Result#unsealErrorPath` does the same for hand-written code).
- **Ambiguous total/partial implicits** - see above; common with generic implicits (e.g. one `Transformer` and one
  `PartialTransformer` for all refined types).
- **`StackOverflowError`** - `implicit val pt: PartialTransformer[A, B] = a => a.transformIntoPartial[B]` calls itself;
  use `PartialTransformer.derive[A, B]` / `PartialTransformer.define[A, B]...buildTransformer`.
- **`fromCatching` catches every `Throwable`** (including fatal ones); use `fromCatchingNonFatal` to let fatal errors
  propagate.
- **Throwing `Transformer` + safe `PartialTransformer`** for the same pair (e.g. `_.toInt`) - with
  `PreferTotalTransformer` the throwing one is used, but in a partial derivation its exception is still captured as a
  `ThrowableMessage` error.
- **`asErrorPathMessages` on a `Value`** returns an empty collection - check `asEither` first to distinguish success.
- **Converting errors to your own type**: map `Errors` yourself (`asEither.left.map(...)`), or use the cats
  integration (`chimney-integrations`) / custom error types (`chimney-custom-integration`).

## Links

- Total vs Partial and `partial.Result` utilities:
  https://chimney.readthedocs.io/en/2.1.1/supported-transformations/#total-transformers-vs-partialtransformers
- Resolving total vs partial priority:
  https://chimney.readthedocs.io/en/2.1.1/supported-transformations/#resolving-priority-of-implicit-total-vs-partial-transformers
- `partial` sources: https://github.com/scalalandio/chimney/tree/2.1.1/chimney/src/main/scala/io/scalaland/chimney/partial
- `PartialTransformer`: https://github.com/scalalandio/chimney/blob/2.1.1/chimney/src/main/scala/io/scalaland/chimney/PartialTransformer.scala
