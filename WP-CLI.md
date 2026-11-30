# WP-CLI

The plugin adds its commands under `wp aceredis`.

Run WP-CLI with a PHP that has the Redis extension. The command line PHP is often a different version from the one your web server uses:

```bash
wp eval 'var_dump( extension_loaded( "redis" ) );'
```

## Block cache

### Stats

```bash
wp aceredis block-cache stats
```

Shows, for each cached block type: hits, misses, average render time on a miss, render time saved and database queries saved. Then a total.

| Option | Meaning |
|---|---|
| `--days=<n>` | How many days to include, 1 to 8. Default 7. |
| `--format=json` | Output JSON with the enabled state and the stats |

```bash
wp aceredis block-cache stats --days=1 --format=json
```

### Flush

```bash
wp aceredis block-cache flush
```

Retires every stored block. Pages are not touched.

## Autoloaded options

Options marked to autoload are read on every request and are part of what the object cache stores. A bloated autoload set makes every uncached request slower, and can grow past what the object cache will hold in one value.

### See the largest

```bash
wp aceredis autoload-top
```

Lists the 20 largest autoloaded options with their size in bytes.

### Stop options autoloading

```bash
wp aceredis trim-autoload --names=some_plugin_log,another_big_option
```

Sets the named options to not autoload. They still exist and are still read when asked for. Options WordPress cannot start without (`siteurl`, `home`, `active_plugins`, `rewrite_rules`, `cron` and a few more) are refused.

Only do this for options you recognise. An option that is read on every page is better left autoloaded.

## Doing other things from the command line

There are no dedicated commands for these yet, but the functions are available through `wp eval`.

Mark every page stale and let the refresher rebuild them:

```bash
wp eval 'var_dump( aceredis_soft_purge_page_cache( true ) );'
```

Refresh known pages:

```bash
wp eval 'var_dump( aceredis_refresh_urls( array( home_url( "/" ) ) ) );'
```

Purge one URL:

```bash
wp eval 'do_action( "aceredis_cache_purge_url", home_url( "/pricing/" ) );'
```

Flush the object cache, using WordPress's own command:

```bash
wp cache flush
```

## Cron

Background refresh after an edit runs from cron. To run what is due now:

```bash
wp cron event run --due-now
```

To see the plugin's scheduled events:

```bash
wp cron event list | grep aceredis
```
