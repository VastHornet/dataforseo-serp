[Dataforseo Serp](https://apify.com/alizarin_refrigerator-owner/dataforseo-serp?fpr=data)

Track keyword rankings, analyze SERPs, and perform keyword research using the DataForSEO API. Get organic results, featured snippets, people also ask, and more for any keyword.

**BYOK (Bring Your Own Key)** -- you provide your own API credentials.

---

## Before You Start

This actor requires your own API credentials to fetch real data.

**Where to get your key:** Your DataForSEO API login (email)

You can test with **Demo Mode** first (free, no key needed) to see the output format before committing.

---

## Quick Start

### Test with Demo Mode (free, no API key needed)

```
{
  "demoMode": true,
  "domain": [
    "example.com"
  ]
}
```

### Run with real data

```
{
  "demoMode": false,
  "task": "serp_live",
  "domain": [
    "competitor1.com",
    "competitor2.com"
  ],
  "location": "United States",
  "languageCode": "en",
  "searchEngine": "google",
  "device": "desktop",
  "depth": 100,
  "dataForSeoLogin": "YOUR_API_KEY_HERE",
  "dataForSeoPassword": "YOUR_API_KEY_HERE"
}
```

---

## Input Parameters

| Parameter | Type | Default | Required | Description |
| --- | --- | --- | --- | --- |
| `task` | string | `"serp_live"` | No | The task to perform |
| `keyword` | string | - | No | The keyword to search for (for SERP tasks) |
| `keywords` | array | - | No | Multiple keywords for batch operations |
| `domain` | string | - | No | Target domain for ranked keywords or competitor analysis |
| `location` | string | `"United States"` | No | Location for search results (e.g., 'United States', 'New York,New York,United States') |
| `locationCode` | integer | - | No | DataForSEO location code (alternative to location name) |
| `languageCode` | string | `"en"` | No | Language code (e.g., 'en', 'es', 'fr') |
| `searchEngine` | string | `"google"` | No | Search engine to use |
| `device` | string | `"desktop"` | No | Device type for search |
| `depth` | integer | `100` | No | Number of results to fetch (10-700) |
| `taskId` | string | - | No | Task ID for retrieving async results |
| `dataForSeoLogin` | string | - | Yes* | Your DataForSEO API login (email) |
| `dataForSeoPassword` | string | - | Yes* | Your DataForSEO API password |
| `webhookUrl` | string | - | No | URL to receive results when the run completes (for Zapier, Make, n8n integrations) |
| `demoMode` | boolean | `true` | No | Run in demo mode with sample data (no API calls) |

*Required when Demo Mode is off.

---

## Pricing

This actor uses **pay-per-event** billing:

| Event | Description | Price |
| --- | --- | --- |
| SERP Query | Each SERP or keyword research query processed | $0.02 |

**Demo mode is free** -- no charges for sample data.

---

## Troubleshooting

### "API key is required"

You have Demo Mode turned **off** but didn't provide an API key. Either:

- Turn Demo Mode **on** to test with sample data
- Add your API key in the input

### "API error 403" or "Unauthorized"

Your API key is invalid, expired, or doesn't have access to this specific API endpoint. Double-check your key and account permissions.

### "API error 429" or "Rate limit"

Too many requests. Wait a minute and try again, or reduce the number of items per run.

### No results or empty dataset

Check the run log for error messages. Common causes:

- Invalid input format (check the examples above)
- API key without proper permissions
- The target data doesn't exist or is too small to track

### How do I test without an API key?

Enable **Demo Mode** in the input. This returns realistic sample data so you can verify the output format works for your workflow.

---

**Built by John Rippy | [Actor Arsenal](https://actorarsenal.com)**