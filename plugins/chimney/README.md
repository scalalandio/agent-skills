# `chimney` plugin

Skills for **using** [Chimney](https://github.com/scalalandio/chimney) **2.1.2**. Chimney generates type-safe
transformations (`Transformer`, `PartialTransformer`), patching (`Patcher`) and bidirectional conversions (`Codec`,
`Iso`) at compile time, for Scala 2.13 and Scala 3 on the JVM, Scala.js and Scala Native. Docs:
<https://chimney.readthedocs.io/en/2.1.2/>.

Install: `/plugin install chimney@scalaland` (Claude Code). See the [root README](../../README.md) for other harnesses.

## Skills

**Start here**

| Skill | Covers |
|---|---|
| `chimney-getting-started` | What Chimney is, modules and dependencies (sbt, Mill, scala-cli), imports, the core API, platform/JDK requirements, which skill to load for what; API cheat sheet |
| `chimney-troubleshooting` | Reading Chimney compile errors, recursive types and implicits, Scala 3 implicit/given pitfalls, `.enableMacrosLogging` and debug imports/settings, flame graphs, derivation timeout, bugs fixed per version |
| `chimney-migration` | Upgrading from Chimney 1.x to 2.x and from older 0.x lines; coming from Scala Automapper, Henkan and Ducktape |

**Deriving and customizing**

| Skill | Covers |
|---|---|
| `chimney-transformations` | Total `Transformer`s: every supported shape (case classes, POJOs/Beans, tuples, `AnyVal`, sealed/enums, `Option`, `Either`, collections, generics, singletons, custom constructors), field/subtype/constructor overrides, flags, name matching, merging several sources, custom and recursive transformers |
| `chimney-partial-transformations` | `PartialTransformer`s, the `partial.Result` API, error paths, fail-fast mode, partial overrides, total vs partial implicit priority |
| `chimney-patching` | `Patcher`s: updating case classes with patches, `Option`/`Either`/collection patch semantics and their flags, ignoring fields |
| `chimney-flags-and-derivation` | Shared `TransformerConfiguration`/`PatcherConfiguration`, project-wide `-Xmacro-settings`, scoped flags, unused-field/unmatched-subtype checks, nested customization, automatic vs semiautomatic vs inlined derivation, performance, derivation policy; full flag reference |
| `chimney-cookbook` | Recipes: `Iso`/`Codec` bidirectional mappings, adapting existing type class instances, JSON naming conventions, enums to/from `String`, lens-like updates, mixing Scala 2.13 and Scala 3 types |

**Integrations**

| Skill | Covers |
|---|---|
| `chimney-integrations` | Built-in `java.util` support, `chimney-cats` (`Validated`, cats instances), Kindlings cats collections integration, `chimney-protobufs` (ScalaPB `oneof`, enums, `UnknownFieldSet`, well-known types), third-party integrations |
| `chimney-custom-integration` | Making your own types work everywhere: smart constructors and newtypes, custom default values, optional, collection and outer types, custom error types, Hearth and Chimney macro extensions |
