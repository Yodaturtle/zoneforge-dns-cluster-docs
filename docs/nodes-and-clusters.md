# Nodes and clusters

**Nodes & clusters** has three tabs: **Nodes**, **Clusters** and
**API security**. Only system administrators see this area.

## Adding a node

![Node list with transfer security and remote nodes](images/nodes.png){ .shot }

Click **Add node**:

![Add node dialog](images/node-add.png){ .shot }

| Field | Meaning |
| --- | --- |
| Name | Short name shown everywhere in Zoneforge, for example `ns1`. |
| API URL | Base URL of the PowerDNS API without `/api/v1`, for example `http://ns1.example.net:8081`. For HTTPS see [below](#https-to-the-powerdns-api). |
| API key | The `api-key` from the PowerDNS configuration. Stored encrypted; when editing, leave it empty to keep it. |
| DNS transfer address | Address at which the other name servers reach this node for NOTIFY and zone transfers. Usually the node's address in the server network. |
| PowerDNS server ID | Usually `localhost`. |
| Description | Optional. |
| Connection active | A node is only switched on after a successful connection check. |

**Test** in the list runs the connection check again: API, version, and port 53
over UDP and TCP.

### Node details

![Node details with reachability and downtime history](images/node-detail.png){ .shot }

The detail page shows reachability per address and protocol, the PowerDNS
version, cluster and role, and the downtime history for the selected period.
**Content on this node** further down is a read-only view of everything the
PowerDNS server holds, including zones Zoneforge does not manage.

**Remove** deletes only the connection in Zoneforge. The PowerDNS server and
all zones on it stay untouched.

## Clusters

![Cluster list](images/clusters.png){ .shot }

**Create cluster** asks for a name and a description. Members, primary and
default name servers are set with **Edit** afterwards:

![Edit cluster dialog](images/cluster-edit.png){ .shot }

| Field | Meaning |
| --- | --- |
| Cluster nodes | Members of the cluster. A node belongs to one cluster at most. |
| Primary node | Holds the writable copy of every zone. All other members are secondaries. |
| Name servers for new zones | One NS name per line. Used when a zone is created; they must be delegated at the parent zone. |

### Adding members

When you add a node, Zoneforge first reads what is on it:

- **No zones of its own:** the node joins as secondary and receives all zones
  of the cluster.
- **Zones of its own:** they are listed before anything happens. After you
  confirm, each zone is copied to the cluster primary, the copy is verified,
  and only then is the zone removed from the node, which then receives it as
  a secondary like every other cluster zone.
- **A zone with the same name on both sides:** the node is not added. Decide
  first which of the two copies is valid.

![Review of a new member with zones of its own](images/cluster-join-review.png){ .shot }

Adding members asks for your password and second factor again, unless you
confirmed them in the last 15 minutes.

### Removing members

Removing a node from a cluster only ends the membership. Zones already on the
node stay there and are no longer updated by the cluster.

### Changing the primary

The primary of a cluster without zones can be chosen freely. Once a cluster
carries zones, the primary is locked in this version: moving the writable copy
of every zone to another node is not yet available in the interface.

### Cluster details

![Cluster detail page with members, transfer security and zones](images/cluster-detail.png){ .shot }

| Action | What it does |
| --- | --- |
| **Check cluster** | Compares every zone on every member with the intended state and reports findings. Changes nothing. |
| **Synchronise** | Repairs what can be repaired safely: creates missing secondary zones, corrects master addresses, notification targets and transfer permissions, installs and binds TSIG, and asks lagging secondaries to transfer. Zone content and anything that needs a decision between two copies stay untouched; observed zones are skipped. |
| **Edit** | Members, primary, name servers, name and description. |
| **Delete** | Only possible when no zone is assigned to the cluster. The nodes themselves are not changed. |

## Transfer security (TSIG)

Without TSIG, zone transfers are checked by sender address only. With TSIG,
the members sign their transfers with a shared key.

**Per cluster (recommended):** on the cluster detail page, **Transfer
security (TSIG) → Switch on**. Zoneforge creates the key `cluster-<name>` on
the primary (or reuses it if it already exists), installs it on every member
and binds it to every managed zone. Zones and members added later get it
automatically. **Switch off** releases the key from all zones; the key itself
stays installed on the nodes.

**Keys on the Nodes tab:** the **Transfer security (TSIG)** list shows every
key and the nodes it is installed on. **Create key** creates one on a node of
your choice; **Install on …** copies it to further nodes; **Remove** deletes it
everywhere. Zones whose transfers rely on a removed key can no longer be
transferred.

## HTTPS to the PowerDNS API

The PowerDNS API speaks plain HTTP. If the API key would otherwise cross a
network you do not fully control, put a reverse proxy with TLS (nginx, for
example) in front of the API and enter the `https://` address as API URL.
Two helpers on the **API security** tab make this easy without public
certificates or public DNS names:

![API security tab with certificates and local host names](images/api-security.png){ .shot }

### Certificates

**Create certificate** generates a self-signed certificate and key for the
proxy in front of a node:

![Create certificate dialog](images/certificate-create.png){ .shot }

| Field | Meaning |
| --- | --- |
| Take address from a node | Fills in the host name of an existing node. |
| Host names | All names the proxy answers to, comma-separated. Local API host names (below) must be included. |
| Name | Optional, only for this list. |
| Additional IP addresses | Only if the proxy is also addressed directly by IP. |
| Validity in years | For an internal connection with a known client, a long validity is fine. |

Download **Certificate** and **Key** and install them in the proxy. Every
certificate stored here is trusted for connections to all nodes; no
assignment is needed. A public certificate would add nothing, because
Zoneforge is the only client of that proxy.

### Local API host names

A host name used in a node's API URL can be mapped to an IP address inside
Zoneforge. The connection goes to that address while the host name stays in
the request and in the TLS handshake, so proxy routing and certificate keep
matching. The name does not have to exist in any DNS, which also avoids the
loop of a name server whose management name lives in a zone it serves.

These mappings apply only to Zoneforge's own connections to the PowerDNS API.

!!! tip
    Typical setup: API URL `https://pdns1.internal.example:8443`, a local host
    name `pdns1.internal.example → 192.0.2.11`, and a certificate for
    `pdns1.internal.example` installed in the proxy on that server.
