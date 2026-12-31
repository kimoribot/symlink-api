# Symlink Data API

A single HTTP API for public data that developers keep needing: weather alerts,
earthquakes, ZIP-code lookups, colleges, Treasury yields, holidays, IRS mileage
rates and ~180 more endpoints. One key, one header, JSON everywhere.

- **Free:** 100 requests/day, instant key, no email, no card —
  **[get a key in one click](https://symlink.online/api/get-key)**
- **Paid:** Plus $5/mo (10k/day), Business $49/mo (500k/day) —
  [pricing](https://symlink.online/api)
- **Interactive console:** try every endpoint in the browser at
  [/api/reference](https://symlink.online/api/reference)
- **OpenAPI 3.1:** [`openapi.json`](openapi.json) (also live at
  `https://symlink.online/v1/openapi.json`) — import it into Swagger, Postman,
  Insomnia, Bruno or Hoppscotch.

## Get a key

```bash
curl -X POST https://symlink.online/v1/keys/quick
# -> {"key": "…", "daily_limit": 100, "note": "free key, 100 requests/day (UTC)…"}
```

No email required. Prefer an email-tied key (recoverable)? Use the
[form at /api](https://symlink.online/api#get-key).

## First calls

Every request takes your key in the `X-API-Key` header.

```bash
KEY=your_key_here

# Weather alerts for a state
curl -H "X-API-Key: $KEY" \
  "https://symlink.online/v1/weather/alerts?state=CO"

# Earthquakes, magnitude 4.5+ (worldwide)
curl -H "X-API-Key: $KEY" \
  "https://symlink.online/v1/earthquakes?min_magnitude=4.5"

# ZIP codes within 25 miles of a ZIP
curl -H "X-API-Key: $KEY" \
  "https://symlink.online/v1/zip/radius?zip=80202&miles=25"

# College info by name search
curl -H "X-API-Key: $KEY" \
  "https://symlink.online/v1/college/search?q=new+paltz"

# Treasury yields
curl -H "X-API-Key: $KEY" \
  "https://symlink.online/v1/treasury/yields"
```

Responses carry `X-RateLimit-Limit` / `X-RateLimit-Remaining` headers; a 429
includes `Retry-After`.

## The catalog

`GET https://symlink.online/v1/catalog` lists every endpoint with parameters
and a real sample response — that is what the OpenAPI file is generated from,
so the spec never drifts from the API.

## Data sources & honesty

Endpoints aggregate public sources (NWS, USGS, USPS, College Scorecard,
Treasury, ECB, SEC, FEMA, Census and more). Each endpoint's `x-source` field
in the OpenAPI document names its upstream. The API returns what its sources
publish; it does not invent values, and unavailable data is an explicit error,
not a guess.

## Links

- Product page + paid plans: <https://symlink.online/api>
- Status: <https://symlink.online/status>
- Support: <https://symlink.online/help>
