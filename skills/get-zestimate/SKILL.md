---
name: get-zestimate
description: Read the Zestimate and rent Zestimate for a U.S. home by zpid, along with its tax assessed value and last sale price, using the ZilloData API.
version: 1.1.0
---

# Get a Zestimate

The Zestimate is Zillow's automated estimate of a home's market value. The rent Zestimate estimates monthly rent. This skill returns both for one property, plus two public-record figures that help put them in context.

## Use it when

- someone asks what a home is worth, or what it might rent for;
- you're comparing a list price against an estimated value;
- you already know the zpid, or can get it from the `lookup-zillow-property` skill.

If you're going to fetch the full property record anyway, skip this skill. The full record already includes `zestimate` and `rentZestimate`.

## You need

- A ZilloData API key in `ZILLODATA_KEY`. Keys start with `zdk_`. A free account at https://zillodata.com/signup includes 100 credits.
- The property's zpid, a numeric ID such as `29384412`. With only an address, look the property up first.

## Call it

REST:

```bash
curl "https://api.zillodata.com/v1/properties/29384412/zestimate" \
  -H "Authorization: Bearer $ZILLODATA_KEY"
```

MCP (`https://api.zillodata.com/mcp`):

```json
{ "name": "get_home_value", "arguments": { "zpid": "29384412" } }
```

## What comes back

```json
{
  "data": {
    "zestimate": 612400,
    "rent_zestimate": 3150,
    "tax_assessed_value": 548900,
    "last_sold_price": 455000,
    "currency": "USD"
  },
  "request_id": "8f2c1e0b7a9d4c33"
}
```

| Field | Meaning |
|---|---|
| `zestimate` | Estimated market value |
| `rent_zestimate` | Estimated monthly rent |
| `tax_assessed_value` | Most recent assessed value for property tax |
| `last_sold_price` | Price at the most recent recorded sale |
| `currency` | Always `USD` |

Any value can be `null` when no figure is published for that home. Say so plainly rather than guessing.

## Cost

1 credit per call that completes, including a lookup that finds no property (404 `property_not_found`). Rejected requests, timeouts, and lookup errors are free.

## Errors

| Status | `error.code` | What to do |
|---|---|---|
| 400 | `invalid_zpid` | The zpid must contain digits only |
| 404 | `property_not_found` | No property matched; check the zpid |
| 402 | `out_of_credits` | Stop and show the user the link in `error.details.upgrade_url` (also in the message). It opens a page to pick a plan or credit pack and pay, no login |
| 429 | `rate_limited` | Wait, then retry with backoff |
| 502 / 504 | `property_lookup_failed` / `lookup_timeout` | Retry once after a short pause |

## Explaining the number

- A Zestimate is a model estimate, not an appraisal. Its accuracy varies by market and is usually better for homes currently listed for sale than for homes that aren't.
- Don't present it as a binding value for an offer, a loan, or a tax appeal. Suggest a licensed appraiser or local agent for those.
- When the list price and the Zestimate differ a lot, mention both and let the user decide what it means.

## Reference

- Properties API: https://zillodata.com/api/properties/
- Pricing: https://zillodata.com/pricing/
