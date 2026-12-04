# Nobody can open internal sites or network folders

## Objective

I wanted to handle an office-wide outage the way a Tier 1 tech should: confirm the scope before anything else, log it, raise the priority, hand the ticket to the next tier while it stays open, restore the service, verify the fix from a client, and tell the customer what was restored. When many users are affected at once, the priority and the escalation matter more than the fix itself.

In the lab, one service on DC01 stands in for the outage. DC01 is the DNS server for every machine on `labnet`, so stopping its DNS Server service stops name lookups for all of them.

## Environment

- Ticketing: Jira Service Management, Support space (key `SUP`), Standard trial
- Request key: SUP-16
- Request type: Report a system problem
- Work type: [System] Incident
- Component: None selected (the create form has no Select a system field for this request)
- Priority: Highest
- Requested by: hhoward@example.com
- Lab: DC01 (Windows Server 2022, DNS Server at 192.168.10.10) and WIN11-01 (Windows 11 Enterprise), both on the `labnet` Internal Network
- Test users: None. I tested on the signed-in WIN11-01 account
- Tools: Windows PowerShell (Run as administrator), `Get-Service`, `Stop-Service`, `Start-Service`, `nslookup`, `ping`, `ipconfig`, Jira Service Management

## Steps

**Baseline.** Before the outage, I ran `nslookup dc01.lab.local` on WIN11-01. It returned DC01.lab.local at 192.168.10.10, so name lookup was working.

![Administrator PowerShell on WIN11-01 showing nslookup dc01.lab.local returning 192.168.10.10 before the outage](../images/jsm-ticket-10-baseline.png)

**Part 1: Simulate the outage.** On DC01, I ran `Get-Service DNS`, which showed Running. Then I ran `Stop-Service DNS` and `Get-Service DNS` again, which showed Stopped. This stops name resolution for every client that uses DC01 for DNS.

![Administrator PowerShell on DC01 showing Get-Service DNS Running, then Stop-Service DNS and Get-Service DNS showing Stopped](../images/jsm-ticket-10-outage.png)

**Part 2: Reproduce from a client.** On WIN11-01, `nslookup dc01.lab.local` timed out with "DNS request timed out" and "Request to UnKnown timed-out." `ping 192.168.10.10` got four replies. The network path works, but name lookup fails, which matches the report that internal sites and folders won't open.

![Administrator PowerShell on WIN11-01 showing nslookup timing out while ping to 192.168.10.10 succeeds](../images/jsm-ticket-10-failed.png)

**Part 3: Create the request.** In the Support space, I clicked **Create** and chose the SUP project, the work type **[System] Incident**, and the request type **Report a system problem**. I set **Raise this request on behalf of** to hhoward@example.com. The summary is "Nobody can open internal sites or network folders." The description is in the customer's words: "Internal sites and network folders are not loading for anyone in the office. This started a few minutes ago."

![Create form with Report a system problem, hhoward@example.com as the requester, the summary, and the description](../images/jsm-ticket-10-create.png)

**Part 4: Check the queues.** The request appeared in **Unassigned** as SUP-16, reported by hhoward@example.com, with the status Open.

![Unassigned queue showing SUP-16 with reporter hhoward@example.com and status Open](../images/jsm-ticket-10-queue.png)

**Part 5: Set priority and log the scope.** In the **Details** panel, I set the priority to **Highest**. Before I changed anything, I added an internal note under **Activity** with the scope and the checks: "Scope: affects all users who use DC01 for DNS. Confirmed DC01 DNS service is stopped. Confirmed name lookup fails on WIN11-01 while ping to 192.168.10.10 succeeds. Escalating to Tier 2."

![Details panel showing Priority Highest, with the internal note logging the scope and the checks](../images/jsm-ticket-10-details.png)

**Part 6: Take ownership.** I clicked **Assign to me** and changed the status to **Work in progress**. The ticket shows Aaron Bautista as the assignee.

![SUP-16 Work in progress, with the scope note in Activity](../images/jsm-ticket-10-in-progress.png)

**Part 7: Escalate and keep the ticket open.** Because the outage affects everyone, Tier 1 hands it to Tier 2 and keeps it open until service is restored. In this lab, the escalation is simulated, since no other team was involved. I added this internal note: "Escalated to Tier 2 (lab simulation). Tier 2 has the scope and the reproduction steps. Ticket stays open until service is restored."

![SUP-16 Activity with the escalation note and the scope note](../images/jsm-ticket-10-escalated.png)

**Part 8: Restore the service.** On DC01, I ran `Start-Service DNS` and then `Get-Service DNS`, which showed Running. I logged the fix as an internal note: "DNS service restarted on DC01."

![SUP-16 Activity with the note DNS service restarted on DC01](../images/jsm-ticket-10-restored.png)

**Part 9: Verify from a client.** On WIN11-01, I ran `ipconfig /flushdns`, then `nslookup dc01.lab.local`. It returned DC01.lab.local at 192.168.10.10, so name lookup works again.

![Administrator PowerShell on WIN11-01 after ipconfig /flushdns, with nslookup dc01.lab.local returning 192.168.10.10](../images/jsm-ticket-10-verified.png)

I logged the check as an internal note after the customer reply: "Verified at 10:46 PM: name lookup for dc01.lab.local returns 192.168.10.10 on WIN11-01." Because it was added after the reply, it appears above the reply in Activity.

![SUP-16 Activity with the verification note posted after the customer reply](../images/jsm-ticket-10-verified-note.png)

**Part 10: Reply to the customer.** I clicked **Reply to customer** and posted: "The internal network service has been restored. Internal sites and network folders should be working again. Please reach out if you still have problems."

![Customer reply on SUP-16 stating the internal network service has been restored](../images/jsm-ticket-10-reply.png)

**Part 11: Resolve and close.** I set the status to **Completed**, then **Closed**. The SLA panel shows the first response was met at 10:46 PM, within the 2-hour target for Highest priority, and the resolution was met at 10:47 PM.

![SUP-16 Completed, with the SLA panel showing first response met](../images/jsm-ticket-10-resolved.png)

![SUP-16 Closed, showing the internal notes, the customer reply, and the SLA panel](../images/jsm-ticket-10-closed.png)

## Troubleshooting

| Problem | What caused it | How I fixed it |
|---------|----------------|----------------|
| `nslookup` timed out, but `ping 192.168.10.10` worked | The DNS Server service on DC01 was stopped. A ping by IP address doesn't use DNS, so it still works | I confirmed the DNS service state on DC01 and restarted it |
| Name lookup still needed a fresh cache after the restart | The client kept the failed lookup in its DNS cache | I ran `ipconfig /flushdns` before the final `nslookup` |

## What I learned

- Confirm the scope before you fix anything. An outage that affects everyone needs the highest priority and an escalation note.
- Keep an outage ticket open until service is restored, even if you hand it to another team.
- A ping by IP and a name lookup test different things. When names fail and pings work, check DNS first.
- Restart the service, then verify from a client with a fresh cache.
- Tell the customer what was restored and what to do if the problem comes back.