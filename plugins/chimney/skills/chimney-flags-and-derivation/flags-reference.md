# Chimney 2.1.2 flag reference

Verified against the 2.1.2 sources (`TransformerTargetFlagsDsl`, `TransformerSourceFlagsDsl`, `TransformerFlagsDsl`,
`PatcherPatchedValueFlagsDsl`, and the `-Xmacro-settings` parsers in the derivation `Configurations`).

Columns:

- **Scope** - where the flag can be narrowed: `target` = `.withTargetFlag(_.toPath)`, `source` =
  `.withSourceFlag(_.fromPath)`, `patched` = `.withPatchedValueFlag(_.objPath)`, `global` = only for the whole
  derivation.
- **Setting** - the `-Xmacro-settings:` value; `-` means the flag can only be set in code.

All transformer flags work on `.into[T]` / `.intoPartial[T]`, `Transformer.define` / `PartialTransformer.define` /
`Transformer.definePartial`, `Iso.define` / `Codec.define`, and `TransformerConfiguration.default`.

## Transformer flags (setting prefix `chimney.transformer.`)

| Enable / disable in DSL | Setting | Default | Scope | Effect |
|---|---|---|---|---|
| `.enableMethodAccessors` / `.disableMethodAccessors` | `MethodAccessors=true/false` | off | target | read source values from parameterless `def`s |
| `.enableInheritedAccessors` / `.disableInheritedAccessors` | `InheritedAccessors=true/false` | off | target | read inherited `val`s / `def`s |
| `.enableBeanGetters` / `.disableBeanGetters` | `BeanGetters=true/false` | off | target | read `getX()` / `isX()` getters |
| `.enableBeanSetters` / `.disableBeanSetters` | `BeanSetters=true/false` | off | target | write through `setX(...)` setters |
| `.enableIgnoreUnmatchedBeanSetters` / `.disableIgnoreUnmatchedBeanSetters` | `BeanSettersIgnoreUnmatched=true/false` | off | target | skip setters with no matching source |
| `.enableNonUnitBeanSetters` / `.disableNonUnitBeanSetters` | `NonUnitBeanSetters=true/false` | off | target | also use setters returning non-`Unit` |
| `.enableDefaultValues` / `.disableDefaultValues` | `DefaultValues=true/false` | off | target | fall back to constructor default values |
| `.enableDefaultValueOfType[T]` / `.disableDefaultValueOfType[T]` | - | off | target | default values only for fields of type `T` |
| `.enableOptionDefaultsToNone` / `.disableOptionDefaultsToNone` | `OptionDefaultsToNone=true/false` | off | target | missing `Option` fields become `None` |
| `.enablePartialUnwrapsOption` / `.disablePartialUnwrapsOption` | `PartialUnwrapsOption=true/false` | **on** | target | partial transformations unwrap `Option[A]` into `A` (failing on `None`) |
| `.enableNonAnyValWrappers` / `.disableNonAnyValWrappers` | `NonAnyValWrappers=true/false` | off | target | treat single-field non-`AnyVal` classes as wrappers |
| `.enableTypeConstraintEvidence` / `.disableTypeConstraintEvidence` | `TypeConstraintEvidence=true/false` | off | target | use `=:=` / `<:<` evidence in scope as conversions |
| `.enableImplicitConversions` / `.disableImplicitConversions` | `ImplicitConversions=true/false` | off | target | use implicit conversions in scope |
| `.enableImplicitConflictResolution(PreferTotalTransformer)` / `(PreferPartialTransformer)` / `.disableImplicitConflictResolution` | `ImplicitConflictResolution=PreferTotalTransformer` / `PreferPartialTransformer` / `none` | none | target | pick one when both an implicit `Transformer` and `PartialTransformer` exist |
| `.enableOptionFallbackMerge(SourceOrElseFallback)` / `(FallbackOrElseSource)` / `.disableOptionFallbackMerge` | `OptionFallbackMerge=SourceOrElseFallback` / `FallbackOrElseSource` / `none` | none | target | merge `Option` with `withFallback` values using `orElse` |
| `.enableEitherFallbackMerge(SourceOrElseFallback)` / `(FallbackOrElseSource)` / `.disableEitherFallbackMerge` | `EitherFallbackMerge=...` (same values) | none | target | merge `Either` with fallback using `orElse` |
| `.enableCollectionFallbackMerge(SourceAppendFallback)` / `(FallbackAppendSource)` / `.disableCollectionFallbackMerge` | `CollectionFallbackMerge=SourceAppendFallback` / `FallbackAppendSource` / `none` | none | target | merge collections with fallback using `++` |
| `.enableCustomFieldNameComparison(cmp)` / `.disableCustomFieldNameComparison` | - | `BeanAware` | target (applies to all fields under the path) | field-name matching predicate |
| `.enableUnusedFieldPolicyCheck(FailOnIgnoredSourceVal)` / `.disableUnusedFieldPolicyCheck` | `UnusedFieldPolicy=FailOnIgnoredSourceVal` / `none` | none | target | fail when a source field is silently unused |
| `.enableCustomSubtypeNameComparison(cmp)` / `.disableCustomSubtypeNameComparison` | - | `StrictEquality` | source (applies to all subtypes under the path) | subtype-name matching predicate |
| `.enableUnmatchedSubtypePolicyCheck(FailOnUnmatchedTargetSubtype)` / `.disableUnmatchedSubtypePolicyCheck` | `UnmatchedSubtypePolicy=FailOnUnmatchedTargetSubtype` / `none` | none | source | fail when a target subtype is never produced |
| `.enableMacrosLogging` / `.disableMacrosLogging` | `MacrosLogging=true/false` | off | global | print derivation log and generated code |

Argument values (`PreferTotalTransformer`, `SourceOrElseFallback`, `FailOnIgnoredSourceVal`, ...) and
`TransformedNamesComparison` are in `io.scalaland.chimney.dsl`, so `import io.scalaland.chimney.dsl._` brings them in.
Built-in comparisons: `TransformedNamesComparison.BeanAware`, `StrictEquality`, `CaseInsensitiveEquality`,
`CamelSnakeCaseEquality`, and the base class `IgnorePrefix("Prefix")` to extend with a `case object`. A custom
comparison must be a top-level (or object-nested) `object` compiled in an earlier module than its use.

Note: the cookbook/cheatsheet tables before 2.1.2 spelled two of these wrongly - the real methods are
`.enableIgnoreUnmatchedBeanSetters` (not `.enableBeanSettersIgnoreUnmatched`) and
`.enableUnmatchedSubtypePolicyCheck(...)` (not `.enableUnmatchedSubtypePolicy(...)`). The setting names in the tables
are correct.

## Patcher flags (setting prefix `chimney.patcher.`)

Available on `.using(patch)`, `Patcher.define`, and `PatcherConfiguration.default`.

| Enable / disable in DSL | Setting | Default | Scope | Effect |
|---|---|---|---|---|
| `.ignoreRedundantPatcherFields` / `.failRedundantPatcherFields` | `IgnoreRedundantPatcherFields=true/false` | fail | patched | allow patch fields with no counterpart in the patched type |
| `.ignoreNoneInPatch` / `.clearOnNoneInPatch` | `IgnoreNoneInPatch=true/false` | clear | patched | `None` in patch keeps the old `Option` value |
| `.ignoreLeftInPatch` / `.useLeftOnLeftInPatch` | `IgnoreLeftInPatch=true/false` | use Left | patched | `Left` in patch keeps the old `Either` value |
| `.appendCollectionInPatch` / `.overrideCollectionInPatch` | `AppendCollectionInPatch=true/false` | override | patched | append patch collection to the old one |
| `.enableMacrosLogging` / `.disableMacrosLogging` | `MacrosLogging=true/false` | off | global | print derivation log and generated code |

## Settings without a DSL counterpart

| Setting | Default | Effect |
|---|---|---|
| `chimney.SuppressWarnings=w1;w2` / `none` | `org.wartremover.warts.All;all` | `@SuppressWarnings(Array(...))` on generated code (WartRemover, Scapegoat); `none` = no annotation |
| `chimney.nowarn=true` / `msg` / `none` | none | `@nowarn` / `@nowarn("msg")` on generated code |
| `chimney.logDerivation=true` | off | log every Chimney macro (transformers and patchers); same as `import io.scalaland.chimney.debug._` in a file |
| `chimney.timeout=30s` | 10 minutes | per-expansion timeout; formats `30` (seconds), `30s`, `5000ms`, `1m` |
| `chimney.policy.enabled=opt-in` / `always-allowed` | `always-allowed` | derivation policy (aliases: `optin`; `always-allow`, `always`, `allowed`); unknown value warns and means `always-allowed` |
| `chimney.policy.allowedScopes=a.b;c.D` | none | packages / objects / classes allowed to derive; separate with `;` or `|`, never `,` |
| `chimney.policy.optInByImport=true/false` | `true` | whether `import io.scalaland.chimney.policy.allowDerivationForChimney` also allows derivation |
| `hearth.mioBenchmarkScopes=true` + `hearth.mioBenchmarkFlameGraphDir=/path` | off | per-expansion `.speedscope.json` flame graphs (see `chimney-troubleshooting`) |

Unknown or misspelled keys are ignored silently. A boolean setting with a value other than `true`/`false` makes
`toBoolean` throw inside the macro, so keep the values exact.
