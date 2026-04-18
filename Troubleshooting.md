# Troubleshooting

Common gotchas when deploying and running DECNET.

## Networking

### MACVLAN fails on WSL

WSL does not play nicely with MACVLAN drivers. Options:

- Run DECNET on bare metal or inside a proper VM (preferred).
- Fall back to IPVLAN by passing `--ipvlan` on the deploy command.

See [[Home]] for supported environments.

### NIC not in promiscuous mode

Deckies and the sniffer need the host NIC in promiscuous mode to see decoy-directed traffic. If captures look empty:

```bash
sudo ip link set <iface> promisc on
```

## Auth and Startup

### `admin/admin` rejected at startup

Intentional. DECNET refuses to boot with the trivial default. Set `DECNET_ADMIN_USER` and `DECNET_ADMIN_PASSWORD` to real values.

### JWT secret too short

`DECNET_JWT_SECRET` must be at least **32 bytes** for HS256 (RFC 7518 §3.2). Shorter secrets are rejected at startup with an explicit error. See `decnet/env.py`.

## Embedded vs Standalone Workers

Running both the embedded profiler/sniffer **and** a standalone instance causes duplicate or skipped events.

Fix: pick one. Unset the embed flags when running standalone workers:

```bash
unset DECNET_EMBED_PROFILER
unset DECNET_EMBED_SNIFFER
```

See [[Environment-Variables]].

## Python Runtime

### Python 3.14 GC instability under load

The 3.14 GC has surfaced crashes under DECNET's load profile. Pin to **Python 3.11 – 3.13** until upstream stabilizes.

## Database

### SQLite write contention

Under heavy concurrent event ingestion, SQLite can hit writer-lock contention. Switch the backend to MySQL.

See [[Database-Drivers]].

---

See also: [[Security-and-Stealth]] · [[Environment-Variables]] · [[Roadmap-and-Known-Debt]]
