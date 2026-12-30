---
title: Troubleshooting
nav_order: 18
permalink: /troubleshooting/
description: "Fix common RuneDrop problems: a link that is not right or shows nothing, a stopped download, a video that will not play, a transfer on hold, a locked account."
---
{% assign f = site.data.facts %}
# Troubleshooting

## Links

**The page says the link is not right.**
Part of the link is missing. A link has to include everything after the `#`, and mail programs sometimes cut long links or add a full stop at the end. Ask the sender for it again, or copy it by hand.

**The page says there is nothing at that link.**
The transfer has ended: its time ran out, it reached its download limit, its sender deleted it, or it was removed after a report. Nobody can bring it back.

**The page says the password is not right, or the link is locked.**
Check the password with the sender. After too many wrong passwords the link is locked for a while; try again later.

**The page says a transfer is on hold, or the sender's plan has no downloads left.**
Both are about a transfer kept on the sender's plan. With no downloads left for now, try again when the page says. On hold means the plan has ended: only the sender can bring it back, by renewing before the files are deleted.

## Downloads

**A download stopped halfway.**
It goes on by itself when the connection is back. If it gives up, press the button again. With a download limit, each press counts as one download.

**The download is slow.**
After {{ f.fastPerDay }} in a day on one internet connection, downloads run at {{ f.slowSpeed }} per second until midnight UTC. Signed in on a plan, nothing you download is slowed. See [Download speed](../download-speed/).

**The page says I downloaded this before.**
Your browser remembers fingerprints of files it downloaded, to save you fetching a file twice. Turn it off, or forget the list, on the download page.

**There is not enough space.**
Large downloads need free space on the device. Free some, or download the files one by one instead of as a .zip.

**I cannot find the downloaded file.**
If your browser let you choose a folder, the file is there and not in the browser's downloads list. Otherwise open it from your browser's downloads, or choose **Download again**.

## Videos, text and PDFs

**A video will not play.**
Some private windows, and some video formats, do not play in a page. Download the video and open it in another app.

**A text file does not show.**
It holds something other than text. Download it and open it in another app.

**A PDF does not show, or something is missing in it.**
A PDF with a password, a damaged one or a very large or complex one does not open in the page, and some leave parts for other apps to draw. Download it and open it in another app.

## Account and Drive

**Drive says it cannot be opened in this browser.**
The key is only in the browser where you made the account, or in your recovery code. Open Drive there, or turn on a recovery code there and enter it here.

**I forgot my password.**
Choose **Forgot your password?** on the log in screen. See [Recovery code and forgotten passwords](../recovery-code-and-passwords/).

**The code for signing in does not arrive.**
Look in your spam folder, then choose **Send a new code**. Only the newest code works, and it has to be entered in the tab that asked for it. Only a few codes are mailed in an hour: if the page asks you to wait, try again later.

**I am asked for a code every time I log in.**
Your account has **Code by email at sign-in** turned on. Tick **Don't ask for a code in this browser again** when you enter the code. A private window, or a browser that clears its cookies, is asked every time.

**I am asked for a code from an app when I sign in.**
Your account has **Authenticator app at sign-in** turned on. Open the authenticator app on your phone and enter the 6-digit code it shows for RuneDrop. Tick **Don't ask for a code in this browser again** if the browser is yours.

**The code from my authenticator app is refused.**
A code lasts 30 seconds, so enter the one the app shows now. Check that your phone sets its clock automatically: a clock that is off makes wrong codes. After five wrong codes in a row the app's codes are not accepted for a while, and a backup code still works.

**I do not have my phone.**
Enter one of your backup codes in place of the code. Each works once. See [An authenticator app at sign-in](../account/#an-authenticator-app-at-sign-in).

**I have lost my phone and my backup codes.**
Write to us through the [contact form](https://runedrop.app/report/) and choose **Something else**. We can turn the authenticator off for you once we are sure the account is yours, which takes a few days. Browsers where you are still signed in keep working in the meantime.

**Drive asks for my password before it deletes files.**
Your account has **Ask for my password before files are deleted for good** turned on. An account that signs in with Google is asked to sign in again instead. You can turn it off on the [account page](../account/).

**The page says my account was changed from another browser or tab.**
Your password, recovery code or vault changed elsewhere. Enter your password to open it again.

**Drive says there is no room.**
Your plan's storage is full. Delete something, empty the Trash, or move to a larger plan.

**A link has no Save to Drive button.**
The sender turned saving off, or the link is of a kind that cannot be saved from: see [Which files can be saved](../save-to-drive/#which-files-can-be-saved). You can still download the files.

**Too many attempts.**
Logging in and codes are limited to stop guessing. Wait for the time the page shows.

## Still stuck?

Use the [contact form](https://runedrop.app/report/) and choose **Something else**.
