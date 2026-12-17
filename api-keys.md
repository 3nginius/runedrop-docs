---
title: API keys
nav_order: 14
permalink: /api-keys/
description: "RuneDrop API keys let your own programs and scripts send encrypted links and use your Drive. Access levels, limits, how long keys work, and keeping them safe."
---
{% assign f = site.data.facts %}
# API keys

On every [plan](../plans-and-pricing/), your own programs and scripts can use RuneDrop with an API key: send links, download them, and work with your [Drive](../my-files/). Files are encrypted on the computer the program runs on, as they are in the browser, so RuneDrop cannot open them.

## Make a key

1. On the [account page](https://runedrop.app/account/), find **API keys**. Making a key needs your account opened with your password.
2. Under **Make a key**, give it a **Name**, such as "Backup script", to tell your keys apart.
3. Choose what it may do (see below).
4. Choose how long it works: {{ f.apiKeyChoices }} days ({{ f.apiKeyDays }} unless you choose otherwise), or **Until I revoke it**.
5. Press **Make key**, then **Copy key**. The key is shown **only this once**: RuneDrop keeps nothing that could show it again.

RuneDrop emails your account whenever a key is made.

## What a key may do

| Access | Allows |
|:--|:--|
| **Send links** | Send files as links, list and delete the links it sent. It can never read your Drive. |
| **See and download the files in your Drive** | List your Drive, read the names of files and folders, and download them. |
| **Add, move and delete in your Drive** | Upload, make folders, move, rename, move to the Trash, delete and share. Includes seeing and downloading. |

No key can ever change your password or recovery code, email address, plan or payments, other keys, or delete the account.

A key that may see your Drive can open your files, like your password. Keep it somewhere only you can reach.

## Limits

- Up to **{{ f.apiKeys }} keys** per account.
- All your keys together share **{{ f.apiRequests }} requests an hour**.
- Storage, downloads and the size of a transfer are your plan's own.
- Keys work only while your account has a plan in force or credit. When a plan ends, keys rest, and work again when the account is back on a plan.

## Revoke a key

Press **Revoke** beside it, then **Yes, revoke**. Programs that use it stop working at once, and it cannot be undone. Setting a new password with a code from the mail, or starting your account over, revokes all keys.

The account page shows when each key was made, until when it works and when it was last used.

## Use a key

- The [runedrop command-line program](../command-line/) takes a key with `runedrop login`.
- The [Developers page](https://runedrop.app/developers/) explains keys in scripts.

## Related

- [The runedrop command-line program](../command-line/)
- [Security and privacy](../security-and-privacy/)
