# Requirements and hosting

## What you need

| Need | Detail |
|---|---|
| PHP | 7.4 is the oldest version supported. The newest, PHP 8.6, is supported too. See [PHP versions](#php-versions). |
| WordPress | 5.0 or later. See the table below for what each version unlocks. |
| PHP Redis extension | `phpredis`, also packaged as `php-redis` or `ext-redis`. |
| A Redis or Valkey server | One your web server can reach. |
| `WP_CACHE` | Set to `true` in `wp-config.php` for the page cache. |

Optional:

- **Brotli or zlib** in PHP, to compress stored pages.
- **PHP-FPM and curl**, for the background render of live blocks (see [Page cache](Page-cache#live-blocks)).
- **WP-Cron or a system cron** that runs reliably. Background refresh after an edit runs from cron.

## PHP versions

| | Version | Notes |
|---|---|---|
| Oldest supported | PHP 7.4 | The code is written to run on 7.4, and each release is held to that. |
| Newest supported | PHP 8.6 | The current release. The plugin has had dedicated work for it: see below. |
| Recommended | A PHP 8 release that still receives security fixes | Older versions run the plugin, but PHP itself is no longer patched |

Everything in between is supported.

Work done for the newest PHP, release by release:

| Version | What changed |
|---|---|
| 0.9.9 | Compatibility checks for PHP 8.6. A stored value that cannot be read, or whose class is no longer there, becomes a cache miss, not an error. |
| 0.9.10 | Writes of managed Apache rules are checked from start to finish, and a failed write is reported separately from a saved setting |
| 0.9.11 | Time budgets for cache clears and warming hold steady when the system clock changes |

The command line PHP is often a different version from the one your web server runs. Check both have the Redis extension. See [WP-CLI](WP-CLI).

## WordPress versions

| WordPress | Object and transient cache | Page cache and minification | Block cache |
|---|---|---|---|
| 5.0 to 6.4 | yes | no, pages render live | no |
| 6.5 to 6.8 | yes | no, pages render live | yes |
| 6.9 and later | yes | yes | yes |

The page cache stores the page from WordPress's own response buffer, which arrived in 6.9. On older versions the page cache settings are kept for when you upgrade, and nothing is stored or replayed in the meantime.

## The PHP Redis extension

On Debian or Ubuntu:

```bash
sudo apt install php-redis
```

Then restart PHP-FPM or your web server. Check both the web and command line PHP have it, since they can be different versions:

```bash
php -m | grep -i redis
```

The plugin shows a notice in wp-admin while the extension is missing. Without it nothing is cached: every request is served uncached, exactly as when no Redis server answers.

## Where Redis can run

### On the same machine

The simplest setup, and the fastest. Host `127.0.0.1`, port `6379`. If Redis listens on a Unix socket that PHP can read, the drop-ins try the socket first; the default path is `/var/run/redis/redis.sock` and `ACEREDIS_SOCKET` changes it.

Give Redis a memory limit and an eviction policy that suits a cache, for example:

```text
maxmemory 512mb
maxmemory-policy allkeys-lru
```

### On another server

Enter its host and port. Keep it on a private network and set a password. If the server uses access control lists, enter the user name too. Network latency is paid on every cache read, so keep it close to the web server.

### A managed service

Managed Redis and Valkey services work, including Amazon ElastiCache.

- Tick **TLS Encryption** if the service requires TLS in transit.
- **Cluster-mode and serverless endpoints are supported.** Every command the plugin sends names a single key, and reads that used to span keys are sent one key at a time, so the server never refuses a command for crossing slots.
- For the page cache drop-in, set the address in `wp-config.php`. Use the `tls://` prefix for TLS:

```php
define( 'ACEREDIS_PAGE_HOST', 'tls://my-cache.example.cache.amazonaws.com' );
define( 'ACEREDIS_PAGE_PORT', 6379 );
```

You are responsible for the service you choose: its cost, its terms and where it keeps data. The plugin sends it cache keys and the data being cached, which can include site content.

### Sharing one Redis between sites

Several sites can share a Redis. Give each its own database number, on the Connection tab and as a constant for the page cache drop-in, so their keys and flushes never meet:

```php
define( 'ACEREDIS_DB', 3 );
```

Page keys include the site's host name and object cache keys carry a per-site prefix and generation number, so sites sharing a database do not read each other's entries. A separate database is still cleaner, and it lets you inspect or empty one site alone.

Cluster-mode servers only have database 0. There, rely on the per-site keys.

## Hosting without Redis

Some shared hosting has no Redis and no way to add one. The plugin cannot cache anything there. Ask your host whether Redis or Valkey is available, or use a managed service the server is allowed to connect to.

## What the plugin connects to

- **Redis or Valkey**, at the address you configure, while caching is enabled.
- **Varnish**, only if one is found on `127.0.0.1:6081` or you name one. See [Varnish and CDNs](Varnish-and-CDNs).
- **Your own site**, when it warms or refreshes pages.

Nothing is sent to me or to any service I run. There is no telemetry and no licence check.
