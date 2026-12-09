# Installation and operation

*English translation of [installation.md](../installation.md). If the two differ, the German version is authoritative.*

## Requirements

The service is frugal: it needs no database server of its own and no background programs except `ssh` (and `curl` for notifications). It runs on a small VPS or a Raspberry Pi.

| | Guideline |
|---|---|
| **System** | Linux, x86_64 or ARM64 (Debian 12+, Ubuntu 22.04+ or the Docker image). Managed hosts: Debian or Ubuntu |
| **Processor** | 1 core is enough. A run on a host hardly loads the server, it mostly waits for SSH |
| **Memory** | 256 MB are enough for operation without an archive password, **1 GB if archives are encrypted** (see below) |
| **Disk** | Program 20 MB (Docker image 125 MB), plus database and archives (see below) |
| **Network** | Outgoing: SSH to the hosts (port 22 or the configured one), HTTPS for ntfy, webhook and Docker Hub (update check). Incoming: only the port of the web UI, preferably behind a reverse proxy with HTTPS ([Caddy](#https-with-caddy)) |

**Measured** (CI runner with AMD EPYC 7763, 2 cores, release binary, empty database without hosts, version 0.4.1):

| Measurement | Result |
|---|---|
| Binary | 19 MB (14 MB without symbols) |
| Docker image (Debian trixie slim with `ssh` and `curl`) | 122 MB |
| Memory when idle | 14 MB |
| Memory after 5 sign-ins and 60 page views | 35 MB (sign-in briefly computes with about 19 MiB for the password hash) |
| Peak when creating an archive without a password | 36 MB (hardly more than usual) |
| **Peak when creating an archive with a password** | **539 MB**, for about 2 seconds |
| Database without hosts, archive of it | 124 kB, 5 kB |

**Why encryption needs so much:** age derives the key from the password with scrypt and chooses the effort so that it takes about a second on the machine. On the test machine that was work factor 19, i.e. 512 MiB. On a slower server age chooses a smaller factor (less memory), on a very fast one a larger one (up to about 1 GiB). Opening an archive, also when restoring, needs the same amount. The memory is released afterwards. If the machine has too little room, Linux ends the service; then leave out the archive password (archives then stay unencrypted, see [Backup](#backup)) or set up swap.

For planning (guidelines, not measured):

- **Per running SSH connection**, about 10 MB are added. Automatic runs on different hosts can run at the same time. The upper limit is under "Settings → Simultaneous runs" (0 = unlimited, 1 = one after the other). On a small server with many hosts a low value helps.
- **Database:** It grows with the runs (including logs) and the audit log. Runs are removed after 90 days, the newest 10 per host stay (both adjustable). With a few dozen hosts that is megabytes, not gigabytes.
- **Archives:** Up to 17 stay local (7 newest, plus one each from the last 4 weeks and 6 months). Plan about 17 times the database size, plus the archives at the backup target.

## Download

The ready-made program for Linux (x86_64 and arm64) is available under [Releases](https://github.com/HWernitz/Upgrader/releases/latest) as an archive `server-upgrader-vX.Y.Z-linux-<architecture>.tar.gz`. It contains the program, `config.example.yaml`, the examples under `deploy/` (systemd service, Caddyfile) and the license texts. The checksum is next to it as `.sha256` (`sha256sum -c <archive>.sha256`). Unpack the archive and run the following commands in its folder. It runs on Debian 12+ and Ubuntu 22.04+. `ssh` must be installed on the server, and `curl` for notifications.

## Installation with systemd

    sudo install -m 755 server-upgrader /usr/local/bin/server-upgrader
    sudo useradd --system --create-home --home-dir /var/lib/server-upgrader --shell /usr/sbin/nologin upgrader
    sudo mkdir -p /etc/server-upgrader
    sudo cp deploy/config.production.yaml /etc/server-upgrader/config.yaml
    sudo chown root:upgrader /etc/server-upgrader/config.yaml
    sudo chmod 640 /etc/server-upgrader/config.yaml

Create the first user and start the service:

    sudo -u upgrader server-upgrader --config /etc/server-upgrader/config.yaml user add --name admin
    sudo cp deploy/server-upgrader.service /etc/systemd/system/
    sudo systemctl daemon-reload
    sudo systemctl enable --now server-upgrader
    journalctl -u server-upgrader -f

### The service's SSH key

The service connects without a password. The server generates the key itself:

- In the web UI under "Administration → SSH key" (administrators only) click "Generate key", or run `server-upgrader ssh-key` on the server.
- The page shows the public key and a ready-made command that you run once on each host (it adds the key to `~/.ssh/authorized_keys`).
- In the host configuration leave the field "Key file" empty, then the server uses this key. A separate path per host still works.
- The key is in the folder `ssh` next to the database (changeable with `ssh_dir`), ed25519 without a passphrase. An existing key is never overwritten.
- New hosts are trusted automatically on first contact (`StrictHostKeyChecking=accept-new`), after that SSH checks the key.

The key allows access to your servers. Protect it accordingly and run the service only on a machine you trust. Where possible, give the key only the necessary rights on the hosts (a separate user with sudo for apt and Docker): guide with ready-made sudo rules in [Restricted rights](restricted-rights.md).

### HTTPS with Caddy

The web UI may be reachable only over HTTPS. `deploy/Caddyfile` contains an example for Caddy (adjust the domain, file to `/etc/caddy/Caddyfile`). The configuration must have `secure_cookies: true` and, behind the proxy, `trust_proxy: true`. Without a proxy `trust_proxy` must not be active, otherwise clients could forge their address.

## Operation in Docker (Debian trixie)

The `docker-compose.yml` in this repository pulls the ready-made image from GitHub by default (`ghcr.io/hwernitz/server-upgrader:latest`, see below). On the server you then need only this file, with the supplied Caddy also `docker/Caddyfile`. The image runs on Debian trixie and contains `ssh`, `curl` and the time zone data.

> Docker operation has been checked on a test system behind HTTPS (sign-in, 2FA, hosts, runs, backup).

### Ready-made image from GitHub

With every version (tag `vX.Y.Z`) the image is built for `linux/amd64` and `linux/arm64` and stored in the GitHub Container Registry: `ghcr.io/hwernitz/server-upgrader` with the tags `X.Y.Z`, `X.Y` and `latest`. The supplied `docker-compose.yml` already uses it (`image: ghcr.io/hwernitz/server-upgrader:latest`), so nothing is built on the server. Instead of `:latest` you can enter a fixed version like `:0.4.5`, then nothing changes unplanned. Update: `docker compose pull && docker compose up -d`. The data in the volume is kept.


### Start and set up

1. Start (pulls the ready-made image):

        docker compose up -d

   On the first start the container puts the configuration into the volume (`/data/config.yaml`).


2. Create the first administrator. Either the command asks for the password:

        docker compose run --rm upgrader user add --name admin

   or you enter user name and password in the `docker-compose.yml` (section `environment`), then the first start creates the administrator itself:

        UPGRADER_ADMIN_USER: admin
        UPGRADER_ADMIN_PASSWORD: "a-long-password"

   This applies only as long as there is no user yet, on every later start the variables are ignored (a password you change in the web UI is never overwritten). The password needs at least 10 characters. After the first start you can remove the two lines again, otherwise they stay in plain text in the Compose file. Safer: `UPGRADER_ADMIN_PASSWORD_FILE` with the path of a file in the container (for example a Docker secret `/run/secrets/upgrader_admin`) that contains only the password. If something does not work, the reason is in the log (`docker compose logs upgrader`).

3. Web UI: The container listens only on `127.0.0.1:8080` of the server. For HTTPS from outside:
   - with the supplied Caddy: enter the domain in `docker/Caddyfile`, then `docker compose --profile caddy up -d`, or
   - point your existing reverse proxy at `127.0.0.1:8080` (the header `X-Forwarded-For` must be set, the default configuration has `trust_proxy: true`).

   For quick trying out via `http://localhost:8080`, set `secure_cookies: false` in `/data/config.yaml`.

4. In the web UI under "SSH key", generate the key and add it on the hosts.

Good to know:

- **The server itself as a host:** From inside the container there is no "local" host that updates the Docker server. Add the Docker server like any other host via SSH (address e.g. the IP of the server) and add the key there.
- **Linux version of the server on the About page:** From inside the container the program sees only its own Debian. So it asks for the server's Linux (e.g. Ubuntu 24.04) via SSH as with any host (`cat /etc/os-release`, read only), namely through the host whose field "server-upgrader runs here" is filled in. Nothing needs to be entered in the `docker-compose.yml` for that. The value appears after the next check of this host (button "Check" on the dashboard) under "Administration → About".
- **Current packages in the image:** curl and ssh in the image are the Debian packages from the time of building. The image rebuilds the package layer with every release. A running container stays at the state of its image until you switch it to a new image with `docker compose up -d`. Under "Administration → About", the Debian package version appears for curl and ssh.
- **Your own language files:** Additional languages (`*.po`) are in the volume under `/data/lang` (with systemd in the folder `lang` next to the database), see [Configuration](configuration.md#languages-and-language-files). The folder is not part of the backup archive (which contains the database, `ssh/` and `config.yaml`); whoever maintains their own language files backs it up themselves.
- **Time zone:** Schedules run in `TZ` (default `Europe/Berlin`, changeable in `docker-compose.yml`).
- **Changing the configuration:** `docker compose run --rm --entrypoint sh upgrader -c 'vi /data/config.yaml'` (or via `docker cp`), then `docker compose restart upgrader`.
- **Logs:** `docker compose logs -f upgrader`.
- **Updating:** `docker compose pull && docker compose up -d`. The database is brought to the new schema automatically. Do not stop in the middle of a run (check in the web UI first).
- **Backing up:** The service backs up itself (see [Backup](#backup)). The archives are in the volume under `/data/backups`. So that they survive the loss of the volume or the server, copy them elsewhere regularly (page "Backup" in the web UI, or from the volume). The whole volume can also be backed up from outside:

        docker compose stop upgrader
        docker run --rm -v server-upgrader_upgrader-data:/data -v "$PWD":/backup debian:trixie-slim \
          tar czf /backup/upgrader-backup.tgz -C /data .
        docker compose start upgrader

  The volume name begins with the name of the project folder, `docker volume ls` shows it. The backup contains the server's SSH key, so keep it accordingly safe.
- **Restoring:** see [Backup](#backup).

## Updating and backing up (systemd)

Install a new version (the database is brought to the new schema automatically at start):

    sudo systemctl stop server-upgrader
    sudo cp /var/lib/server-upgrader/upgrader.db /var/lib/server-upgrader/upgrader.db.bak
    sudo install -m 755 server-upgrader /usr/local/bin/server-upgrader
    sudo systemctl start server-upgrader
    journalctl -u server-upgrader -n 30

Backing up: The database (`/var/lib/server-upgrader/upgrader.db`) contains hosts, users, two-factor secrets and runs, the folder `ssh` next to it the server's key. Both belong in your backup. Copy cleanly while the service is running with:

    sqlite3 /var/lib/server-upgrader/upgrader.db ".backup '/path/to/backup.db'"

## Backup

The service creates archives `upgrader-backup-YYYYMMDD-HHMMSS.tar.gz` automatically (with a backup password `….tar.gz.age`, see below) (default: every 24 hours, the newest 7 stay). An archive contains:

- `upgrader.db`: a clean copy of the database (hosts, schedules, users, two-factor, settings, runs, audit log),
- `ssh/`: the server's SSH key and `known_hosts`,
- `config.yaml`: the configuration file.

Location: folder `backups` next to the database (Docker: `/data/backups`, systemd: `/var/lib/server-upgrader/backups`), changeable with `backup_dir` in the configuration file. Interval and number are in the web UI under "Settings → Backup", the archives and the button "Back up now" under "Administration → Backup". If a backup fails, it appears in the audit log, a notification goes out, and the next attempt comes after an hour.

By default the archive is on the same machine as the database. It protects against operating mistakes and a broken database, but not against the loss of the server. So copy the archives to another machine regularly. They contain the private SSH key and the two-factor secrets and must be stored accordingly safely. The folder and the archives have modes 700 and 600.

### Encryption

With a backup password (web UI: "Settings → Backup") new archives are encrypted with age (`….tar.gz.age`). The archive is never written to disk unencrypted. Without server-upgrader you decrypt it with the program [age](https://age-encryption.org) (package `age` in Debian and Ubuntu):

    age -d -o archive.tar.gz upgrader-backup-20261113-230600.tar.gz.age
    tar xzf archive.tar.gz

`age` asks for the password. Note it down in a safe place outside the server.

Encrypting and opening an archive briefly needs a lot of memory (on the test machine a peak of 539 MB, about 2 seconds), see [Requirements](#requirements). On a server with less than 1 GB RAM and no swap, better leave out the backup password.

### Restoring in the web UI

"Administration → Backup": in the list "Restore" (or upload a file below), confirm with your password, and for encrypted archives enter the archive's password. The service checks the archive, prepares it in the archive folder (`.restore-pending`) and ends itself with exit code 75. Docker (`restart: unless-stopped`) or systemd (`Restart=on-failure`) restart it, and at start the database, `ssh/` and (with a tick) `config.yaml` are replaced before the database is opened. The previous data stays in the folder `vor-wiederherstellung-YYYYMMDD-HHMMSS` ("before restore") in the archive folder (the last three). If something goes wrong, the reason is in the log and in the audit log, and the safety copy has the old state. On a completely new server, first create a user (`user add`), sign in and upload the archive.

### Restoring by hand

Stop the service, unpack the archive into the data folder, start the service (decrypt an encrypted archive first as above). The archive overwrites the database, `ssh/` and `config.yaml` there. **Restore only archives you created yourself:** The bundled SQLite has a known weakness (RUSTSEC-2026-0459) that can be triggered only with a prepared database file. The fix comes with a new sqlx release (see `docs/entwicklung.md`, German).

**Docker** (archive in the current folder, adjust the file name):

    docker compose stop upgrader
    docker run --rm -v server-upgrader_upgrader-data:/data -v "$PWD":/backup debian:trixie-slim \
      sh -c 'tar xzf /backup/upgrader-backup-20261113-230600.tar.gz -C /data && chown -R 10001:10001 /data'
    docker compose start upgrader

On a new server, first create the project files and start the service once so that the volume exists. Then stop it and restore the archive.

**systemd:**

    sudo systemctl stop server-upgrader
    sudo tar xzf upgrader-backup-20261113-230600.tar.gz -C /var/lib/server-upgrader upgrader.db ssh
    sudo chown -R <service user>: /var/lib/server-upgrader/upgrader.db /var/lib/server-upgrader/ssh
    # if necessary: copy the configuration file from the archive to its place
    sudo systemctl start server-upgrader

Afterwards hosts, schedules, users, settings, runs and audit log are back, and the service carries on. An archive from an older program version can be restored, the database is brought to the new schema at start. Restoring an archive from a newer version into an older version does not work reliably. Runs that were still running at the time of the backup are marked as failed at start, missed runs are not made up.

## Operating notes

- Schedules use the clock of the machine the service runs on. Missed runs are not made up.
- If `unattended-upgrades` runs in parallel, the apt commands wait up to 5 minutes for the package lock.
- Compose updates have no automatic rollback. When something changes, the run's log names the old images and the commands for a rollback by hand (user guide, "Rollback help"). Operate critical services with fixed version tags or exclude them from updates in the host settings.
- The database and the configuration file are set to mode 600 at start.
- Older databases are extended automatically at start, nothing has to be deleted.
