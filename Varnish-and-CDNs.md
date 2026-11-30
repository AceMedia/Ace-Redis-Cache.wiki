# Varnish and CDNs

Ace Redis Cache is the cache nearest to WordPress. Many sites have another in front: Varnish on the same server, or a CDN at the edge. Two layers work well together as long as they agree on when a page has changed.

## Varnish

### What the plugin does

Every page cache purge is mirrored to Varnish as a ban for the same pages:

| In the plugin | In Varnish |
|---|---|
| Specific paths purged | A ban for each path, anchored so `/news/` does not also ban `/news/archive/` |
| Everything cleared | The whole host is banned |
| Soft purge | The whole host is banned |
| A background refresh stores a new copy of a page | That page is banned, so visitors get the new copy at once |

### Detection

Varnish is looked for on `127.0.0.1:6081`, at most once every ten minutes. A site with no Varnish there is unaffected.

```php
define( 'ACEREDIS_VARNISH', true );              // or false, or 'auto' (the default)
define( 'ACEREDIS_VARNISH_HOST', '10.0.0.5:6081' );
```

Filters: `aceredis_varnish_enabled`, `aceredis_varnish_hosts` (for more than one Varnish) and `aceredis_varnish_ban_on_refresh`. To ban the whole site from your own code:

```php
do_action( 'aceredis_cache_varnish_ban_site' );
```

### What your VCL needs

The plugin sends a `PURGE` request whose target is a regular expression. Your VCL must turn that into a ban for the host, and accept `PURGE` from the web server:

```vcl
acl purge {
    "localhost";
    "127.0.0.1";
}

sub vcl_recv {
    if (req.method == "PURGE") {
        if (!client.ip ~ purge) {
            return (synth(405, "Not allowed"));
        }
        ban("req.http.host == " + req.http.host + " && req.url ~ " + req.url);
        return (synth(200, "Banned"));
    }
}
```

Two additions I recommend:

```vcl
sub vcl_recv {
    # Background refreshes must reach PHP, not be answered from Varnish.
    if (req.http.X-AceRedis-Prime) {
        return (pass);
    }
}

sub vcl_backend_response {
    # Do not keep a stale copy for long: the fresh one is seconds away.
    if (beresp.http.X-AceRedisCache ~ "stale") {
        set beresp.ttl = 10s;
    }
}
```

### Reading headers through Varnish

Varnish stores the response headers along with the page. An `X-AceRedisCache: MISS` seen through Varnish may be a week old: it is the header from the request that filled Varnish, replayed. To see what the origin is doing, ask for a URL Varnish has not stored, or send the request to the web server directly.

## CDNs

The plugin does not talk to any CDN. What it gives you is the hooks to do so, and behaviour that suits being behind one.

### Purging the CDN when a page changes

```php
add_action( 'aceredis_paths_invalidated', function ( $paths ) {
	my_cdn_purge_paths( (array) $paths );
} );

add_action( 'aceredis_cache_cleared', 'my_cdn_purge_everything' );
add_action( 'aceredis_page_epoch_bumped', 'my_cdn_purge_everything' );
```

### Letting the CDN cache pages

Turn on **Browser Cache Headers** and hits are sent with `Cache-Control: public` with a `max-age` and an `s-maxage`. Only do this if you purge the CDN as above, or you are happy for the edge to serve a page until its lifetime ends.

### Things that go wrong behind a CDN

| Symptom | Cause | Fix |
|---|---|---|
| Live blocks stop refreshing, or pages with them always go to WordPress | The background render calls the site by its public name and the CDN or its firewall turns it away | `define( 'ACEREDIS_EARLY_REFRESH_ADDR', '127.0.0.1' );` |
| Separate `http` and `https` copies, or redirects stored in the wrong scheme | The origin does not know the visitor used HTTPS | Have the CDN or proxy send `X-Forwarded-Proto: https`. The drop-in reads it. |
| Mobile visitors get the desktop page | The CDN caches one copy for all devices while the plugin keeps two | Vary the CDN cache by device, or serve the same markup to both |
| Signed-in users see guest pages | The CDN is caching pages for requests that carry WordPress cookies | Bypass the CDN cache when a `wordpress_logged_in_` cookie is present |
| The header says `MISS` on every request | You are reading a header the CDN stored | Check the origin directly |

### Campaign links

Tracking parameters such as `utm_source`, `gclid` and `fbclid` are dropped from the cache key, so a paid landing is served the same stored page as the clean URL. If your CDN can ignore the same parameters, set it to, and both layers benefit. The list is on [Page cache](Page-cache#query-strings).
