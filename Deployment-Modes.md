# Deployment Modes: UNIHOST and SWARM

DECNET's `deploy` command takes a `--mode` flag that selects how the fleet of
deckies is laid out across real hardware. Two modes are defined:

- `unihost` — a single real host runs all deckies as containers.
- `swarm` — multiple real hosts each run a subset of deckies (multi-host).

The mode is validated in `decnet/cli.py` (`deploy --mode`) and stored on the
`DecnetConfig` object consumed by `decnet/engine/deployer.py`. The orchestrator
in `decnet/composer.py` emits the Docker Compose file used by either mode.

See also: [CLI reference](CLI-Reference), [INI format](INI-Config-Format),
[Networking: MACVLAN and IPvlan](Networking-MACVLAN-IPVLAN),
[Teardown](Teardown-and-State).

---

## When to use which

| Criterion                       | UNIHOST                    | SWARM                               |
|---------------------------------|----------------------------|-------------------------------------|
| Hosts involved                  | 1                          | N                                   |
| Setup complexity                | low                        | higher (needs fleet orchestration)  |
| Deckies per host                | all of them                | split across hosts                  |
| Fits home lab / single server   | yes                        | overkill                            |
| Fits multi-subnet / multi-site  | no                         | yes                                 |
| Failure blast radius            | whole fleet on one box     | isolated per host                   |
| Recommended for first runs      | yes                        | no                                  |

UNIHOST is the default (`--mode unihost`) and what the README's quickstart
assumes. SWARM is the deployment posture for a real honeynet spanning multiple
boxes.

---

## UNIHOST

```
                 attacker LAN 192.168.1.0/24
  +---------------------------------------------------+
  |                                                   |
  | [host]  eth0   decnet_lan (MACVLAN / IPvlan L2)   |
  |   |- decky-01 .10                                 |
  |   |- decky-02 .11                                 |
  |   |- decky-03 .12                                 |
  |   |- decky-04 .13                                 |
  |   '- decky-05 .14                                 |
  +---------------------------------------------------+
                         |
              (isolated mgmt path)
                         v
                logging / SIEM network
```

One host, one MACVLAN or IPvlan L2 network, N deckies. The host also runs the
collector/API and forwards logs out-of-band to the isolated logging network.

### CLI

```
# Dry-run: generate compose, no containers
decnet deploy --mode unihost --deckies 3 --randomize-services --dry-run

# Full deploy (root required for MACVLAN)
sudo decnet deploy \
     --mode unihost \
     --deckies 5 \
     --interface eth0 \
     --randomize-services
```

Flags worth knowing (full table in [CLI reference](CLI-Reference)):

- `--deckies / -n` — number of deckies on this host.
- `--interface / -i` — parent NIC. Auto-detected via `detect_interface()`.
- `--ipvlan` — switch to IPvlan L2. Required on WiFi.
- `--services`, `--randomize-services`, `--archetype` — service selection.
- `--distro`, `--randomize-distros` — OS heterogeneity.
- `--mutate-interval` — rotate services every N minutes.
- `--dry-run` — write the compose file under `deploy/` without starting.

### INI

The same deployment can be expressed declaratively via `--config`:

```
decnet deploy --mode unihost --config ./my-fleet.ini
```

See [INI format](INI-Config-Format) for the full schema; `cli.py`'s config
path calls `load_ini` and `build_deckies_from_ini`.

---

## SWARM (multihost)

```
           attacker network(s)
     ------------------------------
       |              |          |
   [host-A]       [host-B]   [host-C]
    decky-01       decky-04   decky-07
    decky-02       decky-05   decky-08
    decky-03       decky-06   decky-09

     \__________________|__________________/
                        |
               isolated mgmt / SIEM
```

Each real host runs a UNIHOST-shaped deployment over its own slice of the IP
space. An external orchestrator (Ansible, sshpass-driven scripts, etc.)
invokes `decnet deploy --mode swarm ...` on each host in turn. The CLI
currently accepts `swarm` as a valid mode — the fleet-wide orchestration layer
lives outside the DECNET binary and is the operator's responsibility. See the
README's architecture section for the intended shape.

### CLI

Run on each host, coordinating IP ranges so deckies do not collide:

```
# host-A
sudo decnet deploy \
     --mode swarm \
     --deckies 3 \
     --interface eth0 \
     --ip-start 192.168.1.10 \
     --randomize-services

# host-B
sudo decnet deploy \
     --mode swarm \
     --deckies 3 \
     --interface eth0 \
     --ip-start 192.168.1.20 \
     --randomize-services
```

`--ip-start` is the operator's primary tool for partitioning the subnet across
hosts; `allocate_ips` in `decnet/network.py` starts sequentially from that
address and skips reserved / in-use IPs.

### INI

For reproducible swarm rollouts, give each host its own INI and drive the
rollout from Ansible (or similar):

```
decnet deploy --mode swarm --config ./host-A.ini
decnet deploy --mode swarm --config ./host-B.ini
```

---

## What is common to both modes

- Compose generation in `decnet/composer.py` is mode-agnostic; the `mode`
  field is recorded on `DecnetConfig` for state/telemetry but the compose
  shape (base container + service containers sharing its network namespace
  via `network_mode: service:<base>`) is identical.
- Network driver selection (MACVLAN vs IPvlan L2) is per-host, controlled by
  `--ipvlan`. See [Networking: MACVLAN and IPvlan](Networking-MACVLAN-IPVLAN).
- Teardown is per-host: run `sudo decnet teardown --all` on each host in the
  swarm. See [Teardown](Teardown-and-State).

---

## Quick checklist

- Single box, one LAN -> UNIHOST.
- Multiple boxes across one or more LANs -> SWARM, driven by external
  orchestration, with non-overlapping `--ip-start` per host.
- Not sure -> start with UNIHOST and a small `--deckies` count.
