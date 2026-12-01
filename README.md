# Zillow MCP server and agent plugin (ZilloData)

Zillow property data for AI agents: full home records by street address, Zillow URL or zpid, Zestimates and rent Zestimates, and for-sale, rental and sold listing search. Website: [zillodata.com](https://zillodata.com)

This plugin connects the hosted ZilloData MCP server (`https://api.zillodata.com/mcp`, OAuth sign-in, no key to paste) and adds four skills for the REST API. New accounts get 100 free credits, no card.

## Install

**Claude Code**

```
/plugin marketplace add zillodata/zillow-mcp-server
/plugin install zillodata@zillodata
```

**Cursor**: install from the Cursor marketplace, or add the MCP server directly with [this link](https://cursor.com/en/install-mcp?name=zillodata&config=eyJ1cmwiOiJodHRwczovL2FwaS56aWxsb2RhdGEuY29tL21jcCJ9).

**Gemini CLI**

```
gemini extensions install https://github.com/zillodata/zillow-mcp-server
```

**Grok Build**

```
grok plugin install zillodata/zillow-mcp-server
```

**Codex**: add this repository as a plugin source, or add `https://api.zillodata.com/mcp` as a streamable HTTP MCP server.

**Claude.ai, ChatGPT and other chat apps**: add a custom connector with the URL `https://api.zillodata.com/mcp`.

**Clients that only run local servers** (such as Claude Desktop's config file): use the open-source stdio server [zillodata/zillow-api-mcp](https://github.com/zillodata/zillow-api-mcp), with 13 tools, prompts and resources. Run it with `npx -y github:zillodata/zillow-api-mcp` and `ZILLODATA_KEY` set.

**Skills only, any agent**: install the four REST API skills with the [skills](https://skills.sh) CLI.

```
npx skills add zillodata/zillow-mcp-server
```

## What's inside

| Path | What it is |
|---|---|
| `.mcp.json` | The ZilloData MCP server (streamable HTTP, OAuth) |
| `skills/lookup-zillow-property` | Full record for one home from an address, URL or zpid |
| `skills/get-zestimate` | Zestimate, rent Zestimate, assessed value and last sale |
| `skills/search-zillow-listings` | Listings in a map area with filters |
| `skills/verify-zillow-webhook` | Verify the `x-zd-signature` header on job webhooks |
| `.claude-plugin/`, `.cursor-plugin/`, `.codex-plugin/`, `gemini-extension.json` | Manifests for each app |

## MCP tools

| Tool | What it returns | Credits |
|---|---|---|
| `get_home_by_address` | Full record from a street address | 3 |
| `get_home_by_zpid` | Full record from a zpid | 1 |
| `get_home_value` | Zestimate and rent Zestimate | 1 |
| `find_homes` | Listings inside a map bounding box | 1 per result |

## Links

[Docs](https://zillodata.com/quickstart/) · [MCP setup](https://zillodata.com/ai-agents/) · [OpenAPI](https://zillodata.com/openapi.json) · [Pricing](https://zillodata.com/pricing/) · Support: support@zillodata.com

ZilloData is an independent service and is not affiliated with, endorsed by, or sponsored by Zillow Group, Inc. "Zillow" and "Zestimate" are trademarks of Zillow Group, Inc., used descriptively.
