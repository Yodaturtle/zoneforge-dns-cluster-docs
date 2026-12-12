# Settings

**Settings** apply to all users of the instance and are reserved for system
administrators. **Save** and **Discard** sit at the top right.

## General

![General settings](images/settings-general.png){ .shot }

**Diagnostics** shows version, build date, database, public address,
resolver, trusted proxies and the state of the background services.

**DNS & general:**

| Setting | Meaning |
| --- | --- |
| Instance name | Shown in the sidebar, the browser title and notifications. |
| Language of the installation | For notifications and for everyone without an own choice. |
| Resolver for the outside view | Used for delegation and DS queries at the parent zone, never for changes. Default `9.9.9.9`. |
| Allowed private targets | Hosts, addresses or networks in private ranges that webhooks, instance connections and the identity provider may reach. One entry per line. Everything else in private ranges stays blocked; loopback and link-local addresses are never contacted. PowerDNS nodes need no entry. |
| Default TTL for new records | Default in the record editor. |
| SOA defaults for new zones | SOA TTL, refresh, retry, expire and negative caching TTL for newly created zones. |

**Monitoring:**

| Setting | Meaning |
| --- | --- |
| Node check | How often each node is checked, in seconds. |
| Failed checks until node alarm | Consecutive failed checks before "Node not reachable" is reported. 1 means immediately. |
| Zone check | How often every zone is compared on all nodes. Set it higher for very many zones. |
| Cache registration data | How long RDAP data is reused before the registry is asked again. |

**Maintenance windows** are described in
[Monitoring](monitoring.md#maintenance-windows).

## Retention

![Retention periods](images/settings-retention.png){ .shot }

Every kind of stored data has its own period. Expired entries are deleted
automatically; each period can also be set to **Permanent**.

| Data | Default |
| --- | --- |
| Audit log | 365 days |
| Sign-in attempts | 90 days |
| Metrics history | 30 days |
| Activities (operations with steps) | 90 days |
| Zone snapshots (at most 10 per zone) | 90 days |
| Registration data | 30 days |
| Replay protection | 7 days |
| Mail log | 90 days |

## Sign-in

**Ask for passkey when the sign-in page opens** offers a stored passkey right
away. Single sign-on is described in
[Users and sign-in](users-and-sign-in.md#single-sign-on).

## Email

![E-mail delivery](images/settings-mail.png){ .shot }

E-mail is used for notifications and password reset links.

| Setting | Meaning |
| --- | --- |
| Operating mode | **Off**: nothing is sent. **Simulation**: messages are recorded in the mail log but not sent. **Live**: messages are sent. |
| Sender address, sender name, reply-to | As shown to recipients. |
| Delivery method | **SMTP** (server, port, encryption, optional authentication), **Microsoft 365 (application)** through Microsoft Graph with an app registration, or **Microsoft account (connected)**, signed in once through the browser. |

**Check connection** tests the delivery settings; **Send test mail** sends a
message to an address of your choice; **Open mail log** lists what was sent,
without content. Secrets can also be provided as files through environment
variables.

## GDPR

![Privacy report](images/settings-privacy.png){ .shot }

The privacy report lists every kind of data Zoneforge stores, processes or
discloses: content data, account and sign-in data, logs and data of the
operating environment, with purpose, data fields, persons concerned and the
retention period currently set. It is a report, not a setting, and it reflects
the configuration as it is, including notices where data is disclosed to
third parties (for example registration queries) or depends on the operating
environment (reverse proxy, container host, backups).

**Export as Markdown** downloads it, for example as a basis for a privacy
policy.

## Personal preferences

![Display settings of the own account](images/account.png){ .shot }

Under the avatar at the bottom left → **My account → Display**, every user
chooses:

- **Language** for this account in every browser (English or German).
- **Theme** (light, dark or as the system), **density** and **auto-refresh**
  interval. These are stored in the browser on this device.
