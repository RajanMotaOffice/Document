# Custom Modules — `app/code/Techtic/*`

18 custom modules own the Techtic namespace. They split roughly into:

- **Business-critical:** DigitalGold, GoldHarvesting, PriceBreakup, PanCard, WhiteLabeling
- **UX / catalog helpers:** SizeChart, Offers, Inquiry, CustomDesign, WishlistRedirect
- **Configuration / admin chrome:** AdminBranding, CustomConfig, GeneralConfiguration, CustomApi
- **Fixes & patches on 3rd-party modules:** OrderTotals, OrderGridAttributes, RmaFix

The heaviest read-time is spent on the two business-critical modules; others are summarized.

---

## Business-critical modules

### Techtic_DigitalGold (1.0.2)

**Purpose:** Lets customers buy and sell **digital gold** (fractional gold held off-platform by a partner API) using their in-platform **wallet balance**. Transactions are reconciled against an external Gold API (`https://igmb2cdev.ettesting.com/digital-gold-api/api/v1/`).

**Routes:** frontend `digitalgold`, admin `digitalgold`

**Key files:**
- [Controller/Onboard/Save.php](../app/code/Techtic/DigitalGold/Controller/Onboard/Save.php) — creates a `dgp_customer_id` at the partner by POSTing to `/users/onboard`, stored on `DigitalGoldUser` model.
- [Controller/Order/Buy.php](../app/code/Techtic/DigitalGold/Controller/Order/Buy.php) — POSTs INR amount to `/orders/buy`; on success, debits the wallet via `Webkul\Walletsystem`'s `debitAmount()`.
- [Controller/Order/Sell.php](../app/code/Techtic/DigitalGold/Controller/Order/Sell.php) — POSTs grams to `/orders/sell`; on success credits wallet via `creditAmount()`.
- [Block/Transaction.php](../app/code/Techtic/DigitalGold/Block/Transaction.php) — calls `/wallet/balance` and `/gold/transactions` to render the user's holdings.
- [Controller/Request/SellGold.php](../app/code/Techtic/DigitalGold/Controller/Request/SellGold.php) — sell requests that need admin approval (separate flow from direct sell).
- Admin controllers at [Controller/Adminhtml/Record/Index.php](../app/code/Techtic/DigitalGold/Controller/Adminhtml/Record/Index.php), `Request/Approve`, `Request/Reject`, `Sell/Index`, `Transaction/Index`.

**Models:** `DigitalGoldUser` (1:1 with customer, stores `gold_account_id`), `Record`, `Transaction`, `SellGoldRequest`.

**Admin config:** `Stores → Configuration → Techtic → Gold Price API` holds the API access token.

**Flow summary — buy:**
1. Customer clicks "Buy Gold" with an INR amount.
2. Controller checks wallet balance ≥ amount. If not → error.
3. POST to `/orders/buy` with `{dgp_customer_id, amount_inr}`.
4. If partner returns success → wallet `debitAmount()` and a `Transaction` row is written.
5. Redirect to `digitalgold/transaction` showing updated holdings.

**Flow summary — sell:**
1. Customer chooses grams to sell.
2. POST to `/orders/sell` with `{dgp_customer_id, grams}`.
3. Partner returns INR credit amount.
4. Wallet `creditAmount()` called; `Transaction` row recorded.

**⚠️ Risk:** The partner API base URL (`igmb2cdev.ettesting.com`) is **hardcoded** in multiple files. Before production, it must move to admin config. Grep `igmb2c` to find all references.

---

### Techtic_GoldHarvesting (1.0.0)

**Purpose:** Monthly-installment subscription programs, created by **sellers**, that customers subscribe to. Each month the customer pays an installment; at the end of the term they receive the accumulated amount **plus a seller-defined bonus** (percentage or fixed). Think of it as a jewellery-specific recurring-deposit or "chit-fund-lite" product.

**Routes:** frontend `goldharvesting`, admin `goldharvesting`

**Key files:**
- [Controller/Scheme/Save.php](../app/code/Techtic/GoldHarvesting/Controller/Scheme/Save.php) — seller creates a scheme (name, duration, min amount, bonus type/value, benefits, terms).
- [Controller/Customer/ReviewScheme.php](../app/code/Techtic/GoldHarvesting/Controller/Customer/ReviewScheme.php) — customer previews: monthly installment, total, bonus.
- [Controller/Customer/Subscribe.php](../app/code/Techtic/GoldHarvesting/Controller/Customer/Subscribe.php) — creates a `CustomerGoldSubscription` row plus **N** `CustomerGoldInstallment` rows (one per month, status=`upcoming`).
- [Controller/Installment/Customer.php](../app/code/Techtic/GoldHarvesting/Controller/Installment/Customer.php) — customer pays a due installment (debits wallet).
- [Controller/Subscription/Customer.php](../app/code/Techtic/GoldHarvesting/Controller/Subscription/Customer.php), `Subscription/History.php` — customer dashboard + history.
- [Controller/Seller/Scheme.php](../app/code/Techtic/GoldHarvesting/Controller/Seller/Scheme.php) — seller manages their schemes.
- Admin: `Adminhtml/Scheme/*`, `Adminhtml/Installment/*`, `Adminhtml/Subscription/*`, `Adminhtml/Request/Paid` (mark installment paid outside wallet), `Adminhtml/Submit/Save`.

**Models:** `VendorScheme`, `CustomerGoldSubscription`, `CustomerGoldInstallment`. Source models `Config/Source/BonusType` and `Config/Source/SellerList` provide admin dropdowns.

**Admin config:** `Stores → Configuration → Techtic → Gold Harvesting`:
- **Admin Allow Days** — window during which admin can mark a paid installment.
- **Installment Reminder Email Template**.
- **Bonus Credit Email Template**.

**Flow summary:**
1. **Seller** creates a scheme → saved to `techtic_vendor_gold_scheme`.
2. **Customer** reviews → subscribes → `customer_gold_scheme_subscription` row (status=`active`) + N installment rows.
3. **Monthly**: customer pays via wallet (or admin marks paid). Installment status transitions `upcoming` → `paid`.
4. **Maturity**: at end of term, bonus is credited (email template fires). Subscription closes.

**Extension points:** The `BonusType` source model is the natural place to add new bonus mechanics (e.g. variable, milestone).

---

### Techtic_PriceBreakup (1.0.3)

**Purpose:** Jewellery pricing is not a flat SKU price — it's computed from **metal weight × metal rate + making charges + stone charges + GST**. This module:
- Lets sellers/admin upload **bulk metal price updates** via CSV.
- Renders a **price breakup widget** on product pages showing each component.
- Runs an **auto price update cron** that refreshes product prices when metal rates change.

**Routes:** frontend `priceupload`, admin `pricebreakup`

**Key files:**
- Seller: [Controller/Seller/Form.php](../app/code/Techtic/PriceBreakup/Controller/Seller/Form.php), `Save.php`, `Csvsave.php`, `Downloadsample.php`, `Uploadcsv.php`.
- Admin: `Adminhtml/Admin/{Save,Upload,Uploadcsv}.php`, `Adminhtml/Seller/{Index,Price}.php`, `Adminhtml/Upload/{Downloadsample,Savecsv}.php`, `Adminhtml/Cron/Run.php`.
- Ajax: [Controller/Ajax/RenderPriceBreakup.php](../app/code/Techtic/PriceBreakup/Controller/Ajax/RenderPriceBreakup.php) — used by the PDP breakup widget.
- Plugin on `Magento\Eav\Model\Entity\Attribute::save` — syncs metal-attribute changes.

**Models:** `MetalPrice`, `AdminMetalPrice`. Cron config in [etc/crontab.xml](../app/code/Techtic/PriceBreakup/etc/crontab.xml).

**Admin config:** `Stores → Configuration → Techtic → Price Upload Configuration` — choose which product attribute represents the metal (dropdown) and a button to trigger the cron immediately.

---

### Techtic_PanCard (1.0.0)

**Purpose:** Under Indian tax rules, jewellery purchases above ₹2 lakh require PAN card capture. This module **conditionally shows a PAN field at checkout** when the order amount exceeds an admin threshold and persists it on the order.

**Route:** frontend `tech` (small frontName because it's just one AJAX endpoint)

**Key files:**
- [Controller/Quote/Save.php](../app/code/Techtic/PanCard/Controller/Quote/Save.php) — AJAX save of PAN onto the quote.
- Observer [Observer/SaveToOrder.php](../app/code/Techtic/PanCard/Observer/SaveToOrder.php) on `sales_model_service_quote_submit_before` — copies PAN from quote to order.

**Admin config:** `pancard_limit/fields/pancard_amount` — the threshold (default used for Indian compliance around ₹2,00,000).

**Gotcha:** If the threshold is zero or missing, the field is always shown (or never — depends on the frontend check). Verify the admin has set a value before shipping.

---

### Techtic_WhiteLabeling

**Purpose:** Per-seller storefront branding. A seller can choose a **template** (layout variation) and upload banners; their shop page (`/marketplace/seller/<profileurl>`) renders with the chosen layout. Admin can also override this.

**Routes:** frontend `whitelabel`, admin `whitelabel`

**Key files:**
- Frontend: [Controller/Template/Form.php](../app/code/Techtic/WhiteLabeling/Controller/Template/Form.php), `Vendorstoreview/Save.php`.
- Admin: `Adminhtml/Templateselection/{Index,Edit}.php`, `Adminhtml/Banner/{Upload,MobileUpload}.php`, `Adminhtml/Submit/Save.php`.
- Observer [Observer/AddVendorTemplateLayoutHandle.php](../app/code/Techtic/WhiteLabeling/Observer/AddVendorTemplateLayoutHandle.php) on `layout_load_before` — injects a layout handle like `whitelabel_template_<id>` so theme files conditionally load.

**Models:** `WhiteLabelSelection`, `PageSections`. Source models: `TemplateType`, `SellerList`.

**Note:** The `etc/adminhtml/system.xml` for this module appears to share the `Gold Harvesting` section label — worth auditing if you extend admin config here.

---

## UX & catalog helpers

### Techtic_SizeChart (1.0.0)

Adds category-level size chart images. Admin uploads an image per category; the PDP renders the size chart modal for products in that category. Setup patches `AddCustomImageAttribute` and `AddSizeChartToggle` add the EAV attribute + visibility toggle.

- Route: admin `sizechart` → [Controller/Adminhtml/Category/Image/Upload.php](../app/code/Techtic/SizeChart/Controller/Adminhtml/Category/Image/Upload.php)
- DataProvider: [Model/Category/DataProvider.php](../app/code/Techtic/SizeChart/Model/Category/DataProvider.php)

### Techtic_Inquiry (1.0.0)

A simple product/general inquiry form that stores submissions in its own table. Admin has a full grid with edit/delete/export (CSV + Excel) and mass-status actions.

- Frontend: [Controller/Index/Index.php](../app/code/Techtic/Inquiry/Controller/Index/Index.php) (form), `Post.php` (submit)
- Admin grid: `Controller/Adminhtml/inquiry/{Index,Edit,Save,Delete,MassDelete,MassStatus,NewAction,ExportCsv,ExportExcel}.php`

Think of this as lightweight lead capture — **not** the same as the full Helpdesk ticketing (see [Webkul_Helpdesk](modules-thirdparty.md#webkul_helpdesk)).

### Techtic_Offers (1.0.0)

Reads active catalog price rules and displays them on the PDP as a list of applicable offers.

- [Block/Product/View/Offers.php](../app/code/Techtic/Offers/Block/Product/View/Offers.php), [Block/RuleList.php](../app/code/Techtic/Offers/Block/RuleList.php)
- No routes, no config — purely a block wired via layout XML.

### Techtic_CustomDesign (1.0.0)

Lets customers submit a **custom jewellery design request** (image upload + description). Sends an email via a custom `TransportBuilder`.

- Route: frontend `customdesign` → [Controller/Index/Submit.php](../app/code/Techtic/CustomDesign/Controller/Index/Submit.php)
- Mail: [Model/Mail/Template/TransportBuilder.php](../app/code/Techtic/CustomDesign/Model/Mail/Template/TransportBuilder.php)

### Techtic_WishlistRedirect

Adds a customized wishlist controller and uses a controller plugin to change wishlist flow (likely redirecting "Add to Wishlist" for guests to login, or changing the default post-add redirect).

- Route: frontend `customwishlist` → [Controller/Index/Wishlist.php](../app/code/Techtic/WishlistRedirect/Controller/Index/Wishlist.php)
- Plugin folder: `Plugin/Controller/*`

---

## Configuration / admin chrome

### Techtic_AdminBranding

Replaces the admin panel login logo and menu logo, plus a custom text. Config in `Stores → Configuration → Techtic → Admin Branding`. No routes or controllers — just a block override and a config backend model.

### Techtic_CustomConfig (1.0.0)

Admin-configured **mobile banner** content for three placements on the mobile app: Top Selling, Vendor, Custom Form. Each has image upload + text/description.

- Observer `SaveCustomConfig` on `admin_system_config_changed_section_techtic_custom_config` — likely persists to a custom table on save.

### Techtic_GeneralConfiguration (1.1.0)

General-purpose UI config module. The theme override at [app/design/frontend/Smartwave/porto_child/Techtic_GeneralConfiguration/layout/default.xml](../app/design/frontend/Smartwave/porto_child/Techtic_GeneralConfiguration/layout/default.xml) **relocates the customer account link** into the Porto header using `<move element="customer" destination="porto_header"/>`.

- Also exposes an AJAX endpoint `generalconfiguration/image/load` for deferred image loading.

### Techtic_CustomApi

Exposes REST APIs for a mobile app or headless consumer:
- **Catalog:** `HomePage`, `CategoryListing`, `ProductSearch`
- **Customer:** `CustomerAccount`, `WishlistManagement`
- **Commerce:** `QuoteAndCheckout`
- **Wallet:** overrides Webkul Walletsystem resolvers via `<preference>` to customize response shapes.
- Plugin `AddOptionLableToQuotePlugin` enriches quote API responses with product option labels.

---

## Fixes & patches

### Techtic_OrderTotals (1.0.0)

Plugin `SalesOrderTotalsPlugin::afterGetTotals` on `Magento\Sales\Block\Order\Totals` recalculates `grand_total = subtotal + shipping + tax`. Fixes a discrepancy (likely caused by wallet/gift card partial payments appearing as negative totals and throwing off the display).

- [Plugin/SalesOrderTotalsPlugin.php](../app/code/Techtic/OrderTotals/Plugin/SalesOrderTotalsPlugin.php)

**Don't remove this** without verifying the base issue is gone.

### Techtic_OrderGridAttributes (1.0.0)

Adds `brand` and `seller` custom attributes to the order/quote tables and admin grid. Syncs them through the quote → order lifecycle:

- `sales_quote_item_set_product` → `AddBrandToCartItem` (attach brand when added to cart)
- `sales_model_service_quote_submit_before` → `TransferCustomAttribute` (quote → order)
- `sales_order_save_after` → `SyncOrderGrid` (mirror into `sales_order_grid`)
- Plugin `OrderGrid` — filter/sort by the new columns in admin
- UI column renderer: [Ui/Component/Listing/Column/Brand.php](../app/code/Techtic/OrderGridAttributes/Ui/Component/Listing/Column/Brand.php)
- Schema changes via `Setup/UpgradeSchema.php` + `UpgradeData.php`.

### Techtic_RmaFix

Frontend DI plugins that patch behaviors in Webkul's [MpRmaSystem](../app/code/Webkul/MpRmaSystem/) (likely null checks, status transitions, or email-notification bugs). Read the `di.xml` to see exactly which classes it wraps.

---

## Quick-scan table

| Module | Ver | Frontend route | Admin route | Category |
|---|---|---|---|---|
| DigitalGold | 1.0.2 | `digitalgold` | `digitalgold` | Business |
| GoldHarvesting | 1.0.0 | `goldharvesting` | `goldharvesting` | Business |
| PriceBreakup | 1.0.3 | `priceupload` | `pricebreakup` | Business |
| PanCard | 1.0.0 | `tech` | — | Business |
| WhiteLabeling | — | `whitelabel` | `whitelabel` | Business |
| SizeChart | 1.0.0 | — | `sizechart` | UX |
| Inquiry | 1.0.0 | `inquiry` | `inquiry` | UX |
| Offers | 1.0.0 | — | — | UX |
| CustomDesign | 1.0.0 | `customdesign` | — | UX |
| WishlistRedirect | — | `customwishlist` | — | UX |
| AdminBranding | — | — | — | Admin chrome |
| CustomConfig | 1.0.0 | — | `techtic_customconfig` | Admin chrome |
| GeneralConfiguration | 1.1.0 | `generalconfiguration` | — | Admin chrome |
| CustomApi | — | (webapi) | — | Admin chrome |
| OrderTotals | 1.0.0 | — | — | Patch |
| OrderGridAttributes | 1.0.0 | — | — | Patch |
| RmaFix | — | — | — | Patch |
