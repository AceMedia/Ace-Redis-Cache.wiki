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

1. Load a wp-admin page as an administrator, so the plugin refreshes its drop-ins. If your deploy copies them, copy the new ones.
2. Request a page twice signed out and confirm it still reaches `HIT`.

## Following development

- [Commits](https://github.com/AceMedia/Ace-Redis-Cache/commits/main)
- [Open issues](https://github.com/AceMedia/Ace-Redis-Cache/issues), where planned work is written up
