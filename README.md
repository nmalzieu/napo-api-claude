# Napo API for Claude

Research Amazon listings, compare seller offers and benchmark competing products. Napo reads public product information and your Napo credit balance. It cannot place orders or modify an Amazon account.

## Connect

Enable Napo API in Claude and authorize access to your Napo account in the browser. In Claude Code, you can load a checkout from its root with `claude --plugin-dir .`. Open `/mcp`, select the Napo server and authenticate if prompted. Never paste passwords or API keys into chat.

Ask “Use Napo to check my available credits.” This check is free. Successful catalog pages consume credits, including partial results. Check your [account](https://app.napoapi.com/) before authorizing paid overages.

## Try the three skills

- **Product research** — Find a silent wireless mouse under €30 on Amazon France. Use one search and one detail call.
- **Price comparison** — Compare new offers for B01K7GEG9W in France, one page only. Include shipping.
- **Competitor analysis** — Benchmark the Logitech M220 against other silent wireless mice on Amazon France with one search.

Prices and availability can change. Verify the exact variant, shipping and final price on Amazon. Missing shipping costs are unknown.

## Data and support

The plugin sends tool arguments such as search terms, marketplace and product identifiers to the [Napo MCP server](https://api.napoapi.com/mcp). Avoid personal information in searches. If tools are unavailable, check the connection, sign in again and retry the free balance check. For billing errors, check your account before retrying.

[Connection guide](https://docs.napoapi.com/connect-mcp) · [Support](mailto:contact@napoapi.com) · [Privacy](https://napoapi.com/privacy) · [Terms](https://napoapi.com/terms)

The [MIT license](LICENSE) covers the plugin code and skills. Napo branding and hosted services are excluded. Napo API is independent of Amazon.
