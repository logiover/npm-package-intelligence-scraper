# NPM Package Scraper — Download Stats, Dependencies & Versions (No Token)

[![Apify Actor](https://img.shields.io/badge/Apify-Run%20Actor-00A67E?logo=apify&logoColor=white)](https://apify.com/logiover/npm-package-intelligence-scraper)
![No token](https://img.shields.io/badge/No%20token%20or%20login-required-2ea44f)
![Pay per result](https://img.shields.io/badge/Pricing-Pay%20per%20result-1C7ED6)
![Developer Data](https://img.shields.io/badge/Category-Developer%20Data-8B5CF6)
![Export](https://img.shields.io/badge/Export-JSON%20%7C%20CSV%20%7C%20Excel-F59E0B)

> ### ▶️ [**Run NPM Package Scraper on Apify →**](https://apify.com/logiover/npm-package-intelligence-scraper)
> This repository is **documentation only**. The scraper itself runs on the Apify platform — click the button above, hit **Try for free**, and start pulling npm package intelligence in minutes.

---

Discover and export **NPM packages** by keyword, name, maintainer or scope, and enrich each one with full registry metadata and **download statistics** — straight from the public npm registry and downloads data. For every package you get its **version, license, repository URL, maintainers, daily / weekly / monthly / yearly downloads, dependents count, full dependency list, deprecation status and complete version history** in clean structured JSON. **No token, no login, no proxy, no scraping tricks.**

This is the unofficial **npm registry API alternative** for devtool competitive intelligence, dependency-security / SBOM workflows, package-health dashboards and open-source maintainer outreach — turned into a no-code, paginated dataset you can schedule and export.

## 🧾 What you get

One row per package with **25+ fields**, including:

- **Identity** — `name`, `scope` (org), `version`, `description`, `keywords`, `license` (SPDX).
- **Project links** — `homepage`, `repositoryUrl`, `bugsUrl`, `npmUrl`.
- **Ownership** — `maintainers`, `maintainersCount`, `author`.
- **History & size** — `publishedAt`, `createdAt`, `lastModified`, `versionCount`, `unpackedSize`, `fileCount`.
- **Dependencies** — `dependencyCount`, `dependentsCount` (approximate reverse-deps).
- **Health** — `isDeprecated`.
- **Download stats** — `dailyDownloads`, `weeklyDownloads`, `monthlyDownloads`, `yearlyDownloads`.
- **Search context** — `searchScore` (relevance, search results only).
- Optional **per-day downloads history** series and optional raw **README** markdown.

## 💡 Use cases

- **Devtool competitive intelligence** — find every package matching a keyword and rank by weekly / monthly downloads.
- **Dependency security & SBOM** — feed package metadata and dependency data into a vulnerability or SBOM workflow.
- **OSS maintainer outreach** — pull popular packages' maintainers and repository URLs for sponsorship or partnership.
- **Trend monitoring** — track download deltas with the history series to surface fast-growing packages.
- **Package-health dashboards** — combine deprecation status, last-publish date and maintainer count to answer "is this package alive?".
- **Marketplace / registry seeding** — discover every MIT or Apache-2.0 package in a niche above a download floor.
- **VC & ecosystem research** — quantify the size and momentum of a JS/Node sub-ecosystem by keyword.

## 🚀 Quick start

### 1. Apify Console (no code)
Open the Actor, click **Try for free**, add one or more **Search Terms** (e.g. `scraper`, `react component library`) and/or exact **Package Names** (including scoped `@org/pkg`), keep **Fetch Details** and **Fetch Downloads Stats** on, and press **Start**. Then open the **Output** tab and export.
👉 [apify.com/logiover/npm-package-intelligence-scraper](https://apify.com/logiover/npm-package-intelligence-scraper)

### 2. Apify CLI
```bash
npm install -g apify-cli
apify login
apify call logiover/npm-package-intelligence-scraper \
  --input '{"searchTerms":["scraper","crawler"],"maxResultsPerSearch":50,"minMonthlyDownloads":1000}'
```

### 3. API (curl) — run and get dataset items in one call
```bash
curl -X POST "https://api.apify.com/v2/acts/logiover~npm-package-intelligence-scraper/run-sync-get-dataset-items?token=YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "packageNames": ["react", "vue", "svelte", "solid-js", "preact", "lit"],
    "fetchDownloadsStats": true
  }'
```

### 4. apify-client (JavaScript)
```js
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: 'YOUR_TOKEN' });

const run = await client.actor('logiover/npm-package-intelligence-scraper').call({
  searchTerms: ['scraper', 'crawler', 'puppeteer'],
  maxResultsPerSearch: 50,
  minMonthlyDownloads: 1000,
});

const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(`Scraped ${items.length} npm packages`);
```

### 5. apify-client (Python)
```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_TOKEN")

run = client.actor("logiover/npm-package-intelligence-scraper").call(run_input={
    "packageNames": ["react", "vue", "svelte"],
    "fetchDownloadsStats": True,
    "fetchDownloadsHistory": True,
    "downloadsHistoryRange": "last-year",
})

items = client.dataset(run["defaultDatasetId"]).list_items().items
print(f"{len(items)} packages scraped")
```

More detailed, copy-paste examples live in [`examples/`](./examples).

## ⌨️ Input

Give the Actor at least one `searchTerms` value **or** one `packageNames` value. Everything else is optional.

| Field | Type | Description |
|-------|------|-------------|
| `searchTerms` | array | npm registry search queries; each term auto-paginates. Leave empty if you supply package names. |
| `packageNames` | array | Direct package names to fetch, including scoped `@org/name`. Faster and more predictable than search. |
| `maintainer` | string | Search-only filter — restrict results to a maintainer/author username. |
| `scope` | string | Search-only filter — restrict to a scope (org), without the leading `@`. |
| `keywords` | array | Search-only `keywords:<tag>` filters to narrow noisy queries. |
| `maxResultsPerSearch` | integer | Hard cap per search term (default `25`, up to 10000). |
| `fetchPackageDetails` | boolean | Pull the full registry doc: maintainers, versions, deps, license, repository. Default `true`. |
| `fetchDownloadsStats` | boolean | Add last-day / week / month / year download counts. Default `true`. |
| `fetchDownloadsHistory` | boolean | Add a per-day downloads time series. Default `false`. |
| `downloadsHistoryRange` | string | Range for history — preset (`last-week`/`last-month`/`last-year`) or `YYYY-MM-DD:YYYY-MM-DD`. |
| `fetchReadme` | boolean | Include the raw README markdown per package (requires details). Default `false`. |
| `minMonthlyDownloads` | integer | Drop packages below this monthly-downloads floor (requires stats). Default `0`. |
| `includeDeprecated` | boolean | Set `false` to skip deprecated packages. Default `true`. |
| `minVersionPublishDate` | string | Keep only packages whose latest version was published on/after this ISO date. |
| `proxyConfiguration` | object | Optional. The registry and stats endpoints are public, so a proxy is not required. |

> **Search vs. direct names:** use `searchTerms` for discovery ("show me every package about X") and `packageNames` when you already know exactly which packages you want. You can combine both in one run — names are deduplicated across all search terms and direct lists.

## 📤 Output

One row per package. Trimmed sample record:

```json
{
  "name": "puppeteer",
  "scope": null,
  "version": "22.15.0",
  "description": "A high-level API to control headless Chrome over the DevTools Protocol",
  "keywords": ["puppeteer", "chrome", "headless", "automation"],
  "license": "Apache-2.0",
  "homepage": "https://pptr.dev",
  "repositoryUrl": "https://github.com/puppeteer/puppeteer",
  "npmUrl": "https://www.npmjs.com/package/puppeteer",
  "publishedAt": "2026-06-28T10:12:04.000Z",
  "maintainers": ["google-wombot", "jrandolf"],
  "maintainersCount": 2,
  "versionCount": 312,
  "dependencyCount": 3,
  "isDeprecated": false,
  "dailyDownloads": 412339,
  "weeklyDownloads": 2871004,
  "monthlyDownloads": 12483110,
  "yearlyDownloads": 138902441,
  "dependentsCount": 9421,
  "searchScore": 0.98
}
```

| Field | Description |
|-------|-------------|
| `name` / `scope` / `version` | Package name, scope (org) and latest version |
| `description` / `keywords` / `license` | Description, keyword tags, SPDX license |
| `homepage` / `repositoryUrl` / `bugsUrl` / `npmUrl` | Project links |
| `publishedAt` / `createdAt` / `lastModified` | Latest publish, first publish and last-modified timestamps |
| `maintainers` / `maintainersCount` / `author` | Ownership and author data |
| `versionCount` | Total number of published versions |
| `dependencyCount` / `dependentsCount` | Runtime dependency count and approximate reverse-dependency count |
| `isDeprecated` | Whether the latest version is deprecated |
| `unpackedSize` / `fileCount` | Unpacked tarball size (bytes) and file count |
| `dailyDownloads` / `weeklyDownloads` / `monthlyDownloads` / `yearlyDownloads` | Point download stats |
| `searchScore` | npm search relevance score (search results only) |

## 🔌 Integrations & automation

- **Schedule** the Actor on Apify to track npm download trends and package health daily or weekly.
- **Webhooks** fire on run completion to trigger dependency-monitoring alerts.
- Push results into **Google Sheets, Airtable, a database, S3 or BI tools** via the Apify API and integrations.
- Connect **Make, n8n, Zapier or Pipedream** to build automated devtool-intelligence pipelines.

## 📦 Export formats

Every run produces a dataset you can export to **CSV, JSON, JSONL, Excel (XLSX) or XML**, or pull through the Apify API, webhooks and integrations.

## ❓ FAQ

### Does this npm scraper need a token or login?
No. It reads only the public npm registry and downloads data, so there is no npm token, proxy or login required — only an Apify account.

### Is this an npm API alternative for download stats?
Yes. It wraps the public npm registry and downloads data into a no-code, paginated workflow, so you get a structured npm download-stats dataset without writing your own API client.

### How many packages can I scrape per run?
Thousands. Search terms auto-paginate up to `maxResultsPerSearch`, and packages are enriched concurrently, so a broad keyword pull or a large direct list finishes cleanly.

### Can I get the exact list of packages that depend on package X?
Not directly — npm no longer exposes a stable dependents API, so the actor returns an approximate `dependentsCount`. For full reverse-dependency enumeration, use GitHub code search.

### How do I find the most-downloaded packages for a keyword?
Add the keyword to `searchTerms` and set a `minMonthlyDownloads` floor; the scraper returns matching packages enriched with weekly and monthly download counts to rank by popularity.

### Can I scrape npm package versions and dependencies without login?
Yes. No token, no proxy and no login are required. The actor reads the public registry, so you can extract version count, dependencies and metadata for any public package.

### How is this different from `npm-registry-fetch` or `pacote`?
Those are Node libraries you call from your own code. This Actor adds cross-source merging, pagination guardrails, normalized output, optional download history, deprecation / staleness filtering, and Apify-native scheduling, webhooks and dataset views.

### Does it download tarballs?
No — metadata only. Tarball size and file count are reported so you can decide what to fetch downstream.

### How do I export npm package data to CSV or JSON?
Run a search or package list, then export the dataset to CSV, JSON, JSONL or Excel from the run page or the Apify API.

### Does it cover PyPI, RubyGems or Cargo?
No. It targets the public npm registry for JavaScript / Node.js packages only. Each other ecosystem would be a separate actor.

## 🔗 Related actors

Building a full developer- or market-intelligence dataset? Pair the npm scraper with the rest of the research & intel suite by logiover:

- 🐙 [GitHub Repository Scraper](https://apify.com/logiover/github-repository-scraper)
- 🛡️ [CVE Security Advisory Monitor](https://apify.com/logiover/cve-security-advisory-monitor)
- 🤗 [Hugging Face Hub Intelligence Scraper](https://apify.com/logiover/huggingface-hub-intelligence-scraper)
- 📄 [arXiv Paper Scraper](https://apify.com/logiover/arxiv-paper-scraper)

👉 Browse all **[logiover scrapers on Apify Store](https://apify.com/logiover)**.

---

📄 **Documentation only** — the Actor's source code is not in this repository. The scraper runs on the Apify platform.
▶️ **Run it:** https://apify.com/logiover/npm-package-intelligence-scraper

Released under the [MIT License](./LICENSE). © 2026 logiover. Uses the public npm registry; not affiliated with npm, Inc.
