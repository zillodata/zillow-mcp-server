---
name: lookup-zillow-property
description: Fetch the full record for one U.S. home from a street address, a Zillow listing URL, or a zpid, including price, Zestimate, facts, photos, schools, tax and price history, and listing agent.
version: 1.1.0
---

# Look up a property

Use this skill to get detailed data on a single U.S. home through the ZilloData API. A full record often has several hundred fields. When you only need one part, such as photos or schools, use a sub-resource instead.

## Use it when

- the user mentions a specific home by address, pastes a zillow.com listing link, or gives a zpid;
- you need facts about one property: price, beds and baths, size, year built, history, schools, or agent.

For many homes in an area, use `search-zillow-listings`. For a valuation only, `get-zestimate` is smaller.

## You need

- A ZilloData API key in `ZILLODATA_KEY` (starts with `zdk_`). Sign up at https://zillodata.com/signup for 100 free credits.

## Pick an input

Choose based on what the user gave you. The zpid is the cheapest and most reliable.

### You have a zpid (1 credit)

```bash
curl "https://api.zillodata.com/v1/properties/29384412" \
  -H "Authorization: Bearer $ZILLODATA_KEY"
```

### You have a Zillow listing URL (1 credit per record)

```bash
curl -G "https://api.zillodata.com/v1/properties/by-url" \
  --data-urlencode "url=https://www.zillow.com/homedetails/1418-Kestrel-Run-Austin-TX-78704/29384412_zpid/" \
  -H "Authorization: Bearer $ZILLODATA_KEY"
```

The zpid is the number before `_zpid` in the URL. You can pull it out and use the zpid call instead.

### You have a street address (3 credits)

```bash
curl -G "https://api.zillodata.com/v1/properties/by-address" \
  --data-urlencode "address=220 Hartwell Ct, Raleigh, NC 27607" \
  -H "Authorization: Bearer $ZILLODATA_KEY"
```

Include street, city, state, and ZIP. Partial addresses and PO boxes often don't match.

`by-url` and `by-address` take an optional `status` of `FOR_SALE` (default), `RECENTLY_SOLD`, or `FOR_RENT`.

### Through MCP

At `https://api.zillodata.com/mcp`, call `get_home_by_zpid` with `{ "zpid": "29384412" }` or `get_home_by_address` with `{ "address": "220 Hartwell Ct, Raleigh, NC 27607" }`. Send the same bearer token.

## Trim the response

Add `fields` to return only the paths you need:

```bash
curl "https://api.zillodata.com/v1/properties/29384412?fields=zpid,price,zestimate,address.city,bedrooms,bathrooms,priceHistory[0]" \
  -H "Authorization: Bearer $ZILLODATA_KEY"
```

## What comes back

```json
{
  "data": {
    "zpid": 29384412,
    "address": { "streetAddress": "1418 Kestrel Run", "city": "Austin", "state": "TX", "zipcode": "78704" },
    "price": 649000,
    "zestimate": 612400,
    "rentZestimate": 3150,
    "bedrooms": 3,
    "bathrooms": 2,
    "livingArea": 1680,
    "yearBuilt": 1958,
    "homeType": "SINGLE_FAMILY",
    "homeStatus": "FOR_SALE",
    "latitude": 30.2449,
    "longitude": -97.7693
  },
  "request_id": "c41a9e2d55f04b17"
}
```

The example is shortened. Real records also include arrays such as `priceHistory`, `taxHistory`, `schools`, and `responsivePhotos`.

## Sub-resources

Each costs 1 credit and returns only that part of the record:

| Path | Returns |
|---|---|
| `/v1/properties/{zpid}/zestimate` | Zestimate, rent Zestimate, assessed value, last sale price |
| `/v1/properties/{zpid}/photos` | Photo list, with counts and 3D or video flags in `meta` |
| `/v1/properties/{zpid}/price-history` | Listing and sale events |
| `/v1/properties/{zpid}/tax-history` | Yearly tax and assessment |
| `/v1/properties/{zpid}/schools` | Nearby schools |
| `/v1/properties/{zpid}/agent` | Listing agent and broker contact |
| `/v1/properties/{zpid}/nearby` | Nearby homes |
| `/v1/properties/{zpid}/open-houses` | Open house schedule |
| `/v1/properties/{zpid}/facts` | Detailed property attributes |

## Errors

| Status | `error.code` | What to do |
|---|---|---|
| 400 | `missing_url`, `invalid_url`, `missing_address`, `invalid_address`, `invalid_zpid` | Fix the input. URLs must be zillow.com property links; zpids are digits only |
| 401 | `missing_api_key`, `invalid_api_key` | Ask the user for a valid ZilloData key |
| 402 | `out_of_credits` | Stop and show the user the link in `error.details.upgrade_url` (also in the message). It opens a page to pick a plan or credit pack and pay, no login |
| 404 | `property_not_found` | Nothing matched. Try a fuller address or a listing URL |
| 429 | `rate_limited` | Wait, then retry with backoff |
| 502 / 504 | `property_lookup_failed`, `lookup_timeout` | Retry once. For many homes, use `POST /v1/properties/batch` |

## Reference

- Properties API: https://zillodata.com/api/properties/
- Field projection: https://zillodata.com/field-projection/
- OpenAPI: https://zillodata.com/openapi.json
