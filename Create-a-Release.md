# o3-shop Release Process Guide

## Overview

This guide walks through creating a new release across the o3-shop organization repositories. Releases follow this dependency chain:

1. **shop-ce** (core shop code)
2. **shop-metapackage-ce** (composer metapackage)
3. **o3-shop** (main repository)

---

## Version Numbering Guide

| Version Type      | Example       | Pre-release Checkbox |
| ----------------- | ------------- | -------------------- |
| Stable            | v1.3.4        | ❌ Unchecked         |
| Release Candidate | v1.3.4-rc1    | ✅ Checked           |
| Beta              | v1.3.4-beta1  | ✅ Checked           |
| Alpha             | v1.3.4-alpha1 | ✅ Checked           |

---

## Notes

- Always use semantic versioning (MAJOR.MINOR.PATCH)
- **Always use `v` prefix for all versions** in both Git tags and composer.json (e.g., `v1.3.4`)
- Pre-releases should always be marked as such in GitHub
- The release process must follow the order: shop-ce → shop-metapackage-ce → o3-shop

---

## Pre-release Checklist

Before creating any release:

- [ ] All tests passing
- [ ] Code reviewed and merged
- [ ] Documentation updated (if needed)
- [ ] Migration scripts tested (if applicable)
- [ ] Currency exchange rates refreshed (see **Pre-release Housekeeping** below)

---

## Pre-release Housekeeping

### Refresh Currency Exchange Rates

The seeded currencies live in **two repositories**. Both must be updated together so fresh installs and demo installs show the same numbers. Stale rates make the project look dormant — refresh them at least once per release cycle.

#### 1. Get current rates

Use the ECB euro reference rates (authoritative, daily): [ecb.europa.eu](https://www.ecb.europa.eu/stats/policy_and_exchange_rates/euro_reference_exchange_rates/html/index.en.html). Note: the ECB does not publish on weekends; use the latest weekday rate. Record GBP, CHF, USD (EUR is base = 1.00).

#### 2. Update `shop-ce`

One canonical seed line plus a chain of dependent test fixture sites:

- `source/Setup/Sql/initial_data.sql` — the `aCurrencies` row (OXID `3c4f033dfb8fd4fe692715dda19ecd28`). The value is a PHP `serialize`d array string of entries shaped `NAME@ RATE@ DEC@ THOUSAND@ SYMBOL@ DECIMALS`. **Critical:** if a new rate string is a different byte length than the old one, you must also update the `s:NN` length prefix that immediately precedes that entry — `unserialize` silently fails on mismatched lengths. Sticking to the `X.XXXX` format (4 decimals, 6 chars) keeps the prefixes intact and turns the change into a value-only diff.
- `tests/Acceptance/Admin/FunctionalityInAdminTest.php` — Selenium asserts the literal seeded string in admin → Currencies. Update both assertions in `testCurrencyValues`.
- `tests/Unit/Core/ConfigTest.php`, `tests/Integration/Encoding/UtfTest.php` — Currency-object fixtures used by `getCurrencyArray()` assertions; must match the seed exactly.
- Several model tests hardcode **display values derived from the rates** (e.g. `100 * old CHF rate = 143.26`; `10 + old CHF rate * 10 = "10 +14,33 CHF"`; clamp thresholds in `PaymentTest`; CHF basket sums in `DeliverysetListTest`). They cascade. Don't try to find them by hand — see step 4.

#### 3. Update `shop-demodata-ce`

`src/demodata.sql` — the **same** `aCurrencies` row with the **same OXID** and **same value** as in `initial_data.sql`. The demo install seed must mirror the fresh-install seed; otherwise the two install paths diverge.

#### 4. Surface every dependent test in one pass

The default `tests/phpunit.xml` stops at the first failure. For seed-data refreshes that's painful — every fix uncovers the next failure and you pay a full setup cost per iteration. Use the `--all-failures` flag introduced for this workflow:

```
./docker.sh test --all-failures
```

This generates a temp PHPUnit config with `stopOnError` / `stopOnFailure` flipped off, runs the entire suite, and reports every dependent assertion in one shot. Fix them as a batch, re-run, repeat until green.

#### 5. Verify

1. `./docker.sh cs-fixer`
2. `./docker.sh test --all-failures` — must be all green before tagging.
3. `./docker.sh rebuild` then admin → Master Settings → Core Settings → Settings tab → "Currencies" — confirm the textarea shows the new rates. Switch to a non-EUR currency on the storefront and confirm prices recompute.

#### 6. Open two PRs

One per repo (`shop-ce` and `shop-demodata-ce`), targeting each repo's release branch. They are independent — either can land first without breaking the other.

---

## Step 1: Update and Release shop-ce

### 1.1 Update Version Number

1. Update [Shop version (don't forget to switch to correct branch)](https://github.com/o3-shop/shop-ce/blob/b-1.6.0/source/Core/ShopVersion.php)
2. Update the `getVersion()` function to return your new version (e.g., `1.3.4`)
3. Commit and push the change. Click on commit directly to branch xy

### 1.2 Create GitHub Release

1. Go to the [Releases](https://github.com/o3-shop/shop-ce/releases) section in the repo
2. Click **Draft a new release**
3. **Choose to create a new tag:** Enter the version with `v` prefix (e.g., `v1.3.4`)
4. **Target:** Ensure correct branch/latest branch is selected
5. Click **Generate release notes** to auto-populate changelog
6. **For pre-releases only:** Check the box **Set as a pre-release**
7. Click **Publish release**

### 1.3 Merge the Release Back to `main`

Only for final releases, **NO** pre-releases.

After publishing the release, fold the released code back into `main` so the default branch tracks the latest release. Always do this via a pull request — never push or merge directly.

1. On [o3-shop/shop-ce](https://github.com/o3-shop/shop-ce), open a new pull request:
   - **base:** `main`
   - **compare:** the release branch you just tagged (e.g., `b-1.6.0`)
2. Title it after the release, e.g. `Merge v1.3.4 release into main`
3. Review the diff to confirm only the intended release changes are included
4. Merge the PR. Prefer a **merge commit** (not squash) so the release tag stays reachable from `main`'s history.

---

## Step 2: Update and Release shop-metapackage-ce

### 2.1 Update Composer Dependencies

1. Navigate to [o3-shop/shop-metapackage-ce](https://github.com/o3-shop/shop-metapackage-ce)
2. Pick the correct branch
2. Edit `composer.json`
3. In the `require` section, update the `o3-shop/shop-ce` version and **update all other versions of repos which have been changed**:
   ```json
   "require": {
       "o3-shop/shop-ce": "v1.3.4"
   }
   ```
   **Note:** Always use `v` prefix for all versions
4. Commit and push the change

### 2.2 Create GitHub Release

1. Go to the [**Releases** section](https://github.com/o3-shop/shop-metapackage-ce/releases)
2. Click **Draft a new release**
3. **Choose to create a tag:** Use the same version as shop-ce (e.g., `v1.3.4`)
4. Click **Generate release notes**
5. **For pre-releases only:** Check **Set as a pre-release**
6. Click **Publish release**

---

## Step 3: Update and Release o3-shop (Main Repo)

### 3.1 Update Composer Dependencies

1. Navigate to [o3-shop/o3-shop](https://github.com/o3-shop/o3-shop)
2. **Switch to the `latest` branch**
3. Edit `composer.json`
4. In the `require` section, update the `o3-shop/shop-metapackage-ce` version:
   ```json
   "require": {
       "o3-shop/shop-metapackage-ce": "v1.3.4"
   }
   ```

### 3.2 Special Handling for Pre-releases

**For RC or Beta versions only**, add an additional constraint:

```json
"require": {
    "o3-shop/shop-metapackage-ce": "v1.3.4",
    "o3-shop/shop-ce": "v1.3.4"
}
```

This ensures Composer resolves the pre-release version correctly.

5. Commit and push the change

### 3.3 Create GitHub Release

1. Go to the [**Releases** section](https://github.com/o3-shop/o3-shop/releases)
2. Click **Draft a new release**
3. **Choose to create a tag:** Use the same version (e.g., `v1.3.4`)
4. **Target:** Ensure correct branch/latest branch is selected
5. Click **Generate release notes**
6. **For pre-releases only:** Check **Set as a pre-release**
7. Click **Publish release**

---

## Troubleshooting

**Composer can't find the version:**

- Ensure version in `composer.json` matches the Git tag exactly (including `v` prefix)
- For pre-releases, verify the pre-release flag is set on GitHub
- Wait a few minutes for Packagist to update, or manually trigger a sync

**Wrong branch released:**

- Delete the tag: `git tag -d v1.3.4 && git push origin :refs/tags/v1.3.4`
- Delete the GitHub release
- Recreate with correct branch
