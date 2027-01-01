# REST-API

Mit der REST-API fragen Skripte und andere Programme den Stand der Hosts und der Läufe ab, starten ein Linux-, Docker-Compose- oder Mailcow-Update und lassen einen Host auf Updates prüfen. Sie liegt unter `/api/v1`, spricht JSON und gehört zum Modul `api` (Standard: an, siehe [Konfiguration](konfiguration.md#module)). Dazu kommt `GET /metrics` mit Messwerten für Prometheus ([unten](#messwerte-für-prometheus)).

Die Rollen der Zugänge entsprechen denen im Web-UI: „Nur lesen“ kann, was ein **Betrachter** kann, „Operator“ kann, was ein **Operator** kann (Läufe starten, auf Updates prüfen, neu starten, Neustart-Hinweise als erledigt markieren, eine Datensicherung anlegen, die Info des Systems lesen). Was die API bewusst **nicht** kann, ist Administratoren im Web-UI vorbehalten: Hosts anlegen oder ändern, Einstellungen und Benutzer anfassen und Datensicherungen wiederherstellen, herunterladen oder löschen. Dafür gibt es keinen Zugang mit mehr Rechten.

## Zugang anlegen

Administratoren legen Zugänge unter „Verwaltung → API-Zugänge“ an:

- **Name:** 1 bis 40 Zeichen (Buchstaben, Ziffern, Leerzeichen, Punkt, Minus, Unterstrich), ohne Beachtung der Schreibweise eindeutig. Der Name steht später im Audit-Log und bei den Läufen („API · Name“).
- **Rolle:** „Nur lesen“ (die Endpunkte zum Lesen) oder „Operator“ (zusätzlich Läufe starten, auf Updates prüfen, neu starten, Neustart-Hinweise zurücksetzen, eine Datensicherung auslösen und die Info des Systems lesen). Im Web-UI entsprechen ihnen „Betrachter“ und „Operator“.
- **Gültigkeit:** 30 Tage, 90 Tage, 1 Jahr oder unbegrenzt.

Das Token (`sup_` und 64 Hex-Zeichen) steht **nur einmal** nach dem Anlegen auf der Seite. In der Datenbank liegt nur sein SHA-256-Hash, genau wie bei den Sitzungen. Geht es verloren, wird der Zugang widerrufen und ein neuer angelegt. „Widerrufen“ löscht den Zugang sofort. Die Liste zeigt Rolle, Anlage (wann, von wem), Ablauf und die letzte Nutzung.

## Anfragen

Jede Anfrage trägt das Token im Header `Authorization`:

    curl -H "Authorization: Bearer sup_…" https://upgrader.example.org/api/v1/hosts

Antworten sind JSON (nur `/metrics` liefert Text) und werden nicht zwischengespeichert (`Cache-Control: no-store`). Zeiten stehen in der **Ortszeit des Servers** als `JJJJ-MM-TT HH:MM:SS`, ohne Zeitzone, so wie im Web-UI.

## Endpunkte

| Methode und Pfad | Rolle | Was es tut |
|---|---|---|
| `GET /api/v1/hosts` | lesen | alle Hosts mit Stand der Updates |
| `GET /api/v1/hosts/{id}` | lesen | ein Host, zusätzlich mit den ausstehenden Linux-Paketen (`packages`) |
| `GET /api/v1/runs` | lesen | Läufe, neueste zuerst, mit Filtern |
| `GET /api/v1/runs/{id}` | lesen | ein Lauf mit seinem Log |
| `POST /api/v1/hosts/{id}/runs` | Operator | startet einen Lauf: Body `{"kind": "apt"}`, `"compose"`, `"mailcow"` oder `"reboot"` (Neustart) |
| `POST /api/v1/hosts/{id}/check` | Operator | prüft den Host im Hintergrund auf Updates (wie der Knopf „Prüfen“) |
| `POST /api/v1/hosts/{id}/reboot-done` | Operator | setzt den Hinweis „Neustart erforderlich“ zurück (wie „Erledigt“ im Web-UI) |
| `POST /api/v1/backups` | Operator | legt jetzt eine Datensicherung an (wie „Jetzt sichern“) und lädt sie hoch, wenn der Upload an ist |
| `GET /api/v1/info` | Operator | Versionen von Programm, System und Bibliotheken sowie die Auslastung des Servers (wie die Seite „Info“) |
| `GET /metrics` | lesen | Messwerte im Format von Prometheus (Text statt JSON, siehe [unten](#messwerte-für-prometheus)) |

### Hosts

`GET /api/v1/hosts` liefert `{"hosts": [ … ]}`. Ein Host:

    {
      "id": 3, "name": "web1", "address": "10.0.0.5",
      "enabled": true,                      // false = pausiert
      "tags": ["prod", "web"],
      "online": true, "online_since": "2026-12-01 08:12:44",   // online: null = noch nicht geprüft
      "reboot_required": false,
      "busy": false,                        // auf dem Host läuft gerade ein Lauf
      "running": null,                      // dann "apt", "compose", "mailcow" oder "reboot"
      "linux":   { "enabled": true, "schedule": "…", "pending": 4, "security": 1, "checked_at": "…" },
      "compose": { "enabled": true, "available": true, "schedule": null, "images_outdated": 2, "checked_at": "…" },
      "mailcow": { "configured": false, "enabled": true, "schedule": null, "update_available": null, "images_outdated": 0 },
      "maintenance_window": null,
      "last_run": { "kind": "apt", "status": "success", "started_at": "2026-12-04 03:00:02" },
      "load": {                             // null = noch nicht gelesen oder Modul monitoring aus
        "checked_at": "2026-12-04 08:15:00",
        "cpu": { "cores": 4, "load_average": { "1m": 0.5, "5m": 0.4, "15m": 0.3 } },
        "memory": { "total_bytes": 4096000000, "used_bytes": 1024000000, "available_bytes": 3072000000, "percent": 25.0, "swap_total_bytes": 0, "swap_used_bytes": 0 },
        "disks": [ { "mount": "/", "filesystem": "/dev/sda1", "total_bytes": 10240000000, "used_bytes": 4096000000, "available_bytes": 6144000000, "percent": 40.0 } ]
      }
    }

`pending`, `security`, `compose.images_outdated` und `update_available` sind `null`, solange noch nicht geprüft wurde. `update_available` ist `true`, wenn `update.sh --check` ein Update meldet oder `mailcow.images_outdated` größer als 0 ist; diese Images der Mailcow-Container zählen nicht bei `compose.images_outdated`. `compose.available` sagt, ob Docker auf dem Host gefunden wurde und das Modul an ist. In der Einzelansicht kommt `packages` dazu, eine Liste mit `name`, `new_version`, `old_version` und `security`.

`load` ist die Auslastung bei der letzten Erreichbarkeitsprüfung (nur mit dem Modul `monitoring`), `checked_at` der Zeitpunkt der Messung in Ortszeit des Servers. Größen sind in Bytes, `percent` ist der belegte Anteil. Der Prozessor erscheint nur als Last und Zahl der Kerne, es gibt keinen Prozentwert (anders als unter `GET /api/v1/info`). Bei einem pausierten oder nicht erreichbaren Host steht hier der letzte gelesene Stand, prüfe dann `online` und `checked_at`. Es gibt nur den letzten Stand, keinen Verlauf: Für Verläufe liest Prometheus `/metrics`.

### Läufe

`GET /api/v1/runs` nimmt diese Parameter (alle optional):

| Parameter | Werte |
|---|---|
| `host` | Nummer eines Hosts |
| `status` | `success`, `failed`, `running`, `unreachable` |
| `kind` | `apt`, `compose`, `mailcow`, `reboot` |
| `limit` | 1 bis 100, Standard 20 |
| `offset` | ab 0, zum Blättern |

Die Antwort ist `{"runs": [ … ], "total": 57, "limit": 20, "offset": 0}`. Ein Lauf hat `id`, `host` (Name), `kind`, `status`, `started_at`, `finished_at` (`null`, solange er läuft) und `started_by`: `schedule`, `user:<Name>`, `api:<Name>`, `cli` oder `null` bei Läufen aus älteren Versionen. Die Einzelansicht (`/runs/{id}`) enthält zusätzlich `log`, bei laufenden Läufen kann er unvollständig sein.

### Lauf starten

    curl -X POST -H "Authorization: Bearer sup_…" \
         -d '{"kind": "apt"}' https://upgrader.example.org/api/v1/hosts/3/runs

Antwort bei Erfolg: `202` und `{"started": true, "host": "web1", "kind": "apt"}`. Der Lauf beginnt im Hintergrund. Eine Lauf-Nummer gibt es noch nicht: Solange er läuft, steht `busy` bei `GET /api/v1/hosts/3` auf `true`; danach steht er mit `started_by: "api:<Name>"` in `GET /api/v1/runs?host=3&limit=1`.

Es gelten dieselben Regeln wie im Web-UI: Auf einem Host läuft immer nur ein Lauf (während eines Laufs gibt es auch keinen Neustart), ein pausierter Host startet nichts, und die Art muss für den Host eingeschaltet sein. `{"kind": "reboot"}` startet den Neustart des Hosts per SSH, wie der Knopf „Neustart“ im Web-UI; der Dienst fragt nicht nach, die Rückfrage gehört zum Client. Der Start steht im Audit-Log („API: Name“, Aktion „Lauf gestartet“).

### Neustart-Hinweis zurücksetzen

    curl -X POST -H "Authorization: Bearer sup_…" https://upgrader.example.org/api/v1/hosts/3/reboot-done

Antwort: `200` und `{"host": "web1", "reboot_required": false}`. Das ist der Knopf „Erledigt“ aus dem Web-UI für einen Neustart, den jemand am Server selbst gemacht hat. Er gilt auch für pausierte Hosts und steht im Audit-Log („API: Name“).

### Auf Updates prüfen

    curl -X POST -H "Authorization: Bearer sup_…" https://upgrader.example.org/api/v1/hosts/3/check

Antwort: `202` und `{"started": true, "host": "web1"}`. Die Prüfung (Linux-Updates, Docker-Images, Mailcow, Linux-Version) läuft im Hintergrund, weil sie per SSH einige Minuten dauern kann. Das Ergebnis steht danach in `GET /api/v1/hosts/3` (`checked_at` ändert sich). Je Host läuft höchstens eine Prüfung gleichzeitig.

### Datensicherung auslösen

    curl -X POST -H "Authorization: Bearer sup_…" https://upgrader.example.org/api/v1/backups

Antwort bei Erfolg: `201` und

    {"name": "upgrader-backup-20261206-150000.tar.gz.age", "encrypted": true,
     "uploaded": true, "target": "nas.example.org", "upload_error": null}

`encrypted` ist `true`, wenn ein Backup-Passwort gesetzt ist. `uploaded` und `target` zeigen, ob und wohin das Archiv hochgeladen wurde (nur verschlüsselte Archive gehen an das Ziel). Scheitert nur der Upload, bleibt die Sicherung lokal erhalten: dann ist `uploaded` `false` und `upload_error` nennt den Grund, der Status bleibt `201`. Die Anfrage kehrt erst zurück, wenn die Sicherung fertig ist (je nach Datenmenge einige Sekunden bis Minuten); der Client sollte also ein großzügiges Zeitlimit setzen.

Dieselben Regeln gelten für einen Operator im Web-UI, die Administratoren haben dort mehr (Aufräumen, keine Pause):

- **Pause:** Zwischen zwei Sicherungen von Operatoren müssen mindestens 5 Minuten liegen (für alle API-Zugänge und alle Operatoren im Web-UI gemeinsam; Administratoren im Web-UI unterliegen der Pause nicht). Davor antwortet die API mit `429` und `too_soon` samt `Retry-After`. Eine fehlgeschlagene Sicherung zählt nicht.
- **Kein Aufräumen:** Die API löscht keine alten Archive, weder lokal noch am Ziel. Das bleibt der automatischen Sicherung und dem Knopf im Web-UI überlassen, damit ein Dauerfeuer von Aufrufen keine älteren Sicherungen verdrängt. Die Archive zählen aber bei der nächsten Bereinigung mit.
- **Nur Anlegen:** Wiederherstellen, Herunterladen, Hochladen eigener Archive und Löschen gibt es über die API nicht, und auch Operatoren im Web-UI dürfen sie nicht.

Die Sicherung steht im Audit-Log („API: Name“, Hinweis „per API“); scheitert sie, steht dort „Sicherung fehlgeschlagen“. Ist das Modul „Datensicherung“ ausgeschaltet, antwortet die API mit `409` und `module_disabled`.

### Info des Systems

    curl -H "Authorization: Bearer sup_…" https://upgrader.example.org/api/v1/info

Dieselben Angaben wie die Seite „Info“ im Web-UI, mit festen Namen. Was sich nicht ermitteln ließ, ist `null`:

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

`load` ist die Auslastung des Rechners, auf dem server-upgrader läuft (Größen in Bytes, Anteile in Prozent mit einer Nachkommastelle): `cpu.percent` ist der Anteil der Arbeit in einer Messung von 0,4 Sekunden, die Antwort kommt deshalb etwas später. `memory.used_bytes` ist gesamt minus „verfügbar“ (wie bei `free`). `disks` enthält `/` und, wenn sie woanders liegt, die Platte mit der Datenbank (`holds_database`). Im Docker-Betrieb sind es die Werte des Servers, nicht die Grenzen des Containers. Was sich nicht lesen ließ, ist `null` (`disks` dann leer). `program.started` ist hier ein Zeitpunkt mit Zeitzone (anders als die Ortszeit ohne Zone sonst). `libraries.direct` sind die Bibliotheken, die das Programm selbst einbindet, mit ihrer Lizenz (SPDX-Angabe der Bibliothek, beim Bauen aus ihren Quellen gelesen, `null`, wenn sie sich nicht ermitteln ließ), `total` zählt alle eingebundenen Pakete. Die Release Notes stehen nur auf der Seite „Info“. `server_os` zeigt das zuletzt abgefragte Linux des Hosts, auf dem server-upgrader läuft (Feld „Hier läuft server-upgrader“), und ist `null`, solange der Host fehlt oder noch nicht abgefragt wurde. Die Angaben zeigen, welche Versionen laufen. Der Zugang dazu ist deshalb dem Operator vorbehalten und nicht „Nur lesen“.

## Messwerte für Prometheus

`GET /metrics` liefert den Stand als Text im Format von Prometheus (Version 0.0.4, `Content-Type: text/plain; version=0.0.4`). Der Zugang ist derselbe wie bei der API: Bearer-Token, die Rolle „Nur lesen“ genügt, das Modul `api` muss an sein (sonst `404 api_disabled`). Falsche Tokens zählen gegen die Sperre wie sonst auch.

    curl -H "Authorization: Bearer sup_…" https://upgrader.example.org/metrics

Der Aufruf **liest den gespeicherten Stand** und prüft nichts auf den Hosts. Neue Werte entstehen, wenn der Dienst prüft: Updates alle `update_check_minutes` (Standard 6 Stunden) und beim Zeitplan, Erreichbarkeit im Takt der Erreichbarkeitsprüfung. Ein Abfrageintervall von 30 bis 60 Sekunden genügt, kürzer bringt nichts.

Prometheus bekommt das Token aus einer Datei, damit es nicht in der Konfiguration steht:

    scrape_configs:
      - job_name: server-upgrader
        scrape_interval: 60s
        scheme: https
        authorization:
          type: Bearer
          credentials_file: /etc/prometheus/upgrader.token
        static_configs:
          - targets: ["upgrader.example.org"]

Alle Namen beginnen mit `upgrader_`. Zeiten sind Unix-Sekunden (UTC), Dauern Sekunden, Größen Bytes. Der Host steht im Label `host`. Alle Reihen sind `gauge`.

| Reihe | Labels | Bedeutung |
|---|---|---|
| `upgrader_build_info` | `version` | Version des Programms, Wert immer 1 |
| `upgrader_start_time_seconds` | | Start des Dienstes |
| `upgrader_module_enabled` | `module` | 1 = Modul an, 0 = aus |
| `upgrader_jobs_running` | | Läufe, die gerade auf Hosts laufen |
| `upgrader_jobs_parallel_limit` | | Obergrenze gleichzeitiger Läufe, 0 = unbegrenzt |
| `upgrader_host_info` | `host`, `group`, `tags` | ein Eintrag je Host, Wert immer 1 (zum Verknüpfen mit Gruppe und Schlagwörtern) |
| `upgrader_host_enabled` | `host` | 1 = aktiv, 0 = pausiert |
| `upgrader_host_busy` | `host` | 1 = auf dem Host läuft gerade ein Lauf |
| `upgrader_host_online` | `host` | 1 = erreichbar, 0 = nicht erreichbar (Modul `monitoring`) |
| `upgrader_host_check_latency_seconds` | `host` | Antwortzeit der letzten erfolgreichen Erreichbarkeitsprüfung (Modul `monitoring`) |
| `upgrader_host_checked_timestamp_seconds` | `host`, `check` | Zeitpunkt der letzten Prüfung; `check` ist `reachability`, `load`, `apt`, `docker` oder `mailcow` |
| `upgrader_host_load_average` | `host`, `window` | Last des Hosts über `1m`, `5m` und `15m` (Modul `monitoring`; fehlt bei pausierten und nicht erreichbaren Hosts, weil die Werte dann alt wären) |
| `upgrader_host_cpu_cores` | `host` | Zahl der Prozessorkerne |
| `upgrader_host_memory_total_bytes`, `upgrader_host_memory_available_bytes` | `host` | Arbeitsspeicher gesamt und verfügbar (`MemAvailable`) |
| `upgrader_host_swap_total_bytes`, `upgrader_host_swap_free_bytes` | `host` | Swap gesamt und frei |
| `upgrader_host_filesystem_size_bytes`, `upgrader_host_filesystem_used_bytes`, `upgrader_host_filesystem_avail_bytes` | `host`, `mountpoint` | lokale Dateisysteme: Größe, belegt, für Benutzer verfügbar |
| `upgrader_host_reboot_required` | `host` | 1 = Neustart nötig |
| `upgrader_apt_updates_pending` | `host` | ausstehende Linux-Updates |
| `upgrader_apt_security_updates_pending` | `host` | davon Sicherheitsupdates |
| `upgrader_docker_images_outdated` | `host` | Docker-Images mit neuerer Version (Modul `docker`) |
| `upgrader_docker_images_skipped` | `host` | Images, die sich nicht vergleichen ließen (Modul `docker`) |
| `upgrader_mailcow_update_available` | `host` | 1 = Mailcow hat ein Update, 0 = aktuell (Modul `mailcow`, Mailcow eingerichtet) |
| `upgrader_mailcow_images_outdated` | `host` | Images der Mailcow-Container mit neuerer Version |
| `upgrader_mailcow_check_failed` | `host` | 1 = die letzte Mailcow-Prüfung ist gescheitert |
| `upgrader_last_run_timestamp_seconds` | `host`, `kind` | Start des jüngsten Laufs je Art (`apt`, `compose`, `mailcow`, `reboot`) |
| `upgrader_last_run_success` | `host`, `kind` | 1 = der jüngste beendete Lauf war erfolgreich, 0 = fehlgeschlagen oder Host nicht erreichbar |
| `upgrader_last_run_duration_seconds` | `host`, `kind` | Dauer des jüngsten beendeten Laufs |
| `upgrader_runs_last_7_days` | `host`, `kind`, `status` | Läufe der letzten 7 Tage (`running`, `success`, `failed`, `unreachable`) |
| `upgrader_backups` | | Archive der Datensicherung auf diesem Server (Modul `backup`) |
| `upgrader_backup_last_timestamp_seconds` | | Zeitpunkt des neuesten Archivs |
| `upgrader_backup_last_size_bytes` | | Größe des neuesten Archivs |
| `upgrader_backup_running` | | 1 = gerade läuft eine Sicherung |

Was nicht bekannt ist, fehlt, statt als 0 zu erscheinen: ein Host, der noch nie geprüft wurde, hat keine Reihe `upgrader_apt_updates_pending` (0 würde „alles aktuell“ heißen). Das Gleiche gilt für Reihen eines ausgeschalteten Moduls und für Mailcow auf Hosts ohne Mailcow. `upgrader_runs_last_7_days` ist ein `gauge`, kein `counter`: Es zählt die Läufe, die noch in der Datenbank stehen, und ältere Läufe räumt die Aufbewahrung ab.

Beispiele für Abfragen und Warnungen:

    # Host nicht erreichbar
    upgrader_host_online == 0
    # Sicherheitsupdates offen, mit Gruppe und Schlagwörtern
    (upgrader_apt_security_updates_pending > 0) * on(host) group_left(group, tags) upgrader_host_info
    # der jüngste Lauf ist fehlgeschlagen
    upgrader_last_run_success == 0
    # die Prüfung auf Updates ist über einen Tag alt
    time() - upgrader_host_checked_timestamp_seconds{check="apt"} > 86400
    # die letzte Datensicherung ist über zwei Tage alt
    time() - upgrader_backup_last_timestamp_seconds > 2 * 86400
    # Neustart nötig
    upgrader_host_reboot_required == 1

Ein fertiges Grafana-Dashboard liegt nicht bei. Die Reihen sind so benannt, dass Standardpanels (Stat, Tabelle, Zeitreihe) ohne Umwege damit arbeiten.

## Fehler

Fehler sind JSON mit einer stabilen Kennung und einem Text für Menschen: `{"error": "busy", "message": "Auf diesem Host läuft bereits ein Lauf."}`. Skripte werten `error` aus, `message` kann sich ändern. Der Text `message` kommt in der Sprache aus dem Kopf `Accept-Language` der Anfrage (zum Beispiel `curl -H "Accept-Language: en" …`; Deutsch, English, Français, Español und die Sprachen aus eigenen [Sprachdateien](konfiguration.md#sprachen-und-sprachdateien)), ohne passenden Eintrag auf Deutsch. Die Kennungen und alle anderen Felder bleiben in jeder Sprache gleich.

| Status | `error` | Wann |
|---|---|---|
| 400 | `bad_request` | ungültige Nummer, ungültiger Filter, fehlender oder falscher JSON-Body oder unbekannte Art |
| 401 | `unauthorized` | Token fehlt, ist falsch, widerrufen oder abgelaufen (Header `WWW-Authenticate: Bearer`) |
| 403 | `forbidden` | der Zugang ist „Nur lesen“, die Anfrage braucht „Operator“ |
| 404 | `not_found` | Host, Lauf oder Endpunkt gibt es nicht |
| 404 | `api_disabled` | das Modul `api` ist ausgeschaltet |
| 405 | `method_not_allowed` | falsche Methode für den Endpunkt |
| 409 | `busy` | auf dem Host läuft schon ein Lauf oder eine Prüfung, oder (`POST /backups`) es läuft schon eine Sicherung |
| 409 | `paused` | der Host ist pausiert |
| 409 | `not_enabled` | diese Art von Update (oder Prüfung) ist für den Host nicht eingeschaltet |
| 409 | `module_disabled` | das Modul „Datensicherung“ ist ausgeschaltet (`POST /backups`) |
| 429 | `too_many_requests` | zu viele ungültige Tokens von dieser Adresse (Header `Retry-After`), oder die Adresse steht auf der Anmelde-Sperre (Text „Diese Adresse ist gesperrt …“, ohne `Retry-After`) |
| 429 | `too_soon` | die letzte Sicherung eines Operators (API oder Web-UI) ist weniger als 5 Minuten her (Header `Retry-After`) |
| 500 | `internal` | interner Fehler, Näheres im Log des Dienstes |
| 500 | `backup_failed` | die Sicherung ist gescheitert, der Text nennt den Grund (`POST /backups`) |

## Sicherheit

- **Nur über HTTPS:** Das Token ist ein Passwort. Betreibe die API wie das Web-UI hinter einem Reverse-Proxy mit HTTPS (siehe [Installation](installation.md)); im Klartext sieht jeder im Netz das Token.
- **Nur als Hash gespeichert:** Auch ein Datenbankabzug oder eine Datensicherung verrät keine Tokens. Das Token steht nie im Audit-Log, im Log des Dienstes oder in der Oberfläche (außer einmal direkt nach dem Anlegen).
- **Sperre:** 20 Anfragen mit ungültigem Token von derselben Adresse sperren sie 10 Minuten lang (`429`, auch mit gültigem Token). Wird dieselbe Adresse mehrfach so gesperrt (Standard: dreimal innerhalb von 24 Stunden; die Sperren bei der Anmeldung zählen mit), kommt sie für 30 Tage (Standard, einstellbar unter „Einstellungen → Anmelde-Sperre“) auf die Anmelde-Sperre der Administratoren und bekommt bis dahin nur noch `429`. Fehlt der Header ganz, zählt das nicht. Die Zähler sind von denen der Anmeldung im Web-UI getrennt. Mit `trust_proxy: true` zählt die Adresse aus `X-Forwarded-For`, die der Proxy anhängt; ohne das zählt die Adresse des Proxys und alle Skripte hinter einem Proxy teilen sich eine Sperre.
- **Keine Verwaltung:** Siehe oben. Ein gestohlenes Operator-Token kann Updates anstoßen, Hosts neu starten, Sicherungen anlegen (höchstens eine je 5 Minuten, ohne etwas zu löschen) und Stände und Versionen lesen, sonst nichts. Wiederherstellen, Hosts ändern oder Benutzer anlegen kann es nicht. Weil ein Operator-Token damit Hosts neu starten kann, gibt man es nur Programmen, die das dürfen. Wer ein Token verloren hat, widerruft den Zugang.
- **Nur so viel Rechte wie nötig:** Zugänge zum Auswerten (Monitoring, Dashboards) brauchen nur „Nur lesen“. Ein eigener Zugang je Programm macht im Audit-Log sichtbar, wer was gestartet hat, und lässt sich einzeln widerrufen.
- **Ablauf:** Läuft ein Token ab, antwortet die API mit `401`; die Liste markiert den Zugang als „abgelaufen“. Ein neuer Zugang ersetzt ihn.

## Beispiel: Update starten und warten

    TOKEN=sup_…; BASE=https://upgrader.example.org/api/v1; HOST=3
    curl -fsS -X POST -H "Authorization: Bearer $TOKEN" -d '{"kind":"apt"}' $BASE/hosts/$HOST/runs
    while [ "$(curl -fsS -H "Authorization: Bearer $TOKEN" $BASE/hosts/$HOST | jq .busy)" = "true" ]; do sleep 10; done
    curl -fsS -H "Authorization: Bearer $TOKEN" "$BASE/runs?host=$HOST&limit=1" | jq '.runs[0] | {id, status}'
