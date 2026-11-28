# File Permissions and Shared Folders on Ubuntu

## Objective

I wanted to learn how Linux decides who can read, write, and run a file, and how to set up a shared folder for a group. Help desk work often comes down to "why can't this user open the file?" The answer is usually in the permissions, so I practiced reading them and changing them, and I tested the results with a second user.

## Environment

- VM: UBU01, Ubuntu 26.04.1 LTS, running in VirtualBox on labnet
- Admin user: `labadmin`
- Test user: `testuser1`, created for this guide and removed at the end
- Shared group: `sharedteam`, created for this guide and removed at the end
- Shared folder: `/srv/shared`, owned by `root` with group `sharedteam`
- Tools: `ls -l`, `ls -ld`, `chmod`, `chgrp`, `mkdir`, `umask`, `useradd`, `usermod`, `su`

## Steps

**Part 1: Read the permissions on system files.** I ran `ls -l /etc/passwd /etc/shadow`. Each line starts with 10 characters: the file type, then read, write, and execute for the owner, the group, and everyone else. `/etc/passwd` is `-rw-r--r--`, so everyone can read it. `/etc/shadow` is `-rw-r-----`, so only root and the `shadow` group can read it. That's why password hashes are stored there.

![ls -l output for /etc/passwd and /etc/shadow, showing who can read each file](../images/ubu01-ls-l-system-files.png)

**Part 2: Create a folder and a file.** I ran `mkdir ~/shared-test` and wrote a line into `notes.txt` with `echo`. `ls -l` showed `-rw-rw-r--`, owned by `labadmin`. The owner and group can read and write it, and others can only read it.

![ls -l of notes.txt in shared-test, showing -rw-rw-r-- owned by labadmin](../images/ubu01-ls-l-notes.png)

**Part 3: Change permissions with numbers.** I ran `chmod 640 ~/shared-test/notes.txt`. The number is the sum of read (4), write (2), and execute (1) for each of owner, group, and others. `640` means the owner reads and writes, the group reads, and others get nothing. `ls -l` showed `-rw-r-----`.

![chmod 640 and ls -l showing -rw-r----- on notes.txt](../images/ubu01-chmod-640.png)

**Part 4: Create a shared group and folder.** I ran `sudo groupadd sharedteam`, then created `/srv/shared` with `sudo mkdir /srv/shared` and gave it the group with `sudo chgrp sharedteam /srv/shared`. I used `/srv` because my home folder is locked down, and a test user couldn't reach it. `ls -ld /srv/shared` showed `drwxr-xr-x root sharedteam`. That means the group can read and enter the folder, but can't write to it yet.

![ls -ld of /srv/shared showing drwxr-xr-x owned by root with group sharedteam](../images/ubu01-srv-shared-permissions.png)

**Part 5: Test before the user is in the group.** I created `testuser1` with `sudo useradd -m -s /bin/bash testuser1`, set its password, and logged in with `su - testuser1`. Then I tried `echo "test" > /srv/shared/from-testuser1.txt`. It failed with "Permission denied," because `testuser1` isn't in `sharedteam` and others have no write access.

![testuser1 trying to write to /srv/shared and getting Permission denied](../images/ubu01-denied-before-group.png)

**Part 6: Add the user to the group, and test again.** I added `testuser1` to the group with `sudo usermod -aG sharedteam testuser1`, then logged in again, since group changes only apply to a new session. `id` showed `sharedteam` in the list. The write still failed with "Permission denied." The group has read and enter access to `/srv/shared`, but not write access, so membership alone wasn't enough. That's the lesson of this part.

**Part 7: Give the group write access and test again.** I ran `sudo chmod 2770 /srv/shared`. `ls -ld` showed `drwxrws---`. The `2` sets the setgid bit, so new files inherit the `sharedteam` group. After the change, `testuser1` wrote the file, and `ls -l /srv/shared` showed `-rw-rw-r-- testuser1 sharedteam`.

![chmod 2770, the drwxrws--- folder, and testuser1 writing a file that's owned by sharedteam](../images/ubu01-allowed-after-group.png)

**Part 8: Check the umask default.** `umask` decides which permission bits are removed from new files. My default was `0002`, not the `022` I expected from many guides. Ubuntu gives each user a private group, so the group can keep write access. A new file from `touch` came out as `-rw-rw-r--`. I then ran `umask 077`, and a new file came out as `-rw-------`, with no access for anyone but the owner. I set the umask back to `0002` afterward.

![umask 0002 default, and touch files showing -rw-rw-r-- and -rw------- after changing the umask](../images/ubu01-umask-compare.png)

**Part 9: Clean up.** I ran `sudo userdel -r testuser1`, which printed the same mail spool warning as Guide 2. Then I removed `/srv/shared`, the `sharedteam` group, and my test files, and checked with `getent passwd testuser1`, which printed nothing.

![cleanup commands and getent passwd printing nothing](../images/ubu01-permissions-cleanup.png)

## Troubleshooting

| Problem | What caused it | How I fixed it |
|---------|----------------|----------------|
| `sudo: Authentication failed` twice on `sudo groupadd sharedteam` | I typed the wrong password at the `[sudo]` prompt. The third try worked | I checked the group with `getent group sharedteam`. Use `labadmin`'s own password at the `[sudo]` prompt |
| `su: Authentication failure` after `usermod` | I typed the wrong password for `testuser1` | I ran `su - testuser1` again with the correct password |
| `Permission denied` after adding the user to `sharedteam` | The folder had group read and enter access but no group write access | I ran `sudo chmod 2770 /srv/shared`, which gives the group write access and sets the setgid bit |
| `unmask: command not found` | I meant `umask` and typed the wrong command | I ran `umask` to check the value, which was `0002` |
| `userdel: testuser1 mail spool (/var/mail/testuser1) not found` | The VM has no mail spool for the new user. This is a warning | I ignored it. The account was still removed |

## What I learned

- `ls -l` shows the permission string, the owner, and the group. I read it in three groups of three characters.
- `chmod` takes a number, where read is 4, write is 2, and execute is 1. Adding them up gives the permission for each group.
- A user needs group membership *and* the right group permission. Being in `sharedteam` didn't help until the folder had group write access.
- The setgid bit (`2` in `2770`) makes new files inherit the folder's group, so a shared folder stays shared.
- `umask` sets the default permissions for new files. On this VM it's `0002`, which gives the group write access. A stricter `077` gives only the owner access.
- Testing with a second user, both before and after a change, showed me what each step did. That's the habit I want to keep for help desk tickets.