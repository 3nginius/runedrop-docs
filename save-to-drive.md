---
title: Save files from a link to your Drive
nav_order: 14
permalink: /save-to-drive/
description: "Keep a file somebody shared with you in your own RuneDrop Drive, without downloading and uploading it again. Which links allow it, and what happens when the sender deletes theirs."
---
{% assign f = site.data.facts %}
# Save files from a link to your Drive

When somebody sends you a RuneDrop link, you can put its files straight into your own [Drive](../my-files/). Nothing is downloaded and uploaded again, however large the files are.

## Save files

1. Open the link, and enter its password if it has one.
2. Press **Save to Drive**, beside the download buttons.
3. If the link has several files, choose which to save. A folder in the link becomes a new folder in your Drive.

You need an account with a [plan](../plans-and-pricing/) or [credit](../pay-as-you-go/). If your Drive is locked, the page asks for your password or [recovery code](../recovery-code-and-passwords/).

## A saved file is yours to keep

- It stays when the link ends, and when the sender stops the link, deletes the file or closes their account.
- You can rename it, move it and share it with a link of your own, like a file you uploaded.
- It counts toward your storage with its full size, and does not add to the downloads your plan includes.
- The sender is not told who saved it. Their link's count of downloads goes up by one.
- If a file is blocked or removed after a [report](../report-a-link/), that holds for everyone who saved it. For a file you cannot do without, download a copy as well.

## Which files can be saved

| Link | Can be saved |
|:--|:--|
| Files shared from a Drive | Yes, unless the sender turned it off |
| Files sent from the home page, kept on a plan or credit or deleted {{ f.idleDays }} days after their last download | Yes, unless the sender turned it off |
| Files sent from the home page with a set time after which they are deleted | Only if the sender turned it on |
| Files sent with the `runedrop` program | No |
| A link with a download limit | No |
| A link made before saving was possible for its kind | No |

Where saving is not possible, the page has no **Save to Drive** button. You can still download the files.

From links that expire, an account can save up to 25 GB a day.

## Turn it off for your own links

**Others can save it to their own Drive** is on when you make a link. Untick it, and the link only lets people download. What somebody saved before stays with them.

It is off when you send files with a set time after which they are deleted, because what somebody saves stays after that time. Tick it if you want to allow it all the same.

A person who may download a file can always upload it again, so turning this off does not keep a file from being passed on.

## How it stays encrypted

RuneDrop keeps one sealed copy of the file, however many accounts saved it. Your browser takes the file's key from the link and seals it for your account, so saving a file does not hand its key to RuneDrop. Files that others may save each have a key of their own, so a link to one of them opens only that one. The exception is an account that signs in with Google and has no recovery code: see [The two exceptions](../security-and-privacy/#the-two-exceptions).

RuneDrop's records do show which accounts keep the same sealed file. The [privacy page](https://runedrop.app/privacy/#saved) lists what is stored.

## Related

- [Download files from a link](../download-a-link/)
- [Share files from your Drive](../share-from-my-files/)
- [Drive](../my-files/)
