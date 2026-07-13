# NPM Package Scraper — Python (apify-client) examples

Call the [NPM Package Scraper](https://apify.com/logiover/npm-package-intelligence-scraper) from Python with the official `apify-client`. These snippets run the hosted Actor — no scraper source code is included.

## Install

```bash
pip install apify-client
```

## Run and read results

```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_TOKEN")

run = client.actor("logiover/npm-package-intelligence-scraper").call(run_input={
    "searchTerms": ["scraper", "crawler", "puppeteer"],
    "maxResultsPerSearch": 50,
    "minMonthlyDownloads": 1000,
})

items = client.dataset(run["defaultDatasetId"]).list_items().items
print(f"{len(items)} npm packages scraped")

for p in items[:10]:
    print(f'{p["name"]}@{p["version"]}', p.get("weeklyDownloads"), p.get("license"))
```

## Exact packages with download history

```python
run = client.actor("logiover/npm-package-intelligence-scraper").call(run_input={
    "packageNames": ["react", "vue", "svelte"],
    "fetchDownloadsStats": True,
    "fetchDownloadsHistory": True,
    "downloadsHistoryRange": "last-year",
})
```

## Load into pandas and rank by popularity

```python
import pandas as pd

items = client.dataset(run["defaultDatasetId"]).list_items().items
df = pd.DataFrame(items)

top = df.sort_values("monthlyDownloads", ascending=False)[
    ["name", "version", "monthlyDownloads", "dependentsCount", "license"]
].head(20)
print(top)

df.to_csv("packages.csv", index=False)
```

➡️ Full docs: https://apify.com/logiover/npm-package-intelligence-scraper
