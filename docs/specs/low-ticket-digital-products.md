# Low-Ticket Digital Products — High-Level Architecture Spec

**Status:** Exploratory / Reference (post-Milestone 1)  
**Companion (Azu-facing):** `drive/01-comunicacion/ideas/productos-digitales-y-low-ticket.md`

---

## 1. Goal

Enable sales of low-ticket digital bundles (e.g., `US$27` video + PDF packages) driven from Instagram/ManyChat, supporting **Colombia + international payments**, **private video/file delivery** (avoiding YouTube Content ID scans), and **automated buyer emails**, without building a full LMS on day one.

---

## 2. High-Level Request & Delivery Flow

```mermaid
flowchart LR
    IG["Instagram / ManyChat"] --> LP["Sales Landing (Cloudflare Pages)"]
    LP --> PG["Checkout (Wompi / Mercado Pago)"]
    PG -- "Payment Webhook" --> FN["Cloudflare Function (Verify + Idempotency)"]
    FN --> D1[("Cloudflare D1\n(Orders & Tokens)")]
    FN --> BR["Brevo API\n(Delivery Email + Buyer List)"]
    BR --> BUYER["Buyer Magic Link"]
    BUYER --> FN
    FN -- "Signed Short-Lived URL" --> R2["Private Media (Cloudflare R2 / Bunny Stream)"]
```

---

## 3. Component Responsibilities

| Component | Role | Why |
| --- | --- | --- |
| **Cloudflare Pages** | Branded sales landing page | Fast edge hosting, full design control, clean ManyChat destination. |
| **Wompi / Mercado Pago** | Colombia (PSE, Nequi, cards) + international card checkout | Handles local + international payments without requiring a US Stripe entity. |
| **Cloudflare Functions** | Webhook receiver + signed-link generator | Verifies payment signatures, records orders idempotently, and mints access tokens. |
| **Cloudflare D1** | Lightweight order & entitlement store | Tracks `order_id`, `email`, `product_slug`, `status`, and magic-link tokens. |
| **Cloudflare R2 / Bunny Stream** | Private video & PDF storage | Zero-egress storage (R2) or domain-locked HLS video (Bunny) without YouTube Content ID scans. |
| **Brevo** | Transactional delivery + buyer mailing list | Handles SPF/DKIM/DMARC deliverability and future follow-up sequences. |

---

## 4. Key Architectural Invariants

1. **Never stream video through a Cloudflare Function:** Functions only verify the buyer's token and redirect/return a short-lived signed URL directly to R2/Bunny.
2. **Idempotent webhook handling:** Payment webhooks must deduplicate on `transaction_id` in D1 so retries never send duplicate emails.
3. **Passwordless low-ticket delivery:** Use signed magic links instead of user accounts/passwords for single bundles.
4. **Defer 8-week LMS features to Phase 2:** Weekly drip schedules (`Workers Cron`), cohort sessions, and full buyer portals wait until low-ticket demand is validated.
