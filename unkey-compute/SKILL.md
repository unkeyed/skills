---
name: unkey-compute
description: Guide a user through deploying a web app, API, static site, or backend service on Unkey Compute. Prefer a GitHub-connected app, which Unkey builds without a Dockerfile. Use a Dockerfile only when automatic detection is not enough, or unkey deploy for a prebuilt image. Use when a user asks to deploy, host, or ship a service on Unkey.
---

# Unkey Compute: guided deployment

Goal: get the user's service running on Unkey Compute. The usual path is a
GitHub repository. Unkey builds it without a Dockerfile. A prebuilt image
is the other path.

This skill acts. If the user is still deciding whether to use Unkey, use
`unkey-overview`. If they only want API keys or rate limits, use
`unkey-api-management`.

If Unkey MCP tools are connected, use them for workspace reads and
changes (projects, apps, deployments, and rollbacks). Otherwise use the
Unkey CLI. The CLI steps below are that fallback. MCP setup is at
[https://unkey.com/agents](https://unkey.com/agents). Read
[https://www.unkey.com/agents.md](https://www.unkey.com/agents.md) when
connecting an agent.

The CLI notes below were checked against `unkey` 2.1.1 (`unkey --help`
and each command's `--help`). The CLI is early and flags can change. If
a command's `--help` disagrees with this file, trust `--help`, then the
docs.

## What Compute does

Compute builds, deploys, and runs the app behind a gateway. Two sources:

- **GitHub.** Connect a repository. Each push to a branch becomes a
  deployment. The default branch deploys to production. Other branches, and
  pull requests from forks, deploy to preview. Fork pull requests wait for
  a project member to approve them before the build starts.
- **A container image** the user already built and pushed to a registry
  Unkey can pull.

Docs:

- [Deploy from GitHub](https://www.unkey.com/docs/compute/get-started/deploy-from-github)
- [GitHub integration](https://www.unkey.com/docs/compute/build/github)
- [Deploy an image](https://www.unkey.com/docs/compute/get-started/deploy-an-image)
- [Builds](https://www.unkey.com/docs/compute/build/overview)

Compute is paid. A deploy needs a Compute plan (Starter, Pro, Business, or
Enterprise). There is no Compute free plan. API Management's Free plan does
not include Compute. Confirm the current plan on
[https://unkey.com/pricing](https://unkey.com/pricing) or
[https://www.unkey.com/docs/compute/get-started/plans](https://www.unkey.com/docs/compute/get-started/plans).
Do not quote prices from memory.

## Step 1: Install the CLI and sign in

Install the npm package `unkey` (2.1.1 at the time of this skill):

```bash
npm install -g unkey
unkey --version
```

`unkey version` prints the same value. Neither command calls the API.

Without Node, download the archive for the platform from
[https://github.com/unkeyed/cli/releases](https://github.com/unkeyed/cli/releases)
and put the `unkey` binary on `PATH`. Releases are tagged `cli/vX.Y.Z`.
The CLI runs on Linux and macOS (x86_64 and arm64). There is no Windows
build.

Install docs: [https://www.unkey.com/docs/platform/cli/install](https://www.unkey.com/docs/platform/cli/install)

Sign in:

```bash
unkey login
```

`unkey login` is an alias of `unkey auth login`. It prints a code and a
URL. The user opens the URL, picks a workspace, and selects permissions.
In a terminal where a browser should not open:

```bash
unkey login --no-browser
```

To store a root key the user already has, without putting it in shell
history:

```bash
unkey login --root-key=-
```

The flag reads the key from stdin. It does not read `UNKEY_ROOT_KEY`.

Check the credential:

```bash
unkey whoami
```

`unkey whoami` is `unkey auth status`. It does not print the secret.

For one command, or for CI, pass a root key:

```bash
export UNKEY_ROOT_KEY=unkey_...
```

Or pass `--root-key`. On `unkey deploy`, the order is `--root-key`, then
`UNKEY_ROOT_KEY`, then the CLI session from `unkey login`. Do not ask the
user to paste a root key into the chat.

Auth docs: [https://www.unkey.com/docs/platform/cli/authentication](https://www.unkey.com/docs/platform/cli/authentication)

Install with npm or the GitHub release archives above. Do not pipe a shell
script from the Unkey site into a shell. The CLI docs are the platform CLI
pages linked in this skill.

## Step 2: Project and app

List projects:

```bash
unkey projects list
```

Create one when they do not have one. `--name` and `--slug` are required:

```bash
unkey projects create --name='Payments Service' --slug=payments-service
```

A Compute **project** groups apps. An **app** is one deployable service.
Each app has a production environment and a preview environment.

## Step 3: Deploy from GitHub

This is the default. `unkey deploy` does not do this step. See Step 5.

1. Install the Unkey GitHub App. The command returns a URL. The user opens
   it and grants repository access:

   ```bash
   unkey github install
   ```

2. Create an app connected to the repository. Exactly one of `--git` or
   `--oci` is required. For GitHub:

   ```bash
   unkey apps create \
     --project=payments \
     --name='Payments API' \
     --slug=payments-api \
     --git='{"repository":"owner/repo","defaultBranch":"main"}'
   ```

   To attach a repository to an app that already exists:

   ```bash
   unkey apps update \
     --project=payments \
     --app=payments-api \
     --git='{"repository":"owner/repo","defaultBranch":"main"}'
   ```

3. Push to the connected repository. Unkey builds and deploys that push
   when auto-deploy is on. Watch paths can skip a push that does not touch
   matching files.

To build a connected repository from the CLI, without waiting for a push:

```bash
unkey deployments create \
  --project=payments \
  --app=payments-api \
  --environment=production \
  --git='{"branch":"main"}'
```

`--git` builds from the app's connected GitHub repository. The app must
already have a repository connected. The command returns a deployment id
immediately. The build continues in the background. Poll with the deployment id from the create response:

```bash
unkey deployments get --deployment-id=<deployment-id>
```

`unkey deployments get --help` names the flag `--deployment-id`.

Omit `--git`, `--oci`, and `--deployment` to use the app's configured
default. A Git app then builds its default branch.

List what is running:

```bash
unkey deployments list --project=payments --app=payments-api --environment=production
```

## Step 4: Builds do not need a Dockerfile

The default build setting is **Automatic (no Dockerfile)**. Unkey detects
the language and toolchain from the root directory and builds the app.
The user does not need Docker installed to deploy a git-connected app.

Do not add a Dockerfile unless automatic detection cannot do the job
(system packages, custom stages, an unusual toolchain, or full control of
the image). If a Dockerfile is already in the repo, Unkey still ignores it
until the environment's Dockerfile path is set.

When a Dockerfile is warranted, point the environment at that file. The
root directory is the build context. In a monorepo, set the root directory
to the app's own directory so detection looks at the right project. Details:
[Dockerfile builds](https://www.unkey.com/docs/compute/build/dockerfile)
and [build settings](https://www.unkey.com/docs/compute/configure/build-settings).

If you do write a Dockerfile, follow those two pages. In short, the running
container must:

- Listen on `PORT`. Unkey sets `PORT` to the environment port (8080 by
  default) and that value overrides any `ENV PORT` in the image.
- Exit on the shutdown signal, `SIGTERM` unless the environment changes
  it. Prefer an exec-form `CMD` so the process receives the signal.
- Keep local writes under 128 MiB. Larger temp data goes on the optional
  disk at `/data` (`UNKEY_EPHEMERAL_DISK_PATH` is set to `/data` when that
  disk is enabled).

Dockerfile builds that need environment variables during `RUN` mount them
as a secret file. Declare `ARG UNKEY_SECRETS_ID` in every stage that mounts
it. Do not put secrets in `ARG` or `ENV` values that land in the image.
See [build-time secrets](https://www.unkey.com/docs/compute/build/build-secrets).

Automatic builds receive the same variables as environment variables. They
need no secret mount.

Show the user any Dockerfile you generate and wait for approval before
saving it. Do not generate one for a project that can use the automatic
build.

## Step 5: Deploy a prebuilt image with `unkey deploy`

`unkey deploy` ships an image that is already in a registry. CLI help
describes it as "Deploy a pre-built Docker image". The deploy docs say the
image is required and nothing is built. It does not build from GitHub.
GitHub deploys use Step 3.

```bash
unkey deploy <docker-image> --project=<project-slug>
```

Flags from `unkey deploy --help` (CLI 2.1.1):

- `--project` (required). Falls back to `UNKEY_PROJECT`.
- `--app` (default `default`). Falls back to `UNKEY_APP`.
- `--env` (default `preview`). Use `--env=production` for production.
- `--keyspace-id`. Gateway API-key auth for this deployment. Falls back to
  `UNKEY_KEYSPACE_ID`.
- `--branch` (default `main`). Git branch recorded on the deployment.
- `--commit`. Git commit SHA. The deploy docs say the command still records
  HEAD from the checkout, so do not rely on this flag to override that.
- `--root-key`. Falls back to `UNKEY_ROOT_KEY`, then `unkey login`.
- `--api-base-url`. Only for a non-default API host.

The command does not accept `--json`, `--output`, `--config`, or `--body`.

Examples from the help text:

```bash
unkey deploy ghcr.io/user/app:v1.0.0 --project=my-project
unkey deploy myregistry.io/app:latest --project=my-project --app=api --env=production
```

The command waits until the deployment is ready or has failed. The docs say
it stops waiting after 5 minutes even if the deployment is still running.
Follow a timed-out deployment with `unkey deployments get`.

On failure, read the CLI error. Common causes are a project, app, or
environment that does not exist, an image reference Unkey cannot pull, or a
missing permission. Do not guess.

Creating an image-backed app without `unkey deploy`:

```bash
unkey apps create \
  --project=payments \
  --name='Payments API' \
  --slug=payments-api \
  --oci='{"image":"ghcr.io/acme/payments:v1.2.3"}'
```

Or pass `--oci` to `unkey deployments create` (see that command's `--help`).

Do not `docker push` for the user without asking.

## Step 6: Gateway, when they also want keys

Every Compute deployment sits behind the gateway. With no policies, it
forwards requests. With policies, it can require an API key, rate limit,
block traffic, or validate an OpenAPI spec before the app sees the request.

After a successful API-key policy, the app reads `X-Unkey-Principal`. There
is no `keys.verifyKey` call on that path. Policy changes apply to the next
deployment, not the one already running.

Hand off to `unkey-api-management` for the gateway-fronted setup. Docs:
[gateway overview](https://www.unkey.com/docs/compute/gateway/overview).

## What to avoid

- Do not require a Dockerfile. The default build does not use one.
- Do not tell the user that `unkey deploy` builds from GitHub. It deploys a
  prebuilt image. GitHub builds use `unkey github install`, a `--git` app,
  a push, or `unkey deployments create --git`.
- Do not invent flags. Run `unkey <command> --help`.
- Do not install by piping a shell script from the Unkey site. Use npm
  or the GitHub release archives.
- Do not claim Compute is free.
- Do not quote prices. That is `unkey-overview`, after fetching the pricing
  page.

## End state

A successful run leaves the user with a paid Compute plan, a signed-in CLI
or a root key in the environment, and a deployment whose status is ready,
plus the hostname from the CLI or dashboard.

Say which path you used (GitHub push, `unkey deployments create --git`, or
`unkey deploy`). Report the deployment id and hostname.

`unkey deployments --help` also lists `promote`, `rollback`, `start`,
`stop`, `cancel`, and `authorize`. Read each command's `--help` before
running it. Suggest a custom domain, promoting a preview to production, or
API key checks at the gateway when those match what the user asked for.

## Docs

- [https://unkey.com/agents](https://unkey.com/agents)
- [https://www.unkey.com/agents.md](https://www.unkey.com/agents.md)
- [https://unkey.com/llms.txt](https://unkey.com/llms.txt)
- [https://www.unkey.com/docs/platform/cli/overview](https://www.unkey.com/docs/platform/cli/overview)
- [https://www.unkey.com/docs/compute/cli/deploy](https://www.unkey.com/docs/compute/cli/deploy)
- [https://www.unkey.com/docs/compute/cli/deployments/create-deployment](https://www.unkey.com/docs/compute/cli/deployments/create-deployment)
- [https://www.unkey.com/docs/compute/cli/github/install-app](https://www.unkey.com/docs/compute/cli/github/install-app)
- [https://www.unkey.com/docs/compute/cli/apps/create-app](https://www.unkey.com/docs/compute/cli/apps/create-app)
- [https://www.unkey.com/docs/compute/concepts/deployments](https://www.unkey.com/docs/compute/concepts/deployments)
- [https://www.unkey.com/docs/compute/configure/runtime-settings](https://www.unkey.com/docs/compute/configure/runtime-settings)
