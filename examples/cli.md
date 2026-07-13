# NPM Package Scraper — Apify CLI examples

Run the [NPM Package Scraper](https://apify.com/logiover/npm-package-intelligence-scraper) from your terminal with the Apify CLI. These snippets call the hosted Actor — there is no scraper source code here.

## Install & log in

```bash
npm install -g apify-cli
apify login   # paste your Apify API token
```

## Top scraping packages with full stats

```bash
apify call logiover/npm-package-intelligence-scraper --input '{
  "searchTerms": ["scraper", "crawler", "puppeteer"],
  "maxResultsPerSearch": 50,
  "fetchDownloadsStats": true,
  "minMonthlyDownloads": 1000
}'
```

## Direct package list with daily download history

```bash
apify call logiover/npm-package-intelligence-scraper --input '{
  "packageNames": ["react", "vue", "svelte", "solid-js", "preact", "lit"],
  "fetchDownloadsStats": true,
  "fetchDownloadsHistory": true,
  "downloadsHistoryRange": "last-year"
}'
```

## Every fresh package in a scope (OSS outreach)

```bash
apify call logiover/npm-package-intelligence-scraper --input '{
  "searchTerms": ["typescript"],
  "scope": "apify",
  "maxResultsPerSearch": 250,
  "includeDeprecated": false,
  "minVersionPublishDate": "2026-01-01"
}'
```

## Export the dataset

```bash
apify datasets get-items <DATASET_ID> --format csv  > packages.csv
apify datasets get-items <DATASET_ID> --format json > packages.json
```

➡️ Full docs: https://apify.com/logiover/npm-package-intelligence-scraper
