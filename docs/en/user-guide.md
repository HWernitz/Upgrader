# User guide

*English translation of [benutzerhandbuch.md](../benutzerhandbuch.md). If the two differ, the German version is authoritative. Names of buttons and menu items are given as they appear in the English web UI.*

## Signing in

Sign-in uses a user name or email address and a password.

- User names may contain upper and lower case letters and keep their spelling. For sign-in and uniqueness, case does not matter: "Anna", "anna" and "ANNA" are the same account. The password, in contrast, is strictly case-sensitive.
- The email address is optional. Everyone enters it themselves under "My account", administrators also when creating or editing a user. It is unique. As long as the mail server has not been tested (see "Confirm the email address and forgot password"), it counts as before and no confirmation emails go out. Once it is tested, an address counts as a sign-in name and for alerts only when the user has confirmed it (green tick "✓ verified").
- The sign-in page shows "Forgot password?" as soon as the mail server is tested. A link arrives by email (valid for one hour, only once) with which you set a new password. This works for all roles, but only with a confirmed address. Two-factor sign-in stays in place: it can never be reset by email (an administrator can do that, or you use a recovery code).
- After 5 failed attempts for an account (name and email count together) or 20 per IP address, sign-in is locked for 10 minutes. If an address stands out like this repeatedly (default: three times within 24 hours), it is put on the sign-in block for 30 days (see "Sign-in block"; the values can be set) and sees only "This address is blocked".
- The sign-in page appears in the language of your browser (header `Accept-Language`) if it exists, otherwise in German. After signing in, the language from "My account" applies, see "Languages".
- If the account has two-factor enabled, entering the code follows after the password (see below).

## Overview

The start page shows tiles at the top: Hosts, Last run successful, With error, Running now, Not reachable, Updates (Linux updates on top, Docker updates below) and Reboot required. Below is one card per host. The page refreshes automatically as long as the tab is visible (every 5 seconds). The server sends new cards only when something has changed.

A host card shows:

- the status of the last run and the reachability ("Reachable since …", red on an outage),
- below it small tags with the **load** of the host: "Load 0.40", "RAM 25 %" and "Disk 61 % (/)" (the fullest disk). Yellow and red show when things get tight (see below). Hovering shows the details, for the disk all disks,
- the update kinds with schedule ("Linux update" for apt, "Docker Compose update", "Mailcow update"). Compose and Mailcow appear only if they exist on the host and are enabled,
- the pending apt updates, see below,
- buttons: **Start Linux updates** (only if apt updates are pending), **Start Docker updates** (only if images with a new version were found), **Start Mailcow updates** (only if Mailcow has an update, with confirmation), **Info**, **Check**, **Reboot** (green, with confirmation), **Pause** (depending on role). The update buttons start the respective run immediately and take you back to the filtered dashboard. They appear only for operators and administrators and only for hosts that are not paused.

### Groups

Hosts can be organized into groups (e.g. "Hetzner", "Home network"). A host is in at most one group, otherwise it is under "No group". You create groups under "Administration → Groups", rename them, order them with the arrows ▲ ▼ (the order applies in the host list, overview and selection fields; new groups go to the end) or delete them (the hosts are kept). As long as there is no group, nothing changes in the views.

- **Host list:** The table is divided by groups. You put a host into a group by dragging the row onto another group or via the selection field in the row (the selection field also works on touch devices). In the host form there is the field "Group".
- **Overview:** The host cards are below the group names. A click on the arrow collapses or expands a group (the browser remembers this). The bar "Group" filters to one group and can be combined with tag and state (`/?group=3`, 0 stands for "No group"). Arranging by dragging applies within a group. Whoever may edit hosts also drags a card onto another group and thereby puts the host there; as long as no filter applies, empty groups also stay visible for that ("No group" takes the host out of its group again). The number next to the group name updates immediately, the order of the cards in the target group is saved for you.
- Above the host list and the overview there are "Collapse all" and "Expand all".
- Groups may be edited by everyone with the role Administrator or editor, as with hosts (whoever may change hosts).

### Tags, filters and your own order

- **Tags:** In the host form (section "Connection") you enter any number of tags, separated by commas, for example "Production, Customer A, Mail". At most 12 per host are allowed, each at most 30 characters of letters, digits, spaces and `- _ . / + :`. Case does not matter, duplicates are dropped.
- **Filter:** Above the host cards there is a bar with all tags and the number of hosts. A click shows only these hosts, the tiles at the top then also count only them. "All" removes the filter. A click on a tag of a card or in the host list filters likewise.
- **Filter by state:** The tiles at the top are filters. A click on "Linux updates" or "Docker updates" (both in one tile), "Not reachable", "With error", "Running now", "Last run successful" or "Reboot required" shows only the matching hosts, a second click on the same tile (or on "Hosts") removes it. The filter can be combined with a tag: the tiles then count within the tag, the tag bar counts within the state. Both are in the address (`/?tag=Mail&status=pending`), so the view can be bookmarked. The filter applies only to the display, automatic refresh keeps it.
- **Arranging:** Host cards can be dragged with the mouse (by the handle ⋮⋮ or anywhere on the card) and placed somewhere else. The order is saved immediately and applies **only to you**, every user has their own. New hosts appear at the end. With a filter set, you rearrange only the visible hosts, the others keep their places. While dragging, the automatic refresh pauses briefly.
- On touch devices (phone, tablet) each card shows two buttons "◀ Forward" and "Back ▶" and the handle ⋮⋮ is omitted. A tap moves the card by one place within its group, it is saved immediately. On the computer the buttons do not appear, there dragging with the mouse applies.

### From the dashboard to the host

The host name on the card is a link to the host list. It jumps to the host's row, expands its group and briefly highlights the row. The link exists from the role Operator on (whoever may start runs), for all others the name is plain text.

### Pending updates

The line "Updates: 3 available, of which 1 security" shows how many apt updates are ready. Yellow means there are some, green: all up to date. A click on the line (or on **Info**) opens a list of all packages with old and new version, security updates are on top and marked (at most 200 packages per host are stored). If you hover over the line, you see the time of the check and the first 15 package names. If the line is missing, the host has not been checked yet.

**Docker images:** Hosts with Docker and Compose get the line "Images: 2 with a new version" below it (without the Mailcow containers, which count for the Mailcow update). For every running Compose container the tool compares the digest (the checksum) of the local image with the one the registry reports for the same tag (for Docker Hub with a HEAD request using curl, otherwise `docker buildx imagetools inspect`). Nothing is pulled and nothing is changed. A click on the line shows the affected images with their project, the info window also lists the images that could not be compared, with the reason (pinned to a digest, built locally or without a registry digest, registry did not answer). It is checked together with the apt updates (every 6 hours, setting "Interval of the update check"), after every Compose and Mailcow run (so that "1 with a new version" does not stay after the images have been pulled) and with the button "Check". Prerequisite: `curl` on the host (for Docker Hub) and Docker's buildx plugin (`docker buildx version`, for other registries). A Docker account is not needed: Docker Hub does not count HEAD requests towards the rate limit (anonymously about 100 queries per 6 hours and IP address), so the check stays under the limit even with many images and an often pressed "Check". If a registry still reports the limit, it appears in the info window, the next regular check (default every 6 hours) makes up for it. Limit: a container that still runs with an old image although the tag has already been pulled anew locally shows "up to date".

The check is read only (`apt list --upgradable`), nothing is installed:

- regularly for every active host with apt, by default every 6 hours (changeable under "Administration → Settings → Check for updates", 0 turns the regular check off),
- after every Linux update,
- immediately with the button **Check** (from the role Operator on).

If `sudo` is set up for the host, the package lists are refreshed first. Without sudo the state of the last update applies, which Debian and Ubuntu usually renew themselves daily. Docker images are not checked here.

### Host load

With the "Reachability check" module, the program also reads the load of the host on every check (every 5 minutes by default), over the same SSH connection: the **load average** of the last 1, 5 and 15 minutes with the number of cores, the **memory** (used = total minus "available", as with `free`) including swap, and the **local disks** with size, used and free. There is no agent on the host and nothing runs with `sudo`; only `/proc/loadavg`, `/proc/cpuinfo`, `/proc/meminfo` and `df` are read.

- **On the host card** there are three tags: load (the value of the last 5 minutes), RAM in percent and the fullest disk with its mount point. RAM and disk turn yellow from 75 % and red from 90 %. For the load, the value per core counts: yellow from 2, red from 4. Hovering shows the numbers and when they were measured.
- **In the info window** (button "Info") the section "Load" shows bars for memory, swap and every disk.
- **Latest state only:** there is no history of the values. For a paused or unreachable host the tags are hidden (the values would be old); the info window shows the last state with the time of the measurement.
- **The processor appears as load, not as percent.** A percentage would need two measurements some time apart and would make every check longer.
- **Disks:** local file systems count. Network drives (NFS and similar), tmpfs, overlay (Docker containers), snap images and the kernel's pseudo file systems (for example `efivarfs` under `/sys/firmware/efi/efivars`, which is tiny and always looks "almost full") are left out, several mount points of the same file system appear once (with the shortest path). `df` runs with a time limit of 5 seconds so that a hanging drive cannot hold up the check.
- **Reachability does not depend on it:** a host counts as reachable when the SSH connection succeeds. If the load cannot be read (for example without `/proc`), the host stays reachable, there are just no tags.
- **The response time in the history** now measures the SSH login including this short read; the difference is a few milliseconds.
- The REST API (`load` per host) and `/metrics` (`upgrader_host_load_average`, `upgrader_host_memory_*`, `upgrader_host_filesystem_*`) deliver the same, see [API](api.md).

#### Disk almost full: alert and space check before runs

Two thresholds and a minimum free space under "Settings → Monitoring and runs → Host disks" (all adjustable, 0 = off):

| Value | Default | Effect |
|---|---|---|
| Warning from | 80 % | Alert of the type "Host disk almost full" as soon as the **fullest** disk of the host reaches the threshold |
| Urgent from | 90 % | Second alert, with high priority for ntfy. Must be above the warning threshold |
| Minimum free before a run | 500 MiB | If less is free, the run does not start |

- **Alerts:** one alert when rising to warning and one when rising to "urgent". When the value drops **3 percentage points below the threshold**, "back to normal" follows. This margin keeps a disk that hovers around the threshold (loading images, cleaning up) from alerting on every check. Going from "urgent" back to "warning" produces no alert. Each user chooses who gets the alerts under "My account → Alerts for me"; they follow the quiet hours like the other types. The warning only comes with the module "Reachability check", because the value comes from that check. If a disk is already above the threshold at the first measurement after the update to 0.5.5, one alert is sent.
- **Space check before runs:** before a Linux, Docker Compose or Mailcow run starts, the program reads the free space on the host once more (read only, no sudo). For **Linux updates** the smaller value of `/var/cache/apt/archives` (downloaded packages) and `/` (unpacking) counts, for **Docker and Mailcow runs** `/var/lib/docker` if that directory exists (if Docker lives elsewhere, nothing is checked). If the free space is below the minimum, the run does not start: it ends as "failed", the log says how much is free and what is required, and the error alert goes to everyone who gets "failed runs". If the disk is only above the warning threshold, the log shows a note and the run starts. If the host is unreachable or nothing can be read, the run starts as before; a check that does not work never holds up a run. The reboot is not checked.
- **Colours on the cards** stay at 75 % and 90 % regardless of these settings (only a reading aid). The thresholds only control the alerts and the space check.

### Info window

If a Linux update aborts for a known reason (packages would be downgraded, apt locked, dpkg interrupted, no disk space, dependencies not met), a red notice with the next step appears at the top of the window. The same sentence is at the start of the error notification.

The button **Info** shows a summary of the last finished run each of apt, Docker Compose and Mailcow. It is calculated from the stored log when opened, so it also works for older runs.

- **apt:** updated packages with old and new version, newly installed, removed and skipped packages with the reason (held back or phased rollout).
- **Docker Compose:** updated and unchanged projects, skipped projects with the reason (Mailcow, excluded, no Compose file), removed old images and freed space, errors, and per project the images that changed ("Rollback help", see below).
- **Mailcow:** whether the Mailcow code was current, newly pulled images and how many were already current, started containers, warnings from Docker Compose, errors.
- **Reboot:** the last lines of the log.

From there a link leads to the full log.

### History

On each host card a small line next to "Updates" shows how the number of open updates developed over the last 14 days (yellow: updates open, green: all up to date). Below it says for how many days updates have been open without a break and whether the trend is rising or falling; the line only appears while the host has open updates right now (if security updates are open, it is about those). For reachability, a bar with one field per day shows whether the host was reachable (green), had an outage (red) or has no measurement (gray). A click on the line opens the page **History** for this host.

The page "History" (menu at the top, for all roles) shows for 7 days, 30 days or 1 year, for all hosts or one:

- **Open updates** per host as lines (for a single host additionally the security updates; with more than five hosts the charts "Open updates" and "Response time" show only the five with the highest values, a notice names the number of hidden ones, a single host can be chosen at the top),
- **Reachability** as a daily bar with a percentage,
- **Duration of the Linux updates** as columns; runs that took more than twice as long as usual are yellow.

Further down are the statistics:

- **Success rate of the runs** per week, plus a table per host (runs, successful, failed, not reachable, rate).
- **Why runs fail:** the most frequent causes, recognized from the stored log. "Other error" means: no known cause.
- **Updated packages** and **Docker images pulled** per week (since recording began).
- **Most frequently updated Linux packages:** the 10 packages that were updated in the most Linux updates in the selected period, with bars, number of hosts (for "All hosts"), last update and last version change. Newly installed packages do not count. The numbers come from the stored logs of the runs and therefore reach back only as far as the runs are kept (setting "Keep runs", default 90 days).
- **Time to patch:** per host, since when security updates have currently been open, how many were applied in the period and how long that took on average and at most. It is measured between two update checks, so the accuracy corresponds to the check interval.
- **Reboot backlog:** how long a host showed "Reboot required" until it was rebooted.
- **Response time** of the reachability check (duration of the SSH sign-in), daily average per host.

The measurements arise during the update check (default every 6 hours), the image check and the reachability check and are kept for a year. They begin with the version that introduces them, there is nothing earlier. Only the run duration and the ranking of updated packages come from the stored runs and reach back as far as these are kept.

## Hosts

Under "Hosts" are all hosts with schedules, last run and actions. The actions are arranged in two rows: at the top the runs ("Linux update now", "Docker Compose update now", "Mailcow update now", "Reboot"), below the management ("Pause", "Edit", "Delete").

### Create or edit a host

Administrators create hosts on the page "Hosts" via "+ New host" (the dashboard no longer has a button for that). The form has these sections:

- **Connection:** name, address, port, SSH user, optionally key file (empty = the server's key), "Use sudo" (commands run with `sudo -n`).
- **apt:** on/off, schedule, `full-upgrade` instead of `upgrade` (may remove packages), `autoremove`, take the new version for changed configuration files instead of the existing one (default: keep the existing one). **Allow downgrades** appends `--allow-downgrades` to `upgrade`/`full-upgrade`. Without the option apt aborts if a package source offers an older version (message "Packages were downgraded"). Turn on only if the downgrade is wanted, for example after a change of package source. The button **Check host** in the Connection section is highlighted because you need it first when creating.
- **Language of the apt output:** The program always starts `apt-get` with `LC_ALL=C`, so the log is in English on every host, even if the host is set to German. Only then can the Info window read the packages, the count line and the hints for aborted runs. The variable is placed in front of `sudo`, so the sudoers rules for restricted rights stay unchanged. German logs from before are still evaluated (packages, count line, the statistic "Most updated packages"); the hints for aborted runs and the failure causes in the history only know the English messages there. A successful run whose log is in another language (for example French from before the change, or because `sudo` on the host does not pass `LC_ALL` on) shows the notice "The log is not in English, so the summary cannot read it" in the Info window instead of "No package changes, everything was up to date". The packages are then listed in the full log. For failed runs the notice does not appear, the status shows the cause there.
- **Docker Compose:** on/off, schedule, exclude projects (as a selection with ticks that "Check host" loads), remove old images, container check after the update (see below).
- **Mailcow:** on/off, schedule, installation path.

The button **"Check host"** in the Connection section checks in one go whether the host is reachable, whether Docker is installed, which Compose projects exist and whether Mailcow runs on it (Docker project with "mailcow" in its name or `/opt/mailcow-dockerized`). The projects appear as a selection under "Exclude projects": tick = is updated, no tick = excluded, applied with "Save". Mailcow's projects cannot be selected, they run via the Mailcow updater. The sections Docker Compose and Mailcow appear only if what was found matches. If no Docker is found, both stay hidden and Compose is switched off. A Mailcow path that was found is entered if the field is empty.

### Runs by schedule only when there are updates

A run by schedule starts only if there is something to do. When it is its turn (after the maintenance window, the free host and the limit on simultaneous runs), the service checks afresh via SSH shortly before, like the button "Check":

- **Linux update:** at least one package can be updated. Before the check the package lists are refreshed, with sudo as before, without sudo as root (otherwise the state of the last update applies).
- **Docker Compose update:** at least one image of a project that is not excluded has a newer version at the provider. Images pinned to a digest and locally built images do not count, because a `pull` never brings anything new there. If the registry did not answer for an image, the run happens anyway.
- **Mailcow update:** `./update.sh --check` reports an update, or an image of the Mailcow containers is newer (as with the button "Start Mailcow updates").

If there is nothing to do, **no run** is created: it appears neither under "Runs" nor in the summary, and there is no notification. The host card on the dashboard does show the result of the check (e.g. "All up to date", the time is in the tooltip), and the service writes "Run by schedule skipped" in its log. If it cannot be checked unambiguously (host not reachable, check failed), the run starts as before so that an error is reported and no update stays pending. Runs by hand ("Run now", the buttons on the dashboard), via the REST API and the reboot always start.

### Maintenance window and order

In the host form under "Maintenance window and order" you set when the host may be updated **automatically**: start and end (e.g. 02:00 to 05:00) and the weekdays (none ticked = every day). If the end is before the start (22:00 to 02:00), the window extends past midnight, the weekday belongs to the start. Both times empty = any time.

- If a schedule becomes due outside the window, the run waits and starts as soon as the window begins. It waits at most 8 days, after that it is discarded. Waiting runs are lost if the service restarts.
- **Only one run at a time runs on a host.** If another job is running (for example the Linux update while Docker Compose becomes due), the second waits until the host is free. If several wait, the order is **Linux update, then Docker Compose update, then Mailcow update**: if all three are set to the same time, the Linux update starts first, then (as soon as it is finished, even with an error) the Compose update, lastly Mailcow. A run by hand ("Run now", "Start Linux updates" and so on) does not queue: if something is already running on the host, the message "A run is already in progress on this host." appears, and the regular checks skip a host with a running job.
- **Priority** (1 to 999, default 100): If several runs wait, the smaller number comes first, with the same number by host name. Under "Settings → Automatic runs" "Simultaneous runs" limits how many hosts work at the same time. With 1 the hosts take their turn one after the other, for example first the database server (priority 10), then the application servers (priority 20). Default 0 = unlimited as before.
- "Run now" by hand ignores window and limit and does not count towards the limit. The priority does not wait for the outcome of another host: if a run fails, the others follow anyway.
- The host list shows the window next to the schedules that are set. On the host cards of the dashboard, in contrast, the time at which the run really starts is shown: if a schedule becomes due outside the window, the card shows the start of the window ("Mondays at 02:00" instead of "Sundays at 03:00"), with changing times the "Next start". The tooltip names the schedule that is set.

You choose schedules conveniently (daily, weekly, monthly, never or your own cron expression with 5 fields). They apply in the time of the machine the service runs on. Missed runs (service was off) are not made up, runs outside the maintenance window, on the other hand, wait for the window.

### Container check after the update

If "check the containers after Compose and Mailcow updates" is ticked in the host form (default), the service waits 10 seconds after each Compose project and after the Mailcow update and then checks all containers of the project. Counted as errors are:

- containers in a restart loop or with state `dead`,
- containers with state `unhealthy` (if the image has a health check),
- finished containers with an exit code other than 0 (containers that finish with exit code 0, such as one-off tasks, are fine).

In the log the step appears as "Check containers (after 10 seconds)" and ends on success with "All containers fine.". If the check finds something, there is one line "Error: container …" per problem in the log and in the info window, the run counts as failed, and the usual error notification goes out. The check is a snapshot: a container that crashes only after minutes or whose health check fails only later is not noticed. Very old Compose versions that do not know the output format are skipped without an error.

### Rollback help

Compose updates have no automatic rollback and there is no button for it: if a new image has converted data (for example a database), rolling back only does damage. So that you do not have to search in an emergency, the run writes down what has changed. Before and after the update of each project it reads which images run in the project. If one has changed, the run's log contains a section "Rollback help for project …" with:

- each changed image as "name old number → new number",
- the commands with which you go back by hand: make the old image available under its name again (`docker tag …` if it is still on the host, otherwise `docker pull …@sha256:…` and `docker tag …`) and start the project without pulling anew (`docker compose … up -d --pull never`),
- two notes: if "Remove old images" is on, the old image is deleted after the run, then only the digest from the registry helps. And: rollback works only as long as the new image has not converted any data, otherwise a backup of the data is needed.

The tool never runs these commands itself. In the host's info window, the last Compose run shows the list of changed images, with a link to the full log. The project in which server-upgrader itself runs is excluded. Locally built images have no digest, for them there is only the way via the old image on the host. Runs from before version 0.4.0 have no section.

### The server on which server-upgrader itself runs

If the tool runs as a Compose project on one of the hosts, it must not restart itself in the middle of a run during a Compose update. For that, enter the tool's Compose project name in the host form (section Docker Compose update) at **"server-upgrader runs here"** (usually the folder name, e.g. `server-upgrader`, visible with `docker compose ls`). For this project the following then applies: it is processed last, the new image is pulled (an image that is in no registry because it was built locally or loaded with `docker load` is not an error, then the existing one applies), and the run ends successfully with the note "server-upgrader restarts in 20 seconds". Afterwards the tool restarts itself with a detached command (`docker compose up -d`) and is briefly unreachable. The version that performs the update triggers the restart: if it still has the bug in which the restart silently did not happen (fixed after 0.3.2, see the change log), restart the project by hand on the host this one time (`docker compose -f <Compose file> up -d`, the new image is already pulled). There is no container check for this project, you see on the page whether it is up again. There can be only one own server: if a host is set that way, the field disappears on all other hosts (and saving with a project name is rejected). If another host is to become the own server, first empty the field on the previous one. **Reboot of the own server:** The confirmation warns that the tool restarts with it. Beforehand the service remembers the boot ID and the kernel. After the start it compares them, closes the run as successful with "Reboot confirmed" and resets the reboot notice. If the machine has no new boot ID (for example only the container was ended), the run remains an abort. If the service does not run via Docker on the same host, this does not apply.

### Mailcow

Mailcow is its own kind of update with its own schedule and its own button. The Mailcow project is skipped by the normal Compose updates and runs via `./update.sh --force`. According to the Mailcow documentation, `--force` is "unattended, but unsupported": prompts, also for major updates, are omitted. A backup should run before automatic Mailcow updates.

**Button only with an update:** On the dashboard cards "Start Mailcow updates" appears only if Mailcow has an update. Two things count as an update: `./update.sh --check` reports a new Mailcow version (read only: it asks GitHub for the latest state and compares it with the installed one, it changes nothing), or at least one image of the Mailcow containers has a newer version at the provider. The check runs at the interval of the update check (default 6 hours), after every Mailcow run and with the button "Check" of the host card. The state is on the card in the line "Mailcow: …" ("Update available", with new images with a number like "Update available (2 new images)", "Up to date", "Not checked yet"). A click on the line shows the affected images in the info window. If the check fails (for example GitHub not reachable or `update.sh` without rights), "Check failed" appears there, the reason appears when hovering, in the info window (the line can then be clicked) and in the service log. The button still follows the last known state: an earlier result of `update.sh --check` and new images of the Mailcow containers count even then. The images of the Mailcow containers count only here, not under "Docker updates": the Docker run skips the Mailcow project, the new images are pulled only by the Mailcow update. Which containers belong to Mailcow is decided by the project name (contains "mailcow"), and only if a Mailcow path is entered for the host. Mailcow images that could not be compared appear nowhere; there `update.sh --check` decides. This does not change the schedule for Mailcow updates and "Mailcow now" in the host list.

### Reboot

Operators and administrators see the button "Reboot" (with confirmation). **As long as a run is in progress on the host** (Linux update, Docker Compose update, Mailcow update or another reboot), the button is gray and locked; the tooltip says what is running ("Locked: Linux update running."). The dashboard reloads every 5 seconds, the button becomes free again by itself as soon as the run is finished. The same applies to "Start Linux updates", "Start Docker updates", "Start Mailcow updates" and "Check" on the dashboard and to "Linux update now", "Docker Compose update now" and "Mailcow update now" on the page "Hosts". So a reboot is never queued or delayed, so that it does not trigger unnoticed at another time. The server additionally refuses a reboot during a run itself ("A run is already in progress on this host."), in case someone has an older page open. The reboot runs as its own run and appears in the log. The command is simply `reboot` (with `sudo -n` if "Run commands with sudo" is on, beforehand a test checks whether sudo works without a password). That the host drops the SSH connection is normal and not an error. The run reads the host's boot ID beforehand (`/proc/sys/kernel/random/boot_id`, it changes with every start) and after triggering waits until the host answers again. The run counts as successful only if the host is back with a **new boot ID**; the log says "Reboot confirmed" with the waiting time and kernel (with a kernel change also the old one). If the host is still running with the same boot ID after four minutes, the run ends with an error ("The reboot did not take place"), then usually rights are missing (sudo, user). If it does not come back after ten minutes, it also ends with an error. "Reboot required" is reset only after a confirmed reboot. The monitor does not report the host as down during the waiting time. Who triggered the reboot is in the service log.

### Reboot notice

After a successful Linux update it is checked whether a reboot is needed: Ubuntu creates `/var/run/reboot-required` for that, Debian does not. So a newer installed kernel in `/boot` also counts as a reason for a reboot (comparison with `uname -r`). If a reboot is needed, the host shows "Reboot required", and a notification goes out once (not again with every run). If you restarted the server directly at the device or via the console, you delete the notice by hand: on the host card in the overview and in the host list with "Done" or in the host form (edit host) with "Reset reboot notice". Nothing is executed on the server, the action appears in the audit log. After a reboot via the button it is reset automatically, or the next apt run resets it.

### Pause

Administrators can pause a host. It then gets no scheduled updates, is not checked for reachability (no alert), and manual runs and reboots are locked. It appears dimmed with "Paused", its settings are kept.

## Runs

The page "Runs" lists the runs, newest first, 50 per page. With "Older →" and "← Newer" you page, with the selection fields at the top you filter by host, status, kind and trigger. The column "Triggered" shows whether the run came from the schedule ("Schedule"), was started by a user in the web UI ("by hand · name") or from the command line. Runs from before version 0.4.0 show "unknown". The same is on the page of the single run. The list refreshes automatically and keeps filter and page. A click on the number opens the full log, live for running runs. The stored log is cleaned up: color codes, progress bars, the spinner lines of Docker Compose, layer progress when pulling and repeated status lines are dropped. Old runs are deleted by the service itself (see [Configuration](configuration.md#retention-of-runs)).

## Roles

| Role | May |
|---|---|
| Viewer | view overview, hosts and runs |
| Operator | like Viewer, plus start updates immediately, check for updates, reboot, mark reboot notices as done, create a backup ("Administration → Backup", only the button "Back up now") and view the page "About" |
| Administrator | everything, also create/change/delete/pause hosts, manage users, generate SSH keys, change settings |

The accesses of the [REST API](api.md) have the same rights: "Read only" like the Viewer, "Operator" like the Operator. The rights are checked on the server with every request, not only by hidden buttons. A change of role applies immediately. The last administrator can neither be deleted nor demoted, and nobody deletes themselves.

## Users (administrators)

Under "Administration → Users" you create users (name, optionally email, password, role), change roles and email addresses (the list shows "✓ verified" or "not confirmed" next to the address, for an unconfirmed address there is the button "Send confirmation"), set passwords (the user is signed out everywhere), reset two-factor and delete users. User names contain only letters, digits and `.`, `_` and `-`, at most 32 characters, no "@".

## API access (administrators)

Under "Administration → API access" you create accesses for the [REST API](api.md). Give a name, the role ("Read only" or "Operator", who, like an Operator in the web UI, may start runs, check for updates, reboot, reset reboot notices, trigger a backup and read the system information; only an administrator can restore in the web UI) and the validity (30 days, 90 days, 1 year, unlimited) and click "Create". The **token is shown only once** on the page afterwards: copy it immediately, it is not shown again (only a hash is stored). If it is lost, you revoke the access and create a new one. The list shows for each access role, creation, expiry ("expired" is marked) and last use; "Revoke" deletes the access immediately. Creating and revoking appears in the audit log, runs started by the API show "API · name" in "Triggered". If the module "REST API" is off, a notice appears at the top (turn it on under "Settings → Modules").


## Security (Administration → Security)

Everything about blocked addresses and fail2ban is under **one** menu entry, "Administration → Security", on tabs. Each role sees only the tabs it may use:

| Tab | Who | Content |
|-----|-----|---------|
| Attackers | administrators | the attacker list: addresses that `fail2ban` or Mailcow have blocked on the hosts, with search, filter and text list |
| Lists for firewalls | administrators | lists that a firewall fetches by itself |
| Querying the hosts | administrators | result of the last query per host |
| fail2ban | operators and administrators | service detection and setup per host |
| Sign-in block | administrators | addresses that stood out at sign-in to this program through failed attempts |

The first four tabs exist only with the module `fail2ban` switched on; the sign-in block does not need it. **The sign-in block protects the sign-in of this program; the tab "Attackers" shows what `fail2ban` has blocked on the hosts.** The menu entry opens the first tab the role may see. Every tab has its own address (`/attackers`, `/attackers/feeds`, `/attackers/sources`, `/f2b`, `/ip-blocks`), so bookmarks stay valid. The permissions are the same as before.

## Sign-in block (administrators)

Under "Administration → Security → Sign-in block" you find the list of blocked addresses (formerly "Blocked addresses" and "Blocklist"). An address is put on it **automatically** when it has stood out several times (default: three times) within the time window (default 24 hours) through the lockout after failed attempts (10 minutes, see "Signing in"), at sign-in, with the two-factor code or with invalid API tokens. Then it counts as blocked, by default for 30 days: sign-in, two-factor, "Forgot password" and the API answer only "This address is blocked", even with the right password. **Every further attempt extends the block** by the set duration from that attempt; whoever stops is free again after that. For IPv6 the whole /64 network counts.

For each entry the table shows the network with its length (for example `58.16.23.12/32`), whether it was created automatically or by hand, since when, until when ("until released" for entries by hand), the number of attempts from there and a note. You can:

- **Delete entries** ("Delete"). The address can sign in again right away.
- **Block addresses or networks by hand.** Always give them with a subnet: `58.16.23.12/32` blocks a single address, `58.16.0.0/16` a whole network (without a length, exactly one address is meant). Entries by hand do not expire. Not possible are non-public addresses, networks that are too large (smaller than /8 for IPv4, /32 for IPv6) and anything that includes the address you are currently coming from.
- **Maintain exceptions:** Addresses and networks on this list are never blocked, for example your own office. An exception takes precedence over every block, including one created by hand. A new exception removes the entries that lie entirely within it.

Never blocked automatically are non-public addresses (home network, Docker network, loopback) and addresses from which someone has signed in successfully within the set block duration (default 30 days). Behind a reverse proxy the list needs `trust_proxy: true` in the configuration, otherwise the program sees only the proxy's address. All changes are in the audit log. If nobody can get in any more, `server-upgrader unblock ADDRESS` on the server takes the address off the list (with a length, for example `58.16.0.0/16`, exactly that entry; without a length all entries that include the address).

**Setting the values:** Under "Administration → Settings → Sign-in block" administrators set three numbers: the **block duration** in days (1 to 3650, default 30), how many **short lockouts** it takes to be added (1 to 20, default 3; 1 means already the first time) and the **time window** in hours in which they count (1 to 168, default 24). The values apply immediately, but only to new blocks and extensions: entries already on the list keep their end. Lowering the values therefore releases nobody; delete the entry for that. "Reset to file values" restores 30 / 3 / 24. There is no switch to turn the list off; for the mildest setting use 20 short lockouts.

## Attackers (administrators)

Under "Administration → Security → Attackers" you find the attacker list: the addresses that `fail2ban` or Mailcow block on your hosts. `fail2ban` forgets a block as soon as its ban time is over (often 10 minutes to an hour). So at every reachability check (default every 5 minutes) the program asks over SSH what is blocked right now and keeps a record. This builds a list of your own that reaches back much further.

- **What is read:** `fail2ban-client status` and `fail2ban-client status JAIL`, read only. The program does not block or unblock anything on the hosts. The query uses a second SSH connection, and on the hosts the SSH user needs a sudo rule for it (`UPG_F2B`, see [Restricted rights](restricted-rights.md)). Hosts without fail2ban or without the rule keep running normally and are only asked again about once an hour.
- **Mailcow:** Mailcow does not use fail2ban but its own container `netfilter-mailcow`. Its blocks can be read through the ban list that Mailcow itself offers: in Mailcow under "Fail2ban parameters" (Configuration → Configuration & Details → Configuration) turn on "Manage Fail2Ban externally" and copy the address shown (`https://mail.example.org/f2b-banlist?id=…`). Enter it in the form of the Mailcow host under "Attacker list: Mailcow ban list". The section appears only if a Mailcow was detected for the host (the Mailcow path is set, for example after "Check host"); on all other hosts it stays hidden. Only administrators see the field. The program reads the address at every reachability check (plain text, one network per line), without an API key and without a sudo rule, and records the addresses with the jail "mailcow". fail2ban and the Mailcow list run side by side: a Mailcow host is also queried through fail2ban if fail2ban runs there (otherwise only Mailcow is read); the table below then shows two rows for the host. Only single addresses (`/32`, `/128`) enter the list, larger networks are counted as "skipped" in the table below. The ID in the address is the only secret of the list: whoever has the address can read it. Like the SMTP password it is stored in plain text in the database and in the backups, and never appears in the audit log, in error messages or in the API. The reload icon next to the address in Mailcow creates a new ID; then enter the new address.
- **What the list shows:** For each address the hosts and jails where it stood out, the number of bans (a new one counts when the address was not blocked at the previous query), the first and last block, and whether it is blocked right now. "Several hosts" marks addresses that stood out on at least two hosts.
- **Website:** For bans by the two jails of the reverse proxy (`upx-proxy-login`, `upx-proxy-scan`) the "Website" column shows which website the address requested last, with that request below it (up to three websites per address). The program looks it up once when the address is newly blocked and keeps the result, so it is still there after the access logs have long been rotated. fail2ban itself does not name the website, the log line contains only the address; only the file it is in reveals the website. With CloudPanel the logs of the websites belong to the users of the websites, so the reverse proxy host needs a small script and a sudo rule (`UPG_F2B_FIND`, see [Restricted rights](restricted-rights.md)). Without both the column shows "–" and everything else runs as usual. Addresses that were already on the list before this version do not get the information afterwards; it appears at the next new ban. Bans by Mailcow and by the other jails have no website.
- **What does not get in:** Non-public addresses (home network, Docker network, loopback) and addresses on the exception list of the "Sign-in block".
- **Search and filter:** The search text applies to address, host, jail and website. The filter shows only addresses on several hosts or only those blocked right now. The page shows the 500 most recently blocked addresses.
- **Download the text list:** One network per line (IPv4 as `/32`, IPv6 as `/64`), for example to import into a firewall. The search text and filter of the page apply; the download is recorded in the audit log.
- **Lists for firewalls:** In the tab "Lists for firewalls" you create lists that a firewall fetches by itself (see below). The module `fail2ban` (Settings → Modules) switches the attacker list, with its query and lists, on or off as a whole.
- **Delete:** "Delete" removes an address from the list (it comes back as soon as fail2ban blocks it again), "Delete whole list" empties it.
- **Querying the hosts:** The tab of the same name shows the result of the last query per host: jails and blocked addresses, "fail2ban is not installed", "No permission" (the sudo rule is missing) or an error. It fills up again within a few minutes after the program restarts.

**Retention:** Under "Settings → Monitoring and runs → Attacker list (fail2ban and Mailcow)" you set how many days an address stays in the list after its last block (default 90, at most 3650). **0 turns the query off**; existing entries then stay until an administrator deletes them. IP addresses are personal data, so choose the period as short as it is useful. The list needs the "Reachability check" module.

### Using lists for firewalls

A **list for firewalls** is the attacker list as a text list under a secret address (`https://upgrader.example.org/feed/fl_…`) that a firewall fetches by itself at a fixed interval. The program never writes to a firewall and holds no credentials for one.

**Create:** In the tab "Lists for firewalls" under "New list", give a name and pick the rules: address family (IPv4, IPv6 or both), how many days ago the last ban may be at most (default 30, 0 = unlimited), on how many hosts the address must have stood out, the maximum number of entries (default 10,000, at most 100,000; firewalls have upper limits for aliases, so the list keeps the most recently banned) and whether only currently banned addresses go in. Up to 20 lists are possible, for example one for OPNsense and a stricter one for a gateway.

**The address is shown only once:** After creating, the page shows the address a single time (with "Copy"). Only its hash is stored in the database. If the address is lost, "New address" creates a new one; the old one then stops working. "Delete" removes the list. The full address with `https://…` is shown only if the "Address of this web UI" is set under "Settings → Email"; otherwise the page shows just the path `/feed/fl_…`.

**Content:** One line per network, IPv4 as `/32`, IPv6 as `/64`, without duplicates; addresses on the exception list and non-public addresses are left out. The table shows for each list when it was last fetched and how many addresses it had then. Creating, deleting and a new address are in the audit log, the individual fetches are not.

**OPNsense:**
1. Under "Firewall → Aliases" create a new alias of type **URL Table (IPs)** with the address of the list as content. The alias fetches the file again at an adjustable interval (refresh frequency); OPNsense does not keep very short intervals reliably, an interval of one hour or more is usual.
2. Create a rule (for example under "Firewall → Rules → WAN") that blocks traffic **from** this alias, and place it above the allow rules.
3. In the tab "Lists for firewalls" check that the list was fetched ("Last fetched").

**UniFi:** To our knowledge UniFi Network does not fetch a list from an address (checked when this page was written; a newer version may have changed that). A script that fetches the list on the gateway itself is possible. The following example is **not tested on a UniFi gateway**; it assumes that `curl`, `ipset` and `iptables` are available on the gateway, handles IPv4 only, and UniFi may overwrite changes made over SSH on an update or when settings are applied again:

```sh
#!/bin/sh
# Fetches the list and swaps the ipset "upgrader_block" in one step.
URL="https://upgrader.example.org/feed/fl_…"   # the address of the list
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

Run the script on a schedule on the gateway, for example hourly. The address of the list is in it in plain text: store the script readable only by the administrator.

**Please note:** Whoever knows the address can read the list, but it contains only addresses, no credentials. A reverse proxy writes the address into its access log; protect that log like a password. A wrong address and a switched-off module answer like any unknown page ("not found").

## fail2ban on the hosts (operators and administrators)

Under "Administration → Security → fail2ban" the program detects at the press of a button ("Detect services", per host) what runs on a host and which services `fail2ban` already protects. **The detection only reads; nothing is changed on the hosts by it.** Below it, administrators set up fail2ban: switch on jails, remove the program's file again and install fail2ban (see below).

- **Layout of the page:** Detected hosts appear as collapsible cards, one line per host: name, state of fail2ban, number of services without protection and the time of the detection. A click opens the table of services and the setup; after an action the page jumps to the host and opens it. Hosts that are not yet detected are listed together in one table with the button "Detect services".
- **What is read:** the running system services (`systemctl list-units`, without sudo), the active jails (`fail2ban-client status`, rule `UPG_F2B`), the jails that `/etc/fail2ban/jail.conf` knows (a file anyone may read), the running Docker containers with image and log driver (`docker ps -q` and `docker inspect`, rule `UPG_DOCKER`) and, where nginx runs, its configuration files under `/etc/nginx` (websites, access logs, targets of `proxy_pass`) and the host's addresses (`hostname -I`), both without sudo. `fail2ban-client` and `docker` run through `sudo -n` if the host requires it. **The detection needs no sudo rule of its own.** If one of the two rules is missing, the page shows "no permission" for that part and the other parts keep working (see [Restricted rights](restricted-rights.md)).
- **How things are detected:** The program knows a good two dozen services (SSH, nginx, Apache, Postfix, Dovecot, MariaDB and MySQL, Vaultwarden, Nextcloud, Mailcow, …) and the jails fail2ban ships for them, and compares the running system services and the Docker containers with that. It recognises containers by their image (for example `jc21/nginx-proxy-manager`), not by their name. Whether a jail exists on the host it reads from the host's `jail.conf`.
- **The state per service:** "Protected" (the jail is running). "Not protected" (the jail exists on the host and is switched off; or the service runs in a container, then fail2ban needs its log as a file on the host; or fail2ban ships no jail for it, as with Vaultwarden and Nextcloud, then it needs its own filter). "No jail" (this version of fail2ban does not know the jail), "fail2ban is missing", "Unknown" (the jails could not be read) and "Own protection" (Mailcow protects itself with its netfilter, see "Attackers"). What needs doing is at the top; "Other active jails" names the jails that belong to no detected service.
- **Containers:** fail2ban reads files or the journal, not Docker's output directly. The table therefore names the container's log driver (`json-file`, `journald`, …).
- **When it is detected:** only at the press of a button, not in the background. "Last detected" shows the state; after changes on the host press "Detect again". The assignment to jails is recalculated every time the page is opened. The result is stored per host in the database.
- **Setting up (administrators only):** Below the table of a host that runs fail2ban are the jails the program can switch on, with checkboxes. Only jails that fail2ban ships itself are offered (SSH, nginx, Apache, Postfix, Dovecot, MariaDB and MySQL, …); Vaultwarden and Nextcloud need their own filters and are not part of it (for the websites behind a reverse proxy there is the evaluation of the access logs, see "Reverse proxy" below). Jails that exist on the host and are switched off are pre-ticked. Four values apply to the jails of the program's file: ban time (`bantime`, for example `1h`, `1d` or `7d`), observation period (`findtime`), failed attempts (`maxretry`) and exceptions (`ignoreip`: addresses and networks that are never banned; `127.0.0.1/8` and `::1` are always included). **The ban time is the same for all jails of this file**, including the two jails of a reverse proxy (see below); empty means 7 days, "forever" does not exist. For the other three values empty means the fail2ban default. The program always writes the ban time into the file, even when the field is empty. "This is what the file looks like" shows what would be written. **"Write and reload"** saves the values, writes the file, has fail2ban check the configuration, reloads it and verifies that the jails run. If a step goes wrong, the program restores the previous state of the file, reloads once more and shows what fail2ban reported; the same appears below as the state of the last setup. With no jail ticked it writes nothing and removes its file if there is one. After success the program detects the host again.
- **Jails without a log file:** Many systems have no `rsyslog` and write services such as Postfix only to the systemd journal (`/var/log/mail.log` is missing). fail2ban then rejects the jail with `Have not found any log file for … jail`. The program recognises that message while checking, switches the jail to the journal (`backend = systemd` in the jail's section) and tries again, up to four times for different jails. The page then reports "For … there is no log file: the jail reads the systemd journal"; the jail shows a ticked checkbox that undoes the switch. This applies only to the jails that fail2ban ships, not to the two jails for the websites behind a reverse proxy. **The program does not check whether the jail's filter suits the journal:** fail2ban ships `journalmatch` for that (for Postfix and Dovecot the service of the same name); whether attacks are really counted shows in `fail2ban-client status postfix` (line "Currently failed") after a failed attempt.
- **The one file:** On the hosts the program changes only `/etc/fail2ban/jail.d/upgrader.local`. It starts with the marker `# Managed by server-upgrader` and contains per jail only `enabled = true` and the values above (for jails without a log file also `backend = systemd`), never `[DEFAULT]`. Your own jails, `jail.local` and all other files stay untouched. If a file of the same name without the marker already exists, the program writes nothing and reports "foreign file". Anything written into the file by hand is lost the next time it is written; put your own jails in another file. "Remove file" deletes it and reloads fail2ban (the jails in it are switched off afterwards).
- **Installing fail2ban (administrators only):** If the detection finds no fail2ban on a host, the button "Install fail2ban" is there. It runs `apt-get update` and `apt-get install fail2ban` (Debian and Ubuntu) in the background; the page updates itself while it runs and detects the host again afterwards. Then you switch on jails. The Debian package already switches on `sshd` itself.
- **Sudo rules:** Setting up needs the rule `UPG_F2B_W` (see [Restricted rights](restricted-rights.md)), installing the existing `UPG_APT`. **The rule `UPG_F2B_W` is as powerful as `UPG_APT` and `UPG_DOCKER`:** whoever may write the file can make fail2ban run commands as root through an own action. Anyone who does not need setting up leaves it out; detection and the attacker list keep working without it, and the page then reports "No permission". Every setup, removal and installation appears in the audit log.
- **Reverse proxy (for example CloudPanel):** If nginx on a host passes websites on to other machines (`proxy_pass` to an address other than `127.0.0.1`), the host counts as a reverse proxy; the page shows it with the badge "Reverse proxy" and lists its websites with their target and access log. Per configuration file under `/etc/nginx/sites-enabled` and `/etc/nginx/conf.d` the program reads the first name from `server_name`, the first `access_log` (not `off`) and every `proxy_pass`; only directives at the start of a line. One website per file, as CloudPanel creates them.
- **Why the protection belongs on the proxy:** Behind a proxy the web server sees only the proxy's address as the sender. A jail on the backend would ban the proxy, and with it all visitors. On hosts that another host in the program forwards to, the program therefore suggests no jails for web servers and reports "Protection belongs on the proxy". It recognises this when the proxy's `proxy_pass` points to the address entered for the host or to an address the host reports itself, and the address belongs to no other host (many hosts have the Docker bridge address `172.17.0.1`). The jail `nginx-http-auth` on the proxy itself protects only pages with HTTP authentication, not the login pages of the applications behind it; "Protected" in the table says nothing about that. For this there is the blocklist from the logs of the websites (below): it looks for the attacks at the proxy but bans nothing there and hands the addresses to the firewall.
- **Attacks in the logs of the websites (administrators only):** On a reverse proxy with fail2ban running, the section "Attacks in the logs of the websites" has a checkbox. The checkbox applies to **all** websites of the proxy; there is no choice per website. When ticked, the program writes two jails into the same file: `upx-proxy-login` (failed logins, 5 in 10 minutes) and `upx-proxy-scan` (scans, 3 in 10 minutes). Both read the access logs of all websites at once (a `logpath` with several files; the filter is the `failregex` in the jail itself, no filter file is needed). **The jails ban nothing at the proxy:** their `action` is empty. fail2ban remembers the address and releases it again after the ban time (the `bantime` of the two jails, 7 days if nothing is set; the same ban time as for the other jails on the page). The program reads these addresses like those of any other jail (at every availability check, see "Attackers"). A list for firewalls with the tick "Only addresses that are blocked right now" contains them as long as they are banned; the firewall blocks them the next time it fetches the list. After the ban time, the address drops off the list and may connect again, unless it shows up again. Until then the firewall blocks the address for **all** services behind it, including you if you mistype several times; the program never releases addresses early (only `fail2ban-client set JAIL unbanip ADDRESS` on the host). Enter your fixed addresses under "Exceptions". Exceptions (`ignoreip`) and the ban time apply to both jails; find time and attempts on the page apply only to the jails of fail2ban, not to these two.
- **What counts as an attack:** The access log of nginx in the `combined` format is read; the protocol version after the request may read `HTTP/2.0` or just `2.0`, as it does in a real CloudPanel log. *Logins* (`upx-proxy-login`): Vaultwarden `POST /identity/connect/token` with status 400 and `POST /admin` with 401; n8n `POST /rest/login` with 401; WordPress `POST /wp-login.php` with 200 (the login page appears again) and `POST /xmlrpc.php` with 200 or 403; Nextcloud the redirect back to `/login?user=…` with 200 after a wrong login (WebDAV does not count: clients first ask without credentials and get a 401). *Scans* (`upx-proxy-scan`, whatever the status): requests for files that should be on no website (`.env`, `.env.production`, `.git/config`, `.svn`, `.aws`, `.ssh`, `.htpasswd`, `.htaccess`), for admin and test pages (`phpmyadmin`, `adminer`, `phpinfo`, `wp-config`, `server-status`, `manager/html`, `vendor/phpunit`, `_ignition`, `containers/json`, `boaform`, `HNAP1`), paths with `../` (also encoded) or with `/etc/passwd`, `/bin/sh`, `cmd.exe`, `jndi:` and the like, and binary data instead of a request. Deliberately left out are paths an application may offer itself (`/swagger.json`, `/actuator`, `/autodiscover`) and counting 404 errors: both would hit legitimate clients, for example Nextcloud with WebDAV.
- **What the evaluation requires:** Every line of the access log starts with the client's address (nginx `combined`, or an own format that starts with `$remote_addr`; the page reads `log_format` from `nginx.conf` and the files and, for any other format, reports that the log is not read). The proxy must see the visitor's real address: if a firewall such as OPNsense or a CDN sits in front, forwards requests and replaces the address, its address ends up on the list instead of the attacker's; addresses of the firewall and the LAN then belong in the exceptions (`ignoreip`). **The patterns follow the applications' behaviour; they have been checked only against the form of the lines of a real log, not against a running installation.** With `fail2ban-regex /path/access.log 'PATTERN'` they can be checked on the host against the real log; if a pattern matches nothing, the jail stays ineffective but does no harm. If fail2ban rejects the configuration (for example because none of the logs exists), the program restores the previous state. The warning `No filter set for jail …` that fail2ban prints while checking is intended: the filter is the `failregex` in the jail itself. An error, however, is `Have not found any log file for … jail`: for a jail that fail2ban ships (`mysqld-auth`, `postfix`, `proftpd`, `nginx-http-auth`, …), the program switches it to the journal (see "Jails without a log file"); if that still fails, untick it; for the two jails for the websites the paths come from the nginx configuration (table "Websites on this host"). New websites appear only after "Detect again" and the next "Write and reload". A time on the list of more than a day survives a restart of fail2ban only if `dbpurgeage` in `fail2ban.conf` is at least as large (default: 1 day). Banned addresses appear like all others under "Attackers".
- **What does not exist (yet):** jails for services in containers (their log must be a file on the host), patterns for further applications and for services without nginx in front, several websites in one configuration file, a ban at the proxy itself. Firewalls fetch their lists under "Attackers"; the program enters nothing into firewalls.
- **Who:** operators and administrators see the page and detect; viewers do not see it. Only administrators may set up, remove and install. The module `fail2ban` (Settings → Modules) switches the page off too. The page has no API endpoints.

## About (operators and administrators)

Under "Administration → About" you see which versions are in use and how heavily the machine is currently loaded, useful for error reports and for looking up what the running program was built with:

- **Program:** the version and the license (Apache-2.0) of server-upgrader, the **Rust version** it was built with (there is no Rust on the server, so the program records it when building), target platform and build type (`release` or `debug`), the built-in version of htmx and the time since which the service has been running.
- **Runtime environment:** operating system and kernel, the version of SQLite (the database) and of `ssh` and `curl` (plus one line "Debian package" each with the package version from Debian, e.g. `8.14.1-2+deb13u7`: Debian fixes security holes in the old program version, so the state of the fixes is in the package version and not in curl's version number). This is the machine the program runs on. With Docker, the rows "Linux system of the server" (e.g. Ubuntu 24.04), "Operating system in the container" (the Debian of the image) and the kernel, which in every case is the server's, appear there. The program cannot see the server's Linux from inside the container itself. It asks for it via SSH through the host whose field "server-upgrader runs here" is filled in (only `cat /etc/os-release`), with every check of this host, so regularly, with the button "Check" and after an apt run. The row "Queried" names host and time. Until the first query or without this host, a notice appears there. If a query fails, the last value stays. The hosts it otherwise manages are not meant here. If a value cannot be determined, "not determined" appears.
- **Load:** how heavily the machine the program runs on is currently loaded, with a bar and a percentage: **processor** (share of work over the last few seconds, plus the number of cores and the load of the last 1, 5 and 15 minutes), **memory** (used is everything except what Linux reports as "available", as with `free`), **swap** (only if there is any), the memory of the program itself and the **disk**: `/` and, if it is on another disk, the folder with the database ("Disk … (database)"). Yellow from 75 %, red from 90 %. The section refreshes itself every 5 seconds without reloading the page. It only reads on the machine of the program (`/proc` and `df`); nothing is queried over SSH. With Docker these are the values of the server, not the limits of the container (a memory limit of the container is not visible here). Nothing is shown here about the hosts the program manages. The REST API returns the same numbers under `load` in `GET /api/v1/info`.
- **Libraries:** the Rust libraries that the program includes directly, with their version and their **license**, and the total number of all packages. The license is the library's own statement, the program reads it from their sources when building ("not determined" means: nothing was stated there or the sources were elsewhere when building). The license texts of all packages are in the Docker image under `/usr/share/doc/server-upgrader/` (`THIRD-PARTY-LICENSES.html`, `THIRD-PARTY-NOTICES.md`, `LICENSE`, `NOTICE`) and are included in every release archive.
- **Release notes:** the entries of the version that is currently running, from the change log (German) that is built into the program, plus, if present, what has been added since the last release ("Not yet released, included in the program", as is the case with an image built from the main branch). Each section is collapsed. The change log is written in detail for developers. It needs no network and always matches the state of the program.

## Audit log (administrators)

Under "Administration → Audit log" you see who did what and when, newest entries first. Each entry is a sentence, for example "Docker Compose started on web1" or "Host web1 changed: Port: 22 → 2222". The search covers user, action, target and details; with "from" and "to" you narrow to a period (whole days). Recorded are:

- backups (created, failed, downloaded, uploaded, restore prepared, restored, failed) and deleted archives: when a cleanup deletes archives, there is a single entry, local or at the SFTP target, with the retention rule as the reason and all deleted names,
- sign-ins, sign-outs, failed sign-ins and wrong two-factor codes (the sign-ins with the address of the requester),
- the sign-in block: address blocked (automatically or by hand), unblocked, exception added or removed,
- creating, changing (with "old → new" for each detail), deleting, pausing and reactivating hosts, creating, renaming and deleting groups and moving hosts into groups,
- runs started by hand with the host (not those from the schedule, which are under "Runs"),
- creating, changing and deleting users, password changes, turning two-factor on and off, resetting and new recovery codes,
- saving or resetting settings and generating the SSH key,
- the export of the audit log itself.

**Download as CSV** fetches all hits of the current search and period (at most 100,000) as a file that Excel opens directly (semicolon as separator, columns time, user, action, target, description). The export is also in the log.

Passwords, codes and addresses of notifications never end up in the log; for passwords and addresses it says only that they were set, changed or removed. Entries cannot be changed or deleted and disappear by themselves after 365 days. For a failed sign-in, the entered user name is in the log, even if it does not exist.

## Backup (administrators, operators only "Back up now")

**Operators** see only the button "Back up now" under "Administration → Backup" (and their API access can do the same). At least 5 minutes must pass between two backups by operators, and no old archives are deleted in the process. Everything else below (archives, download, upload, restore, settings) is reserved for administrators.

Under "Administration → Backup" are the service's archives. The service backs up automatically (default: every 24 hours; retention is tiered: the 7 newest, plus the last archive of the last 4 weeks and the last 6 months), with "Back up now" you create one immediately (it is uploaded via SFTP like with the automatic backup if the upload is on), and "Download" fetches an archive to your computer. If the upload (SFTP or WebDAV) is set up, "Query target" (next to "Back up now") queries the target folder: the list gets a column "Location" ("local only", "local and at the target", "only at the target"). Archives that are only at the target (already cleaned up locally) appear as rows of their own without size and without buttons, because the file is not on this server; "Upload" exists only for archives that are not yet at the target. The query runs only on a button press so that the page stays fast and does not hang if the target is not reachable; the location applies to the moment of the query. Other files in the target folder are not shown. Interval and the three retention numbers are set under "Settings → Backup" (see [Configuration](configuration.md#retention-of-the-archives-tiered)). In the column "Keep as" the marks **D** (daily), **W** (weekly) and **M** (monthly) show why an archive stays; the same marks are next to the three numbers in the settings. "–" means: the archive is deleted at the next cleanup.

An archive contains the database (hosts, schedules, users, two-factor, settings, runs, audit log), the server's SSH folder and the configuration file.

**Upload to another server:** Under "Settings → Backup → Upload to another server" you choose the **kind of target**. With **SFTP** you enter server, user, target folder and password (or the server's SSH key) and fetch the server's fingerprint with "Get fingerprint from server". With **WebDAV** (for example Nextcloud) you enter the https address of the target folder, the user and a password, with Nextcloud an app password; the folder must already exist. Then you set the tick. After that, every new, encrypted archive is uploaded; with "Test SFTP access" or "Test WebDAV access" you check the details, in the list "Upload" uploads a single archive. With the tick "Delete old archives at the target" the service cleans up there after every upload by the same rules so that the storage at the target does not fill up (default off, own numbers). More in [Configuration](configuration.md#upload-of-the-backup-sftp-or-webdav).

**Encrypt:** Under "Settings → Backup" you set a backup password (at least 12 characters, enter twice). After that, new archives are encrypted with [age](https://age-encryption.org) and are called `….tar.gz.age`. Old archives stay as they are. Remember the password securely: it is also in the database, but without the database (server gone) you need it to open an archive. Without server-upgrader you open an archive with `age -d -o archive.tar.gz upgrader-backup-….tar.gz.age` and `tar xzf archive.tar.gz`. With the tick "Turn encryption off" new archives are unencrypted again. "Reset to file values" does not change the password.

**Restore by button:** In the list "Restore" opens a small form. You confirm with your password, for encrypted archives you enter the archive's password (empty = the backup password from the settings), and you can have the configuration file replaced too (without the tick it stays). For an archive from another server there is "Upload, restore and restart" below it. The service checks the archive (only database, SSH folder and configuration, no links, database fine), prepares it and restarts. At start it replaces the files, afterwards you sign in again. The previous data stays as a folder `vor-wiederherstellung-…` ("before restore") in the archive folder (the last three). For that the service must start again after ending: Docker `restart: unless-stopped` (in the supplied `docker-compose.yml`), systemd `Restart=on-failure`. If it runs with `cargo run` or without a restart rule, it ends and stays off. The steps by hand are in the [Installation](installation.md#backup). The archive is on the same machine as the service: download it regularly or copy it elsewhere, otherwise it is lost with the machine. It contains secrets (private SSH key, two-factor secrets), keep it safe. Every download is in the audit log. If a backup fails, there is a notification.

## My account and two-factor

Under the name at the top right ("My account") you change your password, enter your email address, set how alerts reach you (own ntfy topic, own webhook, email, which types, quiet hours; see "Notifications"), and manage two-factor (TOTP). The page has three tabs: **Sign-in** (password, two-factor), **Profile** (language, email address) and **Alerts** (emails, then "Alerts for me" with ntfy, webhook, types and quiet hours; only visible if the module "Notifications" is on). The tab is kept when saving. Without JavaScript all sections are shown one below the other.

**Email address:** Under "Email address" you enter your address yourself, change or remove it. For that the page asks for your current password (the address decides about "Forgot password"). A new address is at first "not confirmed". Once the mail server is tested, an email with a link goes to the address immediately; only when you open it and click "Confirm address" does the green tick "✓ verified" appear there. If no email arrived, there is "Resend confirmation email" (the old link then no longer applies). Does another user already have the address? Then it cannot be entered; an administrator can remove it there.

**Emails:** If your account has an email address, you set two ticks under "Emails": "Alerts" (errors, required reboot, outages, failed backup) and "Summary" (report on all hosts, schedule set by an administrator). Emails are sent only if an SMTP server is entered under "Settings → Email". Once the mail server is tested, alerts and summary go only to confirmed addresses. **Notice on address change:** If the address of your account is changed or removed (by you or an administrator), the previous address gets a short email about it so that you notice a change made by someone else. This applies only if the previous address was confirmed. If the mailbox no longer exists, the mail server rejects the email: that has no consequences, the change still applies and you see no error (the audit log says "Notice to previous address failed").

**Language:** Under "Language" you choose the language of the web UI (German, English, French, Spanish and others if an administrator has added language files). It applies immediately, on every device, and also determines the language of the emails to you, see "Languages".

### Confirm the email address and forgot password (set up by an administrator)

These functions run only once the mail server demonstrably works. Until then nothing changes: alerts go to all entered addresses, there are no confirmation emails and no "Forgot password".

1. Under "Settings → Email" enter SMTP server and sender. Your own account needs an email address.
2. In the same section at "Address of this web UI" enter the address under which you open this page from outside, e.g. `https://upgrader.example.org` (only scheme, host name and port, without a path). It appears in the links of the emails. Then save; the change applies immediately, no restart is needed.
3. In the Email section at the entry "Mail server" click "Test mail server" (the button appears as soon as SMTP server and sender are saved). A test email with a link goes to your address; open the link and confirm. With that the mail server counts as tested ("✓ tested" in the settings, the button disappears), and your own address is confirmed. If the link reaches you and can be opened, the entered address of the web UI is also correct.
4. All other users with an entered address now automatically get a confirmation email (the link is valid for 24 hours). Until they have confirmed, no alerts and no summary go to them, and their address does not count as a sign-in name.
5. If SMTP server, port, encryption, user, password, sender or the address of the web UI change later, the check no longer applies, and everything runs as before until you click "Test mail server" again (the button is then back).

Setting up two-factor:

1. "Set up": scan the QR code with an authenticator app (Google Authenticator, Aegis, 2FAS, 1Password, Bitwarden …).
2. Confirm the 6-digit code.
3. Store the 8 recovery codes safely. They are shown only once, each is valid once.

When signing in, a second step follows after the password (valid for 5 minutes, 5 entries, counts towards the lockout). A code cannot be used twice. Turning it off and new recovery codes require the password. If the phone is lost, an administrator resets two-factor under "Users → Edit", with a single administrator on the server with `server-upgrader user reset-2fa --name NAME`.

## SSH key (administration)

The service signs in to the hosts without a password. Under "Administration → SSH key" an administrator generates the key (ed25519, without a passphrase). The page shows the public key, the checksum and a ready-made command that you run once on each host. An existing key is never overwritten. Details on the location are under [Installation](installation.md#the-services-ssh-key).

## Settings (administrators)

Under "Administration → Settings" are the values that change during operation, on five tabs (Modules, Monitoring and runs, Email, Backup, Sign-in block; the tab is kept when saving and can be opened via an address like `/settings#sicherung`): Modules (reachability check, Docker Compose updates, Mailcow updates, notifications, two-factor sign-in, REST API and backup; on and off, takes effect immediately), Email (SMTP server, sender, summary with weekdays and time, button "Send summary now"), interval of the reachability check and retention of runs. Changes apply immediately. Changed values are marked "changed", "Reset to file values" discards all changes. Passwords are never shown: an empty field leaves the value unchanged, a tick removes it. The channels for alerts (ntfy, webhook) do not belong here, every user sets them under "My account" (see "Notifications"). More in the [Configuration](configuration.md).

**Invalid input:** The server checks every value itself, the limits in the browser (`min`, `max`, `maxlength`) are only a convenience. Numbers have fixed ranges (for example update check 10 to 10080 minutes, parallel runs 1 to 50, retention 1 to 3650 days), ports 1 to 65535; text, negative and too large numbers are rejected. On an error the page stays open, names the value and **keeps everything you typed** (including the tab and the ticks). Only passwords and the passphrase of the backup have to be entered again, they never go back into the page. The host form behaves the same way. There, the key file (absolute path or `~/…`, at most 200 characters, without `..`) and the list of excluded Compose projects (at most 200 names of 100 characters each) are limited; new passwords may have at most 256 characters.

## Notifications

Alerts go to the users, and each user sets under "My account → Alerts for me" how they reach them: through their **own ntfy topic**, their **own webhook** and by **email** (tick "Alerts" under "Emails"; this needs an address in the account and a mail server that is set up). There are no shared channels in the settings any more. An alert goes out on a failed run, on a reboot that becomes necessary for the first time, when a host is no longer reachable, when it is reachable again and on a failed backup. There is no message on success. All channels of a user use their language (see "Languages"). By email there is also, on request, a summary (on freely chosen weekdays and times) with the state of all hosts, on request with a weekly report (choice "On, with weekly report"; it is attached to the email of the first selected weekday and summarizes the last 7 days), see "My account" and the [Configuration](configuration.md#email).

**Which alerts:** Under "My account → Alerts for me" everyone chooses the types they want: failed runs, required reboot, outages and recovery of hosts and "host disk almost full" (both only with the module "reachability check") and backup problems (only with the module "backup"). The choice applies to all of their channels, email included; new users get all of them. "Send test message" sends a test message to your own channels (also by email if the tick is set), regardless of the choice and the quiet hours.

**Addresses and how they are checked:** The server calls the addresses itself (`curl`). So that nobody can steer it to internal services, it accepts only **public `https://` addresses**. Rejected are `http://`, `localhost`, names such as `….local`, `….internal` or `….lan`, names without a dot, private, loopback and link-local addresses (for example 10.x.x.x, 192.168.x.x, 169.254.169.254, `[::1]`) and unusual spellings of IP addresses (`2130706433`, `127.1`, `0x7f.1`). On saving, the name is also resolved; if it points to a non-public address, it is rejected. Not covered is a name that changes its address only after saving (DNS rebinding). Credentials in the address (`https://user:password@ntfy.example.org/topic`) are allowed. The addresses are shown only shortened, an empty field leaves them unchanged, a tick removes the channel. **Changeover:** The former shared addresses from the settings no longer apply. Every user enters theirs again under "My account"; at start the service writes a warning to the log as long as the old values are still stored.

**Quiet hours:** Every user can enter a time window for each weekday under "My account → Alerts for me → Quiet hours" (for example Monday to Friday 22:00 to 07:00). With "Fill in quickly" you enter start and end once and copy them with one click to all days, only Monday to Friday or only Saturday and Sunday; "Clear all" empties every row. Nothing is saved until you click "Save". During that time the alerts they would get are not sent to them one by one but collected for them. As soon as their quiet hours end, **one** summary message goes out over their channels (ntfy, webhook, email): one line per alert with date and time, identical alerts merged ("×3"), and with very many a note "… and N more". Quiet hours apply only to the user who entered them: whoever has none gets everything immediately. If the end is before the start (22:00 to 07:00), the quiet hours run past midnight and belong to the day of the start. The server's local time applies. Test messages and the daily email summary are not affected. The collected alerts are stored in the database (table `notify_queue`), so a restart of the service does not lose them; at most 1000 per user are kept, and after 14 days without being sent they are discarded. If sending the summary fails, it is retried after 10 minutes (three attempts in total).

## Appearance

You switch two things independently of each other:

- **Colors** (footer, on every page): "Auto" (follows the system), "Light" or "Dark". The choice is stored in the browser, per device.
- **View** (head of the overview, to the right of the heading): "Cards" or "List". The switch is only there because it affects only the hosts on the dashboard: in the list each host is in a narrow row with four columns (on the left name, state, reachability and tags, then pending updates, last run and the buttons). Long names, many tags and many buttons wrap, nothing is cut off or covered. Schedules, the 14-day strip of reachability and the history appear only in the card view and under "Hosts", a colored strip on the left shows the state of the last run. That way more hosts fit on the screen. On narrow screens everything of a host is stacked in the list. The other pages are already tables and do not change. The choice is stored in your account and applies on every device on which you sign in. Each user sets it for themselves.

On the left in the footer is the program version.

## Languages

The web UI is available in German (default), English, French (Français) and Spanish (Español). An administrator adds further languages via language files (see [Configuration](configuration.md#languages-and-language-files)); they appear in the selection by themselves. A text without a translation appears in German.

- **Per user:** Under "My account → Language" everyone chooses their language. It is stored in the account and applies on every device. New accounts start with German.
- **Before signing in:** The sign-in page and the pages behind the links in emails (confirm address, reset password, test mail server) appear in the language of the browser (header `Accept-Language`), in German if nothing matches.
- **Emails to users** (alerts, summary, weekly report, confirmation, reset password, notice on address change) come in the recipient's language as set in their account. With several recipients, each gets their own language.
- **ntfy and webhook** belong to one user ("My account → Alerts for me"): alerts and summary messages come in their language, like the emails.
- **Audit log:** The entries appear and are exported (CSV) in the language of the viewer, the old ones too. What is stored is the content without a language, plus the German text. The search runs over the stored data (user, action identifier, target and the German text of the details), not over the display in your language.
- **REST API:** The text `message` in errors comes in the language from the request's `Accept-Language` header, otherwise in German. The identifiers (`error`) and all other fields stay the same.
- **Numbers:** The decimal mark depends on the language (comma for German, French and Spanish, period for English; with your own language file it is in its header).
- **Stays German:** the service log, the output of the commands in the runs, the command line, the metrics for Prometheus, the change log including the release notes on the page "About" and a few messages stored in the database (such as the error message of the last Mailcow query, in the language in which it arose). The documentation is available in German and in English ([docs/en](README.md)).

## Command line

    server-upgrader                      # start web UI and scheduler (like "serve")
    server-upgrader host add --name web1 --address 10.0.0.5 --apt-schedule "0 3 * * 0" --compose-schedule "0 4 * * 0"
    server-upgrader host list
    server-upgrader upgrade --host 10.0.0.5 --user root --dry-run
    server-upgrader compose --host 10.0.0.5 --user root --exclude supabase
    server-upgrader notify-test
    server-upgrader ssh-key              # show or generate the SSH key
    server-upgrader user add --name NAME [--role admin|operator|viewer]
    server-upgrader user list | passwd | role | remove | reset-2fa
    server-upgrader unblock 58.16.23.12  # take an address off the sign-in block (also 58.16.0.0/16: exactly that entry)

With `--config PATH` you give the configuration file. `server-upgrader --help` shows all options. Hosts are usually more convenient to manage in the web UI.
