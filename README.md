<p align="center">
  <a href="https://scrapfly.io/scrapers/zillow"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/cover-orbweb-night.svg">
    <img src="./assets/cover-orbweb-day.svg" alt="Zillow Scraper for Python. Home listings and property details." width="100%">
  </picture></a>
</p>

# Zillow Scraper for Python

Start with a Zillow search URL for your area. To check the same homes again, pass their URLs directly to `scrape_properties`.

[Extracted fields](#extracted-fields) · [Guide](https://scrapfly.io/blog/posts/how-to-scrape-zillow) · [Python SDK](https://github.com/scrapfly/python-scrapfly) · [Live tests](https://github.com/scrapfly/scrapfly-scrapers/blob/ci-status/status/zillow-scraper.md)

## Choose a function

With Python 3.12 or later, run `python preview.py` to list the inputs without an API key. See [zillow.py](zillow.py) for types and default values.

| Function | Required inputs | Optional inputs |
|---|---|---|
| `scrape_properties` | `urls` | None |
| `scrape_search` | `url` | `max_scrape_pages` |

## Run a request

Install [Poetry](https://python-poetry.org/) and set `SCRAPFLY_KEY` in your shell using your [dashboard key](https://scrapfly.io/dashboard). Replace the uppercase values with your own inputs. The last argument is a JSON object.

```sh
poetry install --no-root
poetry run python run.py scrape_properties '{"urls": ["URLS"]}'
```

The command prints JSON to standard output. Add `> result.json` to save it. A single call can fetch multiple pages and use [API credits](https://scrapfly.io/pricing). Only request data you have permission to access.

If the command reports a missing argument, check the required inputs above. To test the launcher without sending requests, run `python -m unittest -v test_preview`.

## Extracted fields

Each JSON Schema lists common fields. A page may omit some of them.

### `scrape_properties`

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "hdpUrl": {"type": "string"},
      "zpid": {"type": "integer"},
      "city": {"type": "string"},
      "country": {"type": "string"},
      "state": {"type": "string"},
      "homeStatus": {"type": "string"},
      "price": {"type": "integer"},
      "yearBuilt": {"type": "integer"},
      "pageViewCount": {"type": "integer"},
      "favoriteCount": {"type": "integer"},
      "daysOnZillow": {"type": "integer"}
    }
  }
}
```

<details>
<summary><code>scrape_search</code> · detailUrl, timeOnZillow, beds, baths</summary>

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "detailUrl": {"type": "string"},
      "timeOnZillow": {"type": "integer"},
      "beds": {"type": ["integer", "null"]},
      "baths": {"type": ["number", "null"]},
      "area": {"type": ["integer", "null"]},
      "zpid": {"type": ["integer", "string"]},
      "price": {"type": "string"}
    }
  }
}
```

</details>

## Source

The scraper lives in [the Python collection](https://github.com/scrapfly/scrapfly-scrapers/tree/main/zillow-scraper). This repository adds a single-function launcher and offline tests. [UPSTREAM](UPSTREAM) records the source revision.

[Report a parser issue](https://github.com/scrapfly/scrapfly-scrapers/issues/new) · [License](LICENSE)
