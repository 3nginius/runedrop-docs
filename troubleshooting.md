---
title: Troubleshooting
nav_order: 17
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

## Videos and text

**A video will not play.**
Some private windows, and some video formats, do not play in a page. Download the video and open it in another app.

**A text file does not show.**
It holds something other than text. Download it and open it in another app.

## Account and My files

**My files says it cannot be opened in this browser.**
The key is only in the browser where you made the account, or in your recovery code. Open My files there, or turn on a recovery code there and enter it here.

**I forgot my password.**
Choose **Forgot your password?** on the log in screen. See [Recovery code and forgotten passwords](../recovery-code-and-passwords/).

**The page says my account was changed from another browser or tab.**
Your password, recovery code or vault changed elsewhere. Enter your password to open it again.

**My files says there is no room.**
Your plan's storage is full. Delete something, empty the Trash, or move to a larger plan.

**Too many attempts.**
Logging in and codes are limited to stop guessing. Wait for the time the page shows.

## Still stuck?

Use the [contact form](https://runedrop.app/report/) and choose **Something else**.
