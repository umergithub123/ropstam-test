**Implemented a simple curtain PDP flow using your Width metafield and Shopify’s native variant engine.**

Added a custom Width selector in sections/main-product.liquid, rendered before variant options, only for product title Curtain Product.
Passed custom.width metafield JSON into the page via a script tag (data-width-map).
Added JS in main-product.liquid to populate the Width dropdown from that JSON.
On Width change, mapped width value (e.g. 160 cm) to Fabric Panel value (e.g. 2 panel) and programmatically selected the matching Fabric Panels variant option.
Kept Drop as the normal selectable variant option, so final variant resolution remains native.
Switched price/button handling to Dawn’s real flow:
removed manual button text update from width-change JS,
updated toggleAddButton() in assets/global.js to append current selected variant price to button text.

**Result:** when Width changes, hidden panel option gets selected, Dawn recalculates the actual variant, price updates from backend variant data, and Add to Cart shows Add to cart - <price> through native variant lifecycle.
**In short:** Width metafield drives hidden Fabric Panel selection; Shopify variants drive real price; Dawn UI updates are reused instead of custom price logic.

“Fabric panel selection is handled programmatically based on width metafield instead of exposing it in UI.”
