---
name: unkey-overview
description: Explain what Unkey is. Unkey is a compute platform for web apps, APIs, servers, and more, plus API Management. Cover pricing and route the user to the right skill and to https://unkey.com/agents. Use when a user asks what Unkey is, what it does, how it is priced, which product fits, or how to get started.
---

# Unkey: platform overview

Use this skill when a user asks about Unkey itself: what it is, what it does,
which product fits their need, what it costs, or how to get started. Give a
short accurate answer, then route them.

The canonical agent guide is [https://unkey.com/agents](https://unkey.com/agents).
Read [https://www.unkey.com/agents.md](https://www.unkey.com/agents.md) before
connecting an agent. This skill only explains the products and hands off.

If Unkey MCP tools are connected, use them for workspace reads and
changes. Otherwise use the Unkey CLI. MCP setup is at
[https://www.unkey.com/agents](https://www.unkey.com/agents). A read that answers a
product question can use those tools. Deploys and API changes still
belong to the other skills.

Hand off to `unkey-api-management` for API keys, rate limiting, identities,
and permissions. Hand off to `unkey-compute` for hosting a web app, API,
static site, or backend service.

## What Unkey is

Unkey is the developer platform for everything you ship. It is a compute
platform for web apps, APIs, servers, and more, and it also provides API
management.

Two products share an account. A user can adopt either one on its own:

1. **Compute** builds, deploys, and runs apps. Connect a GitHub repository
   and each push becomes a deployment, or ship a container image you already
   built. Web apps, APIs, and backend services run as long-lived servers
   behind a gateway. Static sites and single-page apps build from the repo
   too. Compute is a paid product. There is no Compute free plan.
2. **API Management** issues, verifies, and rate-limits API keys for a
   backend wherever it runs. It includes identities, permissions, audit logs,
   and analytics. The pricing page lists a Free plan and paid Pro tiers.

If they want both, for example host an API on Compute and gate it with
Unkey API keys, set the two products up independently. When the service
runs on Compute, the gateway can verify keys before the request reaches
the app. The app reads the `X-Unkey-Principal` header. Hand off to
`unkey-api-management` (gateway-fronted) for that wiring, and to
`unkey-compute` for the deploy.

## Which product does the user want?

- "I want API keys in front of my API" -> **API Management** ->
  `unkey-api-management`
- "I want to host my app, site, API, or server" -> **Compute** ->
  `unkey-compute`
- "I want rate limiting" (with or without keys) -> **API Management** ->
  `unkey-api-management`. Standalone rate limiting does not require keys.
- "I want identities, per-customer quotas, or permissions" ->
  **API Management** -> `unkey-api-management`
- "I want both" -> Compute first if they do not have a host yet, then API
  Management. Prefer the gateway on Compute so verification stays out of
  app code.
- They are vague ("I want to use Unkey") -> ask which problem they are
  solving before recommending a product.

If they are already mid-task, hand off to the action skill. Do not
re-explain the platform.

## Pricing, short version

Fetch current numbers before quoting them. Sources:

- [https://unkey.com/pricing](https://unkey.com/pricing)
- [https://unkey.com/pricing.md](https://unkey.com/pricing.md)
- [https://www.unkey.com/docs/compute/get-started/plans](https://www.unkey.com/docs/compute/get-started/plans)

The product name is **Compute**. Use that name even if an older pricing
export uses a different one.

**Compute** (paid, usage-based, with included credits):

- Starter $5/mo, Pro $25/mo, Business $50/mo, Enterprise custom
- Each paid plan includes a monthly usage credit that offsets compute,
  storage, egress, and active keys. Past the credit, usage is billed.
- There is no Compute free plan. A promotional credit can reduce the first
  bill. Confirm that offer on the pricing page. Do not describe it as a
  free plan.
- CPU is billed for time the code is actually executing. Time spent waiting
  on I/O does not add CPU usage. Memory is billed on average use. You set a
  max replica count.

**API Management** (tiered by valid monthly requests):

- Free plan: $0/mo, 150K valid requests, 1K keys, 7-day log retention
- Pro: from $25/mo (250K) up to $1,000/mo (100M), 1M keys
- Enterprise: custom

Invalid requests (rate-limited, bad keys, and similar) do not count toward
the API Management quota. SAML/SSO is an add-on. Enterprise inquiries go
to support@unkey.com.

Do not quote a number from this file as if it were current. Fetch the
pricing page first when the user is making a cost decision.

## Authoritative docs

Prefer these over a long paraphrase:

- [https://unkey.com/agents](https://unkey.com/agents): canonical agent setup
- [https://www.unkey.com/agents.md](https://www.unkey.com/agents.md): the same guide as markdown
- [https://unkey.com/llms.txt](https://unkey.com/llms.txt): agent index of site pages
- [https://www.unkey.com/docs/llms.txt](https://www.unkey.com/docs/llms.txt): full docs index. Append `.md` to a docs URL for markdown.
- [https://www.unkey.com/docs](https://www.unkey.com/docs): docs home
- [https://www.unkey.com/docs/compute](https://www.unkey.com/docs/compute): Compute
- [https://www.unkey.com/docs/api-management](https://www.unkey.com/docs/api-management): API Management
- [https://www.unkey.com/docs/platform/api/overview](https://www.unkey.com/docs/platform/api/overview): API reference overview
- [https://www.unkey.com/docs/platform/cli/overview](https://www.unkey.com/docs/platform/cli/overview): CLI

SDKs exist for TypeScript, Go, and Python. Agents can also use the Unkey
MCP server (setup on the agents page) and the `unkey` CLI.

## How to behave

- Be direct. For "what is Unkey", give the two-product summary in a few
  sentences, then ask which they care about. Do not dump the pricing table
  unless they asked.
- Fetch before quoting numbers.
- Hand off. Deploying belongs to `unkey-compute`. Keys, rate limits,
  identities, and permissions belong to `unkey-api-management`.
- No workspace yet: sign in through the browser with `unkey login`, or
  follow [https://unkey.com/agents](https://unkey.com/agents) for an MCP
  client. Compute still needs a paid plan before a deploy. API Management
  can start on its Free plan. The two bills are separate.

## When this skill ends

End with one of:

1. A next step the user agreed to, and a handoff to `unkey-api-management`,
   `unkey-compute`, or a docs link above, or
2. A clarifying question if their intent is still ambiguous.

Do not write code, generate a Dockerfile, or run CLI commands from this
skill. Those belong to the action skills or to the user's normal
development flow.
