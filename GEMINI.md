# ZilloData

ZilloData gives you U.S. property data from Zillow listings through the `zillodata` MCP server (`https://api.zillodata.com/mcp`). The user signs in with OAuth the first time a tool runs. ZilloData is independent and not affiliated with Zillow Group, Inc.

## Tools

| Tool | Use it for | Credits |
|---|---|---|
| `get_home_by_address` | Full record from a street address | 3 |
| `get_home_by_zpid` | Full record from a zpid | 1 |
| `get_home_value` | Zestimate and rent Zestimate for a zpid | 1 |
| `find_homes` | For-sale, rental or sold listings in a `west,south,east,north` box | 1 per result |

## Rules

- Tell the user the credit cost before large searches.
- Prefer a zpid over an address when you have one (1 credit instead of 3).
- Name the field you used (for example `zestimate`) when you report a number.
- Don't present a Zestimate as an appraisal, and don't describe ZilloData as part of Zillow.

For REST API work in code, use the skills in this extension. Docs: https://zillodata.com/agents.md
