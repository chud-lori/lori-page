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
  - side-project
description:
  How MiLog monitors a small Linux server through its logs, host audits, and an eBPF probe, and how its alert volume went from about 380 a day to 141 by fixing dedup, baselines, and self-detection.
---

I run a few side projects on one small VPS. Nothing fancy, a couple of web apps behind nginx, a backend or two in docker, and a database. Without anything watching it, the only way to know something went wrong was to SSH in and read the logs myself, usually after the fact.

I did write about building a proper [observability pipeline with Grafana, Loki, and Promtail](/posts/observability-log-pipeline/) before. It's great, but for one small box it's a lot of moving parts: Loki, Promtail and Grafana all running on the same machine I'm trying to watch. I wanted something smaller. One file I can `curl` to the server, that reads the logs that are already there, and tells me on Discord when something looks wrong.

So in April I started [MiLog](https://github.com/chud-lori/milog). The first commits were literally "send a Discord message when there are too many 5xx" plus a cooldown so it doesn't spam. It grew from there.

## What it does now

It's still a single bash file at its core (`/usr/local/bin/milog`), with a few optional Go binaries next to it for the parts bash is bad at. Roughly three layers:

The log part reads nginx access logs (and journald, docker, or any text file) and watches request rate, status codes, slow requests, p95, and known exploit patterns like path traversal, `.env` probing, `wp-login.php` scanners and so on.

![An exploit line in the log turning into a Discord alert](./frame-17.5.png)

The host part runs periodic audits for the stuff an attacker touches after getting in: file integrity on things like `sshd_config`, `sudoers` and `authorized_keys`, new listening ports, new cron jobs or systemd units, new accounts, and a few rootkit heuristics.

The kernel part is an optional eBPF sidecar, `milog-probe`, with eight probes: process exec, outbound TCP connects, sensitive file opens, ptrace, kernel module loads, TCP retransmits, syscall rate, and BPF program loads. This is the part that catches things a log tail never sees, like nginx suddenly spawning `bash`.

![The probe catching a web worker starting a shell](./frame-34.5.png)

Everything goes through one alert pipeline to Discord (or Slack, Telegram, Matrix). And if I want to look at things live, there's a terminal UI and a small read-only web dashboard.

![Terminal UI and the web dashboard](./frame-41.8.png)

That's the pitch. Now the part I actually wanted to write about.

## Reducing alert noise

In mid November I looked at the numbers properly for the first time. MiLog was sending around 380 alerts per day. Every day. My Discord channel was basically a wall of embeds that I had trained myself to scroll past, which is the exact opposite of what a monitor is for.

![Alerts per day before and after the fixes](./alerts-per-day.png)

It got worse. There's a file called `send_failures.log` where MiLog writes alerts it failed to deliver. It had 4,926 lines in it, and every single one was `discord 429`. Discord was rate limiting my webhook, so real alerts were being dropped, and nothing told me about it. The noise wasn't just annoying, it was actively hiding things.

So I went through the alerts one by one. Almost none of them were attacks. Most of them were my own stack alerting on itself.

### The same twelve things, every hour

When I grouped the alert log by rule, it was the same twelve or so conditions repeating 127 to 160 times each. Not 380 different events a day, just twelve problems that never got marked as "already told you".

The cause was two settings that didn't match. The file integrity check runs every hour (3600 s). The dedup window that stops repeated alerts was 300 s. So by the time the next check ran, the dedup had long expired, and the same drift got announced again. Twelve stuck conditions times 24 hours is 288 alerts a day before anything else even happens.

The real fix wasn't a bigger window. An audit finding is a condition, not an event. It's either open or resolved. So now MiLog alerts once when a condition opens and once when it clears, and stays quiet in between. While I was there I also made it hold alerts during a Discord rate limit and send them as one summary afterwards, instead of dropping them.

### "authorized_keys MODIFIED"

FIM said my `authorized_keys` changed. I checked the keys, they were all mine. So what changed?

The trick that answered it: look at `ctime`, not `mtime`.

```bash
stat -c 'mtime %y%nctime %z%natime %x' ~/.ssh/authorized_keys
```

`mtime` can be faked with `touch -d`. `ctime` can't be set directly, it only moves when the content or permissions actually change. Both pointed to the day I added a deploy key for CI, weeks earlier. The `atime` was from a few minutes ago, which was MiLog itself reading the file to hash it.

The baseline it compared against was from August. I had changed the server since then, never re-baselined, and MiLog kept reporting my own finished work as drift for months. That's why there's now a `milog audit accept` command, and why the alert says what changed (which key was added) instead of just "the hash is different".

### MiLog reading files, then reporting MiLog reading files

The file probe watches opens on sensitive paths. MiLog's own audit pass hashes `sshd_config` with `sha256sum` and parses `sudoers` with `awk`. So the probe saw a process reading `/etc/sudoers` and alerted. On itself. Every hour.

The lazy fix is to allowlist `sha256sum`, `awk` and `bash` by name. I didn't want that, because a process name is trivial to fake and those are exactly the tools an attacker would use to read the same files. Instead MiLog checks that the reader is running inside MiLog's own systemd unit (by cgroup), as a non-root user, opening the file read-only, with a real binary from `/usr/bin`. Anything else still alerts.

That worked, except it didn't. On 27 November the server still had 141 alerts in 24 hours, and 81 of those were MiLog reading its own files. Turns out `sha256sum` and `awk` finish in milliseconds. By the time the Go side got the event and looked up `/proc/<pid>/cgroup`, the process was already gone, the lookup returned nothing, and the check failed closed. Correct behavior for a security tool, still annoying.

The fix was to stop asking `/proc` after the fact and record the cgroup ID in the BPF program itself, at the moment of the `openat` call:

```c
e->cgroup_id = bpf_get_current_cgroup_id();
```

On cgroup v2 that ID is the inode number of the cgroup directory, so userspace can match it with a plain `stat` on `/sys/fs/cgroup/system.slice/milog.service`. I tested it in a container by moving a `sha256sum` into a fake milog cgroup: the process was gone by the time the event was read, the ID still matched, and no alert fired. That shipped today, so I don't have a day of real numbers yet.

### Things that weren't attacks either

A few more that looked scary in Discord:

- `wget` running as root, connecting to some AWS IP. That was Ubuntu's `motd-news`, which fetches news for the login banner. I just turned it off in `/etc/default/motd-news`.
- A Next.js app making outbound HTTPS calls to a Google IP. That was Sentry, the error tracker the app is configured to use. Reverse DNS made it look like Google, resolving the actual Sentry ingest hostname on the box showed the same IP.
- The cloud provider's own monitoring agent reading sensitive files. Expected, allowlisted by name, and I'm fine with that one because it's a known agent on my own box.

The Sentry one also taught me that allowlisting outbound traffic by IP is a losing game. On 27 November all 14 outbound alerts were `curl` going to GitHub, which had moved to an IP that wasn't on my list anymore. Hostname or process based rules are the next thing on my list.

## Lessons

- Every alert you scroll past makes the next one easier to ignore. If something alerts every day and you never act on it, it's a bug in the monitor, not a security event.
- Watch for things the monitor drops, not just things it sends. 4,926 lost alerts and zero warnings is worse than no monitor, because you think you're covered.
- Re-baseline after every change you make on purpose. Otherwise your own work shows up as an intrusion forever.
- A monitor has to know about itself. If it can't tell its own reads from someone else's, it will either alert on itself or allowlist itself by name, and both are bad.
- Don't trust process names. Check where the process runs and what binary it is.
- Host config has to survive updates. My allowlists used to live inside the systemd unit, and reinstalling the unit after an update wiped them, which happened to me once already. They now live in `/etc/milog/probe.env`, and updates don't touch that file.

## Try it

It's MIT licensed and runs on Linux with bash 4+. The eBPF probe is optional, and `milog probe install-service` checks that it can actually load on your kernel before installing anything.

```bash
curl -fsSL https://raw.githubusercontent.com/chud-lori/milog/main/install.sh | sudo bash
```

If you'd rather read before you pipe to bash (fair), `install.sh` is plain bash and it exits on anything that isn't Linux. The [project page](https://chud-lori.github.io/milog/) is also the command reference, and it has a short video of what the alerts look like. Code is on [GitHub](https://github.com/chud-lori/milog). If it alerts on something dumb on your server, open an issue. I've clearly been there.
