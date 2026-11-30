# Chimney 2.1.2 overrides reference (total transformers)

All overrides are available on `source.into[To]` (`TransformerInto`), `Transformer.define[From, To]`
(`TransformerDefinition`) and on their partial counterparts (`intoPartial`, `PartialTransformer.define`). Overrides
returning `partial.Result` (`withFieldConstPartial`, `withFieldComputedPartial`, `withFieldComputedPartialFrom`,
`withSealedSubtypeHandledPartial`, `withConstructorPartial`, `withConstructorEither`, `*FailFast` variants) exist only
on the partial builders - see `chimney-partial-transformations`.

You can chain any number of overrides. Passing any override makes Chimney skip the implicit `Transformer` and
upcasting for the **top-level** pair (overrides could not be applied otherwise).

## Naming scheme

- prefix = what is overridden: `withConstructor` (how `To` is built), `withFallback` (extra source of values),
  `withField` (value of a target field), `withSealedSubtype` / `withEnumCase` (handling of a source subtype);
- then how: `Const` (value), `Computed` (function), `Renamed` (other source path), `Handled` (function on subtype);
- `Partial` if the value may fail (partial builders only);
- suffix `From` = the function receives only a part of the source; `To` = only a part of the target is built.

## Selectors (paths)

Selectors are **literal lambdas** (`_.a.b.c`), not function references. The final segment of a target path must be
a constructor parameter or (with `enableBeanSetters`) a setter, addressed by its matching `val`/getter name. Bean-aware
matching lets `_.getName` address the `setName` setter.

| Segment | Meaning |
|---|---|
| `_.field`, `_.field.nested` | field (nested fields allowed) |
| `_._1`, `_._2` | tuple element |
| `.matching[Subtype]` | one subtype of a `sealed`/`enum` (e.g. `_.adt.matching[Adt.Case].x`) |
| `.matchingSome` | value inside `Option` (also custom optional types) |
| `.matchingLeft` / `.matchingRight` | value inside `Either` |
| `.everyItem` | elements of a collection / `Array` |
| `.everyMapKey` / `.everyMapValue` | keys / values of a map |

Prefer `.matchingSome`/`.matchingLeft`/`.matchingRight` over `.matching[Some[A]].value` - they infer the inner type.
Paths across containers must be implementable: you cannot rename `_.everyItem.x` into a field outside the
collection.

## Field overrides

| Override | Provides target field from |
|---|---|
| `.withFieldConst(_.to, value)` | a constant (`value` type must conform to the field type) |
| `.withFieldComputed(_.to, (src: From) => value)` | a function of the whole source |
| `.withFieldComputedFrom(_.from)(_.to, (part) => value)` | a function of a part of the source |
| `.withFieldRenamed(_.from, _.to)` | another source path (value is converted recursively if types differ) |
| `.withFieldUnused(_.from)` | nothing - marks a source field as intentionally ignored (only matters with `enableUnusedFieldPolicyCheck(FailOnIgnoredSourceVal)`) |

```scala
Foo("value", 10).into[Bar]
  .withFieldConst(_.c, 1000L)                         // add missing
  .withFieldConst(_.b, 20)                            // or override an existing match
  .transform

List(Foo("value", 10)).into[Vector[Bar]]
  .withFieldComputedFrom(_.everyItem.b)(_.everyItem.c, _.toLong * 2)
  .transform

NestedFoo(Foo("v", 1)).into[NestedBar]
  .withFieldRenamed(_.foo, _.bar)                     // rename the outer field...
  .withFieldRenamed(_.foo.b, _.bar.c)                 // ...and a field inside it
  .transform
```

## Subtype overrides (`sealed` / Scala 3 `enum` / Java `enum`)

| Override | Effect |
|---|---|
| `.withSealedSubtypeRenamed[FromSubtype, ToSubtype]` | convert `FromSubtype` into `ToSubtype` (e.g. different names, or two sources into one target) |
| `.withEnumCaseRenamed[FromSubtype, ToSubtype]` | alias of the above |
| `.withSealedSubtypeHandled[FromSubtype](f: FromSubtype => To)` | compute the target for one source subtype |
| `.withEnumCaseHandled[FromSubtype](f)` | alias of the above |
| `.withSealedSubtypeUnmatched(_.matching[ToSubtype])` | marks a target subtype as intentionally never produced (only matters with `enableUnmatchedSubtypePolicyCheck(FailOnUnmatchedTargetSubtype)`) |
| `.withEnumCaseUnmatched(_.matching[ToSubtype])` | alias of the above |

`withSealedSubtypeUnmatched` takes a **selector**, not a type parameter (the cheatsheet before 2.1.2
showed `withSealedSubtypeUnmatched[ToSubtype]`, which is wrong).

The subtype overrides work on the top-level source. For an ADT nested inside a field/`Option`/collection use the
`withField*` forms with `.matching[...]`:

```scala
list.into[List[Target]]
  .withFieldRenamed(_.everyItem.matching[Source.Baz], _.everyItem.matching[Target.Bar])
  .transform
list.into[List[Foo]]
  .withFieldComputedFrom(_.everyItem.matching[Bar.Fizz.type])(_.everyItem, fizz => Foo.Baz(fizz.toString))
  .transform
```

`withSealedSubtypeHandled[S](f)` is equivalent to `withFieldComputedFrom(_.matching[S])(to => to, f)` - it matches on
the **source**. `withFieldComputed(_.matching[Bar.Baz], ...)` is different: it overrides a **target** subtype's value.

Scala 2 + Java enums: `withSealedSubtypeHandled[ColorJ.Black.type](f)` / `withSealedSubtypeRenamed` become catch-all
because the exact enum value type is lost. Use a lambda with a typed parameter:
`.withSealedSubtypeHandled { (b: ColorJ.Black.type) => ... }`.

## Constructor overrides

| Override | Effect |
|---|---|
| `.withConstructor(f)` | build `To` with `f` (method eta-expansion or lambda), parameters matched with source fields **by name** |
| `.withConstructorTo(_.path)(f)` | the same for a nested target (e.g. `_.everyItem`, `_.matchingSome.field`) |

```scala
case class Bar private (value: String)
object Bar { def make(value: Int): Bar = Bar(value.toString) }

Foo(10).into[Bar].withConstructor(Bar.make _).transform
Foo(10).into[Bar].withConstructor { (value: Int) => Bar.make(value * 100) }.transform
List(Foo(10)).into[Vector[Bar]].withConstructorTo(_.everyItem)((value: Int) => Bar.make(value)).transform
```

Rules: all lambda parameters must be named and typed; multiple parameter lists / curried lambdas are allowed; at
most 22 parameters (even on Scala 3); `withConstructor` affects only the top-level target, not nested occurrences of
the same type. Fallible smart constructors: `withConstructorPartial`/`withConstructorEither` (partial only).

## Fallbacks (merging)

| Override | Effect |
|---|---|
| `.withFallback(value)` | when the source lacks a value, take it from `value` (several fallbacks: earlier wins) |
| `.withFallbackFrom(_.path)(value)` | the same, only for a nested part of the source |

Details and merge strategies: [merging.md](merging.md).

## `forAll` - apply overrides to every matching nested derivation

`.forAll[FromMatch, ToMatch]` returns a scoped builder; the next override applies to **every** derivation (at any
nesting depth, including inside collections) whose source matches `FromMatch` and target matches `ToMatch`. Paths
are relative to `FromMatch`/`ToMatch`.

| Scoped override | Builders |
|---|---|
| `.withFieldRenamed(_.from, _.to)` | total and partial |
| `.withFieldConst(_.to, value)` | total and partial |
| `.withFieldComputed(_.to, (m: FromMatch) => value)` | total and partial |
| `.withFieldComputedPartial(_.to, m => partial.Result)` | partial only |

Each call returns the original builder, so call `.forAll[...]` again before every scoped override:

```scala
Transformer.define[WrapperSrc, WrapperDst]
  .forAll[Source, Target].withFieldComputed(_.extra, s => s"${s.name}-${s.value}")
  .forAll[Inner1, Inner2].withFieldRenamed(_.name, _.imie)
  .buildTransformer
```

## Scoped flags

`.withSourceFlag(_.path).<flag>` and `.withTargetFlag(_.path).<flag>` enable/disable a flag only for one
field/subtype - see [flags.md](flags.md#scoping-flags).
