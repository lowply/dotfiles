---
name: gh-cfs
description: 'Use gh-cfs for day-to-day package installs and downloads in GitHub repositories using CFS, including npx, uvx, and bunx tools and MCP server setup. Load when a package command, registry error, authentication failure, or MCP launch needs CFS guidance.'
metadata:
  gh-cfs-version: "v0.9.0"
---

# Use gh-cfs for local package commands

Use this skill for individual development with a saved gh-cfs login, or an
approved projected workload configured with `GH_CFS_AUTH=workload`, or a
host-assigned managed identity configured with `GH_CFS_AUTH=managed`, or a
trusted Actions job configured with `GH_CFS_AUTH=actions`, or a producer-issued
snapshot configured with `GH_CFS_AUTH=file`.
Hosted CI and unattended workloads must not use employee login. Actions can use the
[shared CFS actions](https://github.com/github/cfs-at-github/blob/main/docs/package-feeds.md),
or the [Actions provider](https://github.com/github/gh-cfs/blob/main/README.md#github-actions-identity);
projected workloads need the inputs and grants in the
[workload setup](https://github.com/github/gh-cfs/blob/main/README.md#projected-workload-identity).
[Managed identity setup](https://github.com/github/gh-cfs/blob/main/README.md#azure-managed-identity)
requires an assigned CFS-tenant identity, Azure DevOps enrollment, and feed grants.
[Supplied token setup](https://github.com/github/gh-cfs/blob/main/README.md#supplied-cfs-token-file)
requires paired file and expiry inputs.
Without a selector, the default is user even in hosted environments. A selected
workload, managed, Actions, or file provider never falls back to user; do not run login to repair
hosted identity setup.

## Run package commands

1. Read the repository's instructions and retain its package manager, versions,
   dependency groups, lockfiles, and install flags.
2. Run `gh cfs help` to see the installed version's supported executables.
   Prefix supported package commands with `gh cfs --`; do not turn a failed
   download into a retry against a public registry.
3. Use a direct executable, not a shell command string or `python -m pip`.
   Arguments after the executable pass through unchanged, except that Gradle
   receives a private init script and Maven wrappers receive private global
   settings before those arguments.

```sh
gh cfs -- npm ci
gh cfs -- sam build
gh cfs -- uv sync --locked
gh cfs -- cargo fetch --locked
gh cfs -- ./mvnw verify
gh cfs -- ./gradlew build
gh cfs -- pwsh -NoProfile -NonInteractive -File ./restore.ps1
gh cfs -- npx --package=typescript@5.8.3 -- tsc --version
gh cfs -- uvx ruff@0.17.3 --version
```

Choose trusted tools and reviewed versions. `uvx` and `bunx` get the same
credentials as `uv tool run` and `bun x`, so existing commands and MCP configs
need no rewriting. If `gh cfs help` doesn't list them, the installed gh-cfs is
older; use `uv tool run` and `bun x` instead.
Add npx `--yes` only when intentionally approving its package download.
Already-installed commands that do not download packages need no wrapper.

Cargo needs explicit, user-authored source replacement before the wrapper can
route crates.io dependencies through CFS. Missing or overridden configuration
can still use crates.io. Preserve vendor and private sources; see the
[Cargo reference](https://github.com/github/gh-cfs/blob/main/docs/reference/cargo.md).

Gradle requires explicit community-plugin repositories and rejects configuration
cache. Its init script routes supported public Maven repositories through CFS;
other sources can remain public. Trusted build code can read credentials or
retarget a repository after credentials are attached. See the
[Gradle reference](https://github.com/github/gh-cfs/blob/main/docs/reference/gradle.md).

Maven 3.9+ uses temporary global settings, replacing installation-global
settings for the wrapped command while Maven merges its selected user settings.
Review user mirrors and CLI/project overrides; only the `central` repository ID
is automatically mirrored. See the
[Maven reference](https://github.com/github/gh-cfs/blob/main/docs/reference/maven.md).

PowerShell requires a reviewed user-authored PSResourceGet script and an
explicitly registered CFS repository. Follow the
[PowerShell reference](https://github.com/github/gh-cfs/blob/main/docs/reference/powershell.md);
the script and its descendants can read the token, and the index controls
advertised destinations. The wrapper is not a sandbox.

AWS SAM CLI support covers host-side npm and Python/pip builds. Its npm and
Python subprocesses inherit private configuration; keep each function's package
sources configured for CFS. Direct `python -m pip` wrapping remains unsupported.
`--use-container`, Yarn, and other SAM builders need separate authentication;
do not copy host credentials into source or build artifacts. See the
[SAM reference](https://github.com/github/gh-cfs/blob/main/docs/reference/sam.md).

## Configure MCP servers

Prefer installing once with `gh cfs -- npm install --prefix <absolute-directory>
--ignore-scripts --save-exact <package>@<reviewed-version>` or
`gh cfs -- uv tool install <package>==<reviewed-version>`, then set the MCP
client's `command` to the installed executable's absolute path and `args` to
the server's own arguments. Startup avoids package acquisition and does not
give the server CFS credentials. Review required lifecycle scripts separately.
Upgrade deliberately by repeating installation with a reviewed version.

Alternatively, launch through the wrapper, separating the executable from its
arguments in the MCP configuration:

```json
{
  "command": "/opt/homebrew/bin/gh",
  "args": ["cfs", "--", "npx", "--yes", "@azure/mcp@3.0.0", "server", "start"]
}
```

Adapt paths and the server/version to the machine and approved tool. Python
servers work the same way with `"args": ["cfs", "--", "uvx", "<package>@<version>"]`;
keep `uv` beside `uvx`. Wrapped npx keeps installed packages in gh-cfs's
persistent cache, so a client restart reuses them after the first download;
uvx keeps uv's normal cache. Either way, the server and its
children can read CFS credentials throughout the wrapped invocation.
GUI clients do not inherit shell PATH, and JSON does not expand `~`. Use
absolute command paths and configure the client's PATH so `gh`, `node`,
`npx`, `uv`, or `uvx`, as needed, are resolvable. Include `az` when using the
Azure CLI backend or an unsaved Azure CLI session.
Read the [npx MCP reference](https://github.com/github/gh-cfs/blob/main/docs/reference/npx.md#mcp-servers)
or [uv tools/MCP reference](https://github.com/github/gh-cfs/blob/main/docs/reference/uv.md#tools-and-mcp-servers)
for executable paths, cache behavior, and configuration examples.

## Diagnose failures without bypassing CFS

- Run `gh cfs doctor` for missing tools, inherited
  settings, and skill status. It does not acquire a token.
- Use `gh cfs doctor --auth` to check token acquisition and expiry with the
  selected provider, not feed access. For managed identities, verify host
  assignment and permissions rather than running login. For user authentication,
  this checks the saved SDK, Azure CLI, or gateway backend, or the current Azure CLI
  session when no backend is saved. Retry
  transient network failures before asking for another login. If sign-in is missing or expired,
  show the developer the login command reported by gh-cfs and ask them to run
  it. Never run `gh cfs login`, `gh cfs login --gateway`, `gh auth login`, or
  `az login`, or switch accounts/backends, for them.
  SDK login caches and silently refreshes credentials. For an existing Azure CLI
  session, especially on Linux/headless hosts, the developer can select
  `gh cfs login --use-azure-cli` once without another interactive sign-in.
  Their first interactive `gh cfs login` may also offer the existing session.
  Without a saved backend, commands use the current Azure CLI session without
  saving it and report this on stderr. Do not repeat login before ordinary
  commands or switch an existing backend.
- Read `gh cfs guide <client>` and the matching
  [client reference](https://github.com/github/gh-cfs/blob/main/README.md#supported-package-managers).
  Check project/user configuration, scoped registries, explicit indexes, and
  locked artifact URLs: an `.npmrc` or pip configuration can point elsewhere.
  The wrapper does not merge existing npm user/global configuration or netrc.
- A valid token does not establish feed permission. For 401/403 responses,
  check whether the failure came from the gateway or the feed. For gateway
  failures, use the [gateway troubleshooting guide](https://github.com/github/gh-cfs/blob/main/docs/reference/login.md#troubleshooting).
  For direct feed failures, have the developer check
  [enrollment and feed grants](https://github.com/github/cfs-at-github/blob/main/docs/employee-feed-access.md).
  A missing or quarantined package/version needs feed-owner review; do not
  assume an authentication retry will fix it.
- Never print, paste, or request tokens, credential files, or raw auth responses.
  Do not bypass quarantine, add public-registry fallbacks or public
  `--registry`/`--index-url` overrides, or disable TLS or integrity checks.
  Default registry settings do not enforce all download routing; caches,
  explicit sources, lock URLs, and executed code have separate behavior.

## When source or lockfile migration is needed

Authentication alone does not migrate a repository. Keep source changes separate
from routine commands and use the existing
[npm migration skill](https://github.com/github/cfs-at-github/blob/main/.github/skills/migrate-npm-to-cfs/SKILL.md)
and [guide](https://github.com/github/cfs-at-github/blob/main/docs/guides/migrate-npm.md),
or [Python migration skill](https://github.com/github/cfs-at-github/blob/main/.github/skills/migrate-python-to-cfs/SKILL.md)
and [guide](https://github.com/github/cfs-at-github/blob/main/docs/guides/migrate-python.md).
