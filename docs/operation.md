# Operation

## Updating

```sh
docker compose pull
docker compose up -d
```

Database migrations run automatically at start. Back up the data volume and
the master key before every update: an older version cannot be expected to
read a database that a newer version has migrated.

The image is rebuilt regularly for current base packages. For production,
pin a release version instead of `latest` in the Compose file.

## Backup

Back up two things together:

- the **data volume** (`/var/lib/zoneforge`, the SQLite database),
- the **master key** file.

For a consistent copy, stop the container briefly (`docker compose stop`) or
copy while no changes are being made. Without the master key, stored API
keys, TSIG keys, TOTP secrets and other encrypted values cannot be read any
more.

The DNS data itself lives in PowerDNS and is backed up with your PowerDNS
database. Zoneforge's snapshots are an additional safety net, not a
replacement.

`GET /api/v1/export` (system administrators) returns an export of everything
Zoneforge knows, without secrets, as an additional copy.

## Health checks

| Endpoint | Meaning |
| --- | --- |
| `/health/live` | The process runs. |
| `/health/ready` | Master key loaded, data directory writable and database ready. |

The container image uses `zoneforge healthcheck` for Docker's health status.

## Sign-in log for fail2ban

With `ZONEFORGE_AUTH_LOG_FILE` set (for example
`/var/lib/zoneforge/auth.log`), Zoneforge writes one line per sign-in event:

```text
2026-01-01T12:00:00+00:00 auth_failed ip=203.0.113.5 user="alice" reason=wrong_password
```

Filter `/etc/fail2ban/filter.d/zoneforge.conf`:

```ini
[Definition]
failregex = ^\S+ (auth_failed|auth_locked|mfa_failed|passkey_failed|reset_token_invalid|api_key_invalid|acme_credential_invalid|federation_credential_invalid) ip=<HOST> user=
```

Jail, for example in `/etc/fail2ban/jail.d/zoneforge.local`:

```ini
[zoneforge]
enabled  = true
filter   = zoneforge
logpath  = /path/to/zoneforge-data/auth.log
maxretry = 5
findtime = 10m
bantime  = 1h
```

Successful sign-ins (`auth_success`) and the normal request for a second
factor after a correct password (`mfa_required`) are logged too but are not
matched by the filter. Set `ZONEFORGE_TRUSTED_PROXIES`, otherwise every line
carries the address of the reverse proxy.

## Troubleshooting

| Symptom | Check |
| --- | --- |
| A node cannot be added | `webserver=yes`, `api=yes`, `api-key` in PowerDNS; `webserver-address` and `webserver-allow-from` must admit Zoneforge; API URL without `/api/v1`. |
| HTTPS to a node fails | The certificate of the proxy must be stored under **API security** or be publicly trusted; host name in the API URL and in the certificate must match. |
| Secondaries stay out of sync | `allow-axfr-ips=` empty on the primary, `secondary=yes` on secondaries, port 53 UDP and TCP open between the nodes, correct transfer address of the primary. **Force zone sync again** repairs the settings. |
| Two writable copies reported | Two nodes hold the zone as primary. Decide which copy is valid; Zoneforge does not repair this on its own. |
| Webhook, instance connection or identity provider unreachable | Target in a private network? Add it to **Allowed private targets**. |
| Passkeys unavailable | The public address must use `https://` and a host name. |
| Codes from the authenticator app are rejected | Clock of the phone or the host out of sync. A code is accepted only once. |
| All sign-ins appear from one address | `ZONEFORGE_TRUSTED_PROXIES` is not set. |

The **System log** tab (Logs) and `docker compose logs` show details; set
`ZONEFORGE_LOG_LEVEL=debug` temporarily for more.

## Removing Zoneforge

Stop and remove the container. The PowerDNS servers keep running unchanged;
zones, records, TSIG keys and DNSSEC keys stay where they are.
