# REST API

*English translation of [api.md](../api.md). If the two differ, the German version is authoritative.*

With the REST API, scripts and other programs query the state of the hosts and runs, start a Linux, Docker Compose or Mailcow update, and have a host checked for updates. It lives under `/api/v1`, speaks JSON and belongs to the module `api` (default: on, see [Configuration](configuration.md#modules)). In addition there is `GET /metrics` with metrics for Prometheus ([below](#metrics-for-prometheus)).

The roles of the accesses correspond to those in the web UI: "Read only" can do what a **Viewer** can do, "Operator" can do what an **Operator** can do (start runs, check for updates, reboot, mark reboot notices as done, create a backup, read the system information). What the API deliberately **cannot** do is reserved for administrators in the web UI: create or change hosts, touch settings and users, and restore, download or delete backups. There is no access with more rights for that.

## Create an access

Administrators create accesses under "Administration → API access":

- **Name:** 1 to 40 characters (letters, digits, spaces, period, minus, underscore), unique regardless of case. The name later appears in the audit log and with the runs ("API · name").
- **Role:** "Read only" (the endpoints for reading) or "Operator" (additionally start runs, check for updates, reboot, reset reboot notices, trigger a backup and read the system information). In the web UI they correspond to "Viewer" and "Operator".
- **Validity:** 30 days, 90 days, 1 year or unlimited.

The token (`sup_` and 64 hex characters) is shown **only once** on the page after creating it. The database holds only its SHA-256 hash, just like with sessions. If it is lost, the access is revoked and a new one created. "Revoke" deletes the access immediately. The list shows role, creation (when, by whom), expiry and last use.

## Requests

Every request carries the token in the `Authorization` header:

    curl -H "Authorization: Bearer sup_…" https://upgrader.example.org/api/v1/hosts

Responses are JSON (only `/metrics` returns text) and are not cached (`Cache-Control: no-store`). Times are in the **local time of the server** as `YYYY-MM-DD HH:MM:SS`, without a time zone, as in the web UI.

## Endpoints

| Method and path | Role | What it does |
|---|---|---|
| `GET /api/v1/hosts` | read | all hosts with the state of the updates |
| `GET /api/v1/hosts/{id}` | read | one host, additionally with the pending Linux packages (`packages`) |
| `GET /api/v1/runs` | read | runs, newest first, with filters |
| `GET /api/v1/runs/{id}` | read | one run with its log |
| `POST /api/v1/hosts/{id}/runs` | Operator | starts a run: body `{"kind": "apt"}`, `"compose"`, `"mailcow"` or `"reboot"` (reboot) |
| `POST /api/v1/hosts/{id}/check` | Operator | checks the host for updates in the background (like the "Check" button) |
| `POST /api/v1/hosts/{id}/reboot-done` | Operator | resets the "Reboot required" notice (like "Done" in the web UI) |
| `POST /api/v1/backups` | Operator | creates a backup now (like "Back up now") and uploads it if the upload is on |
| `GET /api/v1/info` | Operator | versions of program, system and libraries, plus the load of the server (like the "About" page) |
| `GET /metrics` | read | metrics in the Prometheus format (text instead of JSON, see [below](#metrics-for-prometheus)) |

### Hosts

`GET /api/v1/hosts` returns `{"hosts": [ … ]}`. One host:

    {
      "id": 3, "name": "web1", "address": "10.0.0.5",
      "enabled": true,                      // false = paused
      "tags": ["prod", "web"],
      "online": true, "online_since": "2026-12-01 08:12:44",   // online: null = not checked yet
      "reboot_required": false,
      "busy": false,                        // a run is currently in progress on the host
      "running": null,                      // then "apt", "compose", "mailcow" or "reboot"
      "linux":   { "enabled": true, "schedule": "…", "pending": 4, "security": 1, "checked_at": "…" },
      "compose": { "enabled": true, "available": true, "schedule": null, "images_outdated": 2, "checked_at": "…" },
      "mailcow": { "configured": false, "enabled": true, "schedule": null, "update_available": null, "images_outdated": 0 },
      "maintenance_window": null,
      "last_run": { "kind": "apt", "status": "success", "started_at": "2026-12-04 03:00:02" },
      "load": {                             // null = not read yet or module monitoring off
        "checked_at": "2026-12-04 08:15:00",
        "cpu": { "cores": 4, "load_average": { "1m": 0.5, "5m": 0.4, "15m": 0.3 } },
        "memory": { "total_bytes": 4096000000, "used_bytes": 1024000000, "available_bytes": 3072000000, "percent": 25.0, "swap_total_bytes": 0, "swap_used_bytes": 0 },
        "disks": [ { "mount": "/", "filesystem": "/dev/sda1", "total_bytes": 10240000000, "used_bytes": 4096000000, "available_bytes": 6144000000, "percent": 40.0 } ]
      }
    }

`pending`, `security`, `compose.images_outdated` and `update_available` are `null` as long as nothing has been checked. `update_available` is `true` if `update.sh --check` reports an update or `mailcow.images_outdated` is greater than 0; these images of the Mailcow containers do not count in `compose.images_outdated`. `compose.available` says whether Docker was found on the host and the module is on. The single view adds `packages`, a list with `name`, `new_version`, `old_version` and `security`.

`load` is the load at the last reachability check (only with the module `monitoring`), `checked_at` the time of the measurement in the server's local time. Sizes are in bytes, `percent` is the used share. The processor appears only as load and number of cores, there is no percentage (unlike in `GET /api/v1/info`). For a paused or unreachable host this is the last state read, so check `online` and `checked_at`. Only the latest state exists, no history: for history, Prometheus reads `/metrics`.

### Runs

`GET /api/v1/runs` takes these parameters (all optional):

| Parameter | Values |
|---|---|
| `host` | number of a host |
| `status` | `success`, `failed`, `running`, `unreachable` |
| `kind` | `apt`, `compose`, `mailcow`, `reboot` |
| `limit` | 1 to 100, default 20 |
| `offset` | from 0, for paging |

The response is `{"runs": [ … ], "total": 57, "limit": 20, "offset": 0}`. A run has `id`, `host` (name), `kind`, `status`, `started_at`, `finished_at` (`null` while it runs) and `started_by`: `schedule`, `user:<name>`, `api:<name>`, `cli` or `null` for runs from older versions. The single view (`/runs/{id}`) additionally contains `log`; for running runs it can be incomplete.

### Start a run

    curl -X POST -H "Authorization: Bearer sup_…" \
         -d '{"kind": "apt"}' https://upgrader.example.org/api/v1/hosts/3/runs

Response on success: `202` and `{"started": true, "host": "web1", "kind": "apt"}`. The run begins in the background. There is no run number yet: while it runs, `busy` in `GET /api/v1/hosts/3` is `true`; afterwards it appears with `started_by: "api:<name>"` in `GET /api/v1/runs?host=3&limit=1`.

The same rules apply as in the web UI: only one run at a time on a host (no reboot during a run either), a paused host starts nothing, and the kind must be turned on for the host. `{"kind": "reboot"}` starts the reboot of the host via SSH, like the "Reboot" button in the web UI; the service does not ask back, the confirmation belongs to the client. The start appears in the audit log ("API: name", action "Run started").

### Reset the reboot notice

    curl -X POST -H "Authorization: Bearer sup_…" https://upgrader.example.org/api/v1/hosts/3/reboot-done

Response: `200` and `{"host": "web1", "reboot_required": false}`. This is the "Done" button of the web UI for a reboot someone did on the server itself. It also applies to paused hosts and appears in the audit log ("API: name").

### Check for updates

    curl -X POST -H "Authorization: Bearer sup_…" https://upgrader.example.org/api/v1/hosts/3/check

Response: `202` and `{"started": true, "host": "web1"}`. The check (Linux updates, Docker images, Mailcow, Linux version) runs in the background because over SSH it can take a few minutes. The result is then in `GET /api/v1/hosts/3` (`checked_at` changes). At most one check runs per host at a time.

### Trigger a backup

    curl -X POST -H "Authorization: Bearer sup_…" https://upgrader.example.org/api/v1/backups

Response on success: `201` and

    {"name": "upgrader-backup-20261206-150000.tar.gz.age", "encrypted": true,
     "uploaded": true, "target": "nas.example.org", "upload_error": null}

`encrypted` is `true` if a backup password is set. `uploaded` and `target` show whether and where the archive was uploaded (only encrypted archives go to the target). If only the upload fails, the backup stays local: then `uploaded` is `false` and `upload_error` names the reason, the status stays `201`. The request returns only when the backup is finished (a few seconds to minutes depending on the amount of data); so the client should set a generous timeout.

The same rules apply to an Operator in the web UI, administrators have more there (cleanup, no pause):

- **Pause:** At least 5 minutes must pass between two backups by operators (shared by all API accesses and all operators in the web UI; administrators in the web UI are not subject to the pause). Before that, the API answers `429` and `too_soon` with `Retry-After`. A failed backup does not count.
- **No cleanup:** The API deletes no old archives, neither local nor at the target. That is left to the automatic backup and the button in the web UI, so that a barrage of calls does not push out older backups. The archives do count at the next cleanup, though.
- **Create only:** Restoring, downloading, uploading your own archives and deleting do not exist via the API, and operators in the web UI may not do them either.

The backup appears in the audit log ("API: name", note "via API"); if it fails, "Backup failed" appears there. If the module "Backup" is turned off, the API answers `409` and `module_disabled`.

### System information

    curl -H "Authorization: Bearer sup_…" https://upgrader.example.org/api/v1/info

The same information as the "About" page in the web UI, with fixed names. What could not be determined is `null`:

    {"program": {"version": "0.5.1", "license": "Apache-2.0", "rust": "rustc 1.91.0 (…)", "build": "release, x86_64-unknown-linux-gnu",
                 "htmx": "2.0.11", "started": "2026-12-06T15:00:12+01:00"},
     "runtime": {"in_container": true, "os": "Debian GNU/Linux 13 (trixie)", "kernel": "6.12.0",
                 "server_os": {"host": "web1", "name": "Debian GNU/Linux 12 (bookworm)", "checked_at": "2026-12-06 14:00:00"},
                 "sqlite": "3.46.1", "ssh": "OpenSSH_10.0p2", "ssh_package": "1:10.0p1-7",
                 "curl": "curl 8.14.1", "curl_package": "8.14.1-2"},
     "libraries": {"total": 312, "direct": [{"name": "axum", "version": "0.8.4", "license": "MIT"}, …]},
     "load": {"cpu": {"percent": 12.5, "cores": 4, "load_average": {"1m": 0.52, "5m": 0.41, "15m": 0.3}},
              "memory": {"total_bytes": 16777216000, "used_bytes": 8388608000, "available_bytes": 8388608000, "percent": 50.0,
                         "swap_total_bytes": 2097152000, "swap_used_bytes": 524288000},
              "process_memory_bytes": 21012480,
              "disks": [{"mount": "/", "filesystem": "/dev/sda1", "total_bytes": 104857600000, "used_bytes": 52428800000,
                         "available_bytes": 46080000000, "percent": 53.2, "holds_database": true}]}}

`load` is the load of the machine server-upgrader runs on (sizes in bytes, shares in percent with one decimal): `cpu.percent` is the share of work in a measurement of 0.4 seconds, so the answer takes slightly longer. `memory.used_bytes` is total minus "available" (as with `free`). `disks` contains `/` and, if it is elsewhere, the disk with the database (`holds_database`). With Docker these are the values of the server, not the limits of the container. What could not be read is `null` (`disks` then empty). `program.started` is a point in time with a time zone here (unlike the local time without a zone elsewhere). `libraries.direct` are the libraries the program includes itself, with their license (SPDX entry of the library, read from its sources at build time, `null` if it could not be determined), `total` counts all included packages. The release notes appear only on the "About" page. `server_os` shows the last queried Linux of the host on which server-upgrader runs (field "server-upgrader runs here") and is `null` as long as the host is missing or has not been queried yet. The information shows which versions are running. Access to it is therefore reserved for the Operator and not "Read only".

## Metrics for Prometheus

`GET /metrics` returns the state as text in the Prometheus format (version 0.0.4, `Content-Type: text/plain; version=0.0.4`). Access is the same as for the API: bearer token, the role "Read only" is enough, the module `api` must be on (otherwise `404 api_disabled`). Wrong tokens count against the lockout as usual.

    curl -H "Authorization: Bearer sup_…" https://upgrader.example.org/metrics

The call **reads the stored state** and checks nothing on the hosts. New values arise when the service checks: updates every `update_check_minutes` (default 6 hours) and with the schedule, reachability at the pace of the reachability check. A scrape interval of 30 to 60 seconds is enough, shorter gains nothing.

Prometheus gets the token from a file so that it is not in the configuration:

    scrape_configs:
      - job_name: server-upgrader
        scrape_interval: 60s
        scheme: https
        authorization:
          type: Bearer
          credentials_file: /etc/prometheus/upgrader.token
        static_configs:
          - targets: ["upgrader.example.org"]

All names begin with `upgrader_`. Times are Unix seconds (UTC), durations seconds, sizes bytes. The host is in the label `host`. All series are `gauge`.

| Series | Labels | Meaning |
|---|---|---|
| `upgrader_build_info` | `version` | version of the program, value always 1 |
| `upgrader_start_time_seconds` | | start of the service |
| `upgrader_module_enabled` | `module` | 1 = module on, 0 = off |
| `upgrader_jobs_running` | | runs currently in progress on hosts |
| `upgrader_jobs_parallel_limit` | | upper limit of simultaneous runs, 0 = unlimited |
| `upgrader_host_info` | `host`, `group`, `tags` | one entry per host, value always 1 (for joining with group and tags) |
| `upgrader_host_enabled` | `host` | 1 = active, 0 = paused |
| `upgrader_host_busy` | `host` | 1 = a run is currently in progress on the host |
| `upgrader_host_online` | `host` | 1 = reachable, 0 = not reachable (module `monitoring`) |
| `upgrader_host_check_latency_seconds` | `host` | response time of the last successful reachability check (module `monitoring`) |
| `upgrader_host_checked_timestamp_seconds` | `host`, `check` | time of the last check; `check` is `reachability`, `load`, `apt`, `docker` or `mailcow` |
| `upgrader_host_load_average` | `host`, `window` | load of the host over `1m`, `5m` and `15m` (module `monitoring`; missing for paused and unreachable hosts because the values would be old) |
| `upgrader_host_cpu_cores` | `host` | number of processor cores |
| `upgrader_host_memory_total_bytes`, `upgrader_host_memory_available_bytes` | `host` | memory total and available (`MemAvailable`) |
| `upgrader_host_swap_total_bytes`, `upgrader_host_swap_free_bytes` | `host` | swap total and free |
| `upgrader_host_filesystem_size_bytes`, `upgrader_host_filesystem_used_bytes`, `upgrader_host_filesystem_avail_bytes` | `host`, `mountpoint` | local file systems: size, used, available to users |
| `upgrader_host_reboot_required` | `host` | 1 = reboot required |
| `upgrader_apt_updates_pending` | `host` | pending Linux updates |
| `upgrader_apt_security_updates_pending` | `host` | of which security updates |
| `upgrader_docker_images_outdated` | `host` | Docker images with a newer version (module `docker`) |
| `upgrader_docker_images_skipped` | `host` | images that could not be compared (module `docker`) |
| `upgrader_mailcow_update_available` | `host` | 1 = Mailcow has an update, 0 = up to date (module `mailcow`, Mailcow set up) |
| `upgrader_mailcow_images_outdated` | `host` | images of the Mailcow containers with a newer version |
| `upgrader_mailcow_check_failed` | `host` | 1 = the last Mailcow check failed |
| `upgrader_last_run_timestamp_seconds` | `host`, `kind` | start of the most recent run per kind (`apt`, `compose`, `mailcow`, `reboot`) |
| `upgrader_last_run_success` | `host`, `kind` | 1 = the most recent finished run succeeded, 0 = failed or host not reachable |
| `upgrader_last_run_duration_seconds` | `host`, `kind` | duration of the most recent finished run |
| `upgrader_runs_last_7_days` | `host`, `kind`, `status` | runs of the last 7 days (`running`, `success`, `failed`, `unreachable`) |
| `upgrader_backups` | | backup archives on this server (module `backup`) |
| `upgrader_backup_last_timestamp_seconds` | | time of the newest archive |
| `upgrader_backup_last_size_bytes` | | size of the newest archive |
| `upgrader_backup_running` | | 1 = a backup is running right now |

What is not known is missing instead of appearing as 0: a host that has never been checked has no series `upgrader_apt_updates_pending` (0 would mean "all up to date"). The same holds for series of a module that is off and for Mailcow on hosts without Mailcow. `upgrader_runs_last_7_days` is a `gauge`, not a `counter`: it counts the runs still in the database, and older runs are cleaned up by the retention.

Examples of queries and alerts:

    # host not reachable
    upgrader_host_online == 0
    # security updates pending, with group and tags
    (upgrader_apt_security_updates_pending > 0) * on(host) group_left(group, tags) upgrader_host_info
    # the most recent run failed
    upgrader_last_run_success == 0
    # the check for updates is more than a day old
    time() - upgrader_host_checked_timestamp_seconds{check="apt"} > 86400
    # the last backup is more than two days old
    time() - upgrader_backup_last_timestamp_seconds > 2 * 86400
    # reboot required
    upgrader_host_reboot_required == 1

A ready-made Grafana dashboard is not included. The series are named so that standard panels (stat, table, time series) work with them without detours.

## Errors

Errors are JSON with a stable identifier and a text for humans: `{"error": "busy", "message": "A run is already in progress on this host."}`. Scripts evaluate `error`, `message` can change. The text `message` comes in the language from the `Accept-Language` header of the request (for example `curl -H "Accept-Language: en" …`; German, English, French, Spanish and the languages from your own [language files](configuration.md#languages-and-language-files)), German if nothing matches. The identifiers and all other fields stay the same in every language.

| Status | `error` | When |
|---|---|---|
| 400 | `bad_request` | invalid number, invalid filter, missing or wrong JSON body or unknown kind |
| 401 | `unauthorized` | token missing, wrong, revoked or expired (header `WWW-Authenticate: Bearer`) |
| 403 | `forbidden` | the access is "Read only", the request needs "Operator" |
| 404 | `not_found` | host, run or endpoint does not exist |
| 404 | `api_disabled` | the module `api` is turned off |
| 405 | `method_not_allowed` | wrong method for the endpoint |
| 409 | `busy` | a run or a check is already in progress on the host, or (`POST /backups`) a backup is already running |
| 409 | `paused` | the host is paused |
| 409 | `not_enabled` | this kind of update (or check) is not turned on for the host |
| 409 | `module_disabled` | the module "Backup" is turned off (`POST /backups`) |
| 429 | `too_many_requests` | too many invalid tokens from this address (header `Retry-After`), or the address is on the sign-in block (text "This address is blocked …", no `Retry-After`) |
| 429 | `too_soon` | the last backup by an Operator (API or web UI) was less than 5 minutes ago (header `Retry-After`) |
| 500 | `internal` | internal error, details in the service log |
| 500 | `backup_failed` | the backup failed, the text names the reason (`POST /backups`) |

## Security

- **HTTPS only:** The token is a password. Run the API like the web UI behind a reverse proxy with HTTPS (see [Installation](installation.md)); in plain text everyone on the network sees the token.
- **Stored only as a hash:** Even a database dump or a backup reveals no tokens. The token never appears in the audit log, in the service log or in the interface (except once right after creating it).
- **Lockout:** 20 requests with an invalid token from the same address lock it out for 10 minutes (`429`, even with a valid token). If the same address is locked out like this repeatedly (default: three times within 24 hours; lockouts at sign-in count too), it is put on the administrators' sign-in block for 30 days (default, adjustable under "Settings → Sign-in block") and gets only `429` until then. If the header is missing entirely, it does not count. The counters are separate from those of the sign-in in the web UI. With `trust_proxy: true` the address from `X-Forwarded-For`, which the proxy appends, counts; without it the proxy's address counts and all scripts behind a proxy share one lockout.
- **No administration:** See above. A stolen Operator token can trigger updates, reboot hosts, create backups (at most one every 5 minutes, without deleting anything) and read states and versions, nothing else. It cannot restore, change hosts or create users. Because an Operator token can thereby reboot hosts, give it only to programs that may do that. Whoever has lost a token revokes the access.
- **Only as many rights as necessary:** Accesses for evaluation (monitoring, dashboards) need only "Read only". A separate access per program makes visible in the audit log who started what, and can be revoked individually.
- **Expiry:** If a token expires, the API answers `401`; the list marks the access as "expired". A new access replaces it.

## Example: start an update and wait

    TOKEN=sup_…; BASE=https://upgrader.example.org/api/v1; HOST=3
    curl -fsS -X POST -H "Authorization: Bearer $TOKEN" -d '{"kind":"apt"}' $BASE/hosts/$HOST/runs
    while [ "$(curl -fsS -H "Authorization: Bearer $TOKEN" $BASE/hosts/$HOST | jq .busy)" = "true" ]; do sleep 10; done
    curl -fsS -H "Authorization: Bearer $TOKEN" "$BASE/runs?host=$HOST&limit=1" | jq '.runs[0] | {id, status}'
