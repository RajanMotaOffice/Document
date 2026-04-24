# End-to-end Flows

Seven journeys that cover the platform. Each is grounded in specific files/controllers/observers — use the links to trace the real code.

1. [Customer journey](#customer-journey) — browse → checkout → post-purchase
2. [Vendor / Seller lifecycle](#vendor--seller-lifecycle) — register → approval → list → get paid
3. [Order placement & split](#order-placement--split) — what fires when an order is placed
4. [Ticketing (Helpdesk + Inquiry)](#ticketing-helpdesk--inquiry)
5. [RMA (customer return against seller)](#rma-customer-return-against-seller)
6. [DigitalGold buy/sell](#digitalgold-buysell)
7. [Gold Harvesting subscription](#gold-harvesting-subscription)
8. [Admin day-to-day](#admin-day-to-day)

---

## Customer journey

### 1. Landing + browsing
- Request hits [pub/index.php](../pub/index.php) → front controller → Magento CMS/Catalog.
- **Home page / categories** render via `Smartwave/porto_child` theme. Dynamic blocks come from Magezon_Builder; the header mega-menu is Smartwave_Megamenu.
- **Layered navigation** on category pages is Amasty_Shopby (AJAX filters, brand, SEO URLs).
- Currency is auto-switched by MaxMind GeoIP → Magefan_AutoCurrencySwitcher if enabled.

### 2. Signup / login
Two paths:
- **Password** — stock Magento `customer/account/create` + `/login`. Social alternatives via Plumrocket_SocialLoginFree / Magetop_SocialLogin.
- **Mobile OTP** — Magecomp_Mobileloginpro captures phone, sends 4-digit OTP (1-min TTL) via Twilio (Magecomp_Mobileloginprotwilio) or MSG91 (Magecomp_Mobileloginpromsg91).

On `customer_register_success`, Webkul's [CustomerRegisterSuccessObserver.php](../app/code/Webkul/Marketplace/Observer/CustomerRegisterSuccessObserver.php) fires. If the signup form had `is_seller=1`, it **also creates a seller record** (status pending or enabled depending on config).

### 3. Product detail page (PDP)
The PDP is assembled from multiple blocks via layout XML:
- Base price and gallery — Magento Catalog.
- **Price breakup widget** — [Techtic_PriceBreakup Ajax/RenderPriceBreakup](../app/code/Techtic/PriceBreakup/Controller/Ajax/RenderPriceBreakup.php) fetches metal + making charges.
- **Size chart** — [Techtic_SizeChart](../app/code/Techtic/SizeChart/) modal triggered from PDP.
- **Inquiry form** — [Techtic_Inquiry](../app/code/Techtic/Inquiry/) "Ask a question" button.
- **Offers list** — [Techtic_Offers Block/Product/View/Offers.php](../app/code/Techtic/Offers/Block/Product/View/Offers.php) reads active price rules.
- **Expected delivery** — Webkul_MpExpectedDeliveryDate per seller.
- **Seller info & reviews** — Webkul_Marketplace PDP block.
- **Try at home** — Tryathome_Core button (if product is eligible).

### 4. Add to cart → cart page
- Adding a cart item fires `sales_quote_item_set_product` — [Techtic_OrderGridAttributes](../app/code/Techtic/OrderGridAttributes/) attaches the brand attribute here.
- Cart page shows wallet applicability (Webkul_Walletsystem), gift cards (Amasty_GiftCard), reward points (MageWorx_RewardPoints).

### 5. Checkout (OneStepCheckout)
- Route `/checkout` is intercepted by Webkul_OneStepCheckout plugins ([etc/frontend/di.xml](../app/code/Webkul/OneStepCheckout/etc/frontend/di.xml)) and the layout is replaced with a single-page form.
- **PAN capture:** if cart total ≥ configured threshold (`pancard_limit/fields/pancard_amount`), Techtic_PanCard shows a PAN field. AJAX-saved via [Controller/Quote/Save.php](../app/code/Techtic/PanCard/Controller/Quote/Save.php).
- **Payment methods:** Razorpay (primary), wallet, gift card, reward points redemption.
- **Shipping:** Shiprocket (Magecurious_Shiprocket) returns live rates.
- Customer submits → Magento fires `sales_model_service_quote_submit_before` (quote → order transfer; PanCard + OrderGridAttributes copy fields) → then `checkout_submit_all_after` which triggers the full cascade in the next section.

### 6. Post-purchase
- Confirmation page + order email.
- **Review reminder** — Plumrocket_AdvancedReviewAndReminder queues an email (cron sends after delivery).
- **Reward points** — MageWorx_RewardPoints credits on order completion.
- **Shipment tracking** — Meetanshi_OrderTracking exposes a tracking page; Shiprocket syncs status.

---

## Vendor / Seller lifecycle

### Become a seller
Two entrypoints:
- **From customer signup** — tick "Register as seller" (sets `is_seller=1` on the create-account form).
- **From an existing customer** — [Account/Becomeseller.php](../app/code/Webkul/Marketplace/Controller/Account/Becomeseller.php) displays the form; [BecomesellerPost.php](../app/code/Webkul/Marketplace/Controller/Account/BecomesellerPost.php) handles submission.

The [CustomerRegisterSuccessObserver.php](../app/code/Webkul/Marketplace/Observer/CustomerRegisterSuccessObserver.php) (or its equivalent for existing customers) creates a `marketplace_userdata` row. If `marketplace/general/admin_notification` is on, status starts as `0` (PENDING) and admin gets an email; otherwise `1` (ENABLED). Seller-scoped SEO URLs are generated at this point (`shop/<profileurl>`, `collection/<profileurl>`, `feedback/<profileurl>`, `location/<profileurl>`, `policy/<profileurl>`).

### Admin approval
- Admin → **Marketplace → Manage Seller** → [Adminhtml/Seller/Index.php](../app/code/Webkul/Marketplace/Controller/Adminhtml/Seller/Index.php).
- Grid shows pending sellers (`admin_notification != 0` filter).
- Mass actions: `MassApprove` (status → 1), `MassDisapprove` (status → 3), deny (4).

### Seller lists a product
- Seller dashboard → Add Product → [Product/Save.php](../app/code/Webkul/Marketplace/Controller/Product/Save.php).
- Product is persisted with `mageseller_id` on the catalog row and a `marketplace_product` entry.
- Moderation: depending on config, products may start as pending and need admin approval (Admin → Marketplace → Manage Product).

### Seller configures their storefront
- **Membership** — Webkul_Mpmembership plan decides feature tier + commission rate.
- **Group** — Webkul_MpSellerGroup places them into a policy bucket.
- **White-label** — Techtic_WhiteLabeling lets them pick a template + upload banners; [AddVendorTemplateLayoutHandle](../app/code/Techtic/WhiteLabeling/Observer/AddVendorTemplateLayoutHandle.php) observer injects a layout handle on vendor shop pages.
- **Gold Harvesting** — vendors can create subscription schemes (see dedicated flow below).

### Seller earns, requests payout
- On each order, [SalesOrderPlaceAfterObserver.php](../app/code/Webkul/Marketplace/Observer/SalesOrderPlaceAfterObserver.php) writes a `marketplace_orders` row per seller with commission-split values.
- Walletsystem writes a credit to the seller's `wk_ws_wallet_record`.
- Seller enters payout bank details → `wk_ws_wallet_payee`.
- Seller requests payout → admin approves → wallet transaction created (type=payout, status=approved); funds move off-platform separately.

---

## Order placement & split

The single most important moment. When a customer places an order, the following happens **in sequence**:

1. **Quote submission** — `sales_model_service_quote_submit_before` fires.
   - Techtic_PanCard [SaveToOrder observer](../app/code/Techtic/PanCard/Observer/SaveToOrder.php) — copies PAN onto the order.
   - Techtic_OrderGridAttributes `TransferCustomAttribute` observer — copies brand/seller attrs onto the order.

2. **Order saved** → `sales_order_save_after`.
   - Techtic_OrderGridAttributes `SyncOrderGrid` observer — mirrors custom columns into `sales_order_grid`.

3. **Checkout completed** → `checkout_submit_all_after`.
   - Webkul_Marketplace [SalesOrderPlaceAfterObserver](../app/code/Webkul/Marketplace/Observer/SalesOrderPlaceAfterObserver.php) — iterates order items grouped by `mageseller_id`, creates one `marketplace_orders` row per seller with their subtotal, commission, shipping, tax. This is the "split".
   - Webkul_Walletsystem [SalesOrderPlaceAfter](../app/code/Webkul/Walletsystem/Observer/SalesOrderPlaceAfter.php) — records wallet transaction(s): customer debit if wallet was used, seller credit for their share of the order.

4. **Emails** — Magento sends order confirmation to customer. Webkul sends a new-order email to each affected seller.

### Where things go wrong
- If a **Techtic plugin throws** during submit, the entire order creation rolls back. Look at `var/log/exception.log`.
- If **`marketplace_orders` is empty** after an order, either the product has no `mageseller_id` (admin-owned) or the observer failed silently.
- **Grand total mismatch on the order view** — Techtic_OrderTotals' plugin fixes this; if it's disabled you may see wallet/giftcard showing the wrong number.

---

## Ticketing (Helpdesk + Inquiry)

Two separate systems serve different purposes:

### Webkul_Helpdesk — full ticket system
For any customer ↔ support conversation needing threads, status, assignment.

1. **Customer creates** → `/helpdesk/ticket/newticket` → [Newticket.php](../app/code/Webkul/Helpdesk/Controller/Ticket/Newticket.php). Form collects department, category, subject, body, attachment.
2. Submit → [Ticket/Submit.php](../app/code/Webkul/Helpdesk/Controller/Ticket/Submit.php) creates a ticket row (status=1 OPEN) and a first thread entry.
3. **View / reply** — [Ticket/View.php](../app/code/Webkul/Helpdesk/Controller/Ticket/View.php), [Userreply.php](../app/code/Webkul/Helpdesk/Controller/Ticket/Userreply.php). Each reply appends a thread entry.
4. **Admin/agent** views ticket, updates status (IN_PROGRESS, WAITING, RESOLVED). Agent assignment is via admin.
5. **Close** — [Close.php](../app/code/Webkul/Helpdesk/Controller/Ticket/Close.php). Status → 3 CLOSED.
6. **Reporting** — admin has per-agent (`helpdesk_reporting_agent_index`) and per-customer (`helpdesk_reporting_customer_index`) metrics.

### Techtic_Inquiry — lightweight lead capture
For pre-sales "tell me about this product" submissions that don't need back-and-forth.

- Customer → `/inquiry` → [Index/Index.php](../app/code/Techtic/Inquiry/Controller/Index/Index.php) (form), [Post.php](../app/code/Techtic/Inquiry/Controller/Index/Post.php) (submit).
- Admin grid with filter/edit/export → `Controller/Adminhtml/inquiry/{Index, Edit, Save, Delete, MassDelete, MassStatus, ExportCsv, ExportExcel}.php`.

Rule of thumb: if it needs a conversation thread, use Helpdesk; if it's a one-shot form for the admin team, use Inquiry.

---

## RMA (customer return against seller)

Three-actor state machine. Status fields: `status`, `seller_status`, `final_status`, `order_status`.

1. **Customer initiates** → `/mprmasystem/customer/newrma` → [Customer/Newrma.php](../app/code/Webkul/MpRmaSystem/Controller/Customer/Newrma.php) → [Create.php](../app/code/Webkul/MpRmaSystem/Controller/Customer/Create.php). Creates `marketplace_rma_details` row with `status=1 INITIATED`, `seller_status=0 PENDING`, `final_status=0 PENDING`. Reasons come from `marketplace_rma_reasons`.

2. **Seller reviews** → seller dashboard RMA list → [Rma/Change.php](../app/code/Webkul/MpRmaSystem/Controller/Rma/Change.php). Approves (`seller_status=1`) or rejects. Conversation threads are logged in `marketplace_rma_conversation`.

3. **Admin finalizes** → admin RMA grid → [Adminhtml/Rma/Update.php](../app/code/Webkul/MpRmaSystem/Controller/Adminhtml/Rma/Update.php). Sets `final_status=2 APPROVED`. Triggers refund via [Adminhtml/Rma/Refund.php](../app/code/Webkul/MpRmaSystem/Controller/Adminhtml/Rma/Refund.php):
   - Creates a Magento credit memo.
   - Walletsystem `sales_order_creditmemo_save_after` observer credits the customer wallet with `action=refund`.
   - Seller earnings are debited per commission policy.

**Techtic_RmaFix** patches known bugs in this flow via frontend plugins — check its `di.xml` if behavior differs from Webkul's docs.

---

## DigitalGold buy/sell

Backed by an external partner API at `https://igmb2cdev.ettesting.com/digital-gold-api/api/v1/` (⚠️ dev URL, hardcoded).

### One-time: onboarding
First time a customer uses DigitalGold, [Onboard/Save.php](../app/code/Techtic/DigitalGold/Controller/Onboard/Save.php) POSTs to `/users/onboard` and stores the returned `dgp_customer_id` on a `DigitalGoldUser` row (1:1 with customer).

### Buy flow
Entry: [Controller/Order/Buy.php](../app/code/Techtic/DigitalGold/Controller/Order/Buy.php)
1. Customer enters INR amount.
2. Controller confirms wallet balance ≥ amount.
3. POST `/orders/buy` with `{dgp_customer_id, amount_inr}`.
4. On success → Walletsystem `debitAmount()` → write a `Transaction` row.
5. Redirect to `/digitalgold/transaction` (blocks fetch current holdings via `/wallet/balance` and `/gold/transactions`).

### Sell flow (direct)
Entry: [Controller/Order/Sell.php](../app/code/Techtic/DigitalGold/Controller/Order/Sell.php)
1. Customer specifies grams to sell.
2. POST `/orders/sell` with `{dgp_customer_id, grams}`.
3. Partner returns INR credit → Walletsystem `creditAmount()` → `Transaction` row.

### Sell flow (admin-approval variant)
Entry: [Controller/Request/SellGold.php](../app/code/Techtic/DigitalGold/Controller/Request/SellGold.php) — for larger amounts requiring admin sign-off. Customer creates a `SellGoldRequest`; admin approves via [Adminhtml/Request/Approve.php](../app/code/Techtic/DigitalGold/Controller/Adminhtml/Request/Approve.php) or rejects via `Reject.php`. On approval the wallet credit + partner sell occur.

### Admin screens
- `/admin/digitalgold/record` — all DigitalGold accounts
- `/admin/digitalgold/transaction` — ledger
- `/admin/digitalgold/sell` — pending sell requests

---

## Gold Harvesting subscription

A multi-party flow: seller offers the scheme, customer subscribes, monthly installments run for the term, bonus credits at maturity.

### 1. Seller creates scheme
- Seller → Gold Harvesting section → [Scheme/Form.php](../app/code/Techtic/GoldHarvesting/Controller/Scheme/Form.php) → [Scheme/Save.php](../app/code/Techtic/GoldHarvesting/Controller/Scheme/Save.php).
- Fields: name, duration (months), minimum monthly amount, **bonus type** (percent or fixed), bonus value, benefits, terms.
- Persists to `techtic_vendor_gold_scheme`.

### 2. Customer reviews + subscribes
- Customer browses seller schemes → [Customer/ReviewScheme.php](../app/code/Techtic/GoldHarvesting/Controller/Customer/ReviewScheme.php) computes: monthly amount × duration = total; bonus applied; final amount shown.
- Subscribe → [Customer/Subscribe.php](../app/code/Techtic/GoldHarvesting/Controller/Customer/Subscribe.php) creates:
  - One `customer_gold_scheme_subscription` row (status=`active`, start + end dates).
  - N `customer_gold_scheme_installment` rows — one per month, status=`upcoming`, installment_date set.

### 3. Monthly installments
- Customer pays via wallet → [Installment/Customer.php](../app/code/Techtic/GoldHarvesting/Controller/Installment/Customer.php) (debit wallet, installment status → `paid`).
- Admin can also mark paid out-of-band → [Adminhtml/Request/Paid.php](../app/code/Techtic/GoldHarvesting/Controller/Adminhtml/Request/Paid.php) (within the **Admin Allow Days** window from config).
- Reminder emails via the `Installment Reminder Email Template` (driven by cron).

### 4. Maturity / bonus credit
- When all installments are paid (or subscription matures), bonus is credited to the customer's wallet and `Bonus Credit Email Template` is sent.
- Subscription closes.

### 5. Visibility
- Customer sees history/status → [Subscription/Customer.php](../app/code/Techtic/GoldHarvesting/Controller/Subscription/Customer.php), [History.php](../app/code/Techtic/GoldHarvesting/Controller/Subscription/History.php).
- Seller sees their schemes' subscriber base → [Seller/Scheme.php](../app/code/Techtic/GoldHarvesting/Controller/Seller/Scheme.php).
- Admin grid → `/admin/goldharvesting/{scheme,installment,subscription}/index`.

---

## Admin day-to-day

What the admin actually does, mapped to admin menu items:

### Sellers & catalog
- **Marketplace → Manage Seller** — approve new sellers, disable bad actors, review flags.
- **Marketplace → Manage Product** — moderate seller-submitted products before they go live.
- **Marketplace → Manage Commission / Seller Groups / Membership** — policy tuning.
- **Marketplace → Manage Feedback** — moderate seller reviews.
- **Marketplace → Vendor Attributes** — custom fields on seller profile.

### Orders & fulfilment
- **Sales → Orders** — standard Magento, plus custom columns from [Techtic_OrderGridAttributes](../app/code/Techtic/OrderGridAttributes/) (brand, seller) for filtering.
- **Sellers Transaction** (under Marketplace) — settlement history.
- **Shiprocket** — shipping dashboard (external system).

### Returns
- **RMA → Requests** (Webkul_MpRmaSystem). Approve/reject and trigger refunds.

### Customer support
- **Helpdesk** — tickets, agent assignment, reporting (per-agent + per-customer metrics).
- **Techtic Inquiry** — lead submissions with CSV/Excel export.

### Reports
- **Mpreportsystem → Reports** — seller sales analytics.
- **Reward Points** (MageWorx) — rule and transaction management.

### Content & merchandising
- **Magefan Blog** — posts, categories, tags.
- **Mageprince FAQ** — FAQ groups + entries.
- **Amasty Storelocator** — physical store locations, schedules, reviews.
- **Magezon Builder** — landing pages / home page blocks.

### Jewellery-specific
- **DigitalGold → Records / Transactions / Sell Requests** — operational oversight; approve manual sell requests.
- **Gold Harvesting → Schemes / Installments / Subscriptions** — mark paid, monitor subscriber counts.
- **PriceBreakup → Metal Prices** — bulk CSV upload + "Run Cron Now" to update all product prices.

### Campaigns & comms
- **Meetanshi Bulk SMS** — SMS campaigns.
- **Plumrocket Advanced Reviews** — review reminder schedules.

### Config
- **Stores → Configuration → Techtic** — contains Admin Branding, Gold Price API, Mobile Banner (CustomConfig), Gold Harvesting, Price Upload Configuration, PAN Card threshold.
- **Stores → Configuration → Sales → Payment Methods → Razorpay** — payment keys.
- **Stores → Configuration → Carriers → Shiprocket** — shipping token + activation.
- **Stores → Configuration → Mobile Login Pro** — Twilio/MSG91 SMS + OTP settings.
- **Stores → Configuration → System → SMTP** (Magetop_Smtp) — outbound mail.
