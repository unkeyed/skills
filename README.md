# Unkey Skills for AI Coding Agents

Agent-agnostic skills that help AI coding assistants (Claude Code, Cursor,
Codex, and others) work with [Unkey](https://unkey.com). Unkey is a compute
platform for web apps, APIs, servers, and more, plus API management.

- **Compute** builds, deploys, and runs web apps, static sites, APIs, and
  backend services. A GitHub repository is the usual source. A prebuilt
  container image is the other. Compute is paid.
- **API Management** issues and verifies API keys, rate limits, identities,
  and permissions for a backend wherever it runs.

Each skill is one Markdown file with YAML frontmatter. Any agent that can
read instructions from a file can use them.

The canonical agent guide is [https://unkey.com/agents](https://unkey.com/agents).
Read that, and [https://www.unkey.com/agents.md](https://www.unkey.com/agents.md),
before these skills when you are connecting an agent.

## Skills in this repo

| Skill | What it does |
|---|---|
| [`unkey-overview/SKILL.md`](./unkey-overview/SKILL.md) | What Unkey is, how Compute and API Management differ, where pricing lives, and which skill to use next. |
| [`unkey-api-management/SKILL.md`](./unkey-api-management/SKILL.md) | Integrate API Management: keys, standalone rate limiting, identities, permissions, analytics, and audit logs. |
| [`unkey-compute/SKILL.md`](./unkey-compute/SKILL.md) | Deploy to Compute. GitHub is the default and does not require a Dockerfile. `unkey deploy` is for a prebuilt image. |

## Installing

From the project where you want the skills:

```bash
npx skills add unkeyed/skills
```

That is the [skills installer](https://github.com/vercel-labs/skills). It
finds the three skills in this repo and installs each one as its own
folder. A project install writes them to `.agents/skills/<skill-name>/`.
Claude Code reads `.claude/skills/`, so the installer symlinks
`.claude/skills/<skill-name>` to that folder. Cursor and Codex read
`.agents/skills` directly. Add `-g` for every project on the machine
(`~/.agents/skills`, with the Claude Code link under
`~/.claude/skills/<skill-name>`). Add `-y` to skip the prompts. If you
limit the install to Claude Code alone (`-a claude-code`), the files are
copied into `.claude/skills/<skill-name>/` instead.

### Claude Code

Claude Code loads one folder per skill. The file it reads is
`~/.claude/skills/<skill-name>/SKILL.md` for every project on the machine,
or `.claude/skills/<skill-name>/SKILL.md` for one repository. See
[Claude Code skills](https://code.claude.com/docs/en/skills).

Do not clone this repo into `~/.claude/skills/unkeyed` or
`.claude/skills/unkeyed`. That puts each `SKILL.md` one folder too deep,
and Claude Code will not see the skill.

The `npx skills add` command above creates the right folders. To copy
them by hand:

```bash
git clone https://github.com/unkeyed/skills.git
mkdir -p ~/.claude/skills
cp -R skills/unkey-overview skills/unkey-api-management skills/unkey-compute ~/.claude/skills/
```

For one repository, copy those three folders into `.claude/skills/`
instead. If a skill does not show up in the session you already have
open, run `/reload-skills`.

You can also install them as a Claude Code plugin. This repo is a
marketplace. In a Claude Code session:

```text
/plugin marketplace add unkeyed/skills
/plugin install unkey@unkeyed-skills
```

`unkeyed/skills` is the GitHub repository. `unkeyed-skills` is the
marketplace name in `.claude-plugin/marketplace.json`, and `unkey` is the
plugin name. The same commands work in a shell as
`claude plugin marketplace add unkeyed/skills` and
`claude plugin install unkey@unkeyed-skills`. After install, the skills
are `/unkey:unkey-overview`, `/unkey:unkey-api-management`, and
`/unkey:unkey-compute`. If a session was already open, run
`/reload-plugins`.

### Cursor

Cursor loads skills from `.cursor/skills/` or `.agents/skills/` in the
project, and from `~/.cursor/skills/` or `~/.agents/skills/` for every
project on the machine. Each skill is a folder that contains `SKILL.md`.
See [Cursor skills](https://cursor.com/docs/skills).

`npx skills add unkeyed/skills` already fills `.agents/skills/`, which
Cursor reads. To copy by hand, put `unkey-overview/`,
`unkey-api-management/`, and `unkey-compute/` in one of those four
directories. Cursor does not load these files from `.cursor/rules/*.mdc`.

### Codex

Codex reads `.agents/skills` from the directory where you start it, and
from each parent directory up to the repository root. It also reads
`~/.agents/skills` for skills you want in every repository. See
[Build skills](https://learn.chatgpt.com/docs/build-skills.md).

`npx skills add unkeyed/skills` installs into `.agents/skills`. To copy
by hand, put each skill folder in `.agents/skills/<skill-name>/` or
`~/.agents/skills/<skill-name>/`.

### Gemini CLI

Install one skill folder at a time. `--path` is that folder in this
repo. `--consent` skips the security confirmation. The default scope is
your user (`~/.gemini/skills/` or `~/.agents/skills/`). Add
`--scope workspace` to install into the current project (`.gemini/skills/`
or `.agents/skills/`). See
[Gemini CLI skills](https://geminicli.com/docs/cli/skills.md).

```bash
gemini skills install https://github.com/unkeyed/skills.git --path unkey-overview --consent
gemini skills install https://github.com/unkeyed/skills.git --path unkey-api-management --consent
gemini skills install https://github.com/unkeyed/skills.git --path unkey-compute --consent
```

## How the skills compose

- `unkey-overview` explains the products and stops there. It does not write
  code or run commands. It routes to the other two skills.
- `unkey-api-management` integrates keys, rate limits, identities, or
  permissions, including gateway checks on Compute.
- `unkey-compute` deploys an app. It starts from GitHub and the automatic
  build. It adds a Dockerfile only when detection is not enough, and it
  uses `unkey deploy` only for an image that already exists.

Load all three if you want. They refer to each other by skill name.

## Contributing

These skills drift as pricing, the CLI, and the docs change. If something
is stale, open an issue or a pull request.

Sources the skills point at:

- [https://unkey.com/agents](https://unkey.com/agents)
- [https://unkey.com/llms.txt](https://unkey.com/llms.txt)
- [https://unkey.com/pricing](https://unkey.com/pricing)
- [https://www.unkey.com/docs](https://www.unkey.com/docs)
- [https://www.unkey.com/docs/platform/cli/overview](https://www.unkey.com/docs/platform/cli/overview)
- [https://www.unkey.com/docs/compute/build/overview](https://www.unkey.com/docs/compute/build/overview)

## License

MIT.
