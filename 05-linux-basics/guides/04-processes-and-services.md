# Processes and Services

## Objective

I wanted to learn how to see what's running on a Linux machine, stop a process, and check whether a service is running and set to start at boot. Help desk work often starts with "the app is slow" or "the print service isn't working," and I need to find the process or service behind the problem without guessing. I also learned that `ps` and `top` answer different questions, so I need both.

## Environment

- VM: UBU01, Ubuntu 26.04.1 LTS, running in VirtualBox on labnet
- User: `labadmin`, home folder `/home/labadmin`
- Tools: `ps`, `top`, `pgrep`, `kill`, `sleep` (for a test process), and `systemctl`
- Service tested: `cron`, which runs scheduled jobs in the background

## Steps

**Part 1: List processes sorted by memory with ps.** I ran:

```
ps aux --sort=-%mem | head -10
```

The output showed the top 10 processes by memory, but every line was a kernel thread in square brackets, such as `[kthreadd]` and `[kworker/R-rcu_gp]`, and every `%MEM` was `0.0`. Kernel threads don't use user memory, so `ps` sorted them to the top with nothing useful to show. This list doesn't tell me what's using memory on this machine, so I moved to `top`.

![ps aux sorted by memory, showing only kernel threads with 0.0 %MEM](../images/ubu01-ps-top-memory.png)

**Part 2: Watch processes live with top.** I ran `top`. The first lines showed the load average as `1.02, 0.86, 0.79`, 212 tasks, and 3398.8 MiB of memory with 1668.3 MiB available. I pressed `Shift+M` to sort by memory. The top of the list then showed real user programs: `gnome-shell` at 13.8% memory, `ptyxis` (the terminal) at 10.1%, and `VBoxClient` at 9.2%. I also saw `unattended-upgr` running as root at 111.1% CPU, which I'll look at again in the packages guide. I pressed `q` to quit.

![top sorted by memory, with gnome-shell, ptyxis, and VBoxClient at the top](../images/ubu01-top-sorted-memory.png)

**Part 3: Start a test process and stop it.** I started a process that does nothing for 600 seconds:

```
sleep 600 &
pgrep -a sleep
```

The `&` ran it in the background. The shell printed the job number `[1]` and `pgrep -a sleep` printed the process ID, `9645 sleep 600`. Then I stopped it with `kill` and the PID, and checked again:

```
kill 9645
pgrep -a sleep
```

The shell printed `[1]- Terminated sleep 600`, and the second `pgrep` no longer listed PID 9645. The `kill` command sends the process a termination signal. A second test process (PID 9670) was still running, so I stopped it the same way with `kill 9670`.

My first tries failed. I typed `kill <PID>` with the angle brackets still in it, and bash printed `syntax error near unexpected token 'newline'`. The `<` is a bash redirect, so the command never ran. The process kept running until I typed the number with no brackets.

![Terminal showing sleep 600 running as PID 9645, the failed kill attempts with the brackets, and the successful kill of 9645 and 9670](../images/ubu01-kill-test-process.png)

**Part 4: Check a service with systemctl.** I ran these three commands:

```
systemctl status cron
systemctl is-active cron
systemctl is-enabled cron
```

The status screen showed `cron.service` as `loaded` and `enabled`, `Active: active (running)`, and Main PID 1081. The log lines at the bottom showed cron running jobs as root, such as the anacron check at 16:30 and 17:30. `is-active` printed `active`, and `is-enabled` printed `enabled`. `is-active` tells me whether the service is running right now. `is-enabled` tells me whether it starts at boot. I pressed `q` to leave the status screen.

![systemctl status cron showing active (running), enabled, and the recent log lines](../images/ubu01-systemctl-status-cron.png)

**Part 5: Stop and start the service.** I ran:

```
sudo systemctl stop cron
systemctl is-active cron
sudo systemctl start cron
systemctl is-active cron
```

After the stop, `is-active` printed `inactive`. After the start, it printed `active`. The first `sudo` attempt asked for my password and failed, so I entered it again and the command ran. I never type a password into a file or a screenshot. The shell is the only place it goes.

![Terminal showing cron stopped (inactive) and started again (active)](../images/ubu01-cron-stop-start.png)

**Part 6: Look for failed services.** I ran:

```
systemctl --failed
```

It printed `0 loaded units listed.`, which means no service on this VM has failed.

![systemctl --failed showing 0 loaded units listed](../images/ubu01-systemctl-failed.png)

## Troubleshooting

| Problem | What caused it | How I fixed it |
|---------|----------------|----------------|
| `ps aux --sort=-%mem` showed only kernel threads at 0.0% | Kernel threads in brackets don't use user memory, so they sort to the top with no useful numbers | I used `top`, then `Shift+M`, to see the real programs that use memory |
| `bash: syntax error near unexpected token 'newline'` after `kill <PID>` | I typed the placeholder `<PID>` literally. The angle brackets are a bash redirect, so the command never ran | I replace `<PID>` with the number that `pgrep` printed, such as `kill 9361` |
| `sudo: Authentication failed, try again.` | I typed the wrong password on the first try | I entered it again and the command ran. I don't write passwords down |
| `[1]+ Done sleep 300` appeared before I ran `kill` | `sleep 300` ends on its own after 300 seconds, so it finished before my kill step | I need to send `kill` before the 300 seconds pass, or use a longer sleep, such as `sleep 600 &` |

## What I learned

- `ps` gives a snapshot of processes, and the kernel threads in brackets are normal. `top` shows live usage, and `Shift+M` sorts it by memory.
- `pgrep -a` finds a process by name and shows its PID. I need that PID for `kill`.
- A placeholder in angle brackets is for me to replace, not to type. Bash reads `<` as a redirect, which causes the syntax error.
- `systemctl is-active` shows whether a service is running now, and `is-enabled` shows whether it starts at boot. Both matter when a service seems to be down after a reboot.
- `systemctl --failed` is the first check when a machine has a problem with a service. Zero failed units means no service failed on this VM.