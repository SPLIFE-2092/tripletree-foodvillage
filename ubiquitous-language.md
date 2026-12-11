# Ubiquitous Language — TripleTree Foodvillage (`tripletree.beudyami.com`)

## Core Domain Terms
- **Storefront**: Single-page mobile-first digital menu and WhatsApp ordering application for TripleTree Foodvillage (Shankar Studio, Bus Stand, Main Road, Shahpur, Ishwarpura, Bihar 802165).
- **MenuItem**: A food or beverage dish from the verified 79-item rate card, identified by `id`, `category`, `name_en`, `name_hi`, `diet` (`veg` | `non-veg`), and `half` / `full` integer INR prices.
- **PortionVariant**: Either `half` or `full`. Items with `half: null` expose only `full` pricing; items with both expose side-by-side `Half ₹X | Full ₹Y` selectors.
- **DietFilter**: A binary filter (`all` | `veg-only`). When `veg-only` is active, all `non-veg` items are strictly hidden to respect local vegetarian dining norms.
- **BudgetFilter**: A quick-filter chip (`all` | `under-100`) showing dishes with a starting price (`half` if available, else `full`) <= ₹100.
- **LanguageMode**: Either `hinglish` (default everyday English/Hinglish labels) or `hindi` (Devanagari dish titles and action labels).
- **HisaabBar (Bill Summary)**: Sticky bottom bar calculating live item count and INR subtotal (`Total: ₹X`) without hidden taxes or platform fees.
- **OrderMode**: Customer fulfillment choice inside the checkout drawer: `dine-in` (Table), `takeaway` (Parcel), `delivery` (Home Delivery in Shahpur), or `party` (Birthday / Group Celebration, minimum order ₹500).
- **WhatsAppDispatch**: Client-side `https://wa.me/918076772586?text=...` deep-link builder formatting the itemized bill, portion sizes, customer name, landmark/arrival time, and order mode into plain text.
