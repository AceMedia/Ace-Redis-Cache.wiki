Welcome to the Ace-Redis-Cache wiki!

[![Ace Redis Cache: WordPress, answered from memory. A free Redis page cache and object cache for WordPress.](img/brand/arc-banner-dark.png)](https://arc.acemedia.ninja/)

<div align="center">

**[Install](Installation)** · **[Configure](Configuration-reference)** · **[Troubleshoot](Troubleshooting)** · **[FAQ](FAQ)** · **[Website](https://arc.acemedia.ninja/)**

</div>

---

I wrote Ace Redis Cache for the sites I run, and I maintain it myself. This wiki is the manual: what each part does, how to set it up, and what to check when a page will not cache.

## One plugin, two caches, three ways a page comes back

| | What the visitor gets | What it costs you |
|---|---|---|
| **Hit** | The stored page, straight from Redis | Almost nothing. With early serve on, WordPress never boots. |
| **Stale** | The stored page, at once, while a new copy is built behind the scenes | One background render, however many visitors arrive |
| **Miss** | A freshly rendered page, which is then stored | One full render, helped by the object cache |

Read more: [Page cache](Page-cache) and [Object cache](Object-cache).

## Where it parts company with other page caches

| | |
|---|---|
| **[Signed-in visitors get cached pages too](Logged-in-page-cache)** | Each visitor group shares its own stored copy, with the toolbar rendered fresh and every security token replaced for the person viewing |
| **[Stale pages are served while they refresh](Purging-and-refresh)** | An edit refreshes pages rather than wiping them, so nobody queues behind a rebuild |
| **[Drop-ins that step aside](Drop-ins)** | If Redis cannot be reached, the page renders normally. A cache fault should never become a white screen. |
| **[At home on managed Redis](Requirements-and-hosting)** | TLS, Valkey, Redis Sentinel, and managed cluster-mode services such as ElastiCache Serverless |

Also in the box: [live blocks](Page-cache#live-blocks), a [block cache](Block-cache), [WooCommerce](WooCommerce) guards, [Varnish](Varnish-and-CDNs) support, [multisite](Multisite), [WP-CLI](WP-CLI) commands, Site Health tests and no telemetry. Optional layers stay off until you enable them.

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

[![A click through the four tabs of the settings screen, ending on a passed connection test](img/settings/settings-tour.gif)](img/settings/settings-tour.gif)

---

## Important notes (read this)

Some things people run into are how the plugin is meant to behave, not faults.

- **You need a Redis server.** The plugin does not come with one. If your host has no Redis or Valkey, see [Requirements and hosting](Requirements-and-hosting).
- **A fresh install caches nothing.** Caching is off until you tick Enable Cache.
- **The page cache needs WordPress 6.9 or later.** On older versions pages render live and only the object and transient caches work.
- **Signed-in visitors get live pages** unless you turn on the [logged-in page cache](Logged-in-page-cache).
- **A page that never says HIT** has a reason, and the `X-AceRedisCache` header gives it. See [Troubleshooting](Troubleshooting#a-page-never-shows-hit).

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

## Shaped by very busy weekends

Four years in production, and more than 5.6 billion cache hits answered from Redis across the sites running it. More on [Tested at scale](Tested-at-scale).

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
- **[Hook examples](Hook-examples)**: fifteen worked examples you can paste into a plugin
- **[Response headers](Response-headers)**
- **[Tested at scale](Tested-at-scale)**
- **[Changelog](Changelog)**

**Help**

- **[Troubleshooting](Troubleshooting)**
- **[FAQ](FAQ)** · **[Website](https://arc.acemedia.ninja/)**
- **[Reporting problems](Reporting-Problems)**
