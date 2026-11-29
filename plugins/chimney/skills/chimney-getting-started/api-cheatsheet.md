# Chimney 2.1.1 API cheat sheet

Condensed from <https://chimney.readthedocs.io/en/2.1.1/cheatsheet/>, with method names checked against the 2.1.1
sources (where the docs page used older names, the source name is given). Assumes `import io.scalaland.chimney.dsl._`
plus `import io.scalaland.chimney.{Transformer, PartialTransformer, Patcher}` for `derive` / `define`.

## Imports

| Import | Provides |
|---|---|
| `io.scalaland.chimney.dsl._` | everything below from `syntax._` + `inlined._` (recommended) |
| `io.scalaland.chimney.syntax._` | `transformInto`, `transformIntoPartial`, `patchUsing` (summon or derive the type class) |
| `io.scalaland.chimney.inlined._` | `into`, `intoPartial`, `using` (customizable, inlined code) |
| `io.scalaland.chimney.partial` | `partial.Result`, `partial.Result.Errors`, `partial.Path`, `partial.PathElement`, `partial.ErrorMessage` |
| `io.scalaland.chimney.partial.syntax._` | `.asResult` (`Option`, `Either[String, _]`, `Try`, ...; `Validated` with `chimney-cats`), `.orStringAsResult` |
| `io.scalaland.chimney.debug._` | logs every Chimney derivation in the file (same as `-Xmacro-settings:chimney.logDerivation=true`) |
| `io.scalaland.chimney.policy.allowDerivationForChimney` | opt-in import when the derivation policy is `opt-in` |
| `io.scalaland.chimney.cats._` | `chimney-cats`: `asValidated`, `asValidatedNel`, ... and Cats instances |
| `io.scalaland.chimney.protobufs._` | `chimney-protobufs`: empty `oneof`, `UnrecognizedEnum` and `UnknownFieldSet` helpers (well-known types such as `Duration`, `Empty`, `Timestamp` need no import) |

There is no `io.scalaland.chimney.auto._` in 2.x.

## Entry points

| Syntax | Behaviour |
|---|---|
| `src.transformInto[To]` | use an implicit `Transformer[From, To]` or derive one |
| `src.into[To].transform` | use an implicit if present, else inline the conversion (no `Transformer` allocated) |
| `src.into[To].<overrides/flags>.transform` | inline conversion with customizations (implicit for the top level ignored) |
| `Transformer.derive[From, To]` | new instance, defaults; implicits used only for nested types |
| `Transformer.define[From, To].<overrides/flags>.buildTransformer` | new customized instance |
| `src.transformIntoPartial[To]` / `(failFast = true)` | implicit `PartialTransformer`, else implicit `Transformer`, else derive |
| `src.intoPartial[To]...transform` / `.transformFailFast` | inlined partial conversion |
| `PartialTransformer.derive[From, To]` / `PartialTransformer.define[From, To]...buildTransformer` | partial instances |
| `obj.patchUsing(patch)` / `obj.using(patch)...patch` | patching |
| `Patcher.derive[A, Patch]` / `Patcher.define[A, Patch]...buildPatcher` | patcher instances |
| `Codec.derive[Domain, Dto]` / `Codec.define[Domain, Dto]...buildCodec` | `Transformer` + `PartialTransformer` pair |
| `Iso.derive[A, B]` / `Iso.define[A, B]...buildIso` | two `Transformer`s |

Hand-written instances: `Transformer[From, To]` is a SAM (`implicit val t: Transformer[A, B] = a => ...`);
`PartialTransformer[From, To](f: From => partial.Result[To])`, `PartialTransformer.fromFunction(f)`,
`PartialTransformer.liftTotal(transformer)`. Combinators: `Transformer#map/contramap`,
`PartialTransformer#map/mapPartial/contramap/contramapPartial`, `Codec#imapDomain/imapDto`, `Iso#imapFirst/imapSecond`.

## Path selectors (inside overrides)

`_.field.nested`, `_._1` (tuples), `_.matchingSome` (`Option` and other optionals), `_.matchingLeft`,
`_.matchingRight`, `_.matching[Subtype]`, `_.everyItem` (collections), `_.everyMapKey`, `_.everyMapValue`.
Combine freely, e.g. `_.paymentMethods.everyItem.matching[PayPal].email`.

## Transformer / PartialTransformer overrides

| Override | Effect |
|---|---|
| `.withFieldConst(_.to, value)` / `.withFieldConstPartial(_.to, result)` | constant for a target field |
| `.withFieldComputed(_.to, src => ...)` / `.withFieldComputedPartial(...)` | computed from the whole source |
| `.withFieldComputedFrom(_.from)(_.to, from => ...)` / `.withFieldComputedPartialFrom(...)` | computed from a source field |
| `.withFieldRenamed(_.from, _.to)` | take the value from a differently named field (also `_.matching[A]`, `_.matching[B]` for subtypes) |
| `.withFieldUnused(_.from)` | silence the unused-field policy for this source field |
| `.withSealedSubtypeHandled[Sub](sub => ...)` / `.withEnumCaseHandled[Sub](...)` (+ `Partial`) | handle a source subtype manually |
| `.withSealedSubtypeRenamed[FromSub, ToSub]` / `.withEnumCaseRenamed[FromSub, ToSub]` | map subtype to a differently named subtype |
| `.withSealedSubtypeUnmatched[ToSub]` / `.withEnumCaseUnmatched[ToSub]` | silence the unmatched-subtype policy |
| `.withFallback(value)` / `.withFallbackFrom(_.from)(value)` | take missing fields from another value (merging) |
| `.withConstructor(f)` / `.withConstructorTo(_.to)(f)` | build the target with a given function (its parameter names are matched) |
| `.withConstructorPartial(f)` / `.withConstructorPartialTo(...)` / `.withConstructorEither(f)` / `.withConstructorEitherTo(...)` | constructor returning `partial.Result` / `Either[String, _]` |

Overrides chain; any override on a type disables implicit lookup for that type.

## Transformer flags

Per derivation (`.enableX` on `into`/`intoPartial`/`define`), per scope (`implicit val cfg =
TransformerConfiguration.default.enableX` in Scala 2; `transparent inline given TransformerConfiguration[?] = ...` in
Scala 3), or project-wide via `-Xmacro-settings:chimney.transformer.<Flag>=true` (see
`chimney-flags-and-derivation`). Restrict a flag to a part of the value with `.withTargetFlag(_.to).enableX` /
`.withSourceFlag(_.from).enableX`.

| Enable (disable = `disable...`) | Default | Effect |
|---|---|---|
| `enableMethodAccessors` | off | read source values from `def`s |
| `enableInheritedAccessors` | off | read inherited `val`s / `def`s |
| `enableBeanGetters` / `enableBeanSetters` | off | Java Bean `getX`/`isX`, `setX` |
| `enableIgnoreUnmatchedBeanSetters` | off | skip setters with no source (docs cheat sheet calls it `enableBeanSettersIgnoreUnmatched`) |
| `enableNonUnitBeanSetters` | off | allow setters returning non-`Unit` |
| `enableDefaultValues` / `enableDefaultValueOfType[T]` | off | use constructor defaults for missing fields |
| `enableOptionDefaultsToNone` | off | `None` for missing `Option` fields |
| `enableNonAnyValWrappers` | off | treat single-field non-`AnyVal` classes as wrappers |
| `enablePartialUnwrapsOption` | **on** | partial transformations unwrap `Option` (empty -> error) |
| `enableOptionFallbackMerge(SourceOrElseFallback \| FallbackOrElseSource)` | off | merge `Option`s from `withFallback` |
| `enableEitherFallbackMerge(SourceOrElseFallback \| FallbackOrElseSource)` | off | merge `Either`s |
| `enableCollectionFallbackMerge(SourceAppendFallback \| FallbackAppendSource)` | off | concatenate collections |
| `enableUnusedFieldPolicyCheck(FailOnIgnoredSourceVal)` | off | fail when a source field is unused |
| `enableUnmatchedSubtypePolicyCheck(FailOnUnmatchedTargetSubtype)` | off | fail when a target subtype is never produced (docs cheat sheet: `enableUnmatchedSubtypePolicy`) |
| `enableImplicitConflictResolution(PreferTotalTransformer \| PreferPartialTransformer)` | off | pick when both implicits exist |
| `enableCustomFieldNameComparison(TransformedNamesComparison.X)` / `enableCustomSubtypeNameComparison(...)` | off | `StrictEquality`, `BeanAware`, `CaseInsensitiveEquality`, `CamelSnakeCaseEquality` |
| `enableImplicitConversions`, `enableTypeConstraintEvidence` | off | use implicit conversions / `<:<`, `=:=` evidence |
| `enableMacrosLogging` | off | print derivation log and generated code |

Strategy/policy values live in `io.scalaland.chimney.dsl` (`SourceOrElseFallback`, `FailOnIgnoredSourceVal`,
`PreferTotalTransformer`, `TransformedNamesComparison`, ...).

## Patcher overrides and flags

| Override | Effect |
|---|---|
| `.withFieldConst(_.aField, value)` | set a field of the patched value |
| `.withFieldComputed(_.aField, patch => ...)` | compute from the patch |
| `.withFieldComputedFrom(_.patchField)(_.aField, f)` | compute from one patch field |
| `.withFieldIgnored(_.patchField)` | ignore a patch field |

| Flag (opposite) | Default | Effect |
|---|---|---|
| `ignoreRedundantPatcherFields` (`failRedundantPatcherFields`) | fail | patch fields absent in the target are allowed |
| `ignoreNoneInPatch` (`clearOnNoneInPatch`) | clear | `None` in patch means "keep" instead of "set to `None`" |
| `ignoreLeftInPatch` (`useLeftOnLeftInPatch`) | use | `Left` means "keep" |
| `appendCollectionInPatch` (`overrideCollectionInPatch`) | override | append collections instead of replacing |
| `enableMacrosLogging` | off | debug log |

Scope-wide: `PatcherConfiguration.default.ignoreNoneInPatch`, project-wide `-Xmacro-settings:chimney.patcher.<Flag>=...`.

## `partial.Result`

- Build: `partial.Result.fromValue`, `fromEmpty`, `fromOption`, `fromOptionOrString`, `fromEither`, `fromEitherString`,
  `fromTry`, `fromCatching`, `fromCatchingNonFatal`, `fromErrorString`, `fromErrorStrings`, `fromPartialFunction`,
  `fromFunction`; or `value.asResult` with `partial.syntax._`.
- Read: `asOption`, `asEither`, `asErrorPathMessages`, `asErrorPathMessageStrings`, `asEitherErrorPathMessages`,
  `asEitherErrorPathMessageStrings`; with `chimney-cats`: `asValidated`, `asValidatedNel`, `asValidatedNec`, ...
- Error messages: `"empty value"` (from `None`), `"not defined at ..."`, your strings, thrown exceptions.

## Integration type classes (`io.scalaland.chimney.integrations`)

For your own types (details in `chimney-custom-integration`): `OptionalValue[Optional, Value]`,
`TotallyBuildIterable[Coll, A]` / `PartiallyBuildIterable[Coll, A]`, `TotallyBuildMap[Map, K, V]` /
`PartiallyBuildMap[Map, K, V]`, `TotalOuterTransformer[F[A], F[B], A, B]` /
`PartialOuterTransformer[F[A], F[B], A, B]`, `DefaultValue[A]`; plus `ChimneyMacroExtension` and Hearth
`StandardMacroExtension` for macro-level extensions. Integrations work with `Transformer`s, `PartialTransformer`s and
`Patcher`s and enable selectors such as `.matchingSome` / `.everyItem` on those types.
