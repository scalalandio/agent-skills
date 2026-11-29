# ScalaPB with `chimney-protobufs` 2.1.1 - details

Source: [cookbook, Protocol Buffers integration](https://chimney.readthedocs.io/en/2.1.1/cookbook/#protocol-buffers-integration).
The module's sources are at
<https://github.com/scalalandio/chimney/tree/2.1.1/chimney-protobufs/src/main/scala/io/scalaland/chimney/protobufs>.

## What comes from the classpath and what comes from the import

The jar ships two `ServiceLoader`-registered extensions. They work **without any import**:

- a Hearth `StandardMacroExtension`: `ByteString` <-> byte collections, `wrappers.*Value` <-> unwrapped values,
  `Timestamp` <-> `java.time.Instant`.
- a `ChimneyMacroExtension`: the `duration.Duration` family and `empty.Empty`.

`import io.scalaland.chimney.protobufs._` provides only these implicits:

- `partialTransformerFromEmptyOneOfInstance`: `GeneratedOneof { type ValueType = Nothing }` (the default `oneof`'s
  `Value.Empty`) into anything, failing with `partial.Result.fromEmpty`.
- `partialTransformerFromEmptySealedOneOfInstance`: the `Empty` singleton of a `sealed_value` oneof into anything.
- `partialTransformerFromUnrecognizedEnumInstance`: `UnrecognizedEnum` into anything.
- `defaultValueForUnknownFieldSet`: `DefaultValue[scalapb.UnknownFieldSet]`. It is used only when default values are
  enabled, and matters when the constructor has no default, e.g. with `no_default_values_in_constructor: true`.

## `UnknownFieldSet`

ScalaPB generates `unknownFields: UnknownFieldSet = UnknownFieldSet()` by default. A domain type has no such field:

```text
Chimney can't derive transformation from domain.Address to protobuf.Address

protobuf.Address
  unknownFields: scalapb.UnknownFieldSet - no accessor named unknownFields in source type domain.Address

Consult https://chimney.readthedocs.io for usage examples.
```

Fixes, from broadest to narrowest:

```scala
domain.Address("a", "b").into[protobuf.Address].enableDefaultValues.transform
domain.Address("a", "b").into[protobuf.Address].enableDefaultValueOfType[scalapb.UnknownFieldSet].transform
domain.Address("a", "b").into[protobuf.Address].withFieldConst(_.unknownFields, scalapb.UnknownFieldSet()).transform

// for a whole scope (Scala 2 syntax; Scala 3 needs `transparent inline given TransformerConfiguration[?] = ...`):
implicit val cfg = TransformerConfiguration.default.enableDefaultValueOfType[scalapb.UnknownFieldSet]
```

Alternatively, stop generating the field with the ScalaPB option `option (scalapb.options) = { preserve_unknown_fields:
false };` (file-level or package-scoped).

## Default `oneof`

```protobuf
message AddressBookType {
  message Public {}
  message Private { string owner = 1; }
  oneof value { Public public = 1; Private private = 2; }
}
```

ScalaPB generates `AddressBookType(value: AddressBookType.Value)`. `Value` is a sealed trait with `Value.Empty`, and
its `Value.Public(value: Public)` / `Value.Private(value: Private)` cases **wrap** the messages. Chimney (un)wraps
these non-flat cases automatically, so a flat domain ADT works:

```scala
sealed trait AddressBookType
object AddressBookType {
  case object Public extends AddressBookType
  case class Private(owner: String) extends AddressBookType
}

domainType.into[pb.addressbook.AddressBookType.Value].transform           // encoding: fine

pbType.value.intoPartial[addressbook.AddressBookType]                     // decoding: Empty must be handled
  .withSealedSubtypeHandledPartial[pb.addressbook.AddressBookType.Value.Empty.type](_ => partial.Result.fromEmpty)
  .transform

import io.scalaland.chimney.protobufs._                                   // or: handle every Empty with the import
pbType.value.transformIntoPartial[addressbook.AddressBookType]
```

To go to or from the outer message `AddressBookType` instead of `AddressBookType.Value`, enable non-AnyVal wrappers:
`domainType.into[pb.addressbook.AddressBookType].enableNonAnyValWrappers.transform`. In scope:
`TransformerConfiguration.default.enableNonAnyValWrappers`.

## `oneof sealed_value`

If the `.proto` follows [ScalaPB's sealed oneof rules](https://scalapb.github.io/docs/sealed-oneofs#sealed-oneof-rules),
the generated code is a flat `sealed trait CustomerStatus extends scalapb.GeneratedSealedOneof` with
`case object Empty` and `sealed trait NonEmpty`, and the messages extend `CustomerStatus.NonEmpty`.

```scala
domainStatus.into[pb.order.CustomerStatus].transform

pbStatus.intoPartial[order.CustomerStatus]
  .withSealedSubtypeHandledPartial[pb.order.CustomerStatus.Empty.type](_ => partial.Result.fromEmpty)
  .withSealedSubtypeHandled[pb.order.CustomerStatus.NonEmpty](_.transformInto[order.CustomerStatus])
  .transform

import io.scalaland.chimney.protobufs._   // or the import, which handles Empty
pbStatus.transformIntoPartial[order.CustomerStatus]
```

## `oneof sealed_value_optional`

With [optional sealed oneofs](https://scalapb.github.io/docs/sealed-oneofs#optional-sealed-oneof) the field is
`Option[pb.PaymentStatus]` and there is no `Empty` case. Both directions just work. Unwrapping `Option` into a
non-optional field needs a `PartialTransformer`.

```scala
domainStatus.into[Option[pb.order.PaymentStatus]].transform
pbStatus.into[Option[order.PaymentStatus]].transform
```

## Enums

ScalaPB `enum PhoneType { MOBILE = 0; HOME = 1; WORK = 2; }` becomes `sealed abstract class PhoneType(val value: Int)
extends scalapb.GeneratedEnum`. Its cases extend `PhoneType.Recognized`, and it adds
`final case class Unrecognized(unrecognizedValue: Int) extends PhoneType(...) with scalapb.UnrecognizedEnum`.

```scala
domainType.transformInto[pb.addressbook.PhoneType]                        // encoding: fine

pbType.intoPartial[addressbook.PhoneType]
  .withEnumCaseHandledPartial[pb.addressbook.PhoneType.Unrecognized](_ => partial.Result.fromEmpty)
  .transform

import io.scalaland.chimney.protobufs._
pbType.transformIntoPartial[addressbook.PhoneType]
```

## Well-known types (no import)

```scala
import io.scalaland.chimney.dsl._

10.transformInto[com.google.protobuf.wrappers.Int32Value].value                  // 10
com.google.protobuf.wrappers.StringValue.of("test").transformInto[String]        // "test"
List[Byte](1, 2, 3).transformInto[com.google.protobuf.ByteString]
java.time.Instant.ofEpochSecond(1234567890L).transformInto[com.google.protobuf.timestamp.Timestamp]
List[Byte](1, 2, 3).transformInto[com.google.protobuf.wrappers.BytesValue]       // composes ByteString + BytesValue
java.time.Duration.ofSeconds(5).transformInto[com.google.protobuf.duration.Duration]
(scala.concurrent.duration.Duration.Inf: scala.concurrent.duration.Duration)
  .transformIntoPartial[com.google.protobuf.duration.Duration]                    // fails: Infinite is rejected
```

On Scala.js and Scala Native the `java.time` conversions need a `java.time` implementation. `chimney-protobufs`
depends on `scala-java-time` for those platforms.
