# Renovate Configs

This repo contains configurations for Renovate. These settings are set to my liking and may change at any time, so I don't recommend using them on your own projects. That said, feel free to use this as a reference if you're trying to configure Renovate yourself.

## `jsapp`

Use this config for JS/TS applications on TypeScript 7 and newer.

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>bachman-dev/renovate-config:jsapp"]
}
```

This config includes the `oxlint-tsgolint` logic described below: a pinned `typescript` version is kept matched to the TypeScript version that `oxlint-tsgolint` supports, and the two are updated together in a single "TypeScript" group. Version ranges (e.g. `^7.0.0`) are not touched by this logic and are pinned as usual.

`tsrs` is not tied to `oxlint-tsgolint`: it is an alternative backend for Oxlint's type-aware linting, so projects that use it don't install `oxlint-tsgolint`. `tsrs` is updated on its own from npm, with the same rules as `typescript`: patch updates are automerged, and minor and major updates need approval in the Dependency Dashboard.

## `jsapp-legacy`

Use this config for legacy JS/TS applications on TypeScript 6 and lower. TypeScript is updated normally from npm (patch updates are automerged, minor and major updates require approval), but is capped below TypeScript 7 (`allowedVersions: "<7"`) so legacy projects stay on the 6.x line, which continues to receive security updates. Switch to `jsapp` before moving a project to TypeScript 7+.

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>bachman-dev/renovate-config:jsapp-legacy"]
}
```

## `jslib`

Use this config with JS/TS libraries.

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>bachman-dev/renovate-config:jslib"]
}
```

> [!NOTE]
> After March 31, 2027, `jslib` will pin TypeScript (`typescript`/`tsc`) to the version supported by an expected `oxlint-tsgolint` installation, and update `tsrs` on its own, the same way `jsapp` does. Libraries on TypeScript 6 and lower should switch to `jslib-legacy` before then, and newer libraries can use `jslib-preview` to try the new behavior now. Libraries that also extend `oxlint-tsgolint` should remove it starting Monday, March 8, 2027 (after the first Sunday in March) and before the first Sunday in April 2027 (April 4) to avoid disruptions, or right away if switching to `jslib-preview`.

## `jslib-legacy`

Use this config for legacy JS/TS libraries on TypeScript 6 and lower. Like `jsapp-legacy`, TypeScript (including `peerDependencies` ranges) is capped below TypeScript 7; switch to `jslib` or `jslib-preview` before moving a library to TypeScript 7+.

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>bachman-dev/renovate-config:jslib-legacy"]
}
```

## `jslib-preview`

Use this config to test the upcoming `jslib` TypeScript pinning (see `jsapp`) in JS/TS libraries on TypeScript 7 and newer.

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>bachman-dev/renovate-config:jslib-preview"]
}
```

## `private`

Use this config in private repos, *in addition to* one of the configs above. Merge queues in private repos require GitHub Enterprise, so PRs there merge one at a time and every merge rebuilds the ones still open. This config groups updates so there are fewer of them. It must come last, since later rules win:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>bachman-dev/renovate-config:jsapp", "github>bachman-dev/renovate-config:private"]
}
```

| Group | Contains | Schedule |
| --- | --- | --- |
| `dependencies (non-major)` | npm patch updates and non-breaking minor updates, including pnpm catalogs and overrides | Same as base config |
| `devDependencies (non-major)` | The same, for `devDependencies` | Same as base config |
| `CI and toolchain` | GitHub Actions, Node.js, package managers, and mise tools | Same as base config |
| `fast-moving packages` | Packages that release constantly, such as `@cloudflare/workers-types` and `renovate` | Sundays |
| `first-party packages` | `@bachmacintosh/*` and `@bachman-dev/*` | At any time |

These are kept out of the groups:

- Major updates, which also need approval in the Dependency Dashboard.
- Minor updates to 0.x packages, which can be breaking (except for fast-moving and first-party packages).
- `typescript`, `oxlint-tsgolint`, and `tsrs`, which follow the base config. One update that needs approval would hold back its whole group.
- Security updates, which open right away.

If one package is breaking its group, give it its own PR from that repo's Renovate config until it's fixed:

```json
{
  "packageRules": [{ "matchPackageNames": ["some-package"], "groupName": null }]
}
```

Each private repo also needs these GitHub settings: allow auto-merge, require status checks to pass, require branches to be up to date before merging, and enable Dependabot alerts (Renovate uses them to open security updates).

## Default (deprecated)

> [!WARNING]
> The default config (`github>bachman-dev/renovate-config`) is deprecated and will be discontinued on March 31, 2027. Switch to `jsapp` (TypeScript 7 and newer) or `jsapp-legacy` (TypeScript 6 and lower) instead. If you also extend `oxlint-tsgolint`, remove it when switching to `jsapp`.

## `oxlint-tsgolint` (deprecated)

> [!WARNING]
> This config is deprecated and will stop working after the first Sunday in April 2027 (April 4), and is not guaranteed to be available for the first Sunday in May 2027 (May 2). Its logic (plus `tsrs` support, which is not tied to `oxlint-tsgolint`) is built into `jsapp` and `jslib-preview`, and will be built into `jslib` after March 31, 2027.
>
> - Applications on the default config: remove it when switching to `jsapp`.
> - Libraries on `jslib`: remove it starting Monday, March 8, 2027 (after the first Sunday in March) and before the first Sunday in April 2027 (April 4) to avoid disruptions.
> - Libraries on `jslib-preview`: remove it right away.

Oxlint uses `oxlint-tsgolint` when it's configured to do type-aware linting. This config establishes a Custom Manager that keeps a repository's TypeScript version matched to the current `oxlint-tsgolint` version, as their versions are derived from their supported TS version + a small patch increment (e.g. a version for TypeScript 7.0.2 may look like 7.0.2001). It is extended *in addition to* another config, and shows its deprecation warning in the Dependency Dashboard footer so the other config's header is kept:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>bachman-dev/renovate-config:jslib", "github>bachman-dev/renovate-config:oxlint-tsgolint"]
}
```

# Development

We use mise-en-place for tool and environment management. Create a `mise.local.toml` in the project's directory, set a `RENOVATE_TOKEN` with the [correct permissions as described in the Renovate docs](), and use the test commands to evaluate changes -- either `test:local` for package rule evaluations, or `test:github` for PR and other GitHub specific integration.

```shell
mise install
```

```shell
pnpm test:local
```

```shell
pnpm test:github
```

There are also individual local tests for each config (e.g. `pnpm test:jsapp`) in case only one needs to be run. The `private` config is tested on top of `jsapp` and `jslib` (`pnpm test:private-jsapp` and `pnpm test:private-jslib`), and is loaded as the repository's config so its rules apply last, like they do in a real repo. Each runs Renovate in lookup-only dry-run mode against the matching fixture in `test/fixtures/`. Note that Renovate's `local` platform only sees files tracked by git, so stage any new fixture files before running them. CI runs `pnpm validate` followed by `pnpm test:local` on every pull request and push to `main`.
