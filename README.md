# Realie plugin

Look up U.S. real estate data in Claude, Cursor, or Grok Bot. Give an address or a parcel number and get the property record: owner, sales history, mortgages, liens, tax assessment, building details, and an automated value estimate (AVM) when there is one. You can also search an area, find nearby parcels, and pull comps.

This plugin is made by [Realie](https://www.realie.ai). It covers all 50 states, 3,100+ counties, and 180M+ addresses. The property records come from county assessors and recorders, so new sales can take a few months to appear. They are not for-sale listings.

## Try asking

- "Look up 415 Mission St, San Francisco, CA and give me its assessed value."
- "Look up parcel 3722-080 in San Francisco County, CA and show its sales history."
- "Find comps for condos within a mile of 415 Mission St, San Francisco, CA."

## What's included

- **MCP server** (`.mcp.json` for Claude, `mcp.json` for Cursor): `https://app.realie.ai/api/mcp`, Streamable HTTP. Sign in with your Realie account (OAuth) the first time a tool runs. No API key goes in the config.
- **Skill** (`skills/realie-property-research`): how to pick the right tool, reuse parcel IDs, and page results.

The plugin runs no code on your computer. When the agent calls a tool, what you are looking up (such as an address, parcel number, location, or owner name) goes to Realie at `app.realie.ai` under your Realie account. Sign-in happens at `accounts.realie.ai` and `clerk.realie.ai`. The plugin connects to no other service.

## Tools

All tools are read-only.

| Tool | What it does |
| --- | --- |
| `address_lookup` | Look up a property by street address and state |
| `parcel_lookup` | Look up a property by APN (+ state, county) or by `realieParcelId` |
| `property_search` | Search a state by county, city, ZIP, address, use code, foreclosure status, or recent sale date |
| `location_search` | Find properties near a latitude/longitude (radius up to 2 miles) |
| `comparables` | Comparable sales near a subject property, filtered by size, beds, baths, price, type, and time frame |
| `owner_search` | Properties held by a named owner |

List tools return up to 10 properties per call. Ask for more to get the next page; `comparables` has no next page.

## Install

### Claude

- **Web and desktop (connector only):** open the [Realie listing](https://claude.ai/directory/connectors/app-realie-ai), add it, and sign in to Realie. It then works in the mobile apps too. On Team and Enterprise plans, an Owner adds it first.
- **Web and desktop (plugin, with the skill):** on the [GitHub repo](https://github.com/realie-ai/agent-skills), choose **Code**, then **Download ZIP**. In Claude, open [Customize > Plugins](https://claude.ai/customize/plugins), choose **Add**, then **Upload plugin**, and pick the ZIP. Open the plugin's **Connectors** tab, add or connect Realie, and sign in. On Team and Enterprise plans, an Owner adds the connector first.
- **Claude Code (plugin, with the skill):** run this, start a new session, then use `/mcp` to sign in to Realie:

  ```bash
  git clone https://github.com/realie-ai/agent-skills ~/.claude/skills/realie
  ```

- **Claude Code (MCP server only):** run this, then use `/mcp` to sign in to Realie:

  ```bash
  claude mcp add --transport http realie https://app.realie.ai/api/mcp
  ```

### Cursor and Grok Bot

Realie is not in the Cursor Marketplace yet; the listing is waiting for Cursor's review. Grok Bot uses the same marketplace. Until it's listed:

- **Cursor (plugin, with the skill):** clone this repo into `~/.cursor/plugins/local/realie` (a real folder, not a symlink), then restart Cursor or run **Developer: Reload Window**. Call any Realie tool; Cursor opens Realie sign-in on first use.
- **Cursor (MCP server only):** add this to `~/.cursor/mcp.json`:

  ```json
  { "mcpServers": { "realie": { "url": "https://app.realie.ai/api/mcp" } } }
  ```

- **Grok Bot (MCP server only):** in the desktop app, open **Connect apps** and choose **Add a custom connector**. Set **Type** to **Remote HTTPS** and **Server URL** to `https://app.realie.ai/api/mcp`, then choose **Add plugin**.

### Other clients

- **ChatGPT:** add the [Realie plugin](https://chatgpt.com/plugins/plugin_asdk_app_6abe5edddd48819199d23bbc2944d410) and sign in to Realie.
- **Anything else that supports MCP:** see the [Realie MCP Server docs](https://docs.realie.ai/realie-mcp-server).

## Account and billing

Sign in with your Realie account when prompted; new accounts are created in the same window. A Free account gets 25 property calls a month over MCP with no card. For more, add a card and turn on on-demand usage in [Billing](https://app.realie.ai/billing); both are needed, and on-demand calls are charged per call. Each successful call uses one token from your plan's monthly allowance; empty results and errors are not billed. See [Plans and Pricing](https://docs.realie.ai/api-reference/pricing).

Realie is not a consumer reporting agency. Realie data may not be used to decide an individual's eligibility for credit, insurance, employment, or housing. See the [Terms](https://www.realie.ai/terms) and [Privacy Policy](https://www.realie.ai/privacy).

## Support

[support@realie.ai](mailto:support@realie.ai) · [docs.realie.ai](https://docs.realie.ai)

## License

MIT
