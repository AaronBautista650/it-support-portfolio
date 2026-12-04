# Printer won't print

## Objective

I wanted to handle a printer problem the way a Tier 1 tech should: reproduce the stuck print job, log the checks, restart the print service, prove the fix with a test print, and tell the customer what was done before I close the ticket. Printer tickets are among the most common help desk calls, and a restart fixes many of them, but only after you confirm the cause.

## Environment

- Ticketing: Jira Service Management, Support space (key `SUP`), Standard trial
- Request key: SUP-9
- Request type: Report a system problem
- Work type: [System] Incident
- Component: None selected (the create form has no Select a system field for this request)
- Priority: Medium (P3)
- Requested by: hhoward@example.com
- Lab: WIN11-01 (Windows 11 Enterprise)
- Test users: None. I tested on the signed-in WIN11-01 account
- Tools: Notepad, Microsoft Print to PDF, Services, elevated PowerShell, File Explorer

## Steps

**Part 1: Reproduce the stuck print service.** On WIN11-01, I stopped the Print Spooler service from an elevated PowerShell. The Services console wouldn't let my standard session stop it. Then I opened Notepad and chose **Print**. The print dialog stalled on "Loading preview" with no printer loaded. No error message appeared. The dialog just stayed there, which matches the customer's report that the document won't print.

![Notepad print dialog stuck on Loading preview with no printer selected while the Print Spooler service is stopped](../images/jsm-ticket-05-stuck.png)

**Part 2: Create the request.** In the Support space, I clicked **Create** and chose the SUP project, the work type **[System] Incident**, and the request type **Report a system problem**. I set **Raise this request on behalf of** to hhoward@example.com. The summary is "Printer won't print," and the description is in the customer's words: "My document won't print."

![Create form with Report a system problem, hhoward@example.com as the requester, the summary, and the description](../images/jsm-ticket-05-create.png)

**Part 3: Check the queues.** The request appeared in **Unassigned** as SUP-9, reported by hhoward@example.com, with the status Open.

![Unassigned queue showing SUP-9 with reporter hhoward@example.com and status Open](../images/jsm-ticket-05-queue.png)

**Part 4: Set priority and log the checks.** In the **Details** panel, I set the priority to **Medium**. Then I added an internal note under **Activity** listing the checks: "Confirmed the print job is stuck in the queue. Confirmed the Print Spooler service is stopped."

![Details panel showing Priority Medium, with the internal note logging the checks](../images/jsm-ticket-05-details.png)

**Part 5: Take ownership.** I clicked **Assign to me** and changed the status to **Work in progress**. The ticket shows Aaron Bautista as the assignee.

![SUP-9 Work in progress, assigned to Aaron Bautista](../images/jsm-ticket-05-in-progress.png)

**Part 6: Restart the Print Spooler service.** In the same elevated PowerShell, I ran `Start-Service -Name Spooler`, then `Get-Service Spooler`, which showed the service as Running. After that, I logged the fix as an internal note: "Print spooler service restarted, problem resolved."

![Elevated PowerShell showing Start-Service Spooler and Get-Service Spooler with status Running](../images/jsm-ticket-05-restarted.png)

**Part 7: Verify with a test print.** I printed `type one line.txt` from Notepad and chose **Microsoft Print to PDF**. Notepad showed **Now printing type one line.txt**, and the **Save Print Output As** dialog opened in Documents. That confirms the job reached the printer. This shows the spooler works without needing a physical printer. The printing message is on the left side of the screen, next to the save prompt.

![Notepad showing Now printing type one line.txt next to the Save Print Output As dialog during the test print to Microsoft Print to PDF](../images/jsm-ticket-05-printed.png)

**Part 8: Reply to the customer.** I clicked **Reply to customer** and told the requester the print service is restarted. The customer replies posted on the ticket read: "The print service has been restarted and should be fully functional." and "The printing service issue should now be resolved. Please give it another try and reach out if you run into any more trouble."

![Customer replies on SUP-9 saying the print service has been restarted and the issue should be resolved](../images/jsm-ticket-05-reply.png)

**Part 9: Resolve and close.** I set the status to **Completed**, then **Closed**. The SLA panel shows the first response was met at 8:06 PM, within the 6-hour target for Medium priority incidents.

![SUP-9 Completed, with the SLA panel showing first response met](../images/jsm-ticket-05-resolved.png)

![SUP-9 Closed, showing the internal notes, the customer replies, and the SLA panel](../images/jsm-ticket-05-closed.png)

## Troubleshooting

| Problem | What caused it | How I fixed it |
|---------|----------------|----------------|
| **Stop** and **Restart** were greyed out in the Services console | The Services console was open in a standard user session, and standard users can't stop or start services | I closed Services, opened PowerShell as administrator, and ran `Stop-Service -Name Spooler` and `Start-Service -Name Spooler` there |
| The Notepad print dialog stalled on "Loading preview" with no printer | The Print Spooler service was stopped, so the print dialog couldn't load printers | Restarting the service fixed it. The test print confirmed it |
| The status path for an incident differs from a service request | Incidents use Open, Work in progress, Completed, and Closed. Service requests use Waiting for support, In Progress, Resolved, and Closed | I followed the incident path for this ticket and recorded it here |

## What I learned

- Stopping or starting a service needs an elevated session. If the options are greyed out, check that you're running as administrator.
- Print a test file to Microsoft Print to PDF to prove the print path works without a physical printer.
- Log the checks and the fix as internal notes, and reply to the customer with a clear next step: try the print again.
- Incidents and service requests use different status paths. Check the work type before you set the status.