# Scalaland agent skills

Agent skills for **using** [Scalaland](https://github.com/scalalandio)'s Scala libraries. They teach coding agents
(Claude Code, Codex, OpenCode, Cursor, GitHub Copilot, Gemini CLI, ...) the current API, configuration and gotchas,
so the agent writes code that compiles and behaves as intended.

Each library is a separate plugin. Install only the ones your project uses.

| Plugin | Library version | For |
|---|---|---|
| [`chimney`](plugins/chimney) | [Chimney](https://github.com/scalalandio/chimney) 2.1.2 | Deriving and customizing `Transformer`, `PartialTransformer`, `Patcher`, `Codec` and `Iso`: supported types, field/subtype overrides, flags, partial results and errors, integrations (cats, ScalaPB, smart constructors, custom types, macro extensions), migration from Chimney 1.x and other mapping libraries, troubleshooting |

The skills describe the library version shown above. They also tell the agent to check the version in your build
and to consult the documentation of that version when it differs.

These skills are for library **users**. Skills for maintaining or contributing to a library live in that library's
repository.

## Installation

In the commands below, replace `chimney` with the plugin you want (currently only `chimney`). The marketplace is
called `scalaland`.

### Claude Code

```
/plugin marketplace add scalalandio/agent-skills
/plugin install chimney@scalaland
```

or from the shell:

```bash
claude plugin marketplace add scalalandio/agent-skills
claude plugin install chimney@scalaland --scope project   # or --scope user
```

Skills from a plugin are namespaced, e.g. `/chimney:chimney-transformations`. Claude loads them automatically when they are
relevant. To update later, run `/plugin marketplace update scalaland`.

**Sharing the setup with your team.** Commit this to `.claude/settings.json` in your project:

```json
{
  "extraKnownMarketplaces": {
    "scalaland": {
      "source": { "source": "github", "repo": "scalalandio/agent-skills" }
    }
  },
  "enabledPlugins": {
    "chimney@scalaland": true
  }
}
```

Teammates are offered the marketplace after they trust the folder. Each of them then installs the plugin once with
`claude plugin install chimney@scalaland --scope project`.

### OpenAI Codex

Codex reads the same marketplace:

```bash
codex plugin marketplace add scalalandio/agent-skills
codex plugin add chimney@scalaland
```

In the TUI, `/plugins` lets you browse the marketplace. You can also install a single skill with the bundled
`$skill-installer` skill. Give it a skill folder from this repository, e.g. `skills/chimney/chimney-transformations`.

### GitHub Copilot CLI

```bash
copilot plugin marketplace add scalalandio/agent-skills
copilot plugin install chimney@scalaland
```

### Cursor

Open *Customize* → *Plugins* → *From GitHub Repository* and enter `scalalandio/agent-skills`. Then pick the plugins you
want. Cursor reads `.cursor-plugin/marketplace.json`.

### OpenCode, Gemini CLI and other harnesses

These harnesses read plain skill folders: OpenCode reads `.opencode/skills`, `.claude/skills` and `.agents/skills`,
Gemini CLI reads `.gemini/skills` and `.agents/skills`. The simplest way to install skills there is the
[`skills`](https://github.com/vercel-labs/skills) CLI. It knows where each agent looks for skills:

```bash
# all skills of one plugin, for OpenCode, into the current project
npx skills add https://github.com/scalalandio/agent-skills/tree/master/skills/chimney -a opencode

# pick skills interactively, for several agents at once
npx skills add scalalandio/agent-skills -a opencode -a gemini-cli -a codex

# list what is available
npx skills add scalalandio/agent-skills --list
```

Add `-g` to install for your user instead of the project. Run `npx skills update` to update later.

Other options:

- **OpenCode without `npx`**: clone this repository and add the plugin's skills folder to `opencode.json`:
  `{ "skills": ["/path/to/agent-skills/skills/chimney"] }`.
- **Gemini CLI**: `gemini skills install https://github.com/scalalandio/agent-skills.git --path skills/chimney/chimney-transformations`.
- **GitHub CLI**: `gh skill install scalalandio/agent-skills chimney-transformations --agent <agent>`.
- **Manually**: copy (or symlink) `skills/<plugin>/*` into the skills directory of your agent.
  `.agents/skills/` in your project is read by most harnesses.

## Repository layout

```
.claude-plugin/marketplace.json   # Claude Code, Codex, Copilot CLI, npx skills
.cursor-plugin/marketplace.json   # Cursor
skills/<library>                  # symlink to plugins/<library>/skills - the plain skill set
plugins/<library>/
  .claude-plugin/plugin.json
  .cursor-plugin/plugin.json
  skills/<library>-<topic>/SKILL.md
```

Skills use the open [Agent Skills](https://agentskills.io/specification) format, with only portable frontmatter.

## Contributing

Corrections are welcome, especially when a skill led an agent astray. Please open an issue or a PR with the
library version, what the agent did, and what it should have done. See [AGENTS.md](AGENTS.md) for the authoring
rules and the release-update checklist. Run `python3 scripts/validate.py` before you submit.

## License

[Apache License 2.0](LICENSE)
