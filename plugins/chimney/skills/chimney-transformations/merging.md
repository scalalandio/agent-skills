# Chimney 2.1.1 merging multiple sources (`withFallback`)

Combine one main source with one or more fallback values into a single target, e.g. reassembling a flat DTO from
pieces:

```scala
case class UserDto(id: Long, firstName: String, lastName: String, createdAt: Instant, updatedAt: Instant)
case class User(id: User.ID, data: User.Data, meta: User.Meta)
object User {
  case class ID(id: Long)
  case class Data(firstName: String, lastName: String)
  case class Meta(createdAt: Instant, updatedAt: Instant)
}

user.id.into[UserDto]
  .withFallback(user.data)
  .withFallback(user.meta)
  .transform

// only for a part of the source:
Nested(User.ID(128L)).into[Nested[UserDto]]
  .withFallbackFrom(_.value)(user.data)
  .withFallbackFrom(_.value)(user.meta)
  .transform
```

The main source is the one addressed by selectors in other overrides (`withFieldRenamed(_.x, ...)` etc.). Works on
`into`/`intoPartial`/`define` builders. **If `From <: To`, the value is upcast and no merging happens.**

## Case classes / POJOs

For each target field:

1. an explicit override (`withFieldConst`, `withFieldComputed`, `withFieldRenamed`, ...) wins;
2. otherwise a same-named field of the source is converted; same-named fields of fallbacks become ITS fallbacks
   (merging is **recursive** for nested case classes);
3. otherwise the first fallback (in the order given) with a same-named field is used;
4. otherwise enabled defaults (`enableDefaultValues`, `enableOptionDefaultsToNone`) apply.

All flags and overrides work as for a single source. Order expresses priority:
`mostImportant.into[R].withFallback(lessImportant).withFallback(leastImportant)`.

```scala
case class Foo(a: Int, b: String)
case class Bar(b: String, c: Long)
case class Baz(c: Long, d: String)
case class Result(a: Int, b: String, c: Long, d: String, e: Int)

Foo(1, "2").into[Result].withFallback(Bar("3", 4L)).withFallback(Baz(5L, "6")).withFieldConst(_.e, 7).transform
// Result(1, "2", 4L, "6", 7)
```

## With at least one tuple

If the source, the target or any fallback is a tuple, values of the source and then of each fallback are
concatenated and assigned **by position**:

```scala
Foo("1", 2).into[(String, Int, String, Int)].withFallback(Bar("3", 4)).transform // ("1", 2, "3", 4)
("1", 2).into[Baz].withFallback(Bar("3", 4)).transform                         // Baz("1", 2, "3", 4)
```

## `AnyVal`s

`AnyVal` sources and fallbacks (and wrappers, with `enableNonAnyValWrappers`) are unwrapped automatically:
`ValueType(Foo("a")).into[Baz].withFallback(ValueType(Bar("b"))).transform`.

## `sealed`/`enum` with a case class

Each source subtype is converted into the matching target subtype, all sharing the same fallbacks:

```scala
(Foo.One(10): Foo).into[Baz].withFallback(Bar(true)).transform // Baz.One(10, c = true)
```

## `Option`, `Either`, collections

When source, target and fallbacks are all `Option`s (or all `Either`s, or all collections), by default only the
source value is used. Opt into merging:

| Flag | Result |
|---|---|
| `enableOptionFallbackMerge(SourceOrElseFallback)` | `src.orElse(fallback1).orElse(fallback2)` |
| `enableOptionFallbackMerge(FallbackOrElseSource)` | `fallback2.orElse(fallback1).orElse(src)` |
| `enableEitherFallbackMerge(SourceOrElseFallback)` / `(FallbackOrElseSource)` | the same with `Either#orElse` |
| `enableCollectionFallbackMerge(SourceAppendFallback)` | `src ++ fallback1 ++ fallback2` |
| `enableCollectionFallbackMerge(FallbackAppendSource)` | `fallback2 ++ fallback1 ++ src` |

```scala
Option.empty[Foo].into[Option[Bar]]
  .withFallback(Option(Foo("fallback1")))
  .withFallback(Option(Baz("fallback2")))
  .enableOptionFallbackMerge(SourceOrElseFallback)
  .transform                                              // Some(Bar("fallback1"))

List(Foo("source")).into[Vector[Bar]]
  .withFallback(Array(Foo("fallback1")))
  .withFallback(Set(Baz("fallback2")))
  .enableCollectionFallbackMerge(SourceAppendFallback)
  .transform                                              // Vector(source, fallback1, fallback2)
```

Disable with `disableOptionFallbackMerge` / `disableEitherFallbackMerge` / `disableCollectionFallbackMerge`.
