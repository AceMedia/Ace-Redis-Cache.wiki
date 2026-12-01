# Changelog

The changelog is kept in one place: [`readme.txt`](https://github.com/AceMedia/Ace-Redis-Cache/blob/main/readme.txt) in the repository, under **Changelog**. Every release has an entry saying what changed and why.

The same file is the plugin's wordpress.org readme, so what you read there is what ships.

## Finding your version

- In wp-admin: **Plugins**, beside Ace Redis Cache.
- From a shell:

```bash
wp plugin get ace-redis-cache --field=version
```

## Changes worth knowing about before you update

| Version | Change | What to do |
|---|---|---|
| [0.14.0](https://github.com/AceMedia/Ace-Redis-Cache/releases/tag/v0.14.0) | Batched Redis object reads, request-only groups, safer generation clean-up and optional measured image priority. | Refresh a version-controlled object-cache drop-in. Theme developers can [measure an LCP image](Measured-image-priority) on staging. |
| [0.13.1](https://github.com/AceMedia/Ace-Redis-Cache/releases/tag/v0.13.1) | Public edge fragments have a Varnish setting. The source includes a paired Chromium benchmark for next-post prefetch. | Existing token-configured sites keep their opt-in. Check the Varnish ban result when changing the switch. |
| [0.13.0](https://github.com/AceMedia/Ace-Redis-Cache/releases/tag/v0.13.0) | Redis server counters and circuit-breaker state in Site Health, a privileged object cache preference, optional next-post prefetch using aggregate counts, and public text blocks for Varnish. Lens 1.4.4 can retain original images alongside responsive modern formats. |
| [0.12.0](https://github.com/AceMedia/Ace-Redis-Cache/releases/tag/v0.12.0) | ARC respects gzip and Brotli refusals and preserves existing `Vary` fields. The warmer can prioritise popular posts. Optional features cover an offline home screen, build-time critical CSS and Varnish public text fragments. | Compression negotiation takes effect on update. The new options are off by default. Update a version-controlled `advanced-cache.php` from the release. |
| [0.11.1](https://github.com/AceMedia/Ace-Redis-Cache/releases/tag/v0.11.1) | The page cache bypasses previews, Customizer changesets and editor requests before WordPress loads. OPcache priming skips files PHP has already loaded or cached. A site page flush also clears its stored timestamps. The Caching tab adds optional browser resource hints and an Ace Image Enhancer panel. | If you keep drop-ins in version control, update `advanced-cache.php` from this release. |
| [0.11.0](https://github.com/AceMedia/Ace-Redis-Cache/releases/tag/v0.11.0) | Redis Cluster support, optional scheduled page warming and a short-lived local tier for Redis. The settings screen has new sidebar actions. Single-server sites without Redis can select APCu. | Redis stays the default. If you keep drop-ins in version control, update both `advanced-cache.php` and `object-cache.php` from the release. Warming and the local tier are off by default. |
| 0.10.8 | Redis Sentinel support: give the plugin your sentinels and the service name and it follows the primary through a failover | Nothing, unless you run Sentinel |
| 0.10.7 | A code review release: the plugin passes the WordPress.org Plugin Check with no errors or warnings. Nothing about what is cached, or how, has changed. | Nothing, unless your code calls `wp_cache_get_runtime_stats()` or `wp_cache_reset_runtime_stats()`: they are now `aceredis_oc_get_runtime_stats()` and `aceredis_oc_reset_runtime_stats()`. |
| 0.10.6 | A page is stored on its first view, so the second view is a hit. New connection settings (username, socket, database, key prefix), Redis Health and OPcache panels, Varnish settings, optional cache tag headers and an optional Cloudflare integration. The plugin refreshes its own drop-ins on the first request after an update. | Nothing required. If you relied on pages being stored on their second view, return true from `aceredis_enable_first_pass_skip`. |
| 0.10.5 | New WP-CLI commands (`status`, `flush`, `purge`, `warm`, `dropin`, `enable`, `disable`, `settings`), settings export and import, Site Health tests, and functions for keeping your own object cache groups in Redis | Nothing. All additions. |
| 0.10.4 | The cache can only be switched on once Redis answers. `X-AceRedisCache` now ends with a reason when a page was not cached, in the form `BYPASS; reason=...`. Deactivating removes the plugin's drop-ins. Hits answer conditional requests with `304`. New `ACEREDIS_DISABLED` off switch. | If a script or monitor reads the old values such as `BYPASS private`, update it to the new form |
| 0.10.3 | No fatal error on servers without the PHP Redis extension. With it missing, every request is served uncached. | Update if you are on anything earlier |
| 0.10.0 | Every constant, hook, function and WP-CLI command moved to the single `aceredis` prefix | Rename `ACE_REDIS_*`, `ACE_OC_*` and `ACE_RC_*` constants in `wp-config.php` to `ACEREDIS_*`. Use `wp aceredis ...`. Cached pages and objects are unaffected. |
| 0.9.1 | Saving a post no longer flushes the whole object cache | Nothing, unless your code relied on that flush. `ACEREDIS_OC_FLUSH_ON_POST_CHANGE` brings it back. |
| 0.9.0 | Logged-in page cache, signed-in object cache reads and the wp-admin query cache added | All optional |
| 0.8.15 | New installs start with caching off. Password-protected and private responses are never cached. The page cache needs WordPress 6.9. | Enable the cache explicitly on a new install |
| 0.8.14 | Every object cache key has a maximum lifetime, one day by default | Raise **Object Cache Max TTL** if you rely on longer transients |
| 0.8.12 | Object cache flush became a single counter increment. The key format changed. | The first request after updating starts from an empty object cache |

## After any update

1. The plugin refreshes its own drop-ins on the first request after the update. Check with `wp aceredis dropin status`.
2. Request a page twice signed out and confirm it still reaches `HIT`.

## Following development

- [Commits](https://github.com/AceMedia/Ace-Redis-Cache/commits/main)
- [Open issues](https://github.com/AceMedia/Ace-Redis-Cache/issues), where planned work is written up
