---
name: shop-with-mylynko
description: Search catalogs, manage carts, and run UCP checkout through MyLynko commerce MCP tools. Use only when the user explicitly wants to shop, check price, or check out.
---

# Shop with MyLynko

Commerce tools are registered only when the connection has `commerce:read` / `commerce:write`.

## Rules

- Reads (`catalog_search`, `get_cart`, `get_checkout`, …) can run when the user asks to look up a product.
- Writes (`create_cart`, `update_checkout`, `complete_checkout`, `create_ap2_payment_mandate`, …) need explicit confirmation. Show the merchant, items, and amount first.
- Never complete checkout or sign a payment mandate unless the user clearly approved that exact action.
- Prefer the OAuth `/mcp` connector over the unauthenticated discovery `POST /commerce/mcp` `tools/list` probe.
