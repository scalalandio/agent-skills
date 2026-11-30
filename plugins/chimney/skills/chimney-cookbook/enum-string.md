# Enum <-> String recipes (Chimney 2.1.2)

Complete versions of the "Encoding / decoding sealed traits and enums as `String`" recipe from the
[Chimney cookbook](https://chimney.readthedocs.io/en/2.1.2/cookbook/#encodingdecoding-sealedenum-with-string).
All of them follow one pattern: a total `Transformer[E, String]` and a `PartialTransformer[String, E]`. Once these
implicits are in scope they are also used for nested fields (`case class Dto(color: String)` <-> `case class
Model(color: Color)`), with `transformIntoPartial` for the decoding direction.

Common imports:

```scala
import io.scalaland.chimney.{PartialTransformer, Transformer, partial}
import io.scalaland.chimney.dsl._
import io.scalaland.chimney.partial.syntax._ // .asResult
```

## Enumz integration (no hand-written code)

```scala
//> using dep io.scalaland::enumz-chimney::1.2.0
import io.scalaland.enumz.chimney._ // handles sealed traits, Scala 3 enums, Java enums, Enumeration

sealed trait Foo extends Product with Serializable
object Foo { case object Bar extends Foo; case object Baz extends Foo }

(Foo.Bar: Foo).transformInto[String] // "Bar"
"Bar".transformIntoPartial[Foo]      // Value(Bar)
"Foo".transformIntoPartial[Foo]      // Errors(... EmptyValue ...)
```

The import also overrides Chimney's default enum-to-enum handling (e.g.
`enableCustomSubtypeNameComparison` no longer applies), so import it selectively.

## Enumeratum (Scala 2)

```scala
import enumeratum._

sealed trait Foo extends EnumEntry
object Foo extends Enum[Foo] {
  case object Bar extends Foo
  case object Baz extends Foo
  def values = findValues
}

// for one type
implicit val encodeFoo: Transformer[Foo, String] = new Transformer[Foo, String] {
  def transform(src: Foo): String = src.toString
}
implicit val decodeFoo: PartialTransformer[String, Foo] = new PartialTransformer[String, Foo] {
  def transform(src: String, failFast: Boolean): partial.Result[Foo] =
    Foo.withNameEither(src).left.map(_.getMessage).asResult
}

// or for every EnumEntry
implicit def encode[E <: EnumEntry: Enum]: Transformer[E, String] = new Transformer[E, String] {
  def transform(src: E): String = src.toString
}
implicit def decode[E <: EnumEntry: Enum]: PartialTransformer[String, E] = new PartialTransformer[String, E] {
  def transform(src: String, failFast: Boolean): partial.Result[E] =
    implicitly[Enum[E]].withNameEither(src).left.map(_.getMessage).asResult
}

"Foo".transformIntoPartial[Foo] // error message: "Foo is not a member of Enum (Bar, Baz)"
```

Adapt to `StringEnumEntry` / `IntEnumEntry` by using `value` / `withValueEither`.

## Scala 3 enum with parameterless cases

```scala
enum Foo { case Bar, Baz }

implicit val encodeFoo: Transformer[Foo, String] = new Transformer[Foo, String] {
  def transform(src: Foo): String = src.toString
}
implicit val decodeFoo: PartialTransformer[String, Foo] = new PartialTransformer[String, Foo] {
  def transform(src: String, failFast: Boolean): partial.Result[Foo] =
    scala.util.Try(Foo.valueOf(src)).asResult // IllegalArgumentException wrapped as a ThrowableMessage
}
```

## Enumz `Enum` type class (sealed, Java enum, Scala 3 enum, Enumeration)

```scala
//> using dep io.scalaland::enumz::1.2.0
import io.scalaland.enumz.Enum

implicit def encode[E: Enum]: Transformer[E, String] = new Transformer[E, String] {
  def transform(src: E): String = Enum[E].getName(src)
}
implicit def decode[E: Enum]: PartialTransformer[String, E] = new PartialTransformer[String, E] {
  def transform(src: String, failFast: Boolean): partial.Result[E] = Enum[E].withNameOption(src).asResult
}
```

Here you control the naming (e.g. lower-case the name in both directions), unlike with `enumz-chimney`.
