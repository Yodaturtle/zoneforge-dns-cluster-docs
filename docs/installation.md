# Installation and first setup

## Requirements

- A Linux host with Docker Engine and the Compose plugin (amd64 or arm64)
  and about 512 MB of free memory.
- One or more PowerDNS Authoritative Servers with a database backend (for
  example SQLite, MySQL/MariaDB or PostgreSQL) and the HTTP API enabled:

    ```ini
    webserver=yes
    webserver-address=0.0.0.0
    webserver-allow-from=192.0.2.0/24
    api=yes
    api-key=<a long random value>
    ```

    Zoneforge is developed and tested against PowerDNS Authoritative Server 4.9.
- For clusters: `primary=yes` on the primary, `secondary=yes` on secondaries,
  port 53 (UDP and TCP) open between the name servers, and `allow-axfr-ips=`
  **left empty** on primaries. Zoneforge sets transfer permissions per zone;
  a global list in the PowerDNS configuration would override them.
- Network access from Zoneforge to the API port and to port 53 of every node.
- A reverse proxy with TLS in front of Zoneforge. Passkeys only work with an
  `https://` address and a host name.

!!! note "HTTP or HTTPS to the PowerDNS API"
    PowerDNS serves its API over plain HTTP. That is fine on the same host or a
    trusted management network. Across other networks, put a reverse proxy with
    TLS in front of the API. Zoneforge can create the certificate for that proxy
    itself, see [HTTPS to the PowerDNS API](nodes-and-clusters.md#https-to-the-powerdns-api).
    This is a recommendation, not a requirement.

## Installing the container

The image is published as `ghcr.io/yodaturtle/zoneforge-dns-cluster` for
amd64 and arm64.

1. Create a directory and save the example Compose file from the repository
   as `compose.yml`.
2. Create the master key. It encrypts stored secrets such as PowerDNS API
   keys, TSIG keys and TOTP secrets. The container runs as user 65532:

    ```sh
    mkdir secrets
    openssl rand -hex 32 > secrets/zoneforge_master_key
    sudo chown 65532:65532 secrets/zoneforge_master_key
    sudo chmod 400 secrets/zoneforge_master_key
    ```

3. Set `ZONEFORGE_PUBLIC_URL` to the address under which users reach the
   interface, for example `https://dns.example.net`.
4. If the reverse proxy forwards client addresses, enter its address in
   `ZONEFORGE_TRUSTED_PROXIES`. Without it, sign-in limits and logs see the
   proxy address instead of the client.
5. Start the container:

    ```sh
    docker compose up -d
    ```

6. Point the reverse proxy at port 8080 of the container.

The container serves plain HTTP on port 8080, runs read-only without
capabilities and keeps all data in the volume mounted at `/var/lib/zoneforge`.
`/health/live` and `/health/ready` answer health checks.

To build the image yourself, replace the `image:` line with `build: .` in a
clone of the repository and run `docker compose build`. The build needs nothing
but Docker.

### Environment variables

| Variable | Default | Purpose |
| --- | --- | --- |
| `ZONEFORGE_PUBLIC_URL` | – (required) | Address of the interface as users reach it. Links, cookies and passkeys depend on it. |
| `ZONEFORGE_MASTER_KEY_FILE` | `/run/secrets/zoneforge_master_key` | File with the master key (64 hexadecimal characters). |
| `ZONEFORGE_LISTEN_ADDR` | `0.0.0.0:8080` | Address and port inside the container. |
| `ZONEFORGE_DATA_DIR` | `/var/lib/zoneforge` | Data directory with the SQLite database. |
| `ZONEFORGE_TRUSTED_PROXIES` | – | Comma-separated addresses of reverse proxies whose forwarded client addresses are accepted. |
| `ZONEFORGE_PRIVATE_TARGETS` | – | Hosts, addresses or networks in private ranges that webhooks, instance connections and the identity provider may reach. |
| `ZONEFORGE_RESOLVER` | `9.9.9.9` | Resolver for the public view of a zone (delegation, DS records). |
| `ZONEFORGE_AUTH_LOG_FILE` | – | Separate sign-in log for tools such as fail2ban, see [Operation](operation.md#sign-in-log-for-fail2ban). |
| `ZONEFORGE_LOG_LEVEL` | `info` | `debug`, `info`, `warn` or `error`. |
| `ZONEFORGE_OIDC_ISSUER`, `ZONEFORGE_OIDC_CLIENT_ID`, `ZONEFORGE_OIDC_CLIENT_SECRET_FILE` | – | Single sign-on values from outside. They take precedence over the interface and are locked there. |
| `ZONEFORGE_MAIL_SMTP_PASSWORD_FILE`, `ZONEFORGE_MAIL_M365_CLIENT_SECRET_FILE`, `ZONEFORGE_MAIL_ACCOUNT_CLIENT_SECRET_FILE` | – | Mail secrets as files instead of values stored in the interface. |

Everything else is set in the interface.

## Setup wizard

Open the public address. A fresh instance shows the setup wizard:

![Setup wizard of a new instance](images/setup.png){ .shot }

| Field | Meaning |
| --- | --- |
| Language of the installation | Default language for everyone who has not chosen one, and for notifications. English or German. |
| Name of this instance | Shown in the sidebar, the browser title and notifications. Can be changed later under Settings. |
| Username, display name, password | The first administrator. The password needs at least 12 characters. |

!!! warning "Complete the wizard right away"
    The wizard works exactly once and needs no credentials. Complete it right
    after the first start, before the instance is reachable for others.

## Signing in

![Sign-in page](images/login.png){ .shot }

Sign in with the account from the wizard. The version number is shown below
the form; the language can be switched there as well.

- After five failed attempts for one username, that username is refused for
  15 minutes. Thirty failed attempts from one address block that address for
  the same time.
- With a second factor, the form asks for the code after a correct password.
  A recovery code can be entered instead.
- With passkeys, the browser offers them directly.
- A session ends after two hours without activity and after twelve hours at
  the latest.

Set up a second factor for the administrator account right after the first
sign-in (avatar at the bottom left → **Security**), see
[Two-factor sign-in and passkeys](users-and-sign-in.md#two-factor-sign-in-and-passkeys).

## First steps

1. **Nodes & clusters → Nodes:** add your PowerDNS servers. A node is switched
   on only after a successful connection check.
2. **Nodes & clusters → Clusters:** create a cluster, choose the primary and
   the default name servers.
3. **Zones:** create zones in the cluster, import zone files, or adopt zones
   that already exist on a server.
4. **Settings → Email** and **Notifications:** decide who is told about
   problems.

The following chapters describe each step.
