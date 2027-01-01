# Configuration

*English translation of [konfiguration.md](../konfiguration.md). If the two differ, the German version is authoritative.*

There are two places for settings:

1. The **configuration file** (YAML, given with `--config`). It contains everything needed before the start or concerning protection, and supplies default values for the rest.
2. The **settings in the web UI** (administrators only). They are stored in the database (table `app_settings`), override the file values and apply immediately without a restart.

An example is in `config.example.yaml`, a template for the server in `deploy/config.production.yaml`.

## Configuration file

| Key | Default | Meaning |
|---|---|---|
| `listen` | `127.0.0.1:8080` | address and port of the web UI |
| `database` | `upgrader.db` | path of the SQLite database |
| `secure_cookies` | `false` | `true` as soon as the web UI runs behind HTTPS: session cookies then go only over HTTPS |
| `trust_proxy` | `false` | `true` behind a reverse proxy: the lockout after failed attempts and the sign-in block use the address from `X-Forwarded-For`. Do not enable without a proxy. The numbers of the sign-in block are not in the file but in the web UI under "Settings → Sign-in block" |
| `ssh_dir` | folder `ssh` next to the database | location of the server's SSH key |
| `lang_dir` | folder `lang` next to the database | folder with additional language files (`*.po`), see "Languages and language files" (file only, needs a restart) |
| `modules` | all on | turn functions on or off, see below |
| `notify.ntfy_url` | – | ntfy channel of the command line (`upgrade`, `compose`, `notify-test`). The web UI uses the channels of the users ("My account") |
| `notify.webhook_url` | – | webhook of the command line, like `notify.ntfy_url` |
| `monitor_interval_secs` | `300` | default for the interval of the reachability check |
| `backup_dir` | `backups` next to the database | folder for the backups (file only, needs a restart) |
| `backup_interval_hours` | `24` | default for the interval of the automatic backup (hours, 0 = off) |
| `backup_keep` | `7` | default for the number of newest archives that always stay (at least 1) |
| `backup_keep_weeks` | `4` | in addition, the newest archive of each of the last this many weeks stays (0 = none) |
| `backup_keep_months` | `6` | and each of the last this many months (0 = none) |
| `max_parallel_runs` | `0` | default for the number of simultaneous automatic runs (0 = unlimited) |
| `update_check_minutes` | `360` | default for the interval of the check for pending updates (minutes) |
| `retention_days` | `90` | default for the retention of runs |
| `retention_min_runs` | `10` | default for the minimum number of runs per host |

`listen`, `database`, `ssh_dir`, `lang_dir`, `backup_dir`, `secure_cookies`, `trust_proxy` and `modules` stay in the file. Whoever locks themselves out via the web UI gets back in only via the file, and a change needs a restart of the service.

## Settings in the web UI

| Setting | Area | Valid values |
|---|---|---|
| Interval in seconds | Reachability check | 0 (off) or 30 to 86400 |
| Interval in minutes | Check for updates | 0 (off) or 10 to 10080 |
| Interval in hours | Backup | 0 (off) or 1 to 720 |
| Newest archives, plus per week, plus per month | Backup | 1 to 365, 0 to 104 and 0 to 120 (0 = tier off) |
| Password for the encryption | Backup | 12 to 200 characters, enter twice; empty = unchanged; tick = encryption off |
| Sign-in block: block duration (days) | Sign-in block | 1 to 3650 (default 30) |
| Sign-in block: short lockouts until added | Sign-in block | 1 to 20 (default 3) |
| Sign-in block: time window (hours) | Sign-in block | 1 to 168 (default 24) |
| Disk: warning from (percent used) | Monitoring and runs | 0 (off) or 1 to 99 (default 80); only visible with the module "reachability check" |
| Disk: urgent from (percent used) | Monitoring and runs | 0 (off) or 1 to 99, must be above the warning threshold (default 90); only visible with the module "reachability check" |
| Disk: minimum free before a run (MiB) | Monitoring and runs | 0 (do not check) or 1 to 1048576 (default 500) |
| Attacker list: retention (days after the last block) | Monitoring and runs | 0 (do not query fail2ban and Mailcow) or 1 to 3650 (default 90); only visible with the module "reachability check" |
| Upload: tick, kind of target (SFTP or WebDAV) | Backup | One target is always active; the fields of the other kind stay stored |
| Upload via SFTP: server, port, user, target folder, fingerprint, password | Backup | Server: name or IPv4 address; target folder absolute with "/" at the start, otherwise from the home folder; fingerprint `SHA256:…` (required); password empty = the server's SSH key |
| Upload via WebDAV: address of the target folder, user, password | Backup | Only `https://`, without user info, query and "..", at most 300 characters; user without colon; password up to 200 characters (empty = unchanged) |
| Modules (five ticks) | Modules | on or off, takes effect immediately |
| SMTP server | Email | name or IP address without port (letters, digits, period, minus, underscore) |
| Port | Email | 1 to 65535 (default 587) |
| Encryption | Email | STARTTLS (default), SSL/TLS or none |
| User, password | Email | empty = no sign-in at the server; password empty = unchanged, tick = remove |
| Sender | Email | an email address |
| Summary, weekdays, time | Email | off, on or on with weekly report; weekdays freely selectable (at least one); time HH:MM |
| Delete runs after (days) | Retention | 0 (never) to 3650 |
| Keep at least per host | Retention | 0 to 1000 |

- Changed values are marked "changed", with the file value next to them. "Reset to file values" discards all changes, except the backup password (there is no file value for it, and the backups would otherwise silently become unencrypted) and the email details (SMTP server, credentials, sender, summary; there is no file value for those either). The backup password exists only in the web UI, not in the configuration file. It is in plain text in the table `app_settings`.
- Passwords are never shown. An empty field leaves the value unchanged, a tick removes it. The service log contains only the names of the changed settings, never the values. The channels for alerts (ntfy, webhook), the choice of alert types and the quiet hours are set by every user under "My account → Alerts for me" (see the [User guide](user-guide.md#notifications)); the former shared settings `ntfy_url`, `webhook_url` and `notify_language` no longer apply.
- The tests are below the form and belong to the respective tab: under "Email" "Send summary now" (the test message is under "My account"), under "Backup" "Test SFTP access" or "Test WebDAV access" (only with a target set up), the other tabs have none. "Test mail server" is in the "Email" area itself. "Reset to file values" applies to all tabs and appears on each as soon as there is a change.
- The module `notifications` takes precedence: if it is off, nothing is sent even if a channel is entered.

### Retention of the archives (tiered)

After every backup the service deletes the archives that no longer need to stay according to three numbers (Settings → Backup):

- **Newest archives** (default 7, at least 1): always stay.
- **Plus per week** (default 4): of each of the last weeks in which there is an archive, the newest stays. The current week counts. Weeks without an archive are skipped, so "4 weeks" means the four last weeks with an archive. ISO weeks apply (Monday to Sunday).
- **Plus per month** (default 6): likewise for calendar months.

The three reasons have marks: **D** (daily, belongs to the newest), **W** (weekly) and **M** (monthly), in blue, green and yellow. They appear next to the three numbers in the settings (local and at the target) and in the column "Keep as" of the list under Administration → Backup. An archive can have several marks (the newest is usually D, W and M at once); without a mark ("–") it is deleted at the next cleanup. They are calculated from the file names, nothing of it is stored. Local archives count according to the local numbers, archives that exist only at the target (after "Query target") according to the target's numbers; if "Delete old archives at the target" is off, "stays" appears there.

Example: If a backup is made daily, with 7, 4 and 6 the 7 newest archives stay, plus the last archive of each of the three weeks before (usually the Sunday) and the last archive of each of the five months before, about 15 archives for half a year in total. 0 for weeks or months turns the tier off; with "7, 0, 0" it stays at the 7 newest as before. The date in the file name is evaluated (`upgrader-backup-YYYYMMDD-HHMMSS`). Other files in the folder are never deleted. The target (SFTP or WebDAV) has its own numbers (see below).

### Upload of the backup (SFTP or WebDAV)

With the tick "Upload archives after every backup" (Settings → Backup) the service copies each new archive to another server so that it is not only on its own. This applies to the automatic backup and equally to "Back up now" on the Backup page: there too it uploads after creating and, if set, cleans up at the target. If the upload fails by hand, the reason appears directly on the page (the archive is then only local), and with the automatic backup a notification is also sent.

- **Kind of target:** SFTP (SSH server) or WebDAV (https, for example Nextcloud). One is always active, the details of the other kind stay stored. Everything else in this list applies to both kinds, except where "SFTP" or "WebDAV" is in front.
- **WebDAV:** Address of the target folder (with Nextcloud `https://cloud.example.org/remote.php/dav/files/USER/folder/`), user and password, with Nextcloud an **app password** (Settings → Security) instead of the account password. The folder must already exist (the service creates no folders). `https` only: the server's certificate is always checked (there is no switch for it, a self-signed certificate counts as an error), and redirects are not followed so that the password never goes to another address; if the server answers with a redirect, the error says the address is not right. Sign-in is HTTP Basic. "Test WebDAV access" uploads `upgrader-test.txt` and deletes it again; if only the deletion does not work, the test reports that and the upload still counts as fine. Error messages: 401 sign-in refused, 403 no rights, 404 or 409 folder missing, 507 no storage space.
- **Encrypted only:** Only archives with the ending `.tar.gz.age` are uploaded, because an archive contains the private SSH key. Without a backup password there is an error in the audit log and a notification.
- **SFTP, fingerprint is required:** The service checks the key of the target server and uploads nothing to another server. The button "Get fingerprint from server" fetches the fingerprint (enter server and port first): the service asks the server itself for its keys (`ssh-keyscan`, `ssh-keygen -l`), shows all fingerprints and enters the first (ED25519 if there is one). It is saved only with "Save". This corresponds to the prompt at the first SSH contact: the service trusts what the server delivers at that moment. Whoever wants to be sure compares the value with the result of `ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub` on the target server. By hand it works too: `ssh-keyscan -p 22 backup.example.org | ssh-keygen -lf -`, enter the line with `SHA256:…`.
- **SFTP, sign-in:** With a password, or without a password with the server's SSH key (Administration → SSH key); you enter its public part at the target server.
- **SFTP, target folder:** Absolute with "/" at the start, otherwise from the user's home folder, missing folders are created.
- **Delete old archives at the target:** With the tick "Delete old archives at the target" the service cleans up after every successful upload, according to the [tiered retention](#retention-of-the-archives-tiered) with its own numbers for the target (default 7, 4, 6). Without the tick (default), nothing is ever deleted at the target. Only files named exactly like the service's archives are deleted; other files in the target folder stay. If the archive just uploaded is not in the target's list, nothing is deleted. If the user may not delete at the target, the upload stays valid, the error appears in the audit log and triggers a notification. "Test SFTP access" and "Test WebDAV access" show how many archives are in the folder and how many would be deleted at the next upload. Deleting runs via `curl` (with SFTP the command `rm`, with WebDAV the request DELETE); it is not tested against a real SFTP server, WebDAV ran against a local test server.
- **Testing and by hand:** The button "Test SFTP access" or "Test WebDAV access" (depending on the kind of target) uploads the file `upgrader-test.txt`. The button "Query target" on the Backup page lists the target folder and shows in the list for each archive whether it is local, at the target or in both places. On the Backup page there is a button "Upload" for each encrypted archive (for an older archive; it does not clean up at the target, that happens only after a new backup). Success and errors appear in the audit log, with the automatic backup an error also triggers a notification.
- **Limits:** Only IPv4 addresses and names as the server (no IPv6 addresses in square brackets), also with WebDAV. The upload uses the program `curl` with SFTP and https support (included in the Docker image and in Debian). The credentials go to `curl` via standard input. The details of the target exist only in the web UI and are kept with "Reset to file values".

### Email

Sending runs via the program `curl` (SMTP), it needs no additional library, but `curl` on the server (present in the Docker image). The SMTP details and the address of the web UI exist only in the web UI ("Settings → Email"), not in the configuration file. The password is in plain text in the table `app_settings` (like the backup password), it goes to `curl` via standard input and never appears in the process list.

- **Recipients:** Each user decides themselves under "My account → Emails" whether they get alerts and the summary. For that their account needs an email address, which they enter themselves under "My account" (an administrator can also do it under "User"). The recipient list is read anew from the user table after every change and every minute.
- **Address of the web UI:** The field "Address of this web UI" (e.g. `https://upgrader.example.org`, only scheme, host name and port, without a path) appears in the links of the emails (confirm address, reset password, test mail server). The input is checked and saved in lower case (`app_settings`, key `public_url`), effective without a restart, and is kept with "Reset to file values". It is deliberately never derived from a request: a forged `Host` header could otherwise bring links to foreign sites into the emails. An address with `http://` (except for `localhost`) shows a warning because the links then lead to an unencrypted page. Without an address no emails with links are sent.
- **Test mail server:** The button "Test mail server" is in the "Email" area at the entry "Mail server" (tab "Email", only with the module "Notifications" on and an SMTP server entered). Once the mail server is checked ("✓ checked"), the program hides it; it reappears as soon as the SMTP details change. It sends a test email with a link to the address of the signed-in administrator. When they click "Mail server is fine" there, the program remembers a fingerprint of the SMTP details (server, port, encryption, user, password, sender and address of the web UI; only a hash) in `app_settings` (`state_smtp_verified`, kept with "Reset to file values"). Any change to these details invalidates the fingerprint. Only with a valid check and an entered address of the web UI the following applies: alerts and summary only to **confirmed** addresses, confirmation emails for addresses, "Forgot password" and sign-in by address only with a confirmed address. Before that, everything applies as before 0.4.2.
- **Notice to the previous address:** If someone changes or removes the address of an account (the user themselves under "My account" or an administrator under "User"), an email goes to the **previous** address (subject "The email address of your account was changed", with old and new address and the originator). Prerequisites: the check is in place, and the previous address was confirmed (nothing goes to an unconfirmed, perhaps mistyped or foreign address). Sending runs in the background: if the mailbox is gone and the server rejects the address, the change still applies, the user sees no error, and the audit log shows "Notice to previous address failed" (success: "… sent"). A later non-delivery report from the server ends up in the sender's mailbox.
- **Retry on errors:** Alerts, the scheduled summary and the emails about accounts (confirmation, reset password, notice on address change) are tried two more times on a **temporary** error of the mail server, after 10 and after 60 seconds. Counted as temporary: server not reachable, name not resolved, timeout, connection dropped and the SMTP answers 421, 450, 451, 452 and 454. Permanent errors such as an unknown or rejected recipient (5xx) or a wrong sign-in are not retried; they appear immediately. Everything a user triggers by hand (test message, "Send summary now", "Test mail server", "Send confirmation") is also tried only once so that the error appears immediately. After the retries, the error in the log and in the audit log says "(after 3 attempts)". There is still no queue across a restart.
- **Alerts:** the same as with ntfy and webhook (failed run, required reboot, outage and recovery, failed backup), as a third channel; every user sets under "My account" whether they get them (tick "Alerts", plus choice of types and quiet hours). Subject: "[Server Upgrader] …". The message goes to each recipient individually.
- **Summary:** a report on all active hosts (reachable, pending Linux and Docker updates, reboot required, last run failed, with one line per host that needs action). On the selected weekdays from the set time (within an hour), at most once per day. If the service was off for longer, the summary of that day is skipped. Old settings from 0.2.0 ("daily", "weekly") become "on" with all days or Monday when loaded. "Send summary now" sends it immediately. With the choice **"On, with weekly report"** (`summary_mode` = `report`), the email of the first selected weekday appends the evaluation of the last 7 days: runs and success rate, most frequent causes of errors, updated packages and images, hosts with reachability under 100 %, applied and still open security updates, and hosts that need a reboot. The numbers come from the runs and the history table `history`; without measurements the report omits the section.
- **Encryption:** STARTTLS (port 587) or SSL/TLS (port 465). Without encryption (port 25), messages and the password go over the network in plain text, use only in trusted networks.
- **Troubleshooting:** "Send test message" (under "My account → Alerts for me") shows the error from `curl` on the page (for example wrong password or server not reachable). The sender must be allowed at the server.

## Languages and language files

The texts of the program (web UI, emails, notifications, error texts of the API, the audit log as displayed) are in language files. German is the original language and is built into the program, English, Français and Español are built in. Which language someone sees is set under "My account" (see [User guide](user-guide.md#languages)).

**Your own language files.** At start the service reads all files `*.po` from the folder `lang` next to the database (in the Docker image `/data/lang` if the database is in `/data`; another location: `lang_dir` in the configuration file). The folder does not have to exist. A file there

- **adds a language** if its code is new (e.g. `it.po` for Italian): after a restart it appears in the selection under "My account" and for the notifications.
- **supplements or overrides** a built-in language if it carries its code (`fr.po`, `en.po`, `es.po`). This also works with `de.po`: that way individual German texts can be changed.

The code is in the header line `Language`; without it the file name applies. It consists of two or three letters, optionally with a hyphen and a suffix (`it`, `pt-br`, `en-gb`); upper case letters become lower case, any other code makes the file be ignored (message in the log). A file may be at most 4 MiB. Lines that cannot be read are reported by the service in the log, the rest of the file still applies.

**Add a new language:**

1. Copy the template `lang/vorlage.pot` ("template") from this repository (folder `lang`) to `<code>.po` in the folder `lang`, for example `it.po`.
2. In the header enter `Language` (the code, e.g. `it`) and `Language-Name` (the name in the selection, in the language itself, e.g. `Italiano`), and if needed `Decimal-Separator` (`,` or `.`, the decimal mark for numbers).
3. Translate every `msgstr` line. `msgid` is the German original text and must not be changed, because it is the key.
4. Restart the service. The language then appears in the selection.

**Format.** The files are PO files as read by gettext and tools like Poedit, with a subset: `msgid` and `msgstr` (multi-line possible), the escapes `\n`, `\t`, `\"` and `\\`, comments with `#`. Entries with `msgctxt` or plural forms and entries marked `fuzzy` are not used. What is not translated (empty `msgstr`) or missing appears in German.

- **Values** appear as `{0}`, `{1}` … in the text (for example `{0} Hosts in {1}`) and must appear again in the translation, the order may change (`{1} : {0} hôtes`).
- **HTML:** Some texts contain markup such as `<strong>…</strong>`, `<code>…</code>` or links. They must appear in the translation at a suitable place. Only harmless tags are allowed (`a`, `abbr`, `b`, `br`, `code`, `em`, `i`, `kbd`, `mark`, `small`, `span`, `strong`, `sub`, `sup`, `u` with the attributes `class`, `href`, `title`); the program shows anything else as text, there are never scripts or events. All other texts are output as plain text.
- **Whitespace** at the start and end and line breaks (`\n`) stay as in the original, they are part of the text.
- **Language code `de`:** A file `de.po` replaces individual German texts; what it does not name stays unchanged.

**What is not translated:** the service log, the output of the commands in the runs, the command line, the metrics for Prometheus, the change log with the release notes, and the names of configuration keys and modules.


## Modules

Functions can be switched off individually in the file (default: all on):

    modules:
      monitoring: true
      docker: true
      mailcow: false
      notifications: true
      two_factor: true
      api: true
      backup: true
      fail2ban: true

A module that is off does not run in the background (e.g. no reachability check), its area disappears from the overview, host list, host form, history, run list and info window (displays, buttons and filters, see table), and the corresponding runs are blocked. The settings of the hosts stay stored and apply again as soon as the module is on. At start, the log shows which modules are active. A module that is off also hides its settings (`notifications`: the sections "Notification" and "Email", the test buttons and "My account → Emails"; `monitoring`: the "Reachability check"; `backup`: the tab "Backup" with the upload test and the menu item "Backup"; `api`: the menu item "API access"). The pages themselves remain reachable via their address, with a notice: archives can then still be downloaded and restored, API accesses revoked. The stored values stay in the database and are available again after switching on. The file supplies the default. Under "Settings → Modules" the modules can be switched on and off during operation, this takes effect immediately and without a restart and overrides the file value (marked "changed", "Reset to file values" takes it back). A change in the file needs a restart.

| Module | Effect when off |
|---|---|
| `monitoring` | no reachability check, no alert. Also gone are the display of reachability on cards and in the host list, the tile "Not reachable", the cards "Reachability" and "Response time" in the history and the numbers for them in the summary email. The load of the hosts (tags on the cards, section in the info window, `load` in the API, `upgrader_host_load_*` in `/metrics`) also depends on this module: it is read during the reachability check |
| `docker` | no Docker Compose updates. Also gone are the rows "Docker Compose update" and "Images", the tile "Docker updates", the buttons "Start Docker updates" and "Docker Compose update now", the section in the host form, the card "Docker images pulled" in the history, the filter "Docker Compose update" in the run list, the Docker parts of the info window and the Docker rows of the summary email |
| `mailcow` | no Mailcow updates. Also gone are the rows "Mailcow update" and "Mailcow: …", the buttons "Start Mailcow updates" and "Mailcow update now", the section in the host form, the filter "Mailcow update" in the run list, the Mailcow parts of the info window and the notice in the summary email |
| `notifications` | nothing is sent (ntfy, webhook, email, not even a summary) |
| `two_factor` | new two-factor sign-ins cannot be set up. Whoever already has one stays protected and can turn it off |
| `api` | the REST API under `/api/v1` answers every request with 404 and the error `api_disabled`, even with a valid token. The accesses stay stored, the page "API access" shows a notice |
| `backup` | no automatic and no manual backup, no upload to the target (the button "Back up now" is omitted). Existing archives can still be downloaded and restored so that you never lock yourself out. The values under "Settings → Backup" stay stored |
| `fail2ban` | no query of fail2ban and the Mailcow ban list, the tabs "Attackers", "Lists for firewalls", "Querying the hosts" and "fail2ban" (service detection and setup) are gone (the address answers "not found"; the menu entry "Security" stays for administrators because of the sign-in block), the section "Mailcow ban list" in the host form and the setting "Attacker list" disappear, and the lists for firewalls (`/feed/…`) are not served. The collected entries, the lists and the saved Mailcow addresses are kept and apply again once the module is on. The query runs together with the reachability check, so it also needs the module `monitoring` |

The check for pending updates is not a module, it always runs.

## Reachability check

The service checks all active hosts at the set interval via SSH (default 300 seconds, at least 30, 0 = off). After two failed checks in a row a host counts as not reachable: it appears red, and a notification goes out. When it comes back, there is a second one ("reachable again"). Skipped are hosts with a running job, hosts in the 10-minute window after a reboot and paused hosts. A change of the interval in the web UI applies from the next pass.

## Retention of runs

The service deletes old runs itself so that the database does not grow without limit. At start, then once a day and after every change of the setting, finished runs older than `retention_days` are removed. Never deleted are:

- the newest `retention_min_runs` runs of each host,
- the last finished run per host and kind (apt, compose, mailcow, reboot) so that the info window never becomes empty,
- runs that are still running.

If something was deleted, `VACUUM` gives the space back to the file system, and a line in the service log names the number. With `retention_days: 0` everything is kept.

## Check for pending updates

The interval of 6 hours is built in and not yet a setting. The function itself is described in the [User guide](user-guide.md#pending-updates).
