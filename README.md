# workflows

Reusable GitHub Actions workflows.

> Onboarding a new repo to the public-snapshot pattern? Read **[RUNBOOK.md](RUNBOOK.md)** —
> it covers the full sequence, the decision about whether a repo can be published
> in place at all, and the failure modes hit so far.

## Versioning

Two kinds of tag, the same shape `actions/checkout` publishes:

| Tag | Mutability | Purpose |
|---|---|---|
| `vX.Y.Z` | immutable | What a GitHub Release attaches to |
| `vX` | **re-pointed** at each compatible release | Tracks the newest `vX.Y.Z`, so tooling can tell a release happened |

### How to consume it

**Pin the digest, comment the tag** — the same way every other action in these repos
is pinned:

```yaml
uses: jcwearn/workflows/.github/workflows/public-sync.yaml@d05307571ec735cdd30d60377db0fff881bb78e2 # v1
```

Write `@v1` and let Renovate resolve it, or paste the digest yourself. The comment is
not decoration: it records which tag the digest came from, and it's how Renovate knows
to watch `v1` and open a PR when a release moves it.

This is why the moving tag exists even though nothing resolves `@v1` at run time. A
digest pin with nothing tracking it is a dependency that silently never updates.

For comparison, `actions/checkout` right now:

```
9c091bb…  refs/tags/v7.0.0     frozen
3d3c42e5  refs/tags/v7.0.1     frozen
3d3c42e5  refs/tags/v7         currently tracking v7.0.1
```

`@3d3c42e5… # v7` is a pin to a specific commit *and* a statement about what to follow.

### What counts as a version bump

**Major** — anything that breaks a caller that changed nothing:

- Removing or renaming an input or secret
- Making an optional input required
- Changing a default such that an unchanged caller now publishes something
  different (`ignore-file`, `message-mode`, `readme-override`)
- Changing the `permissions:` a caller must grant
- Renaming the workflow file

**Minor** — a new optional input or secret; new behaviour behind a default-off flag; new
behaviour that can only activate on the presence of a repo file no existing caller has.

That last clause is what made `python-ci.yaml`'s uv path a minor rather than a major: the
branch is entered only when the caller commits a `uv.lock`, and a caller that adds one is by
definition not an unchanged caller.

**Patch** — bug fixes, doc changes, internal refactors with identical observable
behaviour, and bumping the pinned `gitleaks-version` / `gitleaks-sha256` defaults.

### What digest pinning buys you here

A `gitleaks-version` default bump is a patch by the taxonomy above, but a newer
gitleaks can newly flag a repo that was previously passing. That would be an
unpleasant surprise if it arrived automatically.

It doesn't. Because consumers pin a digest, every release — patch included — arrives
as a Renovate PR you can read and merge on your own schedule. The moving `v1` tag is
what triggers that PR; it isn't what applies the change.

A repo that wants to opt out of even that can pin `gitleaks-version` explicitly rather
than inheriting the default.

## `public-sync.yaml`

Publishes a filtered snapshot of a private repo to a public counterpart, on every
merge to `main`.

The private repo stays canonical. The public repo receives **file trees only** —
never commits, branches, or refs from the source. Its history is an independent
linear series of `sync:` commits, so private history can't leak, and a secret
buried in the source repo's history (or in a closed PR's `refs/pull/*`, which
GitHub keeps permanently) never becomes reachable.

Naming convention: `<repo>` (private) → `<repo>-public`.

### Usage

```yaml
# .github/workflows/publish.yaml in the private repo
name: Publish Public Snapshot

on:
  push:
    branches: [main]
  workflow_dispatch:

jobs:
  publish:
    permissions:
      contents: read
    # Write @v1 and let Renovate pin it to a digest on its next run, or paste
    # the digest yourself. Either way the trailing comment must say v1.
    uses: jcwearn/workflows/.github/workflows/public-sync.yaml@v1
    with:
      target-repo: jcwearn/myrepo-public
      readme-override: .github/public-README.md
    secrets:
      DEPLOY_KEY: ${{ secrets.PUBLIC_SYNC_DEPLOY_KEY }}
```

### Inputs

| Input | Required | Default | Description |
|---|---|---|---|
| `target-repo` | yes | — | `owner/repo` of the public counterpart |
| `ignore-file` | no | `.publicignore` | rsync `--exclude-from` file. **The job fails if it's missing** rather than publishing an unfiltered tree. Pass `''` to opt out deliberately |
| `readme-override` | no | `''` | Path in the source repo to publish as the target's `README.md` |
| `message-mode` | no | `passthrough` | `passthrough` replays upstream commit messages; `generic` publishes an opaque `sync: <short-sha>` |
| `signer-name` | no | `''` | Committer name used when `SIGNING_KEY` is set |
| `signer-email` | no | `''` | Committer email used when `SIGNING_KEY` is set. **Must be an email on the account owning the key** |
| `gitleaks-version` | no | `8.30.1` | Pinned gitleaks release |
| `gitleaks-sha256` | no | (matching) | Checksum for the pinned release |
| `timeout-minutes` | no | `15` | Job timeout |

Secrets:

| Secret | Required | Description |
|---|---|---|
| `DEPLOY_KEY` | yes | SSH private key with write access to `target-repo` |
| `SIGNING_KEY` | no | SSH private key registered on the account as a **signing** key. Without it, commits push unsigned |

### Signed commits (the Verified badge)

Supply `SIGNING_KEY` plus `signer-name`/`signer-email` and published commits get
GitHub's **Verified** badge.

The constraint to understand: **GitHub matches a signature to an account by the
_committer_ email.** `github-actions[bot]` isn't an email on your account, so a
bot-committed commit can never verify no matter how it's signed. The workflow
therefore sets the **committer** to your identity.

The **author** is passed through from upstream, so a Renovate bump publishes as
Renovate rather than as the sync bot. GitHub renders "renovate-bot[bot] authored
and *you* committed". When a single sync spans commits by more than one author it
falls back to `github-actions[bot]`, since the result is genuinely collective and
crediting the newest commit's author would hand one person everyone else's work.

Author and committer are independent, so passing the author through cannot affect
verification. One consequence worth knowing: GitHub collapses the two into a single
line only when they are byte-identical, so if you want your own commits to read
"*you* authored" alone, `signer-email` has to be the same address your commits are
authored with — `you@users.noreply.github.com` and `<id>+you@users.noreply.github.com`
resolve to the same account but are not the same string.

Two failure modes worth knowing:

- **The key must be registered as a Signing Key**, not an Authentication key. GitHub's
  "New SSH key" form has a Key type dropdown that defaults to Authentication. Wrong
  type gives no error anywhere — commits just quietly never verify.
- If `SIGNING_KEY` is set but `signer-email` is empty, **the job fails** rather than
  pushing unsigned. After the commit is made, the workflow also checks that a
  signature header actually attached and fails if not, so a misconfiguration surfaces
  as a red run instead of a missing badge nobody notices.

**One signing key serves every repo pair** — generate and register it once, then reuse
it. Deploy keys are the opposite: GitHub rejects reusing one across repos, so each
pair needs its own. Personal accounts have no org-level Actions secrets, so the same
signing key still has to be set as a secret in each private repo — keep the private
key (in a password manager, not a file) rather than deleting it after the first setup.

Blast radius is wider than the deploy keys: anyone holding it can sign commits that
appear verified as you in *any* repo. Revoke from the account keys page.

### What it does

1. Checks out the source (`persist-credentials: false`) and the target (via deploy key).
2. `rsync -a --delete --exclude=.git/ --exclude-from=<ignore-file> source/ target/`.
   `--delete` propagates removals. `--exclude=.git/` is what keeps private history
   out, and also what protects `target/.git` from `--delete` — rsync excludes apply
   to both sides. **Don't remove it.**
3. Applies `readme-override`, if set.
4. **Secret-scan gate**: runs gitleaks against the rendered tree — after filtering,
   so it sees exactly what's about to be published — and fails closed on any finding.
   Findings print redacted; nothing is pushed.
5. Composes the commit message and pushes. No-ops cleanly when the filtered tree is
   unchanged, so unrelated merges don't create empty commits.

### Commit messages

Under the default `passthrough` mode the public commit carries the real upstream
subject and body, so the public history is readable on its own terms.

Subject and body come from the newest **non-merge** commit in scope — for a merged
feature branch that's the actual work, not `Merge pull request #NN`, which points at
a PR nobody outside the private repo can open. When more than one commit is being
published, they're listed as bare short SHAs. Deliberately not `owner/repo@sha`:
GitHub auto-linkifies that form into a link that 404s without private access.

Each commit ends with a `Source-commit: <full-sha>` trailer. The next run reads it
back to work out what's new, so if a sync fails and two pushes accumulate, the
following commit describes both.

Two things to know:

- **Commit messages are a leak path the tree scan can't see**, so they're scanned
  separately with `gitleaks stdin` and the push is blocked on any hit. Fix the
  upstream message, or switch to `message-mode: generic`.
- Passthrough publishes whatever your private commits discuss — internal PR numbers,
  design debate, references to private infrastructure. That's usually the point, but
  it's worth a look before enabling it on a repo with candid commit history.

A false positive from the scan should be handled with a `.gitleaks.toml` allowlist
in the source repo. Don't bypass the step — across several repos it's the only thing
standing between a bad commit and a public one.

## Setting up a new repo pair

```bash
REPO=myrepo

# 1. Public counterpart. --add-readme matters: actions/checkout can't check out
#    a completely empty repo.
gh repo create "jcwearn/${REPO}-public" --public --add-readme \
  --description "Public snapshot of jcwearn/${REPO}"

# 2. Deploy key, scoped to exactly this one public repo.
#
#    IMPORTANT: a key created by `gh` is associated with the gh CLI's OAuth
#    token, so pushes are attributed to that OAuth app. Without the `workflow`
#    scope, any push touching .github/workflows/** is rejected:
#
#      ! [remote rejected] main -> main (refusing to allow an OAuth App to
#        create or update workflow `.github/workflows/deploy.yaml`
#        without `workflow` scope)
#
#    The sync fails at the push step with everything upstream green. Grant it
#    first (--hostname is required when not on a TTY), then create the key:
#
#      gh auth refresh -s workflow --hostname github.com
#
#    If you'd rather not widen the CLI's scopes, either add `.github/workflows/`
#    to .publicignore, or add the deploy key through the github.com web UI --
#    UI-added keys aren't OAuth-app-associated and aren't subject to this.
ssh-keygen -t ed25519 -f /tmp/${REPO}-sync -N "" -C "public-sync:${REPO}"
gh repo deploy-key add /tmp/${REPO}-sync.pub -R "jcwearn/${REPO}-public" -w -t "public-sync"
gh secret set PUBLIC_SYNC_DEPLOY_KEY -R "jcwearn/${REPO}" < /tmp/${REPO}-sync
rm /tmp/${REPO}-sync /tmp/${REPO}-sync.pub

# 3. Disable Actions on the target -- synced workflow files would otherwise try
#    to run there without secrets and fail on every sync.
gh api -X PUT "repos/jcwearn/${REPO}-public/actions/permissions" -F enabled=false

# 4. Push protection, as a second layer behind the gitleaks gate
gh api -X PATCH "repos/jcwearn/${REPO}-public" \
  -f 'security_and_analysis[secret_scanning][status]=enabled' \
  -f 'security_and_analysis[secret_scanning_push_protection][status]=enabled'
```

Then copy `templates/publish.yaml` → `.github/workflows/publish.yaml` and
`templates/.publicignore` → `.publicignore` in the private repo, and adjust both.

Run it once via `workflow_dispatch` before relying on the push trigger, so the first
publish is deliberate.

### Checking the filter before you trust it

```bash
rsync -an --delete --exclude=.git/ --exclude-from=.publicignore ./ /tmp/pubcheck/
```

## `go-ci.yaml`

The Go counterpart to `node-ci.yaml` and `python-ci.yaml`, and deliberately the same
shape: check the module is tidy, build it, lint it, run the tests — using the tools and
versions the repo itself declares.

### Usage

```yaml
# .github/workflows/ci.yml
on:
  push:
    branches: [main]
  pull_request:
  workflow_dispatch:

jobs:
  ci:
    permissions:
      contents: read
    uses: jcwearn/workflows/.github/workflows/go-ci.yaml@v1
```

Start from `templates/ci-go.yaml`.

### Inputs

| Input | Required | Default | Description |
|---|---|---|---|
| `timeout-minutes` | no | `10` | Job timeout. Raise for a suite that stands up a real dependency, or a tree large enough that `-race` is slow |
| `cache-paths` | no | `""` | Extra paths to cache, newline-separated: what a test suite downloads that setup-go's caches miss. Empty adds no step |
| `cache-key` | no | `extra` | Names that cache; change it to invalidate |
| `cache-key-files` | no | `go.sum` | Glob whose contents decide when that cache is stale |

A suite that downloads at test time -- embedded-postgres fetching a Postgres build from Maven
Central on every run, say -- is both slower and flakier than it needs to be: one failed fetch
fails the run. Caching the download fixes both, and a miss only costs the download:

```yaml
    uses: jcwearn/workflows/.github/workflows/go-ci.yaml@<sha> # vX.Y.Z
    with:
      cache-paths: ~/.embedded-postgres-go
      cache-key: embedded-postgres
```

**Secrets: none.** `GITHUB_TOKEN` only, at `contents: read`.

### The contract

| Requirement | What enforces it |
|---|---|
| `go.mod` | `setup-go` errors on a missing `go-version-file` |
| `.golangci-lint-version`, pinned exact | `golangci-lint-action` errors naming the missing path |
| `.golangci.yml` | nothing — but golangci-lint falls back to its defaults, which is a weaker check than any repo here wants. `templates/ci-go.yaml` documents the minimum |
| tests discoverable by `go test ./...` | `go test` |

A repo with no test suite satisfies the contract as it stands: `go test ./...` is green on
a module with no test files and prints `no test files` per package. There is nothing to
skip, so — unlike Node, which needed `vitest run --passWithNoTests` — there is no skip
flag to refuse to add.

`.golangci-lint-version` is the Go spelling of `.node-version` and `.python-version`. It
costs `go.sum` nothing, and it keeps the rule the same everywhere here: the workflow runs
the tool, the repo pins it.

### Version precedence, and the one footgun

`golangci-lint-action` resolves the version it installs in this order:

1. the `version` input — not set by this workflow, on purpose
2. a `github.com/golangci/golangci-lint/v2 vX.Y.Z` line **in `go.mod`**
3. the `version-file` input, which this workflow points at `.golangci-lint-version`

So a repo that adds golangci-lint as a Go `tool` directive **silently overrides**
`.golangci-lint-version`. That isn't a bug — both are the repo declaring its own pin,
which is the point — but someone chasing *"why did CI run a version the file doesn't
name"* should look at `go.mod` second.

### Renovate needs a custom manager for the pin

`go.mod` is bumped natively. `.golangci-lint-version` is not, and will quietly rot at
whatever it was pinned to unless a repo adds:

```json
{
  "customManagers": [
    {
      "customType": "regex",
      "managerFilePatterns": ["/^\\.golangci-lint-version$/"],
      "matchStrings": ["^v?(?<currentValue>.+?)\\s*$"],
      "depNameTemplate": "golangci/golangci-lint",
      "datasourceTemplate": "github-releases",
      "extractVersionTemplate": "^v(?<version>.*)$"
    }
  ]
}
```

This belongs in each Go repo's `renovate.json` rather than in the shared preset, at least
until there are enough Go repos to justify moving it.

### Why there's no separate format step

`node-ci.yaml` and `python-ci.yaml` both split formatting from linting, on the grounds
that a formatting failure reading as a lint failure sends people looking in the wrong
place. That concern doesn't arise in Go, because golangci-lint **v2** doesn't treat
formatters as a second command — anything under `formatters:` in `.golangci.yml` is
reported by `golangci-lint run` as an ordinary issue tagged with the formatter that
raised it:

```
main.go:5:1: File is not properly formatted (gofmt)
```

That already reads as a formatting failure. Splitting it out would also mean installing
the same binary twice: `golangci-lint-action` keeps the extracted binary path to itself
and never calls `core.addPath`, so a later `run: golangci-lint fmt --diff` step wouldn't
find it on `PATH`.

`gofmt -l .` was the other candidate and is deliberately unused — it can't see `goimports`
grouping or any other formatter the repo enabled, so it would quietly enforce less than
`.golangci.yml` claims.

### The tidy check

`go build` and `go test` are perfectly happy with a `go.mod` that carries a requirement
nothing imports any more, or that's missing one something does. Only `go mod tidy` has an
opinion, so CI asks it and diffs the result.

This is the `npm install --package-lock-only` case, **not** the `uv lock` case that
`python-ci.yaml` deliberately omits. With a complete `go.sum`, `go mod tidy` resolves from
the module cache and the recorded hashes — it doesn't consult the index for versions it
already has, and doesn't upgrade anything. It's a pure function of the tree, so it can't
turn red on a repo nobody touched because somebody else published a release.

### Why `-race` isn't optional

Go makes concurrency easy enough that every Go repo in this account has some, and a data
race is precisely the bug that survives a hundred green runs and then corrupts state in
production. `-race` needs `CGO_ENABLED=1`, which is the `ubuntu-latest` default and is
unrelated to the `CGO_ENABLED=0` that release builds use.

### Build runs before lint and test

A compile error should read as a compile error. Both later steps would also fail on one —
golangci-lint typechecks, and `go test` builds — but each reports it in its own
vocabulary. This is the same reasoning that keeps `typecheck` separate from `build` in
`node-ci.yaml`, and it's near-free: `setup-go` restores the build cache, and the two steps
after reuse whatever `go build` compiled.

### Concurrency

Declared inside this workflow as `go-ci-<caller workflow>-<ref>`, cancelling superseded
pull request runs but never runs on `main`. **Callers must not declare their own
`concurrency:`.**

## `node-ci.yaml`

The universal core of a Node repo's checks — install, format, lint, typecheck, test,
build — as one job, in that order.

### Usage

```yaml
# .github/workflows/ci.yml
on:
  push:
    branches: [main]
  pull_request:
  workflow_dispatch:

jobs:
  ci:
    permissions:
      contents: read
    uses: jcwearn/workflows/.github/workflows/node-ci.yaml@v1
```

Start from `templates/ci-node.yaml`.

### Inputs

| Input | Required | Default | Description |
|---|---|---|---|
| `timeout-minutes` | no | `10` | Job timeout. Raise for a long build or a browser-driven suite |
| `extra-env` | no | `''` | `KEY=value` per line, set for the whole job. Rejects `GITHUB_*`/`ACTIONS_*` and anything that isn't `KEY=value` |

**Secrets: none.** `GITHUB_TOKEN` only, at `contents: read`.

### The contract

Most of what this workflow needs is not an input, because a tool already fails with a
better message than a parameter default could:

| Requirement | What enforces it |
|---|---|
| `.node-version`, pinned exact | `setup-node` errors on a missing `node-version-file` |
| `package-lock.json` | `npm ci` |
| scripts `format:check`, `lint`, `typecheck`, `test`, `build` | `npm run` exits 1 naming the missing script |

**Every input not added is a repo that conforms instead.** `world-clock` gained a
`typecheck` script rather than this file gaining a `typecheck-command`.

A repo with no test suite satisfies the contract honestly with
`"test": "vitest run --passWithNoTests"` rather than this file growing a `test: false`.
The script is real, runs the real runner, and states the repo's actual position — which
a skip flag would hide, and which would outlive the reason it was added.

### Configuration, never code

`extra-env` can only activate behaviour a caller's own committed scripts already
implement. There is deliberately no way to inject a step, and there could not be one:
`workflow_call` inputs are `boolean`, `number`, or `string` and nothing else. The only
way to fake it is running a caller-supplied string as shell — one `run:` block with no
`uses:`, no per-step `if:`, no step names in the log, and a shared workflow that executes
whatever it is handed.

`extra-env` exists for exactly one case, and the ways around it were checked and fail.
`jackson-wearn`'s build needs `SKIP_RESUME_FETCH=1`, which cannot be inferred from
`GITHUB_ACTIONS` (its `resume:fetch` script runs *inside* Actions from
`refresh-resume.yml` and must not skip) nor from `CI` (Cloudflare Pages sets it, and
Pages must fetch).

### Bespoke steps go in a local workflow

Not here, and not behind a flag. `lint: false` has no expiry date — the repo that sets it
to unblock a migration stays unlinted forever, and this file carries a permanent flag
describing a temporary state.

The worked example is `borderline`: its Chrome-driven layout suite and its generated-data
drift check are ~40 lines that mean nothing in the other repos. As a local
`ci-extras.yml` they run **in parallel** with the shared job instead of extending it, so
the repo that looked like it needed flags got *faster* by not having them. Splitting
bespoke work out of a serial job is a speedup, not a tax.

### The lockfile check

`npm ci` already fails when `package.json` and the lockfile disagree about *declared*
dependencies. The extra check here catches the narrower case it cannot see: a lockfile
that satisfies `package.json` but isn't what `npm install` would produce — hand-edited,
or a stale transitive resolution. Most lockfile changes in these repos are Renovate's,
which is why it runs everywhere rather than in the one repo that thought of it.

It is safe unconditionally **only because `.node-version` is mandatory.** Pinning Node
pins the npm bundled with it, so a lockfile-format change can only arrive attached to a
deliberate `.node-version` bump someone is already reading. Make the pin optional and
this check becomes a time bomb on GitHub's runner-image schedule.

### Renovate merges to `main` are not rechecked

A `push` to `main` whose head commit is Renovate's (author name or username contains
`renovate`, or a merge commit whose message names a `/renovate/` branch) skips the job.
Renovate merges only after the PR's own run passed, and the merged tree is the tested
one, so the rerun cost a full run per merge. Every other push to `main` still runs. This
assumes the caller triggers on `push` to `main` and on `pull_request`, and that merged
Renovate PRs were green; nothing else checks a Renovate merge.

### Concurrency

Declared inside this workflow as `node-ci-<caller workflow>-<ref>`, cancelling superseded
pull request runs but never runs on `main`. **Callers must not declare their own
`concurrency:`** — two groups for one logical run means the outer one holds a slot while
the inner one queues behind it.

## `python-ci.yaml`

The Python counterpart to `node-ci.yaml`, and deliberately the same shape: lint, check
formatting, run the tests — using the tools the repo itself declares.

### Usage

```yaml
# .github/workflows/ci.yml
on:
  push:
    branches: [main]
  pull_request:
  workflow_dispatch:

jobs:
  ci:
    permissions:
      contents: read
    uses: jcwearn/workflows/.github/workflows/python-ci.yaml@v1
```

Start from `templates/ci-python.yaml`.

### Inputs

| Input | Required | Default | Description |
|---|---|---|---|
| `timeout-minutes` | no | `10` | Job timeout. Raise for a suite that drives a browser or talks to a real service |

**Secrets: none.** `GITHUB_TOKEN` only, at `contents: read`.

### The contract

Two requirements are shared by every caller:

| Requirement | What enforces it |
|---|---|
| `.python-version` | see the table below — it differs by path |
| tests discoverable from the repo root | `pytest` |

The rest depend on how the repo installs:

| | pip repo | uv repo |
|---|---|---|
| **Selected by** | anything without a `uv.lock` | a committed `uv.lock` |
| **Manifest** | `requirements-dev.txt`, which should `-r requirements.txt` | `uv.lock` + `[dependency-groups] dev` in `pyproject.toml` |
| **Install** | `pip install -r requirements-dev.txt` | `uv sync --locked` |
| **`.python-version`** | `setup-python` errors on a missing `python-version-file` | the detect step errors — `setup-uv` has no `python-version-file`, and `uv sync` would otherwise fall back to `requires-python` |
| **Lockfile freshness** | not checked | `uv sync --locked` fails on drift |
| **`ruff` and `pytest` pinned** | in `requirements-dev.txt` | in the `dev` group |

### Why there's no `package-manager` input

A committed `uv.lock` **is** the declaration, in exactly the way `package-lock.json` and
`requirements-dev.txt` already are. An input would be a second place to say the same thing,
and the two can disagree — nothing would stop a caller passing `package-manager: pip` while
committing a `uv.lock`. The rule stays what it is everywhere else here: the repo's own files
are the contract.

The honest cost is that the branch is implicit, so a run log shows skipped steps and a
reader has to work out which half executed. The detect step prints `Package manager: uv` (or
`pip`) for exactly that reason.

`resume` is the first uv consumer. No repo predating it has a `uv.lock`, which is why adding
this path could not change an existing caller's behaviour.

### Pin `.python-version` to what the *container* runs

Not to the newest release. `withjoy-exporter` ran CI on Python 3.14 while its
`playwright/python:v1.62.0-noble` base image shipped **3.12.3** — so every green run was
verifying an interpreter production never executed.

```bash
docker run --rm <base image> python -V
```

Pin the **minor**, not the patch. The patch is chosen by the base image rather than by
you, so pinning it exactly turns a harmless base-image rebuild into a red run. A minor
move is the one that matters, and it arrives as a visible Renovate bump of the image
digest.

This is the opposite call from the Node repos, where the version is ours to choose and
`.node-version` is pinned exact.

**No container?** The rule is unchanged — pin what actually executes the code, which is then
whatever your own toolchain runs. Still the minor, not the patch. `uv python pin 3.13` writes
the file for you.

### Why ruff isn't pinned here

There are two pinning idioms in this repo and they are not interchangeable:

| Kind | Where the version lives |
|---|---|
| Tool the **workflow** downloads | version + `sha256` in the workflow, deliberately hidden from Renovate — `actionlint` in `ci.yaml`, `gitleaks` in `public-sync.yaml` |
| Tool the **repo** declares | exact pin in the repo's manifest, Renovate bumps it there — `ruff` in `requirements-dev.txt` or `[dependency-groups] dev`, `oxlint`/`prettier` in `devDependencies` |

Ruff is the second kind. That keeps both CI workflows structurally identical — each just
runs the repo's own tools — and means a ruff release that newly flags a repo arrives as a
reviewable PR rather than a surprise red run on somebody else's schedule.

### Adopting ruff on a codebase that has never been linted

Three commits, ordered so the formatting one is blame-ignorable on its own:

1. `ruff.toml`, `.python-version`, `ruff==X.Y.Z` in `requirements-dev.txt` — no code changes.
   On a uv repo that is `uv add --group dev ruff==X.Y.Z pytest==A.B.C`, which re-locks
   `uv.lock` for you
2. `ruff format .` — alone, nothing else in it
3. `.git-blame-ignore-revs` recording that commit's SHA

A repo that has never been linted will usually need a fourth commit, between 1 and 2, fixing
what `ruff check` finds. Keep it separate from the reformat so step 2 stays the only commit
worth blame-ignoring.

Use `ruff.toml`, not `pyproject.toml`, unless the repo really is a package — a
`pyproject.toml` invites tooling to treat it as installable.

Leave `[lint] select` at ruff's default for the first adoption, then widen one rule
family at a time. Note the default is **wider than `["E4","E7","E9","F"]`** in current
ruff — `withjoy-exporter` expected near-zero findings and got 21, of which 18 autofixed.

Fix findings rather than `# noqa`-ing them, or the first adoption PR establishes that the
linter is advisory. A deliberate exception is fine when it's genuinely a design choice —
write the reason next to it. Two traps worth knowing:

- A comment that *begins* `# noqa` is parsed as a blanket noqa directive. `RUF100` catches it.
- `ruff check --fix` leaves "unsafe" fixes alone, and they can be interpreter-dependent.
  `FURB162` (dropping `.replace("Z", "+00:00")`) is only correct on 3.11+. Verify in the
  container before applying.

## `docker-build.yaml`

One implementation of "build the container", used both to validate a pull request and to
push a release. `release.yaml` calls it too, so there is a single copy rather than one per
repo.

### Usage

```yaml
# .github/workflows/build-image.yml -- build on a PR, push nothing
on:
  pull_request:
    branches: [main]

jobs:
  build:
    permissions:
      contents: read
    uses: jcwearn/workflows/.github/workflows/docker-build.yaml@v1
```

Start from `templates/ci-docker.yaml`.

### Inputs

| Input | Required | Default | Description |
|---|---|---|---|
| `context` | no | `.` | Docker build context, relative to the repo root |
| `image` | no | `''` | Full GHCR image to push. **Empty builds without pushing** |
| `tags` | no | `''` | Newline-separated tags. Required when `image` is set |
| `ref` | no | `''` | Commit to check out. Empty takes the event's own ref |

**Secrets: none.** `GITHUB_TOKEN` only, and only on the push path.

### `image` decides whether it pushes

There is no `push:` boolean. Empty `image` means build and throw away; a set `image` means
build, tag and push. Two ways to say the same thing is how you end up with `push: true`
and nothing to push to, and it mirrors how `release.yaml` already treats an empty `image`
as "this repo has no build step".

The registry login is skipped entirely when not pushing, so a PR build needs no
credentials and no `packages` scope.

### ⚠️ This workflow declares no `permissions:`, and must not

`node-ci.yaml` and `python-ci.yaml` both declare `permissions: contents: read` at workflow
level. This one cannot.

`release.yaml` calls it from a job gated on `inputs.image != ''`. GitHub validates a
nested job's requested permissions **statically, before any `if:` is evaluated** — so if
this file declared `packages: write`, every `release.yaml` caller that sets *no* image
would fail to parse, because a job it never runs asked for a scope it was never granted.
That is the same bug documented under `release.yaml` below, relocated one level down.

Declaring `contents: read` instead is no better: workflow-level permissions in a reusable
workflow are a **ceiling**, so the push path could then never inherit `packages: write`.

So it declares nothing and inherits. Callers declare what they grant — `contents: read`
for a PR build, `contents: write` + `packages: write` for a release.

### What is not an input, and why

| Not an input | Because |
|---|---|
| Dockerfile path | Every Dockerfile in these repos is `<context>/Dockerfile` |
| `platforms` | Nothing here uses `setup-qemu-action`; all builds are single-arch |
| build args | No consumer, and the input most likely to become code-in-config |
| cache settings | Identical in every copy this replaces — parameterising them reopens the drift it closes |

Each is a minor bump away if a repo genuinely needs it. Adding them now would be a flag
with no expiry date.

## `cloudflare-pages-deploy.yaml`

Builds a Pages site and deploys it with the calling repo's **own** Cloudflare token,
replacing Cloudflare's dashboard Git integration.

The integration it replaces authenticates through a single account-level Cloudflare
GitHub App shared by every repo, and that connection cannot be split per app. Each caller
now holds a token minted and scoped for it alone. Be clear about what that does and does
not buy: "Cloudflare Pages Write" exists only at **account** scope — Cloudflare offers no
per-project narrowing — so a leaked token can still edit every Pages project on the
account. What per-app tokens buy is independent rotation, independent revocation, and
per-app attribution in the audit log. That is a real improvement and it is not isolation.

### Usage

```yaml
# .github/workflows/deploy.yml
on:
  push:
  workflow_dispatch:

permissions:
  contents: read
  pull-requests: write

jobs:
  deploy:
    uses: jcwearn/workflows/.github/workflows/cloudflare-pages-deploy.yaml@v1
    with:
      project-name: my-pages-project
    secrets:
      CLOUDFLARE_API_TOKEN: ${{ secrets.CLOUDFLARE_API_TOKEN }}
      CLOUDFLARE_ACCOUNT_ID: ${{ secrets.CLOUDFLARE_ACCOUNT_ID }}
```

`on: push` with no branch filter is deliberate — see **Previews** below.

### Inputs

| Input | Required | Default | Description |
|---|---|---|---|
| `project-name` | yes | — | The Cloudflare Pages **project** name, which is not always the repo name |
| `ref` | no | `''` | Commit to build and deploy. Empty takes `github.sha` |
| `output-dir` | no | `dist` | Directory the build writes, relative to the repo root |
| `build-command` | no | `npm run build` | npm script invocation that produces `output-dir` |
| `production-branch` | no | `main` | A deploy whose `--branch` equals this is production; anything else is a preview |
| `timeout-minutes` | no | `10` | Job timeout. Raise for repos with a long build |
| `extra-env` | no | `''` | `KEY=value`, one per line, applied job-wide before the build |

**Secrets:** `CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID`, both required.

### ⚠️ It builds the commit you were *triggered by*. Pass `ref` when that is wrong

A reusable workflow inherits the **caller's** `github` context, so `github.sha` in here is
the head the calling run STARTED at. For a plain `on: push` caller that is exactly the
commit you want, and `ref` can stay empty.

It is the wrong commit for a caller whose earlier job commits to the branch and then calls
this one. That commit did not exist when `github.sha` was resolved, so this workflow
checks out the one before it, builds *that* tree, and ships it.

Both nightly refresh jobs on this account had that shape, and both shipped the previous
commit on every run they made. `jcwearn/jackson-wearn` run 32315077064 is the clearest
look at it: the refresh job committed `1d5992c` at 23:53:07, and the deploy job checked
out `b617c43` at 23:53:20 and shipped it as `pages deploy dist --commit-hash=b617c43` —
the commit *before*, whose `public/resume.pdf` was still the old one. Green every time.
The site only ever caught up because an unrelated merge to `main` fired the push-triggered
deploy against the real head, which is also what makes it look fine whenever you go and
check.

So: **if a job in your workflow pushes before this one runs, pass the SHA it pushed.**

```yaml
jobs:
  refresh:
    outputs:
      sha: ${{ steps.commit.outputs.sha }}
    steps:
      # ...
      - id: commit
        run: |
          git push
          # After the push, and after any rebase -- a rebase rewrites the commit,
          # so a SHA read earlier names an object the deploy job cannot check out.
          echo "sha=$(git rev-parse HEAD)" >> "$GITHUB_OUTPUT"

  deploy:
    needs: refresh
    uses: jcwearn/workflows/.github/workflows/cloudflare-pages-deploy.yaml@v1
    with:
      project-name: my-pages-project
      ref: ${{ needs.refresh.outputs.sha }}
```

`--commit-hash` follows `ref` too, so the dashboard's deployment list names the commit
that actually shipped. That half matters as much as the checkout: while both read
`github.sha`, the run was green *and* the dashboard agreed with it, which is how this went
unnoticed across two repos.

### `project-name` is the PROJECT, not the repo

Getting it wrong does not fail. `wrangler pages deploy` **creates** a project that does
not exist, so a typo yields a second, empty project and a site that silently stops
updating while the old one keeps serving. Check it against the dashboard, not against the
repo name — `borderline` deploys to `borderline-golf`, `priceatronic2` to `priceatronic`,
`anupamaandjackson` to `anupama-and-jackson`.

### Previews are a requirement, not a bonus

Callers trigger on push to **any** branch, not on `pull_request`. That is what the Git
integration did — a branch pushed without a PR still got a preview — and wiring both would
double-deploy every PR branch.

The branch-alias URL scheme is a property of the Pages **project**, not of the Git
integration: Cloudflare builds `<branch>.<project>.pages.dev` from whatever `--branch` it
is given. Passing `github.ref_name` reproduces exactly the URLs the integration produced,
so a branch bookmarked on a phone keeps working and keeps updating.

A preview also edits a sticky comment onto any open PR for the branch, formatted to match
Cloudflare's own. Reporting only: it never fails the job.

### Renovate group branches get no preview

The deploy job is skipped for `renovate/` branches that are not `renovate/major-*` and do
not end in `.x` — the group branches, such as `renovate/non-major-dependencies`,
`renovate/react-monorepo` and `renovate/lock-file-maintenance`. Single-dependency branches
are named `<dep>-<N>.x` for major and non-major alike, so they cannot be told apart and
keep their preview. Production deploys from the production branch are never skipped.

### Concurrency

Declared inside this workflow as `cloudflare-pages-deploy-<project-name>-<ref>`, keyed on
the project because the project is what two deploys actually contend for. It used to key
on `github.workflow`, which inside a reusable workflow is the **caller's** — so a
push-triggered deploy and a nightly-refresh-triggered deploy of the same project sat in
different groups and could upload concurrently, last finisher winning.

**Callers must not declare their own `concurrency:`** — two groups for one logical run
means the outer one holds a slot while the inner one queues behind it.

Superseded **preview** builds are cancelled: the branch alias points at the newest
deployment regardless, so an overtaken one has nothing to contribute. Production is never
cancelled — a cancelled deploy leaves the site on the previous commit behind a green
check, which is the worst of both.

## `release.yaml`

Cuts a release for the calling repo when a labelled PR merges to `main`. Every PR
carries exactly one of:

| Label | Effect |
|---|---|
| `release:major` | `vX.Y.Z` → `v(X+1).0.0` |
| `release:minor` | → `vX.(Y+1).0` |
| `release:patch` | → `vX.Y.(Z+1)` |
| `release:skip` | No release. Green run, no tag |

`release:skip` exists so a docs-only or CI-only PR has a way out that isn't "forget
the label and go red after the merge."

### Usage

For a repo whose artifact is the git ref — a reusable workflow, an action:

```yaml
# .github/workflows/release.yaml
on:
  pull_request:
    types: [closed]
    branches: [main]

jobs:
  release:
    if: github.event.pull_request.merged == true
    permissions:
      contents: write
    uses: jcwearn/workflows/.github/workflows/release.yaml@v1
```

For a repo that ships a container image, add `image` and `packages: write`:

```yaml
jobs:
  release:
    if: github.event.pull_request.merged == true
    permissions:
      contents: write
      packages: write
    uses: jcwearn/workflows/.github/workflows/release.yaml@v1
    with:
      image: ghcr.io/jcwearn/myrepo
```

### Inputs

| Input | Required | Default | Description |
|---|---|---|---|
| `image` | no | `''` | GHCR image to build and push. Empty means the repo has no build step and the git ref is the artifact |
| `image-context` | no | `.` | Docker build context, relative to the repo root |
| `image-tag-prefix` | no | `''` | Prepended to the semver image tags. Docker convention is no prefix. Pass `v` only to preserve an existing published tag shape |
| `move-major-tag` | no | `false` | Also publish a `vX` tag re-pointed at each release. Turn on when something resolves the repo by git ref, so Renovate has a tag to follow. Leave off for image repos — they're consumed by image tag, so the git tag would never be read |

Outputs: `released` (`true`/`false`) and `version` (e.g. `v1.2.3`, empty when skipped).

### Secrets

| Secret | Required | Description |
|---|---|---|
| `client-id` | no | Client ID (`Iv23li…`) of a GitHub App installed on the calling repo, with `contents: write` and `workflows: write`. Not the numeric App ID — `create-github-app-token` deprecated that input |
| `private-key` | no | Private key for it. Set both, or neither |

Leave both unset and everything runs on `GITHUB_TOKEN`, which is right for most
repos. Set them for a repo whose PRs edit `.github/workflows/**`, because of a rule
that looks like an under-granted `permissions:` scope and is not one:

> GitHub refuses any write — `git push`, `POST git/refs` and the releases API alike —
> that would introduce `.github/workflows` content **not already on the default branch
> tip**, unless the token carries `workflows`. `GITHUB_TOKEN` never can: there is no
> `permissions: workflows:` key to grant.

Tagging trips this whenever a *later* PR changed a workflow file between the merge and
the push, so the release cannot tag its own merge commit:

```
! [remote rejected] v1.7.3 -> v1.7.3 (refusing to allow a GitHub App to create or
  update workflow `.github/workflows/cloudflare-pages-deploy.yaml` without
  `workflows` permission)
```

It reads as flaky because it depends on how close together two PRs merged. It isn't:
[run 32497730627](https://github.com/jcwearn/workflows/actions/runs/32497730627) tags
one commit four ways and the answer is the same every time — allowed when the commit's
`.github/workflows` tree matches the tip, refused when it doesn't, on every write path.
Being behind the tip is fine on its own.

They're **secrets rather than inputs** because a reusable workflow prints its inputs
into the run log.

```yaml
jobs:
  release:
    if: github.event.pull_request.merged == true
    permissions:
      contents: write
    uses: jcwearn/workflows/.github/workflows/release.yaml@v1
    secrets:
      client-id: ${{ secrets.RELEASE_APP_CLIENT_ID }}
      private-key: ${{ secrets.RELEASE_APP_PRIVATE_KEY }}
```

**The caller job must declare `permissions:`.** This account's default
`GITHUB_TOKEN` permission is `read`, and a reusable workflow can only *narrow* what
the caller granted — the `permissions:` blocks inside `release.yaml` are a ceiling,
not a grant.

Two symptoms, and the second is the one that surprises people:

| Under-granted scope | Symptom |
|---|---|
| One a job actually **uses** | Run goes green through build, then 403s on the tag push |
| One any nested job merely **declares** | `Invalid workflow file … is requesting 'packages: write', but is only allowed 'packages: none'` — the workflow doesn't run at all |

The second is checked **statically, before any `if:` is evaluated**, so a job that
would have been skipped still invalidates the file. That's why the `build` job
declares no `permissions:` of its own and inherits the caller's instead — otherwise
every caller that builds no image would still have to grant `packages: write` to
satisfy a job that never runs. This repo's own first release run is what found it.

### What it publishes

- An immutable `vX.Y.Z` tag.
- One GitHub Release, on `vX.Y.Z`. **Never on a moving tag** — a Release on a tag that
  moves makes "latest release" jump backwards and breaks `--notes-start-tag`.
- With `move-major-tag: true`: a `vX` tag re-pointed at the same commit.
- When `image` is set: `X.Y.Z`, `X.Y`, `X`, and `sha-<short>` image tags on GHCR.

### Why build comes before tag

```
plan → build [skipped when image is empty] → publish
```

`publish` `needs: build`, and its condition excludes `failure` and `cancelled`, so
**nothing is tagged until the artifact it names already exists.**

This is the whole reason the workflow is centralised rather than copied. The
implementation it replaces tagged first and built second, and `ansible-runner`
`v0.1.29`–`v0.1.35` are the result: seven git tags and seven GitHub Releases with no
container image behind them, over a month, unnoticed. On a failed build this ordering
leaves an image with no tag instead — recoverable, because a retry recomputes the
same version and overwrites the image from the same source.

### Concurrency

One group per calling repo, `cancel-in-progress: false`. A cancelled release can
leave an image pushed with no tag, or a tag with no Release.

Queue depth is 1, so merging three PRs in quick succession can cancel the middle run
*while it is still pending*. Nothing partial happens — that PR simply never releases.
Recover with "Re-run all jobs". Don't "fix" this by allowing cancellation; it trades
a benign miss for a torn release.

**"Re-run all jobs", not "Re-run failed jobs".** The latter keeps the successful `plan`
job's outputs, so the retry re-uses a version another release may have published since.
`publish-tag` checks for that and says so, rather than letting it surface as
`fatal: tag 'vX.Y.Z' already exists` — a message that points at `next-version` and
wastes your time there.

## `require-release-label.yaml`

Fails a PR that doesn't carry exactly one release label, so the mistake is visible
before the merge rather than as a failed release afterwards.

```yaml
on:
  pull_request:
    types: [opened, reopened, edited, labeled, unlabeled, synchronize]
    branches: [main]

jobs:
  check:
    uses: jcwearn/workflows/.github/workflows/require-release-label.yaml@v1
```

**Keep `edited` in that list.** It's what fires when a PR's base branch changes. Drop
it and a stacked PR retargeted onto `main` after its parent merges never runs this
check at all — every earlier event was filtered out by `branches: [main]` while the
base was still the parent branch, and the retarget is the only thing that happens
afterwards. This repo's own PR #7 hit exactly that.

**Advisory only without branch protection**: a red check here does not block a merge.
A PR merged without a label produces a red release run and no tag, which is the safe
direction.

## Composite actions

The pieces of real logic live in `.github/actions/` rather than inline in the
workflows, so `tests/` can exercise the code that actually runs instead of a copy of
it. Both halves of the label check call the same action, so the vocabulary is defined
once.

| Action | Purpose |
|---|---|
| `release-label` | Resolve a PR's labels into a bump, or a decision not to release |
| `next-version` | Compute the next semver tag from the tags already in the repo |
| `extra-env` | Validate `KEY=value` lines and export them to the job environment |
| `publish-tag` | Push the immutable `vX.Y.Z` tag, re-point the moving `vX` alias, and explain a refused push |

`extra-env` is the newest and makes the case for the rule plainly: it is the one place
a caller's string reaches something a shared workflow executes, and writing
`tests/test-extra-env.sh` against the real script is what found that a malformed line
used to leave the lines *before* it already appended to `$GITHUB_ENV`. Inline in the
workflow, that bug had nowhere to be caught.

They're usable on their own if you want the pieces without the workflow:

```yaml
- id: label
  uses: jcwearn/workflows/.github/actions/release-label@v1
  with:
    labels: ${{ toJson(github.event.pull_request.labels.*.name) }}
```

Two things to know if you edit them:

- **They're referenced by full path, not `./`.** Inside a reusable workflow called
  from another repo, `uses: ./...` resolves against the *caller's* checkout, where
  this repo's files don't exist. A composite action referenced as
  `jcwearn/workflows/.github/actions/...@v1` brings its own files with it.
- **`next-version` reads the tag list from the workspace**, so the calling job must
  check out with `fetch-depth: 0` first. A shallow clone carries no tags and every
  release comes out as `v0.0.1`.

Run the tests with `bash tests/test-release-label.sh` and
`bash tests/test-next-version.sh`. Both are portable to bash 3.2 on purpose — the
runner has bash 5, but macOS ships 3.2, and a script that only executes in CI is a
script nobody can test before pushing.
