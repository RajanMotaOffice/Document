# Dev Setup & Commands

Everything you need to run, rebuild, and debug this Magento 2.4.6 project locally.

## Prerequisites

- **PHP 8.1** (Magento 2.4.6 supports 8.1; 8.2 has known issues with some 3rd-party modules here)
- **Composer 2.x**
- **MySQL 8.0** or MariaDB 10.6+
- **Redis** (recommended for cache + session) — optional, file-based also works
- **Elasticsearch 7.17** or OpenSearch 1.x (required for catalog search)
- **Node.js 16+** (only for building static assets if you modify LESS)
- **Credentials for paid Composer repos** — [auth.json](../auth.json) needs:
  - Magento Marketplace keys for `repo.magento.com`
  - Amasty token for `composer.amasty.com`

## Initial install

```bash
# 1. Install PHP dependencies
composer install

# 2. Configure app/etc/env.php (DB, cache, redis, search) — usually copied from env.php.sample
# 3. Run Magento installer (first time only)
bin/magento setup:install \
    --base-url=http://localhost/ \
    --db-host=localhost --db-name=jewellery --db-user=root --db-password=... \
    --admin-firstname=Admin --admin-lastname=Admin --admin-email=admin@example.com \
    --admin-user=admin --admin-password=... \
    --language=en_US --currency=INR --timezone=Asia/Kolkata \
    --use-rewrites=1 --search-engine=elasticsearch7 \
    --elasticsearch-host=localhost --elasticsearch-port=9200

# 4. Enable all modules
bin/magento module:enable --all

# 5. Run upgrades (sets up all module schemas)
bin/magento setup:upgrade

# 6. Compile DI and deploy static content
bin/magento setup:di:compile
bin/magento setup:static-content:deploy en_US -f

# 7. Reindex and flush
bin/magento indexer:reindex
bin/magento cache:flush
```

## The command cheat sheet

### After editing XML (di.xml, events.xml, routes.xml, system.xml, layout/*.xml)
```bash
bin/magento cache:clean config
bin/magento cache:clean layout
# If you changed di.xml or class signatures in production/default mode:
rm -rf generated/code/* generated/metadata/*
bin/magento setup:di:compile
```

### After editing PHP class signatures (constructors)
```bash
rm -rf generated/code/* generated/metadata/*
bin/magento setup:di:compile
bin/magento cache:flush
```

### After editing theme files (phtml, less, js in `app/design/`)
```bash
# Dev mode: just clear static cache
rm -rf pub/static/frontend/* var/view_preprocessed/*
bin/magento cache:clean full_page

# Production mode: must deploy
bin/magento setup:static-content:deploy en_US -f
```

### After editing db_schema.xml or data patches
```bash
bin/magento setup:upgrade
bin/magento cache:flush
```

### After adding a new Techtic module
```bash
bin/magento module:enable Techtic_<Name>
bin/magento setup:upgrade
bin/magento setup:di:compile  # if it has di.xml
bin/magento cache:flush
```

## Deploy modes

Magento has three modes, controlled by `bin/magento deploy:mode:set <mode>`:

| Mode | Use for | Compile DI? | Deploy static? | Errors? |
|---|---|---|---|---|
| `developer` | Local dev | No (JIT) | No (live) | Verbose |
| `default` | Staging | Optional | Optional | Minimal |
| `production` | Prod | **Required** | **Required** | Silent |

Switch to developer mode for daily work:
```bash
bin/magento deploy:mode:set developer
```

## Cache & indexer

```bash
# List all caches and their state
bin/magento cache:status

# Clean vs flush
bin/magento cache:clean          # clears Magento-tagged entries only (safe, faster)
bin/magento cache:flush          # nukes the whole cache backend (also clears other app data in Redis!)

# Indexers — re-run after bulk data changes, price updates, catalog imports
bin/magento indexer:status
bin/magento indexer:reindex
bin/magento indexer:set-mode schedule   # batch reindex via cron (recommended for prod)
```

## Cron

Cron drives: Techtic_PriceBreakup auto-updates, Plumrocket review reminders, Gold Harvesting installment reminders, email queue, indexer schedule mode.

```bash
# Run all cron groups once (for testing)
bin/magento cron:run

# In production, install system cron to call this every minute:
# * * * * * /usr/bin/php /path/to/project/bin/magento cron:run 2>&1
```

## Enabling / disabling modules

```bash
# Show all modules + status
bin/magento module:status

# Disable a troublesome 3rd-party module for debugging
bin/magento module:disable Webkul_VendorDropship
bin/magento setup:upgrade
bin/magento cache:flush

# Re-enable
bin/magento module:enable Webkul_VendorDropship
bin/magento setup:upgrade
```

When **reproducing a bug caused by module interactions**, disable suspects one at a time — this codebase has 130+ modules and preferences can silently shadow each other.

## Logs to tail while debugging

```bash
# All uncaught exceptions
tail -f var/log/exception.log

# General info/debug log (debug only if developer mode)
tail -f var/log/debug.log
tail -f var/log/system.log

# Magento framework logs
tail -f var/log/support_report.log

# Razorpay payment callbacks
tail -f var/log/razorpay.log   # if plugin logs there

# Check nginx/apache + PHP-FPM error logs too
```

## Common tasks

### Find who subscribes to an event
```
grep -r --include='events.xml' 'event_name_here' app/code/ vendor/magento/
```

### Find who plugs a class
```
grep -r --include='di.xml' 'Full\\Class\\Name' app/code/ vendor/
```

### Find a route's controller
Given URL `/digitalgold/order/buy`:
1. `digitalgold` → front name → look up in `etc/frontend/routes.xml` across all modules → it's Techtic_DigitalGold.
2. Path `order/buy` → class `Techtic\DigitalGold\Controller\Order\Buy::execute()`.

### Rebuild an ailing install from scratch (dev only)
```bash
rm -rf generated/code/* generated/metadata/* var/cache/* var/page_cache/* var/view_preprocessed/* pub/static/_cache/* pub/static/frontend/* pub/static/adminhtml/*
bin/magento setup:upgrade
bin/magento setup:di:compile
bin/magento cache:flush
bin/magento indexer:reindex
```

## Things that will bite you

1. **Forgetting to flush cache after XML changes.** Magento caches compiled layouts and DI — stale config = ghost bugs.
2. **Changing a constructor without recompiling.** In `default`/`production` mode, DI is compiled ahead of time. Until you recompile, Magento tries to build the class with old args → fatal.
3. **Editing `vendor/`.** Composer re-pulls and overwrites. Always patch via a Techtic plugin/preference in `app/code/`.
4. **Editing parent theme (`Smartwave/porto`).** Theme updates can overwrite. Edit `porto_child`.
5. **Running `cache:flush` in shared Redis.** If the same Redis holds sessions or other app cache, this clears them too. Prefer `cache:clean`.
6. **Running `setup:static-content:deploy` in dev mode.** It dumps static files and masks live-compile changes until you clear `pub/static/`.
7. **Forgetting `auth.json`.** `composer install` on a fresh checkout will fail without Marketplace + Amasty credentials.

## Quick health check

```bash
# Everything enabled?
bin/magento module:status | grep "List of disabled modules"

# Indexers happy?
bin/magento indexer:status

# Cache state?
bin/magento cache:status

# Cron ran recently?
tail -20 var/log/cron.log
```

If those four look healthy, the app should at least boot.
