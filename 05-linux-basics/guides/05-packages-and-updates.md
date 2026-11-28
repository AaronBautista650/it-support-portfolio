# Packages and Updates

## Objective

I wanted to learn how Ubuntu installs, updates, and removes software from the terminal. Help desk work often comes down to "the app is missing" or "the system needs updates," and I need to know where updates come from, how to install a tool, and how to check whether a package is on a machine. I also learned that a VM can be on the internal lab network and still have no internet, so I need to check both before I troubleshoot an update.

## Environment

- VM: UBU01, Ubuntu 26.04.1 LTS, running in VirtualBox
- Network: two adapters. Adapter 1 is on `labnet` (`enp0s3`, `192.168.10.30`) for DC01 and the lab. Adapter 2 is NAT (`enp0s8`, `10.0.3.15`, default gateway `10.0.3.2`) for internet access.
- User: `labadmin`, home folder `/home/labadmin`
- Tools: `ping`, `apt`, `cat`, `dpkg`, `which`, `systemctl`
- Test package: `tree`, a small command that shows a folder's contents as a tree

## Steps

**Part 1: Check both networks.** I ran two pings. DC01 is on the lab network, and `archive.ubuntu.com` is on the internet.

```
ping -c 2 192.168.10.10
ping -c 2 archive.ubuntu.com
```

Both got replies. The lab ping to DC01 was `0% packet loss` at about 0.7 ms, and the internet ping was about 10 to 17 ms. Before this I had added the NAT adapter, which gave the VM internet access without changing the lab adapter.

![Two pings from UBU01: 192.168.10.10 on labnet and archive.ubuntu.com on the internet, both with 0% packet loss](../images/ubu01-ping-labnet-vs-internet.png)

**Part 2: Refresh the package list.** I ran:

```
sudo apt update
```

Ubuntu checked its package servers and printed `315 packages can be upgraded.` `apt update` doesn't install anything. It only refreshes the list of what's available. Each `Hit` line means that source had no changes since the last check.

![sudo apt update showing 315 packages can be upgraded](../images/ubu01-apt-update.png)

**Part 3: See where updates come from.** I ran:

```
cat /etc/apt/sources.list.d/ubuntu.sources
```

The file lists the repositories `apt` uses. The `URIs` lines point to `archive.ubuntu.com` and `security.ubuntu.com`. Each `Suites` line is a release channel, such as `resolute-updates` for regular updates and `resolute-security` for security fixes.

![cat of ubuntu.sources showing the archive and security repositories](../images/ubu01-apt-sources.png)

**Part 4: Install a small package.** I ran:

```
sudo apt install -y tree
tree -L 1 ~
```

`apt` downloaded `tree` from `archive.ubuntu.com` (53.5 kB) and installed it. `tree -L 1 ~` printed my home folder one level deep: Desktop, Documents, Downloads, Music, Pictures, Public, snap, Templates, and Videos. The `-y` flag answers yes to the install prompt.

![sudo apt install -y tree, then tree -L 1 showing the home folder](../images/ubu01-install-tree.png)

**Part 5: Check the installed package.** I ran:

```
dpkg -l tree
which tree
dpkg -s bash | head -8
dpkg -L bash | head -10
```

`dpkg -l tree` showed `ii tree 2.3.1-1 amd64`. The `ii` means installed and configured. `which tree` printed `/usr/bin/tree`. `dpkg -s bash` showed `Status: install ok installed` and `Essential: yes`. `dpkg -L bash` listed the files that the bash package installed, such as `/usr/bin/bash` and `/etc/skel/.bashrc`.

![dpkg -l tree showing ii, which tree showing /usr/bin/tree, and dpkg -s and -L for bash](../images/ubu01-dpkg-tree.png)

**Part 6: Check a package that isn't installed.** I ran:

```
dpkg -s curl | head -8
```

It printed `package 'curl' is not installed`. This is a normal result on this VM, since `curl` isn't part of the base install. Checking for a package this way shows whether it's there before I troubleshoot a tool that's missing.

![dpkg -s curl showing curl is not installed](../images/ubu01-dpkg-curl.png)

**Part 7: Remove the package.** I ran:

```
sudo apt remove -y tree
which tree
```

`apt` listed `tree` under REMOVING and freed 125 kB. `which tree` printed nothing, so the command is gone.

![sudo apt remove -y tree, then which tree printing nothing](../images/ubu01-remove-tree.png)

**Part 8: Check automatic updates.** I ran:

```
systemctl status unattended-upgrades
cat /etc/apt/apt.conf.d/20auto-upgrades
```

The status showed `unattended-upgrades.service` as `active (running)` and `enabled`. The config file had `APT::Periodic::Update-Package-Lists "1";` and `APT::Periodic::Unattended-Upgrade "1";`. Those two settings mean the system refreshes its package list and installs updates without anyone running `apt`. The file doesn't set a schedule, so the default applies, which is once a day.

![systemctl status unattended-upgrades showing active, and 20auto-upgrades with both settings set to 1](../images/ubu01-auto-upgrades.png)

## Troubleshooting

| Problem | What caused it | How I fixed it |
|---------|----------------|----------------|
| `ping 192.168.10.10` returned `Destination Host Unreachable` | DC01 was powered off, so nothing answered on the labnet segment | I turned DC01 on, and the next ping replied. The first two tries failed while it booted |
| `dpkg -s curl` returned `package 'curl' is not installed` | `curl` isn't in the base Ubuntu install on this VM | This is expected. I checked a package that is installed (`bash`) to show the output for a present package |
| `head 8: cannot open '8' for reading` | I typed `head 8` without the dash, so `head` read `8` as a filename | I used `head -8` |
| `dpkg-query: error: --listfiles needs at least one package name` | I ran `dpkg -L` with no package name | I added the package name, such as `dpkg -L bash` |

## What I learned

- `ping` to a lab address and to the internet tests two different paths. If one works and the other doesn't, the problem is that path, not the whole network.
- `apt update` refreshes the package list, and `apt install` and `apt remove` change what's installed. Running `update` first makes sure the install gets the current version.
- `ubuntu.sources` shows where updates come from. If `apt update` fails, that file is the first place to check.
- `dpkg -l`, `dpkg -s`, and `dpkg -L` read the local package database, so they work even without internet. `which` shows whether a command is on the path.
- Unattended upgrades run on their own once `20auto-upgrades` sets both values to `1`. That's why I'll check them before I assume a machine is up to date.