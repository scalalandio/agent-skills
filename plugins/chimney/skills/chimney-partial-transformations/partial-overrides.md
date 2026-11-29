# Chimney 2.1.1 partial-only overrides

Available on `src.intoPartial[To]` and `PartialTransformer.define[From, To]` (also after `.partial` on a total
builder). Selector rules (literal lambdas, `.matching[T]`, `.matchingSome`, `.matchingLeft`/`.matchingRight`,
`.everyItem`, `.everyMapKey`/`.everyMapValue`) and all total overrides are described in `chimney-transformations`.

## Field values

| Override | Signature (simplified) |
|---|---|
| `withFieldConstPartial` | `(selectorTo: To => T, value: partial.Result[U])` with `U <: T` |
| `withFieldComputedPartial` | `(selectorTo: To => T, f: From => partial.Result[U])` |
| `withFieldComputedPartialFrom` | `(selectorFrom: From => S)(selectorTo: To => T, f: S => partial.Result[U])` |
| `withFieldComputedPartialFailFast` | `(selectorTo: To => T, f: (From, Boolean) => partial.Result[U])` |
| `withFieldComputedPartialFromFailFast` | `(selectorFrom: From => S)(selectorTo: To => T, f: (S, Boolean) => partial.Result[U])` |

```scala
Foo("value", 10).intoPartial[Bar]
  .withFieldConstPartial(_.c, partial.Result.fromErrorString("bad value"))
  .transform.asErrorPathMessages
// List(("<const for _.c>", StringMessage("bad value")))

Foo("value", 10).intoPartial[Bar]
  .withFieldComputedPartial(_.c, foo => partial.Result.fromCatching(foo.a.toLong))
  .transform
// error at "<computed for _.c>": ThrowableMessage(NumberFormatException)

List(Foo("20", 10)).intoPartial[Vector[Bar]]
  .withFieldComputedPartialFrom(_.everyItem.a)(_.everyItem.c, a => partial.Result.fromCatching(a.toLong))
  .transform
// errors keep the element index: "(0) => <computed for _.everyItem.c>"

NestedFoo(Foo("v", 1)).intoPartial[NestedBar]
  .withFieldRenamed(_.foo, _.bar)
  .withFieldComputedPartial(_.bar.c, n => partial.Result.fromValue(n.foo.b.toLong * 2))
  .transform
```

The `Boolean` passed to `*FailFast` functions is `true` under `transformFailFast` / `failFast = true` and `false`
under `transform` - use it to skip expensive validation or to collect extra diagnostics:

```scala
Foo("value", 10).intoPartial[Bar]
  .withFieldComputedPartialFailFast(_.c, (foo, failFast) =>
    if (failFast) partial.Result.fromValue(foo.b.toLong) else partial.Result.fromValue(foo.b.toLong * 2))
  .transformFailFast
```

## Subtypes

| Override | Signature (simplified) |
|---|---|
| `withSealedSubtypeHandledPartial[Sub]` / `withEnumCaseHandledPartial[Sub]` | `(f: Sub => partial.Result[To])` |
| `withSealedSubtypeHandledPartialFailFast[Sub]` / `withEnumCaseHandledPartialFailFast[Sub]` | `(f: (Sub, Boolean) => partial.Result[To])` |

```scala
(Bar.Fizz: Bar).intoPartial[Foo]
  .withSealedSubtypeHandledPartial[Bar.Fizz.type](_ => partial.Result.fromEmpty)
  .transform                       // Errors(EmptyValue at path "")

// nested ADT: use the field form with .matching
list.intoPartial[List[Foo]]
  .withFieldComputedPartialFrom(_.everyItem.matching[Bar.Fizz.type])(_.everyItem, _ => partial.Result.fromEmpty)
  .transform                       // error path "(1)"
```

Scala 2 + Java enums: pass a lambda with a typed parameter, `{ (b: ColorJ.Black.type) => ... }`, otherwise the
handler becomes a catch-all (see `chimney-transformations`).

## Constructors (smart constructors)

| Override | `f` must be a function (any arity <= 22, may be curried) returning |
|---|---|
| `withConstructorPartial(f)` / `withConstructorPartialTo(_.path)(f)` | `partial.Result[To]` / `partial.Result[T]` |
| `withConstructorPartialFailFast(f)` / `withConstructorPartialToFailFast(_.path)(f)` | `Boolean => partial.Result[...]` (curried last parameter list) |
| `withConstructorEither(f)` / `withConstructorEitherTo(_.path)(f)` | `Either[String, To]` / `Either[String, T]` |

Parameters are matched with source fields **by name**: pass an eta-expanded method (`Bar.parse _`) or a lambda with
named, typed parameters. Only the top-level target (or the selected path) is affected.

```scala
case class Bar private (value: Int)
object Bar {
  def parse(value: String): Either[String, Bar] =
    scala.util.Try(value.toInt).toEither.map(new Bar(_)).left.map(_.getMessage)
}

Foo("10").intoPartial[Bar].withConstructorEither(Bar.parse _).transform
Foo("10").intoPartial[Bar]
  .withConstructorPartial((value: String) => partial.Result.fromEitherString(Bar.parse(value)))
  .transform
List(Foo("10")).intoPartial[Vector[Bar]].withConstructorEitherTo(_.everyItem)(Bar.parse _).transform

// fail-fast aware smart constructor:
Foo("10").intoPartial[Bar]
  .withConstructorPartialFailFast((value: String) => (failFast: Boolean) => partial.Result.fromEitherString(Bar.parse(value)))
  .transform
```

Scala 3 opaque types (defined in another file) are a common target:

```scala
given PartialTransformer[Foo, Bar] = PartialTransformer.define[Foo, Bar]   // opaque type Bar = Int
  .withConstructorPartial((value: String) => partial.Result.fromEitherString(Bar.parse(value)))
  .buildTransformer
```

## `forAll`

`.forAll[FromMatch, ToMatch].withFieldComputedPartial(_.to, (m: FromMatch) => partial.Result[...])` applies to every
nested `FromMatch -> ToMatch` derivation (in addition to the scoped `withFieldRenamed`/`withFieldConst`/
`withFieldComputed` available on total builders).
