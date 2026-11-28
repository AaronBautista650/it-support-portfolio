# Users and Groups on Ubuntu

## Objective

I wanted to learn how Linux tracks users and groups, and how to create, change, and remove an account from the terminal. Help desk work often means adding someone to a group so they get access to a shared folder or a tool, and sometimes locking an account when something looks wrong. I practiced each of those steps on a test account, `testuser1`, and then removed it.

## Environment

- VM: UBU01, Ubuntu 26.04.1 LTS, running in VirtualBox on labnet
- Admin user: `labadmin`, a member of the `sudo` group
- Test user: `testuser1`, created with a home folder and `/bin/bash` as its login shell
- Test group: `helpdesk`, created for this guide and removed at the end
- Tools: `id`, `groups`, `useradd`, `passwd`, `groupadd`, `usermod`, `getent`, `su`, `passwd -S`, `userdel`, `groupdel`

## Steps

**Part 1: Check my own user and groups.** I ran `id` and `groups` to see which groups `labadmin` belongs to. `labadmin` is in `sudo`, which is why `sudo` works for it. `id` also shows the user's UID and GID, which are the numbers Linux uses to track the account.

![id and groups output showing labadmin's UID, GID, and group list](../images/ubu01-id-groups.png)

**Part 2: Create a test user.** I ran `sudo useradd -m -s /bin/bash testuser1`. The `-m` option creates a home folder, and `-s /bin/bash` sets the login shell. The command printed nothing, which means it worked. Then I checked it with `id testuser1` and `getent passwd testuser1`. `id` showed UID 1001, and `getent` showed the home folder `/home/testuser1` and shell `/bin/bash`.

![id and getent output showing the new user testuser1 with UID 1001 and home folder /home/testuser1](../images/ubu01-useradd-id-testuser1.png)

**Part 3: Set the password.** I ran `sudo passwd testuser1` and typed a password at the prompt. It printed "password updated successfully." I didn't write the password down or put it in a screenshot.

**Part 4: Create a group and add the user.** I ran `sudo groupadd helpdesk` to create the group. Then I ran `sudo usermod -aG helpdesk testuser1`. The `-a` means *append*, so the user is added to `helpdesk` without being removed from any other group. `getent group helpdesk` showed `testuser1` as a member, and `id testuser1` showed `1002(helpdesk)` in the group list.

![getent group and id output showing testuser1 in the helpdesk group](../images/ubu01-helpdesk-group.png)

**Part 5: Check who is in the sudo group.** I ran `getent group sudo`. It showed `sudo:x:27:labadmin`, so `labadmin` is the only user who can run admin commands with `sudo`. `testuser1` isn't in it, which is the point: a help desk account shouldn't have full admin rights unless it needs them.

![getent group sudo output showing labadmin as the only member](../images/ubu01-sudo-group.png)

**Part 6: Switch to the test user.** I ran `su - testuser1`, typed the test user's password, and checked with `whoami`. It printed `testuser1`, so the switch worked. Then I ran `exit` to go back to `labadmin`.

![su to testuser1, whoami printing testuser1, and exit back to labadmin](../images/ubu01-su-testuser1.png)

**Part 7: Lock and unlock the account.** I ran `sudo usermod -L testuser1` to lock the account. `sudo passwd -S testuser1` showed `L` in the status column. Then I ran `sudo usermod -U testuser1` to unlock it, and the status changed to `P`, which means the account has a usable password again.

![passwd -S output showing L after the lock and P after the unlock](../images/ubu01-lock-unlock-status.png)

**Part 8: Remove the test account and group.** I ran `sudo userdel -r testuser1`. The `-r` option also removes the home folder. It printed a warning about the mail spool, `/var/mail/testuser1`, which doesn't exist on this VM, so the warning is harmless. A second `userdel` run said the user "does not exist," which confirmed the account was gone. Then I removed the group with `sudo groupdel helpdesk`. `getent passwd testuser1` printed nothing, which confirmed the user is gone.

![userdel and groupdel commands, the mail spool warning, and getent passwd printing nothing](../images/ubu01-userdel-cleanup.png)

## Troubleshooting

| Problem | What caused it | How I fixed it |
|---------|----------------|----------------|
| `idtestuser1: command not found` | I typed the command without a space between `id` and `testuser1` | I retyped it as `id testuser1`. The space matters, because the shell reads `idtestuser1` as one command name |
| `getentgroup sudo: command not found` | The command is `getent group sudo`, and I left out the space between `getent` and `group` | I retyped it as `getent group sudo` |
| `userdel: testuser1 mail spool (/var/mail/testuser1) not found` | The VM doesn't have a mail spool for the new user. This is a warning, not an error | I ignored it. The account was still removed |
| `userdel: user 'testuser1' does not exist` | The first `userdel -r` had already removed the account | I confirmed the account was gone with `getent passwd testuser1`, which printed nothing |

## What I learned

- `id` and `getent` show the same account from two sides: `id` shows the groups, and `getent` shows the user record and home folder.
- `usermod -aG` adds a user to a group. If I leave out the `a`, the user is removed from every other group, which could break their access.
- `getent group sudo` tells me who has admin rights. I check it before I add anyone to a privileged group.
- `passwd -S` shows whether an account is locked (`L`), has a password (`P`), or has no password (`NP`). It's the fastest check when someone says they're locked out.
- A cleanup step should be checked. Running `getent passwd testuser1` after `userdel` is how I know the account is actually gone.