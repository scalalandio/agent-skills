---
name: chimney-troubleshooting
description: >-
  Diagnosing Chimney (io.scalaland.chimney) compile errors, runtime surprises and slow derivation: reading
  "Chimney can't derive transformation from X to Y" ("no accessor named", "can't derive transformation from", "can't
  transform coproduct instance", "ambiguous implicits while resolving Chimney recursive transformation", "The path
  expression has to be a single chain of calls", "Structural derivation of ... is enabled only in the following
  scopes"), recursive types, StackOverflowError/NullPointerException from implicit Transformers calling themselves,
  stale sealed traits, Scala 3 "result type of implicit definition needs to be given explicitly", "Position.point on
  NoPosition" and -Xss64m, Scala 3.7 "Ambiguous given instances", debug logging (.enableMacrosLogging,
  io.scalaland.chimney.debug._, chimney.logDerivation), flame graphs, chimney.timeout, the 2.1.1 private enum
  regression (#998), Scala.js IRVersionNotSupportedException, bugs fixed in 2.1.x. Use when a Chimney derivation
  fails, misbehaves or is slow.
license: Apache-2.0
metadata:
  library: chimney
  library-version: "2.1.2"
---

# Troubleshooting Chimney

How to read Chimney's compile errors, fix the problems users hit most often, see what the macro did, and which
issues are bugs of a particular version.

Version: written for Chimney 2.1.2. Check the version in the user's build (`build.sbt` / `build.mill` /
`project.scala` `//> using dep`); if it differs, prefer the docs for that version:
<https://chimney.readthedocs.io/en/2.1.2/troubleshooting/> (replace 2.1.2 with the version used). If the user is
on 1.x, or upgrading from it, read `chimney-migration` first. Many 1.x problems (`auto._` imports, `AutoDerived`,
Scala 3.7 ambiguous givens) do not exist in 2.x.

## Reading a derivation error

A failed derivation reports **all** problems it found at once, grouped by target type (and by path when nested):

```text
Chimney can't derive transformation from domain.User to dto.User

dto.User
  id: java.util.UUID - no accessor named id in source type domain.User

dto.Address (transforming from: address into: address)
  zip: scala.Int - can't derive transformation from zip: java.lang.String in source type domain.Address

There are default values for zip, the constructor argument/setter in dto.Address. Consider using .enableDefaultValues or .enableDefaultValueOfType.

Consult https://chimney.readthedocs.io for usage examples.
```

- The header is `Chimney can't derive transformation from <From> to <To>`. For `Patcher`s it is
  `Chimney can't derive patching for <A> with patch type <Patch>`.
- `(transforming from: a.b into: c.d)` tells you where in a nested structure the problem is.
- Read the **hints** at the end. They name the flag to enable: `.enableMethodAccessors`, `.enableInheritedAccessors`,
  `.enableDefaultValues`, `.enableOptionDefaultsToNone`, `.enableDefaultValueOfType[T]` (before 2.1.2 the hint wrongly
  said `.enableDefaultValueForType`, which does not exist).
- When logging is on (see below), the derivation log is printed before the error.

The table of every error line, with causes and fixes, is in [error-messages.md](error-messages.md). The most common:

| Message fragment | Usual fix |
|---|---|
| `x: T - no accessor named x in source type S` | `.withFieldConst/Computed/Renamed(_.x, ...)`, enable defaults / `None` defaults, or `.enableMethodAccessors` (see `chimney-transformations`, `chimney-flags-and-derivation`) |
| `x: T - can't derive transformation from x: U in source type S` | the field types do not convert. Provide an implicit `Transformer[U, T]` / `PartialTransformer`, or use `withFieldComputed`. If `U` is `Option[T]`, use `transformIntoPartial` |
| `can't transform coproduct instance A to T` | add a matching subtype to `T`, or `.withSealedSubtypeHandled[A](...)` / `.withEnumCaseHandled...`, or use a `PartialTransformer` with `...HandledPartial` |
| `ambiguous implicits while resolving Chimney recursive transformation!` | both a `Transformer` and a `PartialTransformer` exist for a nested pair. Keep one, or use `.enableImplicitConflictResolution(PreferTotalTransformer)` / `(PreferPartialTransformer)` |
| `The path expression has to be a single chain of calls on the original input` | DSL selectors must be `_.a.b.c` (plus `.matching[T]`, `.matchingSome`, `.everyItem`, ...), not arbitrary code |
| `Structural derivation of ... is enabled only in the following scopes` / `is globally disabled` | the derivation policy is `opt-in` (`chimney.policy.*` macro settings). Derive in an allowed scope or `import io.scalaland.chimney.policy.allowDerivationForChimney` (see `chimney-flags-and-derivation`) |
| `macro expansion thrown StackOverflow ... Increase it with e.g. -Xss64m` | give the compiler JVM more stack (see below) |
| a Hearth timeout error naming the `Chimney` macro | raise `-Xmacro-settings:chimney.timeout=...` (see [Derivation timeout](#derivation-timeout)) |

## Gotchas

### Recursive types fail to compile

`foo.into[Bar].transform` / `transformInto` inline everything into one expression, and an unbounded recursive
structure cannot be inlined. Put a derived instance in implicit scope so that recursion becomes a method call:

```scala
implicit val foo2bar: Transformer[Foo, Bar] = Transformer.derive[Foo, Bar]
// or, with overrides:
implicit val foo2bar: Transformer[Foo, Bar] = Transformer.define[Foo, Bar].buildTransformer
```

The same applies to `PartialTransformer.derive` / `PartialTransformer.define[...].buildTransformer`.

### `StackOverflowError` / `NullPointerException` at runtime from an implicit `Transformer`

```scala
implicit val t: Transformer[Foo, Bar] = foo => foo.transformInto[Bar] // compiles to foo.transformInto(t)!
implicit val t: Transformer[Foo, Bar] = foo => foo.into[Bar].transform // uses t for the top level too
```

The instance summons itself. You get a `StackOverflowError`, or an NPE for patterns like
`implicitly[Transformer[Foo, Bar]]` inside its own definition. Very old versions failed instead with
`forward reference extends over definition of value t`. Fix it with `Transformer.derive[Foo, Bar]` /
`Transformer.define[Foo, Bar]...buildTransformer`. These do not look up an implicit for the **top-level** pair, but
still use implicits for nested fields, which is what makes recursion work. An `into[Bar]` that has overrides
(`withField*`, `withSealedSubtype*`, `withEnumCase*`, `withFallback*`, `withConstructor*`) does not summon the
implicit either.

### `sealed trait` changes are not seen after incremental compilation

Zinc sometimes caches stale `knownDirectSubclasses` data, so the macro sees an old set of subtypes. Run `clean` and
then `compile`. The library cannot fix this.

### Scala 3: "result type of implicit definition needs to be given explicitly"

`implicit def cfg = TransformerConfiguration.default.enableMacrosLogging` is fine on Scala 2 but rejected on Scala 3.
The flags live in the type, so do not ascribe a plain `TransformerConfiguration[?]` with `val`. Use:

```scala
transparent inline given TransformerConfiguration[?] = TransformerConfiguration.default.enableMacrosLogging
// Patchers: transparent inline given PatcherConfiguration[?] = PatcherConfiguration.default.enableMacrosLogging
```

### `java.lang.UnsupportedOperationException: Position.point on NoPosition` (Scala 2)

- Most often a stack overflow of the compiler JVM during deep derivation (scala/bug#10604), surfacing without a
  position. Increase the compiler's stack: `-Xss64m` in `.jvmopts` / `.sbtopts` (`-J-Xss64m`), `SBT_OPTS`, or the
  forked compiler options of Mill / scala-cli.
- With unused-definition warnings and macros: scala/bug#12895, fixed in Scala 2.13.14. Upgrade, or drop the unused
  reporting.
- With `-Xmacro-settings:chimney.nowarn=...` on Chimney **2.0.x / 2.1.0**: this was a Chimney bug, fixed in
  **2.1.1**. Upgrade.

### `Ambiguous given instances ... Transformer.AutoDerived` (Scala 3.7+) / "Given search preference ... will change" (3.6)

This affects Chimney **1.x** only, when a `given Transformer` exists in a companion and `.transformInto` is used.
Chimney 2.0.0+ fixes it, so upgrade. On 1.x, the workarounds are `.into[Bar].transform` (summoned inside the macro)
or an extension method that uses `summonInline[Transformer.AutoDerived[From, To]]`.

### Scala.js: `IRVersionNotSupportedException` when linking (2.1.2+)

Chimney 2.1.2 (and Hearth 0.4.6) Scala.js artifacts are compiled with Scala.js 1.23. An older linker cannot read
their IR and fails with `org.scalajs.ir.IRVersionNotSupportedException` ("... which cannot be read by this version
(1.22...)"). Upgrade `sbt-scalajs` to 1.23.0+ (scala-cli: `--js-version 1.23.0`, plus `--js-cli-version 1.23.0` if
its bundled Scala.js CLI is older).

### 2.1.1 regression: non-public Scala 3 enums (issue #998, fixed in 2.1.2)

Chimney **2.1.1** fails to derive transformations to and from **non-public Scala 3 `enum`s** (`private enum`,
`private[pkg] enum`), even at call sites that can see them. Hearth 0.4.4 started typing parameterless enum cases as
term references, whose visibility was checked as if the code were used everywhere. Chimney **2.1.2** (with Hearth
0.4.6) checks visibility at the call site, so upgrade. If the user cannot upgrade yet:

- make the enum public, or
- write the `Transformer` / `PartialTransformer` for the enum pair by hand with a `match`, in a place that can see the
  enum. Fields of that type in derived case classes then use it through implicit scope.

### Upgraded Cats / Java / protobuf code stopped compiling after moving to 2.x

The integrations changed in 2.0.0: Java support is built in, Cats collections moved to `kindlings-cats-integration`,
and well-known protobuf types work from the classpath. See `chimney-integrations`.

## Debugging macros

Turn on the derivation log to see which rules ran, which implicits were summoned or skipped, how constructors and
defaults were resolved, the final generated expression, and the time the derivation took. Three switches:

```scala
// 1. one transformation (also on Patchers: obj.using(patch).enableMacrosLogging.patch)
foo.into[Bar].enableDefaultValues.enableMacrosLogging.transform

// 2. every Chimney macro expanded in this file, without touching the transformations
import io.scalaland.chimney.debug._

// 3. the whole project, without code changes
scalacOptions += "-Xmacro-settings:chimney.logDerivation=true"
```

The older `-Xmacro-settings:chimney.transformer.MacrosLogging=true` and `chimney.patcher.MacrosLogging=true` still work
and enable logging for only one kind of macro. A scoped config also works:
`implicit val cfg = TransformerConfiguration.default.enableMacrosLogging` (Scala 2), or the `transparent inline given`
shown above (Scala 3).

How to read it: `Attempting expansion of rule X` / `Rule X decided to pass on to the next rule` show the rule chain.
For example, `Rule Implicit ... Configuration has defined overrides` explains why an implicit was **not** used.
`Resolved ... getters ... and ... constructor` shows the field matching, and `Derived final expression is:` shows the
generated code. The log format is not stable between versions, so do not assert on it.

Passing macro settings: sbt `scalacOptions += "-Xmacro-settings:k=v"`, Mill `def scalacOptions = Seq(...)`, scala-cli
`//> using option -Xmacro-settings:k=v`. Scala 3 splits a single `-Xmacro-settings` value on commas, so put each
setting in its own option and use `;` or `|` for list values (e.g. `chimney.policy.allowedScopes=a.b;c.d`).

## Profiling derivation with flame graphs

Chimney runs on Hearth, which can emit one flame graph per macro expansion:

```scala
scalacOptions ++= Seq(
  "-Xmacro-settings:hearth.mioBenchmarkScopes=true",
  "-Xmacro-settings:hearth.mioBenchmarkFlameGraphDir=/tmp/chimney-flamegraphs"
)
```

Open the generated `.speedscope.json` files at <https://www.speedscope.app/>. This is useful when one transformation
compiles noticeably slowly. The `Derivation took ... s` line of the debug log is a cheaper first check. For deeper
Hearth debugging tools, see the `hearth-debugging` skill of the `hearth` plugin.

## Derivation timeout

Every Chimney macro has a time budget, so a runaway derivation fails instead of hanging the compiler. The default is
**10 minutes**. To change it:

```scala
scalacOptions += "-Xmacro-settings:chimney.timeout=30s"   // formats: 30 (seconds), 30s, 5000ms, 1m
```

Invalid or non-positive values produce the warning `chimney.timeout: unrecognized format ...` /
`chimney.timeout: value must be positive ...` and fall back to the default. Unlike Kindlings, where the default is a
few seconds, Chimney's default should practically never fire on a healthy build. If it does, profile with the flame
graphs above.

## Other macro settings that affect warnings

| `-Xmacro-settings:...` | Effect |
|---|---|
| `chimney.SuppressWarnings=a;b` / `=none` | `@SuppressWarnings(Array("a", "b"))` on generated code (default `org.wartremover.warts.All` and `all`) / none |
| `chimney.nowarn=true` / `=msg` / `=none` | add `@nowarn` / `@nowarn("msg")` to generated code (default: none). Crashed on Scala 2 before 2.1.1 |

Since 2.1.1, unused parameters of generated code no longer trigger `-Wunused:params` warnings on Scala 2 (#966). On
2.0.x/2.1.0 these appeared as position-less, unsuppressible warnings with `-Wmacros:after` (e.g. from sbt-tpolecat).

## Bugs fixed in 2.1.x (worth upgrading for)

| Fixed in | Problem |
|---|---|
| 2.1.1 | Scala 3: `MyOpaque => Option[MyOpaque]` was unwrapped and re-wrapped through the smart constructor, or failed on Scala 3.8+ (`Option.apply(x: A \| Null)`) (#962) |
| 2.1.1 | Scala 2: unused generated-parameter warnings with `-Wunused:params` + `-Wmacros:after` (#966) |
| 2.1.1 | Scala 2: `chimney.nowarn` crashed the compiler with `Position.point on NoPosition`, and it replaced `@SuppressWarnings` instead of adding to it |
| 2.1.0 | `Patcher` with mismatched type aliases (#960, via the Hearth 0.4.3 bump; regression test added in 2.1.1) |
| 2.1.1 | `ChimneyMacroExtension` SPI made public for third-party integrations |
| 2.1.2 | non-public Scala 3 enums (#998), see above |
| 2.1.2 | `::` (non-empty `List`) not recognized as a collection, e.g. `::[A]` into `List[B]` did not compile (worked in 1.x) |
| 2.1.2 | Scala 3: a field whose type is a sealed trait / `enum` reached through an `export` alias crashed with `Expected at least one subtype pattern-match case` (#986) |
| 2.1.2 | the missing-default-value hint named the non-existent `.enableDefaultValueForType` |

If none of this helps, ask in [GitHub discussions](https://github.com/scalalandio/chimney/discussions) or file an
[issue](https://github.com/scalalandio/chimney/issues). Include the full error, the `enableMacrosLogging` output, the
Scala and Chimney versions, and a minimal reproduction (e.g. a scala-cli snippet).
