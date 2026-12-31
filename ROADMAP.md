# Roadmap — El Corazón como Portal

This roadmap outlines the evolution of the `corazoncp` ecosystem through evidence-gated vertical slices, aligned with [Organization Project `#1`](https://github.com/orgs/corazoncp/projects/1).

---

## Current Direction

Deliver evidence-gated vertical slices on `elcorazoncomoportal.com` (`corazoncp-landing` on Cloudflare Pages): close Azu's review of Spanish `v1.2`, prepare 5-route bilingual `v1.3`, and ship the zero-gateway-fee `v2.0` serverless transfer/receipt checkout + Telegram verification + Zoom provisioning MVP ahead of the Wednesday, January 27, 2027 group-class restart.

---

## Near Term

### `v1.2-spanish-polish-and-group-classes` (`due 2027-01-03`) `[IN REVIEW · PRs #25–#27]`

All three PRs are verified (`/code-review` Ready, `/verify` PASS, CI green) and held unmerged awaiting Azu's feedback:

- [ ] **Issue `#21` (PR `#25`) — `/volver-a-ti/` Polish & Dec 24 Bio**
  - Streamline Hero fold split (moving extended intro to `#camino`), tighten `#obsequios` shelf contrast and hover polish.
  - Replace bio photo with vertical turban portrait (`seva-surpreet-turban.webp`), apply Dec 24 ES bio (`ofrezco` for `Barras de Access®`), and rename the third credential badge to `Enfoque Oida`.
- [ ] **Issue `#22` (PR `#26`) — Dedicated `/clases-grupales/` Static Route**
  - Add 5th static content route `/clases-grupales/` (Jan 27, 2027 restart, `#mas-info`/`#precios`/`#contraindicaciones`, 3 pricing tiers: Colombia, Internacional, Estudiantes; 7 medical contraindications).
  - Route `/kundalini/` Card 2 in-tab to `/clases-grupales/` and reserve `data-checkout-tier`/`data-checkout-hook` seams for `v2.0`.
- [ ] **Issue `#1` (PR `#27`) — Static `/` `#acerca`, `#filosofia`, `#contacto` & Launch QA (Slice 4)**
  - Narrowed to 100% static scope: solo portrait (`seva-surpreet-portrait.webp`), deletion of unconsented `namaste-bio.webp`, Dec 24 ES bio, `#filosofia`/`#contacto` WCAG AAA contrast fixes, and inline Simple Icons directory.
  - Deferred async *Contacto Consciente* endpoint (`functions/api/contact.ts`) moved out of static Slice 4 into `v2.0` / Phase C.2.

### `v1.3-bilingual-es-en` (`due 2027-01-11`) `[BACKLOG · WAITS FOR v1.2 MERGE]`

- [ ] **Issue `#3` (Slice 5) — 5-Route Bilingual (ES/EN) Localization**
  - Multi-page static `/en/` routing across all 5 content routes (`/en/`, `/en/kundalini/`, `/en/volver-a-ti/`, `/en/clases-grupales/`, `/en/descargo/`).
  - Accessible header `[ ES | EN ]` toggle linking reciprocal route pairs with clear active state.
  - Reciprocal `hreflang="es"` / `hreflang="en"` alternates, English OpenGraph/Schema.org metadata, and localized English WhatsApp deep links.
  - Dec 24 English bio enforcing `offer`/`provide` (not `facilitate`) strictly for `Access Bars®`, plus structural parity tests across all 5 pairs.

### `v2.0-serverless-booking-payments-mvp` (`due 2027-01-21`, ahead of Jan 27 restart) `[ACTIVE / NEXT]`

- [ ] **Issue `#23` — Serverless Transfer Checkout, Telegram Verification & Zoom Provisioning MVP**
  - **Architecture:** Cloudflare Pages Functions (`elcorazoncomoportal.com/api/...`) + Cloudflare D1 (SQLite `payment_pending → confirmed | rejected`, pack/class credits, Zoom registrant IDs) + private Cloudflare R2 (`JPG/PNG/WEBP/PDF <= 8 MB`, 30–90 day auto-expiry) + Telegram Bot 1-tap verification (`[✅ Confirmar pago]` / `[❌ Rechazar]` strictly locked to Azu's Telegram user ID + secret webhook token) + Zoom Server-to-Server OAuth (ported from `zoom-sched-poc/` to Worker TypeScript) + transactional confirmation email (Zoom join link + `.ics`).
  - **Privacy invariant:** Payment channel details — Colombia (`Bre-B` incl. Bancolombia/Colpatria, `Nequi`) and International (`Wise`, `ARQ`, `PayPal` personal, `Ko-fi`) — live strictly in private Worker env/secrets and R2, never in public HTML or Git.
  - **MVP scope:** Wednesday group classes (drop-in, 5-class pack, Student ID/receipt flow) and *Volver a ti* enrollment (gated behind `/descargo/`). Optional shared reuse of D1 + Telegram foundation for `functions/api/contact.ts` if schedule permits.

---

## Medium Term

### Phase C.2 — Live 1:1 Calendar & Timezone Automation (`#24`, post-Jan 21) `[BACKLOG]`

- [ ] **Issue `#24` — Live 1:1 Scheduling & Timezone Picker**
  - Google Calendar live free/busy availability lookup for 1:1 sessions.
  - Client-side timezone detection/picker replacing static `hora Colombia` booking copy.
  - Automatic event creation, reschedule, and cancellation sync with Zoom meeting links.
  - Standalone `functions/api/contact.ts` if not folded into `v2.0`.

### `v2-production-deployment` (`#2`) `[BACKLOG]`

- [ ] **Issue `#2` — Edge Security Headers, SEO/AEO Metadata & Analytics**
  - Edge security header hardening (`public/_headers`), `sitemap.xml`, validated Schema.org JSON-LD (`LocalBusiness` / `HealthAndBeautyBusiness`), social preview validation, and GA4/GTM conversion hooks.

---

## Future / Exploratory

### Slice 6 — Outcome-First Testimonials & Deep Process Definitions `[BACKLOG · POST-LAUNCH]`

- [ ] **Prerequisite:** Azu completes Oidaterapia thesis and *laboratorio interior* strategic formulation.
- [ ] **Outcome-Based Testimonials:** Dedicated editorial testimonial section highlighting concrete, tangible client outcomes (no generic praise).
- [ ] **Deepened Process Definitions:** Update modalities with Azu's evolved therapeutic framework.

### Low-Ticket Digital Products `[EXPLORATORY]`

- [ ] Reference architecture: [`docs/specs/low-ticket-digital-products.md`](./docs/specs/low-ticket-digital-products.md) — Instagram/ManyChat-driven digital bundles (Wompi / Mercado Pago + Cloudflare Functions + D1 + R2/Bunny Stream + Brevo).

---

## Completed

### Milestone 0: Workspace & Ecosystem Foundation `[DONE]`

- [x] Provision sovereign Gitea organization `corazoncp` and GitHub mirror org `corazoncp`.
- [x] Provision `.profile` on Gitea mirrored to `.github` on GitHub.
- [x] Configure automated push mirroring with sync on commit.
- [x] Establish root container workspace (`~/Projects/active/corazoncp`).
- [x] Scaffold initial repository guidelines (`AGENTS.md`, `.gitignore`, `ROADMAP.md`).

### `v1.0`: Public Landing Page Core (`Slices 0–3`) `[DONE · LEGACY MILESTONE v1-public-landing CLOSED]`

- [x] **Slice 0: Product Brief & Content Hierarchy**
  - Synthesize client input, questionnaire responses, and brand flyer.
  - Establish confirmed facts vs. open assumptions in `landing-page-brief.md`.
  - Codify visual canvas, layout specifications, and design tokens in `visual-canvas-and-layout.md`.
- [x] **Slice 1: Structure & Toolchain Scaffold**
  - Initialize project with Vite+ (`vp`) unified toolchain and Biome linter/formatter.
  - Configure Tailwind CSS v4 design tokens and Google typography.
  - Lay out 6-section document skeleton with navigation anchor links.
- [x] **Slice 2: Hero & Multi-Touch WhatsApp Flow**
  - Implement dual-modality eyebrow badge (`ACOMPAÑAMIENTO CONSCIENTE · VALLEDUPAR & ONLINE`).
  - Ground Hero narrative around autopilot, mental chatter, nervous system fatigue, and opening the heart.
  - Implement persistent floating WhatsApp action button with ≥ 48px touch target and SVG icon.
  - Enforce strict phone number isolation (`+57 321 542 8972`) and automated seam test suite (`node:test`).
  - Decouple CI quality gate and delegate CD to Cloudflare Pages ([ADR-0001](./docs/adr/0001-decouple-ci-quality-gates-and-delegate-cd-to-cloudflare-pages.md)). Connect custom domain `elcorazoncomoportal.com`.
- [x] **Slice 3: 5-Card Service Catalog, Brand Tokens, Complementary Paths & Facebook Channel** `[DONE · LEGACY GITEA PR #15 MERGED]`
  - Transcode client raw photos (`.CR3`, `.CR2`, `.HEIC`) to web-optimized `.webp` assets (≤ 150 KB) in `landing/public/img/`.
  - Implement approved 5-card catalog sequence in balanced 3 + 2 centered grid (Oidaterapia → Kundalini → Barras de Access® → Procesos de Cuerpo → Meditaciones Personalizadas) with official Access Consciousness® trademark and link.
  - Configure typography stack (`Playfair Display`, `Cormorant Garamond`, `Raleway`) and color tokens (`Porcelain Mist` `#F4F1EA`, `Gris Oscuro` `#303030`).
  - Implement Hero polish, asymmetric 65/35 Section 04 Complementary Paths (`EXPLORA OTROS ESPACIOS`), Facebook Fanpage channel integration in footer, and individual contextual WhatsApp CTAs per card.
  - Reconcile Nov 6–8 client audio review: re-cropped Barras de Access® photo (`IMG_0455.HEIC`), leveled bio photo horizon (*later superseded by solo portrait in `v1.2` PR `#27`*), and corrected Valledupar postal code to `200001`.

### `v1.1-kundalini-volver-a-ti` (`#4`–`#7`, `#11`–`#15`, PR `#10` merged `2026-12-26`) `[DONE · MILESTONE CLOSED]`

- [x] Add `/kundalini/`, `/volver-a-ti/`, `/descargo/`, and `404.html` static routes with shared build-time partials (`header.html`, `footer.html`, `whatsapp-fab.html`) and `#inscripcion` disclaimer gate (`volver-a-ti.js`).
- [x] Self-host `latin` `.woff2` fonts (`public/fonts/` + `@font-face` in `src/style.css`), add `twitter:card`, explicit image dimensions, and `@view-transition` under `prefers-reduced-motion: no-preference`.
- [x] Apply WCAG AA contrast/accessibility foundations (`<main id="main">` skip link, `bg-ivory/95` sticky header, `--color-gold: #7d5d28`, `bg-[#146c3c]` FAB).
- [x] Deliver `/volver-a-ti/` UX polish: hero mobile-first order, pull-quote, 2-col checklist, sequential `01–06` timeline, accessible 4-tab explorer with `hidden="until-found"`/`beforematch`, Programa 2 highlight + grouped inclusions, 5+7 contraindications split, arched `/img/azu-hero.jpg` bio, shared `#obsequios` editorial companion shelf, and active hybrid Wednesday group-class Card 2.
