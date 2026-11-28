# Scheduled Tasks

## Objective

I wanted to learn how Linux runs jobs on a schedule: the system-wide cron file, my own user's cron jobs, the daily and weekly job folders, and the newer systemd timers. Help desk work often includes "the backup didn't run" or "the report stopped," and I need to find where a job is scheduled before I can check whether it ran. I also tested a job of my own, then removed it, so the machine went back to its normal schedule.

## Environment

- VM: UBU01, Ubuntu 26.04.1 LTS, running in VirtualBox
- User: `labadmin`, home folder `/home/labadmin`
- Tools: `cat`, `ls`, `crontab`, `nano`, `rm`, `systemctl`
- Test job: a line that writes the current time to `/home/labadmin/cron-test.txt` every minute

## Steps

**Part 1: Read the system-wide schedule.** I ran:

```
cat /etc/crontab
ls /etc/cron.daily
```

`/etc/crontab` is the system-wide cron file. Each line has five time fields, then the user to run as, then the command. It has four jobs: `cd / && run-parts --report /etc/cron.hourly` at minute 17 of every hour, and daily, weekly, and monthly jobs that run `anacron` checks at 6 AM on the matching days. `run-parts` runs every script in the folder it's given, so `/etc/cron.daily` holds the scripts that run once a day. That folder included `0anacron`, `apport`, `apt-compat`, `dpkg`, `logrotate`, and `man-db`.

![cat /etc/crontab showing the hourly, daily, weekly, and monthly jobs, and ls /etc/cron.daily listing the daily scripts](../images/ubu01-etc-crontab.png)

**Part 2: Check my own schedule.** I ran `crontab -e` first, which opened the editor. It printed `no crontab for labadmin - using an empty one`, which means my user had no scheduled jobs before I added one. The `-l` option lists a crontab without editing it. I'll use `crontab -l` in the later checks.

![crontab -e reporting no crontab for labadmin, then installing a new one after I chose nano](../images/ubu01-crontab-empty.png)

**Part 3: Add a test job.** I ran `crontab -e` again. When it asked which editor to use, I chose `1`, `/bin/nano`. I added this line at the bottom:

```
* * * * * date >> /home/labadmin/cron-test.txt
```

The five stars mean "every minute." `date` prints the current time, and `>>` appends it to the file. I saved with `Ctrl+O`, Enter, then `Ctrl+X`, and cron printed `crontab: installing new crontab`.

![nano open on the crontab file, with the test line at the bottom before saving](../images/ubu01-crontab-edit.png)

**Part 4: Check that the job ran.** I waited a few minutes, then ran:

```
cat /home/labadmin/cron-test.txt
```

The file had one timestamp per minute, from `09:56:01` to `09:59:01`. That shows cron ran the job every minute, and the file grew each time.

![cat cron-test.txt showing one timestamp per minute from 09:56 to 09:59](../images/ubu01-cron-test-output.png)

**Part 5: Remove the test job.** I ran `crontab -e`, deleted the test line, and saved. Then I ran:

```
crontab -l
rm /home/labadmin/cron-test.txt
```

`crontab -l` showed only the comment lines, so no jobs remain for `labadmin`. The `rm` deleted the test file. A removed job stops running on the next minute, so nothing else writes to the file.

![crontab -l showing only the comment lines after the test job was removed, and rm deleting cron-test.txt](../images/ubu01-crontab-removed.png)

**Part 6: List systemd timers.** I ran:

```
systemctl list-timers --all | head -10
```

Ubuntu also schedules jobs with systemd timers. The columns are `NEXT` (the next run time), `LEFT` (time until that run), `LAST` (the last run), `PASSED` (time since that run), `UNIT` (the timer), and `ACTIVATES` (the service the timer starts). The `anacron.timer` is worth noting, because it starts the `anacron` job that runs the `/etc/cron.daily` scripts from Part 1.

![systemctl list-timers --all showing the next and last run times for each timer](../images/ubu01-list-timers.png)

## Troubleshooting

| Problem | What caused it | How I fixed it |
|---------|----------------|----------------|
| `no crontab for labadmin - using an empty one` | My user had no cron jobs yet | This isn't an error. It means the schedule was empty, so I added the test job |
| The editor prompt asked which program to use | `crontab -e` asks the first time you run it | I chose `1` for nano, the easiest option |
| The test file kept growing every minute | The test job was still in the crontab | I removed the line with `crontab -e`, confirmed with `crontab -l`, then deleted the file |

## What I learned

- `/etc/crontab` is the system-wide schedule. Each line names the user to run as, so I can check who a job runs as, not just when.
- `/etc/cron.daily`, `/etc/cron.weekly`, and `/etc/cron.monthly` hold the scripts that run on those schedules. A job in one of those folders runs when its schedule is due, through `anacron`.
- `crontab -e` edits my own jobs, and `crontab -l` lists them. A job I add with `crontab -e` only runs for my user.
- Before I trust a scheduled job, I check its output file or log. The timestamp file showed each run, which is the easiest proof that a job ran.
- Removing a job means deleting its line from the crontab. Deleting the file it wrote doesn't stop the job.
- `systemctl list-timers` shows both the next and the last run for each systemd timer, so I can see when a job last ran without reading its log.