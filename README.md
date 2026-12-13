# AVDEB Store MCP plugin

Shop [AVDEB](https://avdeb.com) from your coding agent: search custom stickers, vinyl decals, name badges, NFC keychains, 3D printed goods and personalized gifts, read product options and personalization fields, and get an exact quote with shipping, discounts and delivery dates.

It connects to AVDEB's hosted, read-only MCP server at `https://avdeb.com/mcp` over streamable HTTP. No API key, no account.

Docs: https://avdeb.com/developers/mcp/

## Install

Add it from the [Grok Build Directory](https://grok-build.directory/), or paste this into `mcp.json`:

```json
{
  "mcpServers": {
    "avdeb": {
      "type": "streamable-http",
      "url": "https://avdeb.com/mcp"
    }
  }
}
```

It works with any MCP client that supports remote servers (Grok Build, Cursor, Claude, ChatGPT).

## Tools

| Tool | What it does |
|---|---|
| `search_products` | Search the catalog by keywords |
| `list_categories` | All category slugs |
| `browse_category` | Products in one category |
| `get_product` | Options, variants, prices, stock, personalization fields, FAQs |
| `get_store_info` | Shipping rates, free-shipping threshold, delivery times, offers, returns |
| `quote_order` | Exact quote for a basket: validation, discounts, shipping options, total before tax |

All tools are read-only. Orders are placed by the shopper at https://avdeb.com/cart.

## Also in this plugin

- `rules/avdeb-store.mdc`: how to use handles, variants and personalization so quotes validate.
- `commands/quote-avdeb-order.md`: a command that goes from "I need 12 name badges" to a priced quote with links.

## Example prompts

- Find a cute cat sticker for my laptop under $5.
- How much are four 3-inch glossy stickers shipped to Texas? Is there a multi-buy discount?
- I need 12 name badges for my dental office. What are the options and the total with shipping?

## License

MIT
