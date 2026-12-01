---
name: search-zillow-listings
description: List U.S. homes for sale, for rent, or recently sold inside a map bounding box, with filters for price, bedrooms, bathrooms, size, home type, and days listed, using the ZilloData API.
version: 1.1.0
---

# Search listings

Use this skill to get a list of homes in an area that match the user's criteria, such as "3-bedroom houses for sale in south Austin under $650k" or "rentals near downtown Portland, Maine".

## Use it when

- the user describes an area and wants several matching homes;
- you need a set of listings to compare, count, or map.

For details on one specific home, use `lookup-zillow-property`.

## You need

- A ZilloData API key in `ZILLODATA_KEY` (starts with `zdk_`). Sign up at https://zillodata.com/signup for 100 free credits.
- A bounding box: `west,south,east,north` in decimal degrees, where west and east are longitudes and south and north are latitudes. A city name alone isn't accepted. If the user names a place, work out a box for it first, and keep it tight.

## Quick search (GET)

```bash
curl "https://api.zillodata.com/v1/listings?bbox=-97.80,30.22,-97.70,30.30&status=for_sale&beds_min=3&price_max=650000&max_items=25" \
  -H "Authorization: Bearer $ZILLODATA_KEY"
```

- `bbox` is required.
- `status` is `for_sale` (default), `for_rent`, or `sold`.
- Optional filters: `price_min`, `price_max`, `beds_min`, `beds_max`, `baths_min`, `baths_max`, `sqft_min`, `sqft_max`, `year_built_min`, `year_built_max`, `home_types` (comma-separated: `house`, `condo`, `townhouse`, `multi_family`, `manufactured`, `lot`, `apartment`), `days_on_zillow` (`1`, `7`, `14`, `30`, `90`, `6m`, `12m`, `24m`, `36m`), and `max_items` (default 50).
- This endpoint always answers directly. It never creates a job.

## Detailed search (POST)

Use `POST /v1/search` for more filters, larger result sets, or a Zillow search URL:

```bash
curl -X POST "https://api.zillodata.com/v1/search" \
  -H "Authorization: Bearer $ZILLODATA_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "filters": {
      "status": "for_rent",
      "bbox": { "west": -70.28, "south": 43.64, "east": -70.24, "north": 43.67 },
      "price": { "max": 2800 },
      "beds": { "min": 2 },
      "homeTypes": ["condo", "apartment"]
    },
    "maxItems": 30
  }'
```

Extra filters here include `lotSize`, `hasPool`, `hasGarage`, `hasAirConditioning`, `hasBasement`, and `isWaterfront`. `POST /v1/listings/for-sale`, `/for-rent`, and `/sold` take the same body and set the status for you.

When `maxItems` is over 50, `extractionMethod` is `PAGINATION_WITH_ZOOM_IN`, or `"async": true` is set, the call returns `202` with `{ "data": { "job_id": "...", "status": "running" } }`. Poll `GET /v1/jobs/{job_id}` until `status` is `succeeded`, then read `GET /v1/jobs/{job_id}/results`. You can also register a webhook to be told when the job finishes.

## Through MCP

At `https://api.zillodata.com/mcp`:

```json
{
  "name": "find_homes",
  "arguments": { "bbox": "-97.80,30.22,-97.70,30.30", "status": "for_sale", "beds_min": 3, "price_max": 650000 }
}
```

The MCP tool supports `bbox`, `status`, `beds_min`, and `price_max`, and returns up to 50 results.

## What comes back

```json
{
  "data": [
    {
      "zpid": 29384412,
      "addressStreet": "1418 Kestrel Run",
      "addressCity": "Austin",
      "addressState": "TX",
      "price": "$649,000",
      "unformattedPrice": 649000,
      "beds": 3,
      "baths": 2,
      "area": 1680,
      "latLong": { "latitude": 30.2449, "longitude": -97.7693 }
    }
  ],
  "meta": { "count": 1 },
  "request_id": "5d0b7c3e91aa4f28"
}
```

Search rows are a summary. For the full record of a row, call `GET /v1/properties/{zpid}`, or use `POST /v1/search/with-details` to get full records for every result in one job.

If nothing matches, `data` is empty and `meta.hint` suggests what to loosen.

## Output formats

Add `format=csv` or `format=ndjson` to get rows ready for a spreadsheet or a data pipeline.

## Cost

1 credit per result returned. A successful search with no results still uses 1 credit. Rejected requests, timeouts, and errors are free.

## Errors

| Status | `error.code` | What to do |
|---|---|---|
| 400 | `missing_input`, `invalid_bbox`, `invalid_filters` | Send a numeric bbox with west < east and south < north, and a valid status |
| 400 | `invalid_status` | Use `for_sale`, `for_rent`, or `sold` |
| 400 | `invalid_search_url` | Search URLs must come from zillow.com and include `searchQueryState` |
| 402 | `out_of_credits` | Stop and show the user the link in `error.details.upgrade_url` (also in the message). It opens a page to pick a plan or credit pack and pay, no login |
| 429 | `rate_limited` | Wait, then retry with backoff |

## Tips

- Start with a small box and a low `max_items`, then widen if you need more. Every row costs a credit.
- Tell the user how many results came back and what filters you used.
- For a sold-homes question, a longer `days_on_zillow` window such as `90` or `6m` usually finds more results than `7`.

## Reference

- Listings API: https://zillodata.com/api/listings/
- Search API: https://zillodata.com/api/search/
- Async jobs: https://zillodata.com/async-jobs/
