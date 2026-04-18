# Module Reference: Web

Code-level reference for every module under `decnet/web/`. For the user-facing API see [REST API](REST-API-Reference); for the dashboard UX see [Web Dashboard](Web-Dashboard); architecture is in [Design overview](Design-Overview).

Citation format: `decnet/web/<path>::<symbol>`.

---

## `decnet/web/api.py`

FastAPI application factory and lifespan wiring. Instantiates the `FastAPI` app, mounts every router under `decnet/web/router/`, attaches exception handlers, and owns the background-task handles for the ingester, profiler, prober, sniffer, and correlation workers.

- `api.py::get_background_tasks` — returns the live `dict` of worker task handles so the `/health` endpoint can introspect liveness.
- `api.py::lifespan` — async context manager run by FastAPI on startup/shutdown: initializes the repository, seeds the admin user, spawns worker tasks, and cancels them on exit.
- `api.py::validation_exception_handler` — maps request-validation errors to the specific HTTP codes the contract tests require.
- `api.py::pydantic_validation_exception_handler` — handles Pydantic errors raised during manual model instantiation (e.g. state hydration).

---

## `decnet/web/auth.py`

Password hashing and JWT issuance primitives. No business logic — just stateless helpers shared by the login router and dependency injectors.

- `auth.py::verify_password` — sync bcrypt verify.
- `auth.py::get_password_hash` — sync bcrypt hash.
- `auth.py::averify_password` — async verify (offloaded to a threadpool).
- `auth.py::ahash_password` — async hash (threadpool).
- `auth.py::create_access_token` — issue a signed JWT with configured TTL and subject claim.

---

## `decnet/web/ingester.py`

Background worker that tails the DECNET ingest log (`DECNET_INGEST_LOG_FILE.json`) and writes rows into the `logs` and `bounties` tables. Checkpoints file offset via the `State` table so restarts are idempotent.

- `ingester.py::log_ingestion_worker` — asyncio task loop: tail + parse + flush batches.
- `ingester.py::_flush_batch` — commits a batch of log rows and returns the new file position (bulk-insert, one transaction).
- `ingester.py::_extract_bounty` — inspects a parsed log row and returns a bounty payload (creds, uploaded files, etc.) or `None`.
- Const: `_INGEST_STATE_KEY` — key under which the tail offset is stored in `State`.

---

## `decnet/web/dependencies.py`

FastAPI dependencies for repository injection, authentication, RBAC, and user-cache management. Every router imports from here — never directly from the repo module.

- `dependencies.py::get_repo` — repository DI entrypoint; returns the configured `BaseRepository` singleton.
- `dependencies.py::invalidate_user_cache` — drop a single username (or all) from the auth caches (`_get_user_cached`, `get_user_by_username_cached`).
- `dependencies.py::get_user_by_username_cached` — TTL-cached lookup used on the login hot path.
- `dependencies.py::get_stream_user` — auth for SSE endpoints; accepts Bearer header **or** `?token=` query param (EventSource cannot set headers).
- `dependencies.py::get_current_user` — Bearer-token auth; enforces the `must_change_password` flag.
- `dependencies.py::get_current_user_unchecked` — same, but skips the change-password gate (used by the change-password endpoint itself).
- `dependencies.py::require_role` — factory returning an RBAC dependency enforcing role membership (`admin`, `analyst`, `viewer`).
- `dependencies.py::require_stream_role` — same, for SSE endpoints that take a query-param token.
- Private helpers: `_reset_user_cache`, `_get_user_cached`, `_decode_token` — cache reset (tests), cached user fetch by UUID, JWT decode.
- Consts: `_USER_TTL`, `_USERNAME_TTL` — cache TTLs in seconds.

---

## `decnet/web/db/`

### `db/factory.py`
Repository factory. Selects a `BaseRepository` implementation based on the `DECNET_DB_TYPE` env var (`sqlite` or `mysql`). Returns a module-level singleton.

- `db/factory.py::get_repository` — construct and cache the active repository.

### `db/repository.py`
Abstract base class declaring every storage operation the dashboard and workers rely on.

- `db/repository.py::BaseRepository` — abstract interface.
  Notable methods: `initialize`, `add_log`, `add_logs`, `get_logs`, `get_total_logs`, `get_stats_summary`, `get_deckies`, `get_user_by_username`, `get_user_by_uuid`, `create_user`, `update_user_password`, `list_users`, `delete_user`, `update_user_role`, `purge_logs_and_bounties`, `add_bounty`, `get_bounties`, `get_total_bounties`, `get_state`, `set_state`, `get_max_log_id`, `get_logs_after_id`, `get_all_bounties_by_ip`, `get_bounties_for_ips`, `upsert_attacker`, `upsert_attacker_behavior`, `get_attacker_behavior`, `get_behaviors_for_ips`, `get_attacker_by_uuid`, `get_attackers`, `get_total_attackers`, `get_attacker_commands`, `get_attacker_artifacts`.

### `db/sqlmodel_repo.py`
Shared SQLModel/SQLAlchemy-async concrete implementation. Both the SQLite and MySQL backends subclass this and override only dialect-specific bits (DDL introspection, `get_log_histogram`).

- `db/sqlmodel_repo.py::SQLModelRepository` — concrete async repository.
- `db/sqlmodel_repo.py::_detach_close` — runs session close in a fresh asyncio task so cancellation in the caller never leaves sessions hanging.
- `db/sqlmodel_repo.py::_safe_session` — session context manager with cancellation-safe cleanup.
- Key methods: `initialize`, `reinitialize`, `add_log`, `add_logs`, `get_logs`, `get_log_histogram` (override per backend), `get_stats_summary`, `upsert_attacker`, `upsert_attacker_behavior`, `get_attacker_commands`, `get_attacker_artifacts`. Many private helpers for filter composition, JSON-field equality, and row normalization.

### `db/sqlite/database.py`
- `get_async_engine`, `get_sync_engine`, `init_db`, `get_session` — SQLite engine and session factories. `init_db` creates tables synchronously (used by CLI/tests).

### `db/sqlite/repository.py`
- `SQLiteRepository` — `SQLModelRepository` subclass using `aiosqlite`. Overrides `_migrate_attackers_table`, `_json_field_equals`, `get_log_histogram` for SQLite dialect.

### `db/mysql/database.py`
MySQL async engine factory.

- `build_mysql_url` — compose an async SQLAlchemy URL using `asyncmy`.
- `resolve_url` — explicit arg → `DECNET_DB_URL` env → built from components.
- `get_async_engine` — create the `AsyncEngine`.
- Consts: `DEFAULT_POOL_SIZE`, `DEFAULT_MAX_OVERFLOW`, `DEFAULT_POOL_RECYCLE`, `DEFAULT_POOL_PRE_PING`.

### `db/mysql/repository.py`
- `MySQLRepository` — `SQLModelRepository` subclass using `asyncmy`. Adds MySQL migrations (`_migrate_attackers_table`, `_migrate_column_types` to upgrade `TEXT` → `MEDIUMTEXT` on large-JSON columns) and dialect-specific histogram SQL.

### `db/models.py`
SQLModel table classes and Pydantic request/response DTOs.

- Tables: `User`, `Log`, `Bounty`, `State`, `Attacker`, `AttackerBehavior` (1:1 with `Attacker` by UUID).
- Request models: `LoginRequest`, `ChangePasswordRequest`, `MutateIntervalRequest`, `DeployIniRequest`, `CreateUserRequest`, `UpdateUserRoleRequest`, `ResetUserPasswordRequest`, `DeploymentLimitRequest`, `GlobalMutationIntervalRequest`.
- Response models: `Token`, `LogsResponse`, `BountyResponse`, `AttackersResponse`, `StatsResponse`, `UserResponse`, `ConfigResponse`, `AdminConfigResponse`, `ComponentHealth`, `HealthResponse`.
- Helpers: `_normalize_null` — collapses SQL `NULL` / empty-string variance.

---

## `decnet/web/router/`

All route modules follow one pattern: declare a module-level `APIRouter`, attach a single endpoint function. The aggregator `router/__init__.py` imports and mounts them. Response caches (`functools.lru_cache` with TTL) are used on read endpoints where invalidation is explicit.

### `router/logs/`
- `api_get_logs.py::get_logs` — paginated log feed with filters. Cached total-count via `_get_total_logs_cached` / `_reset_total_cache`.
- `api_get_histogram.py::get_logs_histogram` — binned log timeseries for the dashboard chart.

### `router/stats/`
- `api_get_stats.py::get_stats` — dashboard summary: event counts, attackers, bounties, deckies. Cached.

### `router/stream/`
- `api_stream_events.py::stream_events` — Server-Sent Events endpoint streaming new logs by id. Uses `get_stream_user` (query-param token). `_build_trace_links` builds OTEL span links from persisted `trace_id` / `span_id`.

### `router/bounty/`
- `api_get_bounties.py::get_bounties` — paginated bounty (captured credentials/files) feed. TTL-cached defaults.

### `router/attackers/`
- `api_get_attackers.py::get_attackers` — paginated attacker profile list. Cached total.
- `api_get_attacker_detail.py::get_attacker_detail` — single attacker profile joined with its `AttackerBehavior` row.
- `api_get_attacker_commands.py::get_attacker_commands` — paginated executed-commands list per attacker, optional service filter.
- `api_get_attacker_artifacts.py::get_attacker_artifacts` — captured file-drop artifacts for an attacker, newest first.

### `router/artifacts/`
- `api_get_artifact.py::get_artifact` — download a single captured artifact. `_resolve_artifact_path` validates inputs, resolves the on-disk path, and asserts it stays under `ARTIFACTS_ROOT` (path-traversal guard). Regex guards `_DECKY_RE`, `_STORED_AS_RE` sanitize path components.

### `router/fleet/`
- `api_deploy_deckies.py::api_deploy_deckies` — server-side deploy trigger (admin only). See [CLI Reference](CLI-Reference) for the same operation from shell.
- `api_get_deckies.py::get_deckies` — running decky inventory. Cached.
- `api_mutate_decky.py::api_mutate_decky` — force-mutate a single decky. See [Mutation and Randomization](Mutation-and-Randomization).
- `api_mutate_interval.py::api_update_mutate_interval` — set a decky's per-machine mutation interval. `_parse_duration` converts `5d`/`12h` strings to minutes.

### `router/config/`
- `api_get_config.py::api_get_config` — read the active config and user list (cached via `_get_list_users_cached` and `_get_state_cached`). `invalidate_list_users_cache` is called after any user mutation.
- `api_update_config.py::api_update_deployment_limit`, `api_update_global_mutation_interval` — write config knobs.
- `api_manage_users.py::api_create_user`, `api_delete_user`, `api_update_user_role`, `api_reset_user_password` — admin-only user CRUD.
- `api_reinit.py::api_reinit` — destructive reinit endpoint (drops logs/bounties/attackers, keeps users). Admin only.

### `router/auth/`
- `api_login.py::login` — username/password → JWT.
- `api_change_pass.py::change_password` — enforced when `must_change_password` is set; uses `get_current_user_unchecked`.

### `router/health/`
- `api_get_health.py::get_health` — aggregated health: DB liveness (`_check_database_cached`), Docker daemon reachable, background-worker statuses from `api.get_background_tasks()`. Cache reset helpers (`_reset_db_cache`, `_reset_docker_cache`) exist for tests.

---

## See also

- [Design overview](Design-Overview)
- [REST API](REST-API-Reference)
- [Logging](Logging-and-Syslog)
- [Services catalog](Services-Catalog)
- [Developer guide](Developer-Guide)
