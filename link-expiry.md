---
title: Link expiry and download limits
nav_order: 3
permalink: /link-expiry/
description: "When a RuneDrop link ends: 10 days after the last download by default, a time you choose, a download limit, or when you delete it. Kept links on a plan never expire."
---
{% assign f = site.data.facts %}
# Link expiry and download limits

Every free RuneDrop transfer has an end. You choose it when you send, under **Delete after** and **Download limit**.

## Delete after

| Choice | What it means |
|:--|:--|
| **{{ f.idleDays }} days without a download** (the default without a plan) | The transfer stays as long as people download it. It has {{ f.idleDays }} days from the upload, and each download keeps it for up to {{ f.idleDays }} days more. |
| **1 hour, 1 day, 3 days or {{ f.days }} days** | Deleted at that time after the upload, however often it is downloaded. |
| **Never: kept on your plan** (the default on a plan) | Kept until you delete it, for as long as your [plan](../plans-and-pricing/) is paid for. |

## When a free file gets less time

There is no longest age for a free file, and the download itself always works. A download keeps it for less than {{ f.idleDays }} more days in three cases:

- the same connection has already kept a lot of free files going that day;
- the download looks like a program that only keeps the file alive;
- room is getting short, and the file is large and old and few people download it.

If we run short of room for free files, the ones that are downloaded least for their size and age are given one more day, and a download in that day can still keep them. That never happens in the first {{ f.idleDays }} days.

The page of a link always shows the real date.

## Download limit

Pick **1, 5, 10, 25 or 100 downloads**, or **No limit**. When the limit is reached, the transfer is deleted.

A download counts when a person presses a download button, or watches or reads a file in the page. Opening the link only shows what is inside, so chat apps and mail filters that preview links cannot use up a download.

## Delete a transfer yourself

- Right after sending: **Delete now** on the page that shows the link.
- Signed in: in [Drive](../my-files/), under **Kept links** or **Temporary links**, choose **Delete**. Whoever [saved the file](../save-to-drive/) to their own Drive keeps it.

## What "deleted" means

The sealed files are removed from storage and the record of the transfer from the database. The link then answers "not found", exactly like a link that never existed. There is no bin and no grace period: nobody can bring a transfer back, including RuneDrop.

There are two exceptions:

- A file that you let others [save to their own Drive](../save-to-drive/) stays with whoever saved it. For a file with a set time after which it is deleted, that is off unless you turn it on. With a download limit, nobody can save it to a Drive.
- A transfer that was [reported](../report-a-link/) can be kept as evidence, sealed and out of reach.

## When a plan ends

Transfers kept on a plan can still be downloaded for **{{ f.afterPlan }} days** after the plan ends. Then their links stop working, and **{{ f.removalDays }} days** after the end they are deleted for good. You are emailed along the way, and if your account is on a plan again before then, everything is kept.

## Related

- [Send large files](../send-large-files/)
- [Password-protected links](../password-protected-links/)
- [Self-destructing files](https://runedrop.app/self-destructing-files/) on runedrop.app
