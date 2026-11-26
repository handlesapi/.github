![Handles API: REST and MCP API for public social media data](https://raw.githubusercontent.com/handlesapi/.github/main/assets/readme-github.png)

# Handles API

Handles API is a REST and MCP API that returns public data from X (Twitter), Instagram, TikTok, YouTube, Telegram, Bluesky, Twitch, Kick and LinkedIn companies in one consistent JSON shape. One key, one response envelope, one error format, 113 endpoints, and a remote MCP server for AI assistants.

REST base URL: `https://api.handlesapi.com/v1` &nbsp;|&nbsp; MCP server: `https://api.handlesapi.com/mcp`

## Quickstart

Get a key at [handlesapi.com/signup](https://handlesapi.com/signup). The Free plan gives you 100 credits to try every endpoint, once, with no card.

```bash
curl https://api.handlesapi.com/v1/accounts/youtube/mrbeast \
  -H "Authorization: Bearer $HANDLES_API_KEY"
```

## Repositories

| Repository | What it is |
| --- | --- |
| [openapi](https://github.com/handlesapi/openapi) | The OpenAPI 3.1 specification for all 113 endpoints, with endpoint tables and import notes. |
| [handlesapi-js](https://github.com/handlesapi/handlesapi-js) | Typed, dependency-free TypeScript client with retries, credit headers and pagination. `npm install handlesapi` |
| [handlesapi-python](https://github.com/handlesapi/handlesapi-python) | Typed Python client with sync and async variants on httpx. `pip install handlesapi` |
| [mcp](https://github.com/handlesapi/mcp) | Setup for Claude, Cursor, VS Code and Claude Code, and the tool list of the MCP server. |
| [examples](https://github.com/handlesapi/examples) | Nine runnable examples in curl, Node.js and Python. |
| [awesome-social-media-apis](https://github.com/handlesapi/awesome-social-media-apis) | A neutral, curated list of social media APIs, SDKs and tools. |

## Pricing and credits

Catalog, insight, identity and lead reads cost 1 credit; live reads cost 2. Paid plans start at $29 a month for 15,000 credits. See [pricing](https://handlesapi.com/pricing) and [credits and limits](https://handlesapi.com/docs/credits-and-limits).

## Links

- Website: [handlesapi.com](https://handlesapi.com)
- Documentation: [handlesapi.com/docs](https://handlesapi.com/docs)
- API reference: [handlesapi.com/docs/reference](https://handlesapi.com/docs/reference)
- MCP docs: [handlesapi.com/docs/mcp](https://handlesapi.com/docs/mcp)
- Support: support@handlesapi.com

Handles API is an independent service and is not affiliated with any of the platforms it covers. It returns public data only.
