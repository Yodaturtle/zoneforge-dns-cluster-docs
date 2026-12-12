# Users and sign-in

## Permission model

Zoneforge has two kinds of rights, granted directly to a user or through a
group:

| Right | Allows |
| --- | --- |
| **System administration** | Users, groups, settings, nodes, clusters, instance connections, API keys, ACME access, notifications, topology changes of zones. |
| **Zone access** | View and change the granted zones: records, SOA, DNSSEC, snapshots, import and export. Either **All zones** (including future ones) or **Selected zones**. |

Both are independent: a system administrator without zone access manages the
infrastructure but sees no zone content. New users and groups start without
rights. A user's effective rights are the sum of direct rights and group
rights.

## Users

![User list](images/users.png){ .shot }

**Create user** asks for username, display name, e-mail address and an
initial password (at least 12 characters). Per row:

| Action | Effect |
| --- | --- |
| Edit | Display name, e-mail address, password. **Reset MFA** removes the authenticator app (TOTP) and recovery codes and ends the user's sessions; passkeys are kept. |
| Permissions | System administration, all zones or selected zones. Your own permissions cannot be changed here. |
| Disable | Ends all sessions; the account can no longer sign in. Reversible. |
| Delete | Removes the account, sessions, rights, memberships, MFA and passkeys. Audit, sign-in and operation history keep the name. |

Accounts that come from single sign-on show the provider; their sign-in,
password and second factor are managed there.

## Groups

![Groups](images/groups.png){ .shot }

**Create group**, then add members through the member field and set rights
with **Permissions**. With single sign-on, a group can be linked to groups or
roles of the identity provider: whoever holds one of them is added at sign-in.

## Two-factor sign-in and passkeys

Each user manages their own security under the avatar at the bottom left →
**My account → Security**:

![Security settings of the own account](images/account-security.png){ .shot }

- **Change password** with the current password.
- **Two-factor authentication:** scan the shown secret with an authenticator
  app and confirm with a code. Recovery codes are shown once; each works one
  time. **Regenerate recovery codes** replaces them.
- **Passkeys:** phishing-resistant sign-in with a device or security key.
  Password and second factor remain as a fallback. Passkeys need an `https://`
  public address with a host name.

Administrator accounts without a second factor see a reminder. Sensitive
actions ask for the password and second factor again, for example adding
cluster members, removing nodes or zones, downloading certificate keys,
changing mail or single sign-on settings, or deleting users. The confirmation
then lasts 15 minutes.

**Forgotten password:** for local accounts with a stored e-mail address, the
sign-in page offers a reset link by e-mail. This requires working e-mail
delivery.

## Single sign-on

**Settings → Sign-in** connects an OpenID Connect identity provider. Profiles
exist for **Keycloak**, **Microsoft Entra ID** and a generic **OpenID
Connect** provider.

![Single sign-on settings](images/settings-sign-in.png){ .shot }

1. Choose the provider and enter server address and realm (Keycloak),
   directory (tenant) ID (Entra ID) or the issuer address (generic).
2. **Setup at the provider** lists the redirect and logout addresses and the
   client settings to enter there.
3. Enter client ID and client secret. The expiry date of the secret can be
   stored; Zoneforge warns before it expires.
4. **Sign-in behaviour:** a button next to the local sign-in, or redirect
   directly to the provider. Optionally sign out at the provider as well.
5. **Account behaviour:** create accounts at the first sign-in, link existing
   local accounts by e-mail address, and delete accounts that no longer exist
   at the provider after a period.
6. **Assignments** decide who gets in: groups or roles of the provider mapped
   to Zoneforge groups, or all signed-in users. Without an assignment, nobody
   from the provider has access.
7. **Test sign-in** shows the received claims, groups and roles and the
   matching assignments. Then switch **Connection active** on.

With **Read directory** (Keycloak and Entra ID with a read-only service
account), groups and roles can be chosen from a list, users pre-created and
orphaned accounts found.

!!! warning "Keep a local administrator"
    Zoneforge warns when no local administrator account exists. If the
    provider fails, only a local account can still sign in.

Issuer, client ID and client secret can also be set through environment
variables; they are then locked in the interface.
