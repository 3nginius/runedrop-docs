---
title: Your RuneDrop account
nav_order: 8
permalink: /account/
description: "Create a free RuneDrop account with an email address or Google. What it remembers, how it is encrypted, and every setting on the account page."
---
# Your RuneDrop account

An account is optional and free. It remembers the links you send, sealed with a key that only you hold, so you can copy or delete them later from any device. A [plan](../plans-and-pricing/) adds [My files](../my-files/), kept transfers and [API keys](../api-keys/).

## Create an account

**With an email address**

1. Open the [account page](https://runedrop.app/account/) and choose **Create account**.
2. Enter your email address and a password of at least 10 characters. A few unrelated words work well.
3. Enter the code we mail you, in the same tab, and press **Confirm**.

**With Google**

Choose **Continue with Google**. Google tells RuneDrop your email address and nothing else, and learns only that you signed in to RuneDrop, never what you send.

## What your account remembers

- The links you send while signed in, listed in [My files](../my-files/) under **Kept links** and **Temporary links**.
- Fingerprints of the files you download, so you are told before you fetch the same file twice. Only a fingerprint and a date, never a name or a link.
- On a plan: your files and folders in My files, and your share links.

All of it is sealed in your browser before it is saved. With a password account, RuneDrop has no key to it.

## Accounts that sign in with Google

An account that signs in with Google has no password to make a key from. So that it still opens wherever you sign in, RuneDrop keeps a copy of its key by default. With that copy RuneDrop could read the list of links, and a link opens its files.

If you would rather RuneDrop could not, [turn on a recovery code](../recovery-code-and-passwords/): RuneDrop then deletes its copy, and your account opens with the code, or in a browser where you chose **Remember this device**. Turning the code off again lets RuneDrop keep the key once more.

## Account settings

| Setting | What it does |
|:--|:--|
| **Change password** | Needs your current password. Your other browsers are logged out. |
| **Recovery code** | A second way to open your account. Off unless you turn it on. See [Recovery code and forgotten passwords](../recovery-code-and-passwords/). |
| **Lock my files when the page is reloaded** | Off unless you turn it on. Turned on, reloading the page locks your files as closing the tab does, and you unlock them with your password to go on. |
| **Files you downloaded** | How many downloads are remembered, and **Forget them all**. |
| **Your plan** | Buy, change or cancel a plan, add credit. See [Plans and pricing](../plans-and-pricing/). |
| **API keys** | Keys for your own programs, on a plan. See [API keys](../api-keys/). |
| **Log out** | Ends the session in this browser. |
| **Delete account** | Removes the account and everything it remembers at once. Transfers kept on a plan are deleted with it; other transfers stay until they end. A paid plan ends with the account, and is not paid back. |

## Unlocking

Your files and links are locked when you close the tab, and opened again with your password, or with your recovery code. The password never leaves your browser: RuneDrop receives only a proof derived from it, and a separate key made from it opens what your account remembers.

## Related

- [Recovery code and forgotten passwords](../recovery-code-and-passwords/)
- [Security and privacy](../security-and-privacy/)
