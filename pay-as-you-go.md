---
title: Pay as you go
nav_order: 11
permalink: /pay-as-you-go/
description: "RuneDrop pay as you go: prepaid credit per TB a month, charged to the second, downloads included, automatic top-ups, and what happens when credit runs out."
---
{% assign f = site.data.facts %}
# Pay as you go

Instead of a monthly plan, you can add credit and pay only for what you keep. Pay as you go has everything a plan has: kept transfers, {{ f.planSize }} at once, full-speed downloads, [Drive](../my-files/) and [API keys](../api-keys/).

## How it is charged

- What you keep costs **{{ f.creditStorage }} per TB a month**, taken from your credit as it is kept, worked out to the second.
- Downloads are included up to **{{ f.freeTimes }} times what you uploaded and keep** on average. Past that they cost **{{ f.creditDownloads }} per TB**.
- Nothing is charged while you keep nothing.
- New files can be kept while your credit covers a month of everything you keep.

The account page shows **Credit left** and, at what you keep now, the date it lasts until.

## Add credit

On the [account page](https://runedrop.app/account/), under **Add credit**, choose {{ f.creditTopUps }} and pay at Whop. Credit does not expire. It is not paid back, except where the law gives you a right to it, and what is left ends when you delete your account.

If your account also has a plan, credit waits: it is used when no plan is in force.

## Automatic top-ups

Turn on **Top up by itself when my credit runs low** when you add credit, and pick a level: {{ f.creditAutoBelow }}. Whenever your credit falls below it, the same amount is added again, charged to the same card.

- At most once a day, and five times in 30 days.
- You are emailed each time.
- If the card is declined, it is tried again after three days; after three failures in a row, automatic top-ups turn off.
- **Turn off** on the account page stops them at any time.

## When the credit runs out

The same as when a plan ends: what you keep can be downloaded for {{ f.afterPlan }} more days, then the links stop working, and {{ f.removalDays }} days after the credit ran out the files are deleted for good. You are emailed along the way.

Keeping files during those days is still charged, as a debt that credit you add pays first. Add credit in time and everything is kept. If the files are deleted, the debt is dropped.

## Related

- [Plans and pricing](../plans-and-pricing/)
- [Drive](../my-files/)
