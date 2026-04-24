# Architecture

A practical primer on how this Magento 2.4.6 app is structured, with callouts specific to this jewellery marketplace. Assumes you know generic MVC but not Magento 2.

## Layered view

```
┌──────────────────────────────────────────────────────┐
│  Theme: Smartwave/porto_child                        │  HTML/LESS/JS
│  ← overrides → Smartwave/porto (parent)              │  (UI only)
├──────────────────────────────────────────────────────┤
│  Custom modules (app/code/Techtic/*)                 │
│  + Webkul marketplace suite                          │  Business logic
│  + 3rd-party modules (Amasty, MageWorx, Plumrocket…) │  PHP + XML
├──────────────────────────────────────────────────────┤
│  Magento 2.4.6 Community Edition                     │
│  (vendor/magento/*, lib/internal/Magento/Framework)  │  Framework
├──────────────────────────────────────────────────────┤
│  PHP 8.1 + MySQL/MariaDB + Redis (optional)          │  Runtime
└──────────────────────────────────────────────────────┘
```

## The four pillars of Magento 2 you must understand

If you don't understand these, you'll waste time reading PHP that isn't actually running.

### 1. Dependency Injection (DI) — `etc/di.xml`

Magento builds every object via a DI container. Classes never `new` their dependencies; they're injected via constructor. Two patterns you'll see everywhere:

**Preferences** — swap one class for another globally:
```xml
<preference for="Webkul\Walletsystem\Api\WalletsystemResolverInterface"
            type="Techtic\CustomApi\Model\Resolver\Walletsystem\CustomResolver" />
```
Every time code asks for `WalletsystemResolverInterface`, the container returns `CustomResolver`. Only **one** preference can win per interface — the last-loaded module wins, which is brittle.

**Plugins (interceptors)** — wrap a method with `before`/`around`/`after`:
```xml
<type name="Magento\Sales\Block\Order\Totals">
    <plugin name="techtic_order_totals_fix"
            type="Techtic\OrderTotals\Plugin\SalesOrderTotalsPlugin" />
</type>
```
The plugin class gets `afterGetTotals($subject, $result)` called after the original. Plugins compose — multiple modules can plug the same method without conflict.

**Rule of thumb:** prefer plugins over preferences. Use preferences only when you truly need to replace an implementation.

### 2. Events & Observers — `etc/events.xml`

Magento fires named events at key moments; any module can subscribe:

```xml
<event name="checkout_submit_all_after">
    <observer name="marketplace_order_split"
              instance="Webkul\Marketplace\Observer\SalesOrderPlaceAfterObserver" />
</event>
```

Key events used in this project:
- `checkout_submit_all_after` — order placed. **Webkul_Marketplace splits the order per seller here; Webkul_Walletsystem writes a wallet transaction; Techtic_OrderGridAttributes syncs custom attrs.**
- `customer_register_success` — new customer. **Webkul_Marketplace creates a seller record (if `is_seller=1` in form) and sends admin notification.**
- `sales_order_creditmemo_save_after` — refund. **Walletsystem credits customer wallet; MpRmaSystem updates RMA status.**
- `sales_model_service_quote_submit_before` — fires just before the quote becomes an order. **Techtic_PanCard + Techtic_OrderGridAttributes copy custom attributes from quote to order here.**
- `sales_quote_item_set_product` — cart item creation. **Techtic_OrderGridAttributes attaches brand attribute.**
- `layout_load_before` — layout assembly. **Techtic_WhiteLabeling injects vendor-specific layout handles here.**

To trace side-effects of any core operation, grep `events.xml` for the event name.

### 3. Layout XML — `<theme>/<Vendor>_<Module>/layout/`

The UI is assembled declaratively. Layout XMLs reference named "handles" (e.g. `catalog_product_view` = any product page). Blocks, containers, and templates are wired here:

```xml
<referenceContainer name="product.info.main">
    <block class="Techtic\SizeChart\Block\..." template="Techtic_SizeChart::chart.phtml" />
</referenceContainer>
```

Theme inheritance: `porto_child` overrides `porto`. Files in `porto_child/<Module>/layout/X.xml` are merged with the parent's version — not replaced outright.

### 4. Areas & config scoping — `etc/<area>/`

Magento has four areas: `frontend` (storefront), `adminhtml` (admin panel), `webapi_rest` + `webapi_soap` (APIs), `crontab` (scheduled jobs). A file at `etc/frontend/di.xml` applies only to storefront requests; the same filename under `etc/adminhtml/di.xml` applies only in admin.

This is why searching PHP files isn't enough — you must also check `etc/frontend/`, `etc/adminhtml/`, and root `etc/` for configuration specific to your context.

## Module anatomy (what every Techtic/Webkul folder contains)

```
Techtic/DigitalGold/
├── registration.php                # Registers the module with Magento
├── composer.json                   # Optional — dependencies
├── etc/
│   ├── module.xml                  # Name, version, setup_version, sequence deps
│   ├── di.xml                      # Global preferences/plugins
│   ├── events.xml                  # Global event observers
│   ├── db_schema.xml               # Declarative schema (tables/columns/indexes)
│   ├── frontend/
│   │   ├── routes.xml              # /digitalgold/* URL registration
│   │   ├── di.xml                  # Frontend-only DI
│   │   └── events.xml
│   └── adminhtml/
│       ├── routes.xml              # /admin/digitalgold/* registration
│       ├── menu.xml                # Admin menu entries
│       └── system.xml              # Admin config fields (Stores → Configuration)
├── Controller/                     # Action controllers (frontend + Adminhtml subfolder)
├── Model/                          # Business logic + ResourceModel + Collection
├── Block/                          # PHP view-model classes
├── Api/                            # Interfaces (Magento API contracts)
├── Setup/Patch/Data|Schema/        # Versioned data/schema patches
├── view/
│   ├── frontend/
│   │   ├── layout/*.xml            # Layout handles for this area
│   │   ├── templates/*.phtml       # HTML templates
│   │   └── web/{css,js}            # Static assets (copied to pub/static on deploy)
│   └── adminhtml/ (same shape)
└── i18n/*.csv                      # Translations
```

## Request lifecycle (frontend, simplified)

1. Nginx/Apache hits `pub/index.php` → bootstraps `\Magento\Framework\App\Bootstrap`.
2. **Front Controller** matches URL against `etc/frontend/routes.xml` across all enabled modules. Route `digitalgold` → frontName `digitalgold` means `/digitalgold/order/buy` dispatches to `Techtic\DigitalGold\Controller\Order\Buy::execute()`.
3. DI container builds the controller and its dependencies (models, helpers, session).
4. `Before` and `around` plugins on `execute()` run, then the original, then `after` plugins.
5. Controller returns a `ResultInterface` — typically a `Page` result. Magento builds the layout for the current handle, rendering blocks/templates.
6. Events fire at key points (e.g. `controller_action_predispatch_*`, `controller_action_postdispatch_*`).

For admin, the same flow but matched against `etc/adminhtml/routes.xml`, with ACL checks at `_isAllowed()` on the controller.

## How the multivendor layer fits

Stock Magento has one "merchant" — the store admin. Webkul_Marketplace adds the **seller** concept by:

- Linking `customer` → `marketplace_userdata` (a seller record has a `customer_id`).
- Adding a `mageseller_id` column to `catalog_product_entity` so products know their seller.
- On `checkout_submit_all_after`, splitting the order across sellers into `marketplace_orders` (one row per seller per order).
- Running a commission calculation (admin % vs seller %) at order-split time.

This means a "single" Magento order in `sales_order` may have **N** `marketplace_orders` children — seller dashboards, payouts, and RMAs all key off the child row, not the parent.

## How Techtic modules layer on top

The Techtic modules follow Magento idioms — they don't fork Webkul. Patterns you'll see repeatedly:

- **Add admin config:** `etc/adminhtml/system.xml` registers a section (e.g. `pancard_limit`), read at runtime via `Magento\Framework\App\Config\ScopeConfigInterface`.
- **Extend order/quote:** `db_schema.xml` adds columns, observer on `sales_model_service_quote_submit_before` copies quote → order.
- **Patch a bug in a 3rd-party module:** `di.xml` adds a plugin that fixes the behavior (see Techtic_OrderTotals, Techtic_RmaFix).
- **Add a vendor-scoped frontend twist:** `Techtic_WhiteLabeling` injects layout handles via `layout_load_before` so a particular seller's storefront can look different.
- **Expose REST APIs for a mobile app:** `Techtic_CustomApi` uses `etc/webapi.xml` and resolvers to serve a headless consumer.

## Data & cache layers

- **Config cache:** `bin/magento cache:clean config` after any `etc/*.xml` change.
- **Generated code:** `generated/code/` holds auto-generated interceptors/factories. Delete and recompile with `setup:di:compile` when class signatures change.
- **Static content:** `pub/static/` is built from `view/web/` on deploy — in production mode you must run `setup:static-content:deploy`.
- **Indexers:** catalog search, stock, prices, URLs — run `bin/magento indexer:reindex` after bulk data changes.
- **Cron:** `bin/magento cron:run` drives scheduled tasks. Price-breakup auto-updates and email reminders depend on cron being alive.

See [dev-setup.md](dev-setup.md) for the full command cheat sheet.

## Where the business logic actually lives (orientation)

If you need to find how a behavior is implemented, start here:

| Behavior | Start in |
|---|---|
| Order placement side-effects | [Webkul/Marketplace/Observer/SalesOrderPlaceAfterObserver.php](../app/code/Webkul/Marketplace/Observer/SalesOrderPlaceAfterObserver.php), [Webkul/Walletsystem/Observer/SalesOrderPlaceAfter.php](../app/code/Webkul/Walletsystem/Observer/SalesOrderPlaceAfter.php) |
| Seller creation on customer signup | [Webkul/Marketplace/Observer/CustomerRegisterSuccessObserver.php](../app/code/Webkul/Marketplace/Observer/CustomerRegisterSuccessObserver.php) |
| Checkout page assembly | [Webkul/OneStepCheckout/etc/frontend/di.xml](../app/code/Webkul/OneStepCheckout/etc/frontend/di.xml) — lists every plugin |
| Digital gold buy/sell | [Techtic/DigitalGold/Controller/Order/Buy.php](../app/code/Techtic/DigitalGold/Controller/Order/Buy.php), [Sell.php](../app/code/Techtic/DigitalGold/Controller/Order/Sell.php) |
| Gold harvesting subscription | [Techtic/GoldHarvesting/Controller/Customer/Subscribe.php](../app/code/Techtic/GoldHarvesting/Controller/Customer/Subscribe.php) |
| RMA state machine | [Webkul/MpRmaSystem/Controller/Adminhtml/Rma/Update.php](../app/code/Webkul/MpRmaSystem/Controller/Adminhtml/Rma/Update.php) |
| Helpdesk ticket creation | [Webkul/Helpdesk/Controller/Ticket/Newticket.php](../app/code/Webkul/Helpdesk/Controller/Ticket/Newticket.php) |
| Commission config | Admin → Marketplace config (`marketplace/*` section) |

## Known architectural risks

Worth flagging for future-you:

1. **Hardcoded DigitalGold API URL** in controllers/blocks — must be moved to config before production (see [integrations.md](integrations.md)).
2. **Many overlapping 3rd-party modules** — 20+ vendors contribute code. Preferences can silently shadow each other; enable fewer modules when reproducing bugs.
3. **Webkul_Marketplace is the single source of truth for seller data** — but Techtic modules like WhiteLabeling, GoldHarvesting, and PriceBreakup all reference seller IDs independently. A seller rename or delete needs coordinated cleanup.
4. **No Hyva theme** — the storefront still uses legacy jQuery/KO, so every checkout/account customization lives in phtml + require-js. If a Hyva migration is ever considered, the Techtic modules would need Hyva-compatible theme fallbacks.
5. **Vendor folder pulls paid Amasty packages** via composer — rebuilding requires [auth.json](../auth.json) with valid credentials.
