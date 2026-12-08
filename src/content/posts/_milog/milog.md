---
author: Lori
pubDatetime: 2026-12-08T07:00:00.000Z
modDatetime:
title: "MiLog: Monitoring a Single Linux Server with Bash, eBPF, and Discord Alerts"
slug: milog
featured: true
draft: false
tags:
  - linux
  - security
  - bash
  - ebpf
  - observability
description:
  MiLog is an open-source monitor for small Linux servers. It reads nginx logs, audits the host for changes an attacker leaves behind, watches the kernel with eBPF, and sends one alert stream to Discord, Slack, Telegram or Matrix.
---

Most monitoring stacks are built for fleets: an agent on every host, a collector, a time-series database, a dashboard, a retention policy. That makes sense at fifty servers. On one VPS that runs a couple of apps behind nginx, the monitoring can end up heavier than the thing it monitors, so a lot of people skip it and just SSH in when something feels off.

[MiLog](https://github.com/chud-lori/milog) is aimed at that one box. The core is a single bash file installed as `/usr/local/bin/milog`. It reads the logs that are already on the server, checks the host for the kind of changes an attacker leaves behind, and can watch the kernel through an optional eBPF probe. Everything ends up in one alert stream on Discord, Slack, Telegram or Matrix.

## Three layers

All screenshots below are real milog output from a test container, run against a generated nginx log with example IPs.

### Logs

The log layer reads nginx access logs, and also journald, docker, or any plain text file. From nginx combined-format logs it counts requests per minute, 4xx and 5xx rates, slow requests and p95 latency per path. It also matches known exploit patterns: path traversal, `.env` probing, `wp-login.php` scanners, and similar.

A 5xx spike fires when the last minute crosses `THRESH_5XX_WARN` (default 5). An exploit match fires per app and category, for example `exploit:shop:traversal`.

`milog suspects` ranks client IPs by how much they look like a scanner: lots of 4xx, many distinct paths, known scanner patterns.

![milog suspects ranking IPs on a sample log](./suspects.png)

`milog attacker <ip>` then gives the full picture for one address: hits per app, top paths, user agents, and what kind of attack the requests look like.

![milog attacker on one of the scanner IPs](./attacker.png)

### Host

The host layer runs periodic audits that don't need any logs at all:

- file integrity (FIM) on files like `sshd_config`, `sudoers` and every `authorized_keys`
- persistence: new cron entries, systemd units and timers
- listening ports
- local accounts
- rootkit heuristics
- YARA scans for web shells

Each scanner keeps a baseline and reports drift from it. When the drift is in `authorized_keys`, the alert lists the fingerprints of keys that were added or removed instead of only saying the hash changed, so you can tell your own deploy key from someone else's without logging in.

![FIM drift after editing nginx.conf and adding a key, then the accept list](./audit-fim.png)

### Kernel

`milog-probe` is an optional sidecar written in Go with eight eBPF programs: process exec, outbound TCP connects, opens of sensitive files, ptrace, kernel module loads, TCP retransmits, per-process syscall rate, and BPF program loads. This is the layer that sees what never reaches a log file, like an nginx worker starting a shell.

The probe doesn't need kernel BTF. Its programs use fixed tracepoint offsets and read parent process details from `/proc`. `milog probe install-service` loads every program once before writing the systemd unit, so it won't install a unit that would only crash-loop on an unsupported kernel.

## One alert pipeline

All three layers go through the same pipeline, and that's where most of the work in MiLog actually is. A monitor that sends too much gets muted, and then it's not a monitor anymore.

Every rule key has a cooldown (`ALERT_COOLDOWN`, default 300 s), so a minute-long 5xx storm is one alert instead of sixty. On top of that, a cross-rule fingerprint on `(app, ip, path)` stops one scanner request from firing both the exploit rule and the probe rule.

Audit drift is different from a log event because it stays true until someone deals with it. So each audit finding is tracked as a condition. It alerts once when it opens, again only if it changes or once per `ALERT_REMINDER_INTERVAL` (24 h by default), and once more as `Resolved:` when the check stops finding it. Without this, an hourly check would announce the same drift every hour.

When drift turns out to be a change you made on purpose, you accept that one item instead of re-baselining the whole scanner:

```bash
milog audit accept                                    # what is drifting, and the command for each
milog audit accept fim /home/ubuntu/.ssh/authorized_keys
milog audit accept ports tcp:443
```

Webhooks also rate limit. When Discord answers with 429, MiLog holds the alerts and sends them as one summary once it can, instead of dropping them.

On top of that there are silences (`milog silence <rule_or_glob> <duration>`), per-rule routing to different channels, and `on_alert` hook scripts. MiLog never blocks anything by itself, but a hook can pass the source IP of an exploit alert to fail2ban or an nftables set.

## Not alerting on itself

A security monitor reads sensitive files as part of its job. The FIM pass hashes `sshd_config` with `sha256sum` and parses `sudoers` with `awk`. The file probe watches exactly those reads, so without special handling MiLog would report itself every time it runs.

The easy fix is to allowlist `sha256sum` and `awk` by process name. MiLog doesn't do that, because a process name is trivial to fake and those are the same tools an attacker would use. A read only counts as MiLog's own when all of these hold:

- the process runs inside one of MiLog's own systemd units (checked by cgroup)
- it is not root
- it opens the file read-only
- the binary is a known audit tool under `/usr/bin` or `/bin`

Everything else still alerts, including the same read from another unit, from a login shell, or from a binary in `/tmp`.

There's a catch with short-lived processes. `sha256sum` finishes in milliseconds, so by the time the Go side receives the event and looks up `/proc/<pid>/cgroup`, the process can already be gone. The probe handles it by recording the cgroup ID inside the BPF program at the moment of the `openat` call:

```c
e->cgroup_id = bpf_get_current_cgroup_id();
```

On cgroup v2, that ID is the inode number of the cgroup directory, so userspace matches it with a plain `stat` on the unit's directory under `/sys/fs/cgroup`. Nothing has to be looked up after the process exits.

## Looking at it live

Alerts are the main interface, but there are two ways to look at a server directly. `milog tui` is a terminal dashboard with per-app request rates, status classes and drill-downs. `milog-web` is a small read-only web UI with a live tail over server-sent events, bound to `127.0.0.1:8765` by default.

![The milog web dashboard on a sample log](./web.png)

MiLog also keeps historical metrics and flags values far outside their usual range with a σ-based anomaly check, and `milog doctor` reports which optional pieces (sqlite3, GeoIP, webhook, systemd units) are set up.

## Use cases

- A scanner walks your site looking for `.env` and `../../etc/passwd`. You get one exploit alert per app and category with the source IP, not one per request.
- An upstream starts failing and nginx returns 500s for ten minutes. You get one `5xx spike` alert, and another only if it's still happening after the cooldown.
- Someone gets code execution through a web app. The probe reports the nginx or php-fpm worker starting `bash`, even if nothing is written to a log.
- A new key shows up in `authorized_keys`, a new systemd timer appears, or a new port starts listening. You get one alert naming what changed, and a `Resolved:` alert once you accept or remove it.

## Install and update

MiLog is MIT licensed and runs on Linux with bash 4+.

```bash
curl -fsSL https://raw.githubusercontent.com/chud-lori/milog/main/install.sh | sudo bash
```

`install.sh` is plain bash and exits on any OS other than Linux before installing anything, so it's easy to read first. After that, `sudo milog update` installs the latest release. The probe's host-specific allowlists live in `/etc/milog/probe.env`, which updates and reinstalls never overwrite.

The [project page](https://chud-lori.github.io/milog/) doubles as the command reference and has a short video of the alerts in action. The code is on [GitHub](https://github.com/chud-lori/milog).
