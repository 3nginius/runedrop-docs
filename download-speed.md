---
title: Download speed
nav_order: 7
permalink: /download-speed/
description: "RuneDrop download speed: 20 GB a day at full speed on every connection, then 1 MB per second until midnight UTC. Plans and kept transfers are never slowed down."
---
{% assign f = site.data.facts %}
# Download speed

RuneDrop does not limit how much you download, only how fast after a while.

## Without a plan

Each internet connection downloads **{{ f.fastPerDay }} a day at full speed**. After that, downloads run at **{{ f.slowSpeed }} per second** until midnight UTC, and the page says so. Downloads started after that time are fast again.

## On a plan

- Signed in on a paid plan, **nothing you download is slowed down**. A download that would be slowed comes at full speed and counts against your plan's monthly downloads.
- Transfers you keep on your plan download at full speed **for everyone** who has their link.
- When your plan's monthly downloads are used up, downloads of your kept transfers wait until there is room again: nothing is deleted and you are not charged more.

Monthly downloads are {{ f.freeTimes }} times what you store, and never less than {{ f.basicDownloads }} on Basic and {{ f.ultimateDownloads }} on Ultimate. See [Plans and pricing](../plans-and-pricing/).

## Paying as you go

Credit includes downloads up to {{ f.freeTimes }} times what you keep. It does not buy full speed for other people's links.

## What sets the pace

The encryption is not the bottleneck: your browser's own AES runs in the processor's hardware. A download goes as fast as your connection, and the page shows the speed and the time left.

## Related

- [Download files from a link](../download-a-link/)
- [Plans and pricing](../plans-and-pricing/)
