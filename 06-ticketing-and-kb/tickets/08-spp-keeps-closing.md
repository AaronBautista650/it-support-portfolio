# App keeps closing

## Objective

I wanted to handle an app that closes on its own the way a Tier 1 tech should: reproduce the crash, log the checks before I change anything, read the crash record in Event Viewer, run the system file check and DISM, confirm nothing new has crashed, and tell the customer what I checked and what I found. The crash in this lab is a deliberate test, so the goal is to practice the steps and the notes. The evidence is the Event Viewer record, not a crash dialog.

## Environment

- Ticketing: Jira Service Management, Support space (key `SUP`), Standard trial
- Request key: SUP-14
- Request type: Report a system problem
- Work type: [System] Incident
- Component: None selected (the create form has no Select a system field for this request)
- Priority: Medium (P3)
- Requested by: hhoward@example.com
- Lab: WIN11-01 (Windows 11 Enterprise) on the `labnet` Internal Network, with DHCP from DC01 at 192.168.10.10
- Test users: None. I tested on the signed-in WIN11-01 account
- Tools: Windows PowerShell (Run as administrator), Get-WinEvent, `sfc`, DISM, `ipconfig`

## Steps

**Part 1: Reproduce the crash.** Before the test, I ran `ipconfig /renew` and `ipconfig /all` on WIN11-01. The lease returned 192.168.10.100 from DHCP server 192.168.10.10, with DNS 192.168.10.10 and a blank default gateway, which is expected on `labnet` because it has no router. Then I ran this single line in the administrator PowerShell window:

`powershell.exe -NoProfile -Command "[Environment]::FailFast('lab crash test')"`

No error dialog appeared. The crash is recorded in the Application log, so Event Viewer is the evidence, not a pop-up.

![Administrator PowerShell showing ipconfig /renew and ipconfig /all with IPv4 192.168.10.100, DNS 192.168.10.10, and a blank default gateway](../images/jsm-ticket-08-redo-baseline.png)

![Administrator PowerShell showing the FailFast command, with no error dialog](../images/jsm-ticket-08-redo-failed.png)

**Part 2: Create the request.** In the Support space, I clicked **Create** and chose the SUP project, the work type **[System] Incident**, and the request type **Report a system problem**. I set **Raise this request on behalf of** to hhoward@example.com. The summary is "App keeps closing," and the description is in the customer's words: "An app closes on its own when I open it."

![Create form with Report a system problem, hhoward@example.com as the requester, the summary, and the description](../images/jsm-ticket-08-redo-create.png)

**Part 3: Check the queues.** The request appeared in **Unassigned** as SUP-14, reported by hhoward@example.com, with the status Open.

![Unassigned queue showing SUP-14 with reporter hhoward@example.com and status Open](../images/jsm-ticket-08-redo-queue.png)

**Part 4: Set priority and log the checks.** In the **Details** panel, I set the priority to **Medium**. Before I opened Event Viewer, I added an internal note under **Activity** listing what I had confirmed: "Confirmed the app closed unexpectedly. Checking Event Viewer for the faulting app and error code before running repairs." The Details panel still shows the ticket as Unassigned at this point, because I took ownership in Part 5.

![Details panel showing Priority Medium, with the internal note logging the check before repairs](../images/jsm-ticket-08-redo-details.png)

**Part 5: Take ownership.** I clicked **Assign to me** and changed the status to **Work in progress**. The ticket shows Aaron Bautista as the assignee.

![SUP-14 Work in progress, assigned to Aaron Bautista](../images/jsm-ticket-08-redo-in-progress.png)

**Part 6: Check Event Viewer and log the result.** In the administrator PowerShell, I ran `Get-WinEvent -FilterHashtable @{LogName='Application'; Id=1000} -MaxEvents 3 | Format-List TimeCreated, Message`. The newest Event ID 1000 entry is `powershell.exe` at 6:16:23 PM with exception code 0x80131623. Its faulting path is `C:\WINDOWS\System32\WindowsPowerShell\v1.0\powershell.exe`, which is the test from Part 1. I logged the result as an internal note: "Event Viewer: powershell.exe faulted at 6:16:23PM, Event ID 1000, exception code 0x80131623. This was a deliberate FailFast lab test." I later edited the note to add the PM, and the doc quotes the edited text.

![Administrator PowerShell showing Get-WinEvent output with the 6:16:23 PM powershell.exe entry at the top](../images/jsm-ticket-08-redo-eventviewer.png)

![SUP-14 Activity with the Event Viewer note and the pre-check note](../images/jsm-ticket-08-redo-eventnote.png)

**Part 7: Run the system file check.** In the administrator Windows PowerShell (64-bit), I ran `sfc /scannow`. The result was "Windows Resource Protection did not find any integrity violations." I logged it as an internal note: "sfc /scannow: Windows Resource Protection did not find any integrity violations."

![Administrator PowerShell showing sfc /scannow with no integrity violations found](../images/jsm-ticket-08-redo-sfc.png)

**Part 8: Run DISM.** I ran `DISM /Online /Cleanup-Image /RestoreHealth`. The output shows 100.0% and "The restore operation completed successfully." I logged it as an internal note: "DISM /Online /Cleanup-Image /RestoreHealth completed successfully."

![Administrator PowerShell showing DISM /RestoreHealth completing successfully](../images/jsm-ticket-08-redo-dism.png)

**Part 9: Verify that nothing new has crashed.** I ran the Get-WinEvent check from Part 6 again. The newest Event ID 1000 entry is still the 6:16:23 PM test from Part 1, so no application error was logged after the repairs. I logged the check as an internal note: "Verification: no new Application Error entries after the repairs. Last entry is the Part 1 test at 6:16:23PM."

![Get-WinEvent output after the repairs, with 6:16:23 PM as the newest entry](../images/jsm-ticket-08-redo-verified.png)

![SUP-14 Activity showing the verification note, DISM note, sfc note, and Event Viewer note](../images/jsm-ticket-08-redo-verified-2.png)

**Part 10: Reply to the customer.** I clicked **Reply to customer** and posted: "Hello, we checked the app error logs and ran system file checks. No corrupted system files were found. Please try opening the app again, and let us know if it closes again."

![Customer reply on SUP-14 stating that no corrupted system files were found](../images/jsm-ticket-08-redo-reply.png)

**Part 11: Resolve and close.** I set the status to **Completed** in the Details panel. The SLA panel shows Time to first response met at 7:56 PM and Time to resolution met at 8:05 PM, within the 36-hour target for Medium priority. Closing the ticket is the last step.

![SUP-14 Completed, with the Activity showing the customer reply and the internal notes](../images/jsm-ticket-08-redo-resolved.png)

## Troubleshooting

| Problem | What caused it | How I fixed it |
|---------|----------------|----------------|
| The crash showed no error dialog | `FailFast` ends the process without showing a pop-up | I used the Application log entry as the evidence, and I logged its time and exception code |
| `sfc /scannow` printed "could not start the repair service" in the 32-bit PowerShell window | The Windows Modules Installer (`TrustedInstaller`) was stopped, and the x86 PowerShell window was not a good place to run the repair | I checked the service with `Get-Service TrustedInstaller`, started it, and ran `sfc /scannow` from the 64-bit administrator PowerShell |
| The WIN11-01 lease was lost while DC01 was powered off | DC01 was off, so the DHCP server was not answering | I started DC01 and ran `ipconfig /renew` on WIN11-01 until it returned 192.168.10.100 |
| The newest Event ID 1000 entry looked like a new crash | The entry was the FailFast test from Part 1, which is expected | I compared its timestamp with the time of the repairs. No entry was logged after the repairs |

## What I learned

- Check the crash record before you run repairs. Log the faulting app, the time, and the exception code first.
- A deliberate FailFast test always crashes, so a new crash after the test isn't a failure of the repair. Compare timestamps instead.
- Run `sfc` and DISM from the 64-bit administrator PowerShell. If `sfc` can't start its repair service, check `TrustedInstaller` first.
- Write each internal note with what the tool actually reported. "No integrity violations" is different from "repaired."
- Tell the customer what you checked and what you found. If nothing was corrupted, say so.