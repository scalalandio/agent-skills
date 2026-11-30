---
name: chimney-cookbook
description: >-
  Recipes for common Chimney tasks: bidirectional mappings with Iso (Iso.derive, Iso.define...buildIso, iso.first /
  iso.second) and Codec (Codec.derive, Codec.define...buildCodec, codec.encode / codec.decode) for domain <-> DTO
  models; adapting existing instances with Transformer.map / contramap, PartialTransformer.mapPartial /
  contramapPartial, Iso.imapFirst / imapSecond, Codec.imapDomain / imapDto; mapping JSON DTOs with different field
  naming conventions (snake_case, kebab-case) via enableCustomFieldNameComparison, CamelSnakeCaseEquality or a custom
  TransformedNamesComparison object; encoding sealed traits / Scala 3 enums / Java enums / Enumeratum as String and
  decoding String to an enum as partial.Result (Enumz, enumz-chimney); lens-like nested updates replacing Quicklens
  modify/setTo with into...withFieldConst(_.a.matchingSome.b.everyItem.c, v); mixing Scala 2.13 and Scala 3 artifacts
  (sandwich, -Ytasty-reader, CrossVersion.for3Use2_13). Use when the user asks "how do I ... with Chimney" for these.
license: Apache-2.0
metadata:
  library: chimney
  library-version: "2.1.2"
---

# Chimney cookbook

Short, verified recipes. Imports assumed unless shown: `import io.scalaland.chimney.dsl._` (Scala 3: `.*` works
too).

Version: written for Chimney 2.1.2. Check the version in the user's build (`build.sbt` / `build.mill` /
`project.scala` `//> using dep`); if it differs, prefer the docs for that version:
<https://chimney.readthedocs.io/en/2.1.2/cookbook/> (replace 2.1.2 with the version used).

Other recipes live in sibling skills: flags, `-Xmacro-settings`, nested customization and derivation modes in
`chimney-flags-and-derivation`; patching recipes (same-type patch, keep/set/clear from JSON) in `chimney-patching`;
cats, protobufs, smart constructors, newtypes/refined and custom types in `chimney-integrations` /
`chimney-custom-integration`.

## Bidirectional transformations: `Iso` and `Codec`

Instead of deriving two instances (`Transformer[A, B]` + `Transformer[B, A]`, or `Transformer[Domain, Dto]` +
`PartialTransformer[Dto, Domain]`) derive one value holding both:

```scala
import io.scalaland.chimney.{Codec, Iso}

case class Foo(a: Int, b: String)
case class Bar(b: String, a: Int)
object Bar {
  implicit val iso: Iso[Foo, Bar] = Iso.derive // iso.first: Transformer[Foo, Bar], iso.second: Transformer[Bar, Foo]
}

case class Domain(a: Int, b: String)
case class Dto(b: Option[String], a: Option[Int])
object Dto {
  implicit val codec: Codec[Domain, Dto] = Codec.derive
  // codec.encode: Transformer[Domain, Dto], codec.decode: PartialTransformer[Dto, Domain]
}

Foo(1, "x").transformInto[Bar]            // uses iso.first
Dto(Some("x"), None).transformIntoPartial[Domain] // uses codec.decode - fails on the missing `a`
```

- An implicit `Iso` / `Codec` is unpacked automatically: the `Transformer` / `PartialTransformer` companions have
  implicits that extract `first` / `second` / `encode` / `decode`, so `transformInto` and nested fields use them.
- Only semiautomatic: `Iso.derive` / `Codec.derive` are plain methods (not implicit) - store the result in an
  `implicit val`.
- Customization: `Iso.define[A, B]` / `Codec.define[Domain, Dto]` support `.withFieldRenamed(_.a, _.b)`,
  `.withSealedSubtypeRenamed[A1, B1]`, `.withEnumCaseRenamed[A1, B1]` and all transformer flags, then
  `.buildIso` / `.buildCodec`. The rename is applied in both directions. There is no `withFieldConst` /
  `withFieldComputed` (they could not be reversed) - for those, derive two instances.
- Hand-written: both are case classes, `Iso(first, second)` and `Codec(encode, decode)`; lambdas work for
  `Transformer` (a SAM type).

## Adapting existing instances

Reuse an instance instead of deriving a new one:

| Type class | Combinators |
|---|---|
| `Transformer[From, To]` | `map[To2](f: To => To2)`, `contramap[From2](f: From2 => From)` |
| `PartialTransformer[From, To]` | `map`, `contramap`, plus `mapPartial(f: To => partial.Result[To2])`, `contramapPartial(f: From2 => partial.Result[From])` |
| `Iso[First, Second]` | `imapFirst(f: First => NewFirst)(g: NewFirst => First)`, `imapSecond(f)(g)` |
| `Codec[Domain, Dto]` | `imapDomain(f: Domain => NewDomain)(g: NewDomain => Domain)`, `imapDto(f)(g)` |

```scala
import io.scalaland.chimney.{Codec, Iso, PartialTransformer, Transformer}
import io.scalaland.chimney.partial.Result

val stringLength: Transformer[String, Int] = _.length
case class Id(id: String); case class Length(length: Int)
implicit val idLength: Transformer[Id, Length] = stringLength.contramap[Id](_.id).map(Length(_))

val parseInt: PartialTransformer[String, Int] = PartialTransformer[String, Int](s => Result.fromCatching(s.toInt))
val parsePositive = parseInt.mapPartial(i => if (i > 0) Result.fromValue(i) else Result.fromErrorString("must be positive"))

case class Celsius(value: Int); case class Kelvin(value: Int)
val ck: Iso[Celsius, Kelvin] = Iso((c: Celsius) => Kelvin(c.value + 273), (k: Kelvin) => Celsius(k.value - 273))
val intKelvin: Iso[Int, Kelvin] = ck.imapFirst(_.value)(Celsius(_)) // f: old -> new, g: new -> old

val intString: Codec[Int, String] =
  Codec((i: Int) => i.toString, PartialTransformer[String, Int](s => Result.fromCatching(s.toInt)))
case class UserId(value: Int)
val userIdCodec: Codec[UserId, String] = intString.imapDomain(UserId(_))(_.value)
```

`Iso` / `Codec` combinators are invariant: they take the function in both directions, a bijection.

## Different field naming conventions (JSON DTOs)

Recommended: keep the Scala field names the same on both sides and let the JSON library do the name conversion
(circe `Configuration.default.withSnakeCaseMemberNames` / `withKebabCaseMemberNames`, jsoniter `CodecMakerConfig`,
Kindlings configs). Then Chimney needs no customization:

```scala
case class FooJson(someName: String, anotherName: Int)              // decoded from {"some-name": ..., "another-name": ...}
case class Foo(someName: String, anotherName: Int, extra: Option[Double])

fooJson.into[Foo].enableOptionDefaultsToNone.transform
foo.transformInto[FooJson]
```

When the DTO's Scala names really differ (generated code, external dependency, JSON library without name mapping),
change how Chimney compares field names:

```scala
case class Row(user_name: String, created_at: Long)
case class User(userName: String, createdAt: Long)

row.into[User]
  .enableCustomFieldNameComparison(TransformedNamesComparison.CamelSnakeCaseEquality)
  .transform

// for many derivations (Scala 2; Scala 3: transparent inline given TransformerConfiguration[?] = ...)
implicit val cfg = TransformerConfiguration.default
  .enableCustomFieldNameComparison(TransformedNamesComparison.CamelSnakeCaseEquality)
```

Built-ins: `BeanAware` (default for fields), `StrictEquality` (default for subtypes), `CaseInsensitiveEquality`,
`CamelSnakeCaseEquality`, and `IgnorePrefix("Prefix")` to extend with a `case object` (e.g. protobuf enum cases
`ColorRed` vs `Red`, used with `.enableCustomSubtypeNameComparison`).

Anything else (kebab-case backtick names, permissive matching) needs a custom comparison, which the macro must be
able to call at compile time:

```scala
// module A (compiled BEFORE the module that uses it)
package your.organization
import io.scalaland.chimney.dsl._

case object KebabNamesComparison extends TransformedNamesComparison {
  private def normalize(name: String): String =
    if (name.contains('-')) {
      val head :: tail = name.split('-').filter(_.nonEmpty).toList: @unchecked
      head + tail.map(s => s"${s.head.toUpper}${s.tail.toLowerCase}").mkString
    } else name
  def namesMatch(fromName: String, toName: String): Boolean = normalize(fromName) == normalize(toName)
}

// module B (dependsOn A)
case class Foo(`some-name`: String, `another-name`: Int)
foo.into[Bar].enableCustomFieldNameComparison(your.organization.KebabNamesComparison).transform
```

Rules: it must be an `object` (`case object` gives a nicer `toString`), top-level or nested only in objects (not in a
class, trait or method), and live in an earlier module/subproject so its bytecode is on the macro's classpath.

## Encoding / decoding sealed traits and enums as `String`

Chimney does not convert enums to/from `String` out of the box. Options:

- Add `io.scalaland::enumz-chimney` and `import io.scalaland.enumz.chimney._`: total `E => String` and partial
  `String => E` for sealed traits, Scala 3 enums, Java enums and `Enumeration`. Caveat: that import also overrides
  Chimney's normal enum-to-enum handling (e.g. custom subtype name matching stops working), so import it only where
  needed.
- Write two implicits yourself - see [enum-string.md](enum-string.md) for complete Enumeratum, Scala 3 `enum`
  and Enumz-`Enum` versions. The shape is always:

```scala
import io.scalaland.chimney.{PartialTransformer, Transformer, partial}
import io.scalaland.chimney.partial.syntax._ // .asResult

implicit val encodeFoo: Transformer[Foo, String] = (src: Foo) => src.toString
implicit val decodeFoo: PartialTransformer[String, Foo] =
  PartialTransformer[String, Foo] { src =>
    Foo.values.find(_.toString == src) // `values` from a Scala 3 enum, Enumeratum, or a hand-written list
      .orStringAsResult(s"unknown Foo: $src")
  }
```

From `partial.syntax._`: `.asResult` converts `Option` (None -> empty-value error), `Either[String, A]` (Left ->
string error) and `Try`; `.orStringAsResult(msg)` turns `None` into an error with your message.

## Lens-like nested updates (instead of Quicklens)

`into[SameType]` plus `withFieldConst` / `withFieldComputed` on a path updates deep values:

```scala
case class Foo(bar: Option[Bar]); case class Bar(baz: List[Baz]); case class Baz(a: Int, b: String, c: Double)

foo.into[Foo]
  .withFieldConst(_.bar.matchingSome.baz.everyItem.a, 10)
  .withFieldConst(_.bar.matchingSome.baz.everyItem.b, "new")
  .transform
```

| Quicklens | Chimney |
|---|---|
| `value.modify(path).setTo(v)` | `value.into[ValueType].withFieldConst(path, v).transform` |
| `.field` | `.field` |
| `.each` (collection, non-`Map`) | `.everyItem` |
| `.each` (`Map`) | `.everyMapValue` (Chimney also has `.everyMapKey`) |
| `.each` (`Option`) | `.matchingSome` |
| `.eachLeft` / `.eachRight` | `.matchingLeft` / `.matchingRight` |
| `.when[Subtype]` | `.matching[Subtype]` |

No Chimney counterpart for `.at(idx)` / `.index(idx)` / `.atOrElse`, `.eachWhere(pred)`, `.setToIf`, `.setToIfDefined`,
`.using(f)` (modify with a function of the old value) - use an optics library for those. Method names do not clash, so
Quicklens and Chimney can be imported together.

## Mixing Scala 2.13 and Scala 3 types

```scala
// Scala 3 project using a Scala 2.13 artifact
libraryDependencies += ("org.bar" %% "bar" % "1.0.0").cross(CrossVersion.for3Use2_13)
// Scala 2.13 project using a Scala 3 artifact
libraryDependencies += ("org.bar" %% "bar" % "1.0.0").cross(CrossVersion.for2_13Use3)
scalacOptions += "-Ytasty-reader"
```

Chimney's Scala 2.13 macros handle case classes and sealed traits compiled by Scala 3 and vice versa, including
`@BeanProperty` and constructor default values.

## Gotchas

- **Scala 3 `enum` compiled with Scala 3, converted by Scala 2.13 macros** - not handled correctly yet (2.1.1).
- **Scala 2.13 depending on Scala 3 artifacts** - only works for artifacts built with Scala 3 up to 3.7: Scala 3.8
  changed the `scala-library` coordinate (sbt refuses it) and `-Ytasty-reader` cannot read TASTy 28.8+. The Scala 3 ->
  2.13 direction is unaffected.
- **Two Chimney versions on the classpath** - Chimney does not mix Scala 2 and Scala 3 macros: keep exactly one Chimney
  artifact (`_2.13` or `_3`), used only from modules with the matching Scala version.
- **`Iso.define` / `Codec.define` has no `withFieldConst`** - by design; derive `Transformer` + `Transformer` /
  `PartialTransformer` separately.
- **Iso/Codec implicit not picked up** - it must be in implicit scope (companion of one of the types, or imported);
  `Iso.derive` alone does not register anything.
- **Custom `TransformedNamesComparison` defined in the same module** - the macro cannot instantiate it; move it to an
  upstream module, and make it an `object` not nested in a class.
- **enumz-chimney import changed unrelated enum mappings** - it overrides default enum handling; scope the import.
