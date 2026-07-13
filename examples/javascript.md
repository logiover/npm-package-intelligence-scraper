# NPM Package Scraper — JavaScript (apify-client) examples

Call the [NPM Package Scraper](https://apify.com/logiover/npm-package-intelligence-scraper) from Node.js with the official `apify-client`. These snippets run the hosted Actor — no scraper source code is included.

## Install

```bash
npm install apify-client
```

## Run and read results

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

for (const p of items.slice(0, 10)) {
  console.log(`${p.name}@${p.version} · ${p.weeklyDownloads?.toLocaleString()} weekly · ${p.license}`);
}
```

## Rank a keyword's packages by weekly downloads

```js
const { items } = await client.dataset(run.defaultDatasetId).listItems();

const ranked = items
  .filter((p) => p.weeklyDownloads != null)
  .sort((a, b) => b.weeklyDownloads - a.weeklyDownloads)
  .slice(0, 20);

for (const p of ranked) console.log(p.weeklyDownloads, p.name);
```

## Exact package list with download history

```js
const run = await client.actor('logiover/npm-package-intelligence-scraper').call({
  packageNames: ['react', 'vue', 'svelte', 'solid-js', 'preact', 'lit'],
  fetchDownloadsStats: true,
  fetchDownloadsHistory: true,
  downloadsHistoryRange: 'last-year',
});
```

## Flag potentially unmaintained packages

```js
const { items } = await client.dataset(run.defaultDatasetId).listItems();

const stale = items.filter(
  (p) => p.isDeprecated || (p.publishedAt && new Date(p.publishedAt) < new Date('2024-01-01')),
);
console.log(`${stale.length} packages look deprecated or stale`);
```

➡️ Full docs: https://apify.com/logiover/npm-package-intelligence-scraper
