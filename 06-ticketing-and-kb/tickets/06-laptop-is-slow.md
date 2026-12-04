# Laptop is slow

## Objective

I wanted to handle a slow laptop report the way a Tier 1 tech should: reproduce the slowdown, find the cause before I change anything, disable the app that's using the resources, confirm the fix after sign-in, and tell the customer what was done with a clear next step. Slow-laptop tickets are common, and the usual cause is an app that starts at sign-in and never gets checked.

## Environment

- Ticketing: Jira Service Management, Support space (key `SUP`), Standard trial
- Request key: SUP-10
- Request type: Report a system problem
- Work type: [System] Incident
- Component: None selected (the create form has no Select a system field for this request)
- Priority: Medium (P3)
- Requested by: hhoward@example.com
- Lab: WIN11-01 (Windows 11 Enterprise)
- Test users: `hruser` (Henry Ruser) signed in on WIN11-01
- Tools: Task Manager, PowerShell, Notepad, File Explorer

## Steps

**Part 1: Reproduce the slowdown.** On WIN11-01, the lab script `C:\Lab\slow-startup-test.ps1` runs at sign-in through a shortcut in the Startup folder. It holds 500 MB of memory. In **Task Manager > Details**, I added the **Commit size** column and sorted by it. The PowerShell process (PID 8996) shows 575,904 K committed, running as `hruser`. This matches the customer's report that the laptop is slow since they started it.

![Task Manager Details tab showing powershell.exe (PID 8996) with 575,904 K commit size, running as hruser](../images/jsm-ticket-06-slow.png)

**Part 2: Create the request.** In the Support space, I clicked **Create** and chose the SUP project, the work type **[System] Incident**, and the request type **Report a system problem**. I set **Raise this request on behalf of** to hhoward@example.com. The summary is "Laptop is slow," and the description is in the customer's words: "My laptop is running really slow since I started today." I left **Affected services** blank.

![Create form with Report a system problem, hhoward@example.com as the requester, the summary, and the description](../images/jsm-ticket-06-create.png)

**Part 3: Check the queues.** The request appeared in **Unassigned** as SUP-10, reported by hhoward@example.com, with the status Open.

![Unassigned queue showing SUP-10 with reporter hhoward@example.com and status Open](../images/jsm-ticket-06-queue.png)

**Part 4: Set priority and log the checks.** In the **Details** panel, I set the priority to **Medium**. Before I changed anything, I added an internal note under **Activity** listing the checks: "Confirmed a startup app is using high memory and CPU at sign-in. Confirmed it is set to start automatically."

![Details panel showing Priority Medium, with the internal note logging the checks](../images/jsm-ticket-06-details.png)

**Part 5: Take ownership.** I clicked **Assign to me** and changed the status to **Work in progress**. The ticket shows Aaron Bautista as the assignee.

![SUP-10 Work in progress, assigned to Aaron Bautista](../images/jsm-ticket-06-in-progress.png)

**Part 6: Disable the startup app.** In **Task Manager > Startup apps**, I selected the `powershell.exe` entry for the slow startup script and clicked **Disable**. The entry now shows Disabled, so the script no longer starts at sign-in. I logged the change as an internal note: "Disabled app, App no longer runs on startup, it has been disabled."

![Task Manager Startup apps with powershell.exe set to Disabled](../images/jsm-ticket-06-disabled.png)

**Part 7: Verify the fix.** I signed out and back in on WIN11-01. In **Task Manager > Processes**, sorted by memory, the PowerShell process no longer appears near the top, and the memory use is back to normal.

![Task Manager Processes tab after sign-in with no PowerShell process near the top](../images/jsm-ticket-06-after.png)

**Part 8: Reply to the customer.** I clicked **Reply to customer** and told the requester the startup app is disabled. The customer replies posted on the ticket read: "We identified an app that was using high memory and CPU at sign in and have disabled is. This should improve the speed of your laptop. Reach out to us if you are still experiencing issues." and "I have disabled the app, If the laptop is still running slow, please reach out to us."

![Customer replies on SUP-10 saying the app that was using high memory at sign-in has been disabled](../images/jsm-ticket-06-reply.png)

**Part 9: Resolve and close.** I set the status to **Completed**, then **Closed**. The SLA panel shows the first response was met at 9:37 PM, within the 6-hour target for Medium priority incidents.

![SUP-10 Completed, with the SLA panel showing first response met](../images/jsm-ticket-06-resolved.png)

![SUP-10 Closed, showing the internal notes, the customer replies, and the SLA panel](../images/jsm-ticket-06-closed.png)

## Troubleshooting

| Problem | What caused it | How I fixed it |
|---------|----------------|----------------|
| The startup script didn't run at sign-in, and the window closed right away | Windows blocks `.ps1` scripts by default with the Restricted execution policy | I added `-ExecutionPolicy Bypass` to the shortcut target. This applies to the lab shortcut only, and I didn't change the system policy |
| Task Manager didn't show the 500 MB in the Memory column | The script allocated the array but never wrote to it, so Windows didn't count the memory as in use. The Memory column also shows only the working set, which Windows can trim | I added a line that fills the array, and I used the **Commit size** column in Task Manager Details to confirm the memory |
| A long PowerShell command was cut off when pasted in one go | The line broke partway, so PowerShell waited for more input | I cancelled with Ctrl+C and pasted the command again as a single line |

## What I learned

- Check the Startup apps list and the Processes list before you disable anything, so you know which app is causing the slowdown.
- The default execution policy blocks `.ps1` scripts. For a lab, use `-ExecutionPolicy Bypass` in the shortcut. Don't change the system policy to make one script run.
- Task Manager's Memory column shows the working set, which can be far lower than the memory an app has committed. Use the Commit size column to check committed memory.
- Disabling a startup app is easy to reverse. Log what you disabled, and tell the customer to reach out if the laptop is still slow.