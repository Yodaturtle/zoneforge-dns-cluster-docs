# Zones and records

## Zone list

![Zone list](images/zones.png){ .shot }

The list shows every zone you may see, with cluster, primary, number of
secondaries, synchronisation, DNSSEC state and the time of the last check.
Click a row to open the zone.

- **Check state** and **Save snapshot** work on the selected zones.
- **Found on nodes, not managed** appears when a node holds zones that
  Zoneforge does not manage yet (see [Adopting existing zones](#adopting-existing-zones)).
- When a zone is missing on its primary, a banner offers **Restore all**
  (see [Snapshots and restore](#snapshots-and-restore)).

## Creating a zone

![Create zone dialog](images/zone-create.png){ .shot }

| Field | Meaning |
| --- | --- |
| Zone name | For example `example.org`. Unicode names are stored as IDN/Punycode. |
| Cluster | Primary, secondaries and default name servers of the cluster are shown below. |
| Set name servers individually | Optional NS names for this zone instead of the cluster default. |

Zoneforge creates the zone on the primary, sets it up as secondary on every
other member, enters notification targets and transfer permissions, binds the
cluster TSIG key if there is one, triggers the first transfer and checks that
it arrived. The steps are recorded as an operation.

## Adopting existing zones

Zones that already exist on a node appear under **Found on nodes, not
managed**. **Adopt** takes one over without changing any DNS data:

![Adopt dialog](images/zone-adopt.png){ .shot }

- Only a cluster whose primary already holds the writable copy can adopt the
  zone. A zone that lives on a server outside every cluster is moved by adding
  that server to a cluster (see [Adding members](nodes-and-clusters.md#adding-members)).
- An adopted zone is **observed only** at first: Zoneforge checks and reports
  it but does not write to it. Its records cannot be edited yet.
- To hand it over, open the zone and choose **Manage → Manage with
  Zoneforge**. Then use **Manage → Force zone sync again** or
  **Synchronise** on the cluster to align the secondaries.

**Manage → Observe only** does the reverse. Both switches are reserved for
system administrators.

## Zone details

![Zone with records](images/zone-records.png){ .shot }

The header shows synchronisation and DNSSEC state. Below it:

- **Zone information:** serial and SOA values. **Edit SOA** changes refresh,
  retry, expire, TTLs and the negative cache TTL; Zoneforge sets primary,
  admin address and serial itself and notifies the secondaries. The **?**
  icons explain each value.
- **Registration:** public registration data, see [Registration](#registration).
- Tabs **Records**, **Registration**, **Topology**, **DNSSEC** and **History**.

### Manage menu

![Manage menu of a zone](images/zone-manage.png){ .shot }

| Entry | What it does |
| --- | --- |
| Force zone sync again | Corrects master addresses, notification targets, transfer permissions and TSIG binding, then asks the secondaries to transfer. |
| Observe only / Manage with Zoneforge | Switches between managed and observed mode. |
| Assign cluster | Moves the zone to another cluster with the same primary. Missing members of the target cluster are set up as secondaries; old copies are kept. |
| Insert record template | Applies a record set from **Templates**. |
| Import zone file / Export zone file | See [Import and export](#import-and-export). |
| Delete zone | See [Deleting a zone](#deleting-a-zone). |

## Records

**Create record** or **Edit** on a row opens the record editor:

![Create record dialog](images/record-create.png){ .shot }

- **Name:** relative to the zone; `@` stands for the zone itself. When
  editing, a record set can also be renamed.
- **Type:** the editor adapts its fields to the type (for example priority
  and target for MX, priority, weight, port and target for SRV).
- **Time to live:** enter seconds or pick a preset.
- **Values:** one field per value; **Add another value** adds more. A stored
  record value from **Templates** can be picked from the dropdown.

![Edit an MX record](images/record-edit.png){ .shot }

TXT records with several values can be edited and deleted value by value
without touching the others.

**Bulk changes:** select rows with the checkboxes (Shift selects a range),
then **Edit selection** (name, type, TTL or values for records of the same
type) or **Delete selection**. Changes are saved one record set after another;
if one fails, the others stay changed.

## Record search

![Record search across all zones](images/record-search.png){ .shot }

**Zones → Record search** searches names and values across all zones you may
see, filtered by zone and type. A click opens the record in its zone. The same
bulk changes as in a zone are available.

## Templates

![Record values and record sets](images/templates.png){ .shot }

- **Record values** are named values for one record type, for example
  *Web server* `A 203.0.113.10`. The record editor offers them for that type.
- **Record sets** are several records as one template, for example the MX,
  SPF and DMARC records of a mail setup. Values may contain variables such as
  `{zone}` or `{subdomain}`; they are filled in when the template is inserted
  through **Manage → Insert record template**. The resolved records can be
  changed or deselected before they are applied.

## Import and export

![Import with preview](images/zone-import.png){ .shot }

**Manage → Import zone file** reads a file or pasted text, compares every
record set with the current primary and shows a preview before anything is
written.

- Supported directly: BIND/RFC 1035, Zoneforge exports, Cloudflare and Azure
  DNS exports in BIND format. Additionally: Amazon Route 53 CLI JSON and
  Google Cloud DNS YAML for ordinary record sets. Up to 8 MiB.
- Provider features such as proxy flags, aliases or routing policies are not
  reinterpreted; they are flagged in the preview and block a replacing import.

**Export zone file** downloads the current content as a BIND zone file.

## Topology

![Topology of a zone](images/zone-topology.png){ .shot }

Every node that carries the zone, with role, state, serial and the time the
secondary last reached the primary.

## Snapshots and restore

![History with snapshots](images/zone-history.png){ .shot }

Zoneforge saves the zone content whenever the serial changes (**History**).
**Save snapshot now** saves one immediately; **Download** returns a snapshot as
zone file; **Export current state** downloads the live content.

If a zone disappears from its primary, Zoneforge marks it as missing instead of
forgetting it. **Restore** rebuilds it on the primary from the most recent
source, a secondary or the latest snapshot, sets up the secondaries again and
sends NOTIFY. A signed zone comes back unsigned; check the DS record
afterwards.

How long snapshots are kept is set under **Settings → Retention** (at most ten
per zone).

## Registration

![Registration data of a domain](images/zone-registration.png){ .shot }

The **Registration** tab shows public registration data from the registry
through RDAP: registrar, status, dates, name servers and published contacts.
Data is cached (Settings → Retention). Zones under `.de` are not queried; the
tab links to the registry's own lookup instead.

## Deleting a zone

**Manage → Delete zone** offers **Remove from Zoneforge only**:

- **Checked:** the zone stays on the name servers and is no longer managed.
- **Unchecked:** the zone is removed from all nodes, and no name server answers
  for it any more.

The last snapshot is kept in both cases.
