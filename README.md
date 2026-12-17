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

### Claude Code

Clone into a skills directory:

```bash
# User-level, available in every project
git clone https://github.com/unkeyed/skills ~/.claude/skills/unkeyed

# Or project-level, committed with the codebase
git clone https://github.com/unkeyed/skills .claude/skills/unkeyed
```

Claude Code loads `SKILL.md` files in subdirectories. Restart the session
(or run `/reload`) and the skills show up in the skill list.

### Cursor

Cursor reads project rules from `.cursor/rules/*.mdc`. Copy each skill:

```bash
mkdir -p .cursor/rules
cp unkey-overview/SKILL.md .cursor/rules/unkey-overview.mdc
cp unkey-api-management/SKILL.md .cursor/rules/unkey-api-management.mdc
cp unkey-compute/SKILL.md .cursor/rules/unkey-compute.mdc
```

### Codex, Aider, Continue, or any other agent

Point the agent at the skill file in this repo, or paste it into the
agent's instructions (`AGENTS.md` or the equivalent). The YAML frontmatter
is informational. Agents that do not recognize it can ignore it.

### Generic LLM

Each `SKILL.md` is a self-contained prompt. Pass it to the model with the
user's request.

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
