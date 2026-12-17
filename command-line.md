---
title: The runedrop command-line program
nav_order: 15
permalink: /command-line/
description: "Send and download encrypted RuneDrop links from a terminal or a script. Install the runedrop program on Windows, macOS or Linux, check its signature, first commands."
---
{% assign f = site.data.facts %}
# The runedrop command-line program

`runedrop` sends files as links, downloads links and works with your Drive from a terminal or a script. It encrypts on your computer with the same core as the website, so RuneDrop sees no more than it does from a browser. Version {{ f.cliVersion }}, released {{ f.cliDate }}.

## Download

The program is one file, for Windows (x86-64), macOS (Apple silicon and Intel) and Linux (x86-64 and ARM64). Download it from the **[command-line page on runedrop.app](https://runedrop.app/command-line/)**, which lists each file's size and SHA-256.

## Check that it is ours

Every release comes with `SHA256SUMS`, the checksums of its files, and `SHA256SUMS.sig`, a signature of those checksums by RuneDrop's release key. The command-line page gives the exact commands for each system. In short:

1. Save RuneDrop's public release key in a file, as the page shows.
2. Check the signature with OpenSSH's `ssh-keygen -Y verify`, which comes with Linux, macOS and Windows.
3. Check that your file's SHA-256 is the one listed in `SHA256SUMS`.

The files are signed by RuneDrop, not by Apple or Microsoft. A browser may warn about a file downloaded with it; the page's commands download with `curl`, which macOS and Windows do not mark.

## Install

- **Linux and macOS**: make the file executable and move it to a folder in your PATH, named `runedrop`.
- **Windows**: put it in a folder of your own and add that folder to your PATH, named `runedrop.exe`.

Run `runedrop --version` to check.

## First commands

Sending and your Drive need an [API key](../api-keys/); downloading a link does not.

| Command | Does |
|:--|:--|
| `runedrop login` | Keeps an API key on this computer, read without showing it |
| `runedrop whoami` | Shows the account, the key and what it may do |
| `runedrop send report.pdf photos/` | Sends files or folders as one link and prints it |
| `runedrop send big.iso --temporary` | A link that ends {{ f.idleDays }} days after its last download |
| `runedrop send notes.txt --expires 12h --downloads 1` | A link that ends after 12 hours or one download |
| `runedrop get "<link>" -o downloads` | Lists what a link holds, asks, then downloads it into a folder |
| `runedrop links` | The links this computer sent |
| `runedrop delete <link>` | Stops a link this computer sent |
| `runedrop files ls` | Lists your Drive |
| `runedrop files put invoices/ --to Work` | Uploads into a folder of your Drive |
| `runedrop files get Work/invoices -o .` | Downloads from your Drive |
| `runedrop files share Work/report.pdf --expires 7d` | Makes a share link |

Put a link in quotes: it contains a `#`, which some shells read as the start of a comment. Every command explains itself with `--help`.

## Good to know

- `--expires` takes 5 minutes to {{ f.days }} days for a link you send (`30m`, `12h`, `7d`), and 1 hour to 365 days, or `never`, for a share link.
- On a plan, a link is kept until you delete it unless you say otherwise, as on the website.
- `runedrop get` shows the names in a link and where they will be written, and asks before it downloads anything. In a script, where nobody can answer, pass `--yes`.
- The names in a link are the sender's. A link with one file is written into the folder you name with `-o`, or the current one. A link with several files or with folders gets a folder of its own: the one you name, or a new `runedrop-…` folder. To write into a folder that already has things in it, pass `--force`; names that start with a dot need `--hidden` there.
- A download is written beside its final name first, checked against its fingerprint, and only then renamed. An interrupted download is never mistaken for a whole file.
- `runedrop logout` removes the key from this computer. It still works until you revoke it on the account page.

## Source code

The program and its encryption core are open source, under the MIT or Apache 2.0 licence, at **[github.com/3nginius/runedrop-cli](https://github.com/3nginius/runedrop-cli)**. The repository also holds the protocol specification, so you can see exactly how your files are encrypted, build the program yourself, and report a security problem privately.

## Related

- [API keys](../api-keys/)
- [Command line](https://runedrop.app/command-line/) and [Developers](https://runedrop.app/developers/) on runedrop.app
- [Source code on GitHub](https://github.com/3nginius/runedrop-cli)
