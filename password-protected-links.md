---
title: Password-protected links
nav_order: 4
permalink: /password-protected-links/
description: "Add a password to a RuneDrop link: a second secret that is not in the link, stretched with Argon2id in your browser. Without it, nobody sees the files or their names."
---
# Password-protected links

A RuneDrop link already carries the key to its files. A password adds a second secret that is **not** in the link, so a forwarded or intercepted link is not enough to open the files.

## Add a password

1. Choose your files on [runedrop.app](https://runedrop.app/). The options appear once files are chosen.
2. Type a password in **Password (optional)**. **Show** displays what you typed.
3. Press **Create link**.
4. Send the link and the password by different routes, for example the link by email and the password in a call or a message.

## What the recipient sees

With the link alone, the page says **This transfer is protected** and asks for the password. Without it, nobody can see the files, their names or their sizes. After too many wrong passwords, the link is locked for a while.

## What the password does

- Your browser stretches the password with **Argon2id**, using 64 MiB of memory and three passes, so every guess is slow and costly.
- The result is combined with the link's key, and the files and the list of their names are sealed under both.
- The password never leaves your browser. RuneDrop receives only a proof derived from it, enough to turn away a wrong password and not enough to decrypt anything.

## Choosing a password

- Four or five unrelated words are easy to say over the phone and hard to guess.
- Do not reuse a password that protects anything else: the person you send it to will know it.
- A forgotten password cannot be reset. RuneDrop does not have it, so the files can no longer be opened.

## Share links from your Drive

[Share links](../share-from-my-files/) made from your Drive can have a password too, chosen when you press **Create link**.

## Related

- [Link expiry and download limits](../link-expiry/)
- [Security and privacy](../security-and-privacy/)
- [Password-protected file sharing](https://runedrop.app/password-protected-file-sharing/) on runedrop.app
