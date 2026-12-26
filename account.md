---
title: Your RuneDrop account
nav_order: 8
permalink: /account/
description: "Create a free RuneDrop account with an email address or Google. What it remembers, how it is encrypted, and every setting on the account page."
---
# Your RuneDrop account

An account is optional and free. It remembers the links you send, sealed with a key that only you hold, so you can copy or delete them later from any device. A [plan](../plans-and-pricing/) adds [Drive](../my-files/), kept transfers and [API keys](../api-keys/).

## Create an account

**With an email address**

1. Open the [account page](https://runedrop.app/account/) and choose **Create account**.
2. Enter your email address and a password of at least 10 characters. A few unrelated words work well.
3. Enter the code we mail you, in the same tab, and press **Confirm**.

**With Google**

Choose **Continue with Google**. Google tells RuneDrop your email address and nothing else, and learns only that you signed in to RuneDrop, never what you send.

## What your account remembers

- The links you send while signed in, listed in [Drive](../my-files/) under **Kept links** and **Temporary links**.
- Fingerprints of the files you download, so you are told before you fetch the same file twice. Only a fingerprint and a date, never a name or a link.
- On a plan: your files and folders in your Drive, and your share links.

All of it is sealed in your browser before it is saved. With a password account, RuneDrop has no key to it.

## Accounts that sign in with Google

An account that signs in with Google has no password to make a key from. So that it still opens wherever you sign in, RuneDrop keeps a copy of its key by default. That key opens what is saved in the account, links and files.

If you would rather hold the only key, [turn on a recovery code](../recovery-code-and-passwords/): RuneDrop then deletes its copy, and your account opens with the code, or in a browser where you chose **Remember this device**. Turning the code off again lets RuneDrop keep the key once more.

## Account settings

| Setting | What it does |
|:--|:--|
| **Change password** | Needs your current password. Your other browsers are logged out. |
| **Recovery code** | A second way to open your account. Off unless you turn it on. See [Recovery code and forgotten passwords](../recovery-code-and-passwords/). |
| **Lock my files when the page is reloaded** | Off unless you turn it on. Turned on, reloading the page locks your files as closing the tab does, and you unlock them with your password to go on. |
| **Code by email at sign-in** | Off unless you turn it on. Turned on, signing in with your password from a browser the account doesn't know also takes a code we mail you. See [A code by email at sign-in](#a-code-by-email-at-sign-in). |
| **Authenticator app at sign-in** | For an account that signs in with Google. Off unless you turn it on. Turned on, signing in from a browser the account doesn't know also takes a code from an authenticator app on your phone. See [An authenticator app at sign-in](#an-authenticator-app-at-sign-in). |
| **Ask for my password before files are deleted for good** | Off unless you turn it on. Turned on, your [Drive](../my-files/) deletes files for good only after you enter your password, so a browser left open cannot. An account that signs in with Google is asked to sign in again instead. |
| **Files you downloaded** | How many downloads are remembered, and **Forget them all**. |
| **Your plan** | Buy, change or cancel a plan, add credit. See [Plans and pricing](../plans-and-pricing/). |
| **API keys** | Keys for your own programs, on a plan. See [API keys](../api-keys/). |
| **Log out** | Ends the session in this browser. |
| **Delete account** | Removes the account and everything it remembers at once. Transfers kept on a plan are deleted with it; other transfers stay until they end. A paid plan ends with the account, and is not paid back. |

## A code by email at sign-in

A second step for signing in, for accounts with a password. With it on, the right password is not enough in a browser your account doesn't know: RuneDrop mails you an 8-digit code, and you are signed in only once you enter it. Someone who has only your password stays out, and the mail tells you that your password was used.

It is off unless you turn it on. An account that signs in with Google is not mailed a code: it can turn on an [authenticator app](#an-authenticator-app-at-sign-in) instead.

**Turn it on**

1. On the [account page](https://runedrop.app/account/), under **Security**, open **Code by email at sign-in** and press **Send me a code**.
2. Enter the code we mail you and press **Turn on**. This first code makes sure our mail reaches you before signing in depends on it.

The browser you turn it on in is not asked for a code, as if you had ticked **Don't ask for a code in this browser again** there. Browsers that are signed in stay signed in.

**Sign in with a code**

1. Log in with your email address and password as usual.
2. Enter the code we mail you, in the same tab. It works for 30 minutes.

- **Send a new code** mails another one. Only the newest code works.
- **Don't ask for a code in this browser again** lets that browser sign in with the password alone, for 90 days after your last sign-in there. Leave it unticked on a shared computer.

**Turn it off**

Under the same setting, enter your password and press **Turn off**. RuneDrop mails you whenever the codes are turned on or off.

**Good to know**

- You need to be able to read your mail to sign in from a new browser. If you lose the mailbox, turn the codes off from a browser that is still signed in, or from one you told not to ask again.
- A new password makes your other browsers ask for a code again.
- The code keeps out someone who has your password. It does not keep out someone who can also read your mail, so protect your mailbox as well.

## An authenticator app at sign-in

A second step for signing in, for accounts that sign in with Google. With it on, Google is not enough in a browser your account doesn't know: you are signed in only once you enter the 6-digit code that an authenticator app on your phone shows. Someone who gets into your Google account stays out of your RuneDrop account.

It is off unless you turn it on. Any app that shows 6-digit codes works, such as Google Authenticator or Microsoft Authenticator.

**Turn it on**

1. On the [account page](https://runedrop.app/account/), under **Security**, open **Authenticator app at sign-in** and press **Set it up**. If you signed in more than ten minutes ago, you are asked to sign in with Google once more first. An account that also has a password is asked for the password.
2. Scan the QR code with the app, or type the key under it into the app.
3. Enter the 6-digit code the app shows and press **Turn on**.
4. You are shown eight backup codes. Copy or download them, tick **I have saved them** and press **Done**.

The browser you turn it on in is not asked for a code. Browsers that are signed in stay signed in.

**Backup codes**

Each backup code works once in place of a code from the app, for a day when your phone is not with you. They are shown only once, so keep them somewhere safe, apart from the phone. The setting says how many are left. **New backup codes** makes eight new ones with a code from the app, and the old ones stop working.

**Sign in with a code**

1. Continue with Google as usual.
2. Enter the code the app shows, or a backup code. You have 10 minutes.

- **Don't ask for a code in this browser again** lets that browser sign in without a code, for 90 days after your last sign-in there. Leave it unticked on a shared computer.
- Five wrong codes end the sign-in, and you start again with Google.
- After five wrong codes in a row, codes from the app are not accepted for a while: 15 minutes at first, longer each time it happens again. A backup code still works then.

**Turn it off**

Under the same setting, press **Turn off** and enter a code from the app or a backup code. RuneDrop mails you when the authenticator is turned on or off, when new backup codes are made, when a backup code is used, and when wrong codes were entered several times.

**Good to know**

- Keep the backup codes. Without the phone and without a backup code you cannot sign in from a new browser, and you cannot turn the setting off yourself.
- If you have lost both, write to us through the [contact form](https://runedrop.app/report/) and choose **Something else**. We can turn the authenticator off for you once we are sure the account is yours. That takes a few days, and a message from your email address is not enough on its own, because the authenticator is there to keep out someone who has your Google account. You are told by mail when it is done.
- If your account has a password as well, signing in with the password asks for the code from the app too, and so does setting a new password by mail. No code is mailed then.
- The code keeps out someone who has your Google account. It does not keep out someone who also has your unlocked phone or one of your backup codes.

## Unlocking

Your files and links are locked when you close the tab, and opened again with your password, or with your recovery code. The password never leaves your browser: RuneDrop receives only a proof derived from it, and a separate key made from it opens what your account remembers.

## Related

- [Recovery code and forgotten passwords](../recovery-code-and-passwords/)
- [Security and privacy](../security-and-privacy/)
