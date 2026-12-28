# FirmTrove MCP

Search, count and export companies registered in the Netherlands from Claude, ChatGPT, Codex, Cursor or any MCP client.

FirmTrove covers about 5 million Dutch companies, built from the Chamber of Commerce (KVK) register, filed annual accounts, the national building register (BAG), public tenders and subsidies, and the companies' own websites.

This repository holds the connection details only. The server is hosted by FirmTrove; there is nothing to install or run.

- Server: `https://app.firmtrove.nl/mcp` (streamable HTTP)
- Sign-in: OAuth, or an API key from your FirmTrove account
- Docs: https://firmtrove.com/en/developers/
- Official MCP Registry: `com.firmtrove/firmtrove`

## Connect

**Claude (claude.ai and desktop):** add FirmTrove from Claude's connector directory and sign in with your FirmTrove account.

**ChatGPT:** open [FirmTrove in ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6b17dfce75bc81918f7e30fd2d848484), click Connect and sign in with your FirmTrove account.

**Claude Code, as a plugin:**

```
/plugin marketplace add mennogottmer-dot/firmtrove-mcp
/plugin install firmtrove@firmtrove
```

**Claude Code, with an API key:**

```
export FIRMTROVE_KEY=ft_live_...
claude mcp add --transport http firmtrove https://app.firmtrove.nl/mcp \
  --header 'Authorization: Bearer ${FIRMTROVE_KEY}'
```

**Any other MCP client:** point it at `https://app.firmtrove.nl/mcp` and sign in when asked.

## Tools

| Tool | What it does |
|---|---|
| `firmtrove_search_companies` | Search companies by name, sector, province, city, size and more |
| `firmtrove_get_company` | Full profile of one company |
| `firmtrove_market_size` | Count companies in a market, split by province and sector |
| `firmtrove_find_similar` | Lookalikes of a company you know |
| `firmtrove_export` | Export companies to a CSV file in your account |
| `firmtrove_dataset_info` | Dataset size and freshness |
| `firmtrove_removed_people` | Hashes of people who asked to be removed, for your own suppression |

## Ask things like

- "How many IT companies are there in Utrecht?"
- "Find installation companies in Noord-Brabant with a website."
- "Show me companies like this one in the same province."
- "Export these 40 companies to a CSV."

## Pricing

A free account includes 100 company rows a month; counts and dataset info are free. Pro is EUR 29 a month. See https://firmtrove.com/en/pricing/.

## Privacy

Privacy policy: https://firmtrove.com/en/legal/privacy/

Support: hello@firmtrove.com
