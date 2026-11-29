# Shipping a Chimney integration as a macro extension (Chimney 2.1.1)

Adapted from <https://chimney.readthedocs.io/en/2.1.1/cookbook/#hearth-macro-extensions> and
<https://chimney.readthedocs.io/en/2.1.1/cookbook/#chimney-macro-extensions>. Hearth API details are covered by the
`hearth` plugin skills (`hearth-standard-extensions`, `hearth-macro-extensions`, `hearth-cross-quotes`). This file
covers only what is Chimney-specific.

## Module layout

`ServiceLoader` loads **compiled** classes while the user's code is being compiled, so the extension needs its own
module:

```
my-lib/              runtime types (MyWrapper, MyOuter, ...)
my-lib-chimney/      the extension; dependsOn(my-lib)
  src/main/scala/.../MyLibraryMacroExtension.scala
  src/main/resources/META-INF/services/hearth.std.StandardMacroExtension            <- FQCN of a Hearth extension
  src/main/resources/META-INF/services/io.scalaland.chimney.integrations.ChimneyMacroExtension  <- FQCN of a Chimney one
```

```scala
// build.sbt of my-lib-chimney
libraryDependencies += "com.kubuszok" %% "hearth" % "0.4.4"                // same Hearth as Chimney 2.1.1
libraryDependencies += "io.scalaland" %% "chimney" % "2.1.1"               // only for a ChimneyMacroExtension
// only if you cross-compile ONE source for Scala 2.13 and 3 with Expr.quote/Expr.splice (cross-quotes):
libraryDependencies ++= (CrossVersion.partialVersion(scalaVersion.value) match {
  case Some((3, _)) => Seq(compilerPlugin("com.kubuszok" %% "hearth-cross-quotes" % "0.4.4"))
  case _            => Seq.empty
})
```

Users only add `my-lib-chimney` to their dependencies, with no import and no compiler plugin. An extension built for
only one Scala version can use that version's native quotes instead of cross-quotes.

## Hearth `StandardMacroExtension`: describing a shape

A minimal `IsValueType` provider makes `MyWrapper` wrap and unwrap like an `AnyVal`. It does not need
`.enableNonAnyValWrappers`:

```scala
// runtime: final case class MyWrapper(unwrap: String)
import hearth.MacroCommons
import hearth.fp.data.NonEmptyList
import hearth.std.{ProviderResult, StandardMacroExtension, StdExtensions}

final class MyLibraryMacroExtension extends StandardMacroExtension {

  override def extend(ctx: MacroCommons with StdExtensions): Unit = {
    import ctx._

    IsValueType.registerProvider(new IsValueType.Provider {
      override def name: String = "MyLibraryMacroExtension#MyWrapper"

      private lazy val MyWrapperType = Type.of[MyWrapper]

      private def myWrapperSupport: IsValueType[MyWrapper] = {
        implicit val A: Type[MyWrapper] = MyWrapperType
        implicit val S: Type[String] = Type.of[String]
        // a smart constructor returning Either[String, MyWrapper] would use CtorLikeOf.EitherStringOrValue
        // instead, and would then serve PartialTransformers
        val plainValue = CtorLikeOf.PlainValue[String, MyWrapper](
          ctor = (inner: Expr[String]) => Expr.quote(MyWrapper(Expr.splice(inner))),
          method = None
        )
        Existential[IsValueTypeOf[MyWrapper, *], String](new IsValueTypeOf[MyWrapper, String] {
          override val unwrap: Expr[MyWrapper] => Expr[String] = wrapped => Expr.quote(Expr.splice(wrapped).unwrap)
          override val wrap: CtorLikeOf[String, MyWrapper] = plainValue
          override lazy val ctors: CtorLikes[MyWrapper] =
            NonEmptyList.one(Existential[CtorLikeOf[*, MyWrapper], String](plainValue))
        })
      }

      override def parse[A](tpe: Type[A]): ProviderResult[IsValueType[A]] =
        if (tpe =:= MyWrapperType) ProviderResult.Matched(myWrapperSupport.asInstanceOf[IsValueType[A]])
        else skipped(s"${tpe.prettyPrint} is not MyWrapper")
    })
  }
}
```

With this artifact on the classpath, `"test".transformInto[MyWrapper]`, `MyWrapper("test").transformInto[String]` and
any transformation that reaches these types recursively all work. Kindlings derivations also pick the provider up.

Real-world examples:
[`ProtobufsMacroExtension`](https://github.com/scalalandio/chimney/blob/2.1.1/chimney-protobufs/src/main/scala/io/scalaland/chimney/protobufs/internal/compiletime/ProtobufsMacroExtension.scala)
(value types plus a collection provider) and Kindlings' `kindlings-cats-integration` (collections and maps with smart
constructors; see the `kindlings-custom-integration` skill).

## Chimney `ChimneyMacroExtension`: pair-specific, engine-aware

Since 2.1.1 this is public API. It is `abstract class ChimneyMacroExtension extends
hearth.MacroExtension[hearth.MacroCommons & ChimneyEngineExtensionApi]`. Members of
`io.scalaland.chimney.internal.compiletime.derivation.transformer.ChimneyEngineExtensionApi` available after
`import ctx.*`:

| Member | Purpose |
|---|---|
| `registerSpecialCase(handler: SpecialCaseHandler): Unit` | register a handler. The first registered is asked first |
| `trait SpecialCaseHandler { def apply[From, To](implicit From: Type[From], To: Type[To]): Option[SpecialCasedTransformation[From, To]] }` | return `Some` if you handle the pair |
| `trait SpecialCasedTransformation[From, To] { def specialCase(implicit ctx: SpecialCaseContext[From, To]): MIO[Option[DerivedExpr[To]]] }` | build it. Return `None` to decline after matching, and derivation continues with the next rule |
| `specialCasedTotal(expr: Expr[To])`, `specialCasedPartial(expr: Expr[partial.Result[To]])`, `specialCasedExpr(derived)`, `specialCaseYield[To]` | result builders (`specialCaseYield` declines) |
| `deriveInner[InnerFrom: Type, InnerTo: Type](inner: Expr[InnerFrom]): MIO[DerivedExpr[InnerTo]]` | let Chimney derive an inner value recursively. Can be called any number of times |
| `specialCasedOuterMap[From, To, InnerFrom, InnerTo](onTotalInner)(onPartialInner)` | the extension version of `TotalOuterTransformer` for homogeneous containers. Inner paths become `everyItem` |
| `sourceOf(ctx)`, `isPartialContext`, `prefersPartialTransformer` | context accessors: source `Expr`, total vs partial, `enableImplicitConflictResolution(PreferPartialTransformer)` |

```scala
// runtime: final case class MyLeaf(value: Int)
import hearth.MacroCommons
import hearth.fp.effect.MIO
import io.scalaland.chimney.integrations.ChimneyMacroExtension
import io.scalaland.chimney.internal.compiletime.derivation.transformer.ChimneyEngineExtensionApi

final class MyLibraryChimneyMacroExtension extends ChimneyMacroExtension {

  override def extend(ctx: MacroCommons & ChimneyEngineExtensionApi): Unit = {
    import ctx.*

    val IntType = Type.of[Int]
    val MyLeafType = Type.of[MyLeaf]

    def intToLeaf: SpecialCasedTransformation[Int, MyLeaf] = new SpecialCasedTransformation[Int, MyLeaf] {
      // NOT named `ctx` - that would shadow the extension's ctx
      override def specialCase(implicit context: SpecialCaseContext[Int, MyLeaf]): MIO[Option[DerivedExpr[MyLeaf]]] =
        specialCasedTotal(Expr.quote(MyLeaf(Expr.splice(sourceOf(context)))))
    }

    registerSpecialCase(new SpecialCaseHandler {
      override def apply[From, To](implicit From: Type[From], To: Type[To]): Option[SpecialCasedTransformation[From, To]] =
        if (From =:= IntType && To =:= MyLeafType) Some(intToLeaf.asInstanceOf[SpecialCasedTransformation[From, To]])
        else None
    })
  }
}
```

To build an outer value around inner values, call `deriveInner[InnerFrom, InnerTo](innerExpr)` and compose the
returned `DerivedExpr`s with `map` / `flatMap`, which carry total vs partial through. Then return the result with
`specialCasedExpr`.

Real-world examples:
[`ProtobufsChimneyMacroExtension`](https://github.com/scalalandio/chimney/blob/2.1.1/chimney-protobufs/src/main/scala/io/scalaland/chimney/protobufs/internal/compiletime/ProtobufsChimneyMacroExtension.scala)
(the `Duration` family and `Empty`) and
[`CatsChimneyMacroExtension`](https://github.com/scalalandio/chimney/blob/2.1.1/chimney-cats/src/main/scala/io/scalaland/chimney/cats/internal/compiletime/CatsChimneyMacroExtension.scala)
(`Traverse` / `FunctionK` via `specialCasedOuterMap`).

## Caveats

- Users' implicits and `integrations` instances still override your extension for any concrete pair.
- On Scala 3 the jar must be loadable by the user's compiler. Build with the oldest Scala 3 you support (3.9.0 for
  Chimney 2.x). Hearth skips extension jars it cannot load instead of failing every derivation, so a TASTy mismatch
  shows up as the support silently missing.
- Scala 2 cross-quotes: referencing companion objects of classes **from your own module** may not resolve downstream
  (hearth#320). Use a companion-less helper `object`, fully qualified inside the quote. Package-object and Java-enum
  **constants** inside `Expr.quote` reify by simple name and fail downstream, so call a method instead. Companions of
  your dependencies' types (e.g. protobuf classes) and Scala 3 are unaffected.
- Keep everything referenced inside quotes fully qualified. The expansion site's imports are unknown.
