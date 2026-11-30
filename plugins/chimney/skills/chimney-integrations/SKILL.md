---
name: chimney-integrations
description: >-
  Chimney's shipped and third-party integrations: built-in java.util support (Optional, ArrayList, HashMap,
  EnumSet, Properties, Stream, boxed java.lang.Integer...) with no dependency or import since 2.0.0
  (chimney-java-collections and javacollections._ are gone); chimney-cats (import io.scalaland.chimney.cats._:
  Validated/ValidatedNel/ValidatedNec asResult, asValidatedNec, asValidatedNel, Cats instances for Transformer,
  PartialTransformer, partial.Result, Codec, Iso, parMapN vs mapN, Traverse and ~> FunctionK conversions); cats.data
  Chain, NonEmptyList, NonEmptyChain, NonEmptySet, NonEmptyMap, NonEmptyVector via kindlings-cats-integration;
  chimney-protobufs for ScalaPB (UnknownFieldSet, oneof Value.Empty, sealed_value, sealed_value_optional,
  Unrecognized enums, Int32Value/StringValue wrappers, ByteString, Timestamp, Duration, Empty, import
  io.scalaland.chimney.protobufs._); Enumz, Neotype, Refined4s, ZIO Prelude. Use when converting Java, Cats or
  protobuf types with Chimney or adding these modules.
license: Apache-2.0
metadata:
  library: chimney
  library-version: "2.1.2"
---

# Chimney integrations: Java, Cats, ScalaPB and third-party modules

What each integration covers, which artifact or import it needs, and how it behaves. To make your **own** types work,
see `chimney-custom-integration`.

Version: written for Chimney 2.1.2. Check the version in the user's build (`build.sbt` / `build.mill` /
`project.scala` `//> using dep`); if it differs, prefer the docs for that version:
<https://chimney.readthedocs.io/en/2.1.2/cookbook/#java-collections-integration> (replace 2.1.2 with the version
used). The 1.x line had a different setup: a separate Java module and Cats collection implicits. Read
`chimney-migration` when the user is coming from 1.x.

## Which artifact, which import

| You want | Artifact | Import |
|---|---|---|
| `java.util.*` collections/maps, `Optional`, streams, boxed primitives (JVM only) | none, built in | none |
| `partial.Result` <-> `Validated`, Cats type class instances for Chimney types | `"io.scalaland" %%% "chimney-cats" % "2.1.2"` | `import io.scalaland.chimney.cats._` |
| `F[A] => F[B]` with `Traverse[F]`, `F[A] => G[B]` with `F ~> G`, `NonEmptyMap`/`NonEmptySet` same-container mapping | `chimney-cats` | none (classpath only) |
| Scala collections <-> `cats.data` collections (`Chain`, `NonEmptyList`, ...) | `"com.kubuszok" %%% "kindlings-cats-integration" % "0.4.1"` | none (classpath only) |
| ScalaPB `wrappers.*Value`, `ByteString`, `Timestamp`, `Duration`, `Empty` | `"io.scalaland" %%% "chimney-protobufs" % "2.1.2"` | none (classpath only) |
| ScalaPB empty `oneof`, `Unrecognized` enum values, `DefaultValue[UnknownFieldSet]` | `chimney-protobufs` | `import io.scalaland.chimney.protobufs._` |

Use `%%` for JVM-only builds and `%%%` when cross-compiling to Scala.js / Scala Native. scala-cli:
`//> using dep io.scalaland::chimney-cats::2.1.2`.

Several of these are "classpath-only" because since 2.0.0 they are loaded with `ServiceLoader` as macro extensions
(Hearth `StandardMacroExtension`s or Chimney `ChimneyMacroExtension`s). They only need to be on the **compile**
classpath of the module that runs the derivation. Your own `implicit` `Transformer`s, `PartialTransformer`s and
`io.scalaland.chimney.integrations` instances always take precedence over them.

## Java types (built in)

Since 2.0.0 Java types are supported out of the box on the JVM. There is **no artifact to add and no import**.
`chimney-java-collections` is a test-only module in 2.x and is not published.

```scala
import io.scalaland.chimney.dsl._

List(1, 2, 3).transformInto[java.util.List[Integer]]      // [1, 2, 3]
Map("a" -> 1).transformInto[java.util.Map[String, Int]]   // {a=1}
java.util.Optional.of("test").transformInto[Option[String]] // Some("test")
Option(10).transformInto[java.util.Optional[Integer]]     // Optional[10]
```

Covered:

- `java.util.Optional`, handled like `Option`: wrapping, `Optional` <-> `Option`, safe unwrapping with
  `PartialTransformer`.
- `Collection` / `Iterable` / `Iterator` / `Enumeration` and the implementations: `ArrayList`, `LinkedList`, `Vector`,
  `Stack`, `ArrayDeque`, `PriorityQueue`, `HashSet`, `LinkedHashSet`, `SortedSet`/`NavigableSet`/`TreeSet`, `BitSet`,
  `EnumSet`.
- `java.util.Map` and the implementations (`HashMap`, `LinkedHashMap`, `TreeMap`, `WeakHashMap`, `IdentityHashMap`,
  `EnumMap`, ...), plus `Dictionary` / `Hashtable` / `Properties`. These convert to and from `scala.collection.Map`s.
- `java.util.stream.Stream` / `IntStream` / `LongStream` / `DoubleStream`.
- Boxed primitives `java.lang.Boolean/Byte/Character/Integer/Long/Short/Float/Double` <-> their Scala counterparts.

Migrating from 1.x: remove the `chimney-java-collections` dependency and every
`import io.scalaland.chimney.javacollections._`. One exception: if you used the generic `javaEnumSet` / `javaEnumMap`
implicits with an abstract `E <: Enum[E]` type parameter, write your own `integrations.TotallyBuildIterable` /
`TotallyBuildMap` for that case (see `chimney-custom-integration`).

## Cats (`chimney-cats` + `kindlings-cats-integration`)

### `Validated` <-> `partial.Result`

Import both `io.scalaland.chimney.partial.syntax._` (for `.asResult`) and `io.scalaland.chimney.cats._` (for the
instances):

```scala
import cats.data._
import io.scalaland.chimney.dsl._
import io.scalaland.chimney.partial.syntax._
import io.scalaland.chimney.cats._

def validateAge(s: String): ValidatedNec[String, Int] = ???

implicit val t: PartialTransformer[Form, User] = PartialTransformer
  .define[Form, User]
  .withFieldComputedPartial(_.age, form => validateAge(form.age).asResult) // Validated -> partial.Result
  .buildTransformer

form.transformIntoPartial[User].asValidatedNec // ValidatedNec[partial.Error, User]
```

- `.asResult` works on `Validated[E, A]` when `E` is `partial.Result.Errors`, `NonEmptyChain[partial.Error]`,
  `NonEmptyList[partial.Error]`, `NonEmptyChain[String]` or `NonEmptyList[String]`.
- `partial.Result[A]` gets `.asValidated` (`Validated[partial.Result.Errors, A]`), `.asValidatedNec`, `.asValidatedNel`
  (`partial.Error` as the error type), `.asValidatedChain` and `.asValidatedList`.

### Cats type class instances

`import io.scalaland.chimney.cats._` gives Cats instances for `Transformer`, `PartialTransformer`, `partial.Result`,
`partial.Result.Errors`, `Codec` and `Iso`: arrows, monads, `Contravariant`, `Parallel`, `Traverse`, `Semigroup`,
`Category`, `InvariantSemigroupal`. With them you can write `transformer.map(...)`, `.dimap`,
`Arrow[Transformer].lift`, `.andThen`, `(t1, t2).parMapN(...)` and for-comprehensions over partial results.
`mapN`/`product`/`flatMap` **fail fast**. Use `parMapN`/`parProduct`/`<&`/`&>` to **accumulate** errors. The full
list of instances, the reason for these semantics and examples are in [cats.md](cats.md).

### `Traverse` / `FunctionK` conversions (`chimney-cats`, no import)

With `chimney-cats` on the classpath, a `ChimneyMacroExtension` handles:

- any `F[A] => F[B]` where `cats.Traverse[F]` is summonable. This is total via `Traverse.map`, and partial via
  `traverse` with index-aware error paths.
- `NonEmptyMap[A, B] => NonEmptyMap[C, D]` (needs `cats.Order[C]`) and `NonEmptySet[A] => NonEmptySet[B]` (needs
  `cats.Order[B]`), both total.
- `F[A] => G[B]` when both `Traverse[F]` and `F ~> G` are summonable:

```scala
import cats.~>
import io.scalaland.chimney.dsl._

implicit val intToStr: Transformer[Int, String] = _.toString
implicit val listToOption: List ~> Option = new (List ~> Option) {
  def apply[A](fa: List[A]): Option[A] = fa.headOption
}
List(1, 2, 3).transformInto[Option[String]] // Some("1")
```

### `cats.data` collections (`kindlings-cats-integration`, no import)

Since 2.0.0 `chimney-cats` no longer teaches Chimney about `Chain`, `NonEmptyList`, and so on. Add
[Kindlings](https://github.com/kubuszok/kindlings)' Hearth extension instead. It needs no import:

```scala
libraryDependencies += "com.kubuszok" %%% "kindlings-cats-integration" % "0.4.1"
```

| Direction | Total `Transformer` | `PartialTransformer` |
|---|---|---|
| from `Chain`, `NonEmptyChain`, `NonEmptyList`, `NonEmptyMap`, `NonEmptySet`, `NonEmptyVector` into any collection | yes | yes |
| any collection into `Chain` | yes | yes |
| any collection into `NonEmptyChain`/`NonEmptyList`/`NonEmptyMap`/`NonEmptySet`/`NonEmptyVector` | **no** | yes. Empty input fails with `Cannot create <TypeName> from empty collection` |
| `NonEmptyList[A]` into `NonEmptyList[B]` | yes, because `NonEmptyList` is a `case class(head, tail)` | yes |
| same `F` with `Traverse[F]`, e.g. `NonEmptyVector[A]` into `NonEmptyVector[B]` | yes, if `chimney-cats` is also on the classpath | yes |

```scala
import cats.data._
import io.scalaland.chimney.dsl._

List(Foo(10)).transformInto[Chain[Bar]]
List(Foo(10)).transformIntoPartial[NonEmptyList[Bar]].asOption  // Some(NonEmptyList(Bar(10)))
List.empty[Foo].transformIntoPartial[NonEmptyList[Bar]].asEitherErrorPathMessageStrings
// Left(List(("", "Cannot create NonEmptyList from empty collection")))
```

`NonEmptySet`/`NonEmptyMap` need a `cats.Order` of the element or key type at the derivation site (1.x needed an
`Ordering`). `NonEmptySeq` and `NonEmptyLazyList` are covered as well. For everything else Kindlings offers, see the
`kindlings-integrations` skill of the `kindlings` plugin.

## Protocol Buffers / ScalaPB (`chimney-protobufs`)

Generated ScalaPB classes are ordinary case classes and sealed traits, so most conversions just work. Encode the
domain with `Transformer`s and decode with `PartialTransformer`s. The module adds support for the parts that are
specific to ScalaPB:

| ScalaPB feature | What to do |
|---|---|
| `unknownFields: UnknownFieldSet` field (error `unknownFields: scalapb.UnknownFieldSet - no accessor named unknownFields in source type ...`) | `.enableDefaultValues`, or the narrower `.enableDefaultValueOfType[scalapb.UnknownFieldSet]`, or `.withFieldConst(_.unknownFields, UnknownFieldSet())`; or generate without it (`preserve_unknown_fields: false`) |
| default `oneof` (`Msg.Value` sealed trait with `Value.Empty` and wrapper cases) | transform to or from `Msg.Value`. Decoding needs `Empty` handled: `import io.scalaland.chimney.protobufs._` or `.withSealedSubtypeHandledPartial[Msg.Value.Empty.type](_ => partial.Result.fromEmpty)`. Add `.enableNonAnyValWrappers` to (un)wrap `Msg` itself |
| `oneof sealed_value` (flat sealed trait + `Empty`) | same: the import handles `Empty` (`GeneratedSealedOneof`) |
| `oneof sealed_value_optional` | `Option[pb.T] <-> Option[domain.T]` works with no extra handling, because there is no `Empty` case |
| `enum` (`GeneratedEnum` with `Unrecognized(value)`) | encoding works directly. Decoding needs `Unrecognized` handled: the import, or `.withEnumCaseHandledPartial[pb.E.Unrecognized](_ => partial.Result.fromEmpty)` |
| `wrappers.BoolValue/BytesValue/DoubleValue/FloatValue/Int32Value/Int64Value/UInt32Value/UInt64Value/StringValue` | built in (classpath): (un)wrap to `Boolean`, `ByteString`, `Double`, `Float`, `Int`, `Long`, `Int`, `Long`, `String` |
| `com.google.protobuf.ByteString` | built in: to and from any collection of `Byte`. This composes, so byte collections <-> `BytesValue` work too |
| `timestamp.Timestamp` | built in: <-> `java.time.Instant` |
| `duration.Duration` | built in: total <-> `java.time.Duration` / `FiniteDuration`, total into `scala.concurrent.duration.Duration`, **partial** from `scala.concurrent.duration.Duration` (rejects `Duration.Infinite`) |
| `empty.Empty` | built in: <-> `Unit`, anything (e.g. a case object) into `Empty`, partial from `Empty` into any type |

Full generated-code walkthroughs and examples for every row: [protobufs.md](protobufs.md).

## Third-party integrations

Third parties maintain these. Check their docs for the versions that target Chimney 2.x:

- [Enumz](https://github.com/scalalandio/enumz) (`enumz-chimney`): uniform `Enum[E]` for sealed traits, Scala 3
  enums, Java enums and `scala.Enumeration`. Useful for converting to and from `scala.Enumeration`.
- [Neotype](https://github.com/kitlangton/neotype) (Scala 3): integration for its `opaque type` newtypes.
- [Refined4s](https://github.com/kevin-lee/refined4s) (Scala 3): newtypes and refined types on `opaque type`s.
- [kinoplan/utils](https://github.com/kinoplan/utils) `utils-chimney-zio-prelude`: ZIO Prelude integration, similar
  to the Cats one.

For refined, Iron, scala-newtype and monix-newtypes there is no shipped Chimney module. Write the few implicits shown
in `chimney-custom-integration`, or use a Hearth extension that Kindlings provides (for example
`kindlings-refined-integration`). Every Hearth-based library on the classpath consults Hearth extensions, Chimney 2
included. See the `kindlings-integrations` skill.

## Gotchas

- **Adding `chimney-java-collections` 2.x**: the artifact does not exist and resolution fails. Remove it. Java support
  is built in, and only on the JVM (Scala.js / Native have no `java.util` collections to support).
- **`import io.scalaland.chimney.javacollections._` does not compile**: the package is gone. Delete the import.
- **Java conversions copy.** Chimney builds a full new collection. `scala.jdk.CollectionConverters` `asJava`/`asScala`
  wrap in O(1) instead. Prefer those in hot paths if a wrapper is acceptable.
- **`NonEmptyList` and friends need `transformIntoPartial`.** Building them from an arbitrary collection is
  partial-only since 2.0.0. The empty-input message changed from `empty value` (1.x) to
  `Cannot create <TypeName> from empty collection`. Tests that match on the old text need updating.
- **Cats collections stopped converting after upgrading to 2.x**: `chimney-cats` no longer contains the
  `cats.data` collection support. Add `kindlings-cats-integration`. Keep it on a version built against the same Hearth
  as Chimney: Chimney 2.1.2 uses Hearth 0.4.6 and was tested with `kindlings-cats-integration` 0.4.1.
- **The Kindlings extension silently does nothing on Scala 3.** A macro extension must be loadable by the compiler that
  expands the macro. If its TASTy is newer than the user's compiler, Hearth skips it. Chimney 2.x already requires
  Scala 3.9.0+, so keep the compiler on 3.9.0 or newer.
- **With `chimney-cats` on the classpath, every `F[A] => F[B]` with a `Traverse[F]` goes through `Traverse`.** This
  includes stdlib `List => List`, by design. Write an explicit implicit `Transformer` if you need different behaviour
  for one pair.
- **`(r1, r2).mapN(...)` on `partial.Result` reports only the first error.** Use `parMapN`. See [cats.md](cats.md).
- **`.asResult` not found on `Validated`**: both `partial.syntax._` and `cats._` imports are needed, and the error
  type must be one of the five listed above. For other error types, write an `AsResult` (see
  `chimney-custom-integration`).
- **Protobuf `Empty` case: "can't transform coproduct instance ...Empty to ..."** while decoding a `oneof` or enum.
  Add `import io.scalaland.chimney.protobufs._` or handle the case explicitly. The import works only for the default
  `oneof` output and `sealed_value`. `sealed_value_optional` needs nothing.
- **Docs before 2.1.2 say the import is needed for `Empty` and `Duration`.** Since 2.0.0 these are served by the
  classpath extension. The import only matters for empty `oneof`, `Unrecognized` enums and `DefaultValue[UnknownFieldSet]`.
- **Old protobuf implicit names** (`totalTransformerFromBoolValueToBoolean`, `ProtobufTransformerImplicits`, ...) were
  removed or renamed in 2.0.0. Do not refer to them. Rely on the classpath extension and the package import.
