# Integrations

Every external system this project talks to. For each: what it does, which module touches it, and where credentials live.

> **Secrets policy:** none of the actual API keys / tokens are in this repo (or should be). They live in the admin DB (`core_config_data`) or `app/etc/env.php`. This doc only lists **config paths** — the admin navigates to them and fills in values. Never commit secrets.

---

## Payment

### Razorpay
- **What:** Primary Indian payment gateway — cards, UPI, netbanking, wallets.
- **How it's installed:** Composer — `razorpay/magento ^4.1` in [composer.json](../composer.json). No folder under `app/code/`; code lives in `vendor/razorpay/magento/`.
- **Frontend overrides:** [app/design/frontend/Smartwave/porto_child/Razorpay_Magento/](../app/design/frontend/Smartwave/porto_child/Razorpay_Magento/).
- **Payment code:** `razorpay`
- **Admin path:** Stores → Configuration → Sales → **Payment Methods → Razorpay**. Key fields: `key_id`, `key_secret`, webhook secret.
- **Webhooks:** Razorpay calls back to `/razorpay/payment/webhook` (or similar). Verify webhook signature uses the secret above.

---

## SMS / OTP

Two parallel stacks — **login OTP** and **marketing bulk SMS** — each can route via Twilio **or** MSG91.

### Twilio — OTP for mobile login
- **Module:** [app/code/Magecomp/Mobileloginprotwilio](../app/code/Magecomp/Mobileloginprotwilio/)
- **SDK:** `twilio/sdk` in [composer.json](../composer.json)
- **Admin path:** Stores → Configuration → **Mobile Login Pro → SMS Gateways**. Fields: `twiliosid`, `twiliotoken`, `twilionumber`.
- **OTP settings:** Stores → Configuration → Mobile Login Pro → General. Fields: digits (default 4), expiry (default 1 min).

### MSG91 — OTP alt provider (Indian)
- **Module:** [app/code/Magecomp/Mobileloginpromsg91](../app/code/Magecomp/Mobileloginpromsg91/)
- **Admin:** Stores → Configuration → Mobile Login Pro → SMS Gateways. MSG91 fields: auth key, sender ID, route, country code.

### Meetanshi Bulk SMS — marketing campaigns
- **Module:** [app/code/Meetanshi/Bulksms](../app/code/Meetanshi/Bulksms/)
- **Supports:** Twilio, MSG91, TextLocal
- **MSG91 endpoint:** `http://api.msg91.com/api/sendhttp.php`
- **Admin path:** `bulksms/apisetting/*` → provider, apikey, senderid, message type.

**Rule:** don't reuse login-OTP credentials for bulk SMS — they may be different accounts / accounts with different sender IDs.

---

## Shipping

### Shiprocket
- **What:** Indian 3PL aggregator — ~17 carrier integrations behind one API. Real-time rates, label creation, tracking.
- **Module:** [app/code/Magecurious/Shiprocket](../app/code/Magecurious/Shiprocket/) (+ `Magecurious/Core` base)
- **Admin path:** Stores → Configuration → Sales → **Delivery Methods → Shiprocket**
  - `carriers/shiprocket/active` (yes/no)
  - `carriers/shiprocket/token` (API token — obtain from Shiprocket dashboard)
  - `carriers/shiprocket/handling_fee`
  - Applicable countries / specific country
- **Theme overrides:** [Smartwave/porto_child/Magecurious_Shiprocket](../app/design/frontend/Smartwave/porto_child/Magecurious_Shiprocket/)

### Order tracking page
- **Module:** [app/code/Meetanshi/OrderTracking](../app/code/Meetanshi/OrderTracking/)
- **Route:** `/ordertracking` — customer-facing page that displays status + carrier tracking link.

---

## Email

### Magetop SMTP
- **Module:** [app/code/Magetop/Smtp](../app/code/Magetop/Smtp/)
- **Admin path:** Stores → Configuration → System → **SMTP**
- **Supports:** generic SMTP + preset hosts (Gmail, SendGrid, Mailgun, and **Amazon SES** across `email-smtp.us-east-1.amazonaws.com`, `us-west-2`, `eu-west-1`)
- **Fields:** host, port, username, password, auth type, encryption.
- **Test button** is present in the admin UI.

If using SES, pair with an AWS access key that has `ses:SendRawEmail` permission. Credentials go in the SMTP config UI — not in `env.php`.

---

## Cloud / AWS

### AWS SDK
- **Package:** `aws/aws-sdk-php ^3.337` in [composer.json](../composer.json)
- **Confirmed usage:**
  - [app/code/Attic/MobileNotification/etc/csp_whitelist.xml](../app/code/Attic/MobileNotification/etc/csp_whitelist.xml) references an S3 bucket — likely product/notification media.
- **Likely usage (not verified):**
  - S3 for media storage (Magento has a built-in S3 filesystem driver).
  - SES for transactional email via Magetop_Smtp.
- **Credentials:** typically in `app/etc/env.php` under the filesystem/remote-storage config node, or set via environment variables (`AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`).

If you need to find where S3 is configured, grep `app/etc/env.php` for `remote_storage` or `s3`.

---

## Digital gold partner

### IGM B2C Digital Gold API
- **What:** External gold custody/trading partner. Stores customer gold balance; buy/sell transactions happen off-platform and the platform wallet mirrors the INR side.
- **Module:** [app/code/Techtic/DigitalGold](../app/code/Techtic/DigitalGold/)
- **Base URL (⚠️ dev/staging, HARDCODED):** `https://igmb2cdev.ettesting.com/digital-gold-api/api/v1/`
- **Endpoints used:**
  - `POST /users/onboard` — create a DGP customer (returns `dgp_customer_id`)
  - `POST /orders/buy` — debit INR, credit gold
  - `POST /orders/sell` — debit gold, credit INR
  - `GET /wallet/balance?dgp_customer_id=...` — holdings
  - `GET /gold/transactions?customer_id=...` — ledger
- **Auth:** access token in admin config `Stores → Configuration → Techtic → Gold Price API`.
- **⚠️ Risk before production:** the base URL is hardcoded across:
  - [Controller/Onboard/Save.php](../app/code/Techtic/DigitalGold/Controller/Onboard/Save.php)
  - [Controller/Order/Buy.php](../app/code/Techtic/DigitalGold/Controller/Order/Buy.php)
  - [Controller/Order/Sell.php](../app/code/Techtic/DigitalGold/Controller/Order/Sell.php)
  - [Block/Transaction.php](../app/code/Techtic/DigitalGold/Block/Transaction.php)
  - Must be moved to admin config (`techtic/gold_price_api/base_url`) before shipping. Grep `igmb2c` to find every reference.

---

## Push notifications (mobile app)

### Attic MobileNotification
- **Module:** [app/code/Attic/MobileNotification](../app/code/Attic/MobileNotification/)
- **What:** push-notification backend for the mobile app. CSP whitelist references S3 (for notification images/assets) and external APIs.
- **Likely integrations:** Firebase Cloud Messaging (Android) + APNS (iOS). Look in the module's `Model/` for HTTP clients.

---

## Geo / localization

### MaxMind GeoIP2
- **Packages:** [app/code/GeoIp2](../app/code/GeoIp2/) + [app/code/MaxMind](../app/code/MaxMind/) (vendored libraries, not Composer-installed)
- **Used by:**
  - Magefan_GeoIp / Magefan_AutoCurrencySwitcher — country detection for currency auto-switch.
- **Setup:** the `.mmdb` database file typically sits in `var/` or the module's `data/` directory; needs periodic update.

---

## Social login

### Plumrocket SocialLoginFree + Magetop SocialLogin
- Two providers configured in parallel. Check admin which is enabled.
- **Plumrocket path:** Stores → Configuration → Plumrocket → Social Login.
- **Magetop path:** Stores → Configuration → Magetop Extensions → Social Login.
- **Typical providers:** Facebook, Google, Twitter, Apple — each needs an OAuth app registered externally; client id + secret go in admin config.

---

## Summary matrix

| System | Purpose | Module(s) | Admin config path |
|---|---|---|---|
| Razorpay | Payments | composer: razorpay/magento | Payment Methods → Razorpay |
| Twilio | OTP SMS + API | Mobileloginprotwilio; composer: twilio/sdk | Mobile Login Pro → SMS Gateways |
| MSG91 | OTP + bulk SMS | Mobileloginpromsg91; Meetanshi/Bulksms | Mobile Login Pro; `bulksms/apisetting` |
| Shiprocket | Shipping | Magecurious/Shiprocket | Carriers → Shiprocket |
| AWS S3 | Media storage | Composer aws-sdk-php | `env.php` remote_storage |
| AWS SES | Transactional email | Magetop/Smtp | System → SMTP |
| IGM Digital Gold API | Gold buy/sell | Techtic/DigitalGold | Techtic → Gold Price API |
| Firebase/APNS | Push notifications | Attic/MobileNotification | module-specific |
| MaxMind | GeoIP | GeoIp2 + MaxMind | Magefan GeoIp |
| Social OAuth | Login | Plumrocket/Magetop | Social Login |

---

## Adding a new integration — checklist

1. Prefer Composer over dropping code in `app/code/` — easier upgrades.
2. Create (or extend) a Techtic wrapper module — don't edit the 3rd-party.
3. Put credentials in `etc/adminhtml/system.xml` (encrypted fields use `backend_model="Magento\Config\Model\Config\Backend\Encrypted"`).
4. Read credentials via `ScopeConfigInterface::getValue('path/to/field')` — never hardcode URLs, keys, or endpoints.
5. Use `Magento\Framework\HTTP\Client\Curl` or an injected Guzzle client — not raw cURL.
6. Add a log category in `Model/Logger/` if the integration is chatty.
7. Test with a disabled toggle in system config so ops can turn it off without redeploy.
