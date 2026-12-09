<p align="center"><img src="assets/logo.svg" width="96" alt="Server Upgrader"></p>

# Server Upgrader

Automatische apt-Upgrades und Docker-Compose-Updates für Debian- und Ubuntu-Server, lokal oder per SSH,
mit Protokoll, Fehler-Benachrichtigung (ntfy/Webhook), Zeitplänen und Web-UI für mehrere Hosts.

Dieses Repository enthält **nur die fertigen Programme** (Releases) und die Installationshinweise. Der Quelltext
ist nicht öffentlich.

## Was das Programm kann

- **Updates:** apt (auch `full-upgrade`, `autoremove`), Docker Compose und Mailcow, je Host einzeln schaltbar, mit Zeitplan oder per Knopf. Rückfragen während der Updates werden automatisch beantwortet.
- **Überblick:** Status, ausstehende Updates und Neustart-Hinweis je Host, Zusammenfassung des letzten Laufs, vollständige Logs.
- **Überwachung:** Erreichbarkeitsprüfung der Hosts mit Alarm, Hosts lassen sich pausieren.
- **Mehrsprachig:** Deutsch, English, Français und Español.
- **Verwaltung:** Benutzer mit Rollen, Zwei-Faktor (TOTP), SSH-Schlüssel vom Server erzeugt, REST-API mit Zugängen für Skripte.
- **Ein Binary:** keine Laufzeitumgebung nötig, Datenbank ist SQLite, das Web-UI braucht kein Internet.

Zielsysteme (verwaltete Hosts): Debian und Ubuntu. Das Programm selbst läuft auf Linux (x86_64 oder arm64).

## Download

Die aktuelle Version steht unter [Releases](../../releases/latest). Jedes Archiv
`server-upgrader-vX.Y.Z-linux-<x86_64|aarch64>.tar.gz` enthält das Programm, `config.example.yaml`, die Beispiele
unter `deploy/` (systemd-Dienst, Caddyfile) und die Lizenztexte. Die Prüfsumme liegt als `.sha256` daneben:

    sha256sum -c server-upgrader-vX.Y.Z-linux-x86_64.tar.gz.sha256

## Dokumentation

Die vollständige Anleitung liegt im Ordner [`docs/`](docs/README.md):
[Benutzerhandbuch](docs/benutzerhandbuch.md), [Installation und Betrieb](docs/installation.md),
[Konfiguration](docs/konfiguration.md), [REST-API](docs/api.md), [Sicherheit](docs/sicherheit.md) und
[Eingeschränkte Rechte](docs/eingeschraenkte-rechte.md). Eine englische Fassung steht unter
[`docs/en/`](docs/en/README.md).

## Installation mit systemd

    tar -xzf server-upgrader-vX.Y.Z-linux-x86_64.tar.gz
    cd server-upgrader-vX.Y.Z-linux-x86_64

    sudo install -m 755 server-upgrader /usr/local/bin/server-upgrader
    sudo useradd --system --create-home --home-dir /var/lib/server-upgrader --shell /usr/sbin/nologin upgrader
    sudo mkdir -p /etc/server-upgrader
    sudo cp deploy/config.production.yaml /etc/server-upgrader/config.yaml
    sudo chown root:upgrader /etc/server-upgrader/config.yaml
    sudo chmod 640 /etc/server-upgrader/config.yaml

    sudo -u upgrader server-upgrader --config /etc/server-upgrader/config.yaml user add --name admin
    sudo cp deploy/server-upgrader.service /etc/systemd/system/
    sudo systemctl daemon-reload
    sudo systemctl enable --now server-upgrader

Das Web-UI läuft danach auf `http://127.0.0.1:8080`. Stelle es nur über HTTPS bereit, zum Beispiel mit Caddy als
Reverse-Proxy (Beispiel: `deploy/Caddyfile` im Archiv). Dann in der Konfiguration `secure_cookies: true` und hinter
dem Proxy `trust_proxy: true` setzen.

Den SSH-Schlüssel für die Verbindungen zu deinen Hosts erzeugt der Server selbst (Web-UI: Verwaltung → SSH-Schlüssel,
oder `server-upgrader ssh-key`). Die Seite zeigt auch den Befehl, den du einmal auf jedem Host ausführst.

## Installation mit Docker

Das Image gibt es für `linux/amd64` und `linux/arm64`: `ghcr.io/hwernitz/server-upgrader` mit den Tags `X.Y.Z`,
`X.Y` und `latest`. Die vollständige [`docker-compose.yml`](docker-compose.yml) (mit optionalem Caddy für HTTPS) liegt in
diesem Repository. Eine einfache Fassung:

```yaml
services:
  upgrader:
    image: ghcr.io/hwernitz/server-upgrader:latest
    container_name: server-upgrader
    restart: unless-stopped
    init: true
    environment:
      TZ: Europe/Berlin
    volumes:
      - upgrader-data:/data
    ports:
      - "127.0.0.1:8080:8080"
    read_only: true
    tmpfs:
      - /tmp
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true

volumes:
  upgrader-data:
```

Starten, ersten Administrator anlegen und später aktualisieren:

    docker compose up -d
    docker compose run --rm upgrader user add --name admin
    docker compose pull && docker compose up -d

Statt `:latest` kannst du eine feste Version wie `:0.5.1` eintragen, dann ändert sich nichts ungeplant.

## Hilfe und Fehler melden

Fragen, Fehlerberichte und Wünsche bitte als [Issue](../../issues) in diesem Repository. Sicherheitslücken bitte
**nicht** als öffentliches Issue melden, sondern über „Security“ → „Report a vulnerability“ (private Meldung).

## Lizenz

server-upgrader ist freie Software unter der [Apache License, Version 2.0](LICENSE). Du darfst es nutzen und
weitergeben, auch kommerziell. Gibst du es weiter, legst du den Lizenztext und den Vermerk in `NOTICE` bei. Beides
liegt jedem Archiv bei, ebenso die Lizenzen der enthaltenen Bibliotheken (`THIRD-PARTY-NOTICES.md` und
`THIRD-PARTY-LICENSES.html`). Copyright 2026 Helko Wernitz.
