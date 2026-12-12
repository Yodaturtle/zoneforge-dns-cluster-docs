# Monitoring and notifications

## Overview page

![Overview page](images/dashboard.png){ .shot }

| Part | Content |
| --- | --- |
| Cards | Local zones in sync, DNSSEC without errors, clusters healthy, nodes reachable. A coloured bar shows the share. |
| Current incidents | Appears only when something needs attention, for example a zone missing on its primary, a DS record that matches no key, or a client secret about to expire. |
| Cluster | Members, zones and synchronisation per cluster. |
| Nodes | Reachability, start of the current incident, availability, check history, response time and last check. |
| PowerDNS operation per node | Server-wide counters since the last start of PowerDNS: UDP and TCP queries, SERVFAIL, timeouts, latency, packet and query cache. Query contents are not retrieved. |
| History | Charts for node reachability, DNS queries over UDP and TCP and response times over the chosen period. |

The page refreshes itself at the interval chosen under **My account →
Display**. The interface also has a dark theme:

![Overview page in the dark theme](images/dashboard-dark.png){ .shot }

## Logs

**Logs** has three tabs.

### Events

![Event log](images/logs-events.png){ .shot }

Every change with time, event, object, acting person, result and source:

- **Audit:** a change made by a person, an API key or an ACME client.
- **Operation:** a multi-step action on the name servers. Opening it shows
  every step with its result.

### Sign-ins

![Sign-in log](images/logs-logins.png){ .shot }

Every sign-in attempt with account, result, reason, address and client.
**Code requested** marks the normal step in which the password was correct
and the second factor is asked for; it is not a failure. The filter
**failed only** hides
successful attempts and code requests.

### System log

![System log](images/logs-runtime.png){ .shot }

The latest lines of the application log, filtered by level and text. The full
log goes to the container output (`docker compose logs`).

## Notifications

Zoneforge reports these events:

| Event | Sent when |
| --- | --- |
| Node not reachable / Node reachable again | A node fails the configured number of checks in a row, and when it recovers. |
| Cluster problem / Cluster healthy again | A cluster check finds deviations, and when they are gone. |
| Zone not in sync / Zone in sync again | A secondary falls behind the primary, and when it catches up. |
| Two writable copies | Two nodes hold the same zone as primary. |
| Operation failed | An operation ends with errors. |
| DNSSEC finding | For example a DS record that matches no key. |

During a [maintenance window](#maintenance-windows), node, zone and cluster
notifications are suppressed; checks keep running.

### E-mail

![E-mail recipient lists](images/notifications.png){ .shot }

**Create recipient list**: a name, one or more addresses and the events to
send. Without a selection, all events are sent. **Send test** hands a test
message to the mail system. E-mail delivery must be set up and switched to
**Live** under [Settings → Email](settings.md#email).

### Webhooks

![Webhooks](images/notifications-webhooks.png){ .shot }

**Create webhook**: name, `https://` address, events and an optional signing
secret. Zoneforge sends each event by `POST` as JSON:

```json
{
  "kind": "node.down",
  "severity": "critical",
  "subject": "ns2 not reachable",
  "message": "…",
  "instance": "Example DNS",
  "timestamp": "2026-01-01T12:00:00Z",
  "details": { }
}
```

With a signing secret, the header `X-Zoneforge-Signature: sha256=<hex>` carries
the HMAC-SHA256 of the request body. Webhook addresses in private networks must
be allowed first (see [Allowed private targets](settings.md#general)).

## Maintenance windows

![Maintenance windows under Settings → General](images/maintenance.png){ .shot }

Under **Settings → General → Maintenance windows**:

- **Ad-hoc maintenance** mutes notifications immediately for 1 to 168 hours,
  for unplanned work. It can be ended early.
- **Fixed maintenance windows** recur by weekday, start time and duration, in
  the chosen time zone (including daylight saving time).

Checks, status and measurements continue during maintenance; only health
notifications are muted.
