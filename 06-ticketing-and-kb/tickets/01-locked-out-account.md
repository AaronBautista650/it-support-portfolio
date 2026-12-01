# Locked Out of Account

## Objective

I wanted to handle a locked-account ticket from start to finish in the help desk queue: reproduce the lockout in the lab, log the request, check what I'd already tried, unlock the account in Active Directory, confirm the user can sign in, and close the request. Lockouts are one of the most common Tier 1 tickets, so I practiced the full routine, including the notes a hiring manager would expect to see.

## Environment

- Ticketing: Jira Service Management, Support space (key `SUP`), Standard trial
- Request type: Get IT help
- Priority: High (P2)
- Lab: DC01 (Windows Server 2022, Active Directory) and WIN11-01 (Windows 11 Enterprise)
- Test user: `jsmith`, reporter `jsmith@example.com`
- Tools: Active Directory Users and Computers, Windows sign-in, PowerShell (`whoami`)

## Steps

**Part 1: Reproduce the lockout.** On WIN11-01, I signed in as the test user and entered the wrong password until the account locked. The sign-in screen then showed that the account was locked out. This tells me the cause before I check AD, which is why I read the message first.

![Sign-in screen saying the referenced account is currently locked out](../images/jsm-ticket-01-locked.png)

**Part 2: Create the request.** In the Support space, I clicked **Create**, chose the SUP project and the **Get IT help** request type, and set the summary to "Locked out of account." I set the reporter to the test customer and wrote the description in the customer's words: "entered wrong password too many times, locked out." The request was created as SUP-2.

**Part 3: Confirm it's in the queues.** I opened **All open** and checked that the request was listed. It also appeared in **Unassigned** until I took ownership.

![All open queue showing SUP-1 and SUP-2 for Locked out of account](../images/jsm-ticket-01-queue.png)

**Part 4: Set priority and log the steps tried.** I set the priority to **High** in **Details**. Then I added an internal note under **Activity** listing the checks I made before the fix. The plan asks for this because the activity log only shows the outcome, so the note is what shows the troubleshooting.

The internal note I posted reads:

> Confirmed the account was locked in AD. Checked the lockout threshold. No other users affected.

**Part 5: Unlock the account and confirm sign-in.** I assigned the request to myself and moved it to **In Progress**. On DC01, I unlocked the account in Active Directory Users and Computers. Then I signed in on WIN11-01 as the test user. PowerShell's `whoami` returned `lab\jsmith`, which confirms the sign-in worked.

![PowerShell showing whoami returning lab\jsmith after the unlock](../images/jsm-ticket-01-unlocked.png)

**Part 6: Reply and close.** I added an internal note with the resolution, "Account was locked after repeated failed sign-ins. Unlocked in AD and confirmed sign-in on WIN11-01." I then sent the customer a reply: "Your account is unlocked. Please sign in to confirm. If it locks again, reply to this request." I set the status to **Closed**. The SLA panel shows the first response, resolution, and close times all met their targets.

![SUP-2 issue view showing the Resolved status, the internal notes, and the High priority](../images/jsm-ticket-01-closed.png)

## What I learned

- I confirm the fix on the user's machine, not just in AD. The `whoami` check shows the sign-in worked.