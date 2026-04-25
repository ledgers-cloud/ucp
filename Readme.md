# Google Integration for LEDGERS

End-to-end implementation guide for:

1. Catalog sync from LEDGERS to Google Merchant Center (GMC)
2. Optional UCP checkout support on Google AI surfaces through `ucp-ledgers-adapter`

This document is intended for product, backend, and DevOps teams shipping this integration in phases.

---

## Table of Contents

- [Scope and Delivery Strategy](#scope-and-delivery-strategy)
- [Architecture Layers](#architecture-layers)
- [Terminology](#terminology)
- [End-to-End Flow](#end-to-end-flow)
- [Data Model (LEDGERS)](#data-model-ledgers)
- [Environment Variables](#environment-variables)
- [Current Repository State](#current-repository-state)
- [Implementation Backlog](#implementation-backlog)
- [Common Pitfalls](#common-pitfalls)
- [Quick Reference](#quick-reference)
- [Security Notes](#security-notes)

---

## Scope and Delivery Strategy

Catalog sync and UCP checkout are separate initiatives and should be shipped independently.

- **Phase 1 (Now):** Merchant Center OAuth + product catalog sync
- **Phase 2 (Later):** UCP checkout + Google Pay + order status sync

Do not block Phase 1 on UCP readiness.

---

## Architecture Layers

| Layer | Purpose | Lives In |
|---|---|---|
| LEDGERS catalog | Source of truth for products, price, GST, images | LEDGERS DB/APIs |
| Google Merchant Center (GMC) | Product + policy store per merchant (numeric Merchant ID) | `merchants.google.com` |
| Google Cloud project + credentials | OAuth client and API enablement | `console.cloud.google.com` |
| LEDGERS backends | OAuth callback, sync workers, optional UCP APIs | Laravel repo + this repo |

---

## Terminology

- **Merchant ID:** Numeric Google Merchant Center account ID (example: `5767510188`)
- **OAuth Client ID:** App identifier (`...apps.googleusercontent.com`)
- **OAuth Client Secret:** Server-only secret paired with the Client ID
- **Refresh token:** Long-lived credential used server-side to mint access tokens
- **Scopes:** Granted permissions (for sync, include `https://www.googleapis.com/auth/content`)
- **`bid`:** Internal LEDGERS business ID; integrations are stored per `bid`

---

## End-to-End Flow

### A) Merchant Setup (per business)

1. Merchant signs in with a Google account.
2. Merchant creates/connects Merchant Center account and shares/stores Merchant ID in LEDGERS.
3. Merchant completes business onboarding (shipping, returns, tax, GST-aware setup).
4. Merchant verifies and claims storefront domain.

> Note: Merchant account creation can be automated later via Merchant API (`accounts.createAndConfigure`) once partner requirements are met. Start with assisted manual onboarding.

### B) LEDGERS Google Cloud Setup (one-time, platform-owned)

1. Create a Google Cloud project (Ledgers-owned).
2. Enable required APIs:
   - Merchant API (or Content API for Shopping during migration period)
3. Configure OAuth consent screen:
   - Branding, privacy policy, terms
   - Scopes: `openid`, `email`, `https://www.googleapis.com/auth/content`
   - Complete verification if required
4. Create OAuth 2.0 Client (Web):
   - Authorized JS origins for all public environments
   - Authorized redirect URIs for exact callback URLs:
     - `https://indev.ledgers.cloud/catalog/manage-catalog`
     - production URL(s)
     - local dev URL(s)

> Common error: `redirect_uri_mismatch` means redirect URI in code does not exactly match Console config (scheme, host, path, slash).

### C) User Journey in LEDGERS UI

1. Merchant opens **Manage Catalog**.
2. Merchant clicks **Google sale**.
3. Browser navigates to Google OAuth authorize endpoint with:
   - `client_id`
   - `scope`
   - `redirect_uri`
   - `response_type=code`
   - `access_type=offline`
   - `prompt=consent`
   - `state` (CSRF)
4. Merchant selects account and grants consent.
5. Google redirects back to:
   - `https://indev.ledgers.cloud/catalog/manage-catalog?code=...&state=...`
6. Laravel callback handler:
   - validates `state`
   - exchanges `code` at `https://oauth2.googleapis.com/token`
   - receives `access_token`, `refresh_token`, `expires_in`, `id_token`
   - decodes `id_token` for `sub` and email
   - stores credentials per `bid`
7. UI displays connection status as **Connected**.

### D) Catalog Sync Worker (server-side)

For each connected `bid`:

1. Exchange `refresh_token` for fresh `access_token`.
2. Load latest LEDGERS catalog.
3. Map LEDGERS product into Google schema:
   - `offerId`, `title`, `description`
   - `price { value, currency=INR }`
   - `availability` (`in_stock`, `out_of_stock`)
   - `imageLink`, `additionalImageLinks`
   - `brand`, `gtin`/`mpn` (if available)
   - shipping/tax fields
   - India-specific HSN/GST attributes as required
4. Call Merchant/Content API for insert/update/delete by Merchant ID.
5. Persist product-level status (`synced`, `error`, `disapproved` + reason).

Recommended sync pattern:

- Event-driven sync on product CRUD
- Scheduled full reconciliation daily/weekly

### E) Optional Later: UCP Checkout

1. Publish `/.well-known/ucp-business-profile` with production merchant data.
2. Implement UCP checkout endpoints (create/update/complete session).
3. Complete Google Pay merchant onboarding.
4. Join UCP program/waitlist and complete approval.
5. Add order status webhook/sync support.

---

## Data Model (LEDGERS)

### `google_connections` (one row per connected business)

```text
id                         bigint pk
bid                        string / fk -> businesses.bid
google_sub                 string
google_email               string
merchant_center_id         string
scopes                     text
refresh_token_encrypted    text
access_token_cache         text (optional)
access_token_expires_at    timestamp
status                     enum(connected, disconnected, error)
last_error                 text
last_synced_at             timestamp
created_at                 timestamp
updated_at                 timestamp
```

### `google_product_sync` (optional)

```text
id
bid
ledgers_product_id
google_offer_id
last_status (synced | error | disapproved)
last_error
last_synced_at
```

---

## Environment Variables

### Laravel (`IN-Ledgers-Catalog`)

```dotenv
GOOGLE_OAUTH_CLIENT_ID=xxxxxxxxxxxx.apps.googleusercontent.com
GOOGLE_OAUTH_CLIENT_SECRET=GOCSPX-xxxxxxxxxxxxxxxx
GOOGLE_OAUTH_REDIRECT_URI=https://indev.ledgers.cloud/catalog/manage-catalog
GOOGLE_OAUTH_SCOPES="openid email https://www.googleapis.com/auth/content"
GOOGLE_MERCHANT_CENTER_ACCOUNT_ID=
```

### FastAPI (`ucp-ledgers-adapter`)

Existing:

```dotenv
LEDGERS_AUTH_TOKEN=...
DEFAULT_BUSINESS_NAME=Demo Ledgers
UCP_BASE_URL=https://your-domain
UCP_VERSION=2025-01-15
MERCHANT_CENTER_ID=...
```

Recommended for sync worker:

```dotenv
GOOGLE_OAUTH_CLIENT_ID=...
GOOGLE_OAUTH_CLIENT_SECRET=...
GOOGLE_TOKEN_ENDPOINT=https://oauth2.googleapis.com/token
GOOGLE_MERCHANT_API_BASE=https://merchantapi.googleapis.com
```

---

## Current Repository State

- `IN-Ledgers-Catalog/src/views/Catalog/manage-catalog.blade.php`
  - Adds **Google sale** button in catalog card header
  - Builds OAuth URL from `GOOGLE_OAUTH_CLIENT_ID` and `GOOGLE_OAUTH_REDIRECT_URI`
  - Uses `content openid email` scopes
  - Keeps redirect URI pinned to avoid `redirect_uri_mismatch` due to URL drift
- `ucp-ledgers-adapter/main.py`
  - UCP profile + checkout endpoints scaffolded
  - Catalog sync not yet implemented

---

## Implementation Backlog

### Catalog Sync (priority)

- [ ] Add redirect URI + `content` scope in Google Cloud consent configuration
- [ ] Rotate any previously exposed client secret
- [ ] Implement Laravel OAuth callback handler on `/catalog/manage-catalog`
- [ ] Add DB migration for `google_connections` (and optionally `google_product_sync`)
- [ ] Build product mapper: LEDGERS schema -> Google schema
- [ ] Add background jobs/cron for push + reconciliation
- [ ] Add UI state: connected/disconnected, last sync, per-product errors, disconnect action

### UCP (later)

- [ ] Configure production domain + TLS for UCP well-known profile
- [ ] Update UCP profile values with real business data
- [ ] Complete Google Pay merchant onboarding
- [ ] Join UCP approval flow
- [ ] Add order status webhook/sync

---

## Common Pitfalls

- `redirect_uri_mismatch`: callback URI must match Google Console exactly
- Consent screen only shows email scope: `content` scope missing from request/config
- Client secret leaked in frontend templates/scripts: secrets must stay server-side
- Multi-business account model ignored: one Google account can manage multiple businesses; persist per `bid`
- Attempting full automation too early: start manual onboarding, then automate with partner setup

---

## Quick Reference

| Item | Purpose |
|---|---|
| Merchant ID (numeric) | Identifies merchant in Merchant Center |
| OAuth Client ID | Identifies LEDGERS app to Google |
| OAuth Client Secret | Server-side token exchange secret |
| Refresh Token | Long-lived credential for backend sync |
| `content` Scope | Permission to manage product data |
| UCP Profile | Declares checkout capability for UCP path |

---

## Security Notes

- Never expose `GOOGLE_OAUTH_CLIENT_SECRET` in Blade, JS bundles, or client apps.
- Store refresh tokens encrypted at rest.
- Bind integration state to `bid` and validate authorization boundaries for all sync operations.
- Rotate Google OAuth client secret immediately if exposure is suspected.
