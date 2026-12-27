# Benutzerhandbuch

## Anmeldung

Die Anmeldung läuft mit Benutzername oder E-Mail-Adresse und Passwort.

- Benutzernamen dürfen Groß- und Kleinbuchstaben enthalten und behalten ihre Schreibweise. Bei der Anmeldung und der Eindeutigkeit zählt die Schreibweise nicht: „Anna“, „anna“ und „ANNA“ sind dasselbe Konto. Das Passwort unterscheidet dagegen streng zwischen Groß- und Kleinschreibung.
- Die E-Mail-Adresse ist optional. Jeder trägt sie selbst unter „Mein Konto“ ein, Administratoren auch beim Anlegen oder Bearbeiten eines Benutzers. Sie ist eindeutig. Solange der Mailserver nicht geprüft ist (siehe „E-Mail-Adresse bestätigen und Passwort vergessen“), gilt sie wie bisher und es gehen keine Bestätigungsmails raus. Ist er geprüft, gilt eine Adresse erst als Anmeldename und für Meldungen, wenn der Benutzer sie bestätigt hat (grüner Haken „✓ verifiziert“).
- Auf der Anmeldeseite steht „Passwort vergessen?“, sobald der Mailserver geprüft ist. Es kommt ein Link per Mail (eine Stunde gültig, nur einmal), mit dem du ein neues Passwort festlegst. Das geht für alle Rollen, aber nur mit bestätigter Adresse. Die Zwei-Faktor-Anmeldung bleibt dabei bestehen: sie lässt sich nie per Mail zurücksetzen (das kann ein Administrator, oder du nutzt einen Wiederherstellungscode).
- Nach 5 Fehlversuchen für ein Konto (Name und E-Mail zählen zusammen) oder 20 pro IP-Adresse ist die Anmeldung 10 Minuten gesperrt. Fällt eine Adresse so mehrfach auf (Standard: dreimal in 24 Stunden), kommt sie für 30 Tage auf die Sperrliste (siehe „Gesperrte Adressen“; die Werte sind einstellbar) und sieht nur noch „Diese Adresse ist gesperrt“.
- Die Anmeldeseite erscheint in der Sprache deines Browsers (Kopf `Accept-Language`), wenn es sie gibt, sonst auf Deutsch. Nach der Anmeldung gilt die Sprache aus „Mein Konto“, siehe „Sprachen“.
- Hat das Konto Zwei-Faktor aktiviert, folgt nach dem Passwort die Eingabe des Codes (siehe unten).

## Übersicht

Die Startseite zeigt oben Kacheln: Hosts, Letzter Lauf erfolgreich, Mit Fehler, Läuft gerade, Nicht erreichbar, Updates (oben Linux-Updates, unten Docker-Updates) und Neustart nötig. Darunter steht eine Karte je Host. Die Seite aktualisiert sich automatisch, solange der Tab sichtbar ist (alle 5 Sekunden). Der Server schickt dabei nur dann neue Karten, wenn sich etwas geändert hat.

Eine Hostkarte zeigt:

- den Status des letzten Laufs und die Erreichbarkeit („Erreichbar seit …“, rot bei Ausfall),
- darunter kleine Marken mit der **Auslastung** des Hosts: „Last 0,40“, „RAM 25 %“ und „Platte 61 % (/)“ (die vollste Festplatte). Gelb und rot zeigen, wenn es eng wird (siehe unten). Beim Darüberfahren stehen die Einzelheiten da, bei der Festplatte alle Platten,
- die Update-Arten mit Zeitplan („Linux-Update“ für apt, „Docker-Compose-Update“, „Mailcow-Update“). Compose und Mailcow erscheinen nur, wenn sie auf dem Host vorhanden und aktiviert sind,
- die ausstehenden apt-Updates, siehe unten,
- Knöpfe: **Linux-Updates starten** (nur wenn apt-Updates anstehen), **Docker-Updates starten** (nur wenn Images mit neuer Version gefunden wurden), **Mailcow-Updates starten** (nur wenn Mailcow ein Update hat, mit Rückfrage), **Info**, **Prüfen**, **Neustart** (grün, mit Rückfrage), **Pausieren** (je nach Rolle). Die Update-Knöpfe starten den jeweiligen Lauf sofort und bringen dich zum gefilterten Dashboard zurück. Sie erscheinen nur für Operatoren und Administratoren und nur bei Hosts, die nicht pausiert sind.

### Gruppen

Hosts lassen sich in Gruppen gliedern (z. B. „Hetzner“, „Heimnetz“). Ein Host liegt in höchstens einer Gruppe, sonst steht er unter „Ohne Gruppe“. Gruppen legst du unter „Verwaltung → Gruppen“ an, benennst sie um, ordnest sie mit den Pfeilen ▲ ▼ (die Reihenfolge gilt in Hostliste, Übersicht und Auswahlfeldern; neue Gruppen kommen ans Ende) oder löschst sie (die Hosts bleiben dabei erhalten). Solange es keine Gruppe gibt, ändert sich nichts an den Ansichten.

- **Hostliste:** Die Tabelle ist nach Gruppen geteilt. Einen Host legst du per Ziehen der Zeile auf eine andere Gruppe oder über das Auswahlfeld in der Zeile in eine Gruppe (das Auswahlfeld geht auch auf Touch-Geräten). Im Host-Formular gibt es das Feld „Gruppe“.
- **Übersicht:** Die Hostkarten stehen unter den Gruppennamen. Ein Klick auf den Pfeil klappt eine Gruppe ein oder aus (das merkt sich der Browser). Die Leiste „Gruppe“ filtert auf eine Gruppe und lässt sich mit Schlagwort und Zustand kombinieren (`/?group=3`, 0 steht für „Ohne Gruppe“). Das Anordnen per Ziehen gilt innerhalb einer Gruppe. Wer Hosts bearbeiten darf, zieht eine Karte auch auf eine andere Gruppe und legt den Host damit dorthin; solange kein Filter gilt, bleiben dafür auch leere Gruppen sichtbar („Ohne Gruppe“ nimmt den Host wieder aus seiner Gruppe). Die Zahl neben dem Gruppennamen zieht sofort nach, die Reihenfolge der Karten in der Zielgruppe wird für dich gespeichert.
- Über der Hostliste und der Übersicht gibt es „Alle einklappen“ und „Alle ausklappen“.
- Bearbeiten dürfen Gruppen alle mit Rolle Administrator oder Bearbeiter wie bei den Hosts (wer Hosts ändern darf).

### Schlagwörter, Filter und eigene Anordnung

- **Schlagwörter:** Im Hostformular (Abschnitt „Verbindung“) trägst du beliebig viele Schlagwörter ein, mit Komma getrennt, zum Beispiel „Produktion, Kunde A, Mail“. Erlaubt sind höchstens 12 je Host, je höchstens 30 Zeichen aus Buchstaben, Ziffern, Leerzeichen und `- _ . / + :`. Groß- und Kleinschreibung zählt nicht, doppelte fallen weg.
- **Filter:** Über den Hostkarten steht eine Leiste mit allen Schlagwörtern und der Zahl der Hosts. Ein Klick zeigt nur diese Hosts, die Kacheln oben zählen dann ebenfalls nur sie. „Alle“ hebt den Filter auf. Ein Klick auf ein Schlagwort einer Karte oder in der Hostliste filtert ebenso.
- **Nach Zustand filtern:** Die Kacheln oben sind Filter. Ein Klick auf „Linux-Updates“ oder „Docker-Updates“ (beide in einer Kachel), „Nicht erreichbar“, „Mit Fehler“, „Läuft gerade“, „Letzter Lauf erfolgreich“ oder „Neustart nötig“ zeigt nur die passenden Hosts, ein zweiter Klick auf dieselbe Kachel (oder auf „Hosts“) hebt das auf. Der Filter lässt sich mit einem Schlagwort kombinieren: Die Kacheln zählen dann innerhalb des Schlagworts, die Schlagwort-Leiste zählt innerhalb des Zustands. Beides steht in der Adresse (`/?tag=Mail&status=pending`), die Ansicht lässt sich also als Lesezeichen merken. Der Filter gilt nur für die Anzeige, die automatische Aktualisierung behält ihn bei.
- **Anordnen:** Hostkarten lassen sich mit der Maus ziehen (am Griff ⋮⋮ oder irgendwo auf der Karte) und an eine andere Stelle legen. Die Reihenfolge wird sofort gespeichert und gilt **nur für dich**, jeder Benutzer hat seine eigene. Neue Hosts erscheinen am Ende. Bei gesetztem Filter ordnest du nur die sichtbaren Hosts um, die anderen behalten ihre Plätze. Während des Ziehens pausiert die automatische Aktualisierung kurz.
- Auf Touch-Geräten (Handy, Tablet) zeigt jede Karte zwei Knöpfe „◀ Vor“ und „Zurück ▶“ und der Griff ⋮⋮ entfällt. Ein Tipp verschiebt die Karte um eine Stelle innerhalb ihrer Gruppe, gespeichert wird sofort. Auf dem Computer erscheinen die Knöpfe nicht, dort gilt das Ziehen mit der Maus.

### Vom Dashboard zum Host

Der Hostname auf der Karte ist ein Link zur Hostliste. Er springt zur Zeile des Hosts, klappt dessen Gruppe auf und hebt die Zeile kurz hervor. Den Link gibt es ab Rolle Operator (wer Läufe starten darf), für alle anderen ist der Name normaler Text.

### Ausstehende Updates

Die Zeile „Updates: 3 verfügbar, davon 1 Sicherheit“ zeigt, wie viele apt-Updates bereitstehen. Gelb heißt: es gibt welche, grün: alles aktuell. Ein Klick auf die Zeile (oder auf **Info**) öffnet eine Liste aller Pakete mit alter und neuer Version, Sicherheitsupdates stehen oben und sind markiert (gespeichert werden höchstens 200 Pakete je Host). Fährst du mit der Maus über die Zeile, siehst du den Zeitpunkt der Prüfung und die ersten 15 Paketnamen. Fehlt die Zeile, wurde der Host noch nicht geprüft.

**Docker-Images:** Hosts mit Docker und Compose bekommen darunter die Zeile „Images: 2 mit neuer Version“ (ohne die Container von Mailcow, die zählen beim Mailcow-Update). Das Tool vergleicht für jeden laufenden Compose-Container den Digest (die Prüfsumme) des lokalen Images mit dem, den die Registry für dasselbe Tag meldet (bei Docker Hub per HEAD-Anfrage mit curl, sonst `docker buildx imagetools inspect`). Es wird nichts geladen und nichts geändert. Ein Klick auf die Zeile zeigt die betroffenen Images mit Projekt, das Info-Fenster listet auch die Images, die sich nicht vergleichen ließen, mit Grund (auf einen Digest festgelegt, lokal gebaut oder ohne Registry-Digest, Registry hat nicht geantwortet). Geprüft wird zusammen mit den apt-Updates (alle 6 Stunden, Einstellung „Abstand der Update-Prüfung“), nach jedem Compose- und Mailcow-Lauf (damit „1 mit neuer Version“ nach dem Laden der Images nicht stehen bleibt) und mit dem Knopf „Prüfen“. Voraussetzung: `curl` auf dem Host (für Docker Hub) und das buildx-Plugin von Docker (`docker buildx version`, für andere Registries). Ein Docker-Konto ist nicht nötig: Docker Hub zählt HEAD-Anfragen nicht zur Anfragegrenze (anonym etwa 100 Abfragen je 6 Stunden und IP-Adresse), deshalb bleibt die Prüfung auch bei vielen Images und oft gedrücktem „Prüfen“ unter der Grenze. Meldet eine Registry trotzdem die Grenze, steht das im Info-Fenster, die nächste regelmäßige Prüfung (Standard alle 6 Stunden) holt es nach. Grenze: Ein Container, der noch mit einem alten Image läuft, obwohl das Tag lokal schon neu geladen wurde, zeigt „aktuell“.

Geprüft wird nur lesend (`apt list --upgradable`), es wird nichts installiert:

- regelmäßig für jeden aktiven Host mit apt, standardmäßig alle 6 Stunden (änderbar unter „Verwaltung → Einstellungen → Prüfung auf Updates“, 0 schaltet die regelmäßige Prüfung aus),
- nach jedem Linux-Update,
- sofort mit dem Knopf **Prüfen** (ab Rolle Operator).

Ist `sudo` für den Host eingerichtet, werden vorher die Paketlisten aufgefrischt. Ohne sudo gilt der Stand der letzten Aktualisierung, den Debian und Ubuntu meist täglich selbst erneuern. Docker-Images werden hier nicht geprüft.

### Auslastung der Hosts

Mit dem Modul „Erreichbarkeitsprüfung“ liest das Programm bei jeder Prüfung (Standard alle 5 Minuten) auch die Auslastung des Hosts, über dieselbe SSH-Verbindung: die **Last** der letzten 1, 5 und 15 Minuten mit der Zahl der Kerne, den **Arbeitsspeicher** (belegt = gesamt minus „verfügbar“, wie bei `free`) samt Swap und die **lokalen Festplatten** mit Größe, belegt und frei. Es gibt keinen Agenten auf dem Host und nichts mit `sudo`; gelesen werden nur `/proc/loadavg`, `/proc/cpuinfo`, `/proc/meminfo` und `df`.

- **Auf der Hostkarte** stehen drei Marken: Last (Wert der letzten 5 Minuten), RAM in Prozent und die vollste Festplatte mit ihrem Einhängepunkt. RAM und Festplatte werden gelb ab 75 % und rot ab 90 %. Bei der Last zählt der Wert je Kern: gelb ab 2, rot ab 4. Das Darüberfahren zeigt die Zahlen und wann gemessen wurde.
- **Im Info-Fenster** (Knopf „Info“) steht der Abschnitt „Auslastung“ mit Balken für Arbeitsspeicher, Swap und jede Festplatte.
- **Nur der letzte Stand:** Es gibt keinen Verlauf der Messwerte. Bei einem pausierten oder nicht erreichbaren Host fehlen die Marken (die Werte wären alt), das Info-Fenster zeigt den letzten Stand mit der Zeit der Messung.
- **Der Prozessor erscheint als Last, nicht als Prozent.** Ein Prozentwert bräuchte zwei Messungen im Abstand und würde jede Prüfung verlängern.
- **Festplatten:** Es zählen lokale Dateisysteme. Netzlaufwerke (NFS und ähnliche), tmpfs, Overlay (Docker-Container), Snap-Abbilder und die Pseudo-Dateisysteme des Kernels (zum Beispiel `efivarfs` unter `/sys/firmware/efi/efivars`, das klein ist und immer „fast voll“ aussieht) bleiben außen vor, mehrere Einhängepunkte desselben Dateisystems erscheinen einmal (mit dem kürzesten Pfad). `df` läuft mit einer Zeitgrenze von 5 Sekunden, damit ein hängendes Laufwerk die Prüfung nicht aufhält.
- **Die Erreichbarkeit hängt nicht daran:** Ein Host gilt als erreichbar, wenn die SSH-Verbindung zustande kommt. Lässt sich die Auslastung nicht lesen (zum Beispiel ohne `/proc`), bleibt der Host erreichbar, es gibt nur keine Marken.
- **Die Antwortzeit im Verlauf** misst jetzt die SSH-Anmeldung samt diesem kurzen Lesen; der Unterschied liegt bei wenigen Millisekunden.
- Dasselbe liefern die REST-API (`load` je Host) und `/metrics` (`upgrader_host_load_average`, `upgrader_host_memory_*`, `upgrader_host_filesystem_*`), siehe [API](api.md).

#### Festplatte fast voll: Meldung und Platzprüfung vor Läufen

Zwei Schwellen und ein Mindestplatz unter „Einstellungen → Überwachung und Läufe → Festplatte der Hosts“ (alle einstellbar, 0 = aus):

| Wert | Standard | Wirkung |
|---|---|---|
| Warnung ab | 80 % | Meldung der Art „Festplatte eines Hosts fast voll“, sobald die **vollste** Festplatte des Hosts die Schwelle erreicht |
| Dringend ab | 90 % | Zweite Meldung, bei ntfy mit hoher Priorität. Muss über der Warnschwelle liegen |
| Mindestens frei vor einem Lauf | 500 MiB | Ist weniger frei, startet der Lauf nicht |

- **Meldungen:** Es kommt eine Meldung beim Steigen auf Warnung und eine beim Steigen auf „dringend“. Fällt der Wert wieder auf **3 Prozentpunkte unter die Schwelle**, kommt „wieder in Ordnung“. Der Abstand verhindert, dass eine Platte, die um die Schwelle pendelt (Images laden, aufräumen), bei jeder Prüfung meldet. Von „dringend“ zurück auf „Warnung“ gibt es keine Meldung. Wer die Meldungen bekommt, stellt jeder Benutzer unter „Mein Konto → Meldungen an mich“ ein; sie unterliegen den Ruhezeiten wie die anderen Arten. Die Warnung kommt nur mit dem Modul „Erreichbarkeitsprüfung“, denn der Wert stammt aus dieser Prüfung. Liegt eine Platte beim ersten Messen nach dem Update auf 0.5.5 schon über der Schwelle, kommt einmal eine Meldung.
- **Platzprüfung vor Läufen:** Bevor ein Linux-, Docker-Compose- oder Mailcow-Lauf startet, liest das Programm den freien Platz auf dem Host noch einmal (nur lesend, ohne sudo). Bei **Linux-Updates** zählt der knappere Wert von `/var/cache/apt/archives` (heruntergeladene Pakete) und `/` (Entpacken), bei **Docker- und Mailcow-Läufen** `/var/lib/docker`, wenn es das Verzeichnis gibt (liegt Docker woanders, wird nichts geprüft). Liegt der freie Platz unter dem Mindestwert, startet der Lauf nicht: Er endet als „fehlgeschlagen“, im Protokoll steht, wie viel frei ist und was verlangt wird, und die Fehlermeldung geht an alle, die „Fehlgeschlagene Läufe“ bekommen. Liegt die Platte nur über der Warnschwelle, steht im Protokoll ein Hinweis, und der Lauf startet. Ist der Host nicht erreichbar oder lässt sich nichts lesen, startet der Lauf wie bisher; eine Prüfung, die nicht klappt, hält nie einen Lauf auf. Der Neustart wird nicht geprüft.
- **Farben auf den Karten** bleiben bei 75 % und 90 %, unabhängig von diesen Einstellungen (nur eine Lesehilfe). Die Schwellen bestimmen nur die Meldungen und die Platzprüfung.

### Info-Fenster

Bricht ein Linux-Update aus einem bekannten Grund ab (Pakete würden herabgestuft, apt gesperrt, dpkg unterbrochen, kein Speicherplatz, Abhängigkeiten nicht erfüllt), steht oben im Fenster ein roter Hinweis mit dem nächsten Schritt. Derselbe Satz steht am Anfang der Fehler-Benachrichtigung.

Der Knopf **Info** zeigt eine Zusammenfassung des jeweils letzten beendeten Laufs von apt, Docker Compose und Mailcow. Sie wird beim Öffnen aus dem gespeicherten Log berechnet, daher funktioniert sie auch für ältere Läufe.

- **apt:** aktualisierte Pakete mit alter und neuer Version, neu installierte, entfernte sowie übersprungene Pakete mit Grund (zurückgehalten oder stufenweise Verteilung).
- **Docker Compose:** aktualisierte und unveränderte Projekte, übersprungene Projekte mit Grund (Mailcow, ausgeschlossen, keine Compose-Datei), entfernte alte Images und freigegebener Platz, Fehler, und je Projekt die Images, die sich geändert haben („Rollback-Hilfe“, siehe unten).
- **Mailcow:** ob der Mailcow-Code aktuell war, neu geladene Images und wie viele bereits aktuell waren, gestartete Container, Warnungen von Docker Compose, Fehler.
- **Neustart:** die letzten Zeilen des Logs.

Von dort führt ein Link zum vollständigen Log.

### Verlauf

Auf jeder Hostkarte zeigt eine kleine Linie neben „Updates“, wie sich die Zahl der offenen Updates in den letzten 14 Tagen entwickelt hat (gelb: Updates offen, grün: alles aktuell). Darunter steht, seit wie vielen Tagen durchgehend Updates offen sind und ob der Trend steigt oder fällt; die Zeile erscheint nur, solange auf dem Host gerade Updates offen sind (sind Sicherheitsupdates offen, geht es um sie). Bei der Erreichbarkeit zeigt eine Leiste mit einem Feld je Tag, ob der Host erreichbar war (grün), ausgefallen ist (rot) oder keine Messung vorliegt (grau). Ein Klick auf die Linie öffnet die Seite **Verlauf** für diesen Host.

Die Seite „Verlauf“ (Menü oben, für alle Rollen) zeigt für 7 Tage, 30 Tage oder 1 Jahr, wahlweise für alle Hosts oder einen:

- **Offene Updates** je Host als Linien (bei einem einzelnen Host zusätzlich die Sicherheitsupdates; bei mehr als fünf Hosts zeigen die Diagramme „Offene Updates“ und „Antwortzeit“ nur die fünf mit den höchsten Werten, ein Hinweis nennt die Zahl der ausgeblendeten, oben lässt sich ein einzelner Host wählen),
- **Erreichbarkeit** als Tagesleiste mit Prozentwert,
- **Dauer der Linux-Updates** als Säulen; Läufe, die mehr als doppelt so lange dauerten wie üblich, sind gelb.

Weiter unten stehen die Statistiken:

- **Erfolgsquote der Läufe** je Woche, dazu eine Tabelle je Host (Läufe, erfolgreich, fehlgeschlagen, nicht erreichbar, Quote).
- **Warum Läufe scheitern:** die häufigsten Ursachen, erkannt aus dem gespeicherten Log. „Sonstiger Fehler“ heißt: keine bekannte Ursache.
- **Aktualisierte Pakete** und **geladene Docker-Images** je Woche (ab Einführung der Aufzeichnung).
- **Am häufigsten aktualisierte Linux-Pakete:** die 10 Pakete, die im gewählten Zeitraum in den meisten Linux-Updates aktualisiert wurden, mit Balken, Zahl der Hosts (bei „Alle Hosts“), letztem Update und letztem Versionswechsel. Neu installierte Pakete zählen nicht. Die Zahlen kommen aus den gespeicherten Logs der Läufe und reichen deshalb nur so weit zurück, wie die Läufe aufbewahrt werden (Einstellung „Läufe aufbewahren“, Standard 90 Tage).
- **Zeit bis zum Patch:** je Host, seit wann Sicherheitsupdates aktuell offen sind, wie viele im Zeitraum eingespielt wurden und wie lange das im Mittel und im Längsten dauerte. Gemessen wird zwischen zwei Update-Prüfungen, die Genauigkeit entspricht also dem Prüfabstand.
- **Neustart-Rückstand:** wie lange ein Host „Neustart erforderlich“ zeigte, bis er neu gestartet wurde.
- **Antwortzeit** der Erreichbarkeitsprüfung (Dauer der SSH-Anmeldung), Tagesdurchschnitt je Host.

Die Messwerte entstehen bei der Update-Prüfung (Standard alle 6 Stunden), der Image-Prüfung und der Erreichbarkeitsprüfung und bleiben ein Jahr erhalten. Sie beginnen mit der Version, die sie einführt, früher gibt es nichts. Nur die Laufdauer und die Rangliste der aktualisierten Pakete kommen aus den gespeicherten Läufen und reichen so weit zurück, wie diese aufbewahrt werden.

## Hosts

Unter „Hosts“ stehen alle Hosts mit Zeitplänen, letztem Lauf und Aktionen. Die Aktionen sind in zwei Zeilen geordnet: oben die Läufe („Linux-Update jetzt“, „Docker-Compose-Update jetzt“, „Mailcow-Update jetzt“, „Neustart“), unten die Verwaltung („Pausieren“, „Bearbeiten“, „Löschen“).

### Host anlegen oder bearbeiten

Administratoren legen Hosts auf der Seite „Hosts“ über „+ Neuer Host“ an (das Dashboard hat dafür keinen Knopf mehr). Das Formular hat diese Bereiche:

- **Verbindung:** Name, Adresse, Port, SSH-Benutzer, optional Schlüsseldatei (leer = Schlüssel des Servers), „sudo verwenden“ (Befehle laufen mit `sudo -n`).
- **apt:** ein/aus, Zeitplan, `full-upgrade` statt `upgrade` (darf Pakete entfernen), `autoremove`, bei geänderten Konfigurationsdateien die neue Version übernehmen statt der bestehenden (Standard: bestehende behalten). **Downgrades erlauben** hängt `--allow-downgrades` an `upgrade`/`full-upgrade`. Ohne die Option bricht apt ab, wenn eine Paketquelle eine ältere Version anbietet (Meldung „Packages were downgraded“). Einschalten nur, wenn die Herabstufung gewollt ist, etwa nach einem Wechsel der Paketquelle. Der Knopf **Host prüfen** im Bereich Verbindung ist hervorgehoben, weil man ihn beim Anlegen zuerst braucht.
- **Sprache der apt-Ausgabe:** Das Programm startet `apt-get` immer mit `LC_ALL=C`, das Log ist also auf jedem Host englisch, auch wenn der Host auf Deutsch eingestellt ist. Nur so kann das Info-Fenster die Pakete, die Zählzeile und die Hinweise bei Abbrüchen lesen. Die Variable steht vor `sudo`, die sudoers-Regeln für eingeschränkte Rechte bleiben deshalb unverändert. Deutsche Logs aus der Zeit davor wertet das Programm weiter aus (Pakete, Zählzeile, Statistik „Meist aktualisierte Pakete“); die Hinweise bei Abbrüchen und die Fehlerursachen im Verlauf kennen dort nur die englischen Meldungen. Ein erfolgreicher Lauf, dessen Log in einer anderen Sprache vorliegt (zum Beispiel Französisch aus der Zeit vor der Umstellung, oder weil `sudo` auf dem Host `LC_ALL` nicht weitergibt), zeigt im Info-Fenster den Hinweis „Das Log ist nicht englisch, die Zusammenfassung kann es nicht lesen“ statt „Keine Paketänderungen, alles war aktuell“. Die Pakete stehen dann im vollständigen Log. Bei fehlgeschlagenen Läufen erscheint der Hinweis nicht, dort zeigt der Status die Ursache.
- **Docker Compose:** ein/aus, Zeitplan, Projekte ausschließen (als Auswahl per Haken, die „Host prüfen“ lädt), alte Images entfernen, Container-Prüfung nach dem Update (siehe unten).
- **Mailcow:** ein/aus, Zeitplan, Installationspfad.

Der Knopf **„Host prüfen“** im Bereich Verbindung prüft in einem Zug, ob der Host erreichbar ist, ob Docker installiert ist, welche Compose-Projekte es gibt und ob Mailcow darauf läuft (Docker-Projekt mit „mailcow“ im Namen oder `/opt/mailcow-dockerized`). Die Projekte erscheinen als Auswahl unter „Projekte ausschließen“: Haken = wird aktualisiert, ohne Haken = ausgeschlossen, übernommen mit „Speichern“. Projekte von Mailcow sind nicht wählbar, sie laufen über den Mailcow-Updater. Die Bereiche Docker Compose und Mailcow erscheinen nur, wenn das Gefundene dazu passt. Wird kein Docker gefunden, bleiben beide ausgeblendet und Compose wird abgeschaltet. Ein gefundener Mailcow-Pfad wird eingetragen, sofern das Feld leer ist.

### Läufe nach Zeitplan nur bei Updates

Ein Lauf nach Zeitplan startet nur, wenn es etwas zu tun gibt. Kommt er an die Reihe (nach dem Wartungsfenster, dem freien Host und der Begrenzung der gleichzeitigen Läufe), prüft der Dienst kurz vorher frisch per SSH, so wie der Knopf „Prüfen“:

- **Linux-Update:** mindestens ein Paket ist aktualisierbar. Vor der Prüfung werden die Paketlisten aufgefrischt, mit sudo wie bisher, ohne sudo als root (sonst gilt der Stand der letzten Aktualisierung).
- **Docker-Compose-Update:** mindestens ein Image eines nicht ausgeschlossenen Projekts hat beim Anbieter eine neuere Version. Auf einen Digest festgelegte und lokal gebaute Images zählen nicht, denn ein `pull` bringt dort nie etwas Neues. Hat die Registry bei einem Image nicht geantwortet, läuft der Lauf trotzdem.
- **Mailcow-Update:** `./update.sh --check` meldet ein Update, oder ein Image der Mailcow-Container ist neuer (wie beim Knopf „Mailcow-Updates starten“).

Gibt es nichts zu tun, entsteht **kein Lauf**: Er steht weder unter „Läufe“ noch in der Zusammenfassung, es gibt keine Benachrichtigung. Die Hostkarte auf dem Dashboard zeigt aber das Ergebnis der Prüfung (z. B. „Alles aktuell“, die Uhrzeit steht im Tooltip), und der Dienst schreibt in sein Log „Lauf nach Zeitplan übersprungen“. Lässt sich nicht eindeutig prüfen (Host nicht erreichbar, Prüfung gescheitert), startet der Lauf wie bisher, damit ein Fehler gemeldet wird und kein Update liegen bleibt. Läufe von Hand („Jetzt ausführen“, die Knöpfe auf dem Dashboard), über die REST-API und der Neustart starten immer.

### Wartungsfenster und Reihenfolge

Im Hostformular legst du unter „Wartungsfenster und Reihenfolge“ fest, wann der Host **automatisch** aktualisiert werden darf: Beginn und Ende (z. B. 02:00 bis 05:00) und die Wochentage (keiner angehakt = jeder Tag). Liegt das Ende vor dem Beginn (22:00 bis 02:00), reicht das Fenster über Mitternacht, der Wochentag gehört zum Beginn. Beide Zeiten leer = jederzeit.

- Wird ein Zeitplan außerhalb des Fensters fällig, wartet der Lauf und startet, sobald das Fenster beginnt. Längstens wartet er 8 Tage, danach wird er verworfen. Wartende Läufe gehen verloren, wenn der Dienst neu startet.
- **Auf einem Host läuft immer nur ein Lauf auf einmal.** Läuft gerade ein anderer Job (zum Beispiel das Linux-Update, während Docker Compose fällig wird), wartet der zweite, bis der Host frei ist. Warten mehrere, gilt die Reihenfolge **Linux-Update, dann Docker-Compose-Update, dann Mailcow-Update**: Sind alle drei auf die gleiche Zeit eingestellt, startet zuerst das Linux-Update, danach (sobald es fertig ist, auch bei einem Fehler) das Compose-Update, zuletzt Mailcow. Ein Lauf von Hand („Jetzt ausführen“, „Linux-Updates starten“ und so weiter) reiht sich nicht ein: Läuft auf dem Host schon etwas, kommt die Meldung „Auf diesem Host läuft bereits ein Lauf.“, und die regelmäßigen Prüfungen übergehen einen Host mit laufendem Job.
- **Priorität** (1 bis 999, Standard 100): Wenn mehrere Läufe warten, kommt die kleinere Zahl zuerst, bei gleicher Zahl nach Hostname. Unter „Einstellungen → Automatische Läufe“ begrenzt „Gleichzeitige Läufe“, wie viele Hosts zugleich arbeiten. Mit 1 kommen die Hosts nacheinander dran, etwa erst der Datenbankserver (Priorität 10), dann die Anwendungsserver (Priorität 20). Standard 0 = unbegrenzt wie bisher.
- „Jetzt ausführen“ von Hand ignoriert Fenster und Begrenzung und zählt bei der Begrenzung nicht mit. Die Priorität wartet nicht auf den Ausgang eines anderen Hosts: schlägt ein Lauf fehl, folgen die anderen trotzdem.
- Die Hostliste zeigt das Fenster neben den eingestellten Zeitplänen. Auf den Hostkarten des Dashboards steht dagegen die Zeit, zu der der Lauf wirklich startet: Wird ein Zeitplan außerhalb des Fensters fällig, zeigt die Karte den Beginn des Fensters („Montags um 02:00“ statt „Sonntags um 03:00“), bei wechselnden Zeiten den „Nächsten Start“. Der Tooltip nennt den eingestellten Zeitplan.

Zeitpläne wählst du bequem aus (täglich, wöchentlich, monatlich, nie oder eigener Cron-Ausdruck mit 5 Feldern). Sie gelten in der Uhrzeit des Rechners, auf dem der Dienst läuft. Verpasste Läufe (Dienst war aus) werden nicht nachgeholt, Läufe außerhalb des Wartungsfensters warten dagegen auf das Fenster.

### Container-Prüfung nach dem Update

Ist im Hostformular „nach Compose- und Mailcow-Updates die Container prüfen“ angehakt (Standard), wartet der Dienst nach jedem Compose-Projekt und nach dem Mailcow-Update 10 Sekunden und prüft dann alle Container des Projekts. Als Fehler gelten:

- Container im Neustart-Loop oder mit Zustand `dead`,
- Container mit Zustand `unhealthy` (wenn das Image eine Gesundheitsprüfung hat),
- beendete Container mit Exit-Code ungleich 0 (Container, die sich mit Exit-Code 0 beenden, etwa Einmal-Aufgaben, sind in Ordnung).

Im Log erscheint der Schritt als „Container prüfen (nach 10 Sekunden)“ und endet bei Erfolg mit „Alle Container in Ordnung.“. Findet die Prüfung etwas, steht je Problem eine Zeile „Fehler: Container … “ im Log und im Info-Fenster, der Lauf gilt als fehlgeschlagen, und es geht die übliche Fehler-Benachrichtigung raus. Die Prüfung ist eine Momentaufnahme: ein Container, der erst nach Minuten abstürzt oder dessen Gesundheitsprüfung erst später fehlschlägt, fällt nicht auf. Sehr alte Compose-Versionen, die das Ausgabeformat nicht kennen, werden ohne Fehler übergangen.

### Rollback-Hilfe

Compose-Updates haben keinen automatischen Rollback und es gibt keinen Knopf dafür: Hat ein neues Image Daten umgestellt (zum Beispiel eine Datenbank), richtet ein Zurückrollen nur Schaden an. Damit du im Fall der Fälle nicht suchen musst, schreibt der Lauf auf, was sich geändert hat. Vor und nach dem Update jedes Projekts liest er, welche Images im Projekt laufen. Hat sich eines geändert, steht im Log des Laufs ein Abschnitt „Rollback-Hilfe für Projekt …“ mit:

- jedem geänderten Image als „Name  alte Nummer → neue Nummer“,
- den Befehlen, mit denen du von Hand zurückgehst: das alte Image wieder unter seinem Namen bereitstellen (`docker tag …`, falls es noch auf dem Host liegt, sonst `docker pull …@sha256:…` und `docker tag …`) und das Projekt ohne neues Laden starten (`docker compose … up -d --pull never`),
- zwei Hinweisen: Ist „Alte Images entfernen“ an, ist das alte Image nach dem Lauf gelöscht, dann hilft nur der Digest aus der Registry. Und: Rollback geht nur, solange das neue Image keine Daten umgestellt hat, sonst braucht es eine Sicherung der Daten.

Das Tool führt diese Befehle nie selbst aus. Im Info-Fenster des Hosts steht beim letzten Compose-Lauf die Liste der geänderten Images, mit Link auf das vollständige Log. Ausgenommen ist das Projekt, in dem server-upgrader selbst läuft. Lokal gebaute Images haben keinen Digest, für sie gibt es nur den Weg über das alte Image auf dem Host. Läufe von vor Version 0.4.0 haben keinen Abschnitt.

### Der Server, auf dem server-upgrader selbst läuft

Läuft das Tool als Compose-Projekt auf einem der Hosts, darf es sich bei einem Compose-Update nicht mitten im Lauf neu starten. Trage dafür im Host-Formular (Bereich Docker-Compose-Update) bei **„Hier läuft server-upgrader“** den Compose-Projektnamen des Tools ein (meist der Ordnername, z. B. `server-upgrader`, sichtbar mit `docker compose ls`). Für dieses Projekt gilt dann: Es wird als letztes bearbeitet, das neue Image wird geladen (ein Image, das in keiner Registry liegt, weil es lokal gebaut oder per `docker load` eingespielt wurde, ist kein Fehler, dann gilt das vorhandene), und der Lauf endet erfolgreich mit dem Hinweis „server-upgrader startet in 20 Sekunden neu“. Danach startet sich das Tool per abgekoppeltem Befehl (`docker compose up -d`) neu und ist kurz nicht erreichbar. Die Version, die das Update ausführt, löst den Neustart aus: Hat sie den Fehler noch, bei dem der Neustart still ausblieb (behoben nach 0.3.2, siehe Änderungsprotokoll), startest du das Projekt dieses eine Mal von Hand auf dem Host neu (`docker compose -f <Compose-Datei> up -d`, das neue Image ist schon geladen). Eine Container-Prüfung gibt es für dieses Projekt nicht, ob es wieder oben ist, siehst du an der Seite. Es kann nur einen eigenen Server geben: Ist ein Host so festgelegt, verschwindet das Feld bei allen anderen Hosts (und ein Speichern mit Projektname wird abgelehnt). Soll ein anderer Host der eigene Server werden, leere das Feld zuerst beim bisherigen. **Neustart des eigenen Servers:** Die Rückfrage warnt, dass das Tool mit neu startet. Der Dienst merkt sich vorher die Start-ID und den Kernel. Nach dem Start vergleicht er sie, schließt den Lauf mit „Neustart bestätigt“ als erfolgreich ab und setzt den Neustart-Hinweis zurück. Hat die Maschine keine neue Start-ID (zum Beispiel nur der Container wurde beendet), bleibt der Lauf ein Abbruch. Läuft der Dienst nicht per Docker auf demselben Host, gilt das nicht.

### Mailcow

Mailcow ist eine eigene Update-Art mit eigenem Zeitplan und eigenem Knopf. Das Mailcow-Projekt wird von den normalen Compose-Updates übersprungen und läuft über `./update.sh --force`. Laut Mailcow-Dokumentation ist `--force` „unattended, but unsupported“: Rückfragen, auch zu Major-Updates, entfallen. Vor automatischen Mailcow-Updates sollte ein Backup laufen.

**Knopf nur bei Update:** Auf den Dashboard-Karten erscheint „Mailcow-Updates starten“ nur, wenn Mailcow ein Update hat. Als Update zählt zweierlei: `./update.sh --check` meldet eine neue Mailcow-Version (nur lesend: es fragt bei GitHub nach dem neuesten Stand und vergleicht ihn mit dem installierten, es ändert nichts), oder mindestens ein Image der Mailcow-Container hat beim Anbieter eine neuere Version. Die Prüfung läuft im Abstand der Update-Prüfung (Standard 6 Stunden), nach jedem Mailcow-Lauf und mit dem Knopf „Prüfen“ der Hostkarte. Der Stand steht auf der Karte in der Zeile „Mailcow: …“ („Update verfügbar“, bei neuen Images mit Zahl wie „Update verfügbar (2 neue Images)“, „Aktuell“, „Noch nicht geprüft“). Ein Klick auf die Zeile zeigt im Info-Fenster die betroffenen Images. Schlägt die Prüfung fehl (zum Beispiel GitHub nicht erreichbar oder `update.sh` ohne Rechte), steht dort „Prüfung fehlgeschlagen“, der Grund erscheint beim Darüberfahren, im Info-Fenster (die Zeile ist dann anklickbar) und im Log des Dienstes. Der Knopf richtet sich weiter nach dem letzten bekannten Stand: ein früheres Ergebnis von `update.sh --check` und neue Images der Mailcow-Container zählen auch dann. Die Images der Mailcow-Container zählen nur hier, nicht bei „Docker-Updates“: Der Docker-Lauf überspringt das Mailcow-Projekt, die neuen Images lädt erst das Mailcow-Update. Welche Container zu Mailcow gehören, entscheidet der Projektname (enthält „mailcow“), und nur wenn beim Host ein Mailcow-Pfad eingetragen ist. Images von Mailcow, die sich nicht vergleichen ließen, erscheinen nirgends; dort entscheidet `update.sh --check`. Den Zeitplan für Mailcow-Updates und „Mailcow jetzt“ in der Hostliste ändert das nicht.

### Neustart

Operatoren und Administratoren sehen den Knopf „Neustart“ (mit Rückfrage). **Solange auf dem Host ein Lauf läuft** (Linux-Update, Docker-Compose-Update, Mailcow-Update oder ein anderer Neustart), ist der Knopf grau und gesperrt; der Tooltip sagt, was läuft („Gesperrt: Linux-Update läuft.“). Das Dashboard lädt alle 5 Sekunden nach, der Knopf wird von allein wieder frei, sobald der Lauf fertig ist. Dasselbe gilt für „Linux-Updates starten“, „Docker-Updates starten“, „Mailcow-Updates starten“ und „Prüfen“ auf dem Dashboard und für „Linux-Update jetzt“, „Docker-Compose-Update jetzt“ und „Mailcow-Update jetzt“ auf der Seite „Hosts“. Ein Neustart wird also nie eingereiht oder verzögert, damit er nicht unbemerkt zu einer anderen Zeit auslöst. Der Server lehnt einen Neustart bei laufendem Lauf zusätzlich selbst ab („Auf diesem Host läuft bereits ein Lauf.“), falls jemand eine ältere Seite offen hat. Der Neustart läuft als eigener Lauf und erscheint im Protokoll. Der Befehl ist schlicht `reboot` (mit `sudo -n`, wenn „Befehle mit sudo ausführen“ an ist, vorher prüft ein Test, ob sudo ohne Passwort geht). Dass der Host dabei die SSH-Verbindung trennt, ist normal und kein Fehler. Der Lauf liest vorher die Start-ID des Hosts (`/proc/sys/kernel/random/boot_id`, sie ändert sich bei jedem Start) und wartet nach dem Auslösen, bis der Host wieder antwortet. Der Lauf gilt nur dann als erfolgreich, wenn der Host mit einer **neuen Start-ID** zurück ist; im Log steht „Neustart bestätigt“ mit Wartezeit und Kernel (bei einem Kernelwechsel auch der alte). Läuft der Host nach vier Minuten noch mit derselben Start-ID, endet der Lauf mit Fehler („Der Neustart hat nicht stattgefunden“), meist fehlen dann Rechte (sudo, Benutzer). Kommt er nach zehn Minuten nicht zurück, endet er ebenfalls mit Fehler. „Neustart erforderlich“ wird nur nach einem bestätigten Neustart zurückgesetzt. Der Monitor meldet den Host während der Wartezeit nicht als ausgefallen. Wer den Neustart ausgelöst hat, steht im Dienst-Log.

### Neustart-Hinweis

Nach einem erfolgreichen Linux-Update wird geprüft, ob ein Neustart nötig ist: Ubuntu legt dafür `/var/run/reboot-required` an, Debian nicht. Deshalb gilt auch ein neuerer installierter Kernel in `/boot` als Neustart-Grund (Vergleich mit `uname -r`). Ist ein Neustart nötig, zeigt der Host „Neustart erforderlich“, und es geht einmalig eine Benachrichtigung raus (nicht bei jedem Lauf erneut). Hast du den Server direkt am Gerät oder per Konsole neu gestartet, löschst du den Hinweis von Hand: auf der Hostkarte in der Übersicht und in der Hostliste mit „Erledigt“ oder im Host-Formular (Host bearbeiten) mit „Neustart-Hinweis zurücksetzen“. Dabei wird nichts auf dem Server ausgeführt, der Vorgang steht im Audit-Log. Nach einem Neustart über den Knopf wird er automatisch zurückgesetzt, oder der nächste apt-Lauf setzt ihn zurück.

### Pausieren

Administratoren können einen Host pausieren. Er bekommt dann keine geplanten Updates, wird nicht auf Erreichbarkeit geprüft (kein Alarm), und manuelle Läufe und Neustarts sind gesperrt. Er erscheint abgeblendet mit „Pausiert“, seine Einstellungen bleiben erhalten.

## Läufe

Die Seite „Läufe“ listet die Läufe, neueste zuerst, 50 pro Seite. Mit „Ältere →“ und „← Neuere“ blätterst du, mit den Auswahlfeldern oben filterst du nach Host, Status, Art und Auslöser. Die Spalte „Ausgelöst“ zeigt, ob der Lauf vom Zeitplan kam („Zeitplan“), von einem Benutzer im Web-UI („von Hand · Name“) oder von der Kommandozeile gestartet wurde. Läufe von vor Version 0.4.0 zeigen „unbekannt“. Dasselbe steht auf der Seite des einzelnen Laufs. Die Liste aktualisiert sich automatisch und behält dabei Filter und Seite. Ein Klick auf die Nummer öffnet das vollständige Log, bei laufenden Läufen live. Das gespeicherte Log ist bereinigt: Farbcodes, Fortschrittsbalken, die Spinner-Zeilen von Docker Compose, Layer-Fortschritt beim Pull und wiederholte Statuszeilen fallen weg. Alte Läufe löscht der Dienst selbst (siehe [Konfiguration](konfiguration.md#aufbewahrung-der-läufe)).

## Rollen

| Rolle | Darf |
|---|---|
| Betrachter | Übersicht, Hosts und Läufe ansehen |
| Operator | wie Betrachter, dazu Updates sofort starten, auf Updates prüfen, neu starten, Neustart-Hinweise als erledigt markieren, eine Datensicherung anlegen („Verwaltung → Datensicherung“, nur der Knopf „Jetzt sichern“) und die Seite „Info“ ansehen |
| Administrator | alles, auch Hosts anlegen/ändern/löschen/pausieren, Benutzer verwalten, SSH-Schlüssel erzeugen, Einstellungen ändern |

Die Zugänge der [REST-API](api.md) haben dieselben Rechte: „Nur lesen“ wie der Betrachter, „Operator“ wie der Operator. Die Rechte werden bei jeder Anfrage auf dem Server geprüft, nicht nur durch ausgeblendete Knöpfe. Eine Rollenänderung gilt sofort. Der letzte Administrator kann weder gelöscht noch herabgestuft werden, und niemand löscht sich selbst.

## Benutzer (Administratoren)

Unter „Verwaltung → Benutzer“ legst du Benutzer an (Name, optional E-Mail, Passwort, Rolle), änderst Rollen und E-Mail-Adressen (die Liste zeigt neben der Adresse „✓ verifiziert“ oder „nicht bestätigt“, bei unbestätigter Adresse gibt es den Knopf „Bestätigung senden“), setzt Passwörter (der Benutzer wird überall abgemeldet), setzt Zwei-Faktor zurück und löschst Benutzer. Benutzernamen enthalten nur Buchstaben, Ziffern sowie `.`, `_` und `-`, höchstens 32 Zeichen, kein „@“.

## API-Zugänge (Administratoren)

Unter „Verwaltung → API-Zugänge“ legst du Zugänge für die [REST-API](api.md) an. Gib einen Namen, die Rolle („Nur lesen“ oder „Operator“, der wie ein Operator im Web-UI Läufe starten, auf Updates prüfen, neu starten, Neustart-Hinweise zurücksetzen, eine Datensicherung auslösen und die Info des Systems lesen darf; wiederherstellen kann nur ein Administrator im Web-UI) und die Gültigkeit (30 Tage, 90 Tage, 1 Jahr, unbegrenzt) an und klicke auf „Anlegen“. Das **Token steht nur einmal** auf der Seite danach: kopiere es sofort, es wird nicht noch einmal angezeigt (gespeichert ist nur ein Hash). Geht es verloren, widerrufst du den Zugang und legst einen neuen an. Die Liste zeigt je Zugang Rolle, Anlage, Ablauf („abgelaufen“ ist markiert) und die letzte Nutzung; „Widerrufen“ löscht den Zugang sofort. Das Anlegen und Widerrufen steht im Audit-Log, von der API gestartete Läufe zeigen in „Ausgelöst“ „API · Name“. Ist das Modul „REST-API“ ausgeschaltet, steht oben ein Hinweis (Einschalten unter „Einstellungen → Module“).

## Gesperrte Adressen (Administratoren)

Unter „Verwaltung → Gesperrte Adressen“ steht die Sperrliste. Eine Adresse kommt **automatisch** darauf, wenn sie innerhalb des Zeitfensters (Standard 24 Stunden) mehrfach (Standard: dreimal) durch die Sperre nach Fehlversuchen (10 Minuten, siehe „Anmeldung“) aufgefallen ist, bei der Anmeldung, beim Zwei-Faktor-Code oder mit ungültigen API-Tokens. Dann gilt sie als gesperrt, standardmäßig 30 Tage: Anmeldung, Zwei-Faktor, „Passwort vergessen“ und API antworten nur noch mit „Diese Adresse ist gesperrt“, auch bei richtigem Passwort. **Jeder weitere Versuch verlängert die Sperre** um die eingestellte Dauer ab diesem Versuch; wer aufhört, ist danach wieder frei. Bei IPv6 zählt das ganze /64-Netz.

Die Tabelle zeigt je Eintrag das Netz mit Länge (zum Beispiel `58.16.23.12/32`), ob er automatisch oder von Hand entstanden ist, seit wann, bis wann („bis zur Freigabe“ bei Einträgen von Hand), die Zahl der Versuche von dort und eine Notiz. Du kannst:

- **Einträge löschen** („Löschen“). Die Adresse kann sich danach sofort wieder anmelden.
- **Adressen oder Netze von Hand sperren.** Gib sie immer mit Subnetz an: `58.16.23.12/32` sperrt eine einzelne Adresse, `58.16.0.0/16` ein ganzes Netz (ohne Längenangabe gilt genau eine Adresse). Einträge von Hand laufen nicht ab. Nicht möglich sind nicht öffentliche Adressen, zu große Netze (kleiner als /8 bei IPv4, /32 bei IPv6) und alles, was die Adresse trifft, von der du gerade kommst.
- **Ausnahmen pflegen:** Adressen und Netze auf dieser Liste werden nie gesperrt, zum Beispiel das eigene Büro. Eine Ausnahme geht jeder Sperre vor, auch einer von Hand angelegten. Eine neue Ausnahme nimmt die Einträge heraus, die ganz darin liegen.

Nie automatisch gesperrt werden nicht öffentliche Adressen (Heimnetz, Docker-Netz, Loopback) und Adressen, von denen sich innerhalb der eingestellten Sperrdauer (Standard 30 Tage) jemand erfolgreich angemeldet hat.

**Die Werte einstellen:** Unter „Verwaltung → Einstellungen → Sperrliste“ legen Administratoren drei Zahlen fest: die **Dauer der Sperre** in Tagen (1 bis 3650, Standard 30), wie viele **kurze Sperren** bis zur Aufnahme nötig sind (1 bis 20, Standard 3; 1 heißt: schon beim ersten Mal) und das **Zeitfenster** in Stunden, in dem sie zählen (1 bis 168, Standard 24). Die Werte gelten sofort, aber nur für neue Sperren und Verlängerungen: Einträge, die schon auf der Liste stehen, behalten ihr Ende. Wer die Werte kleiner stellt, gibt also niemanden frei; dafür löschst du den Eintrag. „Auf Datei-Werte zurücksetzen“ stellt 30 / 3 / 24 wieder her. Einen Schalter zum Ausschalten der Liste gibt es nicht; für die mildeste Einstellung nimm 20 kurze Sperren bis zur Aufnahme. Hinter einem Reverse-Proxy braucht die Liste `trust_proxy: true` in der Konfiguration, sonst sieht das Programm nur die Adresse des Proxys. Alle Änderungen stehen im Audit-Log. Kommt niemand mehr hinein, nimmt `server-upgrader unblock ADRESSE` auf dem Server die Adresse von der Liste (mit Länge, zum Beispiel `58.16.0.0/16`, genau diesen Eintrag; ohne Länge alle Einträge, die die Adresse treffen).

## Angreifer (Administratoren)

Unter „Verwaltung → Angreifer“ steht die Angreiferliste: die Adressen, die `fail2ban` oder Mailcow auf deinen Hosts sperren. `fail2ban` vergisst eine Sperre, sobald die Sperrzeit vorbei ist (oft 10 Minuten bis eine Stunde). Das Programm fragt deshalb bei jeder Erreichbarkeitsprüfung (Standard alle 5 Minuten) per SSH ab, was gerade gesperrt ist, und führt darüber Buch. So entsteht eine eigene Liste, die viel weiter zurückreicht.

- **Was gelesen wird:** `fail2ban-client status` und `fail2ban-client status JAIL`, nur lesend. Das Programm sperrt oder entsperrt auf den Hosts nichts. Die Abfrage läuft über eine zweite SSH-Verbindung, auf den Hosts braucht der SSH-Benutzer dafür eine sudo-Regel (`UPG_F2B`, siehe [Eingeschränkte Rechte](eingeschraenkte-rechte.md)). Hosts ohne fail2ban oder ohne die Regel laufen normal weiter und werden nur etwa einmal in der Stunde wieder gefragt.
- **Mailcow:** Mailcow nutzt kein fail2ban, sondern den eigenen Container `netfilter-mailcow`. Seine Sperren lassen sich über die Sperrliste lesen, die Mailcow selbst anbietet: In Mailcow unter „Fail2ban parameters“ (Konfiguration → Konfiguration & Details → Konfiguration) „Manage Fail2Ban externally“ einschalten und die angezeigte Adresse kopieren (`https://mail.example.org/f2b-banlist?id=…`). Sie gehört beim Mailcow-Host ins Formular unter „Angreiferliste: Sperrliste von Mailcow“. Der Abschnitt erscheint nur, wenn für den Host ein Mailcow erkannt ist (der Mailcow-Pfad ist eingetragen, zum Beispiel nach „Host prüfen“); bei allen anderen Hosts bleibt er ausgeblendet. Nur Administratoren sehen das Feld. Das Programm liest die Adresse bei jeder Erreichbarkeitsprüfung (reiner Text, ein Netz je Zeile), ohne API-Schlüssel und ohne sudo-Regel, und trägt die Adressen mit dem Jail „mailcow“ ein. fail2ban und die Mailcow-Liste laufen nebeneinander: Ein Mailcow-Host wird zusätzlich über fail2ban abgefragt, wenn dort fail2ban läuft (sonst bleibt es dabei, dass nur Mailcow gelesen wird); die Tabelle unten zeigt dann zwei Zeilen für den Host. Nur einzelne Adressen (`/32`, `/128`) kommen in die Liste, größere Netze zählt die Tabelle unten als „übersprungen“. Die ID in der Adresse ist das einzige Geheimnis der Liste: Wer die Adresse hat, kann sie lesen. Sie liegt wie das SMTP-Passwort im Klartext in der Datenbank und in den Sicherungen, steht nie im Audit-Log, in Fehlermeldungen oder in der API. Mit dem Neu-laden-Symbol neben der Adresse in Mailcow erzeugst du eine neue ID; dann die neue Adresse eintragen.
- **Was in der Liste steht:** Je Adresse die Hosts und Jails, bei denen sie aufgefallen ist, die Zahl der Sperrungen (eine neue zählt, wenn die Adresse bei der Abfrage davor nicht gesperrt war), die erste und letzte Sperre und ob sie gerade gesperrt ist. „Mehrere Hosts“ markiert Adressen, die auf mindestens zwei Hosts aufgefallen sind.
- **Was nicht hineinkommt:** Nicht öffentliche Adressen (Heimnetz, Docker-Netz, Loopback) und Adressen auf der Ausnahmeliste unter „Gesperrte Adressen“.
- **Suchen und filtern:** Der Suchtext gilt für Adresse, Host und Jail. Der Filter zeigt nur Adressen auf mehreren Hosts oder nur die gerade gesperrten. Die Seite zeigt die 500 zuletzt gesperrten Adressen.
- **Textliste herunterladen:** Ein Netz je Zeile (IPv4 als `/32`, IPv6 als `/64`), zum Beispiel zum Einlesen in eine Firewall. Es gelten der Suchtext und der Filter der Seite; der Download steht im Audit-Log.
- **Listen für Firewalls:** Unter der Textliste legst du Listen an, die eine Firewall selbst abholt (siehe unten). Das Modul `fail2ban` (Einstellungen → Module) schaltet die Angreiferliste samt Abfrage und Listen im Ganzen ein oder aus.
- **Löschen:** „Löschen“ nimmt eine Adresse aus der Liste (sie kommt wieder, sobald fail2ban sie erneut sperrt), „Ganze Liste löschen“ leert sie.
- **Abfrage der Hosts:** Die Tabelle unten zeigt je Host den Stand der letzten Abfrage: Jails und gesperrte Adressen, „fail2ban ist nicht installiert“, „Keine Berechtigung“ (die sudo-Regel fehlt) oder ein Fehler. Sie füllt sich nach einem Neustart des Programms innerhalb weniger Minuten.

**Aufbewahrung:** Unter „Einstellungen → Überwachung und Läufe → Angreiferliste (fail2ban und Mailcow)“ steht, wie viele Tage eine Adresse nach ihrer letzten Sperre in der Liste bleibt (Standard 90, höchstens 3650). **0 schaltet die Abfrage aus**; vorhandene Einträge bleiben dann stehen, bis ein Administrator sie löscht. IP-Adressen sind personenbezogene Daten, wähle die Frist so kurz, wie sie dir nützt. Die Liste braucht das Modul „Erreichbarkeitsprüfung“.

### Listen für Firewalls einbinden

Eine **Liste für Firewalls** ist die Angreiferliste als Textliste unter einer geheimen Adresse (`https://upgrader.example.org/feed/fl_…`), die eine Firewall in einem festen Abstand selbst abholt. Das Programm schreibt nie in eine Firewall und kennt keine Zugangsdaten dazu.

**Anlegen:** Auf der Seite „Angreifer“ im Abschnitt „Listen für Firewalls“ unter „Neue Liste“ einen Namen vergeben und die Regeln wählen: Adressfamilie (IPv4, IPv6 oder beide), wie viele Tage die letzte Sperre höchstens zurückliegt (Standard 30, 0 = unbegrenzt), auf wie vielen Hosts die Adresse aufgefallen sein muss, die Höchstzahl der Einträge (Standard 10 000, höchstens 100 000; Firewalls haben Obergrenzen für Aliase, dann behält die Liste die zuletzt gesperrten) und ob nur gerade gesperrte Adressen hineinkommen. Es sind bis zu 20 Listen möglich, zum Beispiel eine für OPNsense und eine strengere für ein Gateway.

**Die Adresse steht nur einmal da:** Nach dem Anlegen zeigt die Seite die Adresse ein einziges Mal (mit „Kopieren“). In der Datenbank liegt nur ihr Hash. Ist die Adresse verloren, erzeugt „Neue Adresse“ eine neue; die alte gilt dann nicht mehr. „Löschen“ entfernt die Liste. Die volle Adresse mit `https://…` steht nur da, wenn unter „Einstellungen → E-Mail“ die „Adresse dieses Web-UI“ eingetragen ist; sonst zeigt die Seite nur den Pfad `/feed/fl_…`.

**Inhalt:** Eine Zeile je Netz, IPv4 als `/32`, IPv6 als `/64`, ohne Doppelte; Adressen der Ausnahmeliste und nicht öffentliche Adressen fehlen. Die Tabelle zeigt je Liste, wann sie zuletzt abgeholt wurde und wie viele Adressen sie dabei hatte. Anlegen, Löschen und neue Adresse stehen im Audit-Log, die einzelnen Abholungen nicht.

**OPNsense:**
1. Unter „Firewall → Aliase“ einen neuen Alias anlegen, Typ **URL Table (IPs)**, als Inhalt die Adresse der Liste. Der Alias holt die Datei in einem einstellbaren Abstand neu (Aktualisierungsfrequenz); sehr kurze Abstände werden von OPNsense nicht zuverlässig eingehalten, ein Abstand von einer Stunde oder mehr ist üblich.
2. Eine Regel anlegen (zum Beispiel unter „Firewall → Regeln → WAN“), die Verkehr **von** diesem Alias blockt, und sie über die Freigaben stellen.
3. Auf der Seite „Angreifer“ prüfen, ob die Liste abgeholt wurde („Zuletzt abgeholt“).

**UniFi:** UniFi Network holt nach unserem Kenntnisstand keine Liste von einer Adresse ab (geprüft bei der Entstehung dieser Seite; in einer neueren Version kann sich das geändert haben). Möglich ist ein Skript, das die Liste auf dem Gateway selbst abholt. Das folgende Beispiel ist **nicht auf einem UniFi-Gateway getestet**; es setzt voraus, dass auf dem Gateway `curl`, `ipset` und `iptables` verfügbar sind, behandelt nur IPv4, und Änderungen per SSH kann UniFi bei einem Update oder beim erneuten Anwenden der Einstellungen wieder überschreiben:

```sh
#!/bin/sh
# Holt die Liste und tauscht den ipset „upgrader_block“ in einem Zug aus.
URL="https://upgrader.example.org/feed/fl_…"   # die Adresse der Liste
SET=upgrader_block
NEW=${SET}_new
curl -fsS --max-time 30 "$URL" -o /tmp/upgrader-list.txt || exit 1
ipset create "$SET" hash:net -exist
ipset create "$NEW" hash:net -exist
ipset flush "$NEW"
grep -E '^[0-9]+\.[0-9]+\.[0-9]+\.[0-9]+/[0-9]+$' /tmp/upgrader-list.txt | while read -r net; do ipset add "$NEW" "$net" -exist; done
ipset swap "$NEW" "$SET"
ipset destroy "$NEW"
for chain in INPUT FORWARD; do
  iptables -C "$chain" -m set --match-set "$SET" src -j DROP 2>/dev/null || iptables -I "$chain" -m set --match-set "$SET" src -j DROP
done
```

Das Skript läuft zum Beispiel stündlich per Zeitplan auf dem Gateway. Die Adresse der Liste ist darin im Klartext: Skript nur für den Administrator lesbar ablegen.

**Zu beachten:** Wer die Adresse kennt, kann die Liste lesen, sie enthält aber nur Adressen, keine Zugangsdaten. Ein Reverse-Proxy schreibt die Adresse in sein Zugriffsprotokoll; das Protokoll gehört deshalb ebenso geschützt wie ein Passwort. Eine falsche Adresse und das ausgeschaltete Modul antworten gleich wie jede unbekannte Seite („nicht gefunden“).

## fail2ban auf den Hosts (Operatoren und Administratoren)

Unter „Verwaltung → fail2ban“ erkennt das Programm auf Knopfdruck („Dienste erkennen“, je Host), was auf einem Host läuft und welche Dienste `fail2ban` schon schützt. **Die Erkennung liest nur, auf den Hosts wird dabei nichts geändert.** Darunter richten Administratoren fail2ban ein: Jails einschalten, die Datei des Programms wieder entfernen und fail2ban installieren (siehe unten).

- **Was gelesen wird:** die laufenden Systemdienste (`systemctl list-units`, ohne sudo), die aktiven Jails (`fail2ban-client status`, Regel `UPG_F2B`), die Jails, die `/etc/fail2ban/jail.conf` kennt (eine Datei, die jeder lesen darf), und die laufenden Docker-Container mit Image und Protokolltreiber (`docker ps -q` und `docker inspect`, Regel `UPG_DOCKER`). `fail2ban-client` und `docker` laufen über `sudo -n`, wenn der Host es verlangt. **Die Erkennung braucht keine eigene sudo-Regel.** Fehlt eine der beiden Regeln, zeigt die Seite „keine Berechtigung“ für diesen Teil, die anderen Teile funktionieren weiter (siehe [Eingeschränkte Rechte](eingeschraenkte-rechte.md)).
- **Wie erkannt wird:** Das Programm kennt gut zwei Dutzend Dienste (SSH, nginx, Apache, Postfix, Dovecot, MariaDB und MySQL, Vaultwarden, Nextcloud, Mailcow, …) und die Jails, die fail2ban dafür mitbringt, und vergleicht damit die laufenden Systemdienste und die Docker-Container. Container erkennt es am Image (zum Beispiel `jc21/nginx-proxy-manager`), nicht am Namen. Ob ein Jail auf dem Host vorhanden ist, liest es aus dessen `jail.conf`.
- **Der Stand je Dienst:** „Geschützt“ (der Jail läuft). „Nicht geschützt“ (der Jail ist auf dem Host vorhanden und ausgeschaltet; oder der Dienst läuft im Container, dann braucht fail2ban dessen Protokoll als Datei auf dem Host; oder fail2ban bringt keinen Jail dafür mit, wie bei Vaultwarden und Nextcloud, dann braucht er einen eigenen Filter). „Kein Jail“ (diese Version von fail2ban kennt den Jail nicht), „fail2ban fehlt“, „Unbekannt“ (die Jails ließen sich nicht lesen) und „Eigener Schutz“ (Mailcow schützt sich mit seinem netfilter, siehe „Angreifer“). Was etwas zu tun gibt, steht oben; „Weitere aktive Jails“ nennt die Jails, die zu keinem erkannten Dienst gehören.
- **Container:** fail2ban liest Dateien oder das Journal, nicht die Ausgabe von Docker direkt. Die Tabelle nennt deshalb den Protokolltreiber des Containers (`json-file`, `journald`, …).
- **Wann erkannt wird:** nur auf Knopfdruck, nicht im Hintergrund. „Zuletzt erkannt“ zeigt den Stand; nach Änderungen auf dem Host „Neu erkennen“ drücken. Die Zuordnung zu den Jails wird bei jedem Aufruf der Seite neu berechnet. Das Ergebnis liegt je Host in der Datenbank.
- **Einrichten (nur Administratoren):** Unter der Tabelle eines Hosts, auf dem fail2ban läuft, stehen die Jails, die das Programm einschalten kann, mit Haken. Es sind nur Jails, die fail2ban selbst mitbringt (SSH, nginx, Apache, Postfix, Dovecot, MariaDB und MySQL, …); Vaultwarden und Nextcloud brauchen eigene Filter und gehören nicht dazu. Vorangekreuzt sind die Jails, die auf dem Host vorhanden und ausgeschaltet sind. Dazu gibt es vier Werte, die für die Jails der Datei des Programms gelten: Sperrdauer (`bantime`, zum Beispiel `1h` oder `-1` für immer), Beobachtungszeitraum (`findtime`), Fehlversuche (`maxretry`) und Ausnahmen (`ignoreip`: Adressen und Netze, die nie gesperrt werden; `127.0.0.1/8` und `::1` stehen immer dabei). Leer heißt: die Vorgabe von fail2ban. „So sieht die Datei aus“ zeigt, was geschrieben würde. **„Schreiben und neu laden“** speichert die Werte, schreibt die Datei, lässt fail2ban die Konfiguration prüfen, lädt es neu und kontrolliert, dass die Jails laufen. Geht ein Schritt schief, stellt das Programm den früheren Stand der Datei wieder her, lädt noch einmal neu und zeigt, was fail2ban gemeldet hat; dasselbe steht darunter als Stand der letzten Einrichtung. Ohne Haken schreibt es nichts und entfernt seine Datei, falls es sie gibt. Nach Erfolg erkennt das Programm den Host neu.
- **Die eine Datei:** Auf den Hosts ändert das Programm nur `/etc/fail2ban/jail.d/upgrader.local`. Sie beginnt mit der Marke `# Managed by server-upgrader` und enthält je Jail nur `enabled = true` und die Werte oben, nie `[DEFAULT]`. Eigene Jails, `jail.local` und alle anderen Dateien bleiben unberührt. Liegt dort schon eine Datei gleichen Namens ohne die Marke, schreibt das Programm nichts und meldet „fremde Datei“. Von Hand in die Datei geschriebenes geht beim nächsten Schreiben verloren; wer eigene Jails braucht, legt sie in eine andere Datei. „Datei entfernen“ löscht sie und lädt fail2ban neu (die Jails darin sind danach ausgeschaltet).
- **fail2ban installieren (nur Administratoren):** Findet die Erkennung auf einem Host kein fail2ban, steht dort der Knopf „fail2ban installieren“. Er ruft `apt-get update` und `apt-get install fail2ban` auf (Debian und Ubuntu), im Hintergrund; die Seite aktualisiert sich selbst, solange es läuft, und erkennt den Host danach neu. Anschließend schaltest du Jails ein. Das Debian-Paket schaltet `sshd` schon selbst ein.
- **Sudo-Regeln:** Das Einrichten braucht die Regel `UPG_F2B_W` (siehe [Eingeschränkte Rechte](eingeschraenkte-rechte.md)), das Installieren die vorhandene `UPG_APT`. **Die Regel `UPG_F2B_W` ist so mächtig wie `UPG_APT` und `UPG_DOCKER`:** Wer die Datei schreiben darf, kann fail2ban über eine eigene Aktion Befehle als root ausführen lassen. Wer das Einrichten nicht braucht, lässt sie weg; Erkennung und Angreiferliste laufen ohne sie weiter, die Seite meldet dann „Keine Berechtigung“. Jede Einrichtung, jedes Entfernen und jede Installation steht im Audit-Log.
- **Was es (noch) nicht gibt:** Jails für Vaultwarden und Nextcloud (eigene Filter) und für Dienste in Containern (deren Protokoll muss als Datei auf dem Host liegen). Firewalls holen ihre Listen unter „Angreifer“ ab; das Programm trägt nichts in Firewalls ein.
- **Wer:** Operatoren und Administratoren sehen die Seite und erkennen; Betrachter sehen sie nicht. Einrichten, Entfernen und Installieren dürfen nur Administratoren. Das Modul `fail2ban` (Einstellungen → Module) schaltet die Seite mit aus. Die Seite hat keine API-Endpunkte.

## Info (Operatoren und Administratoren)

Unter „Verwaltung → Info“ steht, welche Versionen im Einsatz sind und wie stark der Rechner gerade ausgelastet ist, nützlich für Fehlermeldungen und zum Nachsehen, womit das laufende Programm gebaut wurde:

- **Programm:** die Version und die Lizenz (Apache-2.0) von server-upgrader, die **Rust-Version**, mit der gebaut wurde (auf dem Server liegt kein Rust, darum hält das Programm sie beim Bauen fest), Zielplattform und Bauart (`release` oder `debug`), die eingebaute Version von htmx und der Zeitpunkt, seit dem der Dienst läuft.
- **Laufzeitumgebung:** Betriebssystem und Kernel, die Version von SQLite (der Datenbank) sowie von `ssh` und `curl` (dazu je eine Zeile „Debian-Paket“ mit der Paketversion von Debian, z. B. `8.14.1-2+deb13u7`: Debian behebt Sicherheitslücken in der alten Programmversion, der Stand der Korrekturen steht deshalb in der Paketversion und nicht in der Versionsnummer von curl). Das ist der Rechner, auf dem das Programm läuft. Im Docker-Betrieb stehen dort die Zeilen „Linux-System des Servers“ (z. B. Ubuntu 24.04), „Betriebssystem im Container“ (das Debian des Images) und der Kernel, der in jedem Fall der des Servers ist. Das Linux des Servers sieht das Programm aus dem Container nicht selbst. Es fragt es per SSH über den Host ab, bei dem das Feld „Hier läuft server-upgrader“ ausgefüllt ist (nur `cat /etc/os-release`), und zwar bei jeder Prüfung dieses Hosts, also regelmäßig, mit dem Knopf „Prüfen“ und nach einem apt-Lauf. Die Zeile „Abgefragt“ nennt Host und Zeitpunkt. Bis zur ersten Abfrage oder ohne diesen Host steht dort ein Hinweis. Schlägt eine Abfrage fehl, bleibt der letzte Wert stehen. Die Hosts, die es sonst verwaltet, sind hier nicht gemeint. Lässt sich ein Wert nicht ermitteln, steht dort „nicht ermittelt“.
- **Auslastung:** wie stark der Rechner, auf dem das Programm läuft, gerade belastet ist, mit Balken und Prozentwert: **Prozessor** (Anteil der Arbeit in den letzten Sekunden, dazu die Zahl der Kerne und die Last der letzten 1, 5 und 15 Minuten), **Arbeitsspeicher** (belegt ist alles außer dem, was Linux als „verfügbar“ meldet, wie bei `free`), die **Auslagerung** (Swap, nur wenn es sie gibt), der Speicher des Programms selbst und die **Festplatte**: `/` und, wenn sie auf einer anderen Platte liegt, der Ordner mit der Datenbank („Festplatte … (Datenbank)“). Gelb ab 75 %, rot ab 90 %. Der Abschnitt aktualisiert sich alle 5 Sekunden von selbst, ohne dass die Seite neu lädt. Gelesen wird nur auf dem Rechner des Programms (`/proc` und `df`), es wird nichts per SSH abgefragt. Im Docker-Betrieb sind es die Werte des Servers, nicht die Grenzen des Containers (ein Speicherlimit des Containers sieht das Programm hier nicht). Von den Hosts, die das Programm verwaltet, steht hier nichts. Dieselben Zahlen liefert die REST-API unter `load` in `GET /api/v1/info`.
- **Bibliotheken:** die Rust-Bibliotheken, die das Programm direkt einbindet, mit ihrer Version und ihrer **Lizenz**, und die Gesamtzahl aller Pakete. Die Lizenz ist die Angabe der Bibliothek selbst, das Programm liest sie beim Bauen aus deren Quellen („nicht ermittelt“ heißt: dort stand nichts oder die Quellen lagen beim Bauen woanders). Die Lizenztexte aller Pakete stehen im Docker-Image unter `/usr/share/doc/server-upgrader/` (`THIRD-PARTY-LICENSES.html`, `THIRD-PARTY-NOTICES.md`, `LICENSE`, `NOTICE`) und liegen jedem Release-Archiv bei.
- **Release Notes:** die Einträge der Version, die gerade läuft, aus dem Änderungsprotokoll, das im Programm steckt, dazu, falls vorhanden, was seit der letzten Veröffentlichung dazugekommen ist („Noch nicht veröffentlicht, im Programm enthalten“, so ist es bei einem Image, das aus dem Hauptzweig gebaut wurde). Jeder Abschnitt ist eingeklappt. Das Protokoll ist für Entwickler ausführlich geschrieben. Es braucht kein Netzwerk und passt immer zum Stand des Programms.

## Audit-Log (Administratoren)

Unter „Verwaltung → Audit-Log“ steht, wer wann was getan hat, neueste Einträge zuerst. Jeder Eintrag ist ein Satz, zum Beispiel „Docker Compose auf web1 gestartet“ oder „Host web1 geändert: Port: 22 → 2222“. Die Suche geht über Benutzer, Aktion, Ziel und Einzelheiten; mit „von“ und „bis“ schränkst du auf einen Zeitraum ein (ganze Tage). Erfasst werden:

- Datensicherungen (angelegt, fehlgeschlagen, heruntergeladen, hochgeladen, Wiederherstellung vorbereitet, wiederhergestellt, fehlgeschlagen) und gelöschte Archive: Wenn ein Aufräumen Archive löscht, steht ein einziger Eintrag da, lokal oder am SFTP-Ziel, mit der Aufbewahrungsregel als Grund und allen gelöschten Namen,
- Anmeldungen, Abmeldungen, fehlgeschlagene Anmeldungen und falsche Zwei-Faktor-Codes (die Anmeldungen mit der Adresse des Anfragenden),
- die Sperrliste: Adresse gesperrt (automatisch oder von Hand), freigegeben, Ausnahme angelegt oder entfernt,
- Hosts anlegen, ändern (mit „alt → neu“ je Angabe), löschen, pausieren und wieder aktivieren, Gruppen anlegen, umbenennen und löschen und Hosts in Gruppen verschieben,
- von Hand gestartete Läufe mit dem Host (nicht die vom Zeitplan, die stehen unter „Läufe“),
- Benutzer anlegen, ändern und löschen, Passwortwechsel, Zwei-Faktor ein- und ausschalten, zurücksetzen und neue Wiederherstellungscodes,
- Einstellungen speichern (mit „alt → neu“) oder zurücksetzen und das Erzeugen des SSH-Schlüssels,
- den Export des Audit-Logs selbst.

**Als CSV laden** holt alle Treffer der aktuellen Suche und des Zeitraums (höchstens 100 000) als Datei, die Excel direkt öffnet (Semikolon als Trenner, Spalten Zeit, Benutzer, Aktion, Ziel, Beschreibung). Auch der Export steht im Log.

Passwörter, Codes und Adressen von Benachrichtigungen landen nie im Log; bei Passwörtern und Adressen steht nur, dass sie gesetzt, geändert oder entfernt wurden. Einträge lassen sich nicht ändern oder löschen und verschwinden nach 365 Tagen von selbst. Bei einer fehlgeschlagenen Anmeldung steht der eingegebene Benutzername im Log, auch wenn es ihn nicht gibt.

## Datensicherung (Administratoren, Operatoren nur „Jetzt sichern“)

**Operatoren** sehen unter „Verwaltung → Datensicherung“ nur den Knopf „Jetzt sichern“ (und ihr API-Zugang kann dasselbe). Zwischen zwei Sicherungen von Operatoren müssen mindestens 5 Minuten liegen, und dabei werden keine alten Archive gelöscht. Alles Weitere unten (Archive, Herunterladen, Hochladen, Wiederherstellen, Einstellungen) ist Administratoren vorbehalten.

Unter „Verwaltung → Datensicherung“ stehen die Archive des Dienstes. Der Dienst sichert automatisch (Standard: alle 24 Stunden; aufbewahrt wird gestaffelt: die 7 neuesten, dazu das letzte Archiv der letzten 4 Wochen und der letzten 6 Monate), mit „Jetzt sichern“ legst du sofort eines an (es wird wie bei der automatischen Sicherung per SFTP hochgeladen, wenn der Upload an ist), und „Herunterladen“ holt ein Archiv auf deinen Rechner. Ist der Upload (SFTP oder WebDAV) eingerichtet, fragt „Ziel abfragen“ (neben „Jetzt sichern“) den Zielordner ab: Die Liste bekommt eine Spalte „Ort“ („nur lokal“, „lokal und am Ziel“, „nur am Ziel“). Archive, die nur am Ziel liegen (lokal schon aufgeräumt), erscheinen als eigene Zeilen ohne Größe und ohne Knöpfe, denn die Datei liegt nicht auf diesem Server; „Hochladen“ gibt es nur noch bei Archiven, die noch nicht am Ziel sind. Die Abfrage läuft nur auf Knopfdruck, damit die Seite schnell bleibt und nicht hängt, wenn das Ziel nicht erreichbar ist; die Ortsangabe gilt für den Moment der Abfrage. Andere Dateien im Zielordner werden nicht gezeigt. Abstand und die drei Zahlen der Aufbewahrung stellst du unter „Einstellungen → Datensicherung“ ein (siehe [Konfiguration](konfiguration.md#aufbewahrung-der-archive-gestaffelt)). In der Spalte „Behalten als“ zeigen die Kennzeichen **T** (täglich), **W** (wöchentlich) und **M** (monatlich), warum ein Archiv bleibt; dieselben Kennzeichen stehen neben den drei Zahlen in den Einstellungen. „–“ heißt: Das Archiv wird beim nächsten Aufräumen gelöscht.

Ein Archiv enthält die Datenbank (Hosts, Zeitpläne, Benutzer, Zwei-Faktor, Einstellungen, Läufe, Audit-Log), den SSH-Ordner des Servers und die Konfigurationsdatei.

**Upload auf einen anderen Server:** Unter „Einstellungen → Datensicherung → Upload auf einen anderen Server“ wählst du die **Art des Ziels**. Bei **SFTP** trägst du Server, Benutzer, Zielordner und Passwort (oder den SSH-Schlüssel des Servers) ein und holst mit „Fingerabdruck vom Server holen“ den Fingerabdruck des Servers. Bei **WebDAV** (zum Beispiel Nextcloud) trägst du die https-Adresse des Zielordners, den Benutzer und ein Passwort ein, bei Nextcloud ein App-Passwort; der Ordner muss schon existieren. Dann setzt du den Haken. Danach wird jedes neue, verschlüsselte Archiv hochgeladen; mit „SFTP-Zugang testen“ beziehungsweise „WebDAV-Zugang testen“ prüfst du die Angaben, in der Liste lädt „Hochladen“ ein einzelnes Archiv hoch. Mit dem Haken „Alte Archive am Ziel löschen“ räumt der Dienst dort nach jedem Upload nach denselben Regeln auf, damit der Speicher am Ziel nicht vollläuft (Standard aus, eigene Zahlen). Mehr dazu in der [Konfiguration](konfiguration.md#upload-der-datensicherung-sftp-oder-webdav).

**Verschlüsseln:** Unter „Einstellungen → Datensicherung“ setzt du ein Backup-Passwort (mindestens 12 Zeichen, zweimal eingeben). Danach sind neue Archive mit [age](https://age-encryption.org) verschlüsselt und heißen `….tar.gz.age`. Alte Archive bleiben, wie sie sind. Merke dir das Passwort sicher: Es steht auch in der Datenbank, aber ohne Datenbank (Server weg) brauchst du es, um ein Archiv zu öffnen. Ohne server-upgrader öffnest du ein Archiv mit `age -d -o archiv.tar.gz upgrader-backup-….tar.gz.age` und `tar xzf archiv.tar.gz`. Mit dem Haken „Verschlüsselung ausschalten“ sind neue Archive wieder unverschlüsselt. „Auf Datei-Werte zurücksetzen“ ändert das Passwort nicht.

**Wiederherstellen per Knopf:** In der Liste öffnet „Wiederherstellen“ ein kleines Formular. Du bestätigst mit deinem Passwort, bei verschlüsselten Archiven gibst du das Passwort des Archivs ein (leer = das Backup-Passwort aus den Einstellungen), und du kannst die Konfigurationsdatei mit ersetzen lassen (ohne Haken bleibt sie). Für ein Archiv von einem anderen Server gibt es darunter „Hochladen, wiederherstellen und neu starten“. Der Dienst prüft das Archiv (nur Datenbank, SSH-Ordner und Konfiguration, keine Links, Datenbank in Ordnung), bereitet es vor und startet sich neu. Beim Start tauscht er die Dateien aus, danach meldest du dich neu an. Die bisherigen Daten bleiben als Ordner `vor-wiederherstellung-…` im Archivordner (die letzten drei). Dafür muss der Dienst nach dem Beenden wieder starten: Docker `restart: unless-stopped` (in der mitgelieferten `docker-compose.yml`), systemd `Restart=on-failure`. Läuft er mit `cargo run` oder ohne Neustart-Regel, beendet er sich und bleibt aus. Die Schritte von Hand stehen in der [Installation](installation.md#datensicherung). Das Archiv liegt auf demselben Rechner wie der Dienst: lade es regelmäßig herunter oder kopiere es woandershin, sonst geht es mit dem Rechner verloren. Es enthält Geheimnisse (privater SSH-Schlüssel, Zwei-Faktor-Geheimnisse), bewahre es sicher auf. Jedes Herunterladen steht im Audit-Log. Schlägt eine Sicherung fehl, gibt es eine Benachrichtigung.

## Mein Konto und Zwei-Faktor

Unter dem Namen oben rechts („Mein Konto“) änderst du dein Passwort, trägst deine E-Mail-Adresse ein, stellst ein, wie dich Meldungen erreichen (eigenes ntfy-Thema, eigener Webhook, E-Mail, welche Arten, Ruhezeiten; siehe „Benachrichtigungen“), und verwaltest Zwei-Faktor (TOTP). Die Seite hat drei Reiter: **Anmeldung** (Passwort, Zwei-Faktor), **Profil** (Sprache, E-Mail-Adresse) und **Meldungen** (E-Mails, dann „Meldungen an mich“ mit ntfy, Webhook, Arten und Ruhezeiten; nur sichtbar, wenn das Modul „Benachrichtigungen“ an ist). Der Reiter bleibt beim Speichern erhalten. Ohne JavaScript stehen alle Bereiche untereinander.

**E-Mail-Adresse:** Unter „E-Mail-Adresse“ trägst du deine Adresse selbst ein, änderst oder entfernst sie. Dazu fragt die Seite dein aktuelles Passwort (die Adresse entscheidet über „Passwort vergessen“). Eine neue Adresse ist zunächst „nicht bestätigt“. Ist der Mailserver geprüft, geht sofort eine Mail mit einem Link an die Adresse; erst wenn du ihn öffnest und auf „Adresse bestätigen“ klickst, steht dort der grüne Haken „✓ verifiziert“. Kam keine Mail, gibt es „Bestätigungsmail erneut senden“ (der alte Link gilt dann nicht mehr). Ein anderer Benutzer hat die Adresse schon? Dann lässt sie sich nicht eintragen; ein Administrator kann sie dort entfernen.

**E-Mails:** Hat dein Konto eine E-Mail-Adresse, setzt du unter „E-Mails“ zwei Haken: „Meldungen“ (Fehler, nötiger Neustart, Ausfälle, fehlgeschlagene Sicherung) und „Zusammenfassung“ (Bericht über alle Hosts, Zeitplan stellt ein Administrator ein). Gesendet wird nur, wenn unter „Einstellungen → E-Mail“ ein SMTP-Server eingetragen ist. Ist der Mailserver geprüft, gehen Meldungen und Zusammenfassung nur an bestätigte Adressen. **Hinweis bei Adressänderung:** Wird die Adresse deines Kontos geändert oder entfernt (von dir oder einem Administrator), bekommt die bisherige Adresse eine kurze Mail darüber, damit du eine fremde Änderung bemerkst. Das gilt nur, wenn die bisherige Adresse bestätigt war. Gibt es das Postfach nicht mehr, lehnt der Mailserver die Mail ab: Das hat keine Folgen, die Änderung gilt trotzdem und du siehst keinen Fehler (im Audit-Log steht „Hinweis an frühere Adresse fehlgeschlagen“).

**Sprache:** Unter „Sprache“ wählst du die Sprache des Web-UI (Deutsch, English, Français, Español und weitere, falls ein Administrator Sprachdateien ergänzt hat). Sie gilt sofort, auf jedem Gerät, und bestimmt auch die Sprache der E-Mails an dich, siehe „Sprachen“.

### E-Mail-Adresse bestätigen und Passwort vergessen (Einrichtung durch einen Administrator)

Diese Funktionen laufen erst, wenn der Mailserver nachweislich funktioniert. Bis dahin ändert sich nichts: Meldungen gehen an alle eingetragenen Adressen, es gibt keine Bestätigungsmails und kein „Passwort vergessen“.

1. Unter „Einstellungen → E-Mail“ SMTP-Server und Absender eintragen. Dein eigenes Konto braucht eine E-Mail-Adresse.
2. Im selben Abschnitt bei „Adresse dieses Web-UI“ die Adresse eintragen, unter der du diese Seite von außen aufrufst, z. B. `https://upgrader.example.org` (nur Schema, Rechnername und Port, ohne Pfad). Sie steht in den Links der Mails. Dann speichern; die Änderung gilt sofort, ein Neustart ist nicht nötig.
3. Im Abschnitt E-Mail beim Eintrag „Mailserver“ auf „Mailserver prüfen“ klicken (der Knopf erscheint, sobald SMTP-Server und Absender gespeichert sind). Eine Prüfmail mit Link geht an deine Adresse; öffne den Link und bestätige. Damit gilt der Mailserver als geprüft („✓ geprüft“ in den Einstellungen, der Knopf verschwindet), und deine eigene Adresse ist bestätigt. Kommt der Link bei dir an und lässt sich öffnen, stimmt auch die eingetragene Adresse des Web-UI.
4. Alle anderen Benutzer mit eingetragener Adresse bekommen jetzt automatisch eine Bestätigungsmail (der Link gilt 24 Stunden). Bis sie bestätigt haben, gehen an sie keine Meldungen und keine Zusammenfassung, und ihre Adresse gilt nicht als Anmeldename.
5. Ändern sich später SMTP-Server, Port, Verschlüsselung, Benutzer, Passwort, Absender oder die Adresse des Web-UI, gilt die Prüfung nicht mehr, und alles läuft wieder wie vorher, bis du erneut „Mailserver prüfen“ klickst (der Knopf ist dann wieder da).

1. „Einrichten“: QR-Code mit einer Authenticator-App scannen (Google Authenticator, Aegis, 2FAS, 1Password, Bitwarden …).
2. Den 6-stelligen Code bestätigen.
3. Die 8 Wiederherstellungscodes sicher ablegen. Sie werden nur einmal angezeigt, jeder gilt einmal.

Beim Anmelden folgt nach dem Passwort ein zweiter Schritt (5 Minuten gültig, 5 Eingaben, zählt für die Sperre mit). Ein Code lässt sich nicht zweimal verwenden. Ausschalten und neue Wiederherstellungscodes verlangen das Passwort. Bei verlorenem Handy setzt ein Administrator Zwei-Faktor unter „Benutzer → Bearbeiten“ zurück, bei einem einzigen Administrator auf dem Server mit `server-upgrader user reset-2fa --name NAME`.

## SSH-Schlüssel (Verwaltung)

Der Dienst meldet sich ohne Passwort auf den Hosts an. Unter „Verwaltung → SSH-Schlüssel“ erzeugt ein Administrator den Schlüssel (ed25519, ohne Passphrase). Die Seite zeigt den öffentlichen Schlüssel, die Prüfsumme und einen fertigen Befehl, den du einmal auf jedem Host ausführst. Ein vorhandener Schlüssel wird nie überschrieben. Details zum Speicherort stehen unter [Installation](installation.md#ssh-schlüssel-des-dienstes).

## Einstellungen (Administratoren)

Unter „Verwaltung → Einstellungen“ stehen die Werte, die sich im Betrieb ändern, auf fünf Reitern (Module, Überwachung und Läufe, E-Mail, Datensicherung, Sperrliste; der Reiter bleibt beim Speichern erhalten und lässt sich per Adresse wie `/settings#sicherung` öffnen): Module (Erreichbarkeitsprüfung, Docker-Compose-Updates, Mailcow-Updates, Benachrichtigungen, Zwei-Faktor-Anmeldung, REST-API und Datensicherung; an und aus, wirkt sofort), E-Mail (SMTP-Server, Absender, Zusammenfassung mit Wochentagen und Uhrzeit, Knopf „Zusammenfassung jetzt senden“), Abstand der Erreichbarkeitsprüfung und Aufbewahrung der Läufe. Änderungen gelten sofort. Geänderte Werte sind mit „geändert“ markiert, „Auf Datei-Werte zurücksetzen“ verwirft alle Änderungen. Passwörter werden nie angezeigt: ein leeres Feld lässt den Wert unverändert, ein Haken entfernt ihn. Die Kanäle für Meldungen (ntfy, Webhook) gehören nicht hierher, sie stellt jeder Benutzer selbst unter „Mein Konto“ ein (siehe „Benachrichtigungen“). Mehr dazu in der [Konfiguration](konfiguration.md).

**Fehleingaben:** Der Server prüft jede Angabe selbst, die Grenzen im Browser (`min`, `max`, `maxlength`) sind nur ein Komfort. Zahlen haben feste Spannen (zum Beispiel Update-Prüfung 10 bis 10080 Minuten, gleichzeitige Läufe 1 bis 50, Aufbewahrung 1 bis 3650 Tage), Ports 1 bis 65535; Texte, negative und zu große Zahlen werden abgelehnt. Bei einem Fehler bleibt die Seite offen, nennt die Angabe und **behält alles, was du eingetippt hast** (auch die Reiter und Haken). Nur Passwörter und die Passphrase der Datensicherung musst du dann neu eingeben, sie kommen nie in die Seite zurück. Im Host-Formular gilt dasselbe. Dort sind Schlüsseldatei (absoluter Pfad oder `~/…`, höchstens 200 Zeichen, ohne `..`) und die Liste der ausgeschlossenen Compose-Projekte (höchstens 200 Namen mit je 100 Zeichen) begrenzt, neue Passwörter dürfen höchstens 256 Zeichen haben.

## Benachrichtigungen

Meldungen gehen an die Benutzer, und jeder stellt unter „Mein Konto → Meldungen an mich“ selbst ein, wie sie bei ihm ankommen: über ein **eigenes ntfy-Thema**, einen **eigenen Webhook** und per **E-Mail** (Haken „Meldungen“ unter „E-Mails“; das braucht eine Adresse im Konto und einen eingerichteten Mailserver). Gemeinsame Kanäle in den Einstellungen gibt es nicht mehr. Eine Meldung geht raus bei einem fehlgeschlagenen Lauf, bei erstmals nötigem Neustart, wenn ein Host nicht mehr erreichbar ist, wenn er wieder erreichbar ist und bei einer fehlgeschlagenen Datensicherung. Bei Erfolg gibt es keine Nachricht. Alle Kanäle eines Benutzers nutzen seine Sprache (siehe „Sprachen“). Per E-Mail gibt es zusätzlich auf Wunsch eine Zusammenfassung (an frei gewählten Wochentagen und Uhrzeiten) mit dem Stand aller Hosts, auf Wunsch mit einem Wochenbericht (Auswahl „An, mit Wochenbericht“; er hängt an der Mail des ersten gewählten Wochentags und fasst die letzten 7 Tage zusammen), siehe „Mein Konto“ und die [Konfiguration](konfiguration.md#e-mail).

**Welche Meldungen:** Unter „Mein Konto → Meldungen an mich“ wählt jeder die Arten, die er bekommen will: fehlgeschlagene Läufe, nötiger Neustart, Ausfälle und Wiederkehr von Hosts und „Festplatte eines Hosts fast voll“ (beide nur mit dem Modul „Erreichbarkeitsprüfung“) und Probleme bei der Datensicherung (nur mit dem Modul „Datensicherung“). Die Auswahl gilt für alle seine Kanäle, auch für E-Mail; neue Benutzer bekommen alle. „Testnachricht senden“ schickt eine Testnachricht an die eigenen Kanäle (auch per E-Mail, wenn der Haken gesetzt ist), unabhängig von Auswahl und Ruhezeiten.

**Adressen und ihre Prüfung:** Der Server ruft die Adressen selbst auf (`curl`). Damit niemand ihn auf interne Dienste lenken kann, nimmt er nur **öffentliche `https://`-Adressen** an. Abgelehnt werden `http://`, `localhost`, Namen wie `….local`, `….internal` oder `….lan`, Namen ohne Punkt, private, Loopback- und Link-Local-Adressen (zum Beispiel 10.x.x.x, 192.168.x.x, 169.254.169.254, `[::1]`) und ungewöhnliche Schreibweisen von IP-Adressen (`2130706433`, `127.1`, `0x7f.1`). Beim Speichern wird der Name außerdem aufgelöst; zeigt er auf eine nicht öffentliche Adresse, wird er abgelehnt. Nicht abgedeckt ist, dass ein Name seine Adresse erst nach dem Speichern ändert (DNS-Rebinding). Zugangsdaten in der Adresse (`https://benutzer:passwort@ntfy.example.org/thema`) sind erlaubt. Die Adressen erscheinen nur gekürzt, ein leeres Feld lässt sie unverändert, ein Haken entfernt den Kanal. **Umstellung:** Die früheren gemeinsamen Adressen aus den Einstellungen gelten nicht mehr. Jeder Benutzer trägt seine unter „Mein Konto“ neu ein; der Dienst schreibt beim Start eine Warnung ins Log, solange die alten Werte noch gespeichert sind.

**Ruhezeiten:** Jeder Benutzer kann unter „Mein Konto → Meldungen an mich → Ruhezeiten“ für jeden Wochentag ein Zeitfenster eintragen (zum Beispiel Montag bis Freitag 22:00 bis 07:00). Mit „Schnell ausfüllen“ trägst du Beginn und Ende einmal ein und übernimmst sie mit einem Klick für alle Tage, nur Montag bis Freitag oder nur Samstag und Sonntag; „Alle leeren“ löscht alle Zeilen. Gespeichert wird erst mit „Speichern“. In dieser Zeit gehen die Meldungen, die er bekäme, nicht einzeln an ihn raus, sondern werden für ihn gesammelt. Sobald seine Ruhezeit endet, kommt **eine** Sammelmeldung über seine Kanäle (ntfy, Webhook, E-Mail): eine Zeile je Meldung mit Datum und Uhrzeit, gleiche Meldungen zusammengefasst („×3“), bei sehr vielen mit dem Hinweis „… und N weitere“. Die Ruhezeiten eines Benutzers gelten nur für ihn: Wer keine eingetragen hat, bekommt alles sofort. Liegt das Ende vor dem Beginn (22:00 bis 07:00), reicht die Ruhezeit über Mitternacht und gehört zum Tag des Beginns. Es gilt die Ortszeit des Servers. Nicht betroffen sind Testnachrichten und die tägliche Zusammenfassung per E-Mail. Die gesammelten Meldungen stehen in der Datenbank (Tabelle `notify_queue`), ein Neustart des Dienstes verliert sie nicht; je Benutzer bleiben höchstens 1000, und nach 14 Tagen ohne Versand werden sie verworfen. Schlägt der Versand der Sammelmeldung fehl, wird er nach 10 Minuten wiederholt (insgesamt drei Versuche).

## Darstellung

Zwei Dinge schaltest du unabhängig voneinander um:

- **Farben** (Fußzeile, auf jeder Seite): „Auto“ (folgt dem System), „Hell“ oder „Dunkel“. Die Wahl wird im Browser gespeichert, pro Gerät.
- **Ansicht** (Kopf der Übersicht, rechts neben der Überschrift): „Karten“ oder „Liste“. Der Schalter steht nur dort, weil er nur die Hosts im Dashboard betrifft: In der Liste steht jeder Host in einer schmalen Zeile mit vier Spalten (links Name, Zustand, Erreichbarkeit und Schlagwörter, dann anstehende Updates, letzter Lauf und die Knöpfe). Lange Namen, viele Schlagwörter und viele Knöpfe brechen um, nichts wird abgeschnitten oder überdeckt. Zeitpläne, der 14-Tage-Streifen der Erreichbarkeit und der Verlauf stehen nur in der Kartenansicht und unter „Hosts“, ein farbiger Streifen links zeigt den Zustand des letzten Laufs. So passen mehr Hosts auf den Bildschirm. Auf schmalen Bildschirmen steht in der Liste alles eines Hosts untereinander. Die übrigen Seiten sind schon Tabellen und ändern sich nicht. Die Wahl wird in deinem Konto gespeichert und gilt auf jedem Gerät, auf dem du dich anmeldest. Jeder Benutzer stellt sie für sich ein.

Links in der Fußzeile steht die Programmversion.

## Sprachen

Das Web-UI gibt es auf Deutsch (Standard), English, Français und Español. Weitere Sprachen rüstet ein Administrator über Sprachdateien nach (siehe [Konfiguration](konfiguration.md#sprachen-und-sprachdateien)); sie erscheinen von selbst in der Auswahl. Ein Text ohne Übersetzung erscheint auf Deutsch.

- **Je Benutzer:** Unter „Mein Konto → Sprache“ wählt jeder seine Sprache. Sie wird im Konto gespeichert und gilt auf jedem Gerät. Neue Konten starten mit Deutsch.
- **Vor der Anmeldung:** Die Anmeldeseite und die Seiten hinter den Links in E-Mails (Adresse bestätigen, Passwort zurücksetzen, Mailserver prüfen) erscheinen in der Sprache des Browsers (Kopf `Accept-Language`), ohne passende Sprache auf Deutsch.
- **E-Mails an Benutzer** (Meldungen, Zusammenfassung, Wochenbericht, Bestätigung, Passwort zurücksetzen, Hinweis bei Adressänderung) kommen in der Sprache des Empfängers, wie sie in seinem Konto steht. Bei mehreren Empfängern bekommt jeder seine Sprache.
- **ntfy und Webhook** gehören zu einem Benutzer („Mein Konto → Meldungen an mich“): Meldungen und Sammelmeldungen kommen in seiner Sprache, wie bei den E-Mails.
- **Audit-Log:** Die Einträge erscheinen und exportieren (CSV) in der Sprache des Betrachters, auch die alten. Gespeichert wird der Inhalt ohne Sprache, dazu der deutsche Text. Die Suche läuft über die gespeicherten Angaben (Benutzer, Aktionskennung, Ziel und den deutschen Text der Einzelheiten), nicht über die Anzeige in deiner Sprache.
- **REST-API:** Der Text `message` in Fehlern kommt in der Sprache aus dem Kopf `Accept-Language` der Anfrage, sonst auf Deutsch. Die Kennungen (`error`) und alle anderen Felder bleiben gleich.
- **Zahlen:** Das Dezimalzeichen richtet sich nach der Sprache (Komma bei Deutsch, Français und Español, Punkt bei English; bei einer eigenen Sprachdatei steht es in ihrer Kopfzeile).
- **Bleibt deutsch:** das Log des Dienstes, die Ausgaben der Befehle in den Läufen, die Kommandozeile, die Messwerte für Prometheus, das Änderungsprotokoll samt Release Notes auf der Seite „Info“ und wenige in der Datenbank gespeicherte Meldungen (etwa die Fehlermeldung der letzten Mailcow-Abfrage, in der Sprache, in der sie entstand). Die Dokumentation gibt es auf Deutsch und auf English ([docs/en](en/README.md)).

## Kommandozeile

    server-upgrader                      # Web-UI und Scheduler starten (wie "serve")
    server-upgrader host add --name web1 --address 10.0.0.5 --apt-schedule "0 3 * * 0" --compose-schedule "0 4 * * 0"
    server-upgrader host list
    server-upgrader upgrade --host 10.0.0.5 --user root --dry-run
    server-upgrader compose --host 10.0.0.5 --user root --exclude supabase
    server-upgrader notify-test
    server-upgrader ssh-key              # SSH-Schlüssel anzeigen oder erzeugen
    server-upgrader user add --name NAME [--role admin|operator|viewer]
    server-upgrader user list | passwd | role | remove | reset-2fa
    server-upgrader unblock 58.16.23.12  # Adresse von der Sperrliste nehmen (auch 58.16.0.0/16: genau dieser Eintrag)

Mit `--config PFAD` gibst du die Konfigurationsdatei an. `server-upgrader --help` zeigt alle Optionen. Hosts lassen sich meist bequemer im Web-UI verwalten.
