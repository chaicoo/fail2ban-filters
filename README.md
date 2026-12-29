# fail2ban-filters

> Custom Fail2ban filters and jail configuration for web application hardening. Production-tested: **683 brute-force attempts blocked, 65 IPs banned** in the first 30 days.

## Contents

| File | Purpose |
|------|---------|
| `jail.local` | Complete jail config — SSH, Nginx HTTP auth, 4xx flood, rate limit, PostgreSQL |
| `filter.d/nginx-http-auth.conf` | Custom filter: brute-force on application login endpoints (401/429 responses) |

## Jails configured

| Jail | Trigger | Action |
|------|---------|--------|
| `sshd` | 3 failures | 24h ban |
| `nginx-http-auth` | 10 failures on auth endpoints in 5min | 1h ban |
| `nginx-4xx` | 20 × 4xx responses in 1min | 2h ban |
| `nginx-req-limit` | 15 × HTTP 429 in 1min | 1h ban |
| `postgresql` | 5 auth failures | 1h ban |

## Custom filter: nginx-http-auth

The built-in `nginx-http-auth` filter only catches Basic Auth failures. This custom filter covers application-level authentication:

```
POST /api/auth       → 401 → counted
POST /api/login      → 401 → counted
POST /login          → 429 → counted (rate limit hit = already brute-forcing)
POST /forgot-password → 403 → counted
```

Regex used:
```
^<HOST> -.*"(POST|GET) /(api/)?(auth|login|register|forgot-password|reset-password)[^"]*" (401|403|429) .*$
```

## Usage

```bash
# Install jail configuration
sudo cp jail.local /etc/fail2ban/jail.local

# Install custom filter
sudo cp filter.d/nginx-http-auth.conf /etc/fail2ban/filter.d/nginx-http-auth.conf

# Test filter against your access log before enabling
sudo fail2ban-regex /var/log/nginx/access.log /etc/fail2ban/filter.d/nginx-http-auth.conf

# Reload Fail2ban
sudo systemctl reload fail2ban

# Monitor banned IPs
sudo fail2ban-client status nginx-http-auth
```

## Real-world results

```
$ sudo fail2ban-client status nginx-http-auth
Status for the jail: nginx-http-auth
|- Filter
|  |- Currently failed: 3
|  |- Total failed:     683
|  `- File list:        /var/log/nginx/access.log
`- Actions
   |- Currently banned: 12
   |- Total banned:     65
   `- Banned IP list:   ...
```

Deployed on production Ubuntu 22.04 server. Pairs with [nginx-security-configs](https://github.com/chaicoo/nginx-security-configs) rate limiting — the `nginx-req-limit` jail bans IPs that repeatedly hit HTTP 429.

## Related repos

- [nginx-security-configs](https://github.com/chaicoo/nginx-security-configs) — Nginx hardening with rate limiting
- [devsecops-toolkit](https://github.com/chaicoo/devsecops-toolkit) — monitoring and backup scripts
- [security-report-templates](https://github.com/chaicoo/security-report-templates) — vulnerability report templates
