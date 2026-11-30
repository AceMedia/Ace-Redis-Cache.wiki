Welcome to the Ace-Redis-Cache wiki!

# Ace Redis Cache

**Ace Redis Cache** is a page cache and object cache for WordPress, backed by Redis or Valkey.

I wrote it for the sites I run and I maintain it myself. This wiki is the manual: what each part does, how to set it up, and what to check when a page will not cache.

It provides:

- A page cache for guest traffic, served before WordPress boots when you switch that on
- An object cache drop-in that keeps WordPress's object cache and transients in Redis
- Live blocks inside cached pages, with an optional short microcache
- A block cache for expensive blocks such as query loops and product grids
- An optional page cache for signed-in visitors, with the toolbar and nonces swapped per visitor
- Background refresh when content changes, so visitors keep getting a stored page while a new one is rendered
- Purges mirrored to a Varnish in front of the site
- WooCommerce guards: basket, checkout and account are never cached
- Multisite support with network-level settings
- No telemetry

---

## Quick start

1. Install the PHP Redis extension and have a Redis or Valkey server your web server can reach.
2. Install and activate the plugin.
3. Open **Settings > Ace Redis Cache**, enter the connection details and test them on the **Diagnostics** tab.
4. Tick **Enable Cache** and choose what to cache on the **Caching** tab.
5. Add this to `wp-config.php`:

```php
define( 'WP_CACHE', true );
```

6. Load a page twice while signed out. The second response should carry `X-AceRedisCache: HIT`.

The full walk-through is on [Installation](Installation).

---

## Important notes (read this)

Some things people run into are how the plugin is meant to behave, not faults.

- **You need a Redis server.** The plugin does not come with one. If your host has no Redis or Valkey, see [Requirements and hosting](Requirements-and-hosting).
- **A fresh install caches nothing.** Caching is off until you tick Enable Cache.
- **The page cache needs WordPress 6.9 or later.** On older versions pages render live and only the object and transient caches work.
- **Signed-in visitors get live pages** unless you turn on the [logged-in page cache](Logged-in-page-cache).
- **A page that never says HIT** usually has a reason the plugin can tell you. See [Troubleshooting](Troubleshooting#a-page-never-shows-hit).

---

## What Ace Redis Cache is (and is not)

**It is:**

- A page cache and an object cache that share one Redis
- Built for sites where content changes often and traffic arrives in bursts
- Careful about what it stores: private, protected, empty and half-rendered pages are refused

**It is not:**

- A Redis server or a hosting service
- A CDN
- An image optimiser or a script bundler

---

## Tested at scale

In production for four years, across client sites that handle hundreds of millions of hits over single busy weekends. More on [Tested at scale](Tested-at-scale).

---

## Wiki structure

**Setting up**

- **[Installation](Installation)**: install, connect, switch on, check it works
- **[Requirements and hosting](Requirements-and-hosting)**: PHP, WordPress, the Redis extension and where Redis can run
- **[Drop-ins](Drop-ins)**: the two files in `wp-content`, who writes them and when
- **[Configuration reference](Configuration-reference)**: every setting and its default

**The caches**

- **[Page cache](Page-cache)**: what is cached, what never is, early serve, live blocks, stale-while-revalidate
- **[Object cache](Object-cache)**: groups, limits, lifetimes, who reads and who writes
- **[Logged-in page cache](Logged-in-page-cache)**: cached pages for signed-in visitors
- **[Block cache](Block-cache)**: stored HTML for expensive blocks
- **[Purging and refresh](Purging-and-refresh)**: what an edit does, soft purges, the refresher

**Your stack**

- **[Varnish and CDNs](Varnish-and-CDNs)**
- **[WooCommerce](WooCommerce)**
- **[Multisite](Multisite)**

**Reference**

- **[WP-CLI](WP-CLI)**
- **[Constants and filters](Constants-and-filters)**
- **[Response headers](Response-headers)**
- **[Tested at scale](Tested-at-scale)**
- **[Changelog](Changelog)**

**Help**

- **[Troubleshooting](Troubleshooting)**
- **[FAQ](FAQ)**
- **[Reporting problems](Reporting-Problems)**
