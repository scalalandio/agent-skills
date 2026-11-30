# Chimney 2.1.2 compile error messages

Texts copied from the 2.1.2 sources
([TransformerDerivationError.scala](https://github.com/scalalandio/chimney/blob/2.1.2/chimney/src/main/scala/io/scalaland/chimney/internal/compiletime/TransformerDerivationError.scala),
[PatcherDerivationError.scala](https://github.com/scalalandio/chimney/blob/2.1.2/chimney/src/main/scala/io/scalaland/chimney/internal/compiletime/PatcherDerivationError.scala),
[DerivationError.scala](https://github.com/scalalandio/chimney/blob/2.1.2/chimney/src/main/scala/io/scalaland/chimney/internal/compiletime/DerivationError.scala),
[DslDefinitions.scala](https://github.com/scalalandio/chimney/blob/2.1.2/chimney/src/main/scala/io/scalaland/chimney/internal/compiletime/dsl/DslDefinitions.scala)).
`<...>` marks interpolated parts. In a terminal some names are highlighted in magenta.

## Structure

```text
Chimney can't derive transformation from <From> to <To>        # or: Chimney can't derive patching for <A> with patch type <Patch>

<TargetType>[ (transforming from: <fromPath> into: <toPath>)]
  <one line per problem>
[hints]

Consult https://chimney.readthedocs.io for usage examples.
```

## Transformer errors

| Line | Cause | Fix |
|---|---|---|
| `<field>: <Type> - no accessor named <field> in source type <From>` | target constructor parameter has no source field with a matching name | `.withFieldConst` / `.withFieldComputed` / `.withFieldRenamed`. If the source has a method or inherited `val`, use the suggested `.enableMethodAccessors` / `.enableInheritedAccessors`. If the target has a default or is an `Option`, use `.enableDefaultValues` / `.enableOptionDefaultsToNone`. For a different naming convention, see `.enableCustomFieldNameComparison` (`chimney-flags-and-derivation`) |
| `<setter>(<name>: <Type>) - no accessor named <name> in source type <From>` | Java Bean target (`.enableBeanSetters`) with a setter that has no source | same as above, or `.enableIgnoreUnmatchedBeanSetters` |
| `<field>: <ToType> - can't derive transformation from <field>: <FromType> in source type <From>` | the names match but `FromType => ToType` cannot be derived (nested reason listed separately) | provide an implicit for the pair, use `withFieldComputed`, or decode `Option[T] => T` / smart constructors with `transformIntoPartial` |
| `field <field>: <To> has ambiguous matches in <From>: a, b` | several source fields match one target (e.g. with a case-insensitive comparator) | rename explicitly with `.withFieldRenamed`, or change the field name comparator |
| `field <name>: <To> could not resolve overrides since the current <comparator>: TransformedNamedComparison treats the following overrides as the same: ... making it ambiguous - change the field name comparator with .enableCustomFieldNameComparison to resolve the ambiguity` | two overrides collide under the field-name comparator | use a stricter comparator |
| `field <name>: computing from <path> is not allowed, try selecting only field names from <root> (<root>.field1.field2, etc)` (also `partial computing from`, `renaming from`) | the source selector in `withFieldComputedFrom` / `withFieldRenamed` goes through something other than fields | select only fields, or use `withFieldComputed` on the whole source |
| `can't transform coproduct instance <Subtype> to <To>` | a source subtype or enum case has no counterpart, matched by name, in the target | add the case, or `.withSealedSubtypeHandled[Subtype](...)` / `.withEnumCaseHandled[...]`. In partial transformations use `...HandledPartial(_ => partial.Result.fromEmpty)`. For ScalaPB `Empty` / `Unrecognized`, use `import io.scalaland.chimney.protobufs._` |
| `coproduct instance <Subtype> of <From> has ambiguous matches in <To>: A, B` | several target subtypes match the name | `.withSealedSubtypeRenamed` / handle the subtype explicitly |
| `source tuple <From> is of arity <n>, while target type <To> is of arity <m>; source should be at least as big as target!` | tuple-to-tuple with fewer source elements | add fallbacks (`withFallback`) or provide the missing elements |
| `ambiguous implicits while resolving Chimney recursive transformation!` followed by `PartialTransformer[A, B]: ...` / `Transformer[A, B]: ...` | both kinds of implicit exist for a nested pair in a partial derivation | remove one, or `.enableImplicitConflictResolution(PreferTotalTransformer)` / `(PreferPartialTransformer)`, or `withFieldComputed` / `withFieldComputedPartial` for that field |
| `derivation from <expr>: <From> to <To> is not supported in Chimney!` | no rule applies: abstract class, function, type without public constructor, ... | write the `Transformer` by hand or add an integration (`chimney-custom-integration`) |
| `<Policy> policy check failed at <path>, offenders: a, b!` (`FailOnIgnoredSourceVal`, `FailOnUnmatchedTargetSubtype`) | you enabled `.enableUnusedFieldPolicyCheck` / `.enableUnmatchedSubtypePolicyCheck` and some source fields or target subtypes were not used | use them, or mark them as expected to be unused or unmatched (see `chimney-flags-and-derivation`) |

## Hints appended after the lines

- `There are methods in <From> that might be used as accessors for <fields> in <To>. Consider using .enableMethodAccessors.`
- `There are inherited definitions in <From> that might be used as accessors for <fields> in <To>. Consider using .enableInheritedAccessors.`
- `There are default values for <fields> in <To>. Consider using .enableDefaultValues or .enableDefaultValueOfType.`
  Before 2.1.2 the hint said `.enableDefaultValueForType`, which does not exist; the DSL method is
  `.enableDefaultValueOfType[T]`.
- `There are default optional values available for <fields> in <To>. Consider using .enableOptionDefaultsToNone.`

## Patcher errors

| Line | Fix |
|---|---|
| `Patcher derivation not supported for <A> with patch type <Patch>` | `A` must be a case class (or a supported shape). Check that the patch is a product type |
| `Field named '<name>' not found in target patching type <A>!` | a patch field has no counterpart. Use `.ignoreRedundantPatcherFields`, or rename or override it (see `chimney-patching`) |

## DSL (selector) errors

| Line | Fix |
|---|---|
| `The path expression has to be a single chain of calls on the original input, got: <expr>` | selectors are lambdas like `_.a.b`, `_.matching[Sub].x`, `_.matchingSome`, `_.matchingLeft/Right`, `_.everyItem`, `_.everyMapKey/Value` |
| `... got operation other than value extraction: <node> in: <expr>` | no method calls with arguments or arithmetic inside selectors |
| `... got external identifier: <node> in: <expr>` | the selector must start from its own parameter, not a captured value |
| `Invalid selectors:` followed by two messages | both selectors of e.g. `withFieldRenamed` are invalid |
| `Expected function, instead got: <expr>: <Type>` | `withConstructor` / `withConstructorPartial` needs a function value (eta-expand a method: `Foo.apply _` / `Foo.apply(_, _)`) |

## Policy and environment errors

| Line | Fix |
|---|---|
| `Structural derivation of <name> is enabled only in the following scopes:` followed by ` - <scope>` and `Currently you are in the following scope: <scope>.` | derivation policy `opt-in`. Move the derivation, or add `import io.scalaland.chimney.policy.allowDerivationForChimney` when `optInByImport` is on (the message then says so) |
| `Structural derivation of <name> is globally disabled.` | `chimney.policy.enabled=opt-in` with no allowed scopes |
| `macro expansion thrown StackOverflow - usually it's a sign that JVM need larger Stack. Increase it with e.g. -Xss64m passed to JVM!` | raise the compiler JVM's stack (`-Xss64m`) |
| `macro expansion thrown exception!: <exception>` + stack trace | a bug or unsupported edge case. Re-run with logging and report it with a reproduction |
| `derivation failed because functionality <what> is not yet implemented!` | not supported yet. Write a manual instance |
| `Can't locate implicit TransformerConfiguration!` / `PatcherConfiguration!` | should not happen. Usually a broken or ambiguous custom configuration in scope (e.g. two `implicit` configs). Keep one per scope |
| warning `chimney.timeout: unrecognized format '<v>'. Expected formats: 30, 30s, 5000ms, 1m. Using default of 10m.` | fix the setting value |

## Errors that are not Chimney's

- `could not find implicit value for parameter transformer` at a `transformInto` call usually means the macro was
  not triggered. Check that `import io.scalaland.chimney.dsl._` (or `syntax._`) is in scope, and that no
  hand-written, incompatible `implicit` shadows the derivation.
- `result type of implicit definition needs to be given explicitly` (Scala 3) applies to `implicit def cfg = ...`.
  Use `transparent inline given TransformerConfiguration[?] = ...`.
- `Ambiguous given instances: ... deriveAutomatic in trait TransformerAutoDerivedCompanionPlatform` comes from Chimney
  1.x on Scala 3.7+. Upgrade to 2.x.
