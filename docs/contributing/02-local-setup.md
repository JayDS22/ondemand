<a href="https://openondemand.org/"><img src="https://openondemand.org/sites/default/files/svgs/ood-logo.svg" align="right" width="80" alt="Open OnDemand" hspace="10"/></a>

# Local setup

<br clear="right"/>

<p align="center">
  <a href="01-your-first-pr.md">← Your first PR</a> ·
  <a href="../../CONTRIBUTING.md">Contributing home</a> ·
  <a href="03-writing-tests.md">Writing tests →</a>
</p>

OOD has two supported development paths. Full procedures live in the repo's [`DEVELOPMENT.md`](https://github.com/OSC/ondemand/blob/master/DEVELOPMENT.md). This page is a selector.

## Pick a path

| Your situation | Path |
| :------------- | :--- |
| No existing OOD install, want to touch anything | [Fullstack container](#fullstack-container) |
| You already have access to a running OOD instance | [Dashboard on an existing install](#dashboard-on-an-existing-install) |

> [!TIP]
> The dashboard-on-existing-install path is what OSC maintainers use day to day because it exercises the real HPC cluster underneath. If you do not have an existing install, start with the container.

## Prerequisites

- **Ruby 3.1 or newer.** CI matrix covers 3.1 through 4.0 (see `.github/workflows/tests.yml`); the dev container uses 3.3.
- **Node.js 20 or newer.** Dev container uses Node 22.
- `gcc` and `g++` (for native gem and node package builds)
- `podman` (preferred) or `docker` (container path)
- `git`, `make`, `bundle`

> [!NOTE]
> `DEVELOPMENT.md` currently lists Ruby 3.0 and Node 14. Both are EOL and no longer reflect CI or the dev container. The versions above are the verified current targets.

## Fullstack container

> Full procedure: [`DEVELOPMENT.md` → Fullstack container](https://github.com/OSC/ondemand/blob/master/DEVELOPMENT.md#fullstack-container)

Quick start:

```bash
mkdir -p ~/ondemand
git clone https://github.com/OSC/ondemand.git ~/ondemand/src
cd ~/ondemand/src
bundle config --local path vendor/bundle
bundle install
rake dev:start
```

OOD will be at `http://localhost:8080/`. The container creates a user matching your host UID/GID and prompts for a web-login password on first start.

List other dev tasks:

```bash
rake --tasks | grep dev:
```

<p align="center">
  <img src="screenshots/02-rake-dev-start.png" alt="Terminal output of rake dev:start showing container start, port mapping, nginx_stage ready, and the http://localhost:8080 URL" width="820"/>
</p>

## Dashboard on an existing install

> Full procedure: [`DEVELOPMENT.md` → Developing the Dashboard](https://github.com/OSC/ondemand/blob/master/DEVELOPMENT.md#developing-the-dashboard)

Requires [development mode enabled](https://osc.github.io/ood-documentation/latest/how-tos/app-development/enabling-development-mode.html) for your user on the target install.

Quick start:

```bash
mkdir -p ~/ondemand/dev
git clone git@github.com:OSC/ondemand.git ~/ondemand/src
cd ~/ondemand/dev
ln -s ../src/apps/dashboard
cd dashboard
bin/bundle config path --local vendor/bundle   # container users must do this
bin/setup
```

Then navigate to `/pun/dev/dashboard` on the install.

### Access to an OSC dev host

> [!TIP]
> OSC runs development instances at [`my.osc.edu`](https://my.osc.edu). If you are affiliated with a US-based HPC center, check with your institution's research-computing contact about an account. Accounts typically take 1 to 2 business days to provision.

<p align="center">
  <img src="screenshots/02-osc-signup.png" alt="my.osc.edu account-creation form at Step 2 of 4 (Institution details) with UMD pre-filled and an institution-picker note" width="820"/>
</p>

## Recompiling JavaScript

OOD moved to `esbuild`. Assets do not auto-rebuild. After touching any `.js`, `.css`, or image under the Dashboard:

```bash
bin/recompile_js            # Rebuild assets for dev
bin/recompile_js test       # Rebuild assets for the test environment
```

> [!IMPORTANT]
> The test-environment rebuild is **required** before running system tests via the Rails runner. See [Writing tests](03-writing-tests.md).

## Configuring the local dashboard

Two env-file strategies:

- **`apps/dashboard/.env.local`** — sets variables that are not already set.
- **`apps/dashboard/.env.overload`** — wins over existing env (for variables like `HOME` or `OOD_EDITOR_URL` that the container pre-sets).

Example `.env.local` and the common overload variables: [`DEVELOPMENT.md` → Customizing the dashboard](https://github.com/OSC/ondemand/blob/master/DEVELOPMENT.md#customizing-the-dashboard).

---

<p align="center">
  <a href="01-your-first-pr.md">← Your first PR</a> ·
  <a href="../../CONTRIBUTING.md">Contributing home</a> ·
  <a href="03-writing-tests.md">Writing tests →</a>
</p>
