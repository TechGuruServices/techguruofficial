# HANDOFF.md — techguruofficial.us (TechGuruServices/techguruofficial)

## Current state snapshot

- Site: GitHub Pages from `main`. Homepage + `/products` now link the Contractor Pro live demo (PR #59 merged).
- Products page presentation order (Lucas directive, Dec 5, 2026): TINKL. FIRST (flagship), Contractor Growth Suite second, then the lineup with suite apps leading (Estimate Closer → Contractor Pro → Review Rocket). PR #60 MERGED Dec 5, 2026 (main @ 0723c7f) and visually audited headless (desktop + mobile) the same day — order, suite anchor links, and lineup numbering all confirmed; no page errors. NOTE: homepage (`index.html`) `.va-grid` still ranks Contractor Pro / Review Rocket / Estimate Closer above the TINKL. card — flagged to Lucas, NOT changed (his call: products page only, for now).
- Business-name audit (Lucas directive, Dec 5, 2026): every business-name context must read "TECHGURU Studio" — bare "TECHGURU" / "TechGuru" in headers, footers, © lines, titles/meta, manifest, alt text, and user-visible JS/Worker strings fixed on branch `fix/techguru-studio-name-audit` (PR #61 merged Dec 5, 2026; live Pages content verified). Product names ("DemoGlide by TECHGURU", "TECHGURU Review Rocket", "TECHGURU AI") intentionally left as-is. Two image assets still display the bare wordmark as text — `images/og-image.png` and `images/techguru-logo-lockup.png` — flagged to Lucas, NOT regenerated. Worker (`workers/src/*`) string fixes deployed Dec 5, 2026 (techguru-api Worker; its health endpoint serves the new "TECHGURU Studio" strings).
- Payment-flow site-side fixes (Dec 5, 2026): dead `#contact` anchor fixed — every internal Contact / Need Help link now points to `/#booking` (the booking section replaced the legacy contact form) and an `id="contact"` alias anchor sits on that section so external/bookmarked `#contact` URLs land there too; `success.html` steps rewritten product-neutral (Stripe receipt + emailed license key/instructions; per-product activation; TECHGURU Studio outreach for deposits/plans). Branch `fix/payment-site-breaks`, PR pending Lucas's merge. NOT fixed here (needs Stripe): Payment Link success redirects (products → success.html; deposits/Care Plan → a real confirmation landing instead of thank-you.html), Review Rocket Pro fulfillment (none exists), TerraScope activation proof.
- Contractor Pro: live demo https://demo.crm.techguruofficial.us (demo login admin@contractor.local), production https://crm.techguruofficial.us, Microsoft Store https://apps.microsoft.com/detail/9N1V9390VPVR. $9.99/mo after a 14-day free trial.
- Untracked local files NOT part of any commit: `links.html` is tracked upstream now; `workers/deploy-techguru-api.py` and `.preview-step5/` (local preview screenshots) are untracked — leave alone.

---

## HANDOFF: Link Contractor Pro demo from homepage + /products (Step 5)

**2026-11-15 16:32 UTC / 09:32 AM MST — TECHGURU-MUSE (subagent)**

**What changed (branch `feature/contractor-pro-demo-links`, from main @ 398380f):**
- `index.html` — Contractor Pro card added FIRST in the homepage `.va-grid` (before Review Rocket): hard-hat-on-toolbox icon, status "Live on Microsoft Store", pitch "Your whole crew, in one app.", desc, price line "$9.99/mo after a 14-day free trial", primary button "Try the live demo" → https://demo.crm.techguruofficial.us, visible "Demo login: admin@contractor.local" (email only, no password shown), secondary link "Open Contractor Pro →" → https://crm.techguruofficial.us. Added two small CSS rules (`.va-card .price`, `.va-demo-login`) in the section's inline style block.
- `products.html` — Contractor Pro added as card 06 after DemoGlide, following the `.pc-item`/`.pc` pattern (`--a:#f97316;--b:#ea580c`, status "Live on Microsoft Store", kind "Web app · CRM, time & reviews", num 06). Same copy/pricing/demo-login as homepage, plus a "Go further" row (Microsoft Store listing + "Open Contractor Pro →"). Headline "Five ways to put your time back." → "Six ways to put your time back." Meta description (name + og + twitter) now includes Contractor Pro. "Contractor Growth Suite" section rewritten: no longer "Coming soon" — Contractor Pro is live now with demo link + demo login; flow is now 3 nodes (1 Estimate Closer → 2 Contractor Pro "runs the crew" → 3 Review Rocket), existing two nodes intact.
- `images/icons/contractor-pro-icon.png` — NEW, copied from the official mark `~/workspace/crm-store-assets/contractor-pro-logo-final.png` (571×573, essentially square). No new logo generated.
- No other copy, pricing, or files changed. Nothing deployed (GitHub Pages deploys from main after Lucas merges).

**How it was verified (local preview, python http.server :8765, headless Chromium via CDP):**
- Desktop 1440px + mobile 390px screenshots of (a) homepage products grid, (b) /products Contractor Pro card, (c) updated Suite section — saved under `.preview-step5/` (NOT committed). No horizontal overflow at either width; icon renders; demo links present and correct in source.
- Caught and fixed during preview: first products.html edit accidentally dropped DemoGlide's closing `</aside></article></div>` tags, nesting card 06 inside DemoGlide's aside (desktop card rendered squeezed). Restored the closers; re-verified tag balance (article 6/6, aside 9/9 file-wide) and re-shot — card now renders full-width correctly.

**Needs Lucas's tap:** review + merge the PR "Link Contractor Pro demo from homepage + /products" on GitHub. After merge, GitHub Pages deploys from main automatically.

---

## HANDOFF: Products page reorder — TINKL. first, Growth Suite second

**2026-12-05 21:43 UTC / 02:43 PM MST — TECHGURU-MUSE (subagent)**

**Why:** Lucas directed (Dec 5, 2026) that TINKL. — the flagship — must be presented FIRST on the products page, with the Contractor Growth Suite second. The page had the suite (and all six lineup cards) above TINKL. This is now a standing order for all product presentations (also recorded in MEMORY.md).

**What changed (branch `reorder/products-tinkl-first`, from main @ 8b0795b; `products.html` only, a clean block-move diff, 140+/140−):**
- Scroll order is now: Hero → **TINKL. showcase** → **Contractor Growth Suite** → The Lineup → 60-second install guide → closing CTA. Founding Clinics card moved with the TINKL. section (it lives inside it), content untouched.
- TINKL. kicker "Also from TECHGURU Studio" → "The flagship · TECHGURU Studio" (it leads now; "also" no longer fits).
- Suite keeps its "one connected workflow" framing (1 Estimate Closer wins the job → 2 Contractor Pro runs the crew → 3 Review Rocket gets the review). The three flow nodes are now links to the individual cards (`#estimate-closer`, `#contractor-pro`, `#review-rocket`) so each app stays one tap from its own install/purchase card; suite copy "install them free from their cards above" → "below" (cards now follow the suite). One CSS line added: `a.pg-node{color:inherit;text-decoration:none}`.
- Lineup cards reordered so the suite apps lead in suite order and renumbered: 01 Estimate Closer, 02 Contractor Pro, 03 Review Rocket, 04 Custom PWA, 05 TerraScope, 06 DemoGlide. Every card's links, prices, and buy asides unchanged.
- Hero jump chips reordered: TINKL. → Estimate Closer → Review Rocket → Custom Web Apps → TerraScope → DemoGlide.
- No other copy, pricing, or files changed. Meta description order left as-is (metadata, not presentation).

**How it was verified (local preview, python http.server, headless Chromium):**
- Before/after full-page screenshots at 1440px and 390px saved in `~/workspace/your_files/tinkl-first-reorder/` (NOT committed). Page height identical before/after (8925px desktop, 14585px mobile) — no layout breakage; desktop TINKL. section and mobile suite section visually inspected.
- Anchor integrity: every `href="#…"` on the page resolves to an existing id (0 dangling). Tag balance OK (section 6/6, article 6/6, aside 9/9, div 67/67).

**Flagged, NOT changed:** homepage `index.html` `.va-grid` still presents Contractor Pro → Review Rocket → Estimate Closer above the TINKL. card — same ordering problem; Lucas to decide.

**Needs Lucas's tap:** review + merge the PR for branch `reorder/products-tinkl-first` on GitHub. After merge, GitHub Pages deploys from main automatically.

---

## HANDOFF: Site-wide business-name audit — "TECHGURU Studio" everywhere the business is named

**2026-12-05 22:57 UTC / 03:57 PM MST — TECHGURU-MUSE (subagent)**

**What changed (branch `fix/techguru-studio-name-audit`, from main @ 0723c7f — PR #60 already merged, so NOT stacked):** 36 name fixes across 19 files. Every page title, © line, and JSON-LD Organization name already read "TECHGURU Studio"; the defects were in headers, alt/aria text, the PWA manifest, and user-visible JS/Worker strings.

- `success.html` — header brand link: visible text `TECHGURU` → `TECHGURU Studio`, logo alt → "TECHGURU Studio logo".
- `site.webmanifest` — `name` and `short_name`: `TECHGURU` → `TECHGURU Studio`.
- `LICENSE` — copyright holder + permission reference → TECHGURU Studio (2).
- `demo-capture-privacy.html`, `estimate-closer-privacy.html`, `review-rocket-privacy.html` — header logo-link `aria-label="TECHGURU — home"` → "TECHGURU Studio — home" (3).
- `guides/ai-widget-guide.html`, `guides/pricing-guide.html`, `guides/website-checklist.html`, `estimate-closer.html`, `free-guides.html` — logo `alt="TechGuru logo"` → "TECHGURU Studio logo" (5).
- `terrascope-privacy.html` — closing sign-off `*TECHGURU — Build. Brand. Automate.*` → `*TECHGURU Studio — …*`.
- `index.html` — screen-reader labels `TechGuru AI …` → `TECHGURU AI …` (2; product name kept, variant spelling fixed).
- `js/chat-widget.js` — greeting "I'm the TechGuru assistant" → "I'm the TECHGURU Studio assistant"; lead email subject/from_name → TECHGURU Studio (3).
- `js/scripts.js` — newsletter + contact email subjects/from_names `TechGuru` → `TECHGURU Studio` (6).
- `workers/src/chat.js` — AI system-prompt business references → "TECHGURU Studio" / "TECHGURU Studio's" (3; "TECHGURU AI Assistant" product name kept). `workers/src/contact.js` (3), `workers/src/subscribe.js` (1), `workers/src/index.js` (1) — email/Telegram/API strings → TECHGURU Studio. **These Worker strings take effect only on the next Worker deploy; the site merge does not redeploy the Worker.**

**Left as-is on purpose (judgment calls, reported to Lucas):** product names/attributions — "DemoGlide by TECHGURU" (title/meta/H1/body, demo-capture-privacy.html), "TECHGURU Review Rocket" (review-rocket-privacy.html), "TECHGURU AI" chat-widget title (index.html), TerraScope demo estimate-sheet brand `TECHGURU` (terrascope-demo/index.html bs-brand — a generated sample document header, not the site's own header), and two body-copy business references "the TECHGURU website" in estimate-closer-privacy.html (lines 46, 83 — flagged, not guessed). All code comments, console strings, URLs/emails/domains, code identifiers, worker docs/metadata untouched.

**Image assets flagged (NOT regenerated):** `images/og-image.png` (the social share card) displays the giant wordmark "TECHGURU" with no "Studio"; `images/techguru-logo-lockup.png` displays "TECHGURU" text under the shield. `images/techguru-logo.png` and `images/logo-dark-512.png` are icon-only — clean.

**How it was verified:** full-repo sweep before/after (grep, all text assets) — post-fix, zero remaining business-name-context occurrences and zero "TECHGURU Studio Studio" doublings. Headless Chromium renders of the branch: success.html header brand reads "TECHGURU Studio" (desktop 1440 + mobile 390), terrascope-privacy.html sign-off renders "TECHGURU Studio", index.html footer sanity — no page errors. Also completed the Task 1 visual audit of PR #60 on the merged main (local headless render of origin/main; VM Chromium cannot egress to the live origin — curl confirms the live page carries the merged order): TINKL. first, Suite second, lineup 01 Estimate Closer → 02 Contractor Pro → 03 Review Rocket → 04 Custom PWA → 05 TerraScope → 06 DemoGlide, suite step links land on #estimate-closer / #contractor-pro / #review-rocket, 0 page errors. Screenshots: `~/workspace/your_files/products-audit/`.

**Needs Lucas's tap:** review + merge the PR for branch `fix/techguru-studio-name-audit` on GitHub. Site changes deploy via GitHub Pages on merge; Worker strings need a separate Worker deploy whenever he next does one.

---

## HANDOFF: Remove internal-note caption under TINKL. loader video (products page)

**2026-12-06 02:14 UTC / 2026-12-05 19:14 MST — TECHGURU-MUSE**

**What changed (branch `fix/products-loader-caption`, from main @ 45567f7):**
- `products.html` — deleted the visible caption line under the TINKL. loader video in the flagship section: "The official loader — paw fades into Honey on first launch". Lucas flagged it from his phone screenshot of the live products page: it reads as an internal production note, not customer copy. The loader video itself is unchanged (its aria-label stays — that's a screen-reader description, not visible text).
- Nothing else touched. Same note-style line also exists on the homepage (`index.html`, feature bullet "Official loader: paw fades into Honey on first launch") — NOT changed here; Lucas scoped this fix to the products page and it is flagged to him separately.

**How it was verified:** grep on the branch confirms zero remaining `tk-vid-cap` occurrences in products.html; the surrounding `.tk-visual` block is intact (video tag + closing tags unchanged).

**Needs Lucas's tap:** review + merge the PR on GitHub. GitHub Pages deploys from main after merge.

---

## HANDOFF: Remove internal-note feature bullet from homepage TINKL. card

**2026-12-06 02:45 UTC / 2026-12-05 19:45 MST — TECHGURU-MUSE**

**What changed (branch `fix/homepage-loader-bullet`, from main @ f37bdee):**
- `index.html` — removed the first feature bullet in the homepage TINKL. card's `.pf-features` list: "Official loader: paw fades into Honey on first launch". Same internal production note Lucas had removed from the products page (PR #62, merged); he ordered this twin removed too ("TAKE CARE OF THIS TOO"). The remaining three bullets are unchanged: one-click vet-ready PDF health reports, medication reminders and weight tracking, free PWA.
- Nothing else touched.

**How it was verified:** grep on the branch confirms zero remaining "Official loader" occurrences in index.html; the `.pf-features` list renders the three remaining bullets intact.

**Needs Lucas's tap:** review + merge the PR on GitHub. GitHub Pages deploys from main after merge.

---

## HANDOFF: Payment-flow site-side fixes — dead #contact anchor + success.html copy

**2026-12-06 04:32 UTC / 2026-12-05 09:32 PM MST — TECHGURU-MUSE (subagent)**

**Why:** Lucas's Dec 5 payment-flow test (the first end-to-end test of the money path) found site-side breaks; he approved the repo-fixable ones ("Fix the site-side breaks now (PR)"). Recorded here for the record: PR #61 (name audit) was merged Dec 5 (main @ 45567f7) and the techguru-api Worker deployed the same day — the Worker strings flagged in the previous entry are live.

**What changed (branch `fix/payment-site-breaks`, from main @ 3f15fa6 — the PR #62/#63 index/products changes were reconciled in as the base, so nothing of theirs is reverted):**
- Dead `#contact` anchor — the homepage has NO contact section: the legacy contact form was replaced (2026-10-31) by the booking section (`<section class="bw" id="booking">`, "Book a Free Call"), which is the site's contact destination (the homepage's own nav links there as "Book a Call"). Two-part root fix: (1) all 14 internal links that targeted `#contact` — headers/footers on products, review-rocket, estimate-closer, success (including its "Need Help?" button), free-guides, the three guides, and review-rocket-privacy — repointed to `#booking`, keeping each link's existing URL form; (2) a one-line `id="contact"` alias anchor (with an explanatory comment) added immediately before the booking section in `index.html`, so external/bookmarked `/#contact` URLs also land on the booking section instead of the top of the page.
- `success.html` — steps rewritten product-neutral and truthful for every buyer type: (1) Stripe emails the receipt; a license key, download, or setup instructions arrive by email from TECHGURU Studio; (2) follow the per-product activation/install instructions in that email — services and plans have nothing to install; (3) for project deposits and care plans, TECHGURU Studio reaches out within one business day to schedule the kickoff. Headline and the no-session fallback headline updated to match. Kept: the "Payment successful." headline, the order-reference behavior (shows only when `session_id` is in the URL), and both buttons. Removed: the Review Rocket-specific copy ("Install the extension", "watch the reviews roll in") and the blanket "delivery email with your download" promise.
- Files touched (11): `index.html`, `success.html`, `products.html`, `review-rocket.html`, `estimate-closer.html`, `review-rocket-privacy.html`, `free-guides.html`, `guides/ai-widget-guide.html`, `guides/pricing-guide.html`, `guides/website-checklist.html`, `HANDOFF.md`. No Stripe links or prices changed. `thank-you.html` deliberately untouched — its misuse as a post-payment landing is a Stripe-side redirect setting, not repo work.

**How it was verified:**
- Anchor-integrity sweep (all 16 HTML pages, 99 fragment links): before — 15 dangling, 14 of them the `#contact` links; after — ZERO `#contact` dangling. One pre-existing, unrelated dangling fragment remains: `terrascope-demo/index.html` → `#close` (an internal control inside the self-contained demo app; left untouched and flagged in the PR body).
- Headless Chromium against a local server: success.html desktop 1440 + mobile 390 with the new copy; success.html with a `session_id` (order-reference line renders); `index.html#contact` landing — measured: the alias anchor's document position equals the booking section's offsetTop exactly (15766px), and the screenshot shows "Book a Free Call"; plus spot renders of the index and products page tops. 0 page errors on all six renders. Screenshots: `~/workspace/your_files/payment-fixes-pr/`.
- Upload verified byte-for-byte: all 11 files read back from the remote branch and compared (size + checksum) against local.

**NOT fixed by this PR (Stripe-side / product work — also stated in the PR body):** Payment Link success redirects (products should land on success.html — no redirect is configured today, buyers stay on Stripe's confirmation page; deposits/Care Plan should land on a real payment-confirmation page instead of thank-you.html); Review Rocket Pro has no fulfillment mechanism at all; TerraScope activation remains unproven. Those need the Stripe connector reconnect and/or product builds — Lucas's calls.

**Needs Lucas's tap:** review + merge the PR on GitHub. GitHub Pages deploys from main after merge.
