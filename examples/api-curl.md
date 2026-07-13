# NPM Package Scraper — REST API (curl) examples

Call the [NPM Package Scraper](https://apify.com/logiover/npm-package-intelligence-scraper) over the Apify REST API. Replace `YOUR_TOKEN` with your Apify API token (from **Settings → Integrations**).

## Run and get dataset items in one request

```bash
curl -X POST "https://api.apify.com/v2/acts/logiover~npm-package-intelligence-scraper/run-sync-get-dataset-items?token=YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "searchTerms": ["scraper", "crawler"],
    "maxResultsPerSearch": 50,
    "minMonthlyDownloads": 1000
  }'
```

## Direct package list as CSV

```bash
curl -X POST "https://api.apify.com/v2/acts/logiover~npm-package-intelligence-scraper/run-sync-get-dataset-items?token=YOUR_TOKEN&format=csv" \
  -H "Content-Type: application/json" \
  -d '{ "packageNames": ["react", "vue", "svelte"], "fetchDownloadsStats": true }' \
  -o packages.csv
```

## Start an async run

```bash
curl -X POST "https://api.apify.com/v2/acts/logiover~npm-package-intelligence-scraper/runs?token=YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{ "searchTerms": ["react hooks"], "maxResultsPerSearch": 100, "fetchDownloadsHistory": true, "downloadsHistoryRange": "last-month" }'
```

The response contains `data.id` (run ID) and `data.defaultDatasetId`.

## Poll run status

```bash
curl "https://api.apify.com/v2/actor-runs/RUN_ID?token=YOUR_TOKEN"
```

## Fetch dataset items later

```bash
curl "https://api.apify.com/v2/datasets/DATASET_ID/items?token=YOUR_TOKEN&format=json&clean=true"
```

➡️ Full docs: https://apify.com/logiover/npm-package-intelligence-scraper
