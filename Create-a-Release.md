[<html><head></head><body><h1>o3-shop Release Process Guide</h1>
<h2>Overview</h2>
<p>This guide walks through creating a new release across the o3-shop organization repositories. Releases follow this dependency chain:</p>
<ol>
<li><strong>shop-ce</strong> (core shop code)</li>
<li><strong>shop-metapackage-ce</strong> (composer metapackage)</li>
<li><strong>o3-shop</strong> (main repository)</li>
</ol>
<hr>
<h2>Step 1: Update and Release shop-ce</h2>
<h3>1.1 Update Version Number</h3>
<ol>
<li>Navigate to <a href="https://github.com/o3-shop/shop-ce">o3-shop/shop-ce</a></li>
<li>Edit <code>source/Core/ShopVersion.php</code></li>
<li>Update the <code>getVersion()</code> function to return your new version (e.g., <code>1.3.4</code>)</li>
<li>Commit and push the change</li>
</ol>
<h3>1.2 Create GitHub Release</h3>
<ol>
<li>Go to the <strong>Releases</strong> section in the repo</li>
<li>Click <strong>Draft a new release</strong></li>
<li><strong>Choose a tag:</strong> Enter the version with <code>v</code> prefix (e.g., <code>v1.3.4</code>)</li>
<li><strong>Target:</strong> Ensure correct branch is selected</li>
<li>Click <strong>Generate release notes</strong> to auto-populate changelog</li>
<li><strong>For pre-releases only:</strong> Check the box <strong>Set as a pre-release</strong></li>
<li>Click <strong>Publish release</strong></li>
</ol>
<hr>
<h2>Step 2: Update and Release shop-metapackage-ce</h2>
<h3>2.1 Update Composer Dependencies</h3>
<ol>
<li>Navigate to <a href="https://github.com/o3-shop/shop-metapackage-ce">o3-shop/shop-metapackage-ce</a></li>
<li>Edit <code>composer.json</code></li>
<li>In the <code>require</code> section, update the <code>o3-shop/shop-ce</code> version:
<pre><code class="language-json">"require": {    "o3-shop/shop-ce": "v1.3.4"}
</code></pre><strong>Note:</strong> Always use <code>v</code> prefix for all versions</li>
<li>Commit and push the change</li>
</ol>
<h3>2.2 Create GitHub Release</h3>
<ol>
<li>Go to the <strong>Releases</strong> section</li>
<li>Click <strong>Draft a new release</strong></li>
<li><strong>Choose a tag:</strong> Use the same version as shop-ce (e.g., <code>v1.3.4</code>)</li>
<li>Click <strong>Generate release notes</strong></li>
<li><strong>For pre-releases only:</strong> Check <strong>Set as a pre-release</strong></li>
<li>Click <strong>Publish release</strong></li>
</ol>
<hr>
<h2>Step 3: Update and Release o3-shop (Main Repo)</h2>
<h3>3.1 Update Composer Dependencies</h3>
<ol>
<li>Navigate to <a href="https://github.com/o3-shop/o3-shop">o3-shop/o3-shop</a></li>
<li><strong>Switch to the <code>b-1.5</code> branch</strong></li>
<li>Edit <code>composer.json</code></li>
<li>In the <code>require</code> section, update the <code>o3-shop/shop-metapackage-ce</code> version:
<pre><code class="language-json">"require": {    "o3-shop/shop-metapackage-ce": "v1.3.4"}
</code></pre></li>
</ol>
<h3>3.2 Special Handling for Pre-releases</h3>
<p><strong>For RC or Beta versions only</strong>, add an additional constraint:</p>
<pre><code class="language-json">"require": {
    "o3-shop/shop-metapackage-ce": "v1.3.4",
    "o3-shop/shop-ce": "v1.3.4"
}
</code></pre>
<p>This ensures Composer resolves the pre-release version correctly.</p>
<ol start="5">
<li>Commit and push the change</li>
</ol>
<h3>3.3 Create GitHub Release</h3>
<ol>
<li>Go to the <strong>Releases</strong> section</li>
<li>Click <strong>Draft a new release</strong></li>
<li><strong>Choose a tag:</strong> Use the same version (e.g., <code>v1.3.4</code>)</li>
<li><strong>Target:</strong> Ensure <code>b-1.5</code> branch is selected</li>
<li>Click <strong>Generate release notes</strong></li>
<li><strong>For pre-releases only:</strong> Check <strong>Set as a pre-release</strong></li>
<li>Click <strong>Publish release</strong></li>
</ol>
<hr>
<h2>Version Numbering Guide</h2>

Version Type | Example | Pre-release Checkbox
-- | -- | --
Stable | v1.3.4 | ❌ Unchecked
Release Candidate | v1.3.4-rc1 | ✅ Checked
Beta | v1.3.4-beta1 | ✅ Checked
Alpha | v1.3.4-alpha1 | ✅ Checked


<hr>
<h2>Pre-release Checklist</h2>
<p>Before creating any release:</p>
<ul>
<li>[ ] All tests passing</li>
<li>[ ] Code reviewed and merged</li>
<li>[ ] CHANGELOG updated (if manually maintained)</li>
<li>[ ] Documentation updated (if needed)</li>
<li>[ ] Migration scripts tested (if applicable)</li>
</ul>
<hr>
<h2>Troubleshooting</h2>
<p><strong>Composer can't find the version:</strong></p>
<ul>
<li>Ensure version in <code>composer.json</code> matches the Git tag exactly (including <code>v</code> prefix)</li>
<li>For pre-releases, verify the pre-release flag is set on GitHub</li>
<li>Wait a few minutes for Packagist to update, or manually trigger a sync</li>
</ul>
<p><strong>Wrong branch released:</strong></p>
<ul>
<li>Delete the tag: <code>git tag -d v1.3.4 &amp;&amp; git push origin :refs/tags/v1.3.4</code></li>
<li>Delete the GitHub release</li>
<li>Recreate with correct branch</li>
</ul>
<hr>
<h2>Notes</h2>
<ul>
<li>Always use semantic versioning (MAJOR.MINOR.PATCH)</li>
<li><strong>Always use <code>v</code> prefix for all versions</strong> in both Git tags and composer.json (e.g., <code>v1.3.4</code>)</li>
<li>Pre-releases should always be marked as such in GitHub</li>
<li>The release process must follow the order: shop-ce → shop-metapackage-ce → o3-shop</li>
</ul></body></html># o3-shop Release Process Guide

## Overview
This guide walks through creating a new release across the o3-shop organization repositories. Releases follow this dependency chain:
1. **shop-ce** (core shop code)
2. **shop-metapackage-ce** (composer metapackage)
3. **o3-shop** (main repository)

---

## Step 1: Update and Release shop-ce

### 1.1 Update Version Number
1. Navigate to [[o3-shop/shop-ce](https://github.com/o3-shop/shop-ce)](https://github.com/o3-shop/shop-ce)
2. Edit `source/Core/ShopVersion.php`
3. Update the `getVersion()` function to return your new version (e.g., `1.3.4`)
4. Commit and push the change

### 1.2 Create GitHub Release
1. Go to the **Releases** section in the repo
2. Click **Draft a new release**
3. **Choose a tag:** Enter the version with `v` prefix (e.g., `v1.3.4`)
4. **Target:** Ensure correct branch is selected
5. Click **Generate release notes** to auto-populate changelog
6. **For pre-releases only:** Check the box **Set as a pre-release**
7. Click **Publish release**

---

## Step 2: Update and Release shop-metapackage-ce

### 2.1 Update Composer Dependencies
1. Navigate to [[o3-shop/shop-metapackage-ce](https://github.com/o3-shop/shop-metapackage-ce)](https://github.com/o3-shop/shop-metapackage-ce)
2. Edit `composer.json`
3. In the `require` section, update the `o3-shop/shop-ce` version:
   ```json
   "require": {
       "o3-shop/shop-ce": "v1.3.4"
   }
   ```
   **Note:** Always use `v` prefix for all versions
4. Commit and push the change

### 2.2 Create GitHub Release
1. Go to the **Releases** section
2. Click **Draft a new release**
3. **Choose a tag:** Use the same version as shop-ce (e.g., `v1.3.4`)
4. Click **Generate release notes**
5. **For pre-releases only:** Check **Set as a pre-release**
6. Click **Publish release**

---

## Step 3: Update and Release o3-shop (Main Repo)

### 3.1 Update Composer Dependencies
1. Navigate to [[o3-shop/o3-shop](https://github.com/o3-shop/o3-shop)](https://github.com/o3-shop/o3-shop)
2. **Switch to the `b-1.5` branch**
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
1. Go to the **Releases** section
2. Click **Draft a new release**
3. **Choose a tag:** Use the same version (e.g., `v1.3.4`)
4. **Target:** Ensure `b-1.5` branch is selected
5. Click **Generate release notes**
6. **For pre-releases only:** Check **Set as a pre-release**
7. Click **Publish release**

---

## Version Numbering Guide

| Version Type | Example | Pre-release Checkbox |
|--------------|---------|---------------------|
| Stable | `v1.3.4` | ❌ Unchecked |
| Release Candidate | `v1.3.4-rc1` | ✅ Checked |
| Beta | `v1.3.4-beta1` | ✅ Checked |
| Alpha | `v1.3.4-alpha1` | ✅ Checked |

---

## Pre-release Checklist

Before creating any release:
- [ ] All tests passing
- [ ] Code reviewed and merged
- [ ] CHANGELOG updated (if manually maintained)
- [ ] Documentation updated (if needed)
- [ ] Migration scripts tested (if applicable)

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

---

## Notes

- Always use semantic versioning (MAJOR.MINOR.PATCH)
- **Always use `v` prefix for all versions** in both Git tags and composer.json (e.g., `v1.3.4`)
- Pre-releases should always be marked as such in GitHub
- The release process must follow the order: shop-ce → shop-metapackage-ce → o3-shop](https://github.com/o3-shop/o3-shop/wiki/Create-a-Release)