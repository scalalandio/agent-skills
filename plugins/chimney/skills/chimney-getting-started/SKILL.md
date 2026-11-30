---
name: chimney-getting-started
description: >-
  Entry point for Chimney (io.scalaland:chimney), the Scala 2.13 / Scala 3 library that generates boilerplate-free
  data transformations between case classes, sealed traits, Scala 3 enums, Java enums, Option, Either, collections,
  AnyVal wrappers and tuples (DTO <-> domain model, Protobuf/ScalaPB/API mapping). Covers dependencies for sbt
  (%% / %%%), Mill and scala-cli (chimney, chimney-cats, chimney-protobufs, kindlings-cats-integration), JDK and
  Scala version requirements, imports (io.scalaland.chimney.dsl._, syntax._, inlined._, partial, partial.syntax._,
  debug._), the core API (transformInto, into[T].transform, transformIntoPartial, intoPartial, patchUsing,
  using(...).patch, Transformer.derive / define / buildTransformer, PartialTransformer, Patcher, Codec, Iso,
  partial.Result asEither / asOption) and which Chimney skill to load next. Use when adding Chimney to a build,
  writing a first transformation, explaining what Chimney does, or deciding between Transformer, PartialTransformer
  and Patcher.
license: Apache-2.0
metadata:
  library: chimney
  library-version: "2.1.2"
---

# Getting started with Chimney

Chimney generates (with macros, at compile time) the code that converts a value of one type into another type when
the two are "structurally similar": case class to case class by field names, sealed trait / enum to sealed trait /
enum by subtype names, collections to collections, `Option`s, `Either`s, value classes, tuples by position. You write
only what cannot be inferred (a renamed field, a missing value, a validation).

Version: written for Chimney 2.1.2. Check the version in the user's build (`build.sbt` / `build.mill` /
`project.scala` `//> using dep`); if it differs, prefer the docs for that version:
https://chimney.readthedocs.io/en/2.1.2/quickstart/ (replace `2.1.2` with the version used). A one-page summary of
every DSL method, flag and import is in [api-cheatsheet.md](api-cheatsheet.md).

## The type classes

| Type class | Meaning | Result |
|---|---|---|
| `Transformer[From, To]` | total conversion: every `To` field has a source, every `From` subtype has a target | `To` |
| `PartialTransformer[From, To]` | conversion that may fail at runtime (parsing, smart constructors, `Option` unwrapping, `PartialFunction`s, exceptions) | `partial.Result[To]` (errors carry the path to the failing field) |
| `Patcher[A, Patch]` | update an `A` with values from a `Patch` (e.g. `case class UserUpdate(name: Option[String])`) | `A` |
| `Codec[Domain, Dto]` | pair of `Transformer[Domain, Dto]` (`encode`) + `PartialTransformer[Dto, Domain]` (`decode`) | - |
| `Iso[First, Second]` | pair of total `Transformer`s both ways (`first`, `second`) | - |

"Partial" does not mean derivation is relaxed: every target field still needs a source and every source subtype a
target. It means the *provided* conversions may fail.

## Dependencies

Chimney 2.x is published for Scala **2.13** and Scala **3.9.0+** on JVM, Scala.js and Scala Native. On the JVM,
Scala 2.13 artifacts need **JDK 11+** and Scala 3 artifacts need **JDK 17+** (also the JDK that *compiles* a JS /
Native build). Older Scala versions: Scala 3.3-3.8 and 2.12 -> Chimney 1.x, 2.11 -> 0.5.x. Since 2.1.2 the Scala.js
artifacts are built with **Scala.js 1.23**, so Scala.js projects need sbt-scalajs (or the Scala.js CLI) **1.23.0+**
to link them; Scala Native artifacts are built with 0.5.13.

```scala
// sbt, JVM only
libraryDependencies += "io.scalaland" %% "chimney" % "2.1.2"
// sbt, cross-compiled to Scala.js / Scala Native
libraryDependencies += "io.scalaland" %%% "chimney" % "2.1.2"
```

```scala
// Mill (1.x uses mvn"...", 0.x uses ivy"..."); `::` before the version = platform-specific artifact (JS/Native)
def mvnDeps = Seq(mvn"io.scalaland::chimney:2.1.2")
// scala-cli
//> using dep io.scalaland::chimney::2.1.2
```

Optional modules (same version as `chimney`, same `%%` / `%%%` choice):

| Artifact | What it adds | Import |
|---|---|---|
| `"io.scalaland" %% "chimney-cats" % "2.1.2"` | `partial.Result` <-> `Validated`/`ValidatedNel`/`ValidatedNec`, Cats instances for `Transformer`, `PartialTransformer`, `partial.Result`, `Codec`, `Iso`; `F[A] => F[B]` via `Traverse` | `import io.scalaland.chimney.cats._` |
| `"com.kubuszok" %% "kindlings-cats-integration" % <version>` | conversions to/from `NonEmptyList`, `NonEmptyChain`, `Chain`, `NonEmptyVector`, `NonEmptySet`, `NonEmptyMap`, ... | none, classpath only |
| `"io.scalaland" %% "chimney-protobufs" % "2.1.2"` | ScalaPB well-known types: `wrappers.*Value`, `ByteString`, `Timestamp`, `Duration`, `Empty` (classpath only); empty `oneof`, `UnrecognizedEnum`, `UnknownFieldSet` (need the import) | `import io.scalaland.chimney.protobufs._` |

- **Java types need nothing.** `java.util.Optional`, `java.util` collections and maps, `java.util.stream`s and boxed
  primitives (`java.lang.Integer`, ...) work out of the box on the JVM in 2.x. There is **no**
  `chimney-java-collections` artifact for 2.x (it was a 1.x module; in 2.x it is test-only and unpublished) - do not
  add it.
- **Kindlings cats integration version**: Chimney 2.1.2 is built and tested with `kindlings-cats-integration`
  **0.4.1**. Keep a single Hearth version on the classpath: Chimney 2.1.2 depends on Hearth 0.4.6, so pick a
  Kindlings release built against it rather than the newest one blindly.
- Only one Chimney (one Scala major) may be on a module's classpath; Chimney does not mix Scala 2 and Scala 3 macros.

## Imports

```scala
import io.scalaland.chimney.dsl._          // recommended: all extension methods (Scala 3: dsl.*)
import io.scalaland.chimney.{Transformer, PartialTransformer, Patcher, Codec, Iso} // for derive/define/instances
import io.scalaland.chimney.partial         // partial.Result, partial.Path, ... without polluting the namespace
import io.scalaland.chimney.partial.syntax._ // .asResult on Option/Either[String, _]/Try/..., .orStringAsResult
```

`dsl._` = `syntax._` (summoning: `transformInto`, `transformIntoPartial`, `patchUsing`) + `inlined._` (inlined
code: `into`, `intoPartial`, `using`). Import the two selectively only if you need to. There is **no**
`io.scalaland.chimney.auto._` in 2.x: automatic derivation comes from the type class companions. To restrict where
derivation may happen use the derivation policy (`-Xmacro-settings:chimney.policy.enabled=opt-in`, see
`chimney-flags-and-derivation`).

## Core API

```scala
import io.scalaland.chimney.dsl._
import io.scalaland.chimney.{PartialTransformer, Transformer}

case class User(id: java.util.UUID, name: String, surname: String)
case class ApiUser(name: String, surname: String)

// 1. Nothing to customize: summons an implicit Transformer or derives one on the spot.
val apiUser: ApiUser = user.transformInto[ApiUser]

// 2. Customize in place: into[T] + overrides/flags + .transform (generates inlined code, no Transformer allocated).
val user2: User = apiUser.into[User].withFieldConst(_.id, userId).transform

// 3. Reusable instances (semi-automatic): put them in a companion / object and import as usual.
implicit val toApi: Transformer[User, ApiUser] = Transformer.derive[User, ApiUser]
implicit val fromApi: Transformer[ApiUser, User] =
  Transformer.define[ApiUser, User].withFieldConst(_.id, userId).buildTransformer
```

The same three shapes exist for the other type classes:

| Total | Partial | Patching |
|---|---|---|
| `src.transformInto[To]` | `src.transformIntoPartial[To]` (also `(failFast = true)`) | `obj.patchUsing(patch)` |
| `src.into[To]...transform` | `src.intoPartial[To]...transform` / `.transformFailFast` | `obj.using(patch)...patch` |
| `Transformer.derive[From, To]` | `PartialTransformer.derive[From, To]` | `Patcher.derive[A, Patch]` |
| `Transformer.define[From, To]...buildTransformer` | `PartialTransformer.define[From, To]...buildTransformer` | `Patcher.define[A, Patch]...buildPatcher` |

Common overrides (all take path selectors like `_.field`, `_.matchingSome`, `_.everyItem`,
`_.matching[Subtype]`, `_.everyMapKey`, `_.everyMapValue`, `_.matchingLeft`, `_.matchingRight`):
`withFieldConst`, `withFieldComputed`, `withFieldComputedFrom`, `withFieldRenamed`, `withFieldUnused`,
`withSealedSubtypeHandled` / `withEnumCaseHandled`, `withSealedSubtypeRenamed` / `withEnumCaseRenamed`,
`withFallback`, `withConstructor`; partial variants add `Partial` (`withFieldConstPartial`,
`withFieldComputedPartial`, ...). Flags: `enableDefaultValues`, `enableOptionDefaultsToNone`, `enableBeanGetters`,
`enableMethodAccessors`, `enableMacrosLogging`, ... Full list: [api-cheatsheet.md](api-cheatsheet.md).

### Partial results

```scala
import io.scalaland.chimney.partial

val result: partial.Result[User] = dto.transformIntoPartial[User]
result.asOption                       // Option[User]
result.asEither                       // Either[partial.Result.Errors, User]
result.asErrorPathMessageStrings      // Iterable[(String, String)], e.g. ("recovery", "empty value")
result.asEitherErrorPathMessageStrings

// hand-written partial instances
implicit val parse: PartialTransformer[String, Int] =
  PartialTransformer[String, Int](s => partial.Result.fromCatching(s.toInt))
```

`partial.Result` constructors: `fromValue`, `fromEmpty`, `fromOption`, `fromEither`, `fromEitherString`, `fromTry`,
`fromCatching`, `fromErrorString`, `fromPartialFunction`, ... Details in `chimney-partial-transformations`.

### Bidirectional (`Codec`, `Iso`)

```scala
import io.scalaland.chimney.{Codec, Iso}

object Dto {
  implicit val codec: Codec[Domain, Dto] = Codec.derive // encode: Transformer, decode: PartialTransformer
  implicit val iso: Iso[Foo, Bar] = Iso.derive          // first / second: Transformer both ways
}
// Both are unpacked automatically by the DSL: domain.transformInto[Dto], dto.transformIntoPartial[Domain]
```

`Codec`/`Iso` are semi-automatic only and support only `withFieldRenamed` and flags in
`Codec.define[...]...buildCodec` / `Iso.define[...]...buildIso`.

## What works out of the box

- Any class -> any class with a public constructor (case classes, POJOs), matched by field name; tuples by position.
- `sealed trait` / Scala 3 `enum` / Java `enum` -> same, matched by subtype name (flat <-> nested ADTs included).
- Scala collections and arrays (any -> any), maps, `Option` wrapping (and unwrapping in partial transformations),
  `Either`, `AnyVal` wrapping / unwrapping / rewrapping, subtype upcasting.
- Merging several sources into one (`withFallback`), patching (`patchUsing`), Java Beans (opt-in flags), default
  values and `None` for missing fields (opt-in flags), recursive types (with an `implicit` instance).
- User-provided implicit `Transformer`s / `PartialTransformer`s are used for nested fields automatically.

If something is missing the macro reports which target field / subtype had no source, e.g.:

```
Chimney can't derive transformation from ApiUser to User

User
  id: java.util.UUID - no accessor named id in source type ApiUser
```

## Scala 2 vs Scala 3

- Same DSL on both. Scala 3 imports use `*` (`dsl.*`) though `_` still compiles.
- Scope-wide flags: Scala 2 `implicit val cfg = TransformerConfiguration.default.enableDefaultValues`; Scala 3 needs
  `transparent inline given TransformerConfiguration[?] = TransformerConfiguration.default.enableDefaultValues`
  (an `implicit` without a type is an error in Scala 3).
- `given`s with semi-automatic instances work on Scala 3.7+ without the "Ambiguous given instances" error that
  affected Chimney 1.x.
- Scala 2.13 code can transform Scala 3-compiled case classes and vice versa (except Scala 3 `enum`s read by 2.13
  macros).

## Which skill next

| Task | Skill |
|---|---|
| Total transformations: renames, constants, computed fields, sealed/enum mapping, nested paths, fallbacks, constructors | `chimney-transformations` |
| Validation, parsing, smart constructors, `partial.Result`, error paths, fail-fast | `chimney-partial-transformations` |
| Updating values with `Patcher` (`Option`/`Either`/collection patch semantics) | `chimney-patching` |
| Flags, `TransformerConfiguration`, `-Xmacro-settings`, auto vs semi vs inlined derivation, derivation policy | `chimney-flags-and-derivation` |
| Recipes: JSON naming, enums as `String`, lens-like updates, newtypes, Protobuf | `chimney-cookbook` |
| Cats, ScalaPB, Java types, refined/newtype libraries | `chimney-integrations` |
| Your own optional/collection/wrapper types (`integrations.*`, macro extensions) | `chimney-custom-integration` |
| Compile errors, recursion, debug logging, timeouts | `chimney-troubleshooting` |
| Upgrading from 1.x / 0.x, or coming from Automapper / Henkan / Ducktape | `chimney-migration` |

## Gotchas

- **`StackOverflowError` / `NullPointerException` at runtime from a hand-written instance** like
  `implicit val t: Transformer[Foo, Bar] = foo => foo.transformInto[Bar]` - the implicit summons itself. Use
  `Transformer.derive[Foo, Bar]` or `Transformer.define[Foo, Bar]...buildTransformer`, which do not look up an
  implicit for the top-level type (only for nested ones).
- **Recursive types fail with `into[...].transform` / `transformInto`** - inlined code cannot expand unbounded
  nesting; define `implicit val t: Transformer[Foo, Bar] = Transformer.derive[Foo, Bar]` first.
- **`object auto is not a member of package io.scalaland.chimney`** - 1.x import; remove it (see `chimney-migration`).
- **Unresolved `chimney-java-collections:2.x` / `import io.scalaland.chimney.javacollections._`** - not needed in 2.x;
  drop both.
- **`result type of implicit definition needs to be given explicitly`** (Scala 3) on a `TransformerConfiguration` -
  use the `transparent inline given TransformerConfiguration[?]` form above.
- **Old Scala 3 / JDK** - "Forward incompatible TASTy file" or class-version errors mean the compiler is older than
  3.9.0 or the JDK is too old (JDK 17+ for Scala 3); stay on Chimney 1.x or upgrade.
- **Chimney is not a parser or validator.** It converts typed values; parse raw input with a JSON/IDL library first,
  and model validation with newtypes / smart constructors so `PartialTransformer` can find them.

Docs: [Quick start](https://chimney.readthedocs.io/en/2.1.2/quickstart/),
[Cheat sheet](https://chimney.readthedocs.io/en/2.1.2/cheatsheet/),
[Supported transformations](https://chimney.readthedocs.io/en/2.1.2/supported-transformations/),
[Supported patching](https://chimney.readthedocs.io/en/2.1.2/supported-patching/).
