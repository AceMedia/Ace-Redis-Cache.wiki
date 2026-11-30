# Installation

Ace Redis Cache installs like any plugin. It does nothing until you connect it to Redis and switch it on, so you can install it on a live site and set it up at your own pace.

The plugin:

- starts with caching off on a fresh install;
- writes its two drop-ins only when you turn on the cache they belong to;
- never overwrites a drop-in it did not write;
- sends nothing anywhere except the Redis server you give it.

## Before you start

You need the PHP Redis extension and a Redis or Valkey server. Check both first: [Requirements and hosting](Requirements-and-hosting).

```bash
php -m | grep -i redis
```

```bash
redis-cli -h 127.0.0.1 -p 6379 ping
```

The first should print `redis`, the second `PONG`. Without the extension the plugin loads but caches nothing.

## 1. Install the plugin

Clone the repository into your plugins folder:

```bash
git clone https://github.com/AceMedia/Ace-Redis-Cache.git wp-content/plugins/ace-redis-cache
```

Or upload a release zip under **Plugins > Add New > Upload Plugin**.

Activate it. On multisite, network activate it if you want one set of settings for the whole network (see [Multisite](Multisite)).

## 2. Connect to Redis

Open **Settings > Ace Redis Cache**. On a network it is under **Network Admin > Settings**.

On the **Connection** tab:

| Field | What to enter |
|---|---|
| Redis Host | Host name or IP address. `127.0.0.1` for a Redis on the same machine. |
| Redis Port | `6379` unless your server says otherwise. |
| Password | The AUTH password, or empty. |
| TLS Encryption | Tick it for a server that requires TLS, which most managed services do. |
| Username | Only if your Redis uses access control lists and has given you a user name |
| Unix socket path | If Redis listens on a socket, its path. Used in place of the host and port. |
| Database number | `0` unless several sites share the server |
| Key prefix | Optional. Keeps the object caches of two installs on one Redis database apart. |

[![The Connection tab of the settings screen](img/settings/settings-connection.png)](img/settings/settings-connection.png)

Save, then open the **Diagnostics** tab and run the connection test. Fix the connection before going further: every other step depends on it.

[![The Diagnostics tab after a passed connection test](img/settings/settings-diagnostics.png)](img/settings/settings-diagnostics.png)

The plugin holds you to that. Saving with the cache enabled, or with new connection details, tests the connection first. If the test fails, your previous settings are kept and the message says what failed.

## 3. Switch it on

Back on the **Connection** tab, tick **Enable Cache** and save.

On the **Caching** tab choose what to cache:

| Switch | What it does | Drop-in it installs |
|---|---|---|
| Page Cache | Stores whole pages for guests | `advanced-cache.php` |
| Object Cache | Stores WordPress's object cache in Redis | none on its own |
| Transient Cache | Sends transients to Redis through the object cache drop-in | `object-cache.php` |

For a full setup, turn on all three.

[![The Caching tab with the page cache, object cache and transient cache switched on](img/settings/settings-caching.png)](img/settings/settings-caching.png)

## 4. Tell WordPress to load the page cache

Add this to `wp-config.php`, above the line that says to stop editing:

```php
define( 'WP_CACHE', true );
```

Without it WordPress never loads `advanced-cache.php`. The Diagnostics tab tells you if it is missing.

## 5. Optional: serve hits before WordPress boots

By default a cached page is served by the plugin, after WordPress has loaded. To have the drop-in answer hits before WordPress loads at all, add:

```php
define( 'ACEREDIS_EARLY_SERVE', true );
```

Until you do, the drop-in only reports what it would have done, in the `X-Ace-Early` response header ending `; dark-launch`. That lets you confirm it finds your pages before you rely on it. See [Page cache](Page-cache#early-serve).

The page cache drop-in runs before WordPress and cannot read the settings. If Redis is anywhere other than `127.0.0.1:6379` database 0, it needs the same details as constants. The settings screen and Site Health print the exact lines for your settings, ready to copy:

```php
define( 'ACEREDIS_HOST', 'redis.internal' );
define( 'ACEREDIS_PORT', 6379 );
define( 'ACEREDIS_DB', 3 );
```

## 6. Check it works

Signed out, request the same page twice:

```bash
curl -sI https://example.com/ | grep -i x-ace
```

The first response says `X-AceRedisCache: MISS`. The second says `HIT`, or `HIT (advcache)` when early serve is on. A page is stored the first time it is viewed.

Whenever a page is not served from the cache, the header says why. See [Response headers](Response-headers#x-acerediscache).

If it stays on `MISS`, go to [Troubleshooting](Troubleshooting#a-page-never-shows-hit).

## Deploying from version control

If your `wp-content` is built from a repository on each deploy, the drop-ins the plugin wrote will not be in the new release. Install them as a deploy step:

```bash
wp aceredis dropin install all
```

Or copy both files:

```bash
cp wp-content/plugins/ace-redis-cache/assets/dropins/object-cache.php wp-content/object-cache.php
```

```bash
cp wp-content/plugins/ace-redis-cache/assets/dropins/advanced-cache.php wp-content/advanced-cache.php
```

Do the same after every plugin update, so the drop-ins never fall behind the plugin. See [Drop-ins](Drop-ins).

## Updating

Update the plugin as usual. On the first request after the update, of any kind, the plugin replaces its own drop-ins with the new versions. Cached pages and objects already in Redis are kept unless the release notes say a key format changed.

## Removing it

1. Deactivate the plugin. That clears the cache and removes its own `object-cache.php` and `advanced-cache.php` from `wp-content`. A drop-in that belongs to something else is never touched.
2. Remove `WP_CACHE` and any `ACEREDIS_*` constants from `wp-config.php`. The plugin never writes to that file, so it does not remove them either.
3. Delete the plugin. That removes its settings.

Activating again puts the drop-ins back as your saved settings ask.

To take the cache out of the way without deactivating anything, see the [emergency off switch](Troubleshooting#the-site-is-slow-or-broken-and-i-need-the-cache-out-of-the-way-now).
