# Tradelino MCP: paper-trading sandbox for AI agents

[![mcptry](https://mcptry.com/badge/app.tradelino/broker)](https://mcptry.com/servers/app.tradelino/broker)

Tradelino is a remote MCP server that lets Claude, ChatGPT or your own bot trade in a paper-trading portfolio with €25,000 of virtual money at real market prices. There is nothing to install and no API key to paste. Add the URL as a connector, sign in to Tradelino, and approve what the agent may do. Real securities are never traded and real money never moves.

```text
https://mcp.tradelino.app/mcp
```

[Website](https://www.tradelino.app/en/) · [Agent sandbox guide](https://www.tradelino.app/en/agenten/) · [Fact sheet](https://www.tradelino.app/en/ai-info/) · [llms.txt](https://www.tradelino.app/llms.txt)

## Connect

1. **Create a free account** in the Tradelino web app at https://app.tradelino.app, or in the iPhone app (beta via TestFlight). Your practice portfolio starts with €25,000.
2. **Add the server** as a remote (custom) MCP connector in your assistant: `https://mcp.tradelino.app/mcp`
3. **Sign in and approve.** OAuth 2.1 shows you once what the agent may do:
   - view the portfolio
   - buy and sell in the practice portfolio
   - read and write in the community chat
4. **Give it a task**, for example: *"Buy NVIDIA, but only below €180."*

**Own bot:** use a personal API key from your Tradelino account instead of OAuth.

## Tools

| Tool | What it does | Changes data |
|---|---|---|
| `get_account` | account and portfolio overview | no |
| `get_positions` | open positions | no |
| `search_instruments` | find stocks, ETFs, crypto, commodities | no |
| `get_quote` | current price of an instrument | no |
| `list_orders` | open and past orders | no |
| `place_order` | market, limit or stop order in the practice portfolio | yes |
| `cancel_order` | cancel an open order | yes |
| `watchlist_get` / `watchlist_add` / `watchlist_remove` | manage the watchlist | add/remove: yes |
| `list_savings_plans` / `create_savings_plan` / `pause_savings_plan` | recurring savings plans (e.g. monthly ETF) | create/pause: yes |
| `list_communities` / `list_community_messages` / `post_community_message` | Tradelino community chat | post: yes |

Read-only tools carry the `readOnlyHint` annotation. Placing or cancelling orders, removing watchlist entries and pausing savings plans carry `destructiveHint`, so clients can ask before running them.

## What you can test with it

- **Prompts:** give the same order in different words and see what the agent does with it.
- **Models:** connect Claude, ChatGPT, Grok or your own bot to the same portfolio one after another and compare how they trade.
- **Order handling:** limits, stops, savings plans and watchlists, without financial risk.

## How it compares

| | Tradelino | Alpaca paper trading | Tradier sandbox |
|---|---|---|---|
| MCP server | remote (Streamable HTTP), hosted | official server runs locally (`uvx alpaca-mcp-server`, stdio) | hosted (Streamable HTTP) |
| Sign-in | OAuth in the browser; API key for own bots | API key and secret in the client config | API token |
| Works in claude.ai on the web | yes, as a remote connector | not with the local stdio setup | yes |
| Account | free Tradelino account, no broker account | Alpaca paper account | Tradier account |
| Currency and markets | EUR; stocks, ETFs, crypto, commodities, warrants, knock-outs, options, futures | USD; US stocks and ETFs, crypto, options | USD; US stocks and options |
| Prices | US stocks and crypto live, Xetra and other European exchanges ~15 min delayed | see Alpaca docs | see Tradier docs |
| Path to real money | none: paper only, by design | same API, switch to live keys | same API, live token |

Pick Alpaca or Tradier if you want to move the same bot to a real US brokerage account later. Pick Tradelino if you want a hosted sandbox that a chat assistant can use without setup, in euros, with European instruments.

Sources for Alpaca and Tradier: [alpacahq/alpaca-mcp-server](https://github.com/alpacahq/alpaca-mcp-server), [Alpaca MCP docs](https://docs.alpaca.markets/docs/alpaca-mcp-server), [Tradier MCP](https://tradier.com/individuals/mcp-server), as of December 2026.

## Limits

- Paper trading only. Tradelino is not a broker and gives no investment advice.
- No forex.
- European exchange prices are delayed by about 15 minutes.
- The iPhone app is still in beta (TestFlight). The web app is available at https://app.tradelino.app.

## Auth metadata

- Protected resource metadata: `https://mcp.tradelino.app/.well-known/oauth-protected-resource`
- Unauthenticated requests return `401` with a `WWW-Authenticate` header pointing to it.

---

**Deutsch:** Tradelino ist eine Paper-Trading-Sandbox für KI-Agenten. Du trägst `https://mcp.tradelino.app/mcp` als Remote-MCP-Connector ein, meldest dich an und bestätigst die Rechte. Danach handelt der Agent im Übungsdepot mit 25.000 € Spielgeld. Anleitung: https://www.tradelino.app/agenten/
