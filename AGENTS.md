# Maintaining `scalalandio/agent-skills`

This repository is a marketplace of agent skills for **using** Scalaland libraries (Chimney, ...) in other people's
projects. Every library is a separate plugin, so a user installs only what they work with.

What does **not** belong here: skills for maintaining or contributing to a library (build commands, release process,
repository layout, internal test conventions, macro internals). Those stay in the library's own repository.

## Layout

The Claude Code marketplace is named `scalaland` (`agent-skills` is a reserved marketplace name), so plugins are
installed as `<plugin>@scalaland`.

```
.claude-plugin/marketplace.json     # read by Claude Code, Codex, Copilot CLI and `npx skills`
.cursor-plugin/marketplace.json     # read by Cursor
skills/<library> -> ../plugins/<library>/skills   # one symlink per skill set, for plain-skills consumers
plugins/<library>/
  .claude-plugin/plugin.json        # read by Claude Code, Codex, Copilot CLI
  .cursor-plugin/plugin.json        # read by Cursor (same content as .claude-plugin/plugin.json)
  README.md                         # what the plugin covers, which library version
  skills/<library>-<topic>/SKILL.md # one folder per skill (Agent Skills format) - the real files
  skills/<library>-<topic>/*.md     # optional supporting files, linked from SKILL.md
scripts/validate.py                 # structural checks, run in CI
CLAUDE.md -> AGENTS.md
```

The skill files live inside the plugins, and `skills/<library>` is a single symlink per skill set (never one per
skill). Do not reverse it: Codex skips symlinked directories when installing a plugin, and Claude Code does not load
symlinks that point outside the installed plugin folder.

The `skills/` folders follow the open [Agent Skills](https://agentskills.io/specification) format, so harnesses
without a plugin system (OpenCode, Cursor, Gemini CLI, Copilot, ...) can use them by copying/symlinking the folders,
or through `npx skills add`.

## Skill authoring rules

1. **Frontmatter: only portable fields.** `name` (must equal the folder name, lowercase, digits and `-`, at most
   64 chars) and `description` (at most 1024 chars). Optionally `license` and `metadata`. Do **not** use
   harness-specific fields (`paths`, `user-invocable`, `allowed-tools`, `model`, ...) - other harnesses reject or
   ignore them.
2. **Prefix names with the library** (`chimney-...`): harnesses without namespacing install every skill into one flat
   folder.
3. **The description decides when the skill loads.** Say *what* it covers and *when* to use it, with the words a user
   or the code would contain (artifact names, imports, type names, DSL methods, error messages). Third person, no
   marketing.
4. **For users, not maintainers.** Write from the perspective of someone who added the library to their build. Never
   reference the library's internal file paths as if they were local; link to GitHub
   (`https://github.com/scalalandio/<repo>/blob/<tag>/...`) or to the published docs instead.
5. **Pin the version.** Each `SKILL.md` states which library version it describes (`metadata.library-version` in
   frontmatter plus a sentence near the top), and tells the agent to check the version in the user's build and
   consult the versioned docs when it differs.
6. **Be concise; push details into supporting files.** Keep `SKILL.md` under ~400 lines. Put long tables/reference
   material into sibling `.md` files and link them with relative links, so they load only when needed.
7. **Correct over complete.** Every API, config key, import and default must be verified against the library source
   or its docs at the pinned version. When something is a known difference from another library, say so explicitly.
   When unsure, link to the docs instead of guessing.
8. **Cover the pain points.** Gotchas users actually hit (issues, FAQ, troubleshooting docs) belong in a "Gotchas"
   section, each with the symptom (error text if possible), the cause and the fix.

## Updating after a library release

1. Diff the library between the previously pinned tag and the new one (user docs, public API, changelog).
2. Update affected skills and bump `metadata.library-version` in them.
3. Bump the plugin `version` in `plugins/<lib>/.claude-plugin/plugin.json` and `plugins/<lib>/.cursor-plugin/plugin.json`
   (versions live only in the plugin manifests, never in the marketplace entries). The plugin version
   follows the library version; use a `-N` suffix (e.g. `2.1.1-1`) for skill-only fixes between releases.
4. Run `python3 scripts/validate.py` (also runs in CI) and, if available, `claude plugin validate .`.

## Keeping skills in sync with the library

The library repositories are the source of truth. Their agent instructions (e.g. Chimney's `AGENTS.md`, section
"Agent skills") require every user-visible change to update the library's user docs, and to describe the needed
skill changes in an `## agent-skills` section of the PR description.

Skills describe the **released** version, so changes for unreleased behaviour are never pushed to `master` directly:

- Each library has one running **draft** PR here: branch `<lib>-next`, titled `<lib>: next release (merge after
  release)`. After a library PR merges, its `## agent-skills` section is applied to that branch, and one line is
  added to the draft PR body. Fixed bugs are marked `fixed after <last-tag>`. Versions are not bumped yet. The branch
  is rebased when `master` moves.
- Before the library release, the draft PR gets the version bumps described above, and `fixed after <last-tag>`
  becomes `fixed in <version>`. It is retitled `<lib> <version> (merge after release)`.
- It is marked ready and merged only after the release is on Maven Central and its docs are published.
- Fixes to skills that are wrong about an already released version go to `master` directly.

When a skill and the library's docs disagree, check the library sources, fix the skill, and report (or fix) the docs.

## Adding a new library plugin

1. Create `plugins/<lib>/` with both plugin manifests, a `README.md` and `skills/`.
   Link the skill set: `ln -s ../plugins/<lib>/skills skills/<lib>`.
2. Add the plugin to `.claude-plugin/marketplace.json` and `.cursor-plugin/marketplace.json`, with
   `"source": "./plugins/<lib>"` (the `./` prefix is required by `npx skills`; do not set `metadata.pluginRoot`).
3. Add it to the table in the root `README.md`.
4. Run the validator.
