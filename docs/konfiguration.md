# Konfiguration

Es gibt zwei Stellen für Einstellungen:

1. Die **Konfigurationsdatei** (YAML, mit `--config` angegeben). Sie enthält alles, was vor dem Start gebraucht wird oder die Absicherung betrifft, und liefert Standardwerte für den Rest.
2. Die **Einstellungen im Web-UI** (nur Administratoren). Sie stehen in der Datenbank (Tabelle `app_settings`), überschreiben die Datei-Werte und gelten sofort ohne Neustart.

Ein Beispiel liegt in `config.example.yaml`, eine Vorlage für den Server in `deploy/config.production.yaml`.

## Konfigurationsdatei

| Schlüssel | Standard | Bedeutung |
|---|---|---|
| `listen` | `127.0.0.1:8080` | Adresse und Port des Web-UI |
| `database` | `upgrader.db` | Pfad der SQLite-Datenbank |
| `secure_cookies` | `false` | `true`, sobald das Web-UI hinter HTTPS läuft: Sitzungs-Cookies gehen dann nur über HTTPS |
| `trust_proxy` | `false` | `true` hinter einem Reverse-Proxy: die Sperre nach Fehlversuchen und die Anmelde-Sperre nutzen die Adresse aus `X-Forwarded-For`. Ohne Proxy nicht aktivieren. Die Zahlen der Anmelde-Sperre stehen nicht in der Datei, sondern im Web-UI unter „Einstellungen → Anmelde-Sperre“ |
| `ssh_dir` | Ordner `ssh` neben der Datenbank | Ort des SSH-Schlüssels des Servers |
| `lang_dir` | Ordner `lang` neben der Datenbank | Ordner mit zusätzlichen Sprachdateien (`*.po`), siehe „Sprachen und Sprachdateien“ (nur in der Datei, braucht einen Neustart) |
| `modules` | alle an | Funktionen ein- oder ausschalten, siehe unten |
| `notify.ntfy_url` | – | ntfy-Kanal der Kommandozeile (`upgrade`, `compose`, `notify-test`). Das Web-UI nutzt die Kanäle der Benutzer („Mein Konto“) |
| `notify.webhook_url` | – | Webhook der Kommandozeile, wie `notify.ntfy_url` |
| `monitor_interval_secs` | `300` | Standardwert für den Abstand der Erreichbarkeitsprüfung |
| `backup_dir` | `backups` neben der Datenbank | Ordner für die Datensicherungen (nur in der Datei, braucht einen Neustart) |
| `backup_interval_hours` | `24` | Standardwert für den Abstand der automatischen Sicherung (Stunden, 0 = aus) |
| `backup_keep` | `7` | Standardwert für die Zahl der neuesten Archive, die immer bleiben (mindestens 1) |
| `backup_keep_weeks` | `4` | Dazu bleibt das neueste Archiv jeder der letzten so vielen Wochen (0 = keine) |
| `backup_keep_months` | `6` | Und jedes der letzten so vielen Monate (0 = keine) |
| `max_parallel_runs` | `0` | Standardwert für die Zahl gleichzeitiger automatischer Läufe (0 = unbegrenzt) |
| `update_check_minutes` | `360` | Standardwert für den Abstand der Prüfung auf ausstehende Updates (Minuten) |
| `retention_days` | `90` | Standardwert für die Aufbewahrung der Läufe |
| `retention_min_runs` | `10` | Standardwert für die Mindestzahl Läufe je Host |

`listen`, `database`, `ssh_dir`, `lang_dir`, `backup_dir`, `secure_cookies`, `trust_proxy` und `modules` bleiben in der Datei. Wer sich über das Web-UI aussperrt, kommt nur über die Datei wieder hinein, und eine Änderung braucht einen Neustart des Dienstes.

## Einstellungen im Web-UI

| Einstellung | Bereich | Gültige Werte |
|---|---|---|
| Abstand in Sekunden | Erreichbarkeitsprüfung | 0 (aus) oder 30 bis 86400 |
| Abstand in Minuten | Prüfung auf Updates | 0 (aus) oder 10 bis 10080 |
| Abstand in Stunden | Datensicherung | 0 (aus) oder 1 bis 720 |
| Neueste Archive, dazu je Woche, dazu je Monat | Datensicherung | 1 bis 365, 0 bis 104 und 0 bis 120 (0 = Stufe aus) |
| Passwort für die Verschlüsselung | Datensicherung | 12 bis 200 Zeichen, zweimal eingeben; leer = unverändert; Haken = Verschlüsselung aus |
| Anmelde-Sperre: Dauer der Sperre (Tage) | Anmelde-Sperre | 1 bis 3650 (Standard 30) |
| Anmelde-Sperre: kurze Sperren bis zur Aufnahme | Anmelde-Sperre | 1 bis 20 (Standard 3) |
| Anmelde-Sperre: Zeitfenster (Stunden) | Anmelde-Sperre | 1 bis 168 (Standard 24) |
| Festplatte: Warnung ab (Prozent belegt) | Überwachung und Läufe | 0 (aus) oder 1 bis 99 (Standard 80); nur sichtbar mit dem Modul „Erreichbarkeitsprüfung“ |
| Festplatte: dringend ab (Prozent belegt) | Überwachung und Läufe | 0 (aus) oder 1 bis 99, muss über der Warnschwelle liegen (Standard 90); nur sichtbar mit dem Modul „Erreichbarkeitsprüfung“ |
| Festplatte: mindestens frei vor einem Lauf (MiB) | Überwachung und Läufe | 0 (nicht prüfen) oder 1 bis 1048576 (Standard 500) |
| Angreiferliste: Aufbewahrung (Tage nach der letzten Sperre) | Überwachung und Läufe | 0 (fail2ban und Mailcow nicht abfragen) oder 1 bis 3650 (Standard 90); nur sichtbar mit dem Modul „Erreichbarkeitsprüfung“ |
| Upload: Haken, Art des Ziels (SFTP oder WebDAV) | Datensicherung | Es ist immer ein Ziel aktiv; die Felder der anderen Art bleiben gespeichert |
| Upload per SFTP: Server, Port, Benutzer, Zielordner, Fingerabdruck, Passwort | Datensicherung | Server: Name oder IPv4-Adresse; Zielordner mit „/“ am Anfang absolut, sonst ab dem Heimordner; Fingerabdruck `SHA256:…` (Pflicht); Passwort leer = SSH-Schlüssel des Servers |
| Upload per WebDAV: Adresse des Zielordners, Benutzer, Passwort | Datensicherung | Nur `https://`, ohne Benutzerangabe, Abfrage und „..“, höchstens 300 Zeichen; Benutzer ohne Doppelpunkt; Passwort bis 200 Zeichen (leer = unverändert) |
| Module (fünf Haken) | Module | an oder aus, wirkt sofort |
| SMTP-Server | E-Mail | Name oder IP-Adresse ohne Port (Buchstaben, Ziffern, Punkt, Minus, Unterstrich) |
| Port | E-Mail | 1 bis 65535 (Standard 587) |
| Verschlüsselung | E-Mail | STARTTLS (Standard), SSL/TLS oder keine |
| Benutzer, Passwort | E-Mail | leer = keine Anmeldung am Server; Passwort leer = unverändert, Haken = entfernen |
| Absender | E-Mail | eine E-Mail-Adresse |
| Zusammenfassung, Wochentage, Uhrzeit | E-Mail | aus, an oder an mit Wochenbericht; Wochentage frei wählbar (mindestens einer); Uhrzeit HH:MM |
| Läufe löschen nach (Tage) | Aufbewahrung | 0 (nie) bis 3650 |
| Mindestens behalten je Host | Aufbewahrung | 0 bis 1000 |

- Geänderte Werte sind mit „geändert“ markiert, daneben steht der Datei-Wert. „Auf Datei-Werte zurücksetzen“ verwirft alle Änderungen, außer dem Backup-Passwort (es gibt keinen Datei-Wert dafür, und die Sicherungen würden sonst stillschweigend unverschlüsselt) und den E-Mail-Angaben (SMTP-Server, Zugangsdaten, Absender, Zusammenfassung; auch dafür gibt es keinen Datei-Wert). Das Backup-Passwort gibt es nur im Web-UI, nicht in der Konfigurationsdatei. Es liegt im Klartext in der Tabelle `app_settings`.
- Passwörter werden nie angezeigt. Ein leeres Feld lässt den Wert unverändert, ein Haken entfernt ihn. Im Dienst-Log stehen nur die Namen der geänderten Einstellungen, nie die Werte. Die Kanäle für Meldungen (ntfy, Webhook), die Auswahl der Meldungen und die Ruhezeiten stellt jeder Benutzer unter „Mein Konto → Meldungen an mich“ ein (siehe [Benutzerhandbuch](benutzerhandbuch.md#benachrichtigungen)); die früheren gemeinsamen Einstellungen `ntfy_url`, `webhook_url` und `notify_language` gelten nicht mehr.
- Die Tests stehen unter dem Formular und gehören zum jeweiligen Reiter: Unter „E-Mail“ „Zusammenfassung jetzt senden“ (die Testnachricht gibt es unter „Mein Konto“), unter „Datensicherung“ „SFTP-Zugang testen“ oder „WebDAV-Zugang testen“ (nur mit eingerichtetem Ziel), die anderen Reiter haben keine. „Mailserver prüfen“ steht im Bereich „E-Mail“ selbst. „Auf Datei-Werte zurücksetzen“ gilt für alle Reiter und erscheint auf jedem, sobald es eine Änderung gibt.
- Das Modul `notifications` hat Vorrang: ist es aus, wird auch bei eingetragenem Kanal nichts gesendet.

### Aufbewahrung der Archive (gestaffelt)

Nach jeder Sicherung löscht der Dienst die Archive, die nach drei Zahlen nicht mehr bleiben müssen (Einstellungen → Datensicherung):

- **Neueste Archive** (Standard 7, mindestens 1): bleiben immer.
- **Dazu je Woche** (Standard 4): von jeder der letzten Wochen, in denen es ein Archiv gibt, bleibt das neueste. Die laufende Woche zählt mit. Wochen ohne Archiv werden übersprungen, „4 Wochen“ heißt also die vier letzten Wochen mit Archiv. Es gelten ISO-Wochen (Montag bis Sonntag).
- **Dazu je Monat** (Standard 6): ebenso für Kalendermonate.

Die drei Gründe haben Kennzeichen: **T** (täglich, gehört zu den neuesten), **W** (wöchentlich) und **M** (monatlich), in Blau, Grün und Gelb. Sie stehen neben den drei Zahlen in den Einstellungen (lokal und am Ziel) und in der Spalte „Behalten als“ der Liste unter Verwaltung → Datensicherung. Ein Archiv kann mehrere Kennzeichen haben (das neueste ist meist T, W und M zugleich); ohne Kennzeichen („–“) wird es beim nächsten Aufräumen gelöscht. Sie werden aus den Dateinamen berechnet, nichts davon ist gespeichert. Lokale Archive zählen nach den lokalen Zahlen, Archive, die nur am Ziel liegen (nach „Ziel abfragen“), nach den Zahlen des Ziels; ist „Alte Archive am Ziel löschen“ aus, steht dort „bleibt“.

Beispiel: Wird täglich gesichert, bleiben mit 7, 4 und 6 die 7 neuesten Archive, dazu das letzte Archiv jeder der drei Wochen davor (meist der Sonntag) und das letzte Archiv jedes der fünf Monate davor, zusammen rund 15 Archive für ein halbes Jahr. 0 bei Wochen oder Monaten schaltet die Stufe ab; mit „7, 0, 0“ bleibt es bei den 7 neuesten wie bisher. Ausgewertet wird das Datum im Dateinamen (`upgrader-backup-JJJJMMTT-HHMMSS`). Andere Dateien im Ordner werden nie gelöscht. Für das Ziel (SFTP oder WebDAV) gelten eigene Zahlen (siehe unten).

### Upload der Datensicherung (SFTP oder WebDAV)

Mit dem Haken „Archive nach jeder Sicherung hochladen“ (Einstellungen → Datensicherung) kopiert der Dienst jedes neue Archiv auf einen anderen Server, damit es nicht nur auf dem eigenen liegt. Das gilt für die automatische Sicherung und genauso für „Jetzt sichern“ auf der Seite Datensicherung: Auch dort wird nach dem Anlegen hochgeladen und, wenn eingestellt, am Ziel aufgeräumt. Schlägt der Upload von Hand fehl, steht der Grund direkt auf der Seite (das Archiv liegt dann nur lokal), bei der automatischen Sicherung kommt zusätzlich eine Benachrichtigung.

- **Art des Ziels:** SFTP (SSH-Server) oder WebDAV (https, zum Beispiel Nextcloud). Es ist immer eines aktiv, die Angaben der anderen Art bleiben gespeichert. Alles weitere in dieser Liste gilt für beide Arten, außer wo „SFTP“ oder „WebDAV“ davorsteht.
- **WebDAV:** Adresse des Zielordners (bei Nextcloud `https://cloud.example.org/remote.php/dav/files/BENUTZER/Ordner/`), Benutzer und Passwort, bei Nextcloud ein **App-Passwort** (Einstellungen → Sicherheit) statt des Kontopassworts. Der Ordner muss schon existieren (der Dienst legt keine Ordner an). Nur `https`: Das Zertifikat des Servers wird immer geprüft (es gibt keinen Schalter dafür, ein selbst signiertes Zertifikat gilt als Fehler), und Weiterleitungen werden nicht verfolgt, damit das Passwort nie an eine andere Adresse geht; antwortet der Server mit einer Weiterleitung, steht im Fehler, dass die Adresse nicht stimmt. Die Anmeldung ist HTTP Basic. „WebDAV-Zugang testen“ lädt `upgrader-test.txt` hoch und löscht sie wieder; klappt nur das Löschen nicht, meldet der Test das und der Upload gilt trotzdem als in Ordnung. Fehlermeldungen: 401 Anmeldung abgelehnt, 403 keine Rechte, 404 oder 409 Ordner fehlt, 507 kein Speicherplatz.
- **Nur verschlüsselt:** Es werden nur Archive mit der Endung `.tar.gz.age` hochgeladen, denn ein Archiv enthält den privaten SSH-Schlüssel. Ohne Backup-Passwort gibt es einen Fehler im Audit-Log und eine Benachrichtigung.
- **SFTP, Fingerabdruck ist Pflicht:** Der Dienst prüft den Schlüssel des Zielservers und lädt nichts an einen anderen Server hoch. Den Fingerabdruck holt der Knopf „Fingerabdruck vom Server holen“ (Server und Port vorher eintragen): Der Dienst fragt den Server selbst nach seinen Schlüsseln (`ssh-keyscan`, `ssh-keygen -l`), zeigt alle Fingerabdrücke und trägt den ersten ein (ED25519, wenn es ihn gibt). Gespeichert wird erst mit „Speichern“. Das entspricht der Rückfrage beim ersten SSH-Kontakt: Der Dienst vertraut dem, was der Server in diesem Moment liefert. Wer sicher gehen will, vergleicht den Wert mit dem Ergebnis von `ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub` auf dem Zielserver. Von Hand geht es auch: `ssh-keyscan -p 22 backup.example.org | ssh-keygen -lf -`, Zeile mit `SHA256:…` eintragen.
- **SFTP, Anmeldung:** Mit Passwort, oder ohne Passwort mit dem SSH-Schlüssel des Servers (Verwaltung → SSH-Schlüssel); dessen öffentlichen Teil trägst du beim Zielserver ein.
- **SFTP, Zielordner:** Mit „/“ am Anfang absolut, sonst ab dem Heimordner des Benutzers, fehlende Ordner werden angelegt.
- **Alte Archive am Ziel löschen:** Mit dem Haken „Alte Archive am Ziel löschen“ räumt der Dienst nach jedem erfolgreichen Upload auf, nach der [gestaffelten Aufbewahrung](#aufbewahrung-der-archive-gestaffelt) mit eigenen Zahlen für das Ziel (Standard 7, 4, 6). Ohne den Haken (Standard) wird am Ziel nie etwas gelöscht. Es werden nur Dateien gelöscht, die genau wie die Archive des Dienstes heißen; andere Dateien im Zielordner bleiben. Steht das eben hochgeladene Archiv nicht in der Liste des Ziels, wird nichts gelöscht. Darf der Benutzer am Ziel nicht löschen, bleibt der Upload gültig, der Fehler steht im Audit-Log und löst eine Benachrichtigung aus. „SFTP-Zugang testen“ und „WebDAV-Zugang testen“ zeigen, wie viele Archive im Ordner liegen und wie viele beim nächsten Upload gelöscht würden. Das Löschen läuft über `curl` (bei SFTP der Befehl `rm`, bei WebDAV die Anfrage DELETE); gegen einen echten SFTP-Server ist es nicht getestet, WebDAV lief gegen einen lokalen Testserver.
- **Testen und von Hand:** Der Knopf „SFTP-Zugang testen“ oder „WebDAV-Zugang testen“ (je nach Art des Ziels) lädt die Datei `upgrader-test.txt` hoch. Der Knopf „Ziel abfragen“ auf der Seite Datensicherung listet den Zielordner und zeigt in der Liste für jedes Archiv, ob es lokal, am Ziel oder an beiden Orten liegt. Auf der Seite Datensicherung gibt es je verschlüsseltem Archiv den Knopf „Hochladen“ (für ein älteres Archiv; er räumt am Ziel nicht auf, das geschieht nur nach einer neuen Sicherung). Erfolg und Fehler stehen im Audit-Log, bei der automatischen Sicherung löst ein Fehler auch eine Benachrichtigung aus.
- **Grenzen:** Nur IPv4-Adressen und Namen als Server (keine IPv6-Adressen in eckigen Klammern), auch bei WebDAV. Der Upload nutzt das Programm `curl` mit SFTP- und https-Unterstützung (im Docker-Image und in Debian enthalten). Die Zugangsdaten gehen über die Standardeingabe an `curl`. Die Angaben zum Ziel gibt es nur im Web-UI und bleiben beim „Auf Datei-Werte zurücksetzen“ erhalten.

### E-Mail

Der Versand läuft über das Programm `curl` (SMTP), es braucht keine zusätzliche Bibliothek, aber `curl` auf dem Server (im Docker-Image vorhanden). Die SMTP-Daten und die Adresse des Web-UI gibt es nur im Web-UI („Einstellungen → E-Mail“), nicht in der Konfigurationsdatei. Das Passwort liegt im Klartext in der Tabelle `app_settings` (wie das Backup-Passwort), es geht über die Standardeingabe an `curl` und steht nie in der Prozessliste.

- **Empfänger:** Jeder Benutzer entscheidet unter „Mein Konto → E-Mails“ selbst, ob er Meldungen und die Zusammenfassung bekommt. Dafür braucht sein Konto eine E-Mail-Adresse, die er selbst unter „Mein Konto“ einträgt (ein Administrator kann es auch unter „Benutzer“). Die Empfängerliste wird nach jeder Änderung und jede Minute aus der Benutzertabelle neu gelesen.
- **Adresse des Web-UI:** Das Feld „Adresse dieses Web-UI“ (z. B. `https://upgrader.example.org`, nur Schema, Rechnername und Port, ohne Pfad) steht in den Links der Mails (Adresse bestätigen, Passwort zurücksetzen, Mailserver prüfen). Die Eingabe wird geprüft und kleingeschrieben gespeichert (`app_settings`, Schlüssel `public_url`), ohne Neustart wirksam, und bleibt beim „Auf Datei-Werte zurücksetzen“ erhalten. Sie wird absichtlich nie aus einer Anfrage abgeleitet: Ein gefälschter `Host`-Kopf könnte sonst Links auf fremde Seiten in die Mails bringen. Eine Adresse mit `http://` (außer für `localhost`) zeigt eine Warnung, weil die Links dann auf eine unverschlüsselte Seite führen. Ohne Adresse gehen keine Mails mit Links.
- **Mailserver prüfen:** Der Knopf „Mailserver prüfen“ steht im Bereich „E-Mail“ beim Eintrag „Mailserver“ (Reiter „E-Mail“, nur mit eingeschaltetem Modul „Benachrichtigungen“ und eingetragenem SMTP-Server). Ist der Mailserver geprüft („✓ geprüft“), blendet das Programm ihn aus; er erscheint wieder, sobald sich die SMTP-Angaben ändern. Er sendet eine Prüfmail mit Link an die Adresse des angemeldeten Administrators. Klickt er dort auf „Mailserver ist in Ordnung“, merkt sich das Programm einen Fingerabdruck der SMTP-Angaben (Server, Port, Verschlüsselung, Benutzer, Passwort, Absender und Adresse des Web-UI; nur ein Hash) in `app_settings` (`state_smtp_verified`, bleibt beim „Auf Datei-Werte zurücksetzen“ erhalten). Jede Änderung an diesen Angaben macht den Fingerabdruck ungültig. Nur bei gültiger Prüfung und eingetragener Adresse des Web-UI gelten: Meldungen und Zusammenfassung nur an **bestätigte** Adressen, Bestätigungsmails für Adressen, „Passwort vergessen“ und die Anmeldung per Adresse nur mit bestätigter Adresse. Vorher gilt alles wie vor 0.4.2.
- **Hinweis an die frühere Adresse:** Ändert oder entfernt jemand die Adresse eines Kontos (der Benutzer selbst unter „Mein Konto“ oder ein Administrator unter „Benutzer“), geht eine Mail an die **bisherige** Adresse (Betreff „Die E-Mail-Adresse deines Kontos wurde geändert“, mit alter und neuer Adresse und dem Urheber). Voraussetzungen: Die Prüfung läuft, und die bisherige Adresse war bestätigt (an eine unbestätigte, vielleicht vertippte oder fremde Adresse geht nichts). Der Versand läuft im Hintergrund: Ist das Postfach weg und lehnt der Server die Adresse ab, gilt die Änderung trotzdem, der Benutzer sieht keinen Fehler, und das Audit-Log zeigt „Hinweis an frühere Adresse fehlgeschlagen“ (Erfolg: „…gesendet“). Eine spätere Unzustellbarkeitsmeldung des Servers landet im Postfach des Absenders.
- **Wiederholung bei Fehlern:** Meldungen, die planmäßige Zusammenfassung und die Mails zu Konten (Bestätigung, Passwort zurücksetzen, Hinweis bei Adressänderung) werden bei einem **vorübergehenden** Fehler des Mailservers noch zweimal versucht, nach 10 und nach 60 Sekunden. Als vorübergehend gelten: Server nicht erreichbar, Name nicht aufgelöst, Zeitüberschreitung, Verbindungsabbruch und die SMTP-Antworten 421, 450, 451, 452 und 454. Nicht wiederholt werden dauerhafte Fehler wie ein unbekannter oder abgelehnter Empfänger (5xx) oder eine falsche Anmeldung; sie erscheinen sofort. Auch alles, was ein Benutzer von Hand auslöst (Testnachricht, „Zusammenfassung jetzt senden“, „Mailserver prüfen“, „Bestätigung senden“), wird nur einmal versucht, damit der Fehler sofort erscheint. Nach den Wiederholungen nennt der Fehler im Log und im Audit-Log „(nach 3 Versuchen)“. Es gibt weiterhin keine Warteschlange über einen Neustart hinweg.
- **Meldungen:** dieselben wie bei ntfy und Webhook (fehlgeschlagener Lauf, nötiger Neustart, Ausfall und Wiederkehr, fehlgeschlagene Sicherung), als dritter Kanal; wer sie bekommt, stellt jeder Benutzer unter „Mein Konto“ ein (Haken „Meldungen“, dazu Auswahl der Arten und Ruhezeiten). Betreff: „[Server Upgrader] …“. Die Nachricht geht an jeden Empfänger einzeln.
- **Zusammenfassung:** ein Bericht über alle aktiven Hosts (erreichbar, ausstehende Linux- und Docker-Updates, Neustart nötig, letzter Lauf fehlgeschlagen, mit einer Zeile je Host mit Handlungsbedarf). An den gewählten Wochentagen ab der eingestellten Uhrzeit (innerhalb einer Stunde), höchstens einmal je Tag. War der Dienst länger aus, entfällt die Zusammenfassung dieses Tages. Alte Einstellungen aus 0.2.0 („täglich“, „wöchentlich“) werden beim Laden zu „an“ mit allen Tagen bzw. Montag. „Zusammenfassung jetzt senden“ schickt sie sofort. Mit der Auswahl **„An, mit Wochenbericht“** (`summary_mode` = `report`) hängt die Mail des ersten gewählten Wochentags die Auswertung der letzten 7 Tage an: Läufe und Erfolgsquote, häufigste Fehlerursachen, aktualisierte Pakete und Images, Hosts mit Erreichbarkeit unter 100 %, eingespielte und noch offene Sicherheitsupdates sowie Hosts mit nötigem Neustart. Die Zahlen kommen aus den Läufen und der Verlaufstabelle `history`, ohne Messwerte lässt der Bericht den Abschnitt weg.
- **Verschlüsselung:** STARTTLS (Port 587) oder SSL/TLS (Port 465). Ohne Verschlüsselung (Port 25) gehen Nachrichten und das Passwort im Klartext über das Netz, nur in vertrauenswürdigen Netzen verwenden.
- **Fehlersuche:** „Testnachricht senden“ (unter „Mein Konto → Meldungen an mich“) zeigt den Fehler von `curl` auf der Seite (zum Beispiel falsches Passwort oder Server nicht erreichbar). Der Absender muss beim Server erlaubt sein.

## Sprachen und Sprachdateien

Die Texte des Programms (Web-UI, E-Mails, Benachrichtigungen, Fehlertexte der API, das Audit-Log in der Anzeige) stehen in Sprachdateien. Deutsch ist die Originalsprache und steckt im Programm, English, Français und Español sind eingebaut. Welche Sprache jemand sieht, steht unter „Mein Konto“ (siehe [Benutzerhandbuch](benutzerhandbuch.md#sprachen)).

**Eigene Sprachdateien.** Beim Start liest der Dienst alle Dateien `*.po` aus dem Ordner `lang` neben der Datenbank (im Docker-Image `/data/lang`, wenn die Datenbank in `/data` liegt; anderer Ort: `lang_dir` in der Konfigurationsdatei). Der Ordner muss nicht existieren. Eine Datei dort

- **fügt eine Sprache hinzu**, wenn ihr Code neu ist (z. B. `it.po` für Italienisch): Sie erscheint nach einem Neustart in der Auswahl unter „Mein Konto“ und bei den Benachrichtigungen.
- **ergänzt oder überschreibt** eine eingebaute Sprache, wenn sie deren Code trägt (`fr.po`, `en.po`, `es.po`). Das geht auch mit `de.po`: So lassen sich einzelne deutsche Texte ändern.

Der Code steht in der Kopfzeile `Language`, ohne sie gilt der Dateiname. Er besteht aus zwei oder drei Buchstaben, optional mit Bindestrich und Zusatz (`it`, `pt-br`, `en-gb`); Großbuchstaben werden klein, ein anderer Code lässt die Datei unberücksichtigt (Meldung im Log). Eine Datei darf höchstens 4 MiB groß sein. Zeilen, die sich nicht lesen lassen, meldet der Dienst im Log, der Rest der Datei gilt trotzdem.

**Neue Sprache hinzufügen:**

1. Die Vorlage `lang/vorlage.pot` aus diesem Repository (Ordner `lang`) nach `<Code>.po` in den Ordner `lang` kopieren, zum Beispiel `it.po`.
2. In der Kopfzeile `Language` (der Code, z. B. `it`) und `Language-Name` (der Name in der Auswahl, in der Sprache selbst, z. B. `Italiano`) eintragen, bei Bedarf `Decimal-Separator` (`,` oder `.`, das Dezimalzeichen für Zahlen).
3. Jede `msgstr`-Zeile übersetzen. `msgid` ist der deutsche Originaltext und darf nicht geändert werden, denn er ist der Schlüssel.
4. Den Dienst neu starten. Die Sprache steht dann in der Auswahl.

**Format.** Die Dateien sind PO-Dateien, wie sie auch gettext und Werkzeuge wie Poedit lesen, mit einer Teilmenge: `msgid` und `msgstr` (mehrzeilig möglich), die Ersatzdarstellungen `\n`, `\t`, `\"` und `\\`, Kommentare mit `#`. Einträge mit `msgctxt` oder Mehrzahlformen und als `fuzzy` markierte Einträge werden nicht genutzt. Was nicht übersetzt ist (leeres `msgstr`) oder fehlt, erscheint auf Deutsch.

- **Werte** stehen als `{0}`, `{1}` … im Text (zum Beispiel `{0} Hosts in {1}`) und müssen in der Übersetzung wieder vorkommen, die Reihenfolge darf wechseln (`{1} : {0} hôtes`).
- **HTML:** Einige Texte enthalten Auszeichnungen wie `<strong>…</strong>`, `<code>…</code>` oder Links. Sie müssen in der Übersetzung an passender Stelle stehen. Erlaubt sind nur harmlose Tags (`a`, `abbr`, `b`, `br`, `code`, `em`, `i`, `kbd`, `mark`, `small`, `span`, `strong`, `sub`, `sup`, `u` mit den Attributen `class`, `href`, `title`); alles andere zeigt das Programm als Text, Skripte und Ereignisse gibt es nie. Alle anderen Texte werden als reiner Text ausgegeben.
- **Leerraum** am Anfang und Ende und Zeilenumbrüche (`\n`) bleiben wie im Original, sie gehören zum Text.
- **Sprachcode `de`:** Eine Datei `de.po` ersetzt einzelne deutsche Texte; was sie nicht nennt, bleibt unverändert.

**Was nicht übersetzt wird:** das Log des Dienstes, die Ausgaben der Befehle in den Läufen, die Kommandozeile, die Messwerte für Prometheus, das Änderungsprotokoll samt Release Notes und die Namen von Konfigurationsschlüsseln und Modulen.


## Module

Funktionen lassen sich in der Datei einzeln abschalten (Standard: alle an):

    modules:
      monitoring: true
      docker: true
      mailcow: false
      notifications: true
      two_factor: true
      api: true
      backup: true
      fail2ban: true

Ein ausgeschaltetes Modul läuft nicht im Hintergrund (z. B. keine Erreichbarkeitsprüfung), sein Bereich verschwindet aus Übersicht, Hostliste, Hostformular, Verlauf, Läufe-Liste und Info-Fenster (Anzeigen, Knöpfe und Filter, siehe Tabelle), und die zugehörigen Läufe sind gesperrt. Die Einstellungen der Hosts bleiben gespeichert und gelten wieder, sobald das Modul an ist. Beim Start steht im Log, welche Module aktiv sind. Ein ausgeschaltetes Modul blendet auch seine Einstellungen aus (`notifications`: die Abschnitte „Benachrichtigung“ und „E-Mail“, die Testknöpfe und „Mein Konto → E-Mails“; `monitoring`: die „Erreichbarkeitsprüfung“; `backup`: der Reiter „Datensicherung“ samt Upload-Test und der Menüpunkt „Datensicherung“; `api`: der Menüpunkt „API-Zugänge“). Die Seiten selbst bleiben über ihre Adresse erreichbar, mit einem Hinweis: Archive lassen sich dann weiter herunterladen und wiederherstellen, API-Zugänge widerrufen. Die gespeicherten Werte bleiben in der Datenbank und stehen nach dem Einschalten wieder zur Verfügung. Die Datei liefert den Standard. Unter „Einstellungen → Module“ lassen sich die Module im Betrieb ein- und ausschalten, das wirkt sofort und ohne Neustart und überschreibt den Datei-Wert (mit „geändert“ markiert, „Auf Datei-Werte zurücksetzen“ nimmt es zurück). Eine Änderung in der Datei braucht einen Neustart.

| Modul | Wirkung, wenn aus |
|---|---|
| `monitoring` | keine Erreichbarkeitsprüfung, kein Alarm. Weg sind auch die Anzeige der Erreichbarkeit auf Karten und in der Hostliste, die Kachel „Nicht erreichbar“, die Karten „Erreichbarkeit“ und „Antwortzeit“ im Verlauf und die Zahlen dazu in der Zusammenfassungs-E-Mail. Auch die Auslastung der Hosts (Marken auf den Karten, Abschnitt im Info-Fenster, `load` in der API, `upgrader_host_load_*` in `/metrics`) hängt an diesem Modul: Sie wird bei der Erreichbarkeitsprüfung gelesen |
| `docker` | keine Docker-Compose-Updates. Weg sind auch die Zeilen „Docker-Compose-Update“ und „Images“, die Kachel „Docker-Updates“, die Knöpfe „Docker-Updates starten“ und „Docker-Compose-Update jetzt“, der Abschnitt im Hostformular, die Karte „Geladene Docker-Images“ im Verlauf, der Filter „Docker-Compose-Update“ in der Läufe-Liste, die Docker-Teile des Info-Fensters und die Docker-Zeilen der Zusammenfassungs-E-Mail |
| `mailcow` | keine Mailcow-Updates. Weg sind auch die Zeilen „Mailcow-Update“ und „Mailcow: …“, die Knöpfe „Mailcow-Updates starten“ und „Mailcow-Update jetzt“, der Abschnitt im Hostformular, der Filter „Mailcow-Update“ in der Läufe-Liste, die Mailcow-Teile des Info-Fensters und der Hinweis in der Zusammenfassungs-E-Mail |
| `notifications` | es wird nichts gesendet (ntfy, Webhook, E-Mail, auch keine Zusammenfassung) |
| `two_factor` | neue Zwei-Faktor-Anmeldungen lassen sich nicht einrichten. Wer sie schon hat, bleibt geschützt und kann sie ausschalten |
| `api` | die REST-API unter `/api/v1` antwortet auf jede Anfrage mit 404 und dem Fehler `api_disabled`, auch mit gültigem Token. Die Zugänge bleiben gespeichert, die Seite „API-Zugänge“ zeigt einen Hinweis |
| `backup` | keine automatische und keine manuelle Sicherung, kein Upload zum Ziel (der Knopf „Jetzt sichern“ entfällt). Vorhandene Archive lassen sich weiter herunterladen und wiederherstellen, damit man sich nie aussperrt. Die Werte unter „Einstellungen → Datensicherung“ bleiben gespeichert |
| `fail2ban` | keine Abfrage von fail2ban und der Mailcow-Sperrliste, die Reiter „Angreifer“, „Listen für Firewalls“, „Abfrage der Hosts“ und „fail2ban“ (Dienst-Erkennung und Einrichtung) fehlen (die Adresse antwortet mit „nicht gefunden“; der Menüpunkt „Sicherheit“ bleibt für Administratoren wegen der Anmelde-Sperre), der Abschnitt „Sperrliste von Mailcow“ im Hostformular und die Einstellung „Angreiferliste“ verschwinden, und die Listen für Firewalls (`/feed/…`) werden nicht ausgeliefert. Die gesammelten Einträge, die Listen und die gespeicherten Mailcow-Adressen bleiben erhalten und gelten nach dem Einschalten wieder. Die Abfrage läuft zusammen mit der Erreichbarkeitsprüfung, braucht also auch das Modul `monitoring` |

Die Prüfung auf ausstehende Updates ist kein Modul, sie läuft immer.

## Erreichbarkeitsprüfung

Der Dienst prüft alle aktiven Hosts im eingestellten Abstand per SSH (Standard 300 Sekunden, mindestens 30, 0 = aus). Nach zwei fehlgeschlagenen Prüfungen in Folge gilt ein Host als nicht erreichbar: er erscheint rot, und es geht eine Benachrichtigung raus. Kommt er zurück, gibt es eine zweite („wieder erreichbar“). Übersprungen werden Hosts mit laufendem Job, Hosts im 10-Minuten-Fenster nach einem Neustart und pausierte Hosts. Eine Änderung des Abstands im Web-UI gilt ab dem nächsten Durchlauf.

## Aufbewahrung der Läufe

Der Dienst löscht alte Läufe selbst, damit die Datenbank nicht unbegrenzt wächst. Beim Start, danach einmal täglich und nach jeder Änderung der Einstellung werden beendete Läufe entfernt, die älter als `retention_days` sind. Nie gelöscht werden:

- die neuesten `retention_min_runs` Läufe jedes Hosts,
- der letzte beendete Lauf je Host und Art (apt, compose, mailcow, reboot), damit das Info-Fenster nie leer wird,
- Läufe, die noch laufen.

Wurde etwas gelöscht, gibt `VACUUM` den Platz an das Dateisystem zurück, und eine Zeile im Dienst-Log nennt die Zahl. Mit `retention_days: 0` bleibt alles erhalten.

## Prüfung auf ausstehende Updates

Das Intervall von 6 Stunden ist fest eingebaut und noch keine Einstellung. Die Funktion selbst ist im [Benutzerhandbuch](benutzerhandbuch.md#ausstehende-updates) beschrieben.
