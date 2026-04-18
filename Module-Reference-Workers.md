# Module Reference: Workers

Code-level reference for every worker/subsystem module outside `decnet/web/`. For the pipeline overview see [Design overview](Design-Overview); for log format see [Logging](Logging-and-Syslog).

Each subsection lists: **entrypoint** (function spawned by the lifespan or CLI), **loop** (what it does on each tick), **reads** (input source), **writes** (output sink).

Citation format: `decnet/<path>::<symbol>`.

---

## `decnet/collector/` — Host-side Docker log collector

Streams logs out of every DECNET-owned container on the host, parses the RFC 5424 line format, and appends to the shared JSON ingest file that `decnet/web/ingester.py` tails.

### `collector/worker.py`

- **Entrypoint:** `worker.py::log_collector_worker` — asyncio task started by the API lifespan.
- **Loop:** enumerate running service containers via the Docker SDK; per container, spawn `_stream_container` which opens a log stream and appends parsed events to the ingest file. Rate-limits duplicate events.
- **Reads:** Docker API container log streams; `decnet-state.json` (for the canonical service container name set).
- **Writes:** JSON ingest log file (consumed by `web/ingester.py`).

Key functions:
- `worker.py::parse_rfc5424` — parse a DECNET RFC 5424 line into a structured dict (SD params, IP fields, msg k/v).
- `worker.py::is_service_container`, `is_service_event` — gate which containers to ingest.
- `worker.py::_stream_container` — per-container streaming loop; `_reopen_if_needed` handles inode changes (log rotation).
- `worker.py::_should_ingest` — dedup + rate-limit filter.
- Consts: `_RFC5424_RE`, `_SD_BLOCK_RE`, `_PARAM_RE`, `_IP_FIELDS`, `_MSG_KV_RE`.

---

## `decnet/profiler/` — Attacker profile builder

Incrementally joins raw log rows into per-attacker profiles in the `attackers` + `attacker_behavior` tables.

### `profiler/worker.py`

- **Entrypoint:** `worker.py::attacker_profile_worker` — long-running asyncio task.
- **Loop:** every N seconds, fetch logs with `id > last_id` (`_incremental_update`), bucket by attacker IP, call `_update_profiles` to upsert `Attacker` and `AttackerBehavior` rows. State key `_STATE_KEY` persists the last-seen log id.
- **Reads:** `logs` table (incremental via `get_logs_after_id`).
- **Writes:** `attackers`, `attacker_behavior`, `state` tables.

Helpers: `_build_record`, `_first_contact_deckies`, `_extract_commands_from_events`. Consts: `_BATCH_SIZE`, `_COMMAND_EVENT_TYPES`, `_COMMAND_FIELDS`.

### `profiler/behavioral.py`

Stateless analyzers used by `worker.py::_update_profiles`.

- `behavioral.py::timing_stats` — inter-arrival time mean/stddev/CV.
- `behavioral.py::classify_behavior` — coarse behavior bucket (scanner / interactive / automated).
- `behavioral.py::guess_tools` — match (mean IAT, CV) against C2 beacon profiles.
- `behavioral.py::detect_tools_from_headers` — scan HTTP `request` events for tool-identifying headers.
- `behavioral.py::phase_sequence` — derive recon→exfil transitions.
- `behavioral.py::sniffer_rollup` — roll up `tcp_syn_fingerprint` + `tcp_flow_timing` events.
- `behavioral.py::build_behavior_record` — compose the dict persisted to `attacker_behavior`.
- Helpers: `_os_from_ttl`, `_int_or_none`, `guess_tool` (deprecated, kept for BC).

---

## `decnet/sniffer/` — Fleet-wide passive MACVLAN sniffer

Runs as a `fleet_singleton` container on the MACVLAN (or falls back to the `ipvlan` host iface) and emits TLS/TCP fingerprints for every flow touching a decky.

### `sniffer/worker.py`

- **Entrypoint:** `worker.py::sniffer_worker` — started as `asyncio.create_task` by the API lifespan.
- **Loop:** `worker.py::_sniff_loop` (runs in a dedicated thread via `asyncio.to_thread`) drives `scapy.sniff` on the MACVLAN interface; each packet goes to `SnifferEngine.on_packet`.
- **Reads:** live packets on the sniffer interface; `decnet-state.json` → `_load_ip_to_decky`.
- **Writes:** RFC 5424 syslog lines via `sniffer/syslog.py::write_event` (both raw syslog and parsed JSON).

Helpers: `_interface_exists`, `_load_ip_to_decky`.

### `sniffer/fingerprint.py::SnifferEngine`

Stateful TLS + TCP fingerprint engine. Tracks sessions, TCP RTTs, flow aggregation, dedup. Emits `tls_handshake`, `tcp_syn_fingerprint`, `tcp_flow_timing` events.

Notable methods: `on_packet` (main dispatch), `_update_flow`, `_flush_flow`, `flush_all_flows`, `_flush_idle_flows`, `_resolve_decky`, `_is_duplicate`. Private parsers: `_parse_client_hello`, `_parse_server_hello`, `_parse_certificate`, `_parse_x509_der`, `_extract_sans`; fingerprint algorithms: `_ja3`, `_ja3s`, `_ja4`, `_ja4s`, `_ja4l`.

### `sniffer/p0f.py`

Passive OS fingerprinting (p0f-lite).

- `initial_ttl` — round observed TTL up to the nearest initial-TTL bucket.
- `hop_distance` — estimate hop count.
- `guess_os` — coarse OS bucket from SYN characteristics.
- `_match_signature` — predicate evaluator.

### `sniffer/syslog.py`

RFC 5424 emitter for the sniffer.

- `syslog.py::syslog_line` — build a line.
- `syslog.py::write_event` — append a syslog line to the raw log and its parsed JSON to the json log.
- Helpers: `_sd_escape`, `_sd_element`. Consts: `_FACILITY_LOCAL0`, `_SD_ID`, `_NILVALUE`, `SEVERITY_INFO`, `SEVERITY_WARNING`, `_MAX_HOSTNAME`, `_MAX_APPNAME`, `_MAX_MSGID`.

---

## `decnet/prober/` — Active attacker fingerprinting

Standalone worker process (separate from the API) that actively probes IPs observed in the logs to collect JARM, HASSHServer, and TCP/IP fingerprints without ever impersonating DECNET.

### `prober/worker.py`

- **Entrypoint:** `worker.py::prober_worker` — main loop for the standalone prober process.
- **Loop:** tail the JSON ingest log (`_discover_attackers`), cycle through unique attacker IPs (`_probe_cycle`), run `_jarm_phase`, `_hassh_phase`, `_tcpfp_phase`, emit results as RFC 5424 events via `_syslog_line` + `_write_event`.
- **Reads:** JSON ingest log; configured probe targets.
- **Writes:** RFC 5424 events into the ingest file so the regular collector pipeline picks them up.

### `prober/jarm.py`

Pure-stdlib JARM TLS fingerprinting (10 ClientHello probes, reassembled into the 62-char JARM hash).

- `jarm.py::jarm_hash` — public entrypoint.
- Helpers: `_build_client_hello`, `_send_probe`, `_parse_server_hello`, `_compute_jarm`; per-extension builders (`_ext_*`).

### `prober/hassh.py`

HASSHServer SSH fingerprinting (MD5 of `kex;enc_s2c;mac_s2c;comp_s2c` name-lists).

- `hassh.py::hassh_server` — public entrypoint.
- Helpers: `_ssh_connect`, `_read_banner`, `_read_ssh_packet`, `_parse_kex_init`, `_compute_hassh`, `_recv_exact`.

### `prober/tcpfp.py`

TCP/IP stack fingerprinting via crafted SYN + SYN-ACK analysis (scapy).

- `tcpfp.py::tcp_fingerprint` — public entrypoint.
- Helpers: `_send_syn`, `_send_rst`, `_parse_synack`, `_extract_options_order`, `_compute_fingerprint`.

---

## `decnet/mutator/` — Persona mutation engine

Periodically swaps a decky's services/personas (intra-archetype shuffle) so the same IP/MAC shows different attack surfaces over time. See [Mutation and Randomization](Mutation-and-Randomization).

### `mutator/engine.py`

- **Entrypoint:** `engine.py::run_watch_loop` — infinite loop checking for deckies past their mutation interval; spawned by the CLI or the API.
- **Loop:** `mutate_all` iterates due deckies → `mutate_decky` runs intra-archetype shuffle (rewrite compose, `docker compose up -d`).
- **Reads:** `decnet-state.json`, repository (per-decky mutation interval).
- **Writes:** rewritten `docker-compose.yml`, updated state, new containers.

---

## `decnet/correlation/` — Cross-decky attacker traversal

Builds attacker-traversal graphs by correlating events across multiple deckies.

### `correlation/engine.py::CorrelationEngine`

- **Entrypoint:** `ingest_file(path)` (batch) or `ingest(line)` (stream) — no background task by default; callable from CLI and tests.
- **Loop:** per-line: parse with `parser.parse_line`, append `TraversalHop` to per-IP `AttackerTraversal`.
- **Reads:** RFC 5424 syslog lines (file or stream).
- **Writes:** nothing by default; exposes `traversals(min_deckies)`, `all_attackers()`, `report_table()`, `report_json()`, `traversal_syslog_lines()`. Helper `_fmt_duration`.

### `correlation/graph.py`
Data classes. `TraversalHop` = a single event; `AttackerTraversal` = all activity from one IP across ≥ 2 deckies with `first_seen`, `last_seen`, `duration_seconds`, `deckies` (ordered), `decky_count`, `path` (`decky-01 → decky-03 → decky-07`), `to_dict`.

### `correlation/parser.py`
Stateless RFC 5424 parser shared by `correlation/engine.py` and ad-hoc tooling.

- `parser.py::parse_line` — parse one line into `LogEvent`.
- `parser.py::LogEvent` — parsed event record.
- Helpers: `_parse_sd_params`, `_extract_attacker_ip`. Consts: `_RFC5424_RE`, `_SD_BLOCK_RE`, `_PARAM_RE`, `_IP_FIELDS`.

---

## `decnet/engine/` — Deploy/teardown orchestration

### `engine/deployer.py`

- **Entrypoint:** `deployer.py::deploy`, `teardown`, `status` — called from the CLI and the fleet router.
- **Loop (`deploy`):** render `docker-compose.yml` from archetypes + service plugins → sync the canonical `syslog_bridge.py` into every build context (`_sync_logging_helper`) → invoke `docker compose up -d` via `_compose` with retry on transient failures (`_compose_with_retry`).
- **Reads:** CLI args / INI config / archetype definitions / service plugin `compose_fragment`.
- **Writes:** `docker-compose.yml`, built images, running containers, `decnet-state.json`.

Consts: `COMPOSE_FILE`, `_CANONICAL_LOGGING`, `_PERMANENT_ERRORS`. Helper: `_print_status`.

See [Deployment Modes](Deployment-Modes) and [Teardown and State](Teardown-and-State).

---

## `decnet/logging/` — Application logging helpers

Standard-library `logging` integration that makes DECNET's own Python logs RFC 5424-compliant and mergeable with service logs.

### `logging/__init__.py`
- `__init__.py::get_logger(component)` — return a named logger that self-identifies as `component` in RFC 5424.
- `__init__.py::enable_trace_context` — install the OTEL trace-context filter on the root `decnet` logger.
- `__init__.py::_ComponentFilter`, `_TraceContextFilter` — inject `decnet_component`, `otel_trace_id`, `otel_span_id` onto LogRecords so the formatter can emit them as SD params.

### `logging/syslog_formatter.py`
- `syslog_formatter.py::format_rfc5424` — return a single RFC 5424-compliant syslog line (no trailing newline).
- Helpers: `_pri`, `_truncate`, `_sd_escape`, `_sd_element`. Consts: `FACILITY_LOCAL0`, `NILVALUE`, `_SD_ID`, `SEVERITY_INFO`, `SEVERITY_WARNING`, `SEVERITY_ERROR`, `_MAX_HOSTNAME`, `_MAX_APPNAME`, `_MAX_MSGID`.

### `logging/file_handler.py`
- `file_handler.py::write_syslog` — write a single RFC 5424 line to the rotating log file.
- `file_handler.py::get_log_path` — return the configured log file path.
- `file_handler.py::_init_file_handler`, `_get_logger`. Consts: `_LOG_FILE_ENV`, `_DEFAULT_LOG_FILE`, `_MAX_BYTES`, `_BACKUP_COUNT`.

### `logging/inode_aware_handler.py`
- `inode_aware_handler.py::InodeAwareRotatingFileHandler` — RotatingFileHandler that detects external deletion/rotation (logrotate) and reopens the target. Methods: `_should_reopen`, `emit`.

### `logging/forwarder.py`
- `forwarder.py::parse_log_target` — parse `"ip:port"` into `(host, port)`.
- `forwarder.py::probe_log_target` — TCP-connect probe for reachability.

---

## See also

- [Design overview](Design-Overview)
- [REST API](REST-API-Reference)
- [Logging](Logging-and-Syslog)
- [Services catalog](Services-Catalog)
- [Developer guide](Developer-Guide)
