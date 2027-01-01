# Eingeschränkte Rechte auf den Hosts

Statt als `root` anzumelden, bekommt server-upgrader auf jedem Host einen eigenen Benutzer, der nur die Befehle mit `sudo` ausführen darf, die er braucht. Diese Anleitung zeigt, wie das geht und wo die Grenzen liegen.

## Was das bringt und was nicht

- **Das bringt es:** Der Schlüssel öffnet keine Root-Shell. Es gibt keinen Login als `root`, jeder Befehl läuft über `sudo` und steht im Protokoll des Hosts (`/var/log/auth.log` oder `journalctl`). Mit `from=` im Schlüssel funktioniert er nur von der Adresse des Upgrader-Servers aus.
- **Das bringt es nicht:** Eine Absicherung gegen jemanden, der den privaten Schlüssel des Upgrader-Servers in die Hände bekommt. `apt-get` mit beliebigen Optionen und `docker` sind in der Praxis Root-Rechte (mit `docker run -v /:/host …` liest und schreibt man das ganze Dateisystem). Die Einschränkung verhindert Versehen und erschwert Missbrauch, sie macht den Schlüssel nicht harmlos. Schütze deshalb auch den Upgrader-Server selbst (siehe [Sicherheit](sicherheit.md)).

## 1. Benutzer anlegen (auf dem Host)

```
sudo adduser --disabled-password --gecos "" upgrader-remote
sudo install -d -m 700 -o upgrader-remote -g upgrader-remote /home/upgrader-remote/.ssh
```

Der Name ist frei wählbar. Trage ihn später im Hostformular im Feld „Benutzer“ ein und setze den Haken „sudo“.

## 2. Schlüssel eintragen, nur von der Upgrader-Adresse

Den öffentlichen Schlüssel zeigt „Verwaltung → SSH-Schlüssel“. Trage ihn so ein (eine Zeile, `203.0.113.10` ist die öffentliche Adresse des Upgrader-Servers, bei Docker die des Docker-Hosts):

```
from="203.0.113.10",no-agent-forwarding,no-port-forwarding,no-X11-forwarding ssh-ed25519 AAAA… upgrader
```

in die Datei `/home/upgrader-remote/.ssh/authorized_keys` (Rechte `600`, Besitzer `upgrader-remote`).

Wichtig: Nicht `no-pty` und nicht `command="…"` setzen. server-upgrader verbindet sich mit `ssh -tt` (Pseudo-Terminal) und führt viele verschiedene Befehle aus, beides würde alle Läufe scheitern lassen.

## 3. sudo-Regeln

Lege die Datei `/etc/sudoers.d/upgrader-remote` mit `sudo visudo -f /etc/sudoers.d/upgrader-remote` an. Das Programm ruft die Befehle immer als `sudo -n …` auf (`-n` heißt: nie nach einem Passwort fragen):

```
# server-upgrader: nur diese Befehle, ohne Passwort
Cmnd_Alias UPG_APT    = /usr/bin/env DEBIAN_FRONTEND\=noninteractive NEEDRESTART_MODE\=a APT_LISTCHANGES_FRONTEND\=none apt-get *, \
                        /usr/bin/apt-get -qq -o DPkg\:\:Lock\:\:Timeout\=60 update
Cmnd_Alias UPG_DOCKER = /usr/bin/docker *
Cmnd_Alias UPG_BOOT   = /usr/sbin/reboot, /sbin/reboot
Cmnd_Alias UPG_MAIL   = /opt/mailcow-dockerized/update.sh --force, /opt/mailcow-dockerized/update.sh --check
Cmnd_Alias UPG_F2B    = /usr/bin/fail2ban-client status, /usr/bin/fail2ban-client status *
Cmnd_Alias UPG_F2B_W  = /usr/bin/tee /etc/fail2ban/jail.d/upgrader.local, /usr/bin/rm -f /etc/fail2ban/jail.d/upgrader.local, /usr/bin/fail2ban-client -t, /usr/bin/fail2ban-client reload
Cmnd_Alias UPG_F2B_FIND = /usr/local/sbin/upgrader-logfind *

upgrader-remote ALL=(root) NOPASSWD: UPG_APT, UPG_DOCKER, UPG_BOOT, UPG_MAIL, UPG_F2B, UPG_F2B_W, UPG_F2B_FIND
```

Passe an, was du auf dem Host nicht brauchst:

| Host hat … | behalten | weglassen |
|---|---|---|
| nur apt | `UPG_APT`, `UPG_BOOT` | `UPG_DOCKER`, `UPG_MAIL` |
| apt und Docker Compose | `UPG_APT`, `UPG_DOCKER`, `UPG_BOOT` | `UPG_MAIL` |
| Mailcow | `UPG_APT`, `UPG_DOCKER`, `UPG_BOOT`, `UPG_MAIL` (Pfad in `UPG_MAIL` anpassen) | nichts |
| fail2ban (Angreiferliste) | zusätzlich `UPG_F2B` | `UPG_F2B`, wenn auf dem Host kein fail2ban läuft |
| fail2ban einrichten (Seite „fail2ban“) | zusätzlich `UPG_F2B_W` (und `UPG_F2B`) | `UPG_F2B_W`, wenn das Programm fail2ban auf dem Host nicht einrichten soll |
| Spalte „Website“ der Angreiferliste (Reverse Proxy) | zusätzlich `UPG_F2B_FIND` und das Skript `upgrader-logfind` | beides, wenn die Spalte leer bleiben darf |

**`UPG_F2B` (nur für die Angreiferliste):** Die Angreiferliste (Reiter „Verwaltung → Sicherheit → Angreifer“) liest bei jeder Erreichbarkeitsprüfung mit `sudo -n /usr/bin/fail2ban-client status` und `sudo -n /usr/bin/fail2ban-client status JAIL`, welche Adressen fail2ban sperrt. Das sind reine Lesebefehle; das Programm sperrt oder entsperrt nichts. `sudo` ist nötig, weil der Socket von fail2ban root gehört. Ohne die Regel zeigt die Seite beim Host „Keine Berechtigung“, alles andere läuft normal weiter. Wer es enger will, ersetzt `status *` durch die einzelnen Jails (`/usr/bin/fail2ban-client status sshd, /usr/bin/fail2ban-client status nginx-http-auth`). Ob und wo `fail2ban-client` liegt, zeigt `command -v fail2ban-client` (Debian und Ubuntu: `/usr/bin/fail2ban-client`). Meldet sich der Benutzer als `root` an, braucht es keine Regel. **Die Dienst-Erkennung (Reiter „Verwaltung → Sicherheit → fail2ban“) braucht keine zusätzliche Regel:** Sie liest die laufenden Systemdienste (`systemctl list-units`, ohne sudo), `/etc/fail2ban/jail.conf` (ohne sudo), die Jails mit `sudo -n /usr/bin/fail2ban-client status` (`UPG_F2B`) und die Container mit `sudo -n docker ps -q` und `sudo -n docker inspect …` (`UPG_DOCKER`). Fehlt `UPG_F2B` oder `UPG_DOCKER`, zeigt die Seite für diesen Teil „keine Berechtigung“. Auf Hosts mit nginx liest die Erkennung außerdem die Konfigurationsdateien unter `/etc/nginx` (`find` und `grep`) und die Adressen des Hosts (`hostname -I`), beides ohne sudo (Reverse Proxy, siehe Benutzerhandbuch). Alles ist nur lesend. **Für die Sperrliste von Mailcow braucht es keine sudo-Regel:** Sie wird über ihre Web-Adresse gelesen, nicht über SSH (siehe Benutzerhandbuch, „Angreifer“). `UPG_F2B` braucht ein Mailcow-Host nur, wenn auf ihm zusätzlich fail2ban läuft.

**`UPG_F2B_W` (nur zum Einrichten von fail2ban):** Administratoren können im Reiter „Verwaltung → Sicherheit → fail2ban“ Jails einschalten. Das Programm schreibt dafür genau eine Datei, `/etc/fail2ban/jail.d/upgrader.local`, mit `sudo -n /usr/bin/tee /etc/fail2ban/jail.d/upgrader.local` (der Inhalt kommt über die Standardeingabe), lässt fail2ban die Konfiguration mit `sudo -n /usr/bin/fail2ban-client -t` prüfen und lädt sie mit `sudo -n /usr/bin/fail2ban-client reload`. Danach liest es mit `status` (`UPG_F2B`), ob die Jails laufen. Geht ein Schritt schief, stellt es den früheren Stand der Datei wieder her (wieder mit `tee`, oder mit `sudo -n /usr/bin/rm -f /etc/fail2ban/jail.d/upgrader.local`, wenn es die Datei vorher nicht gab) und lädt fail2ban noch einmal neu. „Datei entfernen“ nutzt `rm -f` und `reload`. Eine Datei gleichen Namens, die nicht mit der Marke `# Managed by server-upgrader` beginnt, fasst das Programm nicht an. Alle vier Befehle haben feste Pfade und Argumente ohne Platzhalter, die Regel gilt also auf jedem Host unverändert. **Das Installieren von fail2ban (Knopf „fail2ban installieren“) braucht keine zusätzliche Regel:** Es ruft `apt-get update` und `apt-get install fail2ban` in derselben Form auf wie die Updates, und die erlaubt `UPG_APT`. Ohne `UPG_F2B_W` meldet die Seite „Keine Berechtigung“, auf dem Host ändert sich nichts. **Wichtig zur Sicherheit:** Wer die Datei `jail.d/upgrader.local` schreiben darf, kann fail2ban über eine eigene Zeile `actionban = …` Befehle als root ausführen lassen, denn fail2ban führt seine Aktionen als root aus. Die Regel ist damit so mächtig wie `UPG_APT` und `UPG_DOCKER`. Das Programm selbst schreibt nur `enabled`, `bantime`, `findtime`, `maxretry` und `ignoreip` je Jail aus einer festen Liste von Jails (auf einem Reverse Proxy dazu auf Wunsch die beiden festen Jails für die Websites mit den Zugriffsprotokollen, die die Erkennung gefunden hat, und einer leeren `action`; auch das braucht keine weitere Regel); aber `sudo` kann den Inhalt, den `tee` bekommt, nicht einschränken. Deshalb ist die Einrichtung nur Administratoren erlaubt, und wer sie nicht braucht, lässt `UPG_F2B_W` weg: Erkennung, Angreiferliste und alles andere laufen ohne die Regel weiter. Meldet sich der Benutzer als `root` an, braucht es keine Regel.

**`UPG_F2B_FIND` (nur für die Spalte „Website“ der Angreiferliste):** Wird eine Adresse von einem der beiden Jails des Reverse Proxys (`upx-proxy-login`, `upx-proxy-scan`) zum ersten Mal gesperrt, sucht das Programm einmal, in welcher Website sie zuletzt angefragt hat, und merkt sich das Ergebnis in seiner Datenbank. Es steht dann auch noch da, wenn die Zugriffsprotokolle längst rotiert sind. Die Protokolle gehören bei CloudPanel aber dem Benutzer der jeweiligen Website (`/home/<Benutzer>/logs/nginx/access.log`), der Upgrader-Benutzer kann sie nicht lesen. Eine sudo-Regel für `grep` wäre dafür zu weit: `sudo` kann die Dateien nicht auf Protokolle einschränken, damit könnte der Benutzer jede Datei lesen. Deshalb gibt es ein kleines Skript, das **nur eine Adresse** annimmt (nur Ziffern, `a`–`f`, `:` und `.`, alles andere beendet es mit Fehler), nur diese Zugriffsprotokolle liest (je Website die aktuelle Datei und `access.log.1`) und je Datei die letzten drei Zeilen mit genau dieser Adresse am Zeilenanfang ausgibt. Es ändert nichts. Du legst es einmal auf dem Reverse-Proxy-Host an und gibst nur dieses Skript frei:

```
sudo nano /usr/local/sbin/upgrader-logfind      # den Inhalt unten einfügen
sudo chown root:root /usr/local/sbin/upgrader-logfind
sudo chmod 755 /usr/local/sbin/upgrader-logfind
```

Inhalt von `/usr/local/sbin/upgrader-logfind`:

```
#!/bin/sh
# Server Upgrader: sucht eine Adresse in den Zugriffsprotokollen der Websites. Nur lesend, ändert nichts.
[ "$#" -eq 1 ] || exit 2
case "$1" in
    ''|*[!0-9a-fA-F:.]*) exit 2 ;;
esac
pattern="^$(printf '%s' "$1" | sed 's/\./\\./g') "
for f in /home/*/logs/nginx/access.log /home/*/logs/nginx/access.log.1 /var/log/nginx/access.log /var/log/nginx/access.log.1; do
    [ -f "$f" ] || continue
    grep -E -- "$pattern" "$f" 2>/dev/null | tail -n 3 | while IFS= read -r line; do
        printf '%s\t%s\n' "$f" "$line"
    done
done
exit 0
```

Die Datei muss `root` gehören und darf für andere nicht schreibbar sein, sonst könnte der Upgrader-Benutzer sie ändern und über `sudo` als root ausführen. Fehlt das Skript oder die Regel, bleibt die Spalte leer („–“), alles andere läuft normal weiter; das Programm meldet das nur im Protokoll. Das Skript sucht nur unter `/home/*/logs/nginx/` und `/var/log/nginx/`. Liegen die Zugriffsprotokolle woanders, bleibt die Spalte ebenfalls leer. Gesucht wird nur, wenn eine Adresse neu gesperrt wird, höchstens sechs Adressen je Abfrage, mit 20 Sekunden Zeitgrenze je Adresse. Meldet sich der Benutzer als `root` an, braucht es die Regel nicht, nur das Skript. Die Sperrliste von Mailcow hat keine Website-Angabe, Mailcow meldet nur die Adresse.

Hinweise zur Schreibweise: In `sudoers` müssen die Zeichen `=`, `:` und `,` in Befehlsargumenten mit `\` geschützt werden, daher `DEBIAN_FRONTEND\=noninteractive` und `DPkg\:\:Lock…`. Prüfe die Datei mit `sudo visudo -cf /etc/sudoers.d/upgrader-remote` und setze die Rechte auf `440` (`visudo` tut das selbst).

Welchen Pfad `reboot` hat, zeigt `command -v reboot`. Auf aktuellen Systemen ist `/sbin` ein Link auf `/usr/sbin`, dann reicht ein Eintrag.

## 4. Testen (auf dem Upgrader-Server)

```
ssh -i <schlüssel> upgrader-remote@HOST 'sudo -n -l'
```

zeigt die erlaubten Befehle. Dann im Web-UI beim Host „Prüfen“ drücken und danach „Linux-Updates starten“. Scheitert ein Befehl, steht im Lauf `sudo: a password is required` oder `command not allowed`. Dann passt eine Zeile in `sudoers` nicht zu dem Befehl, der im Lauf nach `=== $ …` steht. Kopiere ihn dort heraus und gleiche die Regel an.

Was auch ohne sudo geht: die Prüfung auf Neustart und die Boot-ID (nur Lesen), `apt list --upgradable` (mit dem Stand der letzten Paketlistenaktualisierung) und das Lesen der Auslastung bei der Erreichbarkeitsprüfung (`cat /proc/loadavg`, `/proc/cpuinfo`, `/proc/meminfo` und `df -kPl`, nur lesend, jeder Benutzer darf das; in den sudo-Regeln steht dafür nichts). Dasselbe gilt für die Platzprüfung vor einem Lauf (`df -kPl /var/cache/apt/archives /` bei Linux-Updates, `df -kPl /var/lib/docker` bei Docker- und Mailcow-Läufen, davor `test -d`). Ohne sudo scheitern Upgrades, Docker-Updates (außer der Benutzer ist in der Gruppe `docker`, was ebenfalls Root-Rechte bedeutet) und der Neustart.

## 5. Weitere Härtung

- Auf dem Host die SSH-Anmeldung per Passwort ausschalten (`PasswordAuthentication no`) und `PermitRootLogin no` setzen, wenn der Upgrader-Server nicht mehr als `root` verbindet.
- Die Firewall des Hosts so einstellen, dass Port 22 nur von der Adresse des Upgrader-Servers (und deiner eigenen) erreichbar ist.
- Auf dem Upgrader-Server den Schlüssel regelmäßig erneuern: unter „Verwaltung → SSH-Schlüssel“ neu erzeugen, neu verteilen, den alten Eintrag aus `authorized_keys` löschen.
- Prüfe in `/var/log/auth.log` des Hosts, dass nur die erwarteten Befehle laufen.

Stand: Die `apt`-Regeln, die Prüfung auf neue Updates, das Lesen der Boot-ID und der Neustart mit `sudo -n reboot` sind auf einem echten Debian-13-Host mit deutscher Sprache getestet (9. Dezember 2026, Server Upgrader 0.5.3). Das Docker-Compose-Update mit der Regel `UPG_DOCKER` ist auf demselben Host getestet (17. Dezember 2026, Server Upgrader 0.5.4): Auflisten der Projekte, Laden der Images, Neu-Erstellen des Containers, Containerprüfung und Rollback-Hilfe liefen mit `sudo -n docker …` ohne Passwort durch. Die Regeln für Mailcow sind noch nicht auf einem echten Host mit eingeschränktem Benutzer getestet. Probiere die Regeln zuerst an einem Testhost aus, und ändere eine Regel immer mit `visudo`, nie in einem Editor ohne Syntaxprüfung.
