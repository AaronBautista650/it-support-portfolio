# Can't reach internal names

## Objective

I wanted to handle a "can't reach internal names" report the way a Tier 1 tech should: reproduce the failure, separate a name lookup problem from a network problem, log the checks before I change anything, fix the DNS setting, and prove the fix with a name lookup before I tell the customer. A ping to an IP address can succeed while names still fail, so the lookup test is the one that matters. After the ticket, I also put the lab machine back on its normal DHCP settings.

## Environment

- Ticketing: Jira Service Management, Support space (key `SUP`), Standard trial
- Request key: SUP-12
- Request type: Report a system problem
- Work type: [System] Incident
- Component: None selected (the create form has no Select a system field for this request)
- Priority: High (P2)
- Requested by: hhoward@example.com
- Lab: DC01 (Windows Server 2022, DNS at 192.168.10.10) and WIN11-01 (Windows 11 Enterprise, DHCP lease 192.168.10.100). Both are on the VirtualBox Internal Network `labnet`, which has no router, so the default gateway is blank
- Test users: None. I tested on the signed-in WIN11-01 account
- Tools: Network Connections, IPv4 properties, PowerShell, `ping`, `nslookup`, `ipconfig`

## Steps

**Part 1: Reproduce the failure.** On WIN11-01, I set the preferred DNS server to `192.168.10.99`, which is not a DNS server on this lab network. In an elevated PowerShell, `ping 192.168.10.10` got four replies, so the network path to DC01 works. Then `nslookup dc01.lab.local` timed out. The output shows "DNS request timed out" against the server at 192.168.10.99. This matches the customer's report: internal names don't resolve.

![Elevated PowerShell showing ping 192.168.10.10 with four replies, then nslookup dc01.lab.local timing out against 192.168.10.99](../images/jsm-ticket-07-failed.png)

**Part 2: Create the request.** In the Support space, I clicked **Create** and chose the SUP project, the work type **[System] Incident**, and the request type **Report a system problem**. I set **Raise this request on behalf of** to hhoward@example.com. The summary is "Can't reach internal names," and the description is in the customer's words: "My PC can't open internal sites or network folders by name."

![Create form with Report a system problem, hhoward@example.com as the requester, the summary, and the description](../images/jsm-ticket-07-create.png)

**Part 3: Check the queues.** The request appeared in **Unassigned** as SUP-12, reported by hhoward@example.com, with the status Open.

![Unassigned queue showing SUP-12 with reporter hhoward@example.com and status Open](../images/jsm-ticket-07-queue.png)

**Part 4: Set priority and log the checks.** In the **Details** panel, I set the priority to **High**. Before I changed anything, I added an internal note under **Activity** listing the checks: "Confirmed DC01 answers ping at 192.168.10.10. Confirmed name lookup for dc01.lab.local fails with DNS set to 192.168.10.99."

![Details panel showing Priority High, with the internal note logging the ping and lookup checks](../images/jsm-ticket-07-details.png)

**Part 5: Take ownership.** I clicked **Assign to me** and changed the status to **Work in progress**. The ticket shows Aaron Bautista as the assignee.

![SUP-12 Work in progress, assigned to Aaron Bautista](../images/jsm-ticket-07-in-progress.png)

**Part 6: Fix the DNS setting.** In **Network Connections**, I opened the IPv4 properties for Ethernet. The IP address stays on **Obtain an IP address automatically**. I set the preferred DNS server to `192.168.10.10`, which is DC01, then clicked **OK**. I logged the change as an internal note: "Corrected the DNS address." Next, I ran `ipconfig /flushdns`, which reported "Successfully flushed the DNS Resolver Cache," and then `ipconfig /all`, which lists DNS Servers as 192.168.10.10.

![IPv4 properties with preferred DNS set to 192.168.10.10 before clicking OK](../images/jsm-ticket-07-dns-change.png)

![PowerShell after ipconfig /flushdns, with ipconfig /all showing DNS Servers 192.168.10.10](../images/jsm-ticket-07-fixed.png)

**Part 7: Verify with a name lookup.** I ran `nslookup dc01.lab.local` again. It returned the server DC01.lab.local at 192.168.10.10, and the name dc01.lab.local resolves to 192.168.10.10. Name resolution works again.

![Elevated PowerShell showing nslookup dc01.lab.local returning 192.168.10.10](../images/jsm-ticket-07-verified.png)

**Part 8: Reply to the customer.** I replied to the customer: "Your network settings have been corrected. Please restart your browser and try again." After the fix note, a second customer reply was posted: "Your PC should be restored to open internal sites or network folders by name. Please reach out if you experience any issues." The Activity panel shows both replies, the fix note, and the check note.

![SUP-12 Work in progress with the fix note, the customer reply, and the check note in Activity](../images/jsm-ticket-07-reply.png)

**Part 9: Resolve and close.** I set the status to **Completed**, then **Closed**. The SLA panel shows the first response was met at 10:59 PM, within the 4-hour target for High priority.

![SUP-12 Completed, with the Done button and the SLA panel](../images/jsm-ticket-07-resolved.png)

![SUP-12 Closed, showing the internal notes, the customer replies, and the SLA panel](../images/jsm-ticket-07-closed.png)

**Part 10: Return WIN11-01 to DHCP (lab cleanup).** The manual DNS setting from Part 6 would have left the lab machine out of step with DHCP, so I reset it after closing the ticket. In **Network Connections**, I opened the IPv4 properties for Ethernet, selected **Obtain DNS server address automatically**, and clicked **OK**. I then ran `ipconfig /renew` and `ipconfig /all`. The output shows the DHCP server at 192.168.10.10, DNS Servers at 192.168.10.10, and a blank default gateway, which is expected on `labnet`.

![ipconfig /all on WIN11-01 after the reset, showing the DHCP server 192.168.10.10, DNS Servers 192.168.10.10, and a blank default gateway](../images/jsm-ticket-07-lab-reset.png)

## Troubleshooting

| Problem | What caused it | How I fixed it |
|---------|----------------|----------------|
| `ping` to 192.168.10.10 worked, but `nslookup dc01.lab.local` failed | A ping by IP address doesn't use DNS. The name lookup went to the DNS server set to 192.168.10.99, which doesn't answer on this network | I tested the name lookup separately, then set the preferred DNS server back to 192.168.10.10 |
| `ipconfig /all` still showed 192.168.10.99 right after I changed the DNS setting | The first `ipconfig /all` ran before the change took effect | I ran `ipconfig /flushdns` and `ipconfig /all` again, which showed 192.168.10.10. The `nslookup` test in Part 7 is the proof |
| WIN11-01 kept the manual DNS setting after the ticket | The fix in Part 6 set DNS by hand, not from DHCP | In Part 10, I set DNS back to automatic and ran `ipconfig /renew`. The DHCP server now supplies DNS |

## What I learned

- Ping by IP and name lookup test different things. If a ping works and a name fails, check DNS before you check the network.
- Use `nslookup` to test the name lookup directly. Compare the server it reports with the DNS server you expect.
- A blank default gateway is normal on an isolated lab network with no router. Don't treat it as the cause of a DNS failure.
- Run `ipconfig /flushdns` after a DNS change, then check the result again with `ipconfig /all` and `nslookup`.