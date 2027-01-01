# Restricted rights on the hosts

Instead of signing in as `root`, server-upgrader gets its own user on each host that may run only the commands it needs with `sudo`. This guide shows how to set that up and where the limits are.

*English translation of [eingeschraenkte-rechte.md](../eingeschraenkte-rechte.md). If the two differ, the German version is authoritative.*

## What this gives you and what it does not

- **What it gives you:** The key does not open a root shell. There is no login as `root`, every command runs through `sudo` and appears in the host's log (`/var/log/auth.log` or `journalctl`). With `from=` in the key, it works only from the address of the Upgrader server.
- **What it does not give you:** Protection against someone who gets hold of the Upgrader server's private key. `apt-get` with arbitrary options and `docker` are root rights in practice (with `docker run -v /:/host …` you can read and write the whole file system). The restriction prevents mistakes and makes abuse harder, it does not make the key harmless. So protect the Upgrader server itself too (see [Security](security.md)).

## 1. Create the user (on the host)

```
sudo adduser --disabled-password --gecos "" upgrader-remote
sudo install -d -m 700 -o upgrader-remote -g upgrader-remote /home/upgrader-remote/.ssh
```

The name is up to you. Later enter it in the host form in the "User" field and tick "sudo".

## 2. Add the key, only from the Upgrader address

The public key is shown under "Administration → SSH key". Add it like this (one line; `203.0.113.10` is the public address of the Upgrader server, with Docker that of the Docker host):

```
from="203.0.113.10",no-agent-forwarding,no-port-forwarding,no-X11-forwarding ssh-ed25519 AAAA… upgrader
```

to the file `/home/upgrader-remote/.ssh/authorized_keys` (mode `600`, owner `upgrader-remote`).

Important: do not set `no-pty` and do not set `command="…"`. server-upgrader connects with `ssh -tt` (pseudo-terminal) and runs many different commands; either option would make every run fail.

## 3. sudo rules

Create the file `/etc/sudoers.d/upgrader-remote` with `sudo visudo -f /etc/sudoers.d/upgrader-remote`. The program always calls the commands as `sudo -n …` (`-n` means: never ask for a password):

```
# server-upgrader: only these commands, without a password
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

Adjust it to what you do not need on the host:

| Host has … | keep | leave out |
|---|---|---|
| only apt | `UPG_APT`, `UPG_BOOT` | `UPG_DOCKER`, `UPG_MAIL` |
| apt and Docker Compose | `UPG_APT`, `UPG_DOCKER`, `UPG_BOOT` | `UPG_MAIL` |
| Mailcow | `UPG_APT`, `UPG_DOCKER`, `UPG_BOOT`, `UPG_MAIL` (adjust the path in `UPG_MAIL`) | nothing |
| fail2ban (attacker list) | additionally `UPG_F2B` | `UPG_F2B` if the host does not run fail2ban |
| setting up fail2ban (page "fail2ban") | additionally `UPG_F2B_W` (and `UPG_F2B`) | `UPG_F2B_W` if the program is not to set up fail2ban on the host |
| "Website" column of the attacker list (reverse proxy) | additionally `UPG_F2B_FIND` and the script `upgrader-logfind` | both if the column may stay empty |

**`UPG_F2B` (only for the attacker list):** At every reachability check the attacker list (tab "Administration → Security → Attackers") reads which addresses fail2ban blocks, using `sudo -n /usr/bin/fail2ban-client status` and `sudo -n /usr/bin/fail2ban-client status JAIL`. These are read-only commands; the program does not block or unblock anything. `sudo` is needed because the fail2ban socket belongs to root. Without the rule the page shows "No permission" for the host, everything else keeps running. For a tighter rule, replace `status *` with the individual jails (`/usr/bin/fail2ban-client status sshd, /usr/bin/fail2ban-client status nginx-http-auth`). `command -v fail2ban-client` shows whether and where `fail2ban-client` is installed (Debian and Ubuntu: `/usr/bin/fail2ban-client`). If the user signs in as `root`, no rule is needed. **The service detection (tab "Administration → Security → fail2ban") needs no additional rule:** It reads the running system services (`systemctl list-units`, without sudo), `/etc/fail2ban/jail.conf` (without sudo), the jails with `sudo -n /usr/bin/fail2ban-client status` (`UPG_F2B`) and the containers with `sudo -n docker ps -q` and `sudo -n docker inspect …` (`UPG_DOCKER`). If `UPG_F2B` or `UPG_DOCKER` is missing, the page shows "no permission" for that part. On hosts with nginx the detection also reads the configuration files under `/etc/nginx` (`find` and `grep`) and the host's addresses (`hostname -I`), both without sudo (reverse proxy, see the user guide). Everything is read-only. **The Mailcow ban list needs no sudo rule:** it is read through its web address, not over SSH (see the user guide, "Attackers"). A Mailcow host needs `UPG_F2B` only if fail2ban also runs on it.

**`UPG_F2B_W` (only for setting up fail2ban):** Administrators can switch on jails in the tab "Administration → Security → fail2ban". For that the program writes exactly one file, `/etc/fail2ban/jail.d/upgrader.local`, with `sudo -n /usr/bin/tee /etc/fail2ban/jail.d/upgrader.local` (the content arrives on standard input), has fail2ban check the configuration with `sudo -n /usr/bin/fail2ban-client -t` and loads it with `sudo -n /usr/bin/fail2ban-client reload`. Afterwards it reads with `status` (`UPG_F2B`) whether the jails run. If a step goes wrong, it restores the previous state of the file (again with `tee`, or with `sudo -n /usr/bin/rm -f /etc/fail2ban/jail.d/upgrader.local` if the file did not exist before) and reloads fail2ban once more. "Remove file" uses `rm -f` and `reload`. A file of the same name that does not start with the marker `# Managed by server-upgrader` is left alone. All four commands have fixed paths and arguments without placeholders, so the rule applies unchanged on every host. **Installing fail2ban (button "Install fail2ban") needs no additional rule:** it calls `apt-get update` and `apt-get install fail2ban` in the same form as the updates, and `UPG_APT` allows that. Without `UPG_F2B_W` the page reports "No permission" and nothing changes on the host. **Important for security:** whoever may write the file `jail.d/upgrader.local` can make fail2ban run commands as root through an own `actionban = …` line, because fail2ban runs its actions as root. The rule is therefore as powerful as `UPG_APT` and `UPG_DOCKER`. The program itself writes only `enabled`, `bantime`, `findtime`, `maxretry` and `ignoreip` per jail from a fixed list of jails (on a reverse proxy, additionally on request the two fixed jails for the websites with the access logs that the detection found and an empty `action`; that needs no further rule either), but `sudo` cannot restrict the content that `tee` receives. That is why only administrators may set things up, and anyone who does not need it leaves `UPG_F2B_W` out: detection, the attacker list and everything else keep working without the rule. If the user signs in as `root`, no rule is needed.

**`UPG_F2B_FIND` (only for the "Website" column of the attacker list):** When an address is blocked for the first time by one of the two jails of the reverse proxy (`upx-proxy-login`, `upx-proxy-scan`), the program looks up once which website it last requested and keeps the result in its database. It is still there after the access logs have long been rotated. With CloudPanel, however, the logs belong to the user of the respective website (`/home/<user>/logs/nginx/access.log`), and the Upgrader user cannot read them. A sudo rule for `grep` would be too broad: `sudo` cannot restrict the files to logs, so the user could read any file. That is why there is a small script that accepts **only one address** (only digits, `a`-`f`, `:` and `.`, anything else ends it with an error), reads only these access logs (per website the current file and `access.log.1`) and prints per file the last three lines that start with exactly this address. It changes nothing. You create it once on the reverse proxy host and release only this script:

```
sudo nano /usr/local/sbin/upgrader-logfind      # paste the content below
sudo chown root:root /usr/local/sbin/upgrader-logfind
sudo chmod 755 /usr/local/sbin/upgrader-logfind
```

Content of `/usr/local/sbin/upgrader-logfind`:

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

The file must belong to `root` and must not be writable by others, otherwise the Upgrader user could change it and run it as root through `sudo`. If the script or the rule is missing, the column stays empty ("–") and everything else keeps running; the program only notes it in its log. The script searches only under `/home/*/logs/nginx/` and `/var/log/nginx/`. If the access logs are elsewhere, the column also stays empty. It only searches when an address is newly blocked, at most six addresses per query, with a 20 second time limit per address. If the user signs in as `root`, the rule is not needed, only the script. The Mailcow ban list has no website information, Mailcow reports only the address.

Notes on the syntax: in `sudoers` the characters `=`, `:` and `,` in command arguments must be protected with `\`, hence `DEBIAN_FRONTEND\=noninteractive` and `DPkg\:\:Lock…`. Check the file with `sudo visudo -cf /etc/sudoers.d/upgrader-remote` and set the mode to `440` (`visudo` does that itself).

`command -v reboot` shows the path of `reboot`. On current systems `/sbin` is a link to `/usr/sbin`, then one entry is enough.

## 4. Test (on the Upgrader server)

```
ssh -i <key> upgrader-remote@HOST 'sudo -n -l'
```

shows the allowed commands. Then press "Check" for the host in the web UI and afterwards "Start Linux updates". If a command fails, the run shows `sudo: a password is required` or `command not allowed`. Then a line in `sudoers` does not match the command that appears after `=== $ …` in the run. Copy it from there and adjust the rule.

What works even without sudo: the check for a reboot and the boot ID (read only), `apt list --upgradable` (with the state of the last package list update) and reading the load during the reachability check (`cat /proc/loadavg`, `/proc/cpuinfo`, `/proc/meminfo` and `df -kPl`, read only, any user may do it; nothing for it in the sudo rules). The same applies to the space check before a run (`df -kPl /var/cache/apt/archives /` for Linux updates, `df -kPl /var/lib/docker` for Docker and Mailcow runs, preceded by `test -d`). Without sudo, upgrades, Docker updates (unless the user is in the `docker` group, which also means root rights) and the reboot fail.

## 5. Further hardening

- On the host, turn off SSH sign-in with a password (`PasswordAuthentication no`) and set `PermitRootLogin no` once the Upgrader server no longer connects as `root`.
- Set up the host's firewall so that port 22 can be reached only from the address of the Upgrader server (and your own).
- Renew the key on the Upgrader server regularly: generate a new one under "Administration → SSH key", distribute it, delete the old entry from `authorized_keys`.
- Check in the host's `/var/log/auth.log` that only the expected commands run.

Status: The `apt` rules, the check for new updates, reading the boot ID and the reboot with `sudo -n reboot` have been tested on a real Debian 13 host with a German locale (9 December 2026, Server Upgrader 0.5.3). The Docker Compose update with the `UPG_DOCKER` rule has been tested on the same host (17 December 2026, Server Upgrader 0.5.4): listing the projects, pulling the images, recreating the container, the container check and the rollback help all ran through with `sudo -n docker …` without a password. The Mailcow rules have not yet been tested on a real host with a restricted user. Try the rules on a test host first, and always change a rule with `visudo`, never in an editor without a syntax check.
