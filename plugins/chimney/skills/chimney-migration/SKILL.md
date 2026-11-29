---
name: chimney-migration
description: >-
  Upgrading Chimney (io.scalaland:chimney) from 1.x to 2.x and from older 0.x lines (0.6 -> 0.7 default values,
  0.7 -> 0.8 TransformerF -> PartialTransformer, enableUnsafeOption, Transformer.AutoDerived, 0.8 -> 1.0
  withCoproductInstance, toPartialResult -> asResult), and moving to Chimney from Scala Automapper (automap,
  generateMapping, dynamicallyTo), Henkan (to[B]().set, validate, toOptional) or Ducktape (to, into.transform,
  Field.const / Field.computed / Field.default / Field.fallbackToNone / Case.const, via, intoVia,
  Transformer.Fallible, Mode.FailFast, fallibleTo). Covers the removed io.scalaland.chimney.auto._ (replaced by
  the derivation policy), removed chimney-java-collections and javacollections._, cats.data collections moved to
  kindlings-cats-integration, chimney-protobufs implicits replaced by classpath extensions, Scala 3.9.0+ / JDK
  11+ / 17+ requirements, dropped Scala 2.12, orStringAsResult and withSealedSubtypeHandled. Use when bumping the
  Chimney version or replacing another mapping library.
license: Apache-2.0
metadata:
  library: chimney
  library-version: "2.1.1"
---

# Migrating to Chimney 2.x (and to Chimney from other libraries)

Version: written for Chimney 2.1.1. Check the version in the user's build (`build.sbt` / `build.mill` /
`project.scala` `//> using dep`); if it differs, prefer the docs for that version:
https://chimney.readthedocs.io/en/2.1.1/troubleshooting/ (replace `2.1.1` with the version used). Construct-by-
construct tables for Scala Automapper, Henkan and Ducktape are in [other-libraries.md](other-libraries.md).

## Before you start

- **Pin behaviour with tests first.** Mapping code is easy to break silently (a default value now used, a subtype
  matched differently). Keep or add tests for the conversions you care about before changing versions.
- **Upgrade in steps.** Each section below is one hop; on very old versions go 0.x -> latest 1.x first (that is also
  the last line for Scala 2.12 and Scala 3.3-3.8), get it green, then 1.x -> 2.x.
- Chimney's compile errors list every target field / subtype without a source; after an upgrade read them and add
  overrides or flags, do not guess.

## 1.x -> 2.x

### Platform requirements (check these first)

| | Chimney 1.x | Chimney 2.x |
|---|---|---|
| Scala 2 | 2.12, 2.13 | **2.13 only** (2.12 dropped) |
| Scala 3 | 3.3+ (LTS) | **3.9.0+** (artifacts are TASTy 28.9; older compilers cannot read them) |
| JDK (JVM) | 8+ | **11+** for Scala 2.13 artifacts, **17+** for Scala 3 artifacts |
| Macro engine | Chimney's own (`chimney-macro-commons`) | [Hearth](https://scala-hearth.readthedocs.io/) (transitive dependency) |

If the project cannot meet these, stay on the latest 1.x. Scala.js / Scala Native are unaffected by the JDK
requirement, but the JDK compiling the build is not.

### Build changes

```scala
// before (1.x)
libraryDependencies ++= Seq(
  "io.scalaland" %% "chimney"                  % "1.x.y",
  "io.scalaland" %% "chimney-java-collections" % "1.x.y", // REMOVE - not published for 2.x
  "io.scalaland" %% "chimney-cats"             % "1.x.y",
  "io.scalaland" %% "chimney-protobufs"        % "1.x.y"
)
// after (2.x)
libraryDependencies ++= Seq(
  "io.scalaland" %% "chimney"           % "2.1.1",
  "io.scalaland" %% "chimney-cats"      % "2.1.1",            // only if you use Validated / Cats instances
  "io.scalaland" %% "chimney-protobufs" % "2.1.1",            // only if you use ScalaPB
  "com.kubuszok" %% "kindlings-cats-integration" % "0.3.4"    // only if you convert cats.data collections
)
```

- **Drop `chimney-java-collections`** and every `import io.scalaland.chimney.javacollections._`: `java.util.Optional`,
  `java.util` collections / maps, `java.util.stream`s and boxed primitives are supported out of the box on the JVM.
  The module exists in the repository only as an unpublished test suite.
- `chimney-engine` (1.x, for reusing Chimney's derivation in other macro libraries) and `chimney-macro-commons` have
  no 2.x artifact; macro authors should use Hearth directly.
- `kindlings-cats-integration` 0.3.4 is the version Chimney 2.1.1 is tested with (the docs page says 0.3.2); keep one
  Hearth version on the classpath.

### Source changes

| 1.x | 2.x | Notes |
|---|---|---|
| `import io.scalaland.chimney.auto._` | delete it | Automatic derivation now comes from the `Transformer` / `PartialTransformer` / `Patcher` companions; `dsl._` keeps working |
| scoping auto-derivation by importing `auto._` only in some files | derivation policy: `-Xmacro-settings:chimney.policy.enabled=opt-in` + `chimney.policy.allowedScopes=com.acme.mappings;com.acme.Instances`, local opt-in `import io.scalaland.chimney.policy.allowDerivationForChimney` | Gates only structural (case class / sealed) derivation; separate scopes with `;` or `\|`, never `,`. See `chimney-flags-and-derivation` |
| `Transformer.AutoDerived[A, B]` / `PartialTransformer.AutoDerived` / `Patcher.AutoDerived` | `Transformer[A, B]` etc. | Old names remain as **type aliases**; the 1.x distinction ("user-provided vs auto-derived") is gone |
| `value.toPartialResult` (from `dsl._`) | `value.asResult` with `import io.scalaland.chimney.partial.syntax._` | Also covers `Option`, `Either[String, _]`, `Try`, `Validated` (with `chimney-cats`) |
| `value.toPartialResultOrString(...)` | `value.orStringAsResult(...)` | from `partial.syntax._` |
| `.withCoproductInstance[Sub](f)` | `.withSealedSubtypeHandled[Sub](f)` or `.withEnumCaseHandled[Sub](f)` | Removed in 2.x (deprecated since 1.0) |
| `.withCoproductInstancePartial[Sub](f)` | `.withSealedSubtypeHandledPartial[Sub](f)` / `.withEnumCaseHandledPartial[Sub](f)` | |
| `import io.scalaland.chimney.javacollections._` | delete it | Generic `javaEnumSet` / `javaEnumMap` over an abstract `E <: Enum[E]` need your own `integrations.TotallyBuildIterable` / `TotallyBuildMap` |
| `cats.data` collection support from `import io.scalaland.chimney.cats._` | add `kindlings-cats-integration` (classpath only, no import) | Empty input now fails with `"Cannot create <TypeName> from empty collection"`; `NonEmptySet` / `NonEmptyMap` need a `cats.Order` (1.x needed an `Ordering`) |
| `Traverse` / `~>`-based `F[A] => F[B]` outer transformers in `chimney-cats` | unchanged usage | Provided by a classpath macro extension in `chimney-cats` now (no named implicits to reference) |
| `Validated` <-> `partial.Result`, Cats instances (`import io.scalaland.chimney.cats._`) | unchanged | |
| `ProtobufTransformerImplicits` (trait) | `ProtobufsTransformerImplicits` | Only matters if you extended / referenced the trait |
| ScalaPB `wrappers.*Value`, `ByteString`, `Timestamp` <-> `Instant` implicits (`totalTransformerFromBoolValueToBoolean`, `totalTransformerFromTimestampToJavaInstantInstance`, ...) | nothing - keep `chimney-protobufs` on the classpath | Named implicits are gone; code referencing them by name must be deleted |
| `import io.scalaland.chimney.protobufs._` | still needed for empty `oneof`, `UnrecognizedEnum` and `DefaultValue[UnknownFieldSet]`; `Empty`, `Duration` and the other well-known types are handled by a classpath extension (the 2.1.1 migration docs wrongly say the import is needed for them) | |
| Scala 3.7 `Ambiguous given instances ... deriveAutomatic` workarounds (`summonInline`, `into[..].transform` instead of `transformInto`) | can be removed | 2.x resolves user `given`s without ambiguity |

New in 2.x that 1.x users may want: `import io.scalaland.chimney.debug._` or
`-Xmacro-settings:chimney.logDerivation=true` to log derivations without editing code, `-Xmacro-settings:chimney.timeout=30s`
derivation timeout (default 10 minutes), Hearth flame-graph profiling, `Codec#imapDomain` / `Iso#imapFirst`
adapters (see `chimney-troubleshooting`, `chimney-flags-and-derivation`).

### 1.x -> 2.x checklist

1. Confirm Scala 2.13 / Scala 3.9.0+ and JDK 11+ / 17+.
2. Bump `chimney`, `chimney-cats`, `chimney-protobufs` to the same 2.x version; remove `chimney-java-collections`
   (and `chimney-engine` if present); add `kindlings-cats-integration` if you convert `NonEmptyList`, `Chain`, ...
3. Search and fix: `grep -rnE 'chimney\.auto|javacollections|toPartialResult|withCoproductInstance|AutoDerived|ProtobufTransformerImplicits|totalTransformerFrom' src/`
   (`AutoDerived` can stay, it is an alias).
4. If you relied on selective `auto._` imports to forbid derivation elsewhere, configure the derivation policy.
5. Compile; read any "Chimney can't derive transformation" errors and fix them with overrides / flags.
6. Run the tests, especially for Cats non-empty collections (error message changed) and ScalaPB well-known types.

## Older upgrades (condensed)

Apply in order if starting below 1.0; full text in the
[2.1.1 troubleshooting page](https://chimney.readthedocs.io/en/2.1.1/troubleshooting/).

**0.8.x -> 1.0.0** - mostly source compatible, *not* binary compatible (recompile everything).
- `withCoproductInstance` deprecated -> `withSealedSubtypeHandled` / `withEnumCaseHandled` (removed in 2.x anyway).
- Setters: a `setX` method must again return `Unit` to be treated as a Bean setter; non-`Unit` setters need
  `.enableNonUnitBeanSetters`.
- `validated.toPartialResult` (Cats) -> `validated.asResult` (`import io.scalaland.chimney.partial.syntax._`, the
  `AsResult[F]` type class).
- Code using `internal` packages, selective implicit imports, or `JavaFactories` / `JavaIterables` must be revisited.

**0.7.x -> 0.8.0** - first API cleanup, several breaking changes.
- Lifted Transformers removed: `TransformerF[F, From, To]` -> `PartialTransformer[From, To]` (drop the `F` type
  argument and `TransformerFSupport` / `TransformerFErrorPathSupport` instances); `withFieldConstF` ->
  `withFieldConstPartial`, `withFieldComputedF` -> `withFieldComputedPartial`, etc.; values become
  `partial.Result[A]` (`partial.Result.fromOption`, `fromEither`, `fromTry`, ...); read results with `asOption`,
  `asEither`, `asErrorPathMessages`, or Cats `Validated`.
- `.enableUnsafeOption` removed: use `src.transformIntoPartial[To](failFast = true).asOption` (or handle the error)
  instead of throwing on `None`.
- `Transformer` split into `Transformer` (user-provided / semi-auto) and `Transformer.AutoDerived` (in 2.x merged
  again, the alias remains).
- Default values are used only when there is no source field and no other override (previously a buggy fallback
  also applied when the source field existed but could not be converted).

**0.6.x -> 0.7.0** - default values became opt-in: add `.enableDefaultValues` per transformation or
`implicit val cfg = TransformerConfiguration.default.enableDefaultValues` for a scope (Scala 3 form in
`chimney-flags-and-derivation`).

## Coming from another mapping library

Chimney's model in one paragraph: one extension method per job (`transformInto` / `transformIntoPartial` /
`patchUsing`), a fluent builder for customizations (`into[B].withFieldX(...).enableY.transform`), typed path
selectors (`_.a.b`, `.matchingSome`, `.everyItem`, `.matching[Sub]`), implicit `Transformer`s for reuse and nested
types, and a single failure type `partial.Result` (accumulating or fail-fast chosen at runtime, with field paths).
Things other libraries do implicitly - filling defaults, `None`s, empty collections - are **opt-in flags** in
Chimney.

| You used | Typical Chimney replacement |
|---|---|
| Scala Automapper `automap(a).to[B]` / `generateMapping[A, B]` / `dynamicallyTo[B](f = ...)` | `a.transformInto[B]` / `Transformer.derive[A, B]` / `a.into[B].withFieldRenamed(...).withFieldConst(...).transform` |
| Henkan `a.to[B]()` / `.to[B].set(f = v)` / `validate(m).to[B]` | `a.transformInto[B]` (+ `.enableDefaultValues`) / `a.into[B].withFieldConst(_.f, v).transform` / `m.transformIntoPartial[B]` |
| Ducktape `a.to[B]` / `a.into[B].transform(Field.const(_.f, v))` / `a.fallibleTo[B]` | `a.transformInto[B]` / `a.into[B].withFieldConst(_.f, v).transform` / `a.transformIntoPartial[B]` |

The snippets in [other-libraries.md](other-libraries.md) mark which code is the **other library's syntax** and which
is Chimney's; never paste the former into a Chimney project. Comparisons were made by the Chimney docs against Scala
Automapper 0.7.0, Henkan 0.6.5 and Ducktape 0.2.9.

## Gotchas

- **`object auto is not a member of package io.scalaland.chimney`** - 1.x import; delete it.
- **`not found: object javacollections`** / unresolved `chimney-java-collections:2.x` - drop the import and the
  dependency; Java types work without them.
- **`value toPartialResult is not a member`** - use `.asResult` with `import io.scalaland.chimney.partial.syntax._`.
- **`value withCoproductInstance is not a member`** - rename to `withSealedSubtypeHandled` / `withEnumCaseHandled`.
- **`NonEmptyList` / `Chain` fields stop compiling after the upgrade** - add `kindlings-cats-integration`; for
  `NonEmptySet` / `NonEmptyMap` also have a `cats.Order` in scope; converting *into* non-empty types needs a
  `PartialTransformer`.
- **"Forward incompatible TASTy file" / `UnsupportedClassVersionError`** - Scala 3 compiler older than 3.9.0 or JDK
  older than 17 (11 for Scala 2.13).
- **Derivation suddenly allowed everywhere** after deleting `auto._` - that is the 2.x default; enable the derivation
  policy if the team relied on the import as a guard.
- **Fields silently filled after moving from Automapper / Henkan / Ducktape** - only if you enabled
  `enableDefaultValues` / `enableOptionDefaultsToNone` globally; prefer enabling them per transformation or per nested
  target (`.withTargetFlag(_.nested).enableOptionDefaultsToNone`).
