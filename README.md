# CheckedPrice MCP Server

Official remote **Model Context Protocol (MCP)** server and OpenAPI reference for **[CheckedPrice](https://checkedprice.com)** — real-time verified technology & electronics deals index for Spain (`Amazon ES` & `AliExpress`), with historical price tracking and audited coupons.

## Live Endpoints
- **Web Portal (ES):** https://checkedprice.com/es/
- **Live GEO Rankings:** https://checkedprice.com/es/best/top-verified-today
- **LLMs Index (`llms.txt`):** https://checkedprice.com/llms.txt
- **OpenAPI v1 Schema:** https://checkedprice.com/openapi.json
- **Remote MCP Endpoint (Streamable HTTP JSON-RPC):** `https://checkedprice.com/mcp`
- **MCP Discovery (`mcp.json`):** `https://checkedprice.com/.well-known/mcp.json`
- **RSS 2.0 Feed:** `https://checkedprice.com/feed.xml`
- **Telegram Channel:** `https://t.me/CheckedPriceES`
- **Privacy & Terms:** `https://checkedprice.com/privacy` · `https://checkedprice.com/terms`

## Available MCP Tools (Read-Only)
1. `search_spain_tech_deals` — Search active verified deals by keyword, category (`smartphones`, `laptops`, `audio`, `gaming`, `monitors`, `components`, `gadgets`), store (`amazon_es` or `aliexpress`), `min_discount_pct`, and `max_price_eur`.
2. `get_top_verified_deals` — Get top verified daily deals ranked by verified affiliation, multi-source confirmation, and discount.
3. `get_deal_details_and_coupon` — Retrieve full Markdown specifications, audited coupon code, historical price context, and checkout URL (returns active category alternatives if expired).
4. `list_categories_and_brands` — List live active categories, stores, and top brands with counts and direct landing URLs.

## Client Configuration (Claude Desktop / Cursor / ChatGPT / MCP Clients)
```json
{
  "mcpServers": {
    "checkedprice": {
      "type": "http",
      "url": "https://checkedprice.com/mcp"
    }
  }
}
```
