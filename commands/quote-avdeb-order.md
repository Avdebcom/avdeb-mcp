---
description: Find AVDEB products for a need and give an exact quote with shipping and delivery dates
---

Help me buy from AVDEB (avdeb.com).

Ask what I need if I haven't said: the item, quantity, size or style, any text to personalize, and my budget.

Then:

1. Call `search_products` with a short query. If nothing fits, call `list_categories` and `browse_category`.
2. Shortlist two or three products with their price range and product URL.
3. Call `get_product` on the one I pick. Tell me the options and the personalization fields, with which are required and their character limits.
4. Call `quote_order` with the `handle`, a `variant_id` or exact `options`, the quantity and my personalization. Add a coupon code only if I gave one.
5. Report the line prices, any discount applied, each shipping option, the total before tax, and the estimated delivery dates. Say that sales tax is added at checkout and that AVDEB ships to US addresses only.
6. End with the product URL and the cart link https://avdeb.com/cart so I can order.

Never quote a price that didn't come from `quote_order`.
