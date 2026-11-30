---
name: chimney-patching
description: >-
  Updating a value with a patch object using Chimney Patchers (io.scalaland.chimney.Patcher,
  obj.patchUsing(patch), obj.using(patch).patch, Patcher.derive, Patcher.define[A, Patch].buildPatcher). Covers
  update forms / PATCH DTOs applied to case classes, withFieldConst / withFieldComputed /
  withFieldComputedFrom / withFieldIgnored overrides, withPatchedValueFlag, AnyVal fields, Option / Either /
  collection patch semantics and their flags (ignoreNoneInPatch / clearOnNoneInPatch, ignoreLeftInPatch /
  useLeftOnLeftInPatch, appendCollectionInPatch / overrideCollectionInPatch, ignoreRedundantPatcherFields /
  failRedundantPatcherFields), Option[Option[A]] updates, PatcherConfiguration, patching a case class with another
  instance of itself, and keep / set / clear updates decoded from JSON. Use when code calls patchUsing or
  .using(...).patch, when a None in a patch unexpectedly clears a field, or on the error "Chimney can't derive patching
  for X with patch type Y" / "Field named 'f' not found in target patching type".
license: Apache-2.0
metadata:
  library: chimney
  library-version: "2.1.2"
---

# Chimney patching

A `Patcher[A, Patch]` takes a value `obj: A` and a `patch: Patch` and returns an updated `A`: every field of the patch
overwrites the field of the same name in `obj`, every field of `A` absent from the patch is kept. Patch values do not
have to have the same type as the patched field - Chimney converts them with its `Transformer` logic (wrapping /
unwrapping `AnyVal`s, nested case classes, collections, ...).

Version: written for Chimney 2.1.2. Check the version in the user's build (`build.sbt` / `build.mill` /
`project.scala` `//> using dep`); if it differs, prefer the docs for that version:
<https://chimney.readthedocs.io/en/2.1.2/supported-patching/> (replace 2.1.2 with the version used).

Related skills: flags in general, project-wide `-Xmacro-settings` and the derivation policy are in
`chimney-flags-and-derivation`; transformations (which Patchers reuse for field values) in `chimney-transformations`;
debugging derivation in `chimney-troubleshooting`.

## Entry points

```scala
import io.scalaland.chimney.dsl._  // Scala 3: import io.scalaland.chimney.dsl.* also works
import io.scalaland.chimney.Patcher
```

| Syntax | What it does |
|---|---|
| `obj.patchUsing(patch)` | summons a user-defined `Patcher[A, Patch]`, or derives one with defaults |
| `obj.using(patch).patch` | uses a user-defined `Patcher` if there is one and no customization, otherwise generates inlined code (no `Patcher` allocated) |
| `obj.using(patch).<customizations>.patch` | inlined patching with overrides/flags (any implicit `Patcher[A, Patch]` is ignored) |
| `Patcher.derive[A, Patch]` | new `Patcher` instance with defaults (for an `implicit val`) |
| `Patcher.define[A, Patch].<customizations>.buildPatcher` | new `Patcher` instance with overrides/flags |

`Patcher` is a SAM trait: `trait Patcher[A, Patch] { def patch(obj: A, patch: Patch): A }`, so a hand-written instance
can be a lambda `(obj, patch) => ...`. An implicit `Patcher` in scope is used by `patchUsing` and for nested fields, but
cannot cooperate with path selectors in overrides. `Patcher.AutoDerived` still exists only as a type alias of `Patcher`
(kept for migration from 1.x).

## Basic update

```scala
case class Email(address: String) extends AnyVal
case class Phone(number: Long) extends AnyVal
case class User(id: Int, email: Email, phone: Phone)
case class UserUpdateForm(email: String, phone: Long)

val user = User(10, Email("abc@domain.com"), Phone(1234567890L))
user.patchUsing(UserUpdateForm("xyz@domain.com", 123123123L))
// User(10, Email("xyz@domain.com"), Phone(123123123L)) - id kept, String/Long wrapped into AnyVals

implicit val userPatcher: Patcher[User, UserUpdateForm] = Patcher.derive[User, UserUpdateForm]
```

Nested case classes are patched recursively: `Nested(Foo(...)).patchUsing(Nested(FooPatch(...)))` patches the inner
`Foo` field by field instead of replacing it. `AnyVal` works in every combination: `Foo[String]` with `Bar[Wrapper]`,
`Foo[Wrapper]` with `Bar[String]`, `Foo[Wrapper]` with `Bar[Wrapper]`.

## Overrides

Paths in `withFieldConst` / `withFieldComputed` / `withPatchedValueFlag` select the **patched value** (`A`); paths in
`withFieldIgnored` and the first argument of `withFieldComputedFrom` select the **patch**.

| Override | What it does |
|---|---|
| `.withFieldConst(_.aField, value)` | set `aField` to `value`, regardless of the patch |
| `.withFieldComputed(_.aField, patch => ...)` | set `aField` to a value computed from the whole patch |
| `.withFieldComputedFrom(_.patchField)(_.aField, patchField => ...)` | set `aField` from one patch field (selector on the patch, then on `A`) |
| `.withFieldIgnored(_.patchField)` | do not use `patchField` and do not complain that `A` has no such field |
| `.withPatchedValueFlag(_.aField).<flag>` | apply a patcher flag only to `aField` and everything below it |

Selectors can go through `.matchingSome`, `.matchingLeft`, `.matchingRight`, `.everyItem`, `.everyMapKey`,
`.everyMapValue` and `.matching[Subtype]`, e.g. `.withFieldConst(_.everyItem.aField, value)` or
`.withFieldComputedFrom(_.matchingSome.patchField)(_.matchingSome.aField, f)`. Overrides chain.

```scala
case class Wrapper[A](value: A)

wrappedUser.using(wrappedForm)
  .withFieldComputedFrom(_.value.phone)(_.value.id, phone => phone.toInt)
  .patch

Patcher.define[User, UserUpdateForm]
  .withFieldConst(_.id, 20)
  .buildPatcher

Nested(User(1, "Adam", None))
  .using(Nested(UserPatch("John", Some(10), 10)))
  .withPatchedValueFlag(_.value).ignoreRedundantPatcherFields // flag scoped to one field
  .patch
```

## Redundant patch fields

A patch field with no counterpart in `A` is a compile error by default (it protects against typos):

```text
Chimney can't derive patching for User with patch type UserUpdateForm

Field named 'address' not found in target patching type User!
```

Fix either with `.withFieldIgnored(_.address)` (only this field) or `.ignoreRedundantPatcherFields` (all extra fields).
`.failRedundantPatcherFields` turns the check back on when an implicit `PatcherConfiguration` disabled it.

## `Option`, `Either` and collection semantics

### Patching a non-`Option` field with `Option`

`A` patched with `Option[B]`: `Some(b)` converts `b` and replaces the field, `None` keeps the old value. No flag needed.

### `Option` field patched with `Option` - `None` clears by default

| `obj.f` | `patch.f` | result (default) | result with `.ignoreNoneInPatch` |
|---|---|---|---|
| `None` | `Some(v)` | `Some(v)` | `Some(v)` |
| `Some(v1)` | `Some(v2)` | `Some(v2)` | `Some(v2)` |
| `None` | `None` | `None` | `None` |
| `Some(v)` | `None` | **`None` (cleared)** | **`Some(v)` (kept)** |

`.clearOnNoneInPatch` restores the default when an implicit config enabled `ignoreNoneInPatch`.

### `Either` field patched with `Either` - `Left` replaces by default

| `obj.f` | `patch.f` | result (default) | result with `.ignoreLeftInPatch` |
|---|---|---|---|
| `Left(e)` | `Right(v)` | `Right(v)` | `Right(v)` |
| `Right(v1)` | `Right(v2)` | `Right(v2)` | `Right(v2)` |
| `Left(e1)` | `Left(e2)` | `Left(e2)` | `Left(e2)` |
| `Right(v)` | `Left(e)` | **`Left(e)`** | **`Right(v)` (kept)** |

`.ignoreLeftInPatch` treats the `Either` as `Right`-biased; `.useLeftOnLeftInPatch` restores the default.

### Collection field patched with a collection - replaces by default

`List("John")` patched with `Vector("Jane")` gives `List("Jane")` (the collection type is converted).
`.appendCollectionInPatch` appends instead: `List("John", "Jane")`. `.overrideCollectionInPatch` restores the default.

### Unambiguous updates (no flag needed)

Wrap the patch field in one more `Option` and the meaning is fixed regardless of flags: `None` = keep, `Some(x)` =
replace with `x`.

| Patched field | Patch field | `None` | `Some(x)` |
|---|---|---|---|
| `Option[A]` | `Option[Option[B]]` | keep | set to `x` (`Some(Some(b))` sets, `Some(None)` clears) |
| `Either[A, B]` | `Option[Either[C, D]]` | keep | set to `x` |
| `Collection1[A]` | `Option[Collection2[B]]` | keep | replace with `x` |

```scala
case class User(name: Option[String], age: Option[Int])
case class UserPatch(name: Option[Option[String]], age: Option[Option[Int]])

User(Some("John"), Some(30)).patchUsing(UserPatch(None, None))               // User(Some("John"), Some(30))
User(Some("John"), Some(30)).patchUsing(UserPatch(Some(Some("Jane")), None)) // User(Some("Jane"), Some(30))
User(Some("John"), Some(30)).patchUsing(UserPatch(Some(None), None))         // User(None, Some(30))
```

## Flags

| Flag | `-Xmacro-settings` key | Effect |
|---|---|---|
| `.ignoreRedundantPatcherFields` / `.failRedundantPatcherFields` | `chimney.patcher.IgnoreRedundantPatcherFields=true/false` | allow patch fields missing in `A` (default: fail) |
| `.ignoreNoneInPatch` / `.clearOnNoneInPatch` | `chimney.patcher.IgnoreNoneInPatch=true/false` | `None` keeps the old value (default: clears) |
| `.ignoreLeftInPatch` / `.useLeftOnLeftInPatch` | `chimney.patcher.IgnoreLeftInPatch=true/false` | `Left` keeps the old value (default: replaces) |
| `.appendCollectionInPatch` / `.overrideCollectionInPatch` | `chimney.patcher.AppendCollectionInPatch=true/false` | append collections (default: replace) |
| `.enableMacrosLogging` / `.disableMacrosLogging` | `chimney.patcher.MacrosLogging=true/false` | print the derivation log and generated code |

Where flags can be set (later wins): `-Xmacro-settings` (project-wide) < implicit `PatcherConfiguration` (scope) <
flags on `.using(...)` / `Patcher.define` (one derivation) < `.withPatchedValueFlag(path)` (one subtree).

```scala
// Scala 2 - every patching derived in this scope (patchUsing, using.patch, Patcher.derive/define)
implicit val patcherCfg = PatcherConfiguration.default.ignoreNoneInPatch

// Scala 3 - an implicit/given needs a type, so use transparent inline to keep the inferred flags type
transparent inline given PatcherConfiguration[?] = PatcherConfiguration.default.ignoreNoneInPatch
```

```scala
// build.sbt - one option per setting
scalacOptions += "-Xmacro-settings:chimney.patcher.IgnoreNoneInPatch=true"
```

## Recipes

### Patching a case class with another instance of the same case class

Without overrides the patch simply wins in every field; exclude the fields that should stay:

```scala
case class Foo(a: String, b: String)

Foo("a", "b").using(Foo("c", "d")).withFieldIgnored(_.a).patch // Foo("a", "d")
```

### Keep / set / clear for an `Option` field decoded from JSON

JSON has no way to tell `Some(None)` from `None`, so a JSON patch with `Option[Option[A]]` cannot express "clear".
If only two outcomes are needed, choose one meaning of `None` (default clear, or `ignoreNoneInPatch` for keep). For all
three, model them explicitly in the API and turn them into the unambiguous `Option[Option[A]]` with a small implicit
`Patcher`:

```scala
sealed trait OptionalUpdate[+A] extends Product with Serializable {
  def toOption: Option[Option[A]] = this match {
    case OptionalUpdate.Set(value) => Some(Some(value))
    case OptionalUpdate.Clear      => Some(None)
    case OptionalUpdate.Keep       => None
  }
}
object OptionalUpdate {
  case class Set[A](value: A) extends OptionalUpdate[A]
  case object Clear extends OptionalUpdate[Nothing]
  case object Keep extends OptionalUpdate[Nothing]
  // + JSON codecs, e.g. circe-generic-extras with withDiscriminator("action").withSnakeCaseConstructorNames
}

case class Foo(field: Option[String], anotherField: String)
case class FooUpdate(field: OptionalUpdate[String])

implicit def patchWithOptionalUpdate[A](implicit
    inner: Patcher[Option[A], Option[Option[A]]]
): Patcher[Option[A], OptionalUpdate[A]] = (obj, patch) => obj.patchUsing(patch.toOption)

Foo(Some("old"), "x").patchUsing(FooUpdate(OptionalUpdate.Clear))  // Foo(None, "x")
Foo(Some("old"), "x").patchUsing(FooUpdate(OptionalUpdate.Keep))   // Foo(Some("old"), "x")
```

(The docs' version of this recipe uses `Patcher.AutoDerived[...]`, which in 2.x is the same type as `Patcher`.)

### Validating before patching

Patchers are total. If decoding a patch field can fail (`String` into a refined id, ...), first transform the raw
request into a validated patch type with a `PartialTransformer` (`chimney-partial-transformations`), then patch with
the result.

## Gotchas

- **`Field named 'x' not found in target patching type A!`** - the patch has a field that `A` lacks. Use
  `.withFieldIgnored(_.x)`, or `.ignoreRedundantPatcherFields` if extra fields are expected; check for a typo first.
- **A `None` in the patch wiped an `Option` field** - default semantics for `Option` patched with `Option` is "clear".
  Use `.ignoreNoneInPatch` (or the implicit/global equivalent), or change the patch field to `Option[Option[A]]` for
  explicit keep / set / clear. For a non-`Option` field patched with `Option`, `None` already means "keep".
- **A `Left` in the patch replaced a `Right`** - default for `Either` patched with `Either`; use `.ignoreLeftInPatch`
  or an `Option[Either[...]]` patch field.
- **Collection got replaced instead of extended** - use `.appendCollectionInPatch`; it has no effect for
  `Option[collection]` patch fields, which always mean keep / replace.
- **Patching with the same type changed everything** - `a.patchUsing(b)` with `b: A` takes all fields from `b`; list
  the fields to keep with `.withFieldIgnored`.
- **Implicit `Patcher` ignored** - `.using(patch)` with any override or flag generates new code instead of calling
  the implicit; call `patchUsing` (or `.using(patch).patch` with no customization) to use it.
- **Scala 3: "result type of implicit definition needs to be given explicitly"** for
  `implicit val cfg = PatcherConfiguration.default...` - use
  `transparent inline given PatcherConfiguration[?] = ...`.
- **Flag should apply to one nested field only** - `.withPatchedValueFlag(_.path).<flag>`; `enableMacrosLogging`
  cannot be scoped.
- **Need to see what was generated** - `.enableMacrosLogging` on `.using(...)` / `Patcher.define`, or
  `import io.scalaland.chimney.debug._` in the file (see `chimney-troubleshooting`).
