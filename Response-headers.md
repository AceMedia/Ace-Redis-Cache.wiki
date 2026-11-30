# Response headers

The plugin tells you what it did with each request in the response headers. They are the first thing to look at when something is not as you expect.

```bash
curl -sI https://example.com/ | grep -i -E 'x-ace|cache-control|age'
```

## X-AceRedisCache

The result from the page cache.

| Value | Meaning |
|---|---|
| `MISS` | No stored copy was used. The page was rendered, and stored if it was allowed to be. |
| `HIT` | Served from the page cache by the plugin, after WordPress loaded |
| `HIT-COMPRESSED` | As `HIT`, sent as the stored compressed copy |
| `HIT (advcache)` | Served by the drop-in before WordPress loaded |
| `HIT (advcache, stale)` | As above, a stale copy. Its refresh has been queued. |
| `BYPASS private` | A password-protected post, or a response marked private or no-store |
| `BYPASS donotcachepage` | The page defined `DONOTCACHEPAGE` |
| `BYPASS param` | The request carried `?aceredis_nocache=1` |
| `BYPASS preview` | A preview or the Customizer |
| `BYPASS crawler` | A crawler rule sent this request to a live render |

No `X-AceRedisCache` header at all means the page cache never started for the request: the visitor was signed in, the request was not a `GET`, the route is excluded, the page cache is off, or WordPress is older than 6.9.

## X-Ace-Early

What the `advanced-cache.php` drop-in did before WordPress loaded. It appears once the drop-in has connected to Redis.

| Value | Meaning |
|---|---|
| `HIT` | Found a fresh stored page |
| `HIT stale` | Found a stale stored page inside its grace window |
| `HIT filled` | Found a page with live blocks and filled them from their microcache copies |
| `HIT filled stale-block` | As above, using an older copy of at least one block, which is being re-rendered in the background |
| `MISS no-connection` | Could not connect to Redis |
| `MISS no-tokens` | Connected, but this site's key details are not in that Redis database |
| `MISS no-key` | No stored copy of this page |
| `MISS stale` | The copy is stale and `ACEREDIS_EARLY_STALE` is false |
| `MISS dynamic` | The page has live blocks with no usable copy |
| `MISS undecodable` | The stored copy could not be decoded here |
| `MISS uninspectable` | The stored copy could not be checked for live blocks |
| `BYPASS path` | The path is one the plugin said must not be served from cache |
| `BYPASS crawler` | A crawler rule matched |

Every value ends `; dark-launch` until `ACEREDIS_EARLY_SERVE` is set to `true`. In dark launch the drop-in reports what it would have done and then lets WordPress handle the request.

No `X-Ace-Early` header means the drop-in stood aside before looking: a login or basket cookie, a non-`GET` request, a REST or admin path, `WP_CACHE` not set, or the Redis extension missing.

## X-AceRedisCache-Variant

Sent to signed-in visitors when the [logged-in page cache](Logged-in-page-cache) covers them. It names the copy: `li-admin`, `li-editor`, `li-reader` or `li-customer`, with `-ab` when the toolbar is showing.

## X-AceRedisCache-Skip

Sent to signed-in visitors on a `MISS` when the page was not stored, with the reason. See [Page cache](Page-cache#pages-the-plugin-refuses-to-store) and [Logged-in page cache](Logged-in-page-cache#when-a-page-is-not-stored).

## X-Ace-Block-Cache

One entry per cached block type on the page: `hit`, `miss`, `skip` or `live-<reason>`. Send the request header `X-Ace-Block-Cache-Debug: 1` to have the block names included. See [Block cache](Block-cache).

## Browser cache headers

With **Browser Cache Headers** on, page cache hits also send:

| Header | Value |
|---|---|
| `Cache-Control` | `public` with the max-age you set |
| `Expires` | Now plus the max-age |
| `Vary` | `Cookie` |

## Meta headers

Off by default. Turn on **cache meta headers** beside the browser cache setting while you are debugging, and off again afterwards.

| Header | Meaning |
|---|---|
| `X-AceRedisCache-Age` | Seconds since the page was stored |
| `Age` | The same, as the standard header. Hits only. |
| `X-AceRedisCache-TTL-Remaining` | Seconds until the stored copy expires |
| `X-AceRedisCache-Orig-TTL` | The lifetime it was stored with |
| `X-AceRedisCache-Compression` | How the stored copy is compressed |
| `X-AceRedisCache-Dynamic` | `on` when the page has live blocks |
| `X-AceRedisCache-Dynamic-Count` | How many live blocks |
| `X-AceRedisCache-Dynamic-Miss` | How many were rendered on this request |
| `X-AceRedisCache-Dynamic-MicroHits` | How many came from the microcache |
| `X-AceRedisCache-Dynamic-Capped` | `1` when the page had more live blocks than the limit |

## Request headers that force a fresh render

You will see the first, second and fourth in your access logs. They mark requests the plugin makes to your own site.

| Header | Sent by |
|---|---|
| `X-AceRedis-Prime` | The refresher, re-rendering a page |
| `X-AceRedis-Sitemap-Prime` | The sitemap warmer |
| `X-AceRedis-Refresh` | Nothing in the plugin. Send it yourself to have a page rendered fresh and stored again. |
| `X-AceRedis-Dyn` | The background render of a live block |

Requests carrying any of them always reach WordPress and are never answered from the cache. If a proxy in front of the site caches pages, let these through to PHP. See [Varnish and CDNs](Varnish-and-CDNs).

## In the page source

With `WP_DEBUG` on, a page that was rendered but not stored ends with a comment giving the reason:

```html
<!-- AceRedisCache: page_cache=SKIP reason=empty_main -->
```
