# Third-party Modules

A grouped catalog of every non-Techtic module in [app/code/](../app/code/), by capability. For each: purpose, surface area (routes/frontName), and pointers to where it matters.

> **Rule:** don't edit anything listed here. Patch via `app/code/Techtic/*` plugins if a fix is needed.

---

## Multivendor marketplace — Webkul suite

The backbone. Webkul modules turn Magento into a multi-seller platform.

### Webkul_Marketplace

Core seller/vendor module — seller profile, product ownership, order splitting, commission, seller-flag/product-flag moderation, feedback.

- **Routes:** frontend `marketplace`, admin `marketplace`
- **Key observers:** [CustomerRegisterSuccessObserver.php](../app/code/Webkul/Marketplace/Observer/CustomerRegisterSuccessObserver.php) (creates seller on signup), [SalesOrderPlaceAfterObserver.php](../app/code/Webkul/Marketplace/Observer/SalesOrderPlaceAfterObserver.php) (splits order per seller into `marketplace_orders`).
- **Seller statuses:** 0 pending, 1 enabled, 2 processing, 3 disabled, 4 denied.
- **Admin menu:** Manage Seller, Manage Product, Manage Commission, Sellers Transaction, Manage Feedback, Seller/Product Flag Reason, Vendor Attributes.

### Webkul_Walletsystem

Shared wallet ledger used by **both** customers (store credit) and sellers (earnings/payouts).

- **Route:** frontend `walletsystem`
- **Tables:** `wk_ws_wallet_record` (balance), `wk_ws_wallet_transaction` (ledger), `wk_ws_wallet_payee` (bank details for payouts).
- **Observers:** `SalesOrderPlaceAfter` (order → wallet transaction), `CreditMemoSaveAfter` (refund to wallet), `SalesOrderCancelAfter` (reverse debit).
- **Heavy dependency:** DigitalGold + GoldHarvesting both call `debitAmount()` / `creditAmount()` here. CustomApi overrides the resolver classes.

### Webkul_Mpmembership

Tiered seller membership/subscription plans. Integrates with Marketplace to gate features by plan.

- **Route:** frontend `mpmembership`

### Webkul_MpSellerGroup

Group sellers (premium / standard / etc.) for bulk policy — commission overrides, display behavior.

### Webkul_MpRmaSystem

Customer-initiated **returns against seller orders**. Three-way state: customer initiates → seller approves/rejects → admin final-approves + refunds.

- **Customer controllers:** [Customer/Newrma.php](../app/code/Webkul/MpRmaSystem/Controller/Customer/Newrma.php), `Create.php`.
- **Admin controllers:** `Adminhtml/Rma/{Index,Edit,Update,Refund}.php`.
- **Tables:** `marketplace_rma_details`, `marketplace_rma_conversation`, `marketplace_rma_items`, `marketplace_rma_reasons`.
- **Patched by:** [Techtic_RmaFix](modules-custom.md#techtic_rmafix).

### Webkul_MpExpectedDeliveryDate

Adds expected delivery date per seller on PDP and order. Frontend route `mpexpecteddate`.

### Webkul_Mpreportsystem

Seller analytics dashboards (sales, revenue, orders over time). Admin menu `mpreportsystem/report/index`.

### Webkul_VendorDropship

Support for drop-shipping vendors (3PL integration — vendor ships directly, platform handles payment).

- **Route:** frontend `vendordropship`

### Webkul_OneStepCheckout

Replaces Magento's multi-step checkout with a single page. Works via **plugins**, not by overriding controllers — see [etc/frontend/di.xml](../app/code/Webkul/OneStepCheckout/etc/frontend/di.xml) for the full list (plugins on `Magento\Checkout\Controller\Index\Index`, `LayoutProcessor`, `Cart`, config providers, etc.).

### Webkul_Helpdesk

Ticketing system for customer ↔ seller / customer ↔ admin support.

- **Route:** frontend `helpdesk`
- **Customer controllers:** [Ticket/Newticket.php](../app/code/Webkul/Helpdesk/Controller/Ticket/Newticket.php), `Submit.php`, `View.php`, `Userreply.php`, `Close.php`.
- **Admin reporting:** helpdesk_reporting_agent_index.xml, helpdesk_reporting_customer_index.xml (per-agent / per-customer metrics).

---

## Payments, SMS, shipping

### Razorpay (`razorpay/magento` ^4.1, Composer)

Primary Indian payment gateway (cards, UPI, netbanking). No module folder in `app/code/` — installed via Composer into `vendor/razorpay/`. Theme overrides at [app/design/frontend/Smartwave/porto_child/Razorpay_Magento](../app/design/frontend/Smartwave/porto_child/Razorpay_Magento/). Payment method code: `razorpay`. Configured via `Stores → Configuration → Sales → Payment Methods → Razorpay`.

### Magecomp_Mobileloginpro + Mobileloginpromsg91 + Mobileloginprotwilio

OTP login stack. Customer enters phone, receives OTP, logs in without password.
- **Magecomp_Mobileloginpro** — core OTP logic. Config `mobileloginpro/general/generalsettings/*`.
- **Magecomp_Mobileloginprotwilio** — Twilio SMS driver. Config `mobileloginpro/smsgatways/twilio{sid,token,number}`.
- **Magecomp_Mobileloginpromsg91** — MSG91 SMS driver (Indian provider).

### Meetanshi_Bulksms

Marketing SMS campaigns (separate from login OTP). Supports MSG91 and Twilio. Endpoint `http://api.msg91.com/api/sendhttp.php`. Config `bulksms/apisetting/*`.

### Magecurious_Shiprocket (+ Magecurious_Core)

Shiprocket shipping integration (Indian 3PL aggregator). Real-time rates, label printing, tracking sync. Config `carriers/shiprocket/{active,token,handling_fee,...}`.

### Meetanshi_OrderTracking (+ Meetanshi_Extensions)

Frontend tracking page at route `ordertracking`. Displays carrier status + link.

### Magetop_Smtp

Outbound mail via SMTP (supports Amazon SES endpoints). Config `system/smtp/*`.

### Magetop_SocialLogin + Plumrocket_SocialLoginFree

Two social-login implementations present. Plumrocket is the newer/actively-themed one; Magetop persists for backward compat. Check which is actually enabled in admin before making frontend tweaks.

---

## Catalog, search, navigation

### Amasty Shopby suite

Premium layered navigation. Multiple sub-modules:
- **Amasty_Shopby** — core improved layered nav (AJAX, sticky sidebar, mobile modes).
- **Amasty_ShopbyBase** — shared base.
- **Amasty_ShopbyBrand** — brand-as-navigation (each brand gets a landing page).
- **Amasty_ShopbyPro** — premium tier features.
- **Amasty_ShopbySeo** — SEO-optimized filter URLs.
- **Amasty_ShopbyPage** — CMS content tied to filter combinations.
- **Amasty_ShopbyGraphQl + ShopbyBrandGraphQl** — GraphQL surfaces.
- **Amasty_ShopbySubscriptionPackagePro + AjaxScrollSubscriptionPackage** — subscription-key packages.

Config: `Stores → Configuration → Amasty Extensions → Improved Layered Navigation`.

### Amasty_Storelocator (+ StorelocatorIndexer + StoreLocatorSubscriptionPackage)

Physical store locator — map, schedules, reviews.

### Amasty_GroupedOptions, Amasty_LibSwiperJs, Amasty_Mage24Fix, Amasty_Scroll

Miscellaneous Amasty utilities (grouped product option UX, SwiperJS carousel, 2.4 compatibility patches, infinite scroll).

### Mirasvit_Sorting (+ Mirasvit_Core)

Custom product sorting rules (bestsellers, most viewed, margin-based, etc.).

### Smartwave_Core, Dailydeals, Filterproducts, Megamenu, Porto, Socialfeeds

Smartwave **Porto** theme companions. Megamenu drives the header nav; Dailydeals powers countdown banners; Socialfeeds pulls Instagram/Twitter feeds. Core/Porto are the theme base — active theme is `Smartwave/porto_child` which extends `Smartwave/porto`.

### Magezon_Builder, Core, NinjaMenus, UiBuilder

Visual page builder (drag-drop CMS blocks/pages). **NinjaMenus** is an alternative mega-menu to Smartwave's — both are present, confirm which is actually used.

### Aimes_VoiceSearch + Mageants_VoiceSearch + Mageants_ExtensionVersionInformation

Voice search on catalog (two competing implementations — a `module-voice-search-master.zip` also sits in `docs/`, indicating this was active dev work).

### Plumrocket_LazyLoad

Image lazy loading for catalog pages.

### WeltPixel_Quickview (theme-level)

Product quickview modal — present only as theme override under Smartwave/porto.

---

## Content & marketing

### Magefan_Blog (+ Community, AdminUserGuide, AutoCurrencySwitcher, GeoIp)

- **Magefan_Blog** — blog posts, categories, tags, author.
- **Magefan_Community** — shared base.
- **Magefan_AdminUserGuide** — on-page admin help.
- **Magefan_AutoCurrencySwitcher + GeoIp** — detect visitor country via MaxMind GeoIP2 and switch currency/store.
- **GeoIp2** + **MaxMind** modules under `app/code/GeoIp2` and `app/code/MaxMind` provide the underlying database access.

### Mageprince_Faq

FAQ groups + individual FAQ entries. Admin: `mageprince_faq/{faqgroup,faq}/index`.

### Yereone_Testimonials (+ Yereone_Core)

Customer testimonials section (home page / CMS blocks).

### Plumrocket_AdvancedReviewAndReminder

Product review system with **post-purchase email reminders**. Admin manages reviews, reminder schedules, subscriber list, unsubscribe reasons. Usually triggered by cron after delivery confirmation.

### Plumrocket_AmpEmailApi, DataPrivacyApi, ExtendedAdminUi, Base, Token

Plumrocket ecosystem support modules (AMP emails, GDPR data privacy, admin UI enhancements). Shared dependencies for other Plumrocket modules.

### Plumrocket_SocialLoginFree

Social login (Google/Facebook/etc.) — see also Magetop_SocialLogin.

---

## Loyalty, gifts, promotions

### MageWorx_RewardPoints (+ RewardPointsImportExport + Info)

Full rewards/loyalty points system. Admin: `mageworx_rewardpoints/{reward_rule, point_transaction}`. Points earned on orders, redeemable at checkout.

### Amasty GiftCard (via Composer: `amasty/module-gift-card-subscription-package-pro`)

Digital gift card issuance and redemption. Not in `app/code/` — pulled from `composer.amasty.com`.

### Amasty Admin Actions Log (via Composer)

Audit log of admin actions (`amasty/module-admin-actions-log-subscription-package`).

### Magedelight_SpecialPromo + SpecialPromoGraphQl

Advanced cart/product promotion rules beyond Magento's built-in catalog rules.

### Magedelight_Subscribenow + SubscribenowGraphQl

Subscription products (recurring purchase). **Note:** separate from [Techtic_GoldHarvesting](modules-custom.md#techtic_goldharvesting), which implements seller-level subscription schemes; Subscribenow is product-level auto-reorder.

### Magedelight_Base

Shared base for Magedelight modules.

### Hyva/MagedelightSpecialPromo + Hyva/MagedelightSubscribenow

**Hyva compatibility shims** for the Magedelight modules — these would only kick in if a Hyva theme were active. Since this project uses **Smartwave Porto**, they're dormant but still enabled.

---

## Misc / support

### Attic_MobileNotification

Firebase/APNS push notifications for the mobile app. CSP whitelist ([etc/csp_whitelist.xml](../app/code/Attic/MobileNotification/etc/csp_whitelist.xml)) references an AWS S3 bucket.

### Tryathome_Core

Virtual "try at home" feature — likely a booking/request mechanism for in-store or at-home jewellery try-ons.

### Mageplaza_Core

Shared base for Mageplaza modules (only the core seems present).

---

## Module map by capability

| Capability | Modules |
|---|---|
| **Multivendor core** | Webkul_Marketplace, Walletsystem, Mpmembership, MpSellerGroup, MpRmaSystem, Mpreportsystem, MpExpectedDeliveryDate, VendorDropship |
| **Checkout** | Webkul_OneStepCheckout, Techtic_PanCard, Techtic_OrderTotals |
| **Payment** | Razorpay (Composer) |
| **Shipping** | Magecurious_Shiprocket, Meetanshi_OrderTracking |
| **Auth / login** | Magecomp_Mobileloginpro stack (Twilio + MSG91), Magetop_SocialLogin, Plumrocket_SocialLoginFree |
| **Email** | Magetop_Smtp |
| **Search / nav** | Amasty Shopby suite, Smartwave Megamenu, Magezon NinjaMenus |
| **Content** | Magefan_Blog, Mageprince_Faq, Yereone_Testimonials, Magezon_Builder |
| **Loyalty** | MageWorx_RewardPoints, Amasty GiftCard, Plumrocket reviews, Magedelight_SpecialPromo |
| **Subscriptions** | Magedelight_Subscribenow, Techtic_GoldHarvesting (different scopes) |
| **Jewellery-specific** | Techtic_DigitalGold, GoldHarvesting, PriceBreakup, SizeChart, Tryathome_Core |
| **SEO** | Amasty_ShopbySeo |
| **Admin ops** | Amasty admin log, Magefan AdminUserGuide, Techtic_AdminBranding, Plumrocket_ExtendedAdminUi |
| **GeoIP / i18n** | GeoIp2, MaxMind, Magefan_GeoIp, Magefan_AutoCurrencySwitcher |
| **Voice / experimental** | Aimes_VoiceSearch, Mageants_VoiceSearch |
| **Mobile app support** | Attic_MobileNotification, Techtic_CustomApi |
