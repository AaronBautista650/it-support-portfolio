# How to clear your browser cache in Microsoft Edge

## The problem

A website shows old content, even after it has been updated. Edge keeps stored copies of pages so they load faster. Sometimes the stored copy is older than the site, and Edge keeps showing it. Clearing the stored copy makes Edge download the current page the next time you visit.

In our test, the page kept showing Version 1 after the server had changed to Version 2. The screenshot below shows that old copy.

![Edge showing Version 1 at dc01 after the server had changed to Version 2](../images/jsm-kb-05-stale.png)

## Before you start

- Save any work in other tabs. Clearing cookies signs you out of websites, so have your sign-in details ready.
- Clearing the cache doesn't delete your files or your Microsoft account. Leave **Passwords** and **Autofill form data** unticked so they stay saved.
- Use Microsoft Edge on your work computer. If you use another browser, the steps are different.

## Steps

**Step 1: Open Delete browsing data.** Press **Ctrl+Shift+Delete**. The **Delete browsing data** window opens. You can also select **...** at the top right of Edge, then select **Delete browsing data**.

![Delete browsing data window at the address edge://settings/clearBrowserData, with no items ticked](../images/jsm-kb-05-dialog.png)

![Edge menu open with Delete browsing data (Ctrl+Shift+Delete) listed](../images/jsm-kb-05-menu.png)

**Step 2: Choose the time range and items.** Open the **Time range** list and select **All time**. Tick **Cookies and other site data** and **Cached images and files**. Leave **Browsing history** unticked unless you want it cleared too. Scroll down the list to check the other items, and leave **Passwords** and **Autofill form data** unticked.

![Delete browsing data window with Time range set to All time, Cookies and other site data and Cached images and files ticked](../images/jsm-kb-05-options.png)

**Step 3: Clear the data.** Select **Clear now**. Edge doesn't show a confirmation message, so wait a few seconds before you move on to the next step.

**Step 4: Reload the site.** Go to the site that wouldn't update. Press **Ctrl+F5** to reload it without the stored copy. Check that it shows the current content.

![The site after clearing the cache and reloading with Ctrl+F5, showing Version 2](../images/jsm-kb-05-after.png)

## Still not working?

- **The site still shows old content after Ctrl+F5.** Repeat Steps 1 to 4. If it still shows old content, the problem may be with the site, not your computer. Call the Service Desk and give them the website address and the message you see.
- **You're signed out of a site.** This is expected when cookies are cleared. Sign in again with your work account.

## Note for Service Desk staff

Clearing cookies signs the user out of websites, so warn them first. Never ask a user to read out a password to sign in again. Clearing the cache for a user needs their agreement, because it removes their saved site data.

## Lab test setup (for staff reference)

The test site was an IIS page on DC01. A cache rule tells browsers to keep the page for one day. This makes Edge keep its stored copy, so the old page shows until the cache is cleared.

The steps were:

1. Set the page to Version 1 and add the cache rule on DC01.

   ![DC01 PowerShell showing Version 1 after the reset and the cache rule added](../images/jsm-kb-05-dc01-reset.png)

2. Confirm WIN11-01 receives the cache rule. The header shows `max-age=86400`.

   ![WIN11-01 PowerShell showing Cache-Control max-age=86400 for dc01](../images/jsm-kb-05-cache-header.png)

3. In Edge, go to `http://dc01` and confirm the page shows Version 1. Edge now keeps this copy.

   ![Edge showing Version 1 at dc01 before the change](../images/jsm-kb-05-before.png)

4. Change the page on DC01 to Version 2.

   ![DC01 PowerShell showing Version 2 after the change](../images/jsm-kb-05-dc01-v2.png)

5. In Edge, go to `http://dc01` again. It still shows Version 1 from the stored copy. This is the stale copy shown at the top of this article.

Then the cache was cleared (Steps 1 to 3 of the guide), and Ctrl+F5 showed Version 2 (Step 4 of the guide).