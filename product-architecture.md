# Product Architecture — TripleTree Foodvillage

## 1. Stack & Deployment Target
- **Framework**: Next.js (Static Export `output: 'export'`) or Astro + Tailwind CSS (zero runtime server dependency, sub-1s load on weak 4G/5G connections in Shahpur).
- **Hosting & DNS**: Cloudflare Pages connected via CNAME `tripletree` on `beudyami.com` (`tripletree.beudyami.com`).
- **Backend / Database**: None required for v1 (`data/menu.json` static bundle + `localStorage` cart persistence + WhatsApp URL handoff). Zero recurring cost.

## 2. Information Architecture & UI Layout (Mobile-First)
1. **Top Header & Trust Strip**
   - Restaurant Name: **TripleTree Foodvillage** (`Family Restaurant`)
   - Landmark: *Shankar Studio, Bus Stand, Main Road, Shahpur (802165)*
   - Status Badge: Dynamic `Open Now (10 AM – 10 PM)` indicator (IST)
   - Quick Action Pills: **Call (`80767 72586`)**, **WhatsApp**, **Google Maps Direction**
2. **Sticky Filter & Language Bar**
   - Search input (`Dish khojein... e.g. Paneer, Momos, Dosa`)
   - **Only Veg** toggle switch (green indicator)
   - **Under ₹100** budget pill
   - **Hinglish / हिंदी** toggle button
   - Horizontal scrollable category pills (7 UI tabs splitting Fast Food into *Momos, Rolls & Snacks* and *Chowmein, Fried Rice & Pizza*)
3. **Menu List (Card Design — No 3D Graphics, No Redundant Buttons)**
   - Clean high-contrast cards with Veg (green dot) / Non-Veg (red triangle) icon, dish name (`name_en` or `name_hi`), and direct Half/Full add controls (`Half ₹40 [+]` | `Full ₹80 [+]`).
4. **Birthday & Family Party Banner**
   - Highlighted card: *"Birthday Party Celebration — Minimum Order ₹500/- (Decoration Charge Extra)"* with a 1-tap button to switch Checkout Drawer to `Birthday / Party Inquiry` mode.
5. **Sticky Bottom Hisaab Bar & Checkout Drawer**
   - Visible whenever `cart.length > 0`: shows `{totalItems} Items | Total: ₹{subtotal}` + `Bill Dekhein →`.
   - Drawer fields:
     - **Order Mode**: `Dine-In` | `Takeaway (Parcel)` | `Home Delivery` | `Birthday Party`
     - **Customer Name** (required)
     - **Landmark / Mohalla or Arrival Time** (required for Delivery/Takeaway)
     - **Decoration Needed?** checkbox (shown when `Birthday Party` is selected; enforces ₹500 minimum warning if subtotal < ₹500)
     - **Transparent Note**: *"Packing / home delivery charge call ya WhatsApp par confirm honge."*
     - **Primary CTA**: `WhatsApp Par Order Bhejein` (`wa.me/918076772586`)
     - **Secondary CTA**: `Direct Call Karein` (`tel:+918076772586` / `tel:+918851144267`)
6. **Footer Attribution**
   - Subtle single-line credit: `Digital Menu & Website by ClickSP / beUdyami • Apni dukan ki website banwane ke liye WhatsApp karein`
