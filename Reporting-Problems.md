# Reporting problems

I read every issue. A report with the details below can usually be answered in one reply. One without them usually starts with me asking for them.

## Before you report

- Work through [Troubleshooting](Troubleshooting). Most "never says HIT" reports are answered by the steps there.
- Make sure the drop-ins match the plugin version. See [Drop-ins](Drop-ins#checking-their-state).
- Search the [open and closed issues](https://github.com/AceMedia/Ace-Redis-Cache/issues?q=is%3Aissue).

## What to include

**Versions**

```bash
wp plugin get ace-redis-cache --field=version
```

```bash
wp core version
```

```bash
php -v
```

```bash
php --ri redis | head -5
```

**The plugin's own report**

```bash
wp aceredis status
```

Or copy the Ace Redis Cache section from **Tools > Site Health > Info**. It lists the settings without the password.

**Where Redis runs.** Same machine, another server or a managed service. Redis or Valkey, and its version. Whether it uses TLS, and whether it is a cluster-mode endpoint.

**What is in front of WordPress.** Varnish, a CDN, a load balancer, or nothing.

**The response headers** of the page in question, requested signed out, twice:

```bash
curl -sI https://example.com/the-page/ | grep -i -E 'x-ace|cache-control|age|set-cookie'
```

**The skip reason**, if the page is not being stored. With `WP_DEBUG` on, it is the last line of the page source.

**What you expected and what happened.** And whether it happens on every page or one.

**Anything in the PHP error log** from the time of the problem.

## What to leave out

- Your Redis password, and the host name of a private server.
- Cookies and security tokens from your own session.
- Anything that identifies your visitors or customers.

If a header or log line contains something private, replace it with `REDACTED` and say that you have.

## Where to send it

- **Bugs and feature requests:** [open an issue](https://github.com/AceMedia/Ace-Redis-Cache/issues/new).
- **Questions and ideas:** [Discussions](https://github.com/AceMedia/Ace-Redis-Cache/discussions).
- **Security problems:** please tell me privately, not in a public issue.

## Fixes and pull requests

Pull requests are welcome. For anything larger than a small fix, open an issue first so we can agree the approach before you spend time on it. Please include a test where the change touches what may be stored, what is purged or how the drop-ins are managed: those are the parts that must not regress.
