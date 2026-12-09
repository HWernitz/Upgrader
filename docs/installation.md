# Installation und Betrieb

## Voraussetzungen

Der Dienst ist genügsam: Er braucht keinen eigenen Datenbankserver und keine Hintergrundprogramme außer `ssh` (und `curl` für Benachrichtigungen). Er läuft auf einem kleinen VPS oder einem Raspberry Pi.

| | Richtwert |
|---|---|
| **System** | Linux, x86_64 oder ARM64 (Debian 12+, Ubuntu 22.04+ oder das Docker-Image). Verwaltete Hosts: Debian oder Ubuntu |
| **Prozessor** | 1 Kern genügt. Ein Lauf auf einem Host belastet den Server kaum, er wartet meist auf SSH |
| **Arbeitsspeicher** | 256 MB reichen für den Betrieb ohne Archiv-Passwort, **1 GB, wenn Archive verschlüsselt werden** (siehe unten) |
| **Festplatte** | Programm 20 MB (Docker-Image 125 MB), dazu Datenbank und Archive (siehe unten) |
| **Netz** | Ausgehend: SSH zu den Hosts (Port 22 oder der eingestellte), HTTPS für ntfy, Webhook und Docker Hub (Update-Prüfung). Eingehend: nur der Port des Web-UI, am besten hinter einem Reverse-Proxy mit HTTPS ([Caddy](#https-mit-caddy)) |

**Gemessen** (CI-Läufer mit AMD EPYC 7763, 2 Kerne, Release-Binary, leere Datenbank ohne Hosts, Stand 0.4.1):

| Messung | Ergebnis |
|---|---|
| Binary | 19 MB (14 MB ohne Symbole) |
| Docker-Image (Debian trixie slim mit `ssh` und `curl`) | 122 MB |
| Arbeitsspeicher im Leerlauf | 14 MB |
| Arbeitsspeicher nach 5 Anmeldungen und 60 Seitenaufrufen | 35 MB (die Anmeldung rechnet kurz mit etwa 19 MiB für den Passwort-Hash) |
| Spitze beim Anlegen eines Archivs ohne Passwort | 36 MB (kaum mehr als sonst) |
| **Spitze beim Anlegen eines Archivs mit Passwort** | **539 MB**, etwa 2 Sekunden lang |
| Datenbank ohne Hosts, Archiv davon | 124 kB, 5 kB |

**Warum die Verschlüsselung so viel braucht:** age leitet den Schlüssel aus dem Passwort mit scrypt ab und wählt den Aufwand so, dass es auf dem Rechner etwa eine Sekunde dauert. Auf dem Messrechner war das der Arbeitsfaktor 19, also 512 MiB. Auf einem langsameren Server wählt age einen kleineren Faktor (weniger Speicher), auf einem sehr schnellen einen größeren (bis etwa 1 GiB). Beim Öffnen eines Archivs, auch beim Wiederherstellen, braucht es dieselbe Menge. Der Speicher wird danach wieder freigegeben. Hat der Rechner zu wenig Platz, beendet Linux den Dienst; dann das Archiv-Passwort weglassen (Archive bleiben dann unverschlüsselt, siehe [Datensicherung](#datensicherung)) oder Swap anlegen.

Zum Planen (Richtwerte, nicht gemessen):

- **Je laufender SSH-Verbindung** kommen etwa 10 MB hinzu. Automatische Läufe auf verschiedenen Hosts können gleichzeitig laufen. Die Obergrenze steht unter „Einstellungen → Gleichzeitige Läufe“ (0 = unbegrenzt, 1 = nacheinander). Bei einem kleinen Server mit vielen Hosts hilft ein niedriger Wert.
- **Datenbank:** Sie wächst mit den Läufen (samt Log) und dem Audit-Log. Läufe werden nach 90 Tagen entfernt, die neuesten 10 je Host bleiben (beides einstellbar). Bei einigen Dutzend Hosts sind das Megabyte, keine Gigabyte.
- **Archive:** Lokal bleiben bis zu 17 (7 neueste, dazu je eines aus den letzten 4 Wochen und 6 Monaten). Plane etwa das 17-Fache der Datenbankgröße ein, dazu die Archive am Sicherungsziel.

## Download

Das fertige Programm für Linux (x86_64 und arm64) gibt es unter [Releases](https://github.com/HWernitz/Upgrader/releases/latest) als Archiv `server-upgrader-vX.Y.Z-linux-<Architektur>.tar.gz`. Darin liegen das Programm, `config.example.yaml`, die Beispiele unter `deploy/` (systemd-Dienst, Caddyfile) und die Lizenztexte. Die Prüfsumme steht als `.sha256` daneben (`sha256sum -c <Archiv>.sha256`). Das Archiv auspacken und im Ordner die folgenden Befehle ausführen. Er läuft auf Debian 12+ und Ubuntu 22.04+. Auf dem Server müssen `ssh` und für Benachrichtigungen `curl` installiert sein.

## Installation mit systemd

    sudo install -m 755 server-upgrader /usr/local/bin/server-upgrader
    sudo useradd --system --create-home --home-dir /var/lib/server-upgrader --shell /usr/sbin/nologin upgrader
    sudo mkdir -p /etc/server-upgrader
    sudo cp deploy/config.production.yaml /etc/server-upgrader/config.yaml
    sudo chown root:upgrader /etc/server-upgrader/config.yaml
    sudo chmod 640 /etc/server-upgrader/config.yaml

Ersten Benutzer anlegen und Dienst starten:

    sudo -u upgrader server-upgrader --config /etc/server-upgrader/config.yaml user add --name admin
    sudo cp deploy/server-upgrader.service /etc/systemd/system/
    sudo systemctl daemon-reload
    sudo systemctl enable --now server-upgrader
    journalctl -u server-upgrader -f

### SSH-Schlüssel des Dienstes

Der Dienst verbindet sich ohne Passwort. Den Schlüssel erzeugt der Server selbst:

- Im Web-UI unter „Verwaltung → SSH-Schlüssel“ (nur Administratoren) auf „Schlüssel erzeugen“ klicken, oder auf dem Server `server-upgrader ssh-key` ausführen.
- Die Seite zeigt den öffentlichen Schlüssel und einen fertigen Befehl, den du einmal auf jedem Host ausführst (er trägt den Schlüssel in `~/.ssh/authorized_keys` ein).
- In der Hostkonfiguration das Feld „Schlüsseldatei“ leer lassen, dann nutzt der Server diesen Schlüssel. Ein eigener Pfad je Host geht weiterhin.
- Der Schlüssel liegt im Ordner `ssh` neben der Datenbank (änderbar mit `ssh_dir`), ed25519 ohne Passphrase. Ein vorhandener Schlüssel wird nie überschrieben.
- Neue Hosts werden beim ersten Kontakt automatisch vertraut (`StrictHostKeyChecking=accept-new`), danach prüft SSH den Schlüssel.

Der Schlüssel erlaubt Zugriff auf deine Server. Schütze ihn entsprechend und betreibe den Dienst nur auf einem Rechner, dem du vertraust. Wo möglich, gib dem Schlüssel auf den Hosts nur die nötigen Rechte (ein eigener Benutzer mit sudo für apt und Docker): Anleitung mit fertigen sudo-Regeln in [Eingeschränkte Rechte](eingeschraenkte-rechte.md).

### HTTPS mit Caddy

Das Web-UI darf nur über HTTPS erreichbar sein. `deploy/Caddyfile` enthält ein Beispiel für Caddy (Domain anpassen, Datei nach `/etc/caddy/Caddyfile`). In der Konfiguration müssen `secure_cookies: true` und hinter dem Proxy `trust_proxy: true` stehen. Ohne Proxy darf `trust_proxy` nicht aktiv sein, sonst könnten Clients ihre Adresse fälschen.

## Betrieb in Docker (Debian trixie)

Die `docker-compose.yml` in diesem Repository zieht standardmäßig das fertige Image von GitHub (`ghcr.io/hwernitz/server-upgrader:latest`, siehe unten). Auf dem Server brauchst du dann nur diese Datei, mit dem mitgelieferten Caddy auch `docker/Caddyfile`. Das Image läuft auf Debian trixie und enthält `ssh`, `curl` und die Zeitzonendaten.

> Der Docker-Betrieb ist auf einem Testsystem hinter HTTPS geprüft (Anmeldung, 2FA, Hosts, Läufe, Datensicherung).

### Fertiges Image von GitHub

Bei jeder Version (Tag `vX.Y.Z`) wird das Image für `linux/amd64` und `linux/arm64` gebaut und in der GitHub Container Registry abgelegt: `ghcr.io/hwernitz/server-upgrader` mit den Tags `X.Y.Z`, `X.Y` und `latest`. Die mitgelieferte `docker-compose.yml` nutzt es schon (`image: ghcr.io/hwernitz/server-upgrader:latest`), auf dem Server wird also nichts gebaut. Statt `:latest` kannst du eine feste Version wie `:0.5.1` eintragen, dann ändert sich nichts ungeplant. Aktualisieren: `docker compose pull && docker compose up -d`. Die Daten im Volume bleiben erhalten.


### Starten und einrichten

1. Starten (zieht das fertige Image):

        docker compose up -d

   Beim ersten Start legt der Container die Konfiguration in das Volume (`/data/config.yaml`).


2. Ersten Administrator anlegen. Entweder fragt der Befehl das Passwort ab:

        docker compose run --rm upgrader user add --name admin

   oder du trägst Benutzername und Passwort in der `docker-compose.yml` ein (Abschnitt `environment`), dann legt der erste Start den Administrator selbst an:

        UPGRADER_ADMIN_USER: admin
        UPGRADER_ADMIN_PASSWORD: "ein-langes-passwort"

   Das gilt nur, solange es noch keinen Benutzer gibt, bei jedem späteren Start werden die Variablen ignoriert (ein Passwort, das du im Web-UI änderst, wird nie überschrieben). Das Passwort braucht mindestens 10 Zeichen. Nach dem ersten Start kannst du die beiden Zeilen wieder entfernen, sie stehen sonst im Klartext in der Compose-Datei. Sicherer: `UPGRADER_ADMIN_PASSWORD_FILE` mit dem Pfad einer Datei im Container (zum Beispiel ein Docker-Secret `/run/secrets/upgrader_admin`), die nur das Passwort enthält. Klappt etwas nicht, steht der Grund im Log (`docker compose logs upgrader`).

3. Web-UI: Der Container lauscht nur auf `127.0.0.1:8080` des Servers. Für HTTPS von außen:
   - mit dem mitgelieferten Caddy: Domain in `docker/Caddyfile` eintragen, dann `docker compose --profile caddy up -d`, oder
   - mit deinem vorhandenen Reverse-Proxy auf `127.0.0.1:8080` zeigen lassen (Header `X-Forwarded-For` muss gesetzt sein, die Standardkonfiguration hat `trust_proxy: true`).

   Zum schnellen Ausprobieren über `http://localhost:8080` in `/data/config.yaml` `secure_cookies: false` setzen.

4. Im Web-UI unter „SSH-Schlüssel“ den Schlüssel erzeugen und auf den Hosts eintragen.

Wichtig zu wissen:

- **Der Server selbst als Host:** Aus dem Container heraus gibt es keinen „lokalen“ Host, der den Docker-Server aktualisiert. Lege den Docker-Server wie jeden anderen Host per SSH an (Adresse z. B. die IP des Servers) und trage den Schlüssel dort ein.
- **Linux-Version des Servers auf der Info-Seite:** Aus dem Container sieht das Programm nur dessen Debian. Das Linux des Servers (z. B. Ubuntu 24.04) fragt es deshalb wie bei jedem Host per SSH ab (`cat /etc/os-release`, nur lesend), und zwar über den Host, bei dem das Feld „Hier läuft server-upgrader“ ausgefüllt ist. Dafür ist nichts in der `docker-compose.yml` einzutragen. Der Wert erscheint nach der nächsten Prüfung dieses Hosts (Knopf „Prüfen“ im Dashboard) unter „Verwaltung → Info“.
- **Aktuelle Pakete im Image:** curl und ssh im Image sind die Debian-Pakete vom Zeitpunkt des Bauens. Das Image baut bei jedem Release die Paketschicht neu. Ein laufender Container bleibt auf dem Stand seines Images, bis du ihn mit `docker compose up -d` auf ein neues Image umstellst. Unter „Verwaltung → Info“ steht bei curl und ssh die Debian-Paketversion.
- **Eigene Sprachdateien:** Zusätzliche Sprachen (`*.po`) liegen im Volume unter `/data/lang` (bei systemd im Ordner `lang` neben der Datenbank), siehe [Konfiguration](konfiguration.md#sprachen-und-sprachdateien). Der Ordner gehört nicht zum Archiv der Datensicherung (das enthält Datenbank, `ssh/` und `config.yaml`); wer eigene Sprachdateien pflegt, sichert ihn selbst.
- **Zeitzone:** Zeitpläne laufen in `TZ` (Standard `Europe/Berlin`, in `docker-compose.yml` änderbar).
- **Konfiguration ändern:** `docker compose run --rm --entrypoint sh upgrader -c 'vi /data/config.yaml'` (oder per `docker cp`), danach `docker compose restart upgrader`.
- **Logs:** `docker compose logs -f upgrader`.
- **Aktualisieren:** `docker compose pull && docker compose up -d`. Die Datenbank wird automatisch auf das neue Schema gebracht. Nicht mitten in einem Lauf stoppen (vorher im Web-UI prüfen).
- **Sichern:** Der Dienst sichert selbst (siehe [Datensicherung](#datensicherung)). Die Archive liegen im Volume unter `/data/backups`. Damit sie einen Verlust des Volumes oder des Servers überstehen, kopiere sie regelmäßig woandershin (Seite „Datensicherung“ im Web-UI, oder aus dem Volume). Das ganze Volume lässt sich auch von außen sichern:

        docker compose stop upgrader
        docker run --rm -v server-upgrader_upgrader-data:/data -v "$PWD":/backup debian:trixie-slim \
          tar czf /backup/upgrader-backup.tgz -C /data .
        docker compose start upgrader

  Der Volume-Name beginnt mit dem Ordnernamen des Projekts, `docker volume ls` zeigt ihn. Das Backup enthält den SSH-Schlüssel des Servers, bewahre es entsprechend sicher auf.
- **Wiederherstellen:** siehe [Datensicherung](#datensicherung).

## Aktualisieren und Sichern (systemd)

Neue Version einspielen (die Datenbank wird beim Start automatisch auf das neue Schema gebracht):

    sudo systemctl stop server-upgrader
    sudo cp /var/lib/server-upgrader/upgrader.db /var/lib/server-upgrader/upgrader.db.bak
    sudo install -m 755 server-upgrader /usr/local/bin/server-upgrader
    sudo systemctl start server-upgrader
    journalctl -u server-upgrader -n 30

Sichern: Die Datenbank (`/var/lib/server-upgrader/upgrader.db`) enthält Hosts, Benutzer, Zwei-Faktor-Geheimnisse und Läufe, der Ordner `ssh` daneben den Schlüssel des Servers. Beides gehört in dein Backup. Bei laufendem Dienst sauber kopieren mit:

    sqlite3 /var/lib/server-upgrader/upgrader.db ".backup '/pfad/zum/backup.db'"

## Datensicherung

Der Dienst legt automatisch Archive `upgrader-backup-JJJJMMTT-HHMMSS.tar.gz` an (mit Backup-Passwort `….tar.gz.age`, siehe unten) (Standard: alle 24 Stunden, die neuesten 7 bleiben). Ein Archiv enthält:

- `upgrader.db`: saubere Kopie der Datenbank (Hosts, Zeitpläne, Benutzer, Zwei-Faktor, Einstellungen, Läufe, Audit-Log),
- `ssh/`: den SSH-Schlüssel des Servers und `known_hosts`,
- `config.yaml`: die Konfigurationsdatei.

Ablageort: Ordner `backups` neben der Datenbank (Docker: `/data/backups`, systemd: `/var/lib/server-upgrader/backups`), änderbar mit `backup_dir` in der Konfigurationsdatei. Abstand und Anzahl stehen im Web-UI unter „Einstellungen → Datensicherung“, die Archive und der Knopf „Jetzt sichern“ unter „Verwaltung → Datensicherung“. Schlägt eine Sicherung fehl, steht das im Audit-Log, es geht eine Benachrichtigung raus, und der nächste Versuch kommt nach einer Stunde.

Das Archiv liegt standardmäßig auf demselben Rechner wie die Datenbank. Es schützt vor Bedienfehlern und einer kaputten Datenbank, aber nicht vor dem Verlust des Servers. Kopiere die Archive deshalb regelmäßig auf einen anderen Rechner. Sie enthalten den privaten SSH-Schlüssel und die Zwei-Faktor-Geheimnisse und müssen entsprechend sicher liegen. Ordner und Archive haben die Rechte 700 und 600.

### Verschlüsselung

Mit einem Backup-Passwort (Web-UI: „Einstellungen → Datensicherung“) werden neue Archive mit age verschlüsselt (`….tar.gz.age`). Das Archiv wird dabei nie unverschlüsselt auf die Platte geschrieben. Ohne server-upgrader entschlüsselst du es mit dem Programm [age](https://age-encryption.org) (Paket `age` in Debian und Ubuntu):

    age -d -o archiv.tar.gz upgrader-backup-20261113-230600.tar.gz.age
    tar xzf archiv.tar.gz

`age` fragt nach dem Passwort. Notiere es dir an einem sicheren Ort außerhalb des Servers.

Das Verschlüsseln und das Öffnen eines Archivs braucht kurzzeitig viel Arbeitsspeicher (auf dem Messrechner 539 MB Spitze, etwa 2 Sekunden), siehe [Voraussetzungen](#voraussetzungen). Auf einem Server mit weniger als 1 GB RAM ohne Swap lässt du das Backup-Passwort besser weg.

### Wiederherstellen im Web-UI

„Verwaltung → Datensicherung“: In der Liste „Wiederherstellen“ (oder darunter eine Datei hochladen), mit deinem Passwort bestätigen, bei verschlüsselten Archiven das Passwort des Archivs eingeben. Der Dienst prüft das Archiv, bereitet es im Archivordner (`.restore-pending`) vor und beendet sich mit dem Exit-Code 75. Docker (`restart: unless-stopped`) oder systemd (`Restart=on-failure`) starten ihn neu, und beim Start werden Datenbank, `ssh/` und (mit Haken) `config.yaml` ausgetauscht, bevor die Datenbank geöffnet wird. Die bisherigen Daten bleiben im Ordner `vor-wiederherstellung-JJJJMMTT-HHMMSS` im Archivordner (die letzten drei). Geht etwas schief, steht der Grund im Log und im Audit-Log, und die Sicherheitskopie hat den alten Stand. Auf einem ganz neuen Server legst du zuerst einen Benutzer an (`user add`), meldest dich an und lädst das Archiv hoch.

### Wiederherstellen von Hand

Dienst stoppen, Archiv in den Datenordner auspacken, Dienst starten (ein verschlüsseltes Archiv zuerst wie oben entschlüsseln). Das Archiv überschreibt Datenbank, `ssh/` und `config.yaml` dort. **Spiele nur Archive ein, die du selbst erstellt hast:** Die mitgelieferte SQLite hat eine bekannte Schwachstelle (RUSTSEC-2026-0459), die sich nur mit einer präparierten Datenbankdatei auslösen lässt. Die Behebung kommt mit einem neuen sqlx-Release (siehe `docs/entwicklung.md`).

**Docker** (Archiv im aktuellen Ordner, Dateiname anpassen):

    docker compose stop upgrader
    docker run --rm -v server-upgrader_upgrader-data:/data -v "$PWD":/backup debian:trixie-slim \
      sh -c 'tar xzf /backup/upgrader-backup-20261113-230600.tar.gz -C /data && chown -R 10001:10001 /data'
    docker compose start upgrader

Auf einem neuen Server legst du vorher die Projektdateien an und startest den Dienst einmal, damit das Volume existiert. Dann stoppst du ihn und spielst das Archiv ein.

**systemd:**

    sudo systemctl stop server-upgrader
    sudo tar xzf upgrader-backup-20261113-230600.tar.gz -C /var/lib/server-upgrader upgrader.db ssh
    sudo chown -R <Dienstbenutzer>: /var/lib/server-upgrader/upgrader.db /var/lib/server-upgrader/ssh
    # falls nötig: die Konfigurationsdatei aus dem Archiv an ihren Ort kopieren
    sudo systemctl start server-upgrader

Danach sind Hosts, Zeitpläne, Benutzer, Einstellungen, Läufe und Audit-Log wieder da, und der Dienst arbeitet weiter. Ein Archiv einer älteren Programmversion lässt sich einspielen, die Datenbank wird beim Start auf das neue Schema gebracht. Ein Archiv einer neueren Version in eine ältere Version einzuspielen funktioniert nicht zuverlässig. Läufe, die beim Sichern noch liefen, werden beim Start als fehlgeschlagen markiert, verpasste Läufe werden nicht nachgeholt.

## Hinweise zum Betrieb

- Zeitpläne nutzen die Uhrzeit des Rechners, auf dem der Dienst läuft. Verpasste Läufe werden nicht nachgeholt.
- Läuft `unattended-upgrades` parallel, warten die apt-Befehle bis zu 5 Minuten auf die Paketsperre.
- Compose-Updates haben keinen automatischen Rollback. Bei einer Änderung nennt das Log des Laufs die alten Images und die Befehle für einen Rollback von Hand (Benutzerhandbuch, „Rollback-Hilfe“). Kritische Dienste mit festen Versions-Tags betreiben oder in den Host-Einstellungen von den Updates ausnehmen.
- Datenbank und Konfigurationsdatei werden beim Start auf Rechte 600 gesetzt.
- Ältere Datenbanken werden beim Start automatisch ergänzt, nichts muss gelöscht werden.
