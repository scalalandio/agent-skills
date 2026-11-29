# Cats instances for Chimney types (`chimney-cats` 2.1.1)

All of these come from `import io.scalaland.chimney.cats._`. Several are combined into one implicit to avoid
ambiguities. Source: [cookbook, Cats instances](https://chimney.readthedocs.io/en/2.1.1/cookbook/#cats-instances).

## Instances

| Chimney type | Instances (and what they imply) |
|---|---|
| `Transformer` | `ArrowChoice[Transformer] & CommutativeArrow[Transformer]` (`Arrow`, `Choice`, `Category`, `Compose`, `Strong`, `Profunctor`) |
| `Transformer[Source, *]` | `Monad & CoflatMap` (`Applicative`, `Functor`) |
| `Transformer[*, Target]` | `Contravariant` (`Invariant`) |
| `PartialTransformer` | `ArrowChoice & CommutativeArrow` |
| `PartialTransformer[Source, *]` | `MonadError[_, partial.Result.Errors] & CoflatMap & Alternative` (`ApplicativeError`, `NonEmptyAlternative`, `MonoidK`, `SemigroupK`), plus `Parallel` (`NonEmptyParallel`) |
| `PartialTransformer[*, Target]` | `Contravariant` |
| `partial.Result` | `MonadError[_, partial.Result.Errors] & CoflatMap & Traverse & Alternative` (`UnorderedTraverse`, `Foldable`, `Semigroupal`, ...), plus `Parallel` |
| `partial.Result.Errors` | `Semigroup` |
| `Codec` | `Category[Codec]`, `InvariantSemigroupal[Codec[Domain, *]]` |
| `Iso` | `Category[Iso]`, `InvariantSemigroupal[Iso[First, *]]` |

```scala
import cats.syntax.all._
import io.scalaland.chimney.{PartialTransformer, Transformer}
import io.scalaland.chimney.cats._

val t: Transformer[Int, String] = _.toString
t.map(str => s"value is $str").transform(10)                              // "value is 10"
t.dimap[Double, String](_.toInt)(str => "value " + str).transform(10.50)   // "value 10"
cats.arrow.Arrow[Transformer].id[String].transform("value")                // "value"
// t.contramap[Double](_.toInt) - Scala cannot infer F/A here; use dimap or a type annotation

val p = PartialTransformer.fromFunction[String, Int](_.toInt)
p.map(_.toDouble).transform("10")                                          // Value(10.0)

cats.arrow.Arrow[Transformer].lift[Foo, Int](_.a)
  .andThen(cats.arrow.Arrow[Transformer].lift[Int, String](_.toString))
  .transform(Foo(10))                                                      // "10"
```

## Sequential vs parallel semantics

In Cats the operator decides the semantics at compile time. `map`/`flatMap`/`mapN`/`tupled`/`product` are
sequential and fail fast. `parMapN`/`parTupled`/`parProduct` accumulate errors.

In Chimney, `PartialTransformer`s pick the semantics at **runtime** with `failFast: Boolean`
(`transformIntoPartial[To](failFast = true)`). So:

- The instances pass `failFast` on and honour it when combining results.
- `flatMap`-based operators (`mapN`, `product`, for-comprehensions, `<*`, `*>`) still discard later results once one
  fails. They cannot accumulate even with `failFast = false`.
- `parMapN`, `parProduct`, `<&` and `&>` do not *force* parallel semantics. They just stop disabling accumulation,
  so `failFast = false` accumulates and `failFast = true` still fails fast.

```scala
import cats.syntax.all._
import io.scalaland.chimney.{partial, PartialTransformer}
import io.scalaland.chimney.cats._

val t0 = PartialTransformer.fromFunction[String, Int](_.toInt)
t0.map(_.toDouble).product(t0.map(_.toLong)).transform("aa").asEitherErrorPathMessageStrings
// Left(List(("", "For input string: \"aa\"")))                           - first error only
t0.map(_.toDouble).parProduct(t0.map(_.toLong)).transform("aa").asEitherErrorPathMessageStrings
// Left(List(("", "For input string: \"aa\""), ("", "For input string: \"aa\""))) - both

val r1 = partial.Result.fromErrorString[Int]("error 1")
val r2 = partial.Result.fromErrorString[Double]("error 2")
(r1, r2).mapN(_ + _)    // only "error 1"   (same for r1.product(r2), r1 <* r2, r1 *> r2)
(r1, r2).parMapN(_ + _) // "error 1" and "error 2" (same for r1.parProduct(r2), r1 <& r2, r1 &> r2)
```

Building a `PartialTransformer` from smaller ones:

```scala
case class Foo(a: String, b: String)
case class Bar(a: Int, b: Int)

(for {
  a <- PartialTransformer[Foo, Int](foo => partial.Result.fromCatching(foo.a.toInt))
  b <- PartialTransformer[Foo, Int](foo => partial.Result.fromCatching(foo.b.toInt))
} yield Bar(a, b)).transform(Foo("a", "b")).asErrorPathMessageStrings
// List(("", "For input string: \"a\""))

(
  PartialTransformer[Foo, Int](foo => partial.Result.fromCatching(foo.a.toInt)),
  PartialTransformer[Foo, Int](foo => partial.Result.fromCatching(foo.b.toInt))
).parMapN(Bar(_, _)).transform(Foo("a", "b")).asErrorPathMessageStrings
// List(("", "For input string: \"a\""), ("", "For input string: \"b\""))
```

Chaining with `flatMap` (Kleisli-style `result.flatMap(f).flatMap(g)`) or mapping with `map`/`contramap`/`dimap` is
fine. The difference matters only when you build **products** of several fallible results. Total `Transformer`s
have nothing to accumulate, so `mapN` and for-comprehensions are all they need.
