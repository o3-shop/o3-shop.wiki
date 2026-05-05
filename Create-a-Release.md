<html><head></head><body><h1>o3-shop Release Process Guide</h1>
<h2>Overview</h2>
<p>This guide walks through creating a new release across the o3-shop organization repositories. Releases follow this dependency chain:</p>
<ol>
<li><strong>shop-ce</strong> (core shop code)</li>
<li><strong>shop-metapackage-ce</strong> (composer metapackage)</li>
<li><strong>o3-shop</strong> (main repository)</li>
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
<h2>Notes</h2>
<ul>
<li>Always use semantic versioning (MAJOR.MINOR.PATCH)</li>
<li><strong>Always use <code>v</code> prefix for all versions</strong> in both Git tags and composer.json (e.g., <code>v1.3.4</code>)</li>
<li>Pre-releases should always be marked as such in GitHub</li>
<li>The release process must follow the order: shop-ce → shop-metapackage-ce → o3-shop</li>
</ul>
<hr>
<h2>Pre-release Checklist</h2>
<p>Before creating any release:</p>
<ul>
<li>[ ] All tests passing</li>
<li>[ ] Code reviewed and merged</li>
<li>[ ] Documentation updated (if needed)</li>
<li>[ ] Migration scripts tested (if applicable)</li>
<li>[ ] Currency exchange rates refreshed (see <strong>Pre-release Housekeeping</strong> below)</li>
</ul>
<hr>
<h2>Pre-release Housekeeping</h2>
<h3>Refresh Currency Exchange Rates</h3>
<p>The seeded currencies live in <strong>two repositories</strong>. Both must be updated together so fresh installs and demo installs show the same numbers. Stale rates make the project look dormant — refresh them at least once per release cycle.</p>

<h4>1. Get current rates</h4>
<p>Use the ECB euro reference rates (authoritative, daily): <a href="https://www.ecb.europa.eu/stats/policy_and_exchange_rates/euro_reference_exchange_rates/html/index.en.html">ecb.europa.eu</a>. Note: the ECB does not publish on weekends; use the latest weekday rate. Record GBP, CHF, USD (EUR is base = 1.00).</p>

<h4>2. Update <code>shop-ce</code></h4>
<p>One canonical seed line plus a chain of dependent test fixture sites:</p>
<ul>
<li><code>source/Setup/Sql/initial_data.sql</code> — the <code>aCurrencies</code> row (OXID <code>3c4f033dfb8fd4fe692715dda19ecd28</code>). The value is a PHP <code>serialize</code>d array string of entries shaped <code>NAME@ RATE@ DEC@ THOUSAND@ SYMBOL@ DECIMALS</code>. <strong>Critical:</strong> if a new rate string is a different byte length than the old one, you must also update the <code>s:NN</code> length prefix that immediately precedes that entry — <code>unserialize</code> silently fails on mismatched lengths. Sticking to the <code>X.XXXX</code> format (4 decimals, 6 chars) keeps the prefixes intact and turns the change into a value-only diff.</li>
<li><code>tests/Acceptance/Admin/FunctionalityInAdminTest.php</code> — Selenium asserts the literal seeded string in admin → Currencies. Update both assertions in <code>testCurrencyValues</code>.</li>
<li><code>tests/Unit/Core/ConfigTest.php</code>, <code>tests/Integration/Encoding/UtfTest.php</code> — Currency-object fixtures used by <code>getCurrencyArray()</code> assertions; must match the seed exactly.</li>
<li>Several model tests hardcode <strong>display values derived from the rates</strong> (e.g. <code>100 * old CHF rate = 143.26</code>; <code>10 + old CHF rate * 10 = "10 +14,33 CHF"</code>; clamp thresholds in <code>PaymentTest</code>; CHF basket sums in <code>DeliverysetListTest</code>). They cascade. Don't try to find them by hand — see step 4.</li>
</ul>

<h4>3. Update <code>shop-demodata-ce</code></h4>
<p><code>src/demodata.sql</code> — the <strong>same</strong> <code>aCurrencies</code> row with the <strong>same OXID</strong> and <strong>same value</strong> as in <code>initial_data.sql</code>. The demo install seed must mirror the fresh-install seed; otherwise the two install paths diverge.</p>

<h4>4. Surface every dependent test in one pass</h4>
<p>The default <code>tests/phpunit.xml</code> stops at the first failure. For seed-data refreshes that's painful — every fix uncovers the next failure and you pay a full setup cost per iteration. Use the <code>--all-failures</code> flag introduced for this workflow:</p>
<pre><code>./docker.sh test --all-failures
</code></pre>
<p>This generates a temp PHPUnit config with <code>stopOnError</code> / <code>stopOnFailure</code> flipped off, runs the entire suite, and reports every dependent assertion in one shot. Fix them as a batch, re-run, repeat until green.</p>

<h4>5. Verify</h4>
<ol>
<li><code>./docker.sh cs-fixer</code></li>
<li><code>./docker.sh test --all-failures</code> — must be all green before tagging.</li>
<li><code>./docker.sh rebuild</code> then admin → Master Settings → Core Settings → Settings tab → "Currencies" — confirm the textarea shows the new rates. Switch to a non-EUR currency on the storefront and confirm prices recompute.</li>
</ol>

<h4>6. Open two PRs</h4>
<p>One per repo (<code>shop-ce</code> and <code>shop-demodata-ce</code>), targeting each repo's release branch. They are independent — either can land first without breaking the other.</p>

<hr>
<h2>Step 1: Update and Release shop-ce</h2>
<h3>1.1 Update Version Number</h3>
<ol>
<li>Update <a href="https://github.com/o3-shop/shop-ce/blob/b-1.6.0/source/Core/ShopVersion.php">Shop version (don't forget to switch to correct branch)</a></li>
<li>Update the <code>getVersion()</code> function to return your new version (e.g., <code>1.3.4</code>)</li>
<li>Commit and push the change. Click on commit directly to branch xy</li>
</ol>
<h3>1.2 Create GitHub Release</h3>
<ol>
<li>Go to the <a href="https://github.com/o3-shop/shop-ce/releases">Releases</a> section in the repo</li>
<li>Click <strong>Draft a new release</strong></li>
<li><strong>Choose to create a new tag:</strong> Enter the version with <code>v</code> prefix (e.g., <code>v1.3.4</code>)</li>
<li><strong>Target:</strong> Ensure correct branch/latest branch is selected</li>
<li>Click <strong>Generate release notes</strong> to auto-populate changelog</li>
<li><strong>For pre-releases only:</strong> Check the box <strong>Set as a pre-release</strong></li>
<li>Click <strong>Publish release</strong></li>
</ol>
<h3>1.3 Merge the Release Back to <code>main</code></h3>
<p>After publishing the release, fold the released code back into <code>main</code> so the default branch tracks the latest release. Always do this via a pull request — never push or merge directly.</p>
<ol>
<li>On <a href="https://github.com/o3-shop/shop-ce">o3-shop/shop-ce</a>, open a new pull request:
<ul>
<li><strong>base:</strong> <code>main</code></li>
<li><strong>compare:</strong> the release branch you just tagged (e.g., <code>b-1.6.0</code>)</li>
</ul>
</li>
<li>Title it after the release, e.g. <code>Merge v1.3.4 release into main</code></li>
<li>Review the diff to confirm only the intended release changes are included</li>
<li>Merge the PR. Prefer a <strong>merge commit</strong> (not squash) so the release tag stays reachable from <code>main</code>'s history.</li>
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
<li><strong>Choose to create a tag:</strong> Use the same version as shop-ce (e.g., <code>v1.3.4</code>)</li>
<li>Click <strong>Generate release notes</strong></li>
<li><strong>For pre-releases only:</strong> Check <strong>Set as a pre-release</strong></li>
<li>Click <strong>Publish release</strong></li>
</ol>
<hr>
<h2>Step 3: Update and Release o3-shop (Main Repo)</h2>
<h3>3.1 Update Composer Dependencies</h3>
<ol>
<li>Navigate to <a href="https://github.com/o3-shop/o3-shop">o3-shop/o3-shop</a></li>
<li><strong>Switch to the <code>latest</code> branch</strong></li>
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
<li><strong>Choose to create a tag:</strong> Use the same version (e.g., <code>v1.3.4</code>)</li>
<li><strong>Target:</strong> Ensure correct branch/latest branch is selected</li>
<li>Click <strong>Generate release notes</strong></li>
<li><strong>For pre-releases only:</strong> Check <strong>Set as a pre-release</strong></li>
<li>Click <strong>Publish release</strong></li>
</ol>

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
</body></html>


