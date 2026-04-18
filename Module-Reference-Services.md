# Module Reference: Services

Code-level view of every service plugin under `decnet/services/`. For the user-facing description of what each honeypot does (personas, credentials, bait), see [Services catalog](Services-Catalog). For writing your own plugin, see [Writing a Service Plugin](Writing-a-Service-Plugin).

Citation format: `decnet/services/<file>::<symbol>`.

---

## Core

### `services/base.py::BaseService`

Abstract contract every plugin implements. Class attributes:

- `name: str` — unique slug (e.g. `"ssh"`).
- `ports: list[int]` — ports the service listens on inside the container.
- `default_image: str` — Docker image tag, or `"build"` when a Dockerfile context is needed.
- `fleet_singleton: bool = False` — `True` means the service runs once fleet-wide, not per-decky (used by the sniffer).

Methods:

- `compose_fragment(decky_name, log_target, service_cfg) -> dict` — **abstract**; returns the docker-compose service dict. Networking keys are injected by the composer and **must not** be set here.
- `dockerfile_context() -> Path | None` — return the build-context path if a custom image is needed; `None` means `default_image` is pulled directly.

### `services/registry.py`

Plugin auto-discovery.

- `registry.py::_load_plugins` — walks `decnet/services/`, imports every module, and collects all `BaseService` subclasses.
- `registry.py::register_custom_service` — register an out-of-tree plugin at runtime (used by tests and third-party integrations).
- `registry.py::get_service(name)` — fetch one plugin by slug.
- `registry.py::all_services()` — return `{slug: instance}` for every registered plugin.

---

## Service plugins

All rows are subclasses of `BaseService`. The `Image` column is `build` for every in-tree plugin — each one ships a Dockerfile context under `templates/<slug>/`. See [Service Personas](Service-Personas) and [Archetypes](Archetypes) for how they're composed into deckies.

| Slug | Ports | Image | Class | One-line description |
|------|-------|-------|-------|----------------------|
| `conpot` | 502, 161 (UDP), 80 | build | `ConpotService` | ICS/SCADA honeypot covering Modbus, SNMP, and HTTP. |
| `docker_api` | 2375, 2376 | build | `DockerAPIService` | Fake Docker Engine API (unauthenticated + TLS ports). |
| `elasticsearch` | 9200 | build | `ElasticsearchService` | Exposed Elasticsearch REST endpoint with index bait. |
| `ftp` | 21 | build | `FTPService` | vsftpd honeypot with captured-upload persistence. |
| `http` | 80, 443 | build | `HTTPService` | Realistic HTTP/HTTPS web server with persona templates. |
| `https` | 443 | build | `HTTPSService` | TLS-terminated web persona (paired with `http` or standalone). |
| `imap` | 143, 993 | build | `IMAPService` | Dovecot IMAP/IMAPS with fake mailboxes. |
| `k8s` | 6443, 8080 | build | `KubernetesAPIService` | Mock Kubernetes API server surface. |
| `ldap` | 389, 636 | build | `LDAPService` | OpenLDAP with a seeded fake directory. |
| `llmnr` | 5355, 5353 | build | `LLMNRService` | LLMNR/mDNS/NBNS poisoning detector. |
| `mongodb` | 27017 | build | `MongoDBService` | Exposed MongoDB with unauthenticated collections. |
| `mqtt` | 1883 | build | `MQTTService` | Mosquitto broker with discoverable topics. |
| `mssql` | 1433 | build | `MSSQLService` | SQL Server persona emulating login + TDS banner. |
| `mysql` | 3306 | build | `MySQLService` | MySQL server with weak creds and seeded schema. |
| `pop3` | 110, 995 | build | `POP3Service` | Dovecot POP3/POP3S counterpart to `imap`. |
| `postgres` | 5432 | build | `PostgresService` | PostgreSQL server with bait databases. |
| `rdp` | 3389 | build | `RDPService` | RDP (xrdp) honeypot with credential capture. |
| `redis` | 6379 | build | `RedisService` | Unauthenticated Redis with bait keys. |
| `sip` | 5060 | build | `SIPService` | SIP/VoIP registrar bait. |
| `smb` | 445, 139 | build | `SMBService` | Samba server with seeded fake shares. |
| `smtp` | 25, 587 | build | `SMTPService` | Postfix SMTP endpoint with auth capture. |
| `smtp_relay` | 25, 587 | build | `SMTPRelayService` | Open-relay bait — accepts any RCPT TO and delivers. |
| `sniffer` | — | build | `SnifferService` | Fleet-wide passive MACVLAN sniffer (`fleet_singleton=True`). |
| `snmp` | 161 (UDP) | build | `SNMPService` | SNMP agent with fake MIB tree. |
| `ssh` | 22 | build | `SSHService` | Interactive OpenSSH (replaces Cowrie) for realistic fingerprints. |
| `telnet` | 23 | build | `TelnetService` | Real `busybox telnetd` with rsyslog logging pipeline. |
| `tftp` | 69 (UDP) | build | `TFTPService` | TFTP server bait for firmware-fetch probing. |
| `vnc` | 5900 | build | `VNCService` | VNC server with weak auth. |

---

## How they're assembled

- `engine/deployer.py` reads the archetype-selected slugs and calls each plugin's `compose_fragment()` to build `docker-compose.yml`. See [Module Reference: Workers](Module-Reference-Workers) for the deployer internals.
- The canonical `syslog_bridge.py` is copied into every active build context by `engine/deployer.py::_sync_logging_helper` so each container forwards logs identically. See [Logging](Logging-and-Syslog).

---

## See also

- [Services catalog](Services-Catalog) — user view: personas, creds, what each honeypot looks like to an attacker.
- [Writing a Service Plugin](Writing-a-Service-Plugin) — step-by-step guide.
- [Archetypes](Archetypes) — how slugs are bundled into OS personas.
- [Design overview](Design-Overview)
- [REST API](REST-API-Reference)
- [Logging](Logging-and-Syslog)
- [Developer guide](Developer-Guide)
