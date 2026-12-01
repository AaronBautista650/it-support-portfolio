# Password Reset

## Objective

I wanted to handle a password reset request the way a Tier 1 tech should: verify the user's identity first, reset the password in Active Directory, make the user change it at the next sign-in, and never send the password through the ticket. Password resets are one of the most common help desk requests, so I practiced the full routine, including the security step that's easy to skip.

## Environment

- Ticketing: Jira Service Management, Support space (key `SUP`), Standard trial
- Request type: Get IT help
- Priority: Medium (P3)
- Lab: DC01 (Windows Server 2022, Active Directory) and WIN11-01 (Windows 11 Enterprise)
- Test user: `ksmith` (Kenny Smith), who is also the reporter
- Tools: Active Directory Users and Computers, Windows sign-in

## Steps

**Part 1: Reproduce the sign-in failure.** On WIN11-01, I tried to sign in as the test user with a password that no longer worked. The sign-in screen showed an incorrect password message. This matches the customer's report that they can't sign in, and it tells me the account isn't locked.

![Sign-in screen showing an incorrect password message for the test user](../images/jsm-ticket-02-signin-failed.png)

**Part 2: Create the request.** In the Support space, I clicked **Create**, chose the SUP project and the **Get IT help** request type, and set the summary to "Forgot my password." I set the reporter to the test customer and wrote the description in the customer's words: "I forgot my password and can't sign in."

**Part 3: Confirm it's in the queues.** I opened **All open** and checked that the request was listed. It also appeared in **Unassigned** until I took ownership.

![All open queue showing the password reset request](../images/jsm-ticket-02-queue.png)

**Part 4: Set priority and log the checks.** I set the priority to **Medium** in **Details**. Before I changed anything in AD, I added an internal note under **Activity** listing the checks I made:

> Verified customer's identity with call back number on file. Confirmed on AD the account was not locked.

The note shows that identity came first and that I checked the lockout status before the reset.

**Part 5: Reset the password in AD.** I assigned the request to myself and moved it to **In Progress**. On DC01, I opened Active Directory Users and Computers, right-clicked the test user, chose **Reset Password**, and ticked **User must change password at next logon**. I used a lab-only temporary password and didn't record it anywhere.

![Issue SUP-3 In Progress, with the internal note "logging onto AD to reset password"](../images/jsm-ticket-02-in-progress.png)

![Reset Password dialog in Active Directory Users and Computers with the change-at-next-logon option ticked](../images/jsm-ticket-02-reset.png)

**Part 6: Confirm the user is prompted to change it.** On WIN11-01, I signed in with the temporary password. Windows stopped with the message "The user's password must be changed before signing in." I clicked **OK**, entered a new password twice on the change screen, and signed in. That confirms the forced change works.

![Windows message saying the user's password must be changed before signing in](../images/jsm-ticket-02-must-change.png)

![Windows change-password screen with New password and Confirm password fields](../images/jsm-ticket-02-new-password.png)

![Windows confirmation that the password has been changed](../images/jsm-ticket-02-changed.png)

**Part 7: Give the temporary password and close.** I gave the temporary password to the customer by phone after verifying their identity. In the lab this was a simulated call, since there are no real customers. I didn't type the password into the ticket. I logged the method in the customer reply instead:

> Password provided by phone after identity verification.

Then I set the status to **Resolved**, then **Closed**.

![Issue SUP-3 with the Resolved status and the customer reply](../images/jsm-ticket-02-resolved.png)

![Issue view for the password reset request showing the Closed status, the notes, and the Medium priority](../images/jsm-ticket-02-closed.png)

## Troubleshooting

| Problem | What caused it | How I fixed it |
|---|---|---|
| The new password was rejected | The temporary password didn't meet the domain policy | Check the minimum length and complexity in the domain password policy, then reset again |

## What I learned

- Verify the user's identity before any reset. The note should show how I did it.
- A reset and a forced change go together. Without the forced change, the temporary password stays in use.
- Never put a password in a ticket, a reply, or a screenshot. Give it by phone after identity verification, and record that it was given.