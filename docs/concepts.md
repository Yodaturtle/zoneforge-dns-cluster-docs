# Concepts

## Nodes

A **node** is one PowerDNS Authoritative Server that Zoneforge reaches through
its HTTP API. For each node Zoneforge stores:

- the **API URL** (`http://` or `https://`, without `/api/v1`) and the API key,
- the **PowerDNS server ID** (usually `localhost`),
- the **transfer address**: the address other name servers use for NOTIFY and
  zone transfers to and from this node. It can differ from the API address,
  for example when the API sits behind a proxy.

Zoneforge checks every node at a fixed interval: API, PowerDNS version, and
port 53 over UDP and TCP for every IPv4 and IPv6 address of the transfer
address.

## Clusters

A **cluster** is a group of nodes that serve the same zones:

- exactly one **primary** holds the writable copy of a zone,
- any number of **secondaries** receive the zone by NOTIFY and AXFR,
- **default name servers** are entered as NS records in new zones.

A cluster can also consist of a single node. Every zone belongs to one
cluster.

## Intended and observed state

Zoneforge separates two views:

- **Intended state:** which node should carry a zone in which role. This is
  stored in Zoneforge.
- **Observed state:** what each node actually reports: zone present or
  missing, role, serial.

Differences between the two are shown as findings. Examples: a secondary that
never completed a transfer, a zone missing on one node, a serial that stays
behind, or two nodes that both claim to be primary (*split brain*). Many
findings can be repaired with one click. Split brain is never repaired
automatically, because one of two diverging copies would be lost.

## Managed and observed zones

| Mode | Meaning |
| --- | --- |
| **Managed** | Zoneforge creates, changes and repairs the zone on the nodes. Records and SOA can be edited. |
| **Observed only** | Zoneforge checks and reports the zone but never writes to it. Zones that existed before are adopted in this mode first. |

A system administrator switches between the two in the zone's **Manage** menu.

## Operations

Anything that changes several nodes runs as an **operation**: creating a
zone, joining a node to a cluster, a primary change, restoring a zone. Every
step is recorded with its result. Operations continue in the background; the
interface shows their progress and the event log keeps them.

## PowerDNS remains the source of truth

Zoneforge keeps no copy of the DNS data it serves. Records are read from and
written to PowerDNS directly. The only zone content Zoneforge stores is
**snapshots**: zone files saved whenever the serial changes, used to restore a
zone that disappeared.

Removing a node, a cluster or a zone from Zoneforge never deletes DNS data on
the name servers unless you explicitly choose to.

## Local and remote

Several Zoneforge instances can be **connected**. A connected instance shows
the clusters and zones of the other one as **remote** entries. The instance
that owns a zone stays responsible for it; see
[Instance connections](connections.md#instance-connections).
