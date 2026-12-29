<p align="center">
  <a href="https://scrapfly.io/scrapers/domain-com-au"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/cover-orbweb-night.svg">
    <img src="./assets/cover-orbweb-day.svg" alt="Domain.com.au Scraper for Python. Property listings and search." width="100%">
  </picture></a>
</p>

# Domain.com.au Scraper for Python

Pass a filtered results URL to `scrape_search` to preserve the area and property filters. Use `scrape_properties` for the individual listing URLs.

[Extracted fields](#extracted-fields) · [Guide](https://scrapfly.io/blog/posts/how-to-scrape-domain-com-au-real-estate-property-data) · [Python SDK](https://github.com/scrapfly/python-scrapfly) · [Live tests](https://github.com/scrapfly/scrapfly-scrapers/blob/ci-status/status/domaincom-scraper.md)

## Choose a function

With Python 3.12 or later, run `python preview.py` to list the inputs without an API key. See [domaincom.py](domaincom.py) for types and default values.

| Function | Required inputs | Optional inputs |
|---|---|---|
| `scrape_properties` | `urls` | None |
| `scrape_search` | `url` | `max_scrape_pages` |

## Run a request

Install [Poetry](https://python-poetry.org/) and set `SCRAPFLY_KEY` in your shell using your [dashboard key](https://scrapfly.io/dashboard). Replace the uppercase values with your own inputs. The last argument is a JSON object.

```sh
poetry install --no-root
poetry run python run.py scrape_search '{"url": "URL", "max_scrape_pages": 1}'
```

The command prints JSON to standard output. Add `> result.json` to save it. A single call can fetch multiple pages and use [API credits](https://scrapfly.io/pricing). Only request data you have permission to access.

If the command reports a missing argument, check the required inputs above. To test the launcher without sending requests, run `python -m unittest -v test_preview`.

## Extracted fields

Each JSON Schema lists common fields. A page may omit some of them.

### `scrape_search`

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "id": {"type": ["integer", "null"]},
      "listingType": {"type": "string"},
      "listingModel": {
        "type": ["object", "null"],
        "properties": {
          "promoType": {"type": ["string", "null"]},
          "url": {"type": ["string", "null"]},
          "projectName": {"type": ["string", "null"]},
          "displayAddress": {"type": ["string", "null"]},
          "images": {"type": ["array", "null"], "items": {"type": ["string", "null"]}},
          "branding": {
            "type": ["object", "null"],
            "properties": {
              "agencyId": {"type": ["integer", "null"]},
              "agentNames": {"type": ["string", "null"]},
              "brandName": {"type": ["string", "null"]}
            }
          },
          "childListingIds": {"type": ["array", "null"], "items": {"type": ["integer", "null"]}},
          "address": {
            "type": ["object", "null"],
            "properties": {
              "street": {"type": ["string", "null"]},
              "suburb": {"type": ["string", "null"]},
              "state": {"type": ["string", "null"]},
              "postcode": {"type": ["string", "null"]},
              "lat": {"type": ["number", "null"]},
              "lng": {"type": ["number", "null"]}
            }
          }
        }
      }
    }
  }
}
```

<details>
<summary><code>scrape_properties</code> · listingId, listingUrl, unitNumber, street</summary>

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "listingId": {"type": ["integer", "null"]},
      "listingUrl": {"type": "string"},
      "unitNumber": {"type": ["string", "null"]},
      "street": {"type": ["string", "null"]},
      "suburb": {"type": ["object", "string", "null"]},
      "postcode": {"type": ["string", "null"]},
      "createdOn": {"type": ["string", "null"]},
      "propertyType": {"type": ["string", "null"]},
      "beds": {"type": ["integer", "null"]},
      "phone": {"type": ["string", "null"]},
      "agencyName": {"type": ["string", "null"]},
      "propertyDeveloperName": {"type": ["string", "null"]},
      "agencyProfileUrl": {"type": ["string", "null"]},
      "propertyDeveloperUrl": {"type": ["string", "null"]},
      "description": {"type": ["array", "null"], "items": {"type": ["string", "null"]}},
      "listingSummary": {
        "type": ["object", "null"],
        "properties": {
          "beds": {"type": ["integer", "null"]},
          "baths": {"type": ["integer", "null"]},
          "parking": {"type": ["integer", "null"]},
          "title": {"type": ["string", "null"]},
          "price": {"type": ["string", "null"]},
          "address": {"type": ["string", "null"]},
          "listingType": {"type": ["string", "null"]},
          "propertyType": {"type": ["string", "null"]},
          "status": {"type": ["string", "null"]},
          "mode": {"type": ["string", "null"]}
        }
      },
      "agents": {
        "type": ["array", "null"],
        "items": {
          "type": ["object", "null"],
          "properties": {
            "name": {"type": ["string", "null"]},
            "photo": {"type": ["string", "null"]},
            "phone": {"type": ["string", "null"]},
            "mobile": {"type": ["string", "null"]},
            "agentProfileUrl": {"type": ["string", "null"]}
          }
        }
      },
      "propertyId": {"type": "string"},
      "streetNumber": {"type": ["string", "null"]},
      "gallery": {"type": ["array", "object", "null"], "items": {"type": "string"}},
      "url": {"type": "string"}
    }
  }
}
```

</details>

## Source

The scraper lives in [the Python collection](https://github.com/scrapfly/scrapfly-scrapers/tree/main/domaincom-scraper). This repository adds a single-function launcher and offline tests. [UPSTREAM](UPSTREAM) records the source revision.

[Report a parser issue](https://github.com/scrapfly/scrapfly-scrapers/issues/new) · [License](LICENSE)
