# Coming to Chimney from Scala Automapper, Henkan and Ducktape

Condensed from "Coming from other type-mapping libraries" in
<https://chimney.readthedocs.io/en/2.1.1/troubleshooting/>. Comparisons there were made against Scala Automapper
0.7.0, Henkan 0.6.5 and Ducktape 0.2.9; newer versions of those libraries may differ.

**Read the tables carefully: the left column is the other library's syntax, NOT Chimney.** Only the right column
compiles with Chimney. All Chimney code assumes `import io.scalaland.chimney.dsl._` (Scala 3: `dsl.*`) and, for
`derive` / `define`, `import io.scalaland.chimney.{Transformer, PartialTransformer}`.

General mapping rules:

- Remove the other library's imports and dependency once a file is migrated; keep only one mapping library per file
  to avoid clashing extension methods (`to`, `into`, `transform` exist in several of them).
- Everything that another library fills "magically" for missing target fields is opt-in in Chimney:
  constructor defaults -> `.enableDefaultValues`, `None` for `Option` fields -> `.enableOptionDefaultsToNone`,
  empty collections -> no flag, use `.withFieldConst(_.items, Nil)`.
- Reuse = an `implicit` (`given`) `Transformer` / `PartialTransformer`, usually built with `Transformer.derive` or
  `Transformer.define[...]...buildTransformer`; Chimney picks it up for nested fields too.

## Scala Automapper (`io.bfil::automapper`, Scala 2.13 JVM only)

| Automapper (not Chimney) | Chimney 2.1.1 |
|---|---|
| `import io.bfil.automapper._` | `import io.scalaland.chimney.dsl._` |
| `automap(source).to[Target]` | `source.transformInto[Target]` |
| `implicit val m = generateMapping[Source, Target]` | `implicit val m: Transformer[Source, Target] = Transformer.derive[Source, Target]` |
| `automap(source).dynamicallyTo[Target](renamedField = source.field)` | `source.into[Target].withFieldRenamed(_.field, _.renamedField).transform` |
| `automap(source).dynamicallyTo[Target](total = sum(values))` | `.withFieldConst(_.total, sum(values))` or `.withFieldComputed(_.total, src => src.list.sum)` |
| `implicit def mapTrait(s: SourceTrait): TargetTrait = ...` (implicit conversion) | `implicit val t: Transformer[SourceTrait, TargetTrait] = { case a: SourceA => a.transformInto[TargetA]; ... }` - or nothing at all if the traits are `sealed` (subtypes are matched by name automatically) |
| missing `Option` field filled with `None` automatically | `.enableOptionDefaultsToNone` |
| missing `Iterable` / `Map` field filled with empty automatically | no flag; `.withFieldConst(_.field, Nil)` |
| missing field filled with its default value automatically | `.enableDefaultValues` |

Chimney additionally handles any class with a public constructor, tuples, nested-path overrides
(`_.a.matchingSome.b`, `_.xs.everyItem`, `_.m.everyMapKey` / `everyMapValue`), `AnyVal` wrapping/unwrapping, sealed
traits / Scala 3 enums / Java enums, collections, opt-in method / inherited / Java Bean accessors, partial
(fallible) transformations, patching, and Scala 3 / Scala.js / Scala Native.

```scala
// Chimney
val target = source.into[TargetClass]
  .withFieldRenamed(_.field, _.renamedField)
  .withFieldComputed(_.total, src => src.list.sum)
  .transform
```

## Henkan (`com.kailuowang::henkan-convert` / `henkan-optional`, shapeless-based, Scala 2)

| Henkan (not Chimney) | Chimney 2.1.1 |
|---|---|
| `import henkan.convert.Syntax._` | `import io.scalaland.chimney.dsl._` |
| `employee.to[UnionMember]()` (dropping fields) | `employee.transformInto[UnionMember]` (extra source fields are ignored by default) |
| `unionMember.to[Employee]()` (missing field taken from its default) | `unionMember.into[Employee].enableDefaultValues.transform` |
| `unionMember.to[Employee].set(salary = 60000.0)` | `unionMember.into[Employee].withFieldConst(_.salary, 60000.0).transform` |
| `import henkan.optional.all._`; `validate(message).to[Domain]` returning `ValidatedNel[RequiredFieldMissing, Domain]` | `message.transformIntoPartial[Domain]` returning `partial.Result[Domain]`; `.asOption`, `.asEither`, `.asErrorPathMessageStrings`; with `chimney-cats` + `import io.scalaland.chimney.cats._`: `.asValidated` / `.asValidatedNel` |
| `RequiredFieldMissing("b")` error | error `EmptyValue` ("empty value") at path `b` |
| `from(domain).toOptional[Message]` (wrap fields in `Option`) | `domain.transformInto[Message]` (wrapping into `Option` is automatic) |

```scala
// Chimney
import io.scalaland.chimney.dsl._
import io.scalaland.chimney.cats._ // chimney-cats, for asValidated

Message(Some("a"), None).transformIntoPartial[Domain].asValidated
// Invalid(Errors(... Error(EmptyValue, Path(List(Accessor("b")))) ...))
```

## Ducktape (`io.github.arainko::ducktape`, Scala 3 only)

Ducktape was inspired by Chimney, so most features map one-to-one; the main differences are the override style
(Ducktape passes `Field.*` / `Case.*` values into `.transform(...)`, Chimney chains builder methods before
`.transform`) and failure handling (Ducktape: user-chosen `F[_]` with `Mode`; Chimney: `partial.Result`).

### Selectors

| Ducktape (not Chimney) | Chimney 2.1.1 |
|---|---|
| `_.field.nested` | `_.field.nested` |
| `.element` (collection / `Option` element) | `.everyItem` (collections), `.matchingSome` (`Option`) |
| `.at[Subtype]` | `.matching[Subtype]` |
| tuple `_._4._3` (1-based) | `_._4._3` |
| tuple `.apply(n)` (0-based, for > 22 elements) | no counterpart listed in the docs |

### Total transformations

| Ducktape (not Chimney) | Chimney 2.1.1 |
|---|---|
| `import io.github.arainko.ducktape.*` | `import io.scalaland.chimney.dsl.*` |
| `a.to[B]` | `a.transformInto[B]` |
| `a.into[B].transform(Field.const(_.f, v))` | `a.into[B].withFieldConst(_.f, v).transform` |
| `a.into[B].transform(Field.computed(_.f, a => ...))` | `a.into[B].withFieldComputed(_.f, a => ...).transform` |
| `Field.computedDeep(_.l1.element.l2.element.int, (v: Int) => v + 10L)` | `.withFieldComputedFrom(_.l1.matchingSome.l2.matchingSome.int)(_.l1.matchingSome.l2.matchingSome.int, v => v + 10L)` (source path, then target path) |
| `Field.default(_.color)` | `.enableDefaultValues` (the docs note defaults cannot be enabled for one field only; `.withTargetFlag(_.nested).enableDefaultValues` scopes it to a nested target value) |
| `Field.fallbackToDefault` | `.enableDefaultValues` |
| `Field.fallbackToNone` | `.enableOptionDefaultsToNone` |
| `Field.fallbackToNone.regional(_.level1)` | `.withTargetFlag(_.level1).enableOptionDefaultsToNone` |
| `Field.allMatching(...)` | no direct counterpart; often `.withFallback(otherValue)` (use the `allMatching` data as the source and the original source as the fallback, or vice versa) |
| `Case.const(_.at[Src.Transfer], Dst.Cash)` | `.withEnumCaseHandled[Src.Transfer](_ => Dst.Cash)` (or `.withSealedSubtypeHandled`) |
| `Case.computed(_.at[Src.Transfer], t => ...)` | `.withEnumCaseHandled[Src.Transfer](t => ...)` |
| `Case.const(_.items.element.at[Src.Transfer], Dst.Cash)` (nested) | `.withFieldComputedFrom(_.items.everyItem.matching[Src.Transfer])(_.items.everyItem, _ => Dst.Cash)` |
| `a.via(B.apply)` | `a.into[B].withConstructor(B.apply).transform` |
| `a.intoVia(B.apply).transform(Field.const(...))` | `a.into[B].withConstructor(B.apply).withFieldConst(...).transform` |

```scala
// Chimney
wirePerson
  .into[domain.Person]
  .withFieldConst(_.paymentMethods.everyItem.matching[domain.PaymentMethod.PayPal].email, "overridden@email.com")
  .transform
```

### Fallible transformations

| Ducktape (not Chimney) | Chimney 2.1.1 |
|---|---|
| `given Transformer.Fallible[[a] =>> Either[String, a], String, NonEmptyString] = NonEmptyString.create` | `given PartialTransformer[String, NonEmptyString] = PartialTransformer(s => NonEmptyString.create(s).asResult)` (needs `import io.scalaland.chimney.partial.syntax.*`) |
| separate `Fallible` instances per error shape (`Either[String, _]` vs `Either[List[String], _]`) | one `PartialTransformer`; error accumulation vs fail-fast is chosen at the call site |
| `Mode.Accumulating.Either[String, List].locally { a.fallibleTo[B] }` | `a.transformIntoPartial[B]` (accumulates by default) |
| `Mode.FailFast.Either[String].locally { a.fallibleTo[B] }` | `a.transformIntoPartial[B](failFast = true)` |
| `a.into[B].fallible.transform(Field.fallibleConst(_.f, result))` | `a.intoPartial[B].withFieldConstPartial(_.f, result.asResult).transform` (`.transformFailFast` for fail-fast) |
| result `Either[E, B]` | `partial.Result[B]`; `.asEither`, `.asEitherErrorPathMessageStrings`, `.asOption`, Cats `Validated` via `chimney-cats` |

`partial.Result` also catches exceptions, treats `None` as an empty-value error and records the path (field, index,
map key) of each failure.

### Other differences

- Chimney supports Scala 2.13 as well; Ducktape is Scala 3 only.
- Ducktape inlines override values with no intermediate allocations and lints duplicate/overridden configs; Chimney's
  builder has a small runtime overhead.
- Chimney adds Java Bean getters/setters, Java enums, custom optional/collection types usable with `.matchingSome` /
  `.everyItem` / `.everyMapKey` / `.everyMapValue`, custom field/subtype name comparison
  (`enableCustomFieldNameComparison`), scope-wide flags via `TransformerConfiguration`, and `Patcher`s.
