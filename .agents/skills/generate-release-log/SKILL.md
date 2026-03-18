---
name: generate-release-log
description: >
  Generate a release changelog from git log between two tags. Use when the user
  asks to generate release notes, changelog, or release log for a Next.js version.
user-invocable: true
argument-hint: 'git tag or from-to range, e.g. "v16.2.0-canary.0" or "from 16.1.0 to 16.2.0"'
allowed-tools: [Bash, Grep, Read, Write]
---

# Generate Release Log

Generate a changelog from git history between two canary tags.

## Usage

- `/generate-release-log` — ask the user for from-tag and to-tag
- `/generate-release-log v16.2.1-canary.0` — generate log for this tag (auto-finds previous tag)
- `/generate-release-log v16.2.0-canary.0 v16.2.0-canary.103` — explicit range

## Determine range

Ensure full history and tags:

```bash
if [ "$(git rev-parse --is-shallow-repository)" = "true" ]; then git fetch --unshallow; fi
git fetch --tags
```

**No args:** Ask the user for the from-tag and to-tag before proceeding.

Normalize all tag args: prepend `v` if missing (e.g., `16.2.0-canary.10` → `v16.2.0-canary.10`).

**1 arg:** Use as to-tag.

- **Prerelease tag** (contains `-`, e.g. `-canary.`, `-beta.`, `-alpha.`): find previous tag via `git describe --tags --abbrev=0 <to-tag>^`. Use that as from-tag.
- **Stable tag** (bare `vMAJOR.MINOR.PATCH`, no `-` suffix): find the previous stable release. Parse the version — if minor > 0, use `v<major>.<minor-1>.0`. If minor == 0, find the highest stable tag from the previous major via `git tag -l 'v<major-1>.*.0' --sort=-version:refname | grep -v '-' | head -1`. Validate the derived tag exists with `git tag -l`.

Examples:

- `v16.2.0` → from `v16.1.0`
- `v16.1.0` → from `v16.0.0`
- `v16.0.0` → from `v15.5.0` (highest minor in v15 series)
- `v16.2.0-canary.5` → from `git describe` (prerelease)
- `v16.2.0-beta.1` → from `git describe` (prerelease)

**2 args:** Use as-is.

Validate both tags exist with `git tag -l <tag>`. Stop if missing.

## Collect and parse commits

```bash
git log --first-parent --reverse --format='%s|||%aE' <from>..<to>
```

Filter out version bump commits matching `^v\d+\.\d+\.\d+(-canary\.\d+)?$`. If zero commits remain, report empty range and stop.

Extract from each line: **title** (strip `(#NNNNN)` suffix), **PR number** from that suffix.

## Categorize (first-match-wins)

| Category          | Rules                                                                                                                                                                                                                                                                 |
| ----------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Documentation** | Starts with `docs:`, `docs(`, `doc:`, `Docs:`, `Docs `, `[Docs]`, `[docs]`, `Guide:`, `CC Guide`; or subject is primarily documentation                                                                                                                               |
| **Examples**      | Starts with `fix(examples)`, `chore(examples)`, `example:`, `examples:`; or subject involves example apps                                                                                                                                                             |
| **Core**          | Clearly changes Next.js or Turbopack functionality: bug fixes, new APIs/features, config, server/build/rendering/routing/caching, security fixes, Turbopack bundler changes. `Turbopack:` and `[turbopack]` prefixes go here unless they matched Docs/Examples first. |
| **Misc**          | Everything else (default). Includes `ci:`, `test:`, `chore:`, `bench:`, `perf(` prefixes; `Upgrade React`, `[react-sync]`, `Deflake`/`Unflake`, `Update Rspack`, `Update font data`, `chore(deps):`, `AGENTS.md`; and any commit whose category is uncertain.         |

## Resolve credits

Extract GitHub usernames from author emails:

1. **Noreply:** `ID+username@users.noreply.github.com` or `username@users.noreply.github.com` → extract `username`
2. **Non-noreply:** One `gh api repos/vercel/next.js/pulls/NNNNN --jq '.user.login'` call per unique email, using any PR from that author.

Deduplicate by resolved GitHub username.

## Format and write

Sections in order, chronological within each (oldest first). Omit empty sections. Write to `release-<version>.txt` in repo root (e.g., `release-16.2.0.txt`).

```
### Core Changes

- Title: #NNNNN
...

### Documentation Changes

- Title: #NNNNN
...

### Example Changes

- Title: #NNNNN
...

### Misc Changes

- Title: #NNNNN
...

### Credits

Huge thanks to @user1, @user2, ..., and @userN for helping!
```

## Eval tests

See [`evals/README.md`](evals/README.md) for how to run eval tests for this skill.
