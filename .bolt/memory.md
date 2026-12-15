# Project memory

## Product intent & audience

- QR Menu SaaS: restaurants get a digital menu via QR code; roles: platform super-admin, restaurant owners; diners view public menu at `/menu/<restaurant-slug>/`.
- Migrated project; standing directive is to **continue, not rebuild** — preserve files, UI, architecture, working functionality; minimal diffs. Focus has shifted to the **customer-facing menu experience**; dashboards/auth are frozen (no redesigns, no new pages unless required).

## Brand personality & voice

- Premium, elegant, sophisticated restaurant aesthetic for the public menu; clean practical SaaS tone for admin/owner panels.

## Visual design & UX direction

- Admin/owner panels: Django templates, Tailwind CDN, Inter font, emerald brand palette, sidebar-shell layout; untouched by design work.
- Public menu (redesigned, magazine-style premium feel): hero with blurred cover-image backdrop, logo or monogram, elegant serif typeface **Fraunces** for headings, gold accent pricing, glassy contact card (tappable Google Maps address, phone, email), category tags.
- Sticky horizontal-scroll pill category nav with scroll-spy active highlighting and smooth scroll; empty categories hidden.
- Dish cards: large lazy-loaded photos with hover zoom, serif names, two-line description previews. Dish detail = modal (photo, full description, price); closes via X, backdrop, Escape.
- Mobile-first polish: entrance animations, skeleton shimmer styles, back-to-top button, no horizontal overflow, comfortable touch targets.
- Beautiful designed empty state when a restaurant has no menu.
- Public menu views support single-category filtering (existing behavior preserved).

## Decisions, constraints & rationale

- Stack: Django 5.2, SQLite, Pillow + qrcode. Apps: `accounts`, `restaurants`, `menus`, `dashboard`. Models: Restaurant, Profile (owner↔restaurant), Category, MenuItem — slug auto-dedup, tenant-isolation guards.
- Customer menu redesign touched only the public menu template/views — no model, URL, dashboard, or auth changes.
- Security posture (test-verified): owner views filter by own restaurant; cross-tenant access → 404; admin-only fields not settable via forged forms; POST for state changes; CSRF enforced; QR codes encode per-restaurant slugs.
- Production hardening: secret key required from env in production, HSTS/SSL redirect, security headers, HttpOnly cookies. No hardcoded secrets.
- Subscription expiry: sweep flips `paid` → `expired` past `subscription_end` (runs on page loads; no data deleted).
- Uploads: 2 MB limit on images with friendly validation message.
- Tests: 30 passing (auth, redirects, tenant isolation, admin-only fields, public visibility, slug uniqueness, expiry). Convention: run tests after each major change — verified passing after menu redesign.
- Demo restaurant seeded with realistic menu (Caesar Salad, Beef Burger, Grilled Salmon, Truffle Mushroom Pizza, Mushroom Soup, Chocolate Fondant, Lemonade, Strawberry Mojito) with food photography; pre-existing placeholder items left untouched. Demo credentials stored outside memory.
- Template block convention: base outputs both `body` and `content` blocks (fixed previously blank auth pages).
- Smallest possible diff; no destructive migrations/data deletion; never claim a feature works without testing.

## Open questions & assumptions

- Image content-type validation (beyond size) proposed as future work.
- Tailwind CDN should eventually become a compiled build.
- Production DB/deploy strategy undiscussed; migrations must run on production before launch. Required env vars: `DJANGO_DEBUG`, `DJANGO_SECRET_KEY`, `DJANGO_ALLOWED_HOSTS`, optional `DJANGO_HSTS_SECONDS`, `DJANGO_SECURE_SSL_REDIRECT`.
- Restaurant theme/color settings: not confirmed to exist in models; current design uses fixed premium defaults. Dynamic per-restaurant theming is a possible enhancement.
- Product variations/ingredients/allergens fields not confirmed in models — modal currently shows image, description, price only.
- Expiry check runs on page loads, not cron — may need a scheduled task at scale.
- `restaurants/views.py` stub unused; empty test stubs may remain.