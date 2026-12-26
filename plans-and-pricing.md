---
title: Plans and pricing
nav_order: 10
permalink: /plans-and-pricing/
description: "RuneDrop plans compared: Free, Basic, Ultimate and Pay as you go. Storage, file size, monthly downloads, prices, and what happens when a plan ends."
---
{% assign f = site.data.facts %}
# Plans and pricing

Sending is free. A plan keeps files until you delete them, sends more at once, brings slowed downloads to full speed and adds [Drive](../my-files/) and [API keys](../api-keys/). Every plan is end-to-end encrypted in the same way.

## Compare the plans

| | Free | Basic | Ultimate | Pay as you go |
|:--|:--|:--|:--|:--|
| Price | Free | {{ f.basicMonthly }} a month, or {{ f.basicYearly }} a year | {{ f.ultimateMonthly }} a month, or {{ f.ultimateYearly }} a year | {{ f.creditStorage }} per TB a month, from credit |
| Storage | None | {{ f.basicStorage }} | {{ f.ultimateStorage }} | What your credit pays for |
| One transfer | {{ f.size }} | {{ f.planSize }} | {{ f.planSize }} | {{ f.planSize }} |
| Files last | {{ f.idleDays }} days after the last download, or a time you choose | Until you delete them | Until you delete them | While there is credit |
| Downloads | {{ f.fastPerDay }} a day at full speed, then slower | {{ f.freeTimes }}× what you store, each month | {{ f.freeTimes }}× what you store, each month | {{ f.freeTimes }}× what you keep, then {{ f.creditDownloads }} per TB |
| Your own downloads | Slowed after {{ f.fastPerDay }} a day | Full speed | Full speed | Full speed |
| Drive and API keys | No | Yes | Yes | Yes |

Prices are in US dollars and do not include tax; where tax is due, it is added before you pay. Live prices are on [runedrop.app/plans](https://runedrop.app/plans/).

## Buy a plan

1. Log in on the [account page](https://runedrop.app/account/), or create an account.
2. Under **Plans**, choose Basic or Ultimate, by the month or by the year.
3. Pay on a page of Whop, the company that takes payments for RuneDrop. Your card details stay with Whop; RuneDrop never receives them.
4. You come back to your account, and the plan is in force.

To keep a transfer, choose **Never: kept on your plan** under **Delete after** when you send it. On a plan, that is the default.

## How downloads are counted

Every download of a transfer you keep counts with its full size, whoever downloads it. Each month you can download {{ f.freeTimes }} times what you uploaded and keep: up to {{ f.basicDownloadsFull }} on Basic and {{ f.ultimateDownloadsFull }} on Ultimate. However little you keep, it is never less than {{ f.basicDownloads }} on Basic and {{ f.ultimateDownloads }} on Ultimate. A month means the last {{ f.downloadsWindow }} days, and the allowance grows day by day with what you keep. Files you [saved from a link](../save-to-drive/) take up storage and do not add to it.

When the downloads are used up, whoever opens the link is asked to try again later. Nothing is deleted, and you are not charged more.

## Change or cancel

- **Cancel plan** on the account page stops the next charge. The plan runs to the end of what is paid for. What is paid for is not paid back, except where the law gives you a right to it.
- **A larger plan** moves you up at once and is charged from that day. The smaller plan is not charged again.
- For a smaller plan, cancel the larger one and buy the smaller when it has ended. If you then keep more than it holds, nothing is removed, but nothing new can be kept until there is room.
- **Payment details and receipts at Whop** opens your payments.

## When a plan ends

1. For **{{ f.afterPlan }} days**, what the plan keeps can still be downloaded.
2. Then the links stop working: the transfers are on hold.
3. **{{ f.removalDays }} days** after the end, the files are deleted for good.

RuneDrop emails you when the plan ends, when the links stop and again before the files are deleted. If your account is on a plan again before then, everything is kept and the links work again.

A plan is not a backup: keep your own copy of anything that matters.

## Related

- [Pay as you go](../pay-as-you-go/)
- [Download speed](../download-speed/)
- [Plans](https://runedrop.app/plans/) on runedrop.app
