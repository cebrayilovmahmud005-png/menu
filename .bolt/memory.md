# Project memory

## Product intent & audience

- MenuFlow: QR Menu SaaS (Django templates, not Next.js). Roles: platform super-admin, restaurant owners; diners view public menu at `/menu/<restaurant-slug>/`.
- Migrated project; standing directive is to **continue, not rebuild** — preserve files, URLs, models, auth, working functionality; minimal diffs; token-efficient batches.
- Now being upgraded into a premium international SaaS (Stripe/Linear/Framer/Vercel inspiration). Priority order: preserve functionality → full AZ/EN/RU i18n → translate customer menu + restaurant content → premium design.
- Dashboards/auth were previously frozen, but current directive modernizes admin + owner dashboards too.

## Brand personality & voice

- Premium, elegant, sophisticated restaurant aesthetic for public menu; clean modern SaaS tone for admin/owner panels; international product feel.

## Visual design & UX direction

- Brand palette (user-specified, applied by remapping existing Tailwind tokens): primary #167D83, secondary #20A39E, dark #172A2B, bg #F7F9F8, surface #FFFFFF, text #182526, muted #788687, border #E7ECEB, success #16A36A, warning #E5A23B, error #DC5B5B. Fonts: Inter/Manrope/Plus Jakarta Sans. Lucide icons consistently.
- Avoid: generic Bootstrap look, excessive rounded cards, clutter, unnecessary gradients, repetitive layouts. Prefer subtle shadows, consistent radii, smooth transitions.
- Admin/owner: Django templates + Tailwind CDN, sidebar-shell layout. Modernization (searchable tables, stat cards, filters, status indicators) is partially done — visual redesign incomplete.
- Public menu (magazine-style, must look different from dashboards): hero with blurred cover backdrop, logo/monogram, serif **Fraunces** headings, glassy contact card (Maps link, phone, email), category tags, sticky pill category nav with scroll-spy, dish cards with lazy photos + hover zoom, dish modal (X/backdrop/Escape close), client-side live search with no-results empty state, skeleton shimmer, back-to-top, mobile-first. Single-category filtering preserved.
- Language switcher: globe/Languages icon dropdown with 🇦🇿/🇬🇧/🇷🇺 flags + checkmark on current; present in site nav, both dashboards, and customer QR menu; `<details>`-based, works desktop/mobile.
- Beautiful designed empty state when a restaurant has no menu.

## Decisions, constraints & rationale

- Stack: Django 5.2, SQLite, Pillow + qrcode. Apps: `accounts`, `restaurants`, `menus`, `dashboard`. Models: Restaurant, Profile, Category, MenuItem — slug auto-dedup, tenant-isolation guards.
- i18n (mandatory): AZ default, EN + RU supported via Django i18n + locale middleware. Localized model fields (AZ/EN/RU) for category names/descriptions, item names/descriptions, and restaurant name — safe migration applied, existing data intact. Missing translations fall back to Azerbaijani/base content. `display_name`/display fields computed in views; templates must use these (a bug where dish names rendered empty was fixed).
- Filled AZ/RU catalogs (85+ strings each); dashboard/owner/login templates wrapped in `{% trans %}` (watch `{% load i18n %}` placement after `{% extends %}`). AZ/RU catalogs were previously all-empty — root cause of untranslated UI.
- Public menu language switcher must persist per user while navigating.
- Security posture (test-verified): tenant isolation → 404 on cross-tenant, admin-only fields not forgeable, POST + CSRF for state changes, QR codes encode per-restaurant slugs. Production: env-required secret key, HSTS/SSL redirect, security headers, HttpOnly cookies; no hardcoded secrets anywhere (including demo creds — keep them out of memory).
- Subscription expiry sweep flips `paid` → `expired` past `subscription_end` on page loads. 2 MB image upload limit with friendly validation.
- Tests: 30 passing (one harmless static-folder warning); run tests after each major change.
- Demo restaurant seeded with realistic menu + food photography; placeholder items untouched. Template base outputs both `body` and `content` blocks.
- Smallest possible diff; no destructive migrations; never claim a feature works without testing.

## Open questions & assumptions

- Remaining work: dashboard visual redesign (sidebar/stat cards/searchable tables polish); gettext-wrapping view-level flash messages (Python strings); deeper landing-page copy/catalog pass via `makemessages`.
- Image content-type validation (beyond size) proposed as future work.
- Tailwind CDN should eventually become a compiled build.
- Production deploy strategy undiscussed; migrations must run before launch. Env vars: `DJANGO_DEBUG`, `DJANGO_SECRET_KEY`, `DJANGO_ALLOWED_HOSTS`, optional `DJANGO_HSTS_SECONDS`, `DJANGO_SECURE_SSL_REDIRECT`.
- Product variations/ingredients/allergens not in models — modal shows image, description, price only. Dynamic per-restaurant theming possible but unconfirmed in models.
- Expiry check runs on page loads, not cron — may need a scheduled task at scale.
- `restaurants/views.py` stub unused; empty test stubs may remain. Pricing/FAQ/contact landing sections exist per spec but content coverage in catalogs should be re-verified.