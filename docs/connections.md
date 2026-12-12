# API, ACME and instance connections

**Connections & API** has four tabs: **Overview**, **Incoming connections**,
**Outgoing connections** and **ACME**.

![Overview of connections](images/connections-overview.png){ .shot }

The overview shows the identity of this instance (name, instance UUID,
protocol version, Zoneforge version and the functions it offers to other
instances) and explains the four kinds of access.

## API keys

Generic API keys are for scripts and third-party applications. They are not
tied to a user account and are never passed on to other instances. Create them
under **Incoming connections → Generic API keys**:

![Incoming connections and API keys](images/connections-incoming.png){ .shot }

1. Enter a name and tick the scopes the key needs.
2. **Create API key.** The key (prefix `zfa_`) is shown in full only once.
   Copy it now.
3. **Revoke** ends it immediately; the audit history stays.

| Scope | Allows |
| --- | --- |
| `zone.read` | Read zones and records |
| `zone.write` | Bulk actions on zones (check state, save snapshots) and restoring missing zones |
| `zone.create` / `zone.delete` | Create / delete zones |
| `record.write` | Change records |
| `dnssec.manage` | Enable, disable and roll DNSSEC keys |
| `node.read` / `node.manage` | Read / manage nodes |
| `cluster.read` / `cluster.manage` | Read / manage clusters |
| `audit.read` | Read the event log |
| `operation.read` | Read operations and their steps |

### Using the API

Send the key as bearer token. All endpoints live under `/api/v1` of the public
address.

```sh
# List zones
curl -s -H "Authorization: Bearer zfa_…" \
  https://dns.example.net/api/v1/zones

# Replace a record set (scope record.write)
curl -s -X PUT -H "Authorization: Bearer zfa_…" \
  -H "Content-Type: application/json" \
  https://dns.example.net/api/v1/zones/<zone id>/rrset \
  -d '{"name":"www","type":"A","ttl":300,"contents":["203.0.113.10"]}'
```

- `name` is relative to the zone (`@` for the zone itself) or fully
  qualified with a trailing dot.
- `contents` replaces all values of the record set; an empty list deletes it.
- The zone ID is the `id` field of the zone list.

Every change through the API appears in the event log with the key's name.

## ACME (DNS-01 for certificates)

ACME clients prove control of a domain with a TXT record under
`_acme-challenge`. Zoneforge offers an endpoint in the **httpreq** format used
by lego and by the "DNS Multi" provider of Nginx Proxy Manager. Each ACME
access has its own credentials and may only write `_acme-challenge` TXT
records in the zones chosen for it; it cannot change anything else.

![ACME access](images/connections-acme.png){ .shot }

1. **Create ACME access:** name and zones.
2. Zoneforge shows endpoint, username and password. **Credentials** shows them
   again later; **New password** replaces the password.
3. In Nginx Proxy Manager, choose **DNS Challenge**, provider **DNS Multi**,
   and paste the credentials block:

    ```ini
    dns_multi_provider = httpreq
    HTTPREQ_ENDPOINT=https://dns.example.net/api/v1/acme/httpreq
    HTTPREQ_USERNAME=acme-…
    HTTPREQ_PASSWORD=…
    ```

   For lego itself, set the three `HTTPREQ_*` variables and use
   `--dns httpreq`.

The zones of an ACME access can be changed afterwards (**Edit**). **Revoke**
stops new certificates and renewals through this access; issued certificates
stay valid. Only managed zones can be chosen.

## Instance connections

Several Zoneforge instances can be connected, for example one per site, with a
central instance that sees all of them. A connection is directed:

- **Outgoing:** this instance shows and manages shared resources of another
  instance.
- **Incoming:** another instance may address this one with a connection key.

The instance that owns a zone stays its authority. Rights for remote zones are
assigned on the owning instance.

![Outgoing connections](images/connections-outgoing.png){ .shot }

**Setting up a connection:**

1. On the instance to be connected: **Incoming connections → Create instance
   access** with a label. Copy the connection key; it is shown only once.
2. On the connecting instance: **Outgoing connections**, enter display name,
   HTTPS address of the other instance and the connection key, then
   **Connect instance**.
3. Remote clusters, nodes and zones then appear in the lists, marked as
   remote.

Changes to remote zones made while the other instance is unreachable are
queued under **Offline queue** and applied against their base revision once it
is back; if the remote zone has changed meanwhile, the remote state wins.

Addresses of other instances in private networks must be allowed first (see
[Allowed private targets](settings.md#general)).
