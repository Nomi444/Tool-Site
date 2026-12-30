# CommerceKit

Free online eCommerce tools for Shopify merchants, entrepreneurs, digital marketers and agencies worldwide.

Premium charcoal / white / indigo SaaS-style website. Fully static, exportable and suitable for independent hosting — no build step, no backend required.

## Live tools

- **Profit Margin Calculator** — revenue, COGS, shipping, payment fees, ad spend, net profit, margin & markup
- **Break-Even ROAS Calculator** — contribution margin, break-even ROAS, target ROAS & max CPA
- **Discount Percentage Calculator** — sale price, savings, discount % and reverse calculations
- **COD Return Loss Calculator** — delivered vs returned orders, courier/return fees and true profit per shipped order
- **Shipping Cost Calculator** — actual vs volumetric weight, chargeable weight and total landed shipping cost
- **Ad Budget Calculator** — budget from target revenue/ROAS, or projected revenue, orders and CPA
- **WhatsApp Link Generator** — validated `wa.me` links with pre-filled message, templates and HTML button code
- **Image Resizing Tool** — resize/convert product photos locally in the browser (Canvas), with marketplace presets

All calculators use real formulas with input validation, multi-currency support, breakdowns, copy-summary and CSV export where applicable.

## Pages

Homepage (with live mini profit calculator), tools directory (search + category filter), individual tool pages, pricing (monthly/yearly toggle), blog, FAQ, contact, privacy policy, terms, and a sitemap page that generates downloadable `sitemap.xml` and `robots.txt` for any domain.

Labelled advertisement placements (hideable) and affiliate disclosure areas are included.

## Tech

- Single self-contained `index.html` (semantic HTML, CSS, vanilla JavaScript)
- SEO metadata, Open Graph / Twitter cards, JSON-LD structured data
- Responsive, mobile-first, accessible (labels, focus states, skip link, ARIA live results)
- Dark mode
- No server, database or build tooling required

## Run locally

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Deploy

### GitHub Pages
1. Push this repository to GitHub.
2. In the repo: **Settings → Pages → Build and deployment → Deploy from a branch**.
3. Select branch `main`, folder `/ (root)`, and save.
4. Your site will be published at `https://<username>.github.io/<repo>/`.

### Any static host
Upload `index.html`, `robots.txt` and `sitemap.xml` to Netlify, Vercel, Cloudflare Pages, or any web server. No build command is needed; publish directory is the repository root.

> After connecting a custom domain, update the URLs in `sitemap.xml` and `robots.txt` (or regenerate them from the site's built-in Sitemap page) and add the domain to the Open Graph / canonical metadata in `index.html`.

## Premium subscriptions

Pricing UI and plan architecture (Free / Pro / Agency) are included. As a static site there is no payment backend, so Pro/Agency currently use an honest waitlist flow ($0 due today) rather than fake checkout. To take subscriptions live, connect a payment provider such as Stripe, Paddle or Lemon Squeezy and replace the waitlist handler with its checkout link/API, then gate premium features on the provider's subscription status.

## License

All rights reserved unless a license file is added by the repository owner.

## Phase 1 update (30 December 2026)

CommerceKit now includes 23 tools: the original 8 plus ROAS, Shopify Fee, Product Pricing, Conversion Rate, CPA, CPM/CPC/CTR, Average Order Value, Markup, Customer Lifetime Value, Break-Even Sales, Free Shipping Threshold, VAT/GST, Bundle Pricing, Inventory Turnover and Stock Reorder calculators. The Image Resizer supports exact-size Fit, Fill and Stretch modes with marketplace/social presets. The site includes mega-menu navigation, global search, 9 categories, favorites/recently used, 18 guides, a roadmap page, and honest setup-pending states for forms, analytics, ads and payments until real provider configuration is supplied. Phase 2 and Phase 3 are pending per the Master Build Plan.
