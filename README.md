# Deal Nadlan — Main Site (www.deal-nadlan.com)

The Deal Nadlan (דיל נדל״ן) brand site — dark navy/gold, RTL Hebrew, Tailwind + Alpine, single file.
Design origin: `WeBuyDirot/website-v2/` (June 24 draft, was on deal-nadlan-v2.netlify.app). Deployed 2026-07-13 to GitHub Pages with the domain apex + www; the investor landing page lives separately at go.deal-nadlan.com (`yoavZoom/dealnadlan-go`).

## Form wiring (changed from the Netlify draft!)

The two-step signup modal posts JSON to the live Make intake webhook
`https://hook.eu2.make.com/ix4lbcau1iv5qthrt39aat5ioww8u172` (scenario **9504473** → Fireberry משקיע object 1008), same contract as the landing page:

- **Step 1** (name/email/phone) → creates the משקיע (dedup by phone; `field:source = dealnadlan-site`).
- **Step 2** (areas / asset type / budget) → re-posts the same phone → the scenario's **enrich** route updates the record + adds a note. Lead is safe even if step 2 is abandoned.
- Label mapping lives in `submitStep2` (`ASSET_MAP`, `BUDGET_MAP`) because the scenario's `switch()` expects the landing page's exact labels; this page's chips differ (e.g. קרקע→מגרש, ₪700K–1.2M→700000/1200000).
- Failures now THROW and alert the user (the Netlify draft swallowed them silently).
- Honeypot `bot-field` checked client-side; scenario also has its own phone-guard.
- `gclid` is captured from the URL for future ads.

Caveat: the scenario hardcodes מקור on create, so site leads currently show the same source as landing leads; the true origin (`dealnadlan-site`) is in the webhook payload. Add a picklist value + switch branch in 9504473 if per-page attribution matters.

## Other changes from the draft

- og:url + canonical → https://www.deal-nadlan.com/
- Clarity tracking (project `xdk2ez8i2c`, tags `site=dealnadlan-site`, `page=home`)
- WhatsApp float stays commented out until a Deal Nadlan number exists (placeholder was 972500000000)

## DNS / hosting

GitHub Pages, main branch root, custom domain **www.deal-nadlan.com** (CNAME file).
Zone records (GoDaddy, domain in Yoav's account #734437793): `www` CNAME → `yoavzoom.github.io`; apex `@` A → 185.199.108.153 / 185.199.109.153 / 185.199.110.153 / 185.199.111.153 (GitHub redirects apex→www). This replaced GoDaddy's auto-generated WebsiteBuilder placeholder.

## Test convention

Same as the landing: name **טסט מערכת**, phone **0500000001**, email test-monitor@zoomrei.com; delete the record afterwards with `DELETE /api/record/1008/{id}` (token in `WeBuyDirot/operations/crm/.env`) — no automation cleans object 1008.
