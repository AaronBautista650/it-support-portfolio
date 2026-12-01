# Can not open shared folder

## Objective

I wanted to handle a shared folder access request the way a Tier 1 tech should: reproduce the denial, log the checks, get manager approval before changing any permissions, add the user to the group that already has access, and confirm access on the affected machine before I close the ticket. Permission requests are common on a help desk, and granting access without approval is a security risk.

## Environment

- Ticketing: Jira Service Management, Support space (key `SUP`), Standard trial
- Request key: SUP-8
- Request type: Request admin access (see Troubleshooting for the mismatch with a permissions request)
- Work type: [System] Service request
- Component: None selected (the create form has no Select a system field for this request)
- Priority: High (P2)
- Requested by: hhoward@example.com (raised on behalf of the HR user's manager)
- Lab: DC01 (Windows Server 2022, Active Directory) and WIN11-01 (Windows 11 Enterprise)
- Test users: `hruser` (Henry Ruser), HR OU, not a member of `Sales-Users` at the start
- Tools: File Explorer, PowerShell, Active Directory Users and Computers

## Steps

**Part 1: Reproduce the denial.** Before I tested, I set up the share on DC01. In the Shares folder, I shared the `Sales` folder as `\\DC01\Sales`, then gave `Sales-Users` Contribute permission. Administrator kept Read/Write and Administrators kept Owner. The share confirmation shows `\\DC01\Sales` as the path.

![Network access dialog choosing people to share with: Sales-Users has Contribute permission](../images/jsm-ticket-04-share.png)

![Your folder is shared, with the Sales folder listed at \\DC01\Sales](../images/jsm-ticket-04-share-2.png)

On WIN11-01, I opened `\\DC01\Sales` from File Explorer as the HR test user. Windows showed a Network Error saying it cannot access `\\DC01\Sales` and that I don't have permission. This matches the customer's report.

![Network Error on WIN11-01: Windows cannot access \\DC01\Sales, no permission](../images/jsm-ticket-04-denied.png)

**Part 2: Create the request.** In the Support space, I clicked **Create** and chose the SUP project, the work type **[System] Service request**, and the request type **Request admin access**. I set **Raise this request on behalf of** to hhoward@example.com, not my own name. The summary is "Can not open shared folder \DC01\Sales," and the description is in the customer's words: "I can't open the Sales shared folder. It says access denied."
![Create form with Request admin access, hhoward@example.com as the requester, the summary, and the customer's description](../images/jsm-ticket-04-create.png)

**Part 3: Check the queues.** The request appeared in **Unassigned** as SUP-8, reported by hhoward@example.com, with the status Waiting for support.

![Unassigned queue showing SUP-8 with reporter hhoward@example.com and status Waiting for support](../images/jsm-ticket-04-queue.png)

**Part 4: Set priority and log the checks.** In the **Details** panel, I set the priority to **High**. Then I added an internal note under **Activity** listing the checks I made before changing anything: "Confirmed the HR user is not in Sales-Users. Confirmed the share on DC01 approves Sales-Users access."

![Details panel showing Priority High, with the internal note logging the checks](../images/jsm-ticket-04-details.png)

**Part 5: Take ownership.** I clicked **Assign to me** and changed the status to **In Progress**. The ticket now shows Aaron Bautista as the assignee.

![SUP-8 In Progress, assigned to Aaron Bautista](../images/jsm-ticket-04-in-progress.png)

**Part 6: Get approval before granting access.** I replied to the customer to confirm the HR user needs access: "hello, I am confirming HR user, hruser, needs access to the shared folder "Sales"?" After the manager approved, I added an internal note under **Activity** logging the approval: "Manager approval confirmed to add user hruser." I didn't add the user to the group until the approval was logged.

![SUP-8 Activity with the customer approval question and the internal note logging manager approval](../images/jsm-ticket-04-approval.png)

**Part 7: Add the user to the group.** In Active Directory Users and Computers, I opened hruser's properties, went to the **Member Of** tab, and added `Sales-Users` through the Select Groups dialog. The list now shows Domain Users and Sales-Users.

![hruser properties, Member Of tab, with Sales-Users added](../images/jsm-ticket-04-group.png)

**Part 8: Verify access on WIN11-01.** I first tested with PowerShell using `Get-ChildItem \\DC01\Sales`. It still returned "Access is denied." The group change only takes effect at sign-in, so I signed out of WIN11-01 and signed back in as the HR test user. Then I opened `\\DC01\Sales` in File Explorer. The folder opened and showed the `sales-test` file, which confirms the fix.

![PowerShell Get-ChildItem \\DC01\Sales still returning Access is denied before sign-out](../images/jsm-ticket-04-denied-powershell.png)

![File Explorer showing the Sales folder on DC01 open for the HR test user, with the sales-test file](../images/jsm-ticket-04-allowed.png)

**Part 9: Reply to the customer and log the resolution.** I clicked **Reply to customer** and told the requester the access is in place. The public reply reads: "As of now, you should now have access to the shared folder "Sales"." Then I added an internal note: "Access for HR user hruser to the shared folder "Sales" has been granted. This issue is now resolved. Please let us know if you still cannot open the folder."

![Customer reply on SUP-8 stating access to the Sales folder](../images/jsm-ticket-04-reply.png)

**Part 10: Resolve and close.** I set the status to **Resolved**, then **Closed**. The SLA panel shows the first response was met at 8:58 PM, within the 8-hour target for High priority.

![SUP-8 Resolved with the customer reply and internal notes](../images/jsm-ticket-04-resolved.png)

![SUP-8 Closed, showing the internal notes, the customer reply, and the SLA panel](../images/jsm-ticket-04-closed.png)

## Troubleshooting

| Problem | What caused it | How I fixed it |
|---------|----------------|----------------|
| The HR user was still denied right after being added to `Sales-Users` | Windows reads group membership at sign-in, so the existing session didn't have the new group yet | I signed out and back in on WIN11-01, then confirmed access in File Explorer |
| Granting access before approval would have skipped a required check | Permission changes need manager approval, and the request came from the customer side | I asked the customer to confirm, logged the approval as an internal note, and only then changed the group |

## What I learned

- Reproduce the denial and log what you checked before you change permissions.
- Get approval and log it in the ticket before you add anyone to a group.
- Group changes take effect at the next sign-in. Sign out and back in before you decide the fix didn't work.
- Test with a second tool if you need to, but expect the same permission result. PowerShell and File Explorer both use the same access check.