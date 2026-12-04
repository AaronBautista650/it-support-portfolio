# Install 7-Zip

## Objective

I wanted to handle a software request the way a Tier 1 tech should: confirm the software is missing, log the check, get manager approval before installing anything, install the approved software, verify it works, and tell the customer what was installed. Software installs need approval first, because an unapproved install can break policy or add risk to the PC.

## Environment

- Ticketing: Jira Service Management, Support space (key `SUP`), Standard trial
- Request key: SUP-15
- Request type: Request new software
- Work type: [System] Service request
- Component: None selected (the create form has no Select a system field for this request)
- Priority: Low (P4)
- Requested by: hhoward@example.com
- Lab: WIN11-01 (Windows 11 Enterprise), DC01 (Windows Server 2022, file share `\\VBOXSVR\share` from the VirtualBox host)
- Software: 7-Zip 26.06 (x64), installer `7z2606-x64.exe`
- Test users: None. I tested on the signed-in WIN11-01 account
- Tools: Windows PowerShell (Run as administrator), `Test-Path`, `Copy-Item`, `Start-Process`, `winget`, File Explorer

## Steps

**Part 1: Confirm the software is missing.** Before I created the request, I opened an administrator PowerShell on WIN11-01 and ran `Test-Path "C:\Program Files\7-Zip\7z.exe"`. The result was `False`, so 7-Zip was not installed.

![Administrator PowerShell showing the baseline Test-Path check on C:\Program Files\7-Zip\7z.exe returning False](../images/jsm-ticket-09-baseline.png)

![Administrator PowerShell showing Test-Path returning False, which confirms 7-Zip is not installed](../images/jsm-ticket-09-missing.png)

**Part 2: Create the request.** In the Support space, I clicked **Create** and chose the SUP project, the work type **[System] Service request**, and the request type **Request new software**. I set **Raise this request on behalf of** to hhoward@example.com. The summary is "Install 7-Zip," and the description is in the customer's words: "Please install 7-Zip on my PC so I can open compressed files."

![Create form with Request new software, hhoward@example.com as the requester, the summary, and the description](../images/jsm-ticket-09-create.png)

**Part 3: Check the queues.** The request appeared in **Unassigned** as SUP-15, reported by hhoward@example.com, with the status Waiting for support.

![Unassigned queue showing SUP-15 with reporter hhoward@example.com and status Waiting for support](../images/jsm-ticket-09-queue.png)

**Part 4: Set priority and log the check.** In the **Details** panel, I set the priority to **Low**. Then I added an internal note under **Activity** logging the check: "Confirmed 7-Zip is not installed on WIN11-01. Checking approval before installing."

![Details panel showing Priority Low, with the internal note logging the check](../images/jsm-ticket-09-details.png)

**Part 5: Ask the customer to confirm.** I clicked **Reply to customer** and asked the requester to confirm the need. The reply is posted as: "Hello, I am confirming that 7-Zip should be installed on your PC. Please reply to confirm you need it".

![Customer reply on SUP-15 asking the requester to confirm the 7-Zip install](../images/jsm-ticket-09-approval-request.png)

**Part 6: Log the approval.** The manager approved the install by email, outside Jira. I did not install anything until the approval was logged. I added an internal note under **Activity**: "Manager approval confirmed to install 7-Zip on WIN11-01."

![SUP-15 Activity with the internal note logging manager approval](../images/jsm-ticket-09-approved.png)

**Part 7: Take ownership.** I clicked **Assign to me** and changed the status to **In Progress**. The ticket shows Aaron Bautista as the assignee.

![SUP-15 In Progress, assigned to Aaron Bautista](../images/jsm-ticket-09-in-progress.png)

**Part 8: Install 7-Zip.** I tried the package manager first. In the administrator PowerShell, I ran `winget install --id 7zip.7zip -e --silent --accept-package-agreements --accept-source-agreements`. It failed with "Failed when opening source(s)," so WIN11-01 could not reach the winget package source. I used the local installer instead:
1. In File Explorer, I opened `\\VBOXSVR\share`, which holds the installer `7z2606-x64.exe`. I first tried `7z2409-x64.exe` in the command, and the copy failed because that file name does not exist in the share.
2. I created `C:\Lab` and copied the installer to `C:\Lab\7z-setup.exe` with `Copy-Item "\\VBOXSVR\share\7z2606-x64.exe" -Destination C:\Lab\7z-setup.exe`. `Get-Item C:\Lab\7z-setup.exe` showed the file at 1,659,704 bytes.
3. I ran the silent install with `Start-Process -FilePath C:\Lab\7z-setup.exe -ArgumentList '/S' -Wait`. The command returns no output, so I waited for the prompt to come back before I continued. I logged the install as an internal note: "7-Zip installed on WIN11-01."

![Administrator PowerShell showing the failed winget install with "Failed when opening source(s)"](../images/jsm-ticket-09-winget-failed.png)

![Administrator PowerShell showing the copy of 7z2606-x64.exe to C:\Lab\7z-setup.exe and Get-Item output](../images/jsm-ticket-09-copy.png)

![Administrator PowerShell showing Start-Process running the silent installer and returning to the prompt](../images/jsm-ticket-09-install.png)

**Part 9: Verify the install.** I ran `Test-Path "C:\Program Files\7-Zip\7z.exe"`, which returned `True`. Then I ran `& "C:\Program Files\7-Zip\7z.exe"`, and the output shows the banner "7-Zip 26.06 (x64)" with the usage text. I logged the check as an internal note: "Verified 7-Zip is installed at C:\Program Files\7-Zip\7z.exe."

![Administrator PowerShell showing Test-Path returning True for C:\Program Files\7-Zip\7z.exe](../images/jsm-ticket-09-verified.png)

![Administrator PowerShell showing the 7-Zip 26.06 (x64) banner from running 7z.exe](../images/jsm-ticket-09-verified-2.png)

**Part 10: Reply to the customer.** I clicked **Reply to customer** and posted: "7-Zip has been installed on your PC. You can now open compressed files with it. Please reach out if you have any problems opening files."

![Customer reply on SUP-15 stating 7-Zip has been installed](../images/jsm-ticket-09-reply.png)

**Part 11: Resolve and close.** I set the status to **Resolved**, then **Closed**. The SLA panel shows Time to resolution met at 9:45 PM.

![SUP-15 Resolved, with the customer reply and the internal notes in Activity](../images/jsm-ticket-09-resolved.png)

![SUP-15 Closed, showing the internal notes, the customer reply, and the SLA panel](../images/jsm-ticket-09-closed.png)

7-Zip remains installed on WIN11-01, matching the customer reply.

## Troubleshooting

| Problem | What caused it | How I fixed it |
|---------|----------------|----------------|
| `winget install` failed with "Failed when opening source(s)" | WIN11-01 could not open the winget package source, so the install couldn't start | I used the local installer from the shared folder instead |
| `Copy-Item` returned "Cannot find path" for `7z2409-x64.exe` | The file name in the command was wrong. The share holds `7z2606-x64.exe` | I checked the folder in File Explorer and copied `7z2606-x64.exe` |
| `Start-Process` returned no output | The silent installer gives no message when it finishes. The `-Wait` argument holds the prompt until it's done | I waited for the prompt to return, then verified the install with `Test-Path` and the 7-Zip banner |
| The lab VM was not available for the first copy | VirtualBox shared folders must be set up and auto-mounted before the file share appears | I added `C:\VMShare` as the shared folder `share` with auto-mount, then used `\\VBOXSVR\share` |

## What I learned

- Check the software before you ask for approval, and record the result in the ticket.
- Get approval and log it in the ticket before you install anything.
- If the package manager can't reach its source, use the approved local installer and record the failure in your notes.
- Check the exact file name in the share before you copy it.
- Verify the install with a file check and a run of the program. A silent install gives no output, so don't assume it worked.