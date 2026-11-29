# `io.scalaland.chimney.integrations` type classes: full examples (Chimney 2.1.1)

Adapted from the 2.1.1 cookbook (<https://chimney.readthedocs.io/en/2.1.1/cookbook/#custom-optional-types> and the
following sections). Sources:
<https://github.com/scalalandio/chimney/tree/2.1.1/chimney/src/main/scala/io/scalaland/chimney/integrations>.
`scala.collection.Factory` is the Scala 2.13 / 3 collection factory. Chimney 2.x does not support Scala 2.12.

## `DefaultValue`

```scala
import io.scalaland.chimney.dsl._

case class MyType(int: Int)            // types you cannot edit
case class Foo(a: Int)
case class Bar(a: Int, b: MyType)

implicit val defaultMyType: io.scalaland.chimney.integrations.DefaultValue[MyType] = () => MyType(0)

Foo(10).into[Bar].enableDefaultValues.transform               // Bar(10, MyType(0))
Foo(10).into[Bar].enableDefaultValueOfType[MyType].transform  // Bar(10, MyType(0))
```

## `OptionalValue`

```scala
sealed trait MyOptional[+A]
object MyOptional {
  case class Present[+A](value: A) extends MyOptional[A]
  case object Absent extends MyOptional[Nothing]
  def apply[A](value: A): MyOptional[A] = if (value != null) Present(value) else Absent
}

import io.scalaland.chimney.integrations.OptionalValue

implicit def myOptionalIsOptionalValue[A]: OptionalValue[MyOptional[A], A] = new OptionalValue[MyOptional[A], A] {
  override def empty: MyOptional[A] = MyOptional.Absent
  override def of(value: A): MyOptional[A] = MyOptional(value) // handle nulls like Option
  override def fold[A0](oa: MyOptional[A], onNone: => A0, onSome: A => A0): A0 = oa match {
    case MyOptional.Present(value) => onSome(value)
    case MyOptional.Absent         => onNone
  }
}

import io.scalaland.chimney.dsl._
Option("test").transformInto[MyOptional[String]]           // Present("test")
MyOptional("test").transformInto[Option[String]]           // Some("test")
"test".transformInto[MyOptional[String]]                   // Present("test") - automatic wrapping
MyOptional("test").transformIntoPartial[String].asOption   // Some("test")    - safe unwrapping

case class Foo(value: String)
case class Bar(value: String, another: Double)
MyOptional(Foo("test")).into[MyOptional[Bar]].withFieldConst(_.matchingSome.another, 3.14).transform
// Present(Bar("test", 3.14))
```

`java.util.Optional` is supported out of the box by a Hearth provider. Your own `OptionalValue` for it would take
precedence.

## `TotallyBuildIterable`

```scala
class MyCollection[+A] private (private val impl: Vector[A]) {
  def iterator: Iterator[A] = impl.iterator
  override def equals(obj: Any): Boolean = obj match {
    case other: MyCollection[?] => impl == other.impl
    case _                      => false
  }
  override def hashCode(): Int = impl.hashCode()
  override def toString: String = impl.mkString("MyCollection(", ", ", ")")
}
object MyCollection {
  def of[A](as: A*): MyCollection[A] = new MyCollection(as.toVector)
  def from[A](vector: Vector[A]): MyCollection[A] = new MyCollection(vector)
}

import io.scalaland.chimney.integrations.TotallyBuildIterable
import scala.collection.Factory
import scala.collection.mutable

implicit def myCollectionIsTotallyBuildIterable[A]: TotallyBuildIterable[MyCollection[A], A] =
  new TotallyBuildIterable[MyCollection[A], A] {
    def totalFactory: Factory[A, MyCollection[A]] = new Factory[A, MyCollection[A]] {
      def fromSpecific(it: IterableOnce[A]): MyCollection[A] = newBuilder.addAll(it).result()
      def newBuilder: mutable.Builder[A, MyCollection[A]] = new mutable.Builder[A, MyCollection[A]] {
        private val implBuilder = Vector.newBuilder[A]
        override def clear(): Unit = implBuilder.clear()
        override def result(): MyCollection[A] = MyCollection.from(implBuilder.result())
        override def addOne(elem: A): this.type = { implBuilder += elem; this }
      }
    }
    override def iterator(collection: MyCollection[A]): Iterator[A] = collection.iterator
  }

import io.scalaland.chimney.dsl._
MyCollection.of("a", "b").transformInto[List[String]]   // List("a", "b")
List("a", "b").transformInto[MyCollection[String]]      // MyCollection(a, b)
List(Foo("test")).into[MyCollection[Bar]].withFieldConst(_.everyItem.another, 3.14).transform
```

## `PartiallyBuildIterable` (validated construction)

```scala
class NonEmptyCollection[+A] private (private val impl: Vector[A]) {
  def iterator: Iterator[A] = impl.iterator
  // equals/hashCode/toString as above
}
object NonEmptyCollection {
  def of[A](a: A, as: A*): NonEmptyCollection[A] = new NonEmptyCollection(a +: as.toVector)
  def from[A](vector: Vector[A]): Option[NonEmptyCollection[A]] =
    if (vector.nonEmpty) Some(new NonEmptyCollection(vector)) else None
}

import io.scalaland.chimney.integrations.PartiallyBuildIterable
import io.scalaland.chimney.partial
import scala.collection.Factory
import scala.collection.mutable

implicit def nonEmptyCollectionIsPartiallyBuildIterable[A]: PartiallyBuildIterable[NonEmptyCollection[A], A] =
  new PartiallyBuildIterable[NonEmptyCollection[A], A] {
    // the Factory produces partial.Result of the collection
    def partialFactory: Factory[A, partial.Result[NonEmptyCollection[A]]] =
      new Factory[A, partial.Result[NonEmptyCollection[A]]] {
        def fromSpecific(it: IterableOnce[A]): partial.Result[NonEmptyCollection[A]] = newBuilder.addAll(it).result()
        def newBuilder: mutable.Builder[A, partial.Result[NonEmptyCollection[A]]] =
          new mutable.Builder[A, partial.Result[NonEmptyCollection[A]]] {
            private val implBuilder = Vector.newBuilder[A]
            override def clear(): Unit = implBuilder.clear()
            override def result(): partial.Result[NonEmptyCollection[A]] =
              partial.Result.fromOption(NonEmptyCollection.from(implBuilder.result()))
            override def addOne(elem: A): this.type = { implBuilder += elem; this }
          }
      }
    override def iterator(collection: NonEmptyCollection[A]): Iterator[A] = collection.iterator
  }

import io.scalaland.chimney.dsl._
List("a").transformIntoPartial[NonEmptyCollection[String]].asOption          // Some(NonEmptyCollection(a))
List.empty[String].transformIntoPartial[NonEmptyCollection[String]].asOption // None
```

## `TotallyBuildMap` / `PartiallyBuildMap`

These are the same as the iterable versions with `(K, V)` items. Use them for map-like types to get key-based error
paths and `.everyMapKey` / `.everyMapValue`:

```scala
import io.scalaland.chimney.integrations._

implicit def myMapIsTotallyBuildMap[K, V]: TotallyBuildMap[MyMap[K, V], K, V] =
  new TotallyBuildMap[MyMap[K, V], K, V] {
    def totalFactory: Factory[(K, V), MyMap[K, V]] = ??? // builder collecting pairs, as above
    override def iterator(collection: MyMap[K, V]): Iterator[(K, V)] = collection.iterator
  }

implicit def nonEmptyMapIsPartiallyBuildMap[K, V]: PartiallyBuildMap[NonEmptyMap[K, V], K, V] =
  new PartiallyBuildMap[NonEmptyMap[K, V], K, V] {
    def partialFactory: Factory[(K, V), partial.Result[NonEmptyMap[K, V]]] = ??? // result() validates
    override def iterator(collection: NonEmptyMap[K, V]): Iterator[(K, V)] = collection.iterator
  }
```

## `TotalOuterTransformer`

Use it when the outer conversion cannot fail even though a generic collection integration would have to be partial:

```scala
import io.scalaland.chimney.integrations._
import io.scalaland.chimney.partial

case class NonEmptyList[A] private (head: A, tail: List[A])
object NonEmptyList { def make[A](a: A, as: A*): NonEmptyList[A] = new NonEmptyList(a, as.toList) }
case class NonEmptyVector[A] private (head: A, tail: Vector[A])
object NonEmptyVector { def make[A](a: A, as: A*): NonEmptyVector[A] = new NonEmptyVector(a, as.toVector) }

implicit def nelToNev[A, B]: TotalOuterTransformer[NonEmptyList[A], NonEmptyVector[B], A, B] =
  new TotalOuterTransformer[NonEmptyList[A], NonEmptyVector[B], A, B] {
    // used when Chimney resolves A => B as total
    def transformWithTotalInner(src: NonEmptyList[A], inner: A => B): NonEmptyVector[B] =
      NonEmptyVector.make(inner(src.head), src.tail.map(inner).toSeq: _*)
    // used when Chimney resolves A => B as partial
    def transformWithPartialInner(
        src: NonEmptyList[A],
        failFast: Boolean,
        inner: A => partial.Result[B]
    ): partial.Result[NonEmptyVector[B]] = partial.Result.map2(
      inner(src.head),
      partial.Result.traverse[Seq[B], A, B](src.tail.iterator, inner, failFast),
      (head: B, tail: Seq[B]) => NonEmptyVector.make[B](head, tail: _*),
      failFast
    )
  }

import io.scalaland.chimney.dsl._
NonEmptyList.make("a", "b").transformInto[NonEmptyVector[String]]   // NonEmptyVector("a", Vector("b"))
NonEmptyList.make("a", "b").into[NonEmptyVector[String]].withFieldConst(_.everyItem, "c").transform
```

## `PartialOuterTransformer`

Use it when the outer conversion itself can fail:

```scala
case class TwoItemVector[A](head: A, tail: A)

implicit def nelToTwo[A, B]: PartialOuterTransformer[NonEmptyList[A], TwoItemVector[B], A, B] =
  new PartialOuterTransformer[NonEmptyList[A], TwoItemVector[B], A, B] {
    def transformWithTotalInner(src: NonEmptyList[A], failFast: Boolean, inner: A => B)
        : partial.Result[TwoItemVector[B]] = src match {
      case NonEmptyList(a, b :: Nil) => partial.Result.fromValue(TwoItemVector[B](inner(a), inner(b)))
      case _                         => partial.Result.fromErrorString("Exactly 2 items expected")
    }
    def transformWithPartialInner(src: NonEmptyList[A], failFast: Boolean, inner: A => partial.Result[B])
        : partial.Result[TwoItemVector[B]] = src match {
      case NonEmptyList(a, b :: Nil) => partial.Result.map2(inner(a), inner(b), TwoItemVector[B](_, _), failFast)
      case _                         => partial.Result.fromErrorString("Exactly 2 items expected")
    }
  }

NonEmptyList.make("a", "b").transformIntoPartial[TwoItemVector[String]]   // Value(TwoItemVector("a", "b"))
```

Why not use outer transformers for every collection pair? You would need one implicit per **pair** of collections.
The `*BuildIterable` classes need one implicit per collection. Outer transformers are for the special cases: a smart
constructor known not to fail, or a wrapper type that Chimney cannot handle out of the box.
