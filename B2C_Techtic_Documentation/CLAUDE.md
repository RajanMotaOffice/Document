# CLAUDE.md — Project Reference

Entry point for Claude (and future-me) working in this repo. Read this first; follow links into [docs/](docs/) for depth.

## What this project is

A **B2C multivendor jewellery marketplace** built on **Magento 2.4.6 Community Edition** for the Indian market. Sellers register, get admin-approved, list jewellery products, and receive payouts via an in-platform wallet. Customers browse across sellers, check out in a single page, pay via Razorpay, and track shipments through Shiprocket. The platform layers on custom Indian-market features — PAN-card capture above tax thresholds, **Digital Gold** (buy/sell digital gold backed by an external gold API), and **Gold Harvesting** (monthly installment subscriptions towards gold purchases).

## Tech stack at a glance

| Layer | Technology |
|---|---|
| Platform | Magento 2.4.6 Community Edition (PHP ~8.1, MySQL/MariaDB) |
| Frontend theme | Smartwave Porto + porto_child (LESS/jQuery/KnockoutJS — NOT Hyva) |
| Multivendor | Webkul Marketplace suite (Marketplace, Walletsystem, MpRmaSystem, Helpdesk, Mpmembership, MpSellerGroup, Mpreportsystem, MpExpectedDeliveryDate, VendorDropship, OneStepCheckout) |
| Custom modules | 18 modules under [app/code/Techtic/](app/code/Techtic/) |
| Payments | Razorpay (razorpay/magento ^4.1) |
| Shipping | Shiprocket (Magecurious_Shiprocket) |
| SMS/OTP | Twilio + MSG91 (Magecomp_Mobileloginpro stack + Meetanshi_Bulksms) |
| Email | Magetop_Smtp (supports Amazon SES) |
| Cloud | AWS SDK present (aws/aws-sdk-php ^3.337) — used for S3/SES |
| Search & Nav | Amasty Shopby (layered nav, brand, SEO), Smartwave Megamenu |
| Content | Magefan_Blog, Mageprince_Faq, Amasty_Storelocator, Magezon_Builder |
| Loyalty | MageWorx RewardPoints, Amasty GiftCard, Plumrocket Advanced Reviews |

> **Note on Hyva:** Two modules exist under [app/code/Hyva/](app/code/Hyva/) (MagedelightSpecialPromo, MagedelightSubscribenow). These are **compatibility shims**, not a Hyva theme. The active storefront theme is `Smartwave/porto_child`.

## Repository layout (Magento conventions)

```
app/code/<Vendor>/<Module>/     # All custom + 3rd-party module code
app/design/frontend/            # Storefront theme (Smartwave/porto_child is active)
app/etc/                        # Global Magento config (env.php, config.php)
lib/internal/Magento/Framework/ # Magento framework
pub/                            # Web document root (index.php, static/, media/)
var/                            # Cache, logs, generated files (never commit)
vendor/                         # Composer packages (magento/*, etc.)
docs/                           # Project documentation (this folder)
bin/magento                     # Magento CLI — used for cache, indexers, cron, deploy
```

## Where things live — quick map

| You want to... | Look here |
|---|---|
| Understand a feature's flow | [docs/flows.md](docs/flows.md) |
| Find what a Techtic module does | [docs/modules-custom.md](docs/modules-custom.md) |
| Find what a 3rd-party module does | [docs/modules-thirdparty.md](docs/modules-thirdparty.md) |
| Understand Magento 2 conventions (DI, events, plugins) | [docs/architecture.md](docs/architecture.md) |
| Find API keys, endpoints, payment/shipping config | [docs/integrations.md](docs/integrations.md) |
| Run/rebuild the project locally | [docs/dev-setup.md](docs/dev-setup.md) |
| Add a new admin route | Create `etc/adminhtml/routes.xml` — see [app/code/Techtic/Inquiry/etc/adminhtml/routes.xml](app/code/Techtic/Inquiry/etc/adminhtml/routes.xml) |
| Add a new frontend route | Create `etc/frontend/routes.xml` — see [app/code/Techtic/DigitalGold/etc/frontend/routes.xml](app/code/Techtic/DigitalGold/etc/frontend/routes.xml) |
| Hook into order placement | Observe `checkout_submit_all_after` — see [Webkul/Marketplace/Observer/SalesOrderPlaceAfterObserver.php](app/code/Webkul/Marketplace/Observer/SalesOrderPlaceAfterObserver.php) |

## Critical Magento conventions (don't skip)

Before touching code, understand these — much of the behavior is **not discoverable from PHP alone**:

1. **Dependency Injection (DI) via `etc/di.xml`** — classes are wired through `<preference>` and `<type>` nodes. A `<preference for="X" type="Y">` means "when X is requested, return Y." A `<type name="X"><plugin .../></type>` adds an **interceptor** (before/around/after methods) to X.
2. **Events & Observers via `etc/events.xml`** — Magento dispatches named events (`checkout_submit_all_after`, `customer_register_success`, etc.) and modules subscribe to them. Grep `events.xml` to trace side-effects.
3. **Layout XML in `etc/view/frontend/layout/` and theme `<Vendor>_<Module>/layout/`** — UI is assembled from XML, not directly from templates. `_child` theme overrides the parent.
4. **Admin menu via `etc/adminhtml/menu.xml`** — admin nav is declarative. To find what an admin does, read these.
5. **DB schema via `etc/db_schema.xml`** — declarative schema (since 2.3); don't write raw migrations.
6. **Areas** — `frontend` (storefront), `adminhtml` (admin), `webapi_rest`/`webapi_soap` (APIs), `crontab` (scheduled). Config under `etc/<area>/` applies only to that area.
7. **Cache + codegen** — after changing `di.xml`, `events.xml`, or any XML config, **`bin/magento cache:flush && bin/magento setup:di:compile`** is usually needed. See [docs/dev-setup.md](docs/dev-setup.md).

## Gotchas specific to this project

- **DigitalGold calls a dev/staging URL** (`https://igmb2cdev.ettesting.com/digital-gold-api/`) hardcoded in controllers and blocks. Before prod, this must move to config. See [app/code/Techtic/DigitalGold/Controller/Order/Buy.php](app/code/Techtic/DigitalGold/Controller/Order/Buy.php).
- **Techtic_RmaFix** exists specifically to patch [Webkul_MpRmaSystem](app/code/Webkul/MpRmaSystem/) — do not "simplify away" its plugins.
- **Techtic_OrderTotals** recalculates `grand_total` via an `afterGetTotals` plugin because of a discrepancy in the stack — removing it will break totals on the order view page.
- **PanCard threshold** lives in admin config path `pancard_limit/fields/pancard_amount`; above that amount the PAN field becomes required at checkout (Indian tax rule).
- **Smartwave Porto is the active theme** — any frontend change should go in `app/design/frontend/Smartwave/porto_child/` (the child theme), not the base.
- **Composer private repos** — [composer.json](composer.json) pulls from `composer.amasty.com` and `repo.magento.com`. Credentials go in [auth.json](auth.json) (not committed).

## Working principles for Claude in this repo

- **Trace via XML first, PHP second.** When a controller/method isn't doing what you expect, check `di.xml` for a plugin and `events.xml` for an observer before editing the class.
- **Prefer plugins over preferences.** Overriding a class via `<preference>` blocks other modules from doing the same. A plugin composes.
- **Never edit `vendor/`.** Changes belong in `app/code/`. Techtic modules already demonstrate the override pattern.
- **Don't edit the base Porto theme.** Put overrides in `porto_child`.
- **Flush caches after every XML change** — Magento will silently serve stale config otherwise.

## Quick reference — key modules at a glance

- **Core business logic:** [Techtic_DigitalGold](app/code/Techtic/DigitalGold/) and [Techtic_GoldHarvesting](app/code/Techtic/GoldHarvesting/) — the two features that make this more than a generic marketplace.
- **Marketplace backbone:** [Webkul_Marketplace](app/code/Webkul/Marketplace/) + [Webkul_Walletsystem](app/code/Webkul/Walletsystem/).
- **Checkout:** [Webkul_OneStepCheckout](app/code/Webkul/OneStepCheckout/) with [Techtic_PanCard](app/code/Techtic/PanCard/) and [Techtic_OrderTotals](app/code/Techtic/OrderTotals/) layered on top.
- **Support:** [Webkul_Helpdesk](app/code/Webkul/Helpdesk/) (ticketing) and [Techtic_Inquiry](app/code/Techtic/Inquiry/) (lightweight lead capture).
- **Returns:** [Webkul_MpRmaSystem](app/code/Webkul/MpRmaSystem/) with [Techtic_RmaFix](app/code/Techtic/RmaFix/) patches.

See [docs/modules-custom.md](docs/modules-custom.md) and [docs/modules-thirdparty.md](docs/modules-thirdparty.md) for every module.
