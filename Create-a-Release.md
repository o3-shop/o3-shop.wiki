# Create a Release

A complete o3-shop release is cut by one command — `bin/release` —
followed by clicking **Publish** on the resulting GitHub draft
releases. This page documents that workflow plus the manual fallback
for the case where `bin/release` is unavailable.

> Architecture note: `o3-shop/shop-metapackage-ce` is the **compilation**
> — it pins the full dependency set (shop-ce, themes, bundled modules,
> framework packages) and carries the
> `replace: oxid-esales/oxideshop-metapackage-ce` clause. `o3-shop/o3-shop`
> is a **thin project** whose `require` lists only the metapackage. (A
> short-lived v1.6.1-RC series folded the metapackage into
> `o3-shop/composer.json`; that was reverted in
> [o3-shop/o3-shop#169](https://github.com/o3-shop/o3-shop/issues/169) —
> the metapackage is the single compilation and is **not** archived.)

---

## TL;DR

```
bin/release --from <prev-tag> --to <new-tag> --dry-run   # review the plan
bin/release --from <prev-tag> --to <new-tag>             # cut the release
```

`shop-ce`, `shop-metapackage-ce`, and `o3-shop` are all tagged at the
`--to` version automatically (in lockstep) — no per-repo flags needed for
the compilation. See **Bump levels** below.

Then publish the resulting GitHub draft releases (one click per repo) —
plus any leftover `RC*` drafts as pre-releases — review/merge the
auto-opened `Merge v<x>.<y>.<z> release into main` PRs (final releases
only), and roll the docs forward in
[`o3-documentation`](https://github.com/o3-shop/o3-documentation): a
What's Changed PR **and** a matching `vX.Y.Z` tag + GitHub release, which
is what makes [docs.o3-shop.com](https://docs.o3-shop.com) build a
versioned [What's Changed](https://docs.o3-shop.com/en/latest/WhatsChanged.html)
page.

---

## Prerequisites

- Local clone of [`o3-shop/shop-ce`](https://github.com/o3-shop/shop-ce)
- [`gh` CLI](https://cli.github.com/) authenticated (`gh auth status`)
- `git` push permissions to the o3-shop org
- Currency exchange rates refreshed (see **Pre-release housekeeping**
  below) — `bin/release` does not automate this

---

## Versioning and tags

| Version Type      | Example       | Pre-release Checkbox |
| ----------------- | ------------- | -------------------- |
| Stable            | v1.3.4        | ❌ Unchecked         |
| Release Candidate | v1.3.4-RC1    | ✅ Checked           |
| Beta              | v1.3.4-beta1  | ✅ Checked           |
| Alpha             | v1.3.4-alpha1 | ✅ Checked           |

- Always use semantic versioning (MAJOR.MINOR.PATCH).
- Always use a `v` prefix in both Git tags and `composer.json` (e.g.
  `v1.3.4`).
- The GitHub pre-release flag must match the tag suffix when the draft
  is published.

---

## The release graph

`bin/release` walks the dependency tree derived from
`o3-shop/composer.json` and produces a coordinated cut across every
repo in that tree. The graph has four tiers:

- **Tier 0 — leaf packages.** `shop-facts`,
  `shop-composer-plugin`, `shop-unified-namespace-generator`,
  `o3-Theme`, `wave-theme`, `shop-demodata-ce`, `gdpr-optin-module`,
  `usercentrics`, `tinymce-editor`, `shop-ide-helper`,
  `developer-tools`, `codeception-modules`,
  `codeception-page-objects`, `MinkSeleniumDriver`.
- **Tier 1 — `shop-ce` and `testing-library`.** Each pins various
  tier-0 deps in its own `composer.json`.
- **Tier 2 — `shop-metapackage-ce`.** The compilation: pins `shop-ce`,
  the tier-0 components and the exact framework package set, and carries
  the `replace: oxid-esales/oxideshop-metapackage-ce` clause.
- **Tier 3 — `o3-shop`.** A thin project: `require` lists only
  `shop-metapackage-ce`; `testing-library` and `shop-ide-helper` come in
  via `require-dev`.

Tiers are derived from the topological sort at runtime; there is no
manifest file. Adding a new release-eligible repo means adding it to a
`require` / `require-dev` list. Nothing else.

For each repo in the walk, the CLI picks a version using:

1. **Reuse `from_pin[repo]`** when the repo has no commits or new
   tags newer than what shipped in `--from`. No new tag for that repo.
2. **Use `latest_tag`** on the release branch when changes exist and
   the latest tag is compatible with the shop's stability target.
   (Final shop releases reject pre-release dep tags; RC shop releases
   accept either.)
3. **Cut a new tag** when changes exist beyond the latest tag, or no
   usable tag is present yet. See **Bump levels** below.

---

## Bump levels for new tags

When the CLI cuts a new tag, the bump level is resolved with this
precedence (first match wins):

1. **`--bump <repo>=<level>` flag** at invocation. Ad-hoc; this run
   only. Leaves any committed `.next-bump` file alone.
2. **`.next-bump` file** at the repo root on the release branch.
   One line, vocabulary `patch` / `minor` / `major` / `v<exact-version>`.
   Consumed by the release — the CLI deletes the file in the same
   commit it cuts the tag from, so the next release defaults back to
   patch unless a fresh marker is committed.
3. **Default: `patch`.** Never accidentally signals an API break.

`shop-ce`, `shop-metapackage-ce`, and `o3-shop` always tag with `--to`
verbatim — they *are* the shop release (the code, the compilation, and the
project move in lockstep with the shop version). This is unconditional and
beats any `--bump` / `.next-bump`. Every other repo bumps its own version
line.

The `.next-bump` file never reaches a consumer. Every
release-eligible `composer.json` carries
`"archive": { "exclude": [".next-bump"] }`, so even dev-branch
installs (`composer require <pkg>:dev-b-1.6`) skip it.

**Examples:**

- `testing-library v1.2.5` → `v1.2.6` (default patch).
- `gdpr-optin-module v1.0.1` with `.next-bump: minor` committed →
  `v1.1.0` (file wins; file deleted in the release commit).
- `shop-facts v1.0.4` with `--bump shop-facts=v2.0.0` →
  `v2.0.0` (flag wins; committed `.next-bump`, if any, untouched).

---

## Pre-release housekeeping

### Refresh currency exchange rates

The seeded currencies live in **two repositories** (`shop-ce` and
`shop-demodata-ce`). Both must be updated together so fresh installs
and demo installs show the same numbers. Stale rates make the project
look dormant — refresh them at least once per release cycle.
`bin/release` does **not** automate this.

#### 1. Get current rates

Use the ECB euro reference rates (authoritative, daily):
[ecb.europa.eu](https://www.ecb.europa.eu/stats/policy_and_exchange_rates/euro_reference_exchange_rates/html/index.en.html).
The ECB does not publish on weekends; use the latest weekday rate.
Record GBP, CHF, USD (EUR is base = 1.00).

#### 2. Update `shop-ce`

One canonical seed line plus a chain of dependent test fixtures:

- `source/Setup/Sql/initial_data.sql` — the `aCurrencies` row (OXID
  `3c4f033dfb8fd4fe692715dda19ecd28`). The value is a PHP `serialize`d
  array string of entries shaped `NAME@ RATE@ DEC@ THOUSAND@ SYMBOL@ DECIMALS`.
  **Critical:** if a new rate string is a different byte length than
  the old one, you must also update the `s:NN` length prefix that
  immediately precedes that entry — `unserialize` silently fails on
  mismatched lengths. Sticking to the `X.XXXX` format (4 decimals,
  6 chars) keeps the prefixes intact and turns the change into a
  value-only diff.
- `tests/Acceptance/Admin/FunctionalityInAdminTest.php` — Selenium
  asserts the literal seeded string in admin → Currencies. Update
  both assertions in `testCurrencyValues`.
- `tests/Unit/Core/ConfigTest.php`,
  `tests/Integration/Encoding/UtfTest.php` — Currency-object fixtures
  used by `getCurrencyArray()` assertions; must match the seed exactly.
- Several model tests hardcode **display values derived from the
  rates** (e.g. `100 * old CHF rate = 143.26`;
  `10 + old CHF rate * 10 = "10 +14,33 CHF"`; clamp thresholds in
  `PaymentTest`; CHF basket sums in `DeliverysetListTest`). They
  cascade. Don't try to find them by hand — see step 4.

#### 3. Update `shop-demodata-ce`

`src/demodata.sql` — the **same** `aCurrencies` row with the **same
OXID** and **same value** as in `initial_data.sql`. The demo install
seed must mirror the fresh-install seed; otherwise the two install
paths diverge.

#### 4. Surface every dependent test in one pass

The default `tests/phpunit.xml` stops at the first failure. For seed
refreshes that's painful — every fix uncovers the next failure and you
pay a full setup cost per iteration. Use the `--all-failures` flag:

```
./docker.sh test --all-failures
```

This generates a temp PHPUnit config with `stopOnError` /
`stopOnFailure` flipped off, runs the entire suite, and reports every
dependent assertion in one shot. Fix them as a batch, re-run, repeat
until green.

#### 5. Verify

1. `./docker.sh cs-fixer`
2. `./docker.sh test --all-failures` — must be all green.
3. `./docker.sh rebuild` then admin → Master Settings → Core Settings
   → Settings tab → Currencies — confirm the textarea shows the new
   rates. Switch to a non-EUR currency on the storefront and confirm
   prices recompute.

#### 6. Open two PRs

One per repo (`shop-ce`, `shop-demodata-ce`), targeting each repo's
release branch. They are independent — either can land first without
breaking the other. Once both are merged, you can run `bin/release`.

---

## Standard release workflow

### 1. Dry-run

```
bin/release --from v1.6.1 --to v1.6.2 --dry-run
```

Prints the planned per-repo decision (chosen version, source —
unchanged-since-from / latest-tag / cut-new-tag), planned
constraint edits, and the aggregated cross-repo release-notes
markdown that will be attached to the o3-shop draft.

Review the output. Iterate on `--bump` flags or `.next-bump` commits
until the plan is what you want.

### 2. Real run

Drop `--dry-run`:

```
bin/release --from v1.6.1 --to v1.6.2
```

The CLI runs per-repo pre-flight gates (clean tree, on the expected
release branch, `composer install` resolves, tests green, no unmerged
previous merge-back PRs) **before any state-changing action**. On any
pre-flight failure it aborts before touching anything and prints the
combined diagnostic.

For each repo where a new version is cut it then:

- Commits the constraint bumps and any `.next-bump` deletion in a
  single commit, pushed directly to the release branch (no PR).
- Cuts the tag at that commit and pushes it.
- Creates a **draft** GitHub release at that tag (auto-generated
  per-repo notes; the o3-shop draft additionally carries the
  aggregated cross-repo body).
- For **final** shop releases only: auto-opens a
  `Merge v<x>.<y>.<z> release into main` PR per repo.

The CLI does not publish anything — that's the next step.

> **Verify Packagist picked up every new tag** before testing the
> install or publishing the drafts. Packagist's GitHub webhook is
> per-package and not always reliable — one repo can lag while the
> rest sync immediately. Spot-check each newly tagged package on
> Packagist (e.g.
> [packagist.org/packages/o3-shop/tinymce-editor](https://packagist.org/packages/o3-shop/tinymce-editor))
> — the new tag must be listed under **Versions**. If it isn't, click
> **Update** on that package's Packagist page to trigger a fresh sync.
> See **"Packagist hasn't indexed a new tag"** under Troubleshooting
> below.

### 3. Publish the drafts

Open each repo's Releases page and click **Publish** on the final
`vX.Y.Z` draft. Confirm the **Set as a pre-release** checkbox matches the
tag suffix (see the table at the top of this page) — the final stable cut
is **not** a pre-release and should be the only **Latest** release.

The aggregated cross-repo release notes are pre-attached to the
**o3-shop** draft.

> A draft release shows an `untagged-…` URL and does **not** appear in the
> public Releases list until you publish it — that's expected, the tag is
> already pushed.

**Clear the `RC*` draft backlog.** Every RC cut during the cycle left a
**draft** pre-release behind in `shop-ce`, `shop-metapackage-ce`, and
`o3-shop`. Publish them as pre-releases so the release history is complete
(ideally publish each RC right after you cut it; if a backlog piled up,
batch it). Do this **after** the final is published — the filter below is
state-based, so the now-published final is skipped automatically:

```sh
for repo in shop-ce shop-metapackage-ce o3-shop; do
  gh release list --repo o3-shop/$repo --limit 100 --json tagName,isDraft \
    | jq -r '.[] | select(.isDraft) | .tagName' \
    | while read -r tag; do
        gh release edit "$tag" --repo o3-shop/$repo --draft=false --prerelease
      done
done
```

The state-based filter also catches tags that drift from the `v` prefix
convention (a stray `1.6.1-RC11` showed up in `shop-metapackage-ce`); a
name-pattern loop would silently miss those.

### 4. Merge back to `main` (final releases only)

`bin/release` auto-opened a `Merge v<x>.<y>.<z> release into main`
PR per repo. Review, then merge each one. **Use a merge commit (not
squash)** so the release tag stays reachable from `main`'s history.

The next release will refuse to run until these merge-back PRs are
merged — that's the safety belt that keeps `main` from drifting
behind the release line.

For RC / beta / alpha releases no merge-back PRs are opened. They
land with the eventual final cut.

### 5. Update the documentation site

The documentation site at
[docs.o3-shop.com](https://docs.o3-shop.com) is rendered by Read the
Docs from
[`o3-shop/o3-documentation`](https://github.com/o3-shop/o3-documentation).
The
[**What's Changed**](https://docs.o3-shop.com/en/latest/WhatsChanged.html)
page is auto-generated on every RTD build by
[`tools/fetch_releases.py`](https://github.com/o3-shop/o3-documentation/blob/main/tools/fetch_releases.py)
(wired via the `pre_build` job in
[`.readthedocs.yaml`](https://github.com/o3-shop/o3-documentation/blob/main/.readthedocs.yaml)).
The published GitHub releases you just cut will therefore reach RTD
automatically — but two committed values frame the page and need a
PR per release:

- **`source/conf.py`** — `release = 'X.Y.Z'` (the full version) drives
  the page title (`Changes from <anchor> to <release>`). For a **patch**
  release bump only `release`; leave `version = 'X.Y'` (the short line)
  alone — bump it only when the minor or major changes.
- **`tools/repos.txt`** — the `anchor: shop-ce@v<previous-tag>` line
  pins the start of the release window. Every release on or after
  that anchor's publish day is collected; releases whose tag exactly
  matches the anchor are excluded. RC suffixes are canonicalised, so
  `v1.6.1-RC1` … `v1.6.1` group under one heading.

#### Steps (final releases)

`o3-documentation` is **not** in `bin/release`'s graph — cut it by hand,
mirroring the shop version. Read the Docs publishes a **versioned doc per
git tag** (that is what produces `docs.o3-shop.com/en/vX.Y.Z/`), so the
docs repo needs its own `vX.Y.Z` tag **and** a GitHub release each cycle —
not just a PR. A PR alone only refreshes `/en/latest/`.

1. **Open a PR** in `o3-documentation` (branch off `main`):
   - Bump `release` in `source/conf.py` (and `version` only on a new
     minor/major line — see above).
   - Update the `anchor:` line in `tools/repos.txt` to the **previous**
     release's tag (e.g. cutting v1.6.2 → `anchor: shop-ce@v1.6.1`), so
     the page narrows to just this cycle.
   - Regenerate and commit `source/WhatsChanged.md` (run the fetcher —
     see **Preview locally** — then `git add source/WhatsChanged.md`).
     RTD regenerates it on build anyway, but committing makes the release
     diff reviewable and keeps the repo in sync. Sanity-check the new
     title and per-repo sections.
   - For a new minor/major line only: update version references in the
     docs body — e.g. the Composer constraint
     `composer create-project --no-dev o3-shop/o3-shop your_project_name ~1.6.0`
     in `source/User/Installation/NewInstallation.md`. The `~` range
     already resolves to the latest patch, so patch releases skip this.
2. **Merge** the PR into `main`.
3. **Tag and release** the merged `main` so RTD builds the versioned page:
   ```sh
   git tag vX.Y.Z <merge-commit> && git push origin vX.Y.Z
   gh release create vX.Y.Z --repo o3-shop/o3-documentation \
       --verify-tag --latest --title vX.Y.Z \
       --notes-start-tag v<previous> --generate-notes
   ```
   `/en/vX.Y.Z/` appears within a few minutes. If it doesn't, activate the
   new version under the RTD project's **Versions** tab (one-time per tag;
   RTD dashboard, not the repo).
4. **Delete any leftover `release/X.Y.Z` branch** the cycle may have left
   behind — leave only `main` and the `dev-*` branches.

> Easy to miss: the tag can exist without a GitHub **release** object
> (a half-finished cut). When that happens RTD may still build the tag,
> but the Releases page shows the wrong **Latest**, and the docs version
> looks unpublished. Create the release for the existing tag with
> `gh release create vX.Y.Z --verify-tag --latest …` (the tag is reused,
> not re-cut).

#### Preview locally

```sh
GH_TOKEN=$(gh auth token) python3 tools/fetch_releases.py
make html
```

`GH_TOKEN` is optional but recommended — it lifts the unauthenticated
GitHub rate limit. If GitHub is unreachable the script leaves the
committed copy of `source/WhatsChanged.md` untouched, so the build
still succeeds.

#### Pre-releases (RC / beta / alpha)

Hold off on bumping `conf.py` and the anchor until the **final**
release ships. The fetcher canonicalises RC tags to their final form,
so the page reads correctly while the cycle is in flight without any
RTD-side changes.

### 6. Bump the update-check version (manual — do this last)

The in-admin **update check** (`UpdateCheckService`) POSTs each install's
`shop_version` to the o3-shop update server at
`https://updates.o3-shop.com/check/v1`, which compares it against the
**catalogue's "actual" version** and answers whether a newer core exists.
That catalogue is **not** touched by `bin/release` or by publishing the
GitHub releases — it must be **bumped by hand on the update server**, and
only **after the whole release is published**. Skip it and existing
installs keep reporting themselves up to date.

- Set the catalogue's actual version to the new release using the
  **un-prefixed** form (e.g. `1.6.2`, no `v`) — the wire/catalogue format
  strips the `v` (see `UpdateCheckService::normalizeVersion` and the
  OpenAPI contract).
- Safety net: if `updates.o3-shop.com` is unreachable the shop falls back
  to GitHub's latest release of
  [`o3-shop/o3-shop`](https://github.com/o3-shop/o3-shop/releases/latest),
  so a published final release still drives the fallback — but the primary
  path stays stale until the catalogue is bumped. Don't rely on the
  fallback.

---

## Troubleshooting

**Pre-flight aborts the release.**

The CLI prints every gate that failed. Fix and re-run:

- *Dirty working tree* in some repo → commit or stash there.
- *Wrong release branch* → check out the expected branch.
- *Tests failing* in some repo → fix.
- *Unmerged previous merge-back PR* → merge it, then re-run.

**Composer can't find the version after publish.**

- Ensure the version in `composer.json` matches the Git tag exactly
  (including `v` prefix). `bin/release` does this automatically; the
  most common cause of a mismatch is hand-editing the constraint
  commit.
- For pre-releases, verify GitHub's pre-release flag is set on the
  release. Composer's `minimum-stability` rejects un-flagged
  pre-release tags.

**Packagist hasn't indexed a new tag.**

Symptom — `composer create-project` (or any install pulling the new
release) fails with:

```
Your requirements could not be resolved to an installable set of packages.

  Problem 1
    - Root composer.json requires o3-shop/<repo> v<X.Y.Z>, found
      o3-shop/<repo>[…, v<X.Y.Z-1>] but it does not match the constraint.
```

Even though `git ls-remote --tags https://github.com/o3-shop/<repo>`
shows `v<X.Y.Z>` and the GitHub release exists (Draft or Published —
Packagist tracks git pushes, not release state).

Cause — Packagist's GitHub→Packagist webhook is per-package and not
always reliable; one repo can lag for hours while the rest sync
immediately.

Fix — trigger a Packagist refresh for the lagging package:

1. **Web UI** (~10 s): visit
   `https://packagist.org/packages/o3-shop/<repo>` and click
   **Update** (requires Packagist login with maintainer rights).
2. **API**: with a Packagist API token configured,
   ```sh
   curl -XPOST 'https://packagist.org/api/update-package?username=USER&apiToken=TOKEN' \
        -H 'Content-Type: application/json' \
        -d '{"repository":{"url":"https://github.com/o3-shop/<repo>"}}'
   ```

Verify via `curl -s https://repo.packagist.org/p2/o3-shop/<repo>.json`
— the new tag should appear under `packages."o3-shop/<repo>"`.

If this happens repeatedly for the same repo, check
**Settings → Webhooks** on that GitHub repo for the
`https://packagist.org/api/github` entry and inspect the most recent
delivery's HTTP response.

**Wrong tag pushed.**

- Delete the tag: `git push --delete origin <tag>`.
- Delete the GitHub release (drafts are one click; published
  releases require a manual click).
- Fix the inputs and re-run `bin/release`.

---

## Manual fallback

Use this only when `bin/release` is unavailable (network down,
dependency broken, exploratory cut across an unusual tag pair). The
steps mirror what the CLI does.

> Reminder: `shop-metapackage-ce` **is** a step — it is the compilation.
> Cut it after `shop-ce`/`testing-library` (tier 1) and before `o3-shop`
> (the thin project, tier 3), tagged at the shop version.

### Per-repo prep — tier 0 then tier 1

For every repo with changes since the last release, in topological
order (leaves first; tier 0, then `shop-ce` and `testing-library`):

1. Check out the correct release branch.
2. Update any `o3-shop/*` constraints in `composer.json` to point at
   the versions you intend to cut for the deps that already shipped
   in this run.
3. Delete `.next-bump` if it is being consumed by this release.
4. Commit and push directly to the release branch.
5. Cut a tag at that commit. Push it.
6. Draft a GitHub release at the tag. Click **Generate release notes**
   to auto-populate the body.

### Cut `shop-metapackage-ce` — tier 2

The compilation. Tag it at the **shop version** (`--to`) so it stays in
lockstep with `o3-shop`.

1. Check out the `shop-metapackage-ce` release branch.
2. Edit `composer.json`: point every `o3-shop/*` pin (shop-ce, themes,
   bundled modules) at the just-cut tags. Leave the
   `replace: oxid-esales/oxideshop-metapackage-ce` clause in place.
3. Commit and push.
4. Tag at the shop version (e.g. `v1.6.2`). Push the tag.
5. Draft a GitHub release. Click **Generate release notes**.

### Update and tag `o3-shop` — tier 3

1. Check out the o3-shop release branch.
2. Edit `composer.json`: point the single `o3-shop/shop-metapackage-ce`
   constraint at the metapackage tag just cut. (o3-shop is a thin
   project — it has no other `o3-shop/*` runtime pins; everything else
   comes through the metapackage.)
3. Commit and push.
4. Tag with `--to` (the shop version, e.g. `v1.6.2`). Push the tag.
5. Draft a GitHub release. Either let GitHub auto-generate the body or
   paste an aggregated cross-repo changelog assembled from each
   per-repo draft's auto-generated body.

### Publish + merge back

Same as the standard workflow:

1. Click **Publish** on every draft. Confirm the pre-release flag.
2. For final releases, open `Merge v<x>.<y>.<z> release into main`
   PRs in every repo that changed and merge them with a merge commit.
