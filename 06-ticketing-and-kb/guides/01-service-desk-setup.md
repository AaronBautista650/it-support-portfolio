# Service Desk Setup

## Objective

I wanted to set up a working help desk queue in Jira Service Management (JSM), the way a Tier 1 team tracks requests: a place where requests arrive, sorted by type and priority, with response targets and a test request I could follow from start to finish. Help desk work depends on a queue that's organized and visible, so I built one before writing any tickets or articles.

## Environment

- Tool: Jira Service Management, Standard plan trial (14 days, ends December 13, 2026)
- Browser: Chrome
- Space: `Support`, project key `SUP`
- Workspace: `your-workspace.atlassian.net` (placeholder, not my real workspace name)
- Test customers: fake names with `example.com` addresses, which are reserved for examples. The admin Users page lists them as Invited, which means they haven't accepted the invitation. That doesn't block test requests.

## Steps

**Part 1: Sign up and choose a work type.** I signed up for Atlassian with a lab-only email and a password I kept in a password manager. I never typed the password into a screenshot or the guide. On the "What kind of work do you do?" screen I chose **IT support**, since that matches a help desk. On the "How do you track work?" screen I chose **Track work as it flows**, because a help desk takes requests continuously and doesn't work in fixed sprints.

![Atlassian signup with IT support selected as the type of work](../images/jsm-signup.png)

![Set up how your team works, with Track work as it flows selected](../images/jsm-track-work.png)

**Part 2: Create the service project.** I chose **IT support** on the service selection screen and clicked **Get started**. The project opened in the Support space, and the trial badge at the top right showed 14 days left.

![Service selection screen with IT support selected](../images/jsm-create-project.png)

**Part 3: Set the workflow statuses.** The default statuses didn't match a help desk, so I set five: **To Do**, **In Progress**, **Waiting for Customer**, **Resolved**, and **Closed**. Closed matches the close step in the plan's process flow. The screenshot below shows all five on the board.

![Statuses set to To Do, In Progress, Waiting for Customer, Resolved, and Closed](../images/jsm-statuses.png)

**Part 4: Set up request types.** I kept the seven request types that came with the space: Get IT help, Report a system problem, Report broken hardware, Request a new account, Request admin access, Request new hardware, and Request new software. They cover the Account, Hardware, and Software categories in the plan. The template library has no Network or Printer type that I added yet, so those categories use queues only for now.

![Request types added to the Support space](../images/jsm-request-types.png)

**Part 5: Create queues.** The new space already had four queues: **All open**, **Assigned to me**, **Open tasks**, and **Unassigned**. I didn't need to create Unassigned or All open. I added five category queues: **Account**, **Hardware**, **Software**, **Network**, and **Printer**. The space's queue settings page lists all nine.

![Queue settings page listing the four default queues and five category queues](../images/jsm-queues.png)

![Queues in the sidebar, showing the default queues in the Support space](../images/jsm-queue-sidebar.png)

**Part 6: Keep the default priorities.** JSM uses Highest, High, Medium, and Low, and the priority names are set for the whole Jira site, not for one space. I kept those names instead of renaming them, and documented the mapping to the plan's levels in the README: Highest = P1 (outage), High = P2 (high), Medium = P3 (normal), and Low = P4 (low). A new request gets Medium unless someone changes it.

**Part 7: Set response targets.** The space came with default SLAs for two request types. I kept them instead of changing them to the plan's targets, because the defaults are already built in. Times are in business hours on the Sample 9-5 Calendar, and the clock starts when the issue is created. It stops when a customer comment is added, the status changes to Waiting for Customer, or a resolution is set.

| Priority | Incidents | Service requests |
|---|---|---|
| Highest | 2h | 4h |
| High | 4h | 8h |
| Medium | 6h | 12h |
| Low | 8h | 16h |
| All remaining | 12h | 20h |

![SLA page showing the default time-to-first-response goals for incidents and service requests](../images/jsm-sla.png)

**Part 8: Add test customers.** I added six fake customers, such as jsmith and Philip Smith, to the Support space with a Service Desk role. The space's People and access page doesn't show email addresses, so I checked them in the admin Users page, which shows their `example.com` addresses and marks them as Invited. I blurred my own address in the screenshots.

![Support space People and access page listing the six test customers with a Service Desk role](../images/jsm-people_and_access.png)

![Atlassian admin Users page listing the six test customers with example.com addresses, marked Invited](../images/jsm-test-customer.png)

**Part 9: Open a test request.** I created a request as a customer, "Locked out of account," with the Get IT help type. It showed up in All open and Unassigned.

The issue view confirmed the request type, priority (Medium), and status (Waiting for support). The SLA panel showed first response due Dec 1 at 1:00 PM and resolution due Dec 7 at 5:00 PM. Those dates skip the weekend, because the clock uses business hours and November 29 is a Sunday.

![All open queue showing the test request SUP-1 with type Get IT help and status Waiting for support](../images/jsm-all-open.png)

![Issue SUP-1 showing request type Get IT help, priority Medium, status, and the SLA panel](../images/jsm-test-request.png)

## Troubleshooting

| Problem | What caused it | How I fixed it |
|---|---|---|
| The signup link opened **Jira Software**, not Jira Service Management | The signup URL used `products=jira-software`, and the first board I created was a Software project with sample tasks | I checked the product in the sidebar and created a project from the IT support service in JSM |
| "We couldn't save your queue" with "Try again in a moment" | A temporary server error during save | I cancelled and checked the queue list. The queue had already saved on the retry, so I didn't create it twice |
| SLA due dates looked much further away than 12 and 48 hours | The clock counts business hours, and it skips the weekend | I explained the dates by counting business hours from Monday, November 30 |
| The list view showed a red flag on Time to resolution, and the issue view didn't | The cause isn't confirmed. The flag showed in the list view but not in the issue view | I noted it and checked the issue view, which showed the SLA dates correctly |

![Queue error banner reading We couldn't save your queue](../images/jsm-queue-error.png)

## What I learned

- Check which product a signup link opens before building anything. A Software project and a Service Management project look similar until you open the sidebar.
- The default queues and SLAs already come with a new space, so check them before creating duplicates.
- A business-hours SLA can make a due date look far away. Count the business hours yourself before you report a problem with the clock.