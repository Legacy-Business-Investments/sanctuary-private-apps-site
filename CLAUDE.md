# CLAUDE.md — Legacy Digital Labs website

The one public site for Legacy Business Investments LLC / Legacy Digital Labs. Static HTML/CSS on GitHub Pages at https://legacy-business-investments.com (repo: Legacy-Business-Investments/legacy-business-investments-site). Read `../CLAUDE.md` first.

Site name: **Legacy Digital Labs**, landing spot for three independent businesses. The redesign brief (decisions, page content, prices, build order) is in the workspace at `business-docs/website-redesign/brief.md`; read it before changing the site.

## Structure (planned)
```
/                          Legacy Digital Labs home: three equal cards (PDF Foundry, Accessibility Consulting, Sanctuary)
/pdf-foundry/              PDF Foundry: one kit page with three Payment Link tiers (no shop grid until a second product)
/pdf-foundry/privacy/ terms/ refunds/    PDF Foundry legal pages
/accessibility-consulting/ Accessibility Consulting: first person, audits, retests, subcontract testing; email enquiry, then quote, then Stripe invoice
/sanctuary/                Sanctuary product page
/sanctuary/privacy/        THE canonical Sanctuary privacy policy. Play Console and the app link here. NEVER move or rename.
/contact/  /about/         shared
```
Planned: Sanctuary's Facebook Page and Instagram links go on `/sanctuary/` (graphical inline-SVG icon links, no embeds or third-party requests); placement and rules are in the brief, "Social links".
Each business gets its own privacy page so one policy never has to cover different data practices.

## Rules
- **Design previews, implementation and tests use Android Studio, not the Android Emulator** (owner, 2026-12-19). The full rule is in `../CLAUDE.md`, "Rules that apply everywhere". Work that Android Studio cannot preview keeps its own local preview.
- **Deploys from `main` on push = publish.** Do not commit/push unless asked; preview locally first (open the HTML or a simple local server).
- **No tracking, no third-party scripts, no cookies banners needed** — keep it that way. Analytics only if the owner decides, and privacy-respecting; update the policy first.
- **No decorative animation.** Motion only if it helps the buyer understand or act, and always honour `prefers-reduced-motion`.
- **The site must itself pass WCAG 2.1 AA** — it is the proof for the accessibility kit. Run the `site-quality-gate` skill before any publish.
- Look and tokens: **Tile C** (owner, 2026-12-21), per `../business-docs/brand/sanctuary-design-system.md` and the `site-design-system` skill. Plain CSS, no component library. Every page uses it since 2026-12-22. After changing `assets/style.css`, raise the `?v=` number on its link in every page, or returning visitors keep the old one.
- **Redesign sequencing (set aside by the owner 2026-12-22 for the Tile C update):** the purchase path for the first PDF Foundry product comes first; no redesign-only release. Build order is in the brief.
- Footer legal line and address are in `index.html`; change them in every page together (no templating yet).
- `CNAME` must stay `legacy-business-investments.com`. DNS lives at Unstoppable Domains; the Search Console TXT on `@` must stay.
- Build tooling: prefer none. If PDF Foundry's generator (`pdf-foundry/storefront`) is merged in, its `dist/` output is what ships; never hand-edit generated files.
- Payments: Stripe. Kit: Payment Links first (manual delivery), then a Vercel function (separate Vercel project) for webhooks and expiring links. Consulting: quote, then Stripe invoice, no cart. See `stripe-delivery` skill. The site never holds a secret key.
