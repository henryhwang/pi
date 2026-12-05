# The `pifork` branch

`pifork` is a fork of [pi](https://github.com/earendil-works/pi). It tracks `upstream/main` and adds
one user-facing feature — fullscreen keyboard copy mode — plus the fork's own packaging, release, and
CI.

This file describes what the branch carries and how to maintain it. It and the two `pifork-*.yml`
workflows are the only files upstream does not have outside `packages/`; the rest of the tree is
upstream's.

## Branches

| Branch | Role | Rules |
| --- | --- | --- |
| `main` | mirror of `upstream/main` | fast-forward only, never commit on it |
| `feat/fullscreen-copy-mode` | the copy-mode feature, kept ready for an upstream PR | rebase only right before submitting, then `--force-with-lease` |
| `pifork` | the release branch: `upstream/main` + copy mode + fork-only patches | never rewritten; `pifork-v*` tags point here |

Copy mode lives on both `feat/fullscreen-copy-mode` and `pifork`. Fix it on the feature branch and
merge into `pifork`; a fix made directly on `pifork` never reaches the upstream PR. Do not rebase the
feature branch once it is being merged into `pifork` — the rewrite makes the next merge re-apply the
whole feature.

Once an upstream PR lands, copy mode is upstream's job and `pifork` becomes `upstream/main` plus the
release machinery below.

## What the branch adds

`git log --no-merges upstream/main..pifork` lists the commits; they fall into four groups.

**1. Fullscreen copy mode** (`packages/tui`, `packages/coding-agent`). A vim/tmux-style keyboard copy
mode for `tuiMode: "fullscreen"`: a cursor over the rendered transcript with the motions listed in
`packages/coding-agent/docs/keybindings.md`, characterwise and linewise selection, and yank through
the clipboard path that mouse selection already uses. All 25 actions are `tui.altScreen.copyMode*`
keybindings; `tui.altScreen.copyMode` ships unbound, so there is no key to enter copy mode until one
is set in `keybindings.json`.

**2. Fork identity** (`packages/coding-agent/src/config.ts`). Non-official builds default the agent
config directory to `~/.pi/agent-fork` instead of `~/.pi/agent`, so a fork binary never shares the
official install's credentials, sessions, or trust state. The check is `PACKAGE_NAME`; the repo's own
`package.json` reports the official name, so a build from the working tree keeps `~/.pi/agent`. The
release workflow applies the fork package name only inside its CI workspace.

**3. Version reporting** (`packages/coding-agent/src/modes/interactive/interactive-mode.ts`). Fork
releases are versioned `<upstream-base>-fork.<n>` (for example `1.8.0-fork.1`). `getBaseVersion()`
makes the update check and the changelog gate compare the upstream *base*, so they stay quiet while
the base is current and say "rebase and rebuild" when upstream ships a newer one.
`isOfficialPiPackage()` suppresses the "run `pi update`" instruction, which would install upstream
over the fork.

**4. Fork packaging and CI.** `pifork-release.yml` builds the standalone tarball from a tag.
`pifork-check.yml` is the branch's verification gate (see below).

## Working on a fresh clone

This file exists only on `pifork`; the repository's default branch is the upstream mirror.

```sh
git clone https://github.com/henryhwang/pi && cd pi
git switch pifork
git remote add upstream https://github.com/earendil-works/pi.git
npm install --ignore-scripts
```

Node `>=22.19.0` is required by `engines` in the root and `packages/coding-agent` manifests. The
`upstream` remote is not configured by a fresh clone, and the sync loop below cannot start without it.

To run the CLI from the working tree, build it and point it at a separate agent directory:

```sh
npm run build
PI_CODING_AGENT_DIR="$HOME/.pi/agent-fork" node packages/coding-agent/dist/bundle/cli.js
```

The environment variable matters for a working-tree run. The repo's `package.json` reports the
official package name, so an unpacked build keeps the default `~/.pi/agent` directory — the same
credentials, sessions, and trust state as an official pi install. Released pifork tarballs apply the
fork name at pack time and use `~/.pi/agent-fork` on their own.

## Syncing with upstream

```sh
git fetch upstream main --tags
git switch main && git merge --ff-only upstream/main   # advance the mirror
git switch pifork && git merge upstream/main
npm install --ignore-scripts
npm run generate:models
npm --prefix packages/coding-agent run generate:schemas
git push origin pifork                                  # this starts Pifork Check
git push origin main                                    # optional mirror hygiene
```

### Both generate steps are required

`npm run generate:models` writes `packages/ai/src/providers/data/`, which is gitignored. After
jumping thousands of commits that data is stale relative to the committed
`packages/ai/src/models.generated.ts`, and `tsc --noEmit` fails inside `packages/ai/test` with errors
such as `Argument of type '"gpt-4o-mini"' is not assignable to parameter of type 'never'`. The
generated file it writes is byte-identical to upstream's. `npm run build` does this too, if you need a
build anyway.

`npm --prefix packages/coding-agent run generate:schemas` regenerates the committed
`schemas/*.schema.json`. The fork's copy-mode keybindings are 25 of the ids the keybindings schema
enumerates, so a schema regenerated from upstream alone drops them and
`test/config-schemas.test.ts` fails with `schemas/keybindings.schema.json is stale`. Never hand-merge
a generated schema; regenerate it after the other conflicts are resolved.

## Conflicts to expect

Upstream does not have the fork's patches, so a sync can conflict wherever both sides edited the same
region.

- **`packages/tui/src/keybindings.ts` and `packages/coding-agent/docs/keybindings.md`** — upstream and
  the fork both add rows to the same table. Keep upstream's rows *and* the copy-mode block.
- **`packages/coding-agent/src/config.ts`** — the fork changes the default agent directory. Keep
  upstream's structure (`getAgentDir()`, `usesDefaultAgentDir()`, `getHomeAgentDir()`) and put the
  fork's `agent` vs `agent-fork` choice inside `getHomeAgentDir()`. Do not collapse the split back
  into one function; upstream added `usesDefaultAgentDir()` for its own callers.
- **`packages/coding-agent/src/modes/interactive/interactive-mode.ts`** — the fork edits the update
  notice and the changelog gate in this file. When upstream reworks that region, keep
  `getBaseVersion()` in the comparison and recording paths, and drop any fork code whose upstream
  helper no longer exists rather than restoring a deleted module.

### The break that leaves no conflict marker

Upstream occasionally renames a `TuiAltScreen` member that copy mode calls. Git merges cleanly and
every runtime test still passes, because TypeScript types are erased at runtime — only `tsc` sees it.
The 1.5.2 sync renamed `shouldDeferViewportInputToOverlay` to `shouldDeferViewportInput` and produced
exactly this.

Pifork Check reports it as a `TS2551` with file and line, within the first minute of the run. Read the
run before tagging anything.

## The gate

Pushing to `pifork` starts **Pifork Check**. It runs the same steps as upstream's `ci.yml`
build-check job, minus the preview packages and the released-changelog check: `npm ci`,
`npm run build`, `npm run check`, a verification that the check left the tree clean, and the copy-mode
suites. Upstream's own `ci.yml` only triggers on `main`, `v*` tags, and PRs to `main`, so without this
workflow a push to `pifork` would get no check at all.

`npm run check` runs Biome with `--write`, so the "tree clean" step is what turns silent reformatting
or a stale generated artifact into a failure.

The check is heavy — a full-repo Biome pass plus `tsc --noEmit` over the whole workspace. On a
memory-constrained machine it can be killed before it finishes. That is what the CI gate is for: push
and read the run instead of waiting on a local check.

## Shipping a release

```sh
git switch pifork
git tag pifork-v<upstream-base>-fork.<n>    # e.g. pifork-v1.8.0-fork.1
git push origin pifork-v<upstream-base>-fork.<n>
```

The tag prefix keeps upstream's `v*`-triggered workflows from firing. `pifork-release.yml` takes the
version from the tag, applies the fork package name, builds the bundle, smoke-tests the packed
`--version` and the runtime assets, and attaches the `.tgz` plus its `.sha256` to a GitHub Release.

One tarball serves every platform: it is plain JavaScript, and npm resolves the platform-specific
dependencies at install time. The package is CLI-only — `dist/index.js` is removed and `exports` has no
library entry, so importing the package fails with `ERR_PACKAGE_PATH_NOT_EXPORTED`. Install it with
`npm install -g --prefix <dir> ./henryhwang-pifork-<version>.tgz`; a fresh install uses
`~/.pi/agent-fork` on its own, with no environment variable required.

Do not rely on `pi update` for the fork: the self-update path queries `pi.dev` for upstream versions
and can try to install a version that does not exist for the fork.

## Rules

- Do not commit on `main`; it is a fast-forward mirror of `upstream/main` (`git branch -f main
  upstream/main` if a bot commit ever lands on it).
- Do not rewrite `pifork`; `pifork-v*` tags point at its history.
- Do not publish under `@earendil-works`; the fork package is `@henryhwang/pifork`.
- Do not tag a release while the Pifork Check run for that commit is red or missing.
- Copy-mode behavior is documented in `packages/coding-agent/docs/keybindings.md`. Keep that file and
  the `tui.altScreen.copyMode*` ids in step with each other.