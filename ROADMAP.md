# Roadmap — one small improvement a day

Goal: build small, focused open-source tools for **monitoring and optimizing Linux and
PostgreSQL servers** that any admin can drop in and use, plus the runbooks behind them.

Each item is small enough for one evening (30–60 min) and is a real improvement, not filler.
Ticked items are done. Every new repo gets: MIT license, README with a quick start, CI, and
example output.

## Week 1 — this repo + start `pg-health-report`
- [x] Day 1 — runbooks, scripts, PostgreSQL replication lab, CI
- [x] Day 2 — `disk_check.sh`: `--json` output for monitoring tools + test in CI
- [x] Day 3 — add MIT `LICENSE`, CI badge in README, tag `v0.1.0` with release notes
- [x] Day 4 — new repo `pg-health-report`: skeleton, MIT license, CI with a PostgreSQL 16 service container, `pg_health.sh --help`
- [x] Day 5 — `pg-health-report`: cache hit ratio, connections vs `max_connections`, database sizes (Markdown output)
- [x] Day 6 — `pg-health-report`: table bloat estimate + tables that need `VACUUM`/`ANALYZE` (dead tuples, last autovacuum)
- [x] Day 7 — `pg-health-report`: unused and duplicate indexes, with the space they waste

## Week 2 — finish `pg-health-report`
- [x] Day 8 — `pg-health-report`: top queries from `pg_stat_statements` (total time, calls, mean) when the extension exists
- [x] Day 9 — `pg-health-report`: replication lag, inactive replication slots, transaction ID wraparound age
- [x] Day 10 — `pg-health-report`: each check gets a status (OK / WARN / CRIT) and a "what to do" hint
- [x] Day 11 — `pg-health-report`: `--format html` (single self-contained file) + example report in `docs/`
- [x] Day 12 — `pg-health-report`: CI seeds a demo database with bloat and an unused index and asserts they are reported
- [x] Day 13 — `pg-health-report`: README with screenshot, list of checks, required privileges (`pg_monitor`); tag `v0.1.0`
- [x] Day 14 — new repo [`linux-db-tuning-check`](https://github.com/ihebooo/linux-db-tuning-check): skeleton, MIT license, ShellCheck CI, `--help`

## Week 3 — `linux-db-tuning-check`
- [x] Day 15 — checks: `vm.swappiness`, `vm.dirty_ratio`/`dirty_background_ratio`, overcommit
- [x] Day 16 — checks: Transparent Huge Pages, huge pages vs `shared_buffers`, NUMA
- [x] Day 17 — checks: I/O scheduler per disk, mount options (`noatime`), filesystem type
- [x] Day 18 — checks: ulimits for the DB user, open files, CPU governor / `tuned` profile
- [x] Day 19 — PostgreSQL config advice: `shared_buffers`, `effective_cache_size`, `work_mem`, `max_wal_size` from RAM/CPU, with the reasoning shown
- [x] Day 20 — `--json` output + exit codes, CI runs it in Rocky Linux and Ubuntu containers
- [x] Day 21 — README: every check explained (why it matters, how to fix); tag `v0.1.0`

## Week 4 — `monitoring-in-a-box`
- [x] Day 22 — new repo [`monitoring-in-a-box`](https://github.com/ihebooo/monitoring-in-a-box): Docker Compose with Prometheus, node_exporter, Grafana; CI starts it and checks targets are up
- [x] Day 23 — add postgres_exporter + a demo PostgreSQL; alert rules: PostgreSQL down, replication lag, connections near the limit
- [x] Day 24 — add blackbox_exporter: HTTPS endpoint up + certificate expiry alerts
- [x] Day 25 — add Alertmanager with an example route (email / webhook), alert rules validated with `promtool` in CI
- [x] Day 26 — provisioned Grafana dashboards (Linux host + PostgreSQL) committed as JSON
- [x] Day 27 — README with screenshots (taken by CI) and a "monitor your own server in 10 minutes" guide; tag [`v0.1.0`](https://github.com/ihebooo/monitoring-in-a-box/releases/tag/v0.1.0)

## Week 5 — share and connect
- [x] Day 28 — new repo [`zabbix-templates`](https://github.com/ihebooo/zabbix-templates): certificate expiry and PostgreSQL replication templates (YAML export) with README; CI imports both into a real Zabbix 7.0 server and checks the alerts fire
- [x] Day 29 — new repo [`ansible-role-unbound-cache`](https://github.com/ihebooo/ansible-role-unbound-cache): local DNS cache role (from runbook 07); Molecule tests it on Rocky Linux 9, Debian 12 and Ubuntu 24.04 in CI
- [x] Day 30 — profile README: "Tools I built" section with all six repos and a link to each release

## Week 6 — polish and release
- [x] Day 31 — `pg-health-report --format json` (or `-o report.json`) for scripts and dashboards; CI checks the JSON
- [x] Day 32 — `linux-db-tuning-check --sysctl`: the suggested kernel settings as an `/etc/sysctl.d/` file to review and apply; CI loads it with `sysctl -p`
- [x] Day 33 — releases: `v0.1.0` for [`zabbix-templates`](https://github.com/ihebooo/zabbix-templates/releases/tag/v0.1.0) and [`ansible-role-unbound-cache`](https://github.com/ihebooo/ansible-role-unbound-cache/releases/tag/v0.1.0), `v0.2.0` for [`pg-health-report`](https://github.com/ihebooo/pg-health-report/releases/tag/v0.2.0) and [`linux-db-tuning-check`](https://github.com/ihebooo/linux-db-tuning-check/releases/tag/v0.2.0)

## Week 7 — `ansible-rhel-baseline`: a hardened RHEL-compatible server in one role
- [x] Day 34 — new repo [`ansible-rhel-baseline`](https://github.com/ihebooo/ansible-rhel-baseline): role skeleton, MIT license, CI with yamllint + ansible-lint, Molecule on Rocky Linux 9 (empty converge passes)
- [x] Day 35 — SSH hardening: no root login, password login off by default (variable), allowed users; every change validated with `sshd -t` before the reload
- [x] Day 36 — admin users from a variable with their SSH keys; a sudoers drop-in validated with `visudo -cf`; CI logs in over SSH with the key and runs sudo
- [x] Day 37 — firewalld (default zone, allowed services and ports from variables) and chrony time sync with your NTP servers
- [x] Day 38 — persistent journald with a size limit, auditd rules for logins, sudo and changes in `/etc`, optional `dnf-automatic` security updates
- [x] Day 39 — Molecule verify asserts every setting; idempotence test; matrix Rocky Linux 9 + AlmaLinux 9
- [x] Day 40 — README (every variable, what it changes and why), CHANGELOG, tag [`v0.1.0`](https://github.com/ihebooo/ansible-rhel-baseline/releases/tag/v0.1.0)

## Week 8 — `rhcsa-notes`: my RHCSA preparation, in public
- [x] Day 41 — new repo [`rhcsa-notes`](https://github.com/ihebooo/rhcsa-notes): one folder per exam objective, CC BY 4.0 license, markdownlint CI, README with the study plan
- [x] Day 42 — storage: partitions, LVM create/extend, XFS, swap, `/etc/fstab` with UUIDs; [commands + 5 exercises with solutions](https://github.com/ihebooo/rhcsa-notes/blob/main/04-local-storage/README.md)
- [x] Day 43 — users, groups, permissions, ACLs, SELinux contexts, booleans and ports; exercises with solutions ([users + ACLs](https://github.com/ihebooo/rhcsa-notes/blob/main/08-users-groups/README.md), [SELinux](https://github.com/ihebooo/rhcsa-notes/blob/main/09-security/README.md))
- [x] Day 44 — systemd services and targets, journald, scheduling with cron, `at` and timers; boot into rescue / reset the root password ([running systems](https://github.com/ihebooo/rhcsa-notes/blob/main/03-running-systems/README.md), [scheduling + services](https://github.com/ihebooo/rhcsa-notes/blob/main/06-deploy-maintain/README.md))
- [x] Day 45 — networking with `nmcli`, hostname, firewalld, SSH keys; containers with rootless Podman run as a systemd service; exercises with solutions ([networking](https://github.com/ihebooo/rhcsa-notes/blob/main/07-networking/README.md), [firewalld + SSH](https://github.com/ihebooo/rhcsa-notes/blob/main/09-security/README.md), [containers](https://github.com/ihebooo/rhcsa-notes/blob/main/10-containers/README.md))
- [x] Day 46 — [practice exam](https://github.com/ihebooo/rhcsa-notes/blob/main/practice-exam/README.md): 15 tasks with solutions + `check.sh` that verifies the answers on a lab VM (CI tests tasks 2–10 in a Rocky Linux 9 container; the others need a real VM)
- [x] Day 47 — [profile README](https://github.com/ihebooo/ihebooo): add `ansible-rhel-baseline` and `rhcsa-notes` to "Tools I built", update "Next"

## Every week — done by me, not automated
These carry my name in public, so I write and post them myself:
- one article (LinkedIn / dev.to): e.g. the DNS/SNAT case study, "a PostgreSQL health check in one script"
- one small contribution to an existing open-source project (docs fix, template, issue with a reproduction)
