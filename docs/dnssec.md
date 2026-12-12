# DNSSEC

PowerDNS signs zones itself. Zoneforge switches signing on and off, shows the
DS records for the parent zone, checks the delegation and guides key
rollovers.

![DNSSEC tab of a signed zone without DS record](images/zone-dnssec.png){ .shot }

## States

| State | Meaning |
| --- | --- |
| **Inactive** | The zone is not signed. |
| **No DS** | The zone is signed, but the parent zone publishes no DS record. Validating resolvers treat it as unsigned; the protection is not effective yet. |
| **Waiting for DS** | The DS record was published at the registrar but is not visible yet. Depending on the registry this takes minutes to hours. |
| **Active** | The zone is signed and the DS record of the parent zone matches the key. |
| **DS mismatch** | The parent zone publishes a DS record that matches no current key. Validating resolvers can no longer resolve the zone. Fix this first. |

The parent zone is queried through the resolver set under **Settings →
General** (default `9.9.9.9`).

## Enabling DNSSEC

1. Open the zone, tab **DNSSEC**, and click **Enable DNSSEC**. The primary
   creates the keys and signs the zone; the secondaries receive the signed
   zone by transfer.
2. Copy the **DS records for the parent zone** and publish them at your
   registrar.
3. Click **DS has been published**. Zoneforge checks the parent zone until the
   DS record is visible; **Check again** checks immediately.

## Key rollover

**Roll key → Start rollover** runs a staged rollover. At least 26 hours lie
between the DS change and the removal of the old key.

| Stage | What happens | Your part |
| --- | --- | --- |
| New key published | The new key is published in addition; the old one keeps signing. | Publish the **new DS** at the registry, then confirm. |
| Waiting for DS of the parent zone | Zoneforge checks the parent zone. | Wait. |
| Waiting period for caches | Resolvers with the old DS cached must expire. | Wait. |
| Old key can be removed | Both chains validate. | Click **Remove old key**. |

A running rollover can be cancelled before the old key is removed; the new key
is then removed again.

## Disabling DNSSEC

Remove the DS record at the registry first and wait until its TTL has expired.
Zoneforge checks the parent zone and warns while a DS record is still
published. **Disable DNSSEC** then removes the keys on the primary, and the
zone is no longer signed.

!!! warning
    Disabling signing while the parent still publishes a DS record makes the
    zone unresolvable for validating resolvers.
