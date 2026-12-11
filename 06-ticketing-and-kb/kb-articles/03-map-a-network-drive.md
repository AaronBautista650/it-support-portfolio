# How to map a network drive in Windows

## The problem

You need files from a shared folder on the office network, such as the Sales folder, and you'd like it to appear as a drive letter in File Explorer so you can open it like any other drive.

## Before you start

- Be connected to the office network, or the VPN if you work remotely.
- Know the folder path. For the Sales folder, it's `\\DC01\Sales`. If you don't know the path, ask your manager or the Service Desk.
- Make sure your account has access to the folder. If you get a permission message, see "Still not working?" below.

## Steps

**Step 1: Open This PC.** Open File Explorer and select **This PC** in the left pane. Before you map the folder, the Network locations section shows only the drives you already have.

![File Explorer showing This PC with only the share (\\VBoxSvr) (Z:) drive under Network locations](../images/jsm-kb-03-this-pc.png)

**Step 2: Open Map network drive.** On the toolbar, select **...** (on Windows 10, use the **Computer** tab), then select **Map network drive**. The Map Network Drive wizard opens.

![Map Network Drive dialog with the drive letter and folder fields empty](../images/jsm-kb-03-map-dialog.png)

**Step 3: Enter the drive letter and folder.** Choose a drive letter in **Drive**, such as **S:**. Type `\\DC01\Sales` in **Folder**. Keep **Reconnect at sign-in** ticked so the drive returns each time you sign in. Leave **Connect using different credentials** unticked unless you were told to use another account.

![Map Network Drive dialog with Drive S:, the folder \\DC01\Sales, and Reconnect at sign-in ticked](../images/jsm-kb-03-map-filled.png)

**Step 4: Enter your credentials if asked.** If Windows asks for a user name and password, enter your work account in the form `LAB\your-user-name`, then your password. The password appears as dots. Leave **Remember my credentials** unticked on a shared computer. Select **OK**.

![Windows Security dialog asking for network credentials, with user name LAB\hruser and the password hidden](../images/jsm-kb-03-credentials.png)

**Step 5: Finish and check the drive.** Select **Finish**. The drive appears under **Network locations** as **Sales (\\DC01) (S:)**. Open it to see the files in the folder.

![The Sales (\\DC01) (S:) window open with sales-test.txt, and the drive listed under Network locations in This PC](../images/jsm-kb-03-mapped.png)

## Still not working?

- **Windows says it cannot access the folder, and you don't have permission.** Your account isn't allowed to open the folder. Don't try to get around it. Ask your manager to approve access, then call the Service Desk to request it.

![Network Error: Windows cannot access \\DC01\Sales, and you do not have permission to access it](../images/jsm-kb-03-denied.png)

- **Windows can't find the path.** Check the spelling of the folder path, including the backslashes. `\\DC01\Sales` is correct. A missing or extra letter stops the drive from mapping.
- **The drive shows a red X or asks for a password again.** The saved sign-in for the drive has expired or changed. Select the drive, enter your credentials at the prompt in Step 4, and select **OK**.
- **The drive disappears after you sign out and back in.** Check that **Reconnect at sign-in** was ticked when you mapped it. If it's still missing, map it again.
- **You were just added to the group and still get the denial.** Group changes apply only at sign-in. Sign out, sign back in, and try again.

## Note for Service Desk staff

Never ask a user for another person's password. The lab test used the `LAB\hruser` account, a member of Sales-Users, for the credentials prompt.