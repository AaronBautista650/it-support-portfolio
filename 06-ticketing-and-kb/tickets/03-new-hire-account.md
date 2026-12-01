# New Hire Account

## Objective

I wanted to handle a new account request the way a Tier 1 tech should: confirm the account doesn't already exist, create it in the right OU, add it to the right group, make the user change the temporary password at first sign-in, and confirm the account works before I close the ticket. New hire requests are routine on a help desk, and a mistake here means someone can't work on their first day.

## Environment

- Ticketing: Jira Service Management, Support space (key `SUP`), Standard trial
- Request key: SUP-7
- Request type: Request a new account
- Work type: [System] Service request
- Component: Active Directory
- Priority: Medium (P3)
- Reporter: hhoward@example.com, a test customer, raising the request on behalf of the manager
- Description: "Please set up an account for our new Sales hire, Bart Reyes, starting Monday."
- Status path: Waiting for support, then In Progress, then Resolved, then Closed
- SLA result: first response met at 7:38 PM, within the 12-hour target. The resolution target was Dec 7, 5:00 PM
- Lab: DC01 (Windows Server 2022, Active Directory) and WIN11-01 (Windows 11 Enterprise)
- New user: Bart Reyes, username `breyes`, domain `lab.local`
- Group: `Sales-Users`, OU: `Sales`
- Tools: Active Directory Users and Computers, Windows sign-in, PowerShell

## Steps

**Part 1: Confirm the account doesn't exist.** On DC01, I opened Active Directory Users and Computers and used **Find** to search `lab.local` for "Bart Reyes." The search returned 0 items, so no account with that name exists and I could create it. I had deleted the account from the earlier run (SUP-6) before this search. I also checked that the `Sales-Users` group exists before I planned to use it.

![Find Users, Contacts, and Groups search for Bart Reyes in lab.local returning 0 items](../images/jsm-ticket-03-before.png)

**Part 2: Create the request.** In the Support space, I clicked **Create** and chose the SUP project, the work type **[System] Service request**, and the request type **Request a new account**. I set **Raise this request on behalf of** to hhoward@example.com, the manager and a test customer. I typed the full email address, because the dropdown's search doesn't list customers by name. The summary is "New hire account: Bart Reyes," and the description is in the requester's words. I picked **Active Directory** under **Select a system**.

![Create form with hhoward@example.com as the requester, the summary, Active Directory selected, and the description](../images/jsm-ticket-03-create.png)

**Part 3: Check the queues.** The request appeared in **All open** as SUP-7. It was unassigned, with the status Waiting for support and the resolution due Dec 7, 5:00 PM.

![All open queue showing SUP-7 with request type Request a new account, reporter hhoward@example.com, and status Waiting for support](../images/jsm-ticket-03-queue.png)

**Part 4: Set priority and log the checks.** In the **Details** panel, the priority was Medium. Then I added an internal note under **Activity** listing the checks I made before creating the account: "Verified the request came from the manager. Confirmed no existing account for breyes in AD. Confirmed the Sales OU and Sales-Users group exist."

![SUP-7 Details panel showing Priority Medium, with the internal note logging the checks](../images/jsm-ticket-03-details.png)

**Part 5: Take ownership.** I clicked **Assign to me** and changed the status to **In Progress**. The ticket now shows Aaron Bautista as the assignee.

![SUP-7 In Progress, assigned to Aaron Bautista](../images/jsm-ticket-03-in-progress.png)

**Part 6: Create the user.** In ADUC, I right-clicked the **Sales** OU and chose **New > User**. I entered Bart as the first name and Reyes as the last name, with `breyes` as the logon name. On the password page, I set a lab-only temporary password and ticked **User must change password at next logon**. I didn't record the password anywhere. The summary page showed the full name Bart Reyes, the logon name breyes@lab.local, and the change-at-next-logon setting before I clicked **Finish**.

![New Object - User password page with User must change password at next logon ticked](../images/jsm-ticket-03-new-user.png)

![New Object - User summary showing Full name Bart Reyes, logon name breyes@lab.local, and the change-at-next-logon setting](../images/jsm-ticket-03-new-user_2.png)

**Part 7: Add the user to the group.** I opened Bart Reyes's properties, went to the **Member Of** tab, and added `Sales-Users` through the Select Groups dialog. The group list now shows Sales-Users alongside Domain Users.

![Bart Reyes properties, Member Of tab, with Sales-Users added](../images/jsm-ticket-03-group.png)

**Part 8: Confirm sign-in on WIN11-01.** On WIN11-01, I signed in as `breyes` with the temporary password. Windows stopped with "The user's password must be changed before signing in," which confirms the forced change works. I clicked **OK**, then entered a new password twice on the change screen. Afterward, PowerShell showed `lab\breyes`, so the account works. I didn't record either password.

![Windows message saying the user's password must be changed before signing in](../images/jsm-ticket-03-must-change.png)

![Windows change-password screen for breyes with New password and Confirm password fields](../images/jsm-ticket-03-new-password.png)

![PowerShell whoami output showing lab\breyes](../images/jsm-ticket-03-whoami.png)

**Part 9: Reply to the customer.** I clicked **Reply to customer** and told the requester the account is ready. The reply gives the username and says the temporary password was given by phone after identity verification, so the password itself isn't in the ticket. The reply reads: "The account is ready. Username=breyes. Your temporary password was given by phone after identity identification. Password will be set at first sign-in."

![Customer reply on SUP-7 stating the username and that the temporary password was given by phone](../images/jsm-ticket-03-reply.png)

**Part 10: Resolve and close.** I set the status to **Resolved**, then **Closed**. The SLA panel shows the first response was met at 7:38 PM, within the 12-hour target for Medium priority.

![SUP-7 Resolved, with the SLA panel showing first response met](../images/jsm-ticket-03-resolved.png)

![SUP-7 Closed, showing the internal notes, the customer reply, and the SLA panel](../images/jsm-ticket-03-closed.png)

## Troubleshooting

| Problem | What caused it | How I fixed it |
|---------|----------------|----------------|
| The planned name, Dana Reyes, clashed with an existing user whose email starts with the same initial, `dreyes@example.com` | The new hire's name and username would have matched an existing account | I changed the new hire's name to Bart Reyes, kept the username `breyes`, and searched AD for Bart Reyes before creating the account. The search returned no items |
| The **Raise this request on behalf of** dropdown didn't list customers by name | The dropdown's search shows space members, and the customer list didn't appear in it | I typed the full email address, hhoward@example.com, and the requester field accepted it |

## What I learned

- Confirm the account doesn't exist before you create it. Check the name and the username, because they can clash with an existing user.
- A new account needs three things right: the OU, the group, and the change-at-next-logon setting. Check all three before you close.
- Sign in as the new user to prove the account works. The forced password change is expected on the first sign-in.
- Record the username and how the password was given in the reply, but never the password itself.