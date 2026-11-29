---
name: chimney-flags-and-derivation
description: >-
  Configuring Chimney derivation: shared flags with an implicit TransformerConfiguration / PatcherConfiguration
  (Scala 3 transparent inline given), project-wide -Xmacro-settings (chimney.transformer.*, chimney.patcher.*,
  chimney.SuppressWarnings, chimney.nowarn) in sbt / Mill / scala-cli, scoping a flag with withTargetFlag /
  withSourceFlag / withPatchedValueFlag, enableUnusedFieldPolicyCheck(FailOnIgnoredSourceVal) /
  enableUnmatchedSubtypePolicyCheck(FailOnUnmatchedTargetSubtype) with withFieldUnused / withSealedSubtypeUnmatched,
  replacing nested Transformers with paths (everyItem, matchingSome, withFieldComputedFrom), automatic vs
  semiautomatic vs inlined derivation (dsl._, syntax._, inlined._, Transformer.derive, removed auto._), performance,
  and the derivation policy (chimney.policy.enabled=opt-in, allowedScopes, allowDerivationForChimney). Use for the
  full flag list, "where do I put this flag", WartRemover warnings in generated code, or "Structural derivation of ...
  is enabled only in the following scopes".
license: Apache-2.0
metadata:
  library: chimney
  library-version: "2.1.1"
---

# Chimney flags and derivation modes

Flags switch optional behaviours of Chimney's macros on or off (default values, method accessors, Bean setters,
`None` handling in patches, ...). This skill covers *where* flags can be set and how derivation itself is triggered and
restricted. What each flag does in detail belongs to `chimney-transformations` / `chimney-partial-transformations` /
`chimney-patching`; the complete list is in [flags-reference.md](flags-reference.md).

Version: written for Chimney 2.1.1. Check the version in the user's build (`build.sbt` / `build.mill` /
`project.scala` `//> using dep`); if it differs, prefer the docs for that version:
<https://chimney.readthedocs.io/en/2.1.1/cookbook/> (replace 2.1.1 with the version used).

## Where a flag can be set

From the widest to the narrowest; a narrower setting overrides a wider one:

1. `-Xmacro-settings:chimney.transformer.<Flag>=...` / `chimney.patcher.<Flag>=...` - the whole compilation unit set.
2. An implicit `TransformerConfiguration` / `PatcherConfiguration` - every derivation in its implicit scope, including
   `transformInto` / `patchUsing` / `Transformer.derive`.
3. Flags on one derivation: `.into[T].enableX.transform`, `Transformer.define[A, B].enableX.buildTransformer`,
   `.using(patch).ignoreNoneInPatch.patch`, `Patcher.define[A, P]...buildPatcher`.
4. Flags on one path: `.withTargetFlag(_.field).enableX`, `.withSourceFlag(_.matching[Sub]).enableX`,
   `.withPatchedValueFlag(_.field).ignoreX`.

### Sharing flags in a scope

```scala
import io.scalaland.chimney.dsl._

// Scala 2
implicit val transformerCfg = TransformerConfiguration.default.enableMethodAccessors.enableMacrosLogging
implicit val patcherCfg = PatcherConfiguration.default.ignoreNoneInPatch.enableMacrosLogging

// Scala 3 - implicits need an explicit type; transparent inline keeps the precise inferred flags type
transparent inline given TransformerConfiguration[?] =
  TransformerConfiguration.default.enableMethodAccessors.enableMacrosLogging
transparent inline given PatcherConfiguration[?] =
  PatcherConfiguration.default.ignoreNoneInPatch.enableMacrosLogging
```

Do not annotate the Scala 2 `implicit val` with `TransformerConfiguration[_]`: the flags live in the type parameter,
so a widened type loses them.

Implicit-config flags are new *defaults* for derivations; they do not stop `.into[T].transform` from using an existing
implicit `Transformer`. Flags or overrides written directly on `.into[T]` / `.using(patch)` do: then the implicit is
skipped and code is generated (since 0.8.1).

### Project-wide flags with `-Xmacro-settings`

Transformer flags use the prefix `chimney.transformer.`, patcher flags `chimney.patcher.`; the key is the flag name
without `enable`/`disable` (exact names in [flags-reference.md](flags-reference.md)).

```scala
// build.sbt
scalacOptions ++= Seq(
  "-Xmacro-settings:chimney.transformer.DefaultValues=true",
  "-Xmacro-settings:chimney.transformer.UnusedFieldPolicy=FailOnIgnoredSourceVal",
  "-Xmacro-settings:chimney.patcher.IgnoreNoneInPatch=true"
)
```

```scala
// build.mill (Mill 0.12+; use T { ... } on 0.11)
def scalacOptions = Task { super.scalacOptions() ++ Seq("-Xmacro-settings:chimney.transformer.DefaultValues=true") }
```

```scala
// project.scala (scala-cli)
//> using options -Xmacro-settings:chimney.transformer.DefaultValues=true
```

Prefer one `-Xmacro-settings:` option per setting. The docs also allow `-Xmacro-settings:a,b`, but Chimney's own
sources note that Scala 3 splits that on commas while Scala 2 may keep `a,b` as one value, so commas are not portable. Settings apply to everything compiled with those options - in sbt
`scalacOptions` (unscoped) affects tests too; use `Compile / scalacOptions` for main only.

### Suppressing linter warnings in generated code

| Setting | Effect |
|---|---|
| `chimney.SuppressWarnings=warning1;warning2` | annotate generated code with `@SuppressWarnings(Array("warning1", "warning2"))` |
| `chimney.SuppressWarnings=none` | no `@SuppressWarnings` |
| `chimney.nowarn=msg` / `chimney.nowarn=true` / `chimney.nowarn=none` | `@nowarn("msg")` / `@nowarn` / nothing |

Default: `@SuppressWarnings(Array("org.wartremover.warts.All", "all"))` (WartRemover and Scapegoat) and no `@nowarn`.

## Scoping a flag to a field or subtype

```scala
case class User(id: Int, name: String, age: Option[Int])
case class User2ID(id: Int, name: String, age: Option[Int], extraID: Int = 0)

User(1, "Adam", None).into[User2ID]
  .withTargetFlag(_.extraID).enableDefaultValues // default values only for extraID
  .transform
```

- Flags deciding how a constructor argument / setter gets its value (accessors, getters, setters, default values,
  `Option` defaults, wrappers, fallback merges, unused-field policy, ...) take a **target** path:
  `.withTargetFlag(_.to.path)`.
- Flags deciding how a sealed / enum subtype is matched (subtype name comparison, unmatched-subtype policy) take a
  **source** path: `.withSourceFlag(_.from.path)`.
- `.enableCustomFieldNameComparison` / `.enableCustomSubtypeNameComparison` cannot target a single field/subtype: the
  comparator applies to *all* fields/subtypes under the given path (it also decides which fields a path matches).
- `.enableMacrosLogging` is global only.
- Patchers: `.withPatchedValueFlag(_.path).ignoreRedundantPatcherFields` etc. (path on the patched value).

## Checking for unused source fields / unmatched target subtypes

For "the mapping must be explicit" policies: fail compilation when a source field is dropped silently or a target
subtype is never produced, unless it is acknowledged.

```scala
case class User1(id: Int, name: String, age: Option[Int])
case class User2(id: Int, name: String)

User1(1, "Adam", None).into[User2]
  .withFieldUnused(_.age) // acknowledge the dropped field (source path)
  .enableUnusedFieldPolicyCheck(FailOnIgnoredSourceVal)
  .transform
// without withFieldUnused:
//   User2
//     FailOnIgnoredSourceVal policy check failed at _, offenders: age!

(RGB.Red: RGB).into[RGBA]
  .withSealedSubtypeUnmatched(_.matching[RGBA.Alpha.type]) // or .withEnumCaseUnmatched(...) (target path)
  .enableUnmatchedSubtypePolicyCheck(FailOnUnmatchedTargetSubtype)
  .transform
//   FailOnUnmatchedTargetSubtype policy check failed at _, offenders: RGBA.Alpha!
```

Usually enabled once via `TransformerConfiguration` or `-Xmacro-settings:chimney.transformer.UnusedFieldPolicy=FailOnIgnoredSourceVal`
/ `chimney.transformer.UnmatchedSubtypePolicy=FailOnUnmatchedTargetSubtype`. For patchers, an unused patch field is
already an error by default (see `chimney-patching`).

## Avoiding nested Transformers

Since 1.x the DSL reaches into nested values, so an intermediate `implicit Transformer` or a nested
`.into[...].transform` inside `withFieldComputed` is needed only when the instance is really reused.

| Old workaround | Replacement |
|---|---|
| `implicit val inner = Transformer.define[Foo, Bar].enableMethodAccessors.buildTransformer` | `.withTargetFlag(_.inner).enableMethodAccessors` |
| enabling default values for one nested type | `.withTargetFlag(_.inner.field).enableDefaultValues` or `.enableDefaultValueOfType[T]` |
| `.withFieldComputed(_.inner, o => o.inner.into[Bar].withFieldRenamed(_.a, _.b).transform)` | `.withFieldRenamed(_.inner.a, _.inner.b)` |
| `.withFieldComputed(_.inner, o => o.inner.into[Bar].withFieldConst(_.b, helper(o.inner2.a)).transform)` | `.withFieldComputedFrom(_.inner2.a)(_.inner.b, helper)` |
| `list.map(_.transformInto[Bar])` | `list.transformInto[Vector[Bar]]` (collection type can change too) |
| `implicit val foo2bar = Transformer.define[Foo, Bar].withFieldConst(_.b, "value")...` to customize list items | `.withFieldConst(_.values.everyItem.b, "value")` |

Path segments inside selectors: `.everyItem` (collections, arrays), `.everyMapKey` / `.everyMapValue` (maps),
`.matchingSome` (`Option`), `.matchingLeft` / `.matchingRight` (`Either`), `.matching[Subtype]` (sealed/enum).

## Automatic, semiautomatic and inlined derivation

Chimney's "automatic" derivation is not the slow kind known from circe/shapeless. In 2.x the derivation macro lives
in the type class companion (`Transformer.derive`, `PartialTransformer.derive`, `Patcher.derive` are implicit), and
when it looks for user implicits it ignores itself. So one macro expansion derives the whole tree (nested fields,
subtypes, collection items) as a single expression; implicits are only used where the user provided one, to override
the default.

| Mode | How | Result |
|---|---|---|
| automatic | `a.transformInto[B]`, `a.transformIntoPartial[B]`, `obj.patchUsing(p)` | summons a user implicit or derives one on the spot |
| semiautomatic | `implicit val t: Transformer[A, B] = Transformer.derive[A, B]` or `Transformer.define[A, B].<custom>.buildTransformer` (same for `PartialTransformer`, `Patcher.derive` / `Patcher.define...buildPatcher`, `Iso`, `Codec`) | a reusable instance |
| inlined | `a.into[B].<custom>.transform`, `a.intoPartial[B]...transform`, `obj.using(p)...patch` | expression generated at the call site, no type class allocated, `partial.Result` wrapping deferred |

Imports:

- `import io.scalaland.chimney.dsl._` - everything (recommended).
- `import io.scalaland.chimney.syntax._` - only the summoning extensions (`transformInto`, `transformIntoPartial`,
  `patchUsing`) and path helpers. In 2.x these still find the companion's derivation, because it is in implicit scope.
- `import io.scalaland.chimney.inlined._` - only `.into` / `.intoPartial` / `.using`.
- `import io.scalaland.chimney.auto._` - **removed in 2.0.0** (Scala 2.13 and 3). To restrict where automatic
  derivation may happen, use the derivation policy below.

Recommendations from the docs: keep using `dsl._`; for hot paths use inlined derivation for one-off conversions or
`Transformer.derive` / `define...buildTransformer` for reused instances. Do **not** wrap a derived instance in extra
layers like `locally { import auto._; Transformer.derive[A, B] }` (a 1.x habit that adds macro expansions).
`.enableMacrosLogging` shows the generated code, e.g. `new Bar(new Bar.Baz(foo.baz.a))` for nested case classes.

## Derivation policy: restricting where derivation may happen

A compile-time gate (since 2.0.0, same design as Kindlings' policy) for teams who want every mapping defined in
designated places.

```scala
// build.sbt
Compile / scalacOptions ++= Seq(
  "-Xmacro-settings:chimney.policy.enabled=opt-in",                                  // default: always-allowed
  "-Xmacro-settings:chimney.policy.allowedScopes=com.acme.mappings;com.acme.Instances", // ; or |, never ,
  "-Xmacro-settings:chimney.policy.optInByImport=true"                               // default: true
)
```

```scala
import io.scalaland.chimney.policy.allowDerivationForChimney // local opt-in (when optInByImport=true)
```

- Gated: only **structural** derivation - generating code for a case class (product) or a sealed hierarchy / enum,
  for `Transformer`, `PartialTransformer` and `Patcher`. Not gated: existing implicits, subtype upcasts, `Option`,
  `Either`, collections, maps, value classes.
- Scope match: an entry matches an enclosing package / object / class of the call site, prefix-aware
  (`com.acme.mappings` covers `com.acme.mappings.v2.X`; an object entry covers everything inside it).
- Checked once per macro expansion: if the outermost derivation is allowed, all nested structural derivations are too.
- Typical setup: define `implicit val`s with `Transformer.derive` / `define` in an allowed object, import or put them in
  companions, and use `transformInto` everywhere else (summoning an existing implicit is never gated).

Error when denied:

```text
Structural derivation of Chimney transformation from com.acme.A to com.acme.B is enabled only in the following scopes:
 - com.acme.mappings

Currently you are in the following scope: com.acme.web.Handler.

You are allowed to enable this derivation locally by adding the import:
import io.scalaland.chimney.policy.allowDerivationForChimney
```

With no `allowedScopes`: `Structural derivation of ... is globally disabled.`; the import hint is shown only when
`optInByImport=true`.

## Gotchas

- **Flag in `-Xmacro-settings` has no effect** - misspelled key (unknown keys are ignored silently), DSL name used
  instead of the setting name (`chimney.transformer.DefaultValues=true`, not `enableDefaultValues`), wrong prefix
  (`chimney.patcher.` for patcher flags), or several settings joined with commas on Scala 2.
- **Enum-valued settings** take exactly the names from [flags-reference.md](flags-reference.md) or `none`; an unknown
  value fails the macro with a `MatchError` instead of being ignored.
- **Scala 3: "result type of implicit definition needs to be given explicitly"** - write
  `transparent inline given TransformerConfiguration[?] = TransformerConfiguration.default...`.
- **Implicit `Transformer` used although I set flags in the config** - expected: config flags only affect
  derivations. Put the flag on `.into[T]` (which skips the implicit) or rebuild the implicit with the flag.
- **The docs' tables list `.enableBeanSettersIgnoreUnmatched` and `.enableUnmatchedSubtypePolicy(...)`** - these do
  not compile; the 2.1.1 methods are `.enableIgnoreUnmatchedBeanSetters` and
  `.enableUnmatchedSubtypePolicyCheck(FailOnUnmatchedTargetSubtype)`.
- **`object auto is not a member of package io.scalaland.chimney`** - `auto._` was removed in 2.0.0; delete the
  import (derivation comes from the companions) and use the derivation policy to restrict it.
- **Policy error in tests** - scopes are matched by package/object, not source set; use `Compile / scalacOptions`,
  list the test package, or import `allowDerivationForChimney` in tests.
- **Policy seems ignored** - `allowedScopes` separated with `,`, or the derivation is not structural (e.g.
  `List[A]` to `Vector[A]` with the same element type is never gated).
- **Custom name comparison "not found" / cannot be used by the macro** - the `TransformedNamesComparison` must be an
  `object` (top-level or inside an object) compiled in an earlier module; see `chimney-cookbook`.
- **Want debug output for all macros without code changes** - `-Xmacro-settings:chimney.logDerivation=true`, or
  `import io.scalaland.chimney.debug._` per file (see `chimney-troubleshooting`).
- **Huge derivation hits the time limit** - `-Xmacro-settings:chimney.timeout=...` (default 10 minutes).
