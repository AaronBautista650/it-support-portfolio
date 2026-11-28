# Logs

## Objective

I wanted to learn how to read the logs on a Linux machine: what it logged at boot, what errors it recorded, what a single service did, what happened in a given time window, and who ran `sudo`. Help desk tickets often come down to "it broke at 9 AM" or "it stopped after the reboot," and the logs are where I find out what happened. I also learned that the logs record my own commands, so I need to know what I ran before I read them.

## Environment

- VM: UBU01, Ubuntu 26.04.1 LTS, kernel 7.0.0-30-generic, running in VirtualBox
- User: `labadmin`, home folder `/home/labadmin`
- Tools: `journalctl`, `ls`, `head`, `tail`
- Log files: the system journal, which `journalctl` reads, and plain-text files in `/var/log/`

## Steps

**Part 1: Read the boot log.** I ran:

```
journalctl -b | head -20
```

`journalctl` reads the system journal, which collects messages from the kernel and from services. `-b` limits the output to the current boot. The first lines show the kernel version, `Linux version 7.0.0-30-generic`, and the time the machine started, `Nov 24 19:59:28`. The kernel also printed the command line it booted with and the physical memory map. This is the first place to look when a machine rebooted and I want to know what it did.

![journalctl -b showing the kernel version and the start of the boot on Nov 24 at 19:59:28](../images/ubu01-journal-boot.png)

**Part 2: Show only errors.** I ran:

```
journalctl -p err -b | tail -20
```

`-p err` keeps only messages at error level and above, so the output is much shorter than the full log. The list had five kinds of entries: three `vmwgfx` errors from the virtual graphics driver, a `gdm-password` message about a missing daemon control file, and a `/dev/sr0: Can't open blockdev` message from the virtual CD drive. I didn't change anything for these. They're errors, but they're from this VM's virtual hardware and the login screen, not from anything I set up.

![journalctl -p err -b showing the error-level messages from this boot](../images/ubu01-journal-errors.png)

**Part 3: Show one service's logs.** I ran:

```
journalctl -u cron -n 10 --no-pager
```

`-u cron` picks the `cron` service, and `-n 10` shows the last 10 lines. The output shows cron starting its `@reboot` jobs at boot, then the regular 30-minute checks that run `anacron` and `run-parts` for the hourly jobs. Each run shows as a `session opened` and `session closed` pair for `root`. `--no-pager` prints everything straight to the screen instead of opening a scrollable view.

![journalctl -u cron -n 10 showing cron's boot jobs and the recent root sessions](../images/ubu01-journal-cron.png)

**Part 4: Show a time window.** I ran:

```
sudo journalctl --since "30 minutes ago" --no-pager | tail -10
```

`--since` limits the output to a time range. The output showed `systemd-resolved` messages about the DNS server switching between TCP and UDP, which repeated every few minutes. The last line was my own `sudo journalctl` command at `09:21:11`, which the log recorded as `COMMAND=/usr/bin/journalctl --since 30 minutes ago`. Pipes like `| tail -10` only change what the screen shows. The `journalctl` command still reads the whole time range.

![sudo journalctl --since "30 minutes ago" showing DNS messages and my own sudo command at 09:21:11](../images/ubu01-journal-since.png)

**Part 5: Find sudo events.** I ran:

```
sudo journalctl _COMM=sudo --no-pager | tail -5
```

`_COMM=sudo` filters for messages from the `sudo` program. The last five lines show a session opened and closed for `root`, with `labadmin` as the user who ran it, and the command `journalctl _COMM=sudo --no-pager`. This is how I can tell who ran a privileged command and what they ran. The last five lines only show the newest events, so they didn't include my earlier wrong-password attempt. To search the whole sudo log for failures, I ran:

```
sudo journalctl _COMM=sudo --no-pager | grep -i fail
```

`grep -i fail` keeps only lines that contain "fail," ignoring capital letters. It found three `authentication failure` entries for `labadmin`, on Nov 24 at 16:36:11, 17:24:21, and 18:03:57. Those match the wrong-password attempts I made in the earlier sudo steps. The log records the user and the terminal, but not the password, so I never had to copy any password text into the guide or the screenshot.

![sudo journalctl _COMM=sudo showing the sudo session and command for labadmin](../images/ubu01-journal-sudo.png)

![sudo journalctl _COMM=sudo piped to grep -i fail showing three authentication failures for labadmin](../images/ubu01-journal-fail.png)

**Part 6: Check the log files and journal size.** I ran:

```
ls -l /var/log/ | head -15
journalctl --disk-usage
```

`ls -l /var/log/` lists the plain-text log files. The list shows `auth.log` (owned by `syslog` and the `adm` group, with `-rw-r-----` permissions), which records logins and `sudo` activity. Only root, `syslog`, and `adm` members can read it, so I need `sudo` to open it. `journalctl --disk-usage` reported that archived and active journals use 64 MB. The `head -15` cut the list short, so `syslog` wasn't in those lines. I checked it directly with `ls -l /var/log/syslog`. It's `-rw-r----- syslog adm` at 3772248 bytes, last written at 09:40 on Nov 25. That's the same ownership and permissions as `auth.log`, so it also needs `sudo` to read.

![ls -l /var/log showing auth.log and the other log files, and journalctl --disk-usage reporting 64M](../images/ubu01-var-log.png)

![ls -l /var/log/syslog showing the file is owned by syslog and the adm group, with 3772248 bytes](../images/ubu01-syslog-check.png)

## Troubleshooting

| Problem | What caused it | How I fixed it |
|---------|----------------|----------------|
| `journalctl -p err` showed `vmwgfx` errors | The virtual graphics driver in VirtualBox doesn't match what the kernel expects | I didn't change anything. I noted them as messages from this VM's virtual hardware |
| `gdm-password` error about a missing daemon control file | The login keyring helper couldn't find its control file | I didn't change anything. I noted it and moved on |
| `Can't open blockdev` for `/dev/sr0` | The virtual CD drive has no disc in it | I didn't change anything. This is an empty drive, not a fault |
| The last five `_COMM=sudo` lines didn't show my earlier wrong password | `tail -5` shows only the newest events, and the failed attempt was older | I searched the full sudo log with `grep -i fail`, which showed three failures for `labadmin` |
| `ls -l /var/log/ \| head -15` didn't show `syslog` | `head -15` cut the list short | I ran `ls -l /var/log/syslog`, which shows the file exists and needs `sudo` to read |

## What I learned

- `journalctl -b` shows what happened since the last boot. It's the first place to look after a reboot, because it shows the kernel version, the boot time, and any errors that happened while it started.
- `journalctl -p err` cuts the log down to errors. Errors aren't always a problem, so I check each one before I decide it matters.
- `journalctl -u <service>` shows one service's messages, which is the fastest way to check a service that has stopped or misbehaved.
- `--since` limits the output to a time window, which matches how tickets are reported ("it broke around 9 AM").
- The logs record my own commands, including `sudo journalctl` itself. I need to know what I ran before I read a log, so I don't mistake my own activity for a problem.
- `/var/log/auth.log` records logins and `sudo` use, and it's readable only with `sudo`. That's why the permissions matter.