---
title: Security and privacy
nav_order: 17
permalink: /security-and-privacy/
description: "Is RuneDrop safe? How its end-to-end encryption works, what RuneDrop can and cannot see, where files are stored, and the two exceptions it is open about."
---
# Security and privacy

RuneDrop is end-to-end encrypted: files are sealed on the sender's device and opened on the recipient's, and RuneDrop never holds the key in between.

## How a transfer is protected

1. **A key is made on your device.** Your browser draws 32 random bytes, and every other key is derived from them with HKDF-SHA-512.
2. **Files are sealed in pieces.** Each file is cut into pieces of 1 MiB, and every piece is sealed with AES-256-GCM. A piece that is changed, swapped or dropped stops the download.
3. **Names are sealed too.** File names, sizes and types go into a list sealed with a key of its own.
4. **The key travels in the link.** It is written after the `#`, a part of an address that browsers never send to any server.
5. **The recipient's browser opens the files**, checking every piece as it arrives.

With a [password](../password-protected-links/), the keys are also derived from the password, stretched with Argon2id.

Only symmetric cryptography protects the files: AES-256-GCM, HKDF-SHA-512 and Argon2id. No RSA or elliptic curve stands between an attacker and your files.

The code that handles keys is written in Rust and runs in your browser as WebAssembly. The server is a Rust program too.

## What RuneDrop can and cannot see

| RuneDrop stores | RuneDrop never receives |
|:--|:--|
| Your files, sealed | The key, or any password you set |
| How large a transfer is, when it ends, how often it was downloaded | File names, types or contents in a readable form |
| The sealed list of file names | Who downloaded a transfer |
| Sealed [previews](../view-pictures-videos-and-text/#previews-of-pictures-and-videos), about how many a transfer has, and which files in a Drive have one | What a preview shows |
| For a transfer kept on a plan: which account keeps it. For a file [saved from a link](../save-to-drive/): which accounts keep it | A log of ordinary visits |
| With an account: your email address | Your card details, which stay with the payment company |

## The two exceptions

RuneDrop says plainly where "we cannot open it" does not hold:

1. **An account that signs in with Google and has no recovery code.** RuneDrop keeps a copy of the key to what is saved in it, links and files, so it opens wherever you sign in. [Turning on a recovery code](../recovery-code-and-passwords/) ends that.
2. **A report.** Whoever has a link can send it to RuneDrop whole, so that a person can check what it leads to.

## Code you can read

The encryption core, which the website and the command-line program share, is [open source](https://github.com/3nginius/runedrop-cli) under the MIT or Apache 2.0 licence. So are [the command-line program](../command-line/) and the description of the protocol. The website's pages and the server are not.

## What encryption cannot do

- Anyone who has the whole link can open the files. Share it only with the people it is for, and add a password or a download limit when the channel is not private.
- A device that is already compromised can read files before they are sealed or after they are opened.
- Once someone has downloaded a file, or saved it to their Drive, it is theirs to keep.
- A lost link cannot be recovered, by anyone.

## Extra protection for your account

Three settings on the [account page](../account/) add to that. All are off unless you turn them on.

- **Code by email at sign-in.** Signing in with your password from a browser the account doesn't know also takes a code we mail you, so someone who has only your password stays out. See [A code by email at sign-in](../account/#a-code-by-email-at-sign-in).
- **Authenticator app at sign-in.** For an account that signs in with Google: signing in from a browser the account doesn't know also takes a code from an authenticator app on your phone, so someone who gets into your Google account stays out. See [An authenticator app at sign-in](../account/#an-authenticator-app-at-sign-in).
- **Ask for my password before files are deleted for good.** Your [Drive](../my-files/) deletes files for good only after you enter your password, so a browser left open cannot.

## Privacy

- Files are stored as sealed data with RuneDrop's storage service in the European Union.
- No ads, trackers or analytics. Cookies are used for accounts only; sending and downloading set none.
- The [privacy page](https://runedrop.app/privacy/) lists everything kept, and for how long.

## Related

- [How the encryption works](https://runedrop.app/how-it-works/) on runedrop.app, in full detail
- [Encrypted file sharing](https://runedrop.app/encrypted-file-sharing/)
