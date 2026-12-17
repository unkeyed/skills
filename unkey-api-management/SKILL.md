---
name: unkey-api-management
description: Guide a user through Unkey API Management. Covers issuing and verifying API keys, standalone rate limiting, identities, roles and permissions, analytics, and audit logs. Use when a user wants API keys, rate limits, per-customer quotas, or permission checks, whether the API runs on Unkey Compute or somewhere else. For hosting, see unkey-compute.
---

# Unkey API Management: guided integration

Goal: wire Unkey API Management into an API. The API can run on Unkey
Compute or on any other host. This skill covers keys, rate limits,
identities, and permissions. It does not host the service. Hosting is
`unkey-compute`.

If the user is still deciding whether to use Unkey, use `unkey-overview`.

If Unkey MCP tools are connected, use them for workspace reads and
changes. Otherwise use the Unkey CLI. MCP setup is at
[https://unkey.com/agents](https://unkey.com/agents). Read
[https://www.unkey.com/agents.md](https://www.unkey.com/agents.md) when
connecting an agent. This file is the integration workflow.

Product docs:
[https://www.unkey.com/docs/api-management](https://www.unkey.com/docs/api-management).

## What API Management gives you

Most users need one or two of these, not all of them.

### 1. API keys (`keys.*`)

Issue keys, verify them on each request, and update or delete them. A key
can carry metadata, an owner id, an expiry, credits, roles, and
permissions.

Core operations:

- `keys.createKey`: issue a key. The plaintext comes back once.
- `keys.verifyKey`: the hot-path check (expiry, permissions, rate limits,
  credits) in one call.
- `keys.updateKey` / `keys.deleteKey`: lifecycle. Delete is immediate.
- `apis.listKeys`: list keys in a keyspace.

Keys belong to a **keyspace** (the docs' name for an API namespace). The
create call takes that keyspace's `apiId`. One workspace can have many
keyspaces. A key in keyspace A cannot be verified against keyspace B.

### 2. Rate limiting (`ratelimit.limit`), including standalone

Two uses:

**Per-key.** Attach limits when you create the key. `keys.verifyKey`
enforces the ones marked to auto-apply and returns the result with the
auth decision.

**Standalone.** No API key. Call `ratelimit.limit` with your own
identifier (IP, user id, route, or anything else). Use it for signup,
login, password reset, per-IP throttling, or a public endpoint. The
endpoint is `POST /v3/ratelimit.limit`. Other key procedures in this skill
are under `/v2/`. Use a current SDK so you do not call the wrong version.

A rate-limit namespace is not a keyspace. Create one with the ratelimit
namespace API, or follow
[rate limiting](https://www.unkey.com/docs/api-management/ratelimiting/overview).

For TypeScript projects that only need standalone limits, prefer
`@unkey/ratelimit` over the full API SDK.

### 3. Identities (`identities.*`)

An identity groups keys under one owner (a customer, an org, or an end
user). Passing `externalId` on `keys.createKey` creates the identity if
needed and links the key.

- Keys under one identity can share rate limits.
- Identity metadata comes back on verify.
- Removing the identity is how you revoke that owner's keys together.

Skip identities when there is no "customer" or "tenant" in the model.

### 4. Permissions and roles

Permissions are strings such as `documents.read`. Roles are named bundles
of permissions. Attach them to a key. `keys.verifyKey` accepts a
permission query and returns whether the key satisfies it. Queries support
boolean logic, and the check runs at verify time.

Skip this for a single-tenant internal API. It is extra surface with
nothing to decide.
Docs: [authorization](https://www.unkey.com/docs/api-management/authorization/overview).

### 5. Analytics

Verification outcomes over time (valid, rate-limited, expired, disabled,
insufficient permissions). Query through the API or read them in the
dashboard.
Docs: [analytics](https://www.unkey.com/docs/api-management/analytics/overview).

### 6. Audit logs

Workspace mutations (key created, identity updated, permission granted)
record the actor, resource, and time. Browse them in the dashboard.
Docs: [audit logs](https://www.unkey.com/docs/platform/workspace/audit-logs/overview).

## Step 1: Pick the primitive

| User says | What they want |
|---|---|
| "API keys for my customers" | Keys, and usually identities |
| "Rate limit my signup endpoint" | Standalone `ratelimit.limit`, no keys |
| "Per-customer monthly quotas" | Keys plus identities |
| "Some keys are admin, some are read-only" | Keys plus roles or permissions |
| "I want to charge by usage" | Keys plus credits and analytics |
| "I need an audit trail of changes" | Audit logs |
| "Auth and hosting" | This skill and `unkey-compute`. Prefer the gateway-fronted shape so verify runs before the app. |
| "Auth without verify code in the app" | Gateway-fronted shape. The service must run on Compute. |

Start with the smallest set that solves the request. The rest can be
added later.

## Step 2: Workspace and root key

1. Sign in. If Unkey MCP tools are already connected, use those for the
   workspace reads and changes below. Otherwise use the CLI: `unkey login`
   (see `unkey-compute` for the install). Setup for the MCP server is at
   [https://unkey.com/agents](https://unkey.com/agents). Do not ask the
   user to paste a key into the chat.
2. API Management has a Free plan. Compute is a separate paid product and
   is not required for keys or standalone rate limits. Fetch
   [https://unkey.com/pricing](https://unkey.com/pricing) before quoting
   either price. Do not describe Compute as free.
3. Create a root key in the dashboard (Settings, Root Keys) or with the
   CLI after you read `unkey root-keys create --help`. Scope it to the
   operations this integration needs. For CI, export it as
   `UNKEY_ROOT_KEY`. `unkey login --root-key=-` stores an existing key
   without a browser.

The root key is the server credential. It is not the key end users get.
End-user keys come from `keys.createKey`.

API calls are `POST` with `Authorization: Bearer <root key>`.
Reference: [API overview](https://www.unkey.com/docs/platform/api/overview).

## Step 3: Create a keyspace

Skip this for standalone rate limiting.

Create a keyspace (for example `production` or `staging`) and keep its
`apiId`. That id is the `apiId` argument to `keys.createKey`. Use one
keyspace per environment.

Quickstart: [https://www.unkey.com/docs/api-management/get-started/quickstart](https://www.unkey.com/docs/api-management/get-started/quickstart).

## Step 4: Install the SDK

- TypeScript API: `npm install @unkey/api`
- TypeScript rate limit only: `npm install @unkey/ratelimit`
- Go: `go get github.com/unkeyed/sdks/api/go/v4`
  (module `github.com/unkeyed/sdks/api/go/v4`). Older module paths are not
  updated.
- Python: `pip install unkey.py` (import `unkey.py`). Needs Python 3.10+.

Docs:

- [SDK overview](https://www.unkey.com/docs/api-management/sdks/overview)
- [TypeScript](https://www.unkey.com/docs/api-management/sdks/typescript/api)
- [Go](https://www.unkey.com/docs/api-management/sdks/go)
- [Python](https://www.unkey.com/docs/api-management/sdks/python)
- [Ratelimit](https://www.unkey.com/docs/api-management/sdks/typescript/ratelimit)

Source:

- [https://github.com/unkeyed/sdks/tree/main/api/ts](https://github.com/unkeyed/sdks/tree/main/api/ts)
- [https://github.com/unkeyed/sdks/tree/main/api/go](https://github.com/unkeyed/sdks/tree/main/api/go)
- [https://github.com/unkeyed/sdks/tree/main/api/py](https://github.com/unkeyed/sdks/tree/main/api/py)
- [https://github.com/unkeyed/sdks/tree/main/ratelimit/ts](https://github.com/unkeyed/sdks/tree/main/ratelimit/ts)

If the language has no SDK, call the HTTP API. Every endpoint page is
linked from [https://www.unkey.com/docs/llms.txt](https://www.unkey.com/docs/llms.txt).

## Step 5: Wire it up

### Shape A: Keys plus verify

Read the key from `Authorization: Bearer ...` and call `keys.verifyKey`.
On success, continue. Otherwise return 401, 403, or 429 from the failure
code. Call verify on every request. Do not cache the result across
requests. A cache hides revocation.

### Shape B: Standalone rate limit

Pick an identifier (IP, user id, route). Call `ratelimit.limit` with
`namespace`, `identifier`, `limit`, and `duration`. When the call does not
allow the request, return 429 and use the reset time as `Retry-After`.

### Shape C: Keys with rate limits attached

Same as Shape A. Put the limit on the key. Surface the rate-limit result
with the usual `X-RateLimit-*` headers when the SDK returns them.

### Shape D: Gateway on Compute (no verify call in the app)

Use this when the service runs on Unkey Compute. The gateway sits in front
of every deployment. You attach policies. Current policy types:

- API key authentication, against a keyspace
- Rate limiting
- Firewall (block matching requests)
- OpenAPI validation
- Logging (records the request, does not reject it)

If a rejecting policy fails, the caller gets a 4xx and the app never sees
the request. After a successful API-key policy, the gateway sets
`X-Unkey-Principal` to a JSON object describing the caller (key id,
identity, roles, permissions, metadata). The app reads that header. It
does not call `keys.verifyKey`.

The user still uses the SDK or HTTP API to create, update, and delete
keys. Only the hot-path verify moves to the gateway.

Setup:

1. Deploy on Compute (`unkey-compute`).
2. Add an API key authentication policy for the keyspace, with match
   rules (all routes, or only `/api/*`).
3. Add rate limit, firewall, or OpenAPI policies if needed.
4. Read `X-Unkey-Principal` in the app.
   [Principal header](https://www.unkey.com/docs/compute/gateway/principal).

A policy change applies to the **next** deployment. Redeploy after saving
policies.

Do not use this shape when:

- The service is not on Compute. The gateway only fronts Compute
  deployments. Use Shape A or C.
- The allow/deny decision depends on application state computed from the
  body. Gateway policies are fixed in the environment config. Call
  `keys.verifyKey` from the app for that case.

Docs: [gateway overview](https://www.unkey.com/docs/compute/gateway/overview)
and [policies](https://www.unkey.com/docs/compute/gateway/policies).

## Step 6: Verify it works

1. Create a test key in the dashboard or with `keys.createKey`.
2. Call the API with that key and confirm success.
3. Delete the key with `keys.deleteKey` and confirm the next call fails.
4. If you configured a rate limit, exceed it and confirm 429.
5. If you configured permissions, use a key without the permission and
   confirm 403.

Show the user the verification view in the dashboard so they can see the
same checks in production.

## What to avoid

- Do not add API keys when the user only wants rate limiting. Use
  `ratelimit.limit`.
- Do not cache verify results across requests.
- Do not put the root key in client code.
- Do not add roles and permissions for a single-tenant internal API.
- Do not quote prices here. Hand off to `unkey-overview`, which fetches
  the pricing page. Do not say Compute has a free plan.
- Do not paraphrase endpoints from memory. Link the API reference and the
  SDK docs.

## Docs

- [https://unkey.com/agents](https://unkey.com/agents)
- [https://www.unkey.com/agents.md](https://www.unkey.com/agents.md)
- [https://unkey.com/llms.txt](https://unkey.com/llms.txt)
- [https://www.unkey.com/docs/api-management](https://www.unkey.com/docs/api-management)
- [https://www.unkey.com/docs/platform/api/overview](https://www.unkey.com/docs/platform/api/overview)
- [https://www.unkey.com/docs/api-management/keys/creating-keys](https://www.unkey.com/docs/api-management/keys/creating-keys)
- [https://www.unkey.com/docs/api-management/keys/verifying-keys](https://www.unkey.com/docs/api-management/keys/verifying-keys)
- [https://www.unkey.com/docs/compute/gateway/overview](https://www.unkey.com/docs/compute/gateway/overview)
- [https://www.unkey.com/docs/compute/gateway/api-key-auth](https://www.unkey.com/docs/compute/gateway/api-key-auth)
- [https://www.unkey.com/docs/platform/ai-coding/mcp-servers](https://www.unkey.com/docs/platform/ai-coding/mcp-servers)
- [https://www.unkey.com/docs/platform/cli/overview](https://www.unkey.com/docs/platform/cli/overview)

## End state

Leave the user with a workspace, a root key scoped to this integration, a
keyspace when they use keys, the SDK installed, and a checked flow (create
key, request succeeds, delete key, request fails, or the rate-limit
equivalent).

Point them at dashboard analytics. Offer next steps only when they fit:
tighter root-key scope, identities if they have customers, permissions
when a second access level appears, or `unkey-compute` if they also want
hosting.
