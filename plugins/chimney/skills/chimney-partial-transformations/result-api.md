# Chimney 2.1.2 `partial` API reference

```scala
import io.scalaland.chimney.partial            // partial.Result, partial.Error, partial.Path, ...
import io.scalaland.chimney.partial.syntax._   // .asResult, Option#orStringAsResult, ...
import io.scalaland.chimney.PartialTransformer
```

Import the `partial` package rather than its members - names like `Result`, `Error`, `Path` would clash with common
names.

## `partial.Result[+A]`

`sealed trait` with two cases:

- `partial.Result.Value[A](value: A)`
- `partial.Result.Errors(errors: NonEmptyErrorsChain)` - one or more `partial.Error`s (stored in an `Iterable`-like
  chain, computed lazily).

### Consuming

| Method | Result |
|---|---|
| `asOption` | `Option[A]` |
| `asEither` | `Either[partial.Result.Errors, A]` |
| `asErrorPathMessages` | `Iterable[(String, partial.ErrorMessage)]` (empty for `Value`) |
| `asErrorPathMessageStrings` | `Iterable[(String, String)]` |
| `asEitherErrorPathMessages` | `Either[Iterable[(String, ErrorMessage)], A]` |
| `asEitherErrorPathMessageStrings` | `Either[Iterable[(String, String)], A]` |
| `fold(onValue: A => B, onErrors: Errors => B)` | `B` |

### Transforming

| Method | Notes |
|---|---|
| `map(f)`, `flatMap(f)`, `flatten` | usual semantics (`flatMap` is fail-fast by nature) |
| `orElse(other)` | first success; if both fail, errors are merged |
| `prependErrorPath(pathElement)` | prepend a `PathElement` to every error |
| `unsealErrorPath` | allow prepending again to paths produced by `withField*Computed/Const` overrides |

### Constructors (`partial.Result.*`)

| Constructor | Result / error |
|---|---|
| `fromValue(a)` | `Value(a)` |
| `fromEmpty[A]` | `ErrorMessage.EmptyValue` ("empty value") |
| `fromError(error)`, `fromErrors(e1, es*)` | given `partial.Error`s |
| `fromErrorString(msg)`, `fromErrorStrings(m1, ms*)` | `StringMessage` |
| `fromErrorThrowable(t)` | `ThrowableMessage` |
| `fromErrorNotDefinedAt(value)` | `NotDefinedAt` ("not defined at ...") |
| `fromOption(opt)` | `None` -> `EmptyValue` |
| `fromOptionOrError(opt, error)`, `fromOptionOrString(opt, msg)`, `fromOptionOrThrowable(opt, t)` | custom error for `None` |
| `fromEither(e: Either[Errors, A])` | |
| `fromEitherString(e: Either[String, A])` | `Left(msg)` -> `StringMessage` |
| `fromTry(t)` | `Failure` -> `ThrowableMessage` |
| `fromCatching(expr)` | catches **any** `Throwable` |
| `fromCatchingNonFatal(expr)` | catches only `NonFatal` |
| `fromFunction(f: A => B)` | `A => Result[B]`, catching exceptions |
| `fromPartialFunction(pf)` | `A => Result[B]`, `NotDefinedAt` where `pf` is undefined |

### Combining (take `failFast` explicitly)

```scala
partial.Result.traverse[M, A, B](it: Iterator[A], f: A => partial.Result[B], failFast: Boolean)(implicit fac: Factory[B, M]): partial.Result[M]
partial.Result.sequence[M, A](it: Iterator[partial.Result[A]], failFast: Boolean)(implicit fac: Factory[A, M]): partial.Result[M]
partial.Result.map2[A, B, C](ra: partial.Result[A], rb: => partial.Result[B], f: (A, B) => C, failFast: Boolean): partial.Result[C]
partial.Result.product[A, B](ra: partial.Result[A], rb: => partial.Result[B], failFast: Boolean): partial.Result[(A, B)]

partial.Result.traverse[List[Int], String, Int](strings.iterator, s => partial.Result.fromCatching(s.toInt), failFast = false)
```

These do not add path elements - add `.prependErrorPath(partial.PathElement.Index(i))` yourself if needed.

### `partial.Result.Errors` companion

`Errors(e1, es*)`, `Errors.single(e)`, `Errors.fromString(msg)`, `Errors.fromStrings(m1, ms*)`,
`Errors.merge(errs1, errs2)`; instance methods `prependPath(pathElement)`, `unsealPath`.

## `partial.Error`, `partial.ErrorMessage`

`final case class Error(message: ErrorMessage, path: Path = Path.Empty)` with `asErrorPathMessage: (String,
ErrorMessage)` and `prependErrorPath(pathElement)`; constructors `Error.fromEmptyValue`, `Error.fromNotDefinedAt(arg)`,
`Error.fromString(msg)`, `Error.fromThrowable(t)`.

`ErrorMessage` cases and their `asString`:

| Case | `asString` |
|---|---|
| `EmptyValue` | `empty value` |
| `NotDefinedAt(arg)` | `not defined at $arg` |
| `StringMessage(message)` | `message` |
| `ThrowableMessage(throwable)` | `throwable.getMessage` |

## Paths

`partial.Path` (`Path.Empty`, `asString`) is a list of `partial.PathElement`s:

| Element | `asString` | Produced for |
|---|---|---|
| `Accessor(name)` | `name` (joined with `.`) | fields, getters |
| `Index(index)` | `(index)` | collection / `Array` elements |
| `MapValue(key)` | `(key)` | map values |
| `MapKey(key)` | `keys(key)` | map keys |
| `Const(targetPath)` | `<const for _.c>` | `withFieldConstPartial` |
| `Computed(targetPath)` | `<computed for _.c>` | `withFieldComputedPartial(From)` |

Examples of rendered paths: `baz.baz`, `(1).a`, `keys(Bar(None)).a`, `(Bar(Some(value))).a`,
`(0) => <computed for _.everyItem.c>` (a `Computed` element is rendered last, after ` => `).

## `partial.syntax`

```scala
import io.scalaland.chimney.partial.syntax._

(Some(1): Option[Int]).asResult                 // Value(1); None -> EmptyValue
(Left("invalid"): Either[String, Int]).asResult // StringMessage("invalid")
scala.util.Try("x".toInt).asResult              // ThrowableMessage
opt.orStringAsResult("missing x")               // also orErrorAsResult(error), orThrowableAsResult(t)
```

`.asResult` works for any `F[_]` with an implicit `partial.AsResult[F]`; built in: `Option`, `Either[String, *]`,
`Either[partial.Result.Errors, *]`, `Try`. Provide your own `AsResult` instance for other types.

## `PartialTransformer`

```scala
trait PartialTransformer[From, To] {
  def transform(src: From, failFast: Boolean): partial.Result[To]   // the single abstract method
  final def transform(src: From): partial.Result[To]                // failFast = false
  final def transformFailFast(src: From): partial.Result[To]        // failFast = true
  final def map[To2](f: To => To2): PartialTransformer[From, To2]
  final def mapPartial[To2](f: To => partial.Result[To2]): PartialTransformer[From, To2]
  final def contramap[From2](f: From2 => From): PartialTransformer[From2, To]
  final def contramapPartial[From2](f: From2 => partial.Result[From]): PartialTransformer[From2, To]
}
```

Companion:

| Method | Notes |
|---|---|
| `PartialTransformer[From, To](f: From => partial.Result[To])` | ignores `failFast`; an exception thrown by `f` becomes a `ThrowableMessage` error |
| `(src: From, failFast: Boolean) => ...` | SAM lambda, when your logic should respect `failFast` |
| `PartialTransformer.fromFunction(f: From => To)` | catches exceptions thrown by `f` |
| `PartialTransformer.liftTotal(t: Transformer[From, To])` | wraps a total transformer |
| `PartialTransformer.derive[From, To]` | derived with defaults; also the implicit/`given` providing automatic derivation |
| `PartialTransformer.define[From, To]...buildTransformer` | derived with overrides/flags |
