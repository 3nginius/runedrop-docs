---
title: Send large files
nav_order: 2
permalink: /send-large-files/
description: "How to send large files with RuneDrop: up to 5 GB free with no account, whole folders, encrypted in your browser, and a link to share."
---
{% assign f = site.data.facts %}
# How to send large files with RuneDrop

RuneDrop sends files too large for email. Free, with no account, a transfer holds up to **{{ f.size }}** in up to **{{ f.files }} files**. On a [plan](../plans-and-pricing/), one transfer holds up to **{{ f.planSize }}**. Every file is encrypted in your browser before it is uploaded.

## Send files in four steps

1. **Choose files or a folder.** Open [runedrop.app](https://runedrop.app/) and drop files or a whole folder on the page, or press **Choose files**. A folder keeps its paths. **Add more** adds files, and each file has a button to remove it.
2. **Choose how long it lasts.** Under **Delete after**, keep the default or pick another time. See [Link expiry and download limits](../link-expiry/).
3. **Add a limit or a password, if you want.** Under **Download limit**, pick 1, 5, 10, 25 or 100 downloads, or **No limit**. A [password](../password-protected-links/) is optional. With pictures or videos among the files, **Show previews** decides whether the link shows a small picture of each: see [Previews of pictures and videos](../view-pictures-videos-and-text/#previews-of-pictures-and-videos).
4. **Create the link.** Press **Create link**. When **Your link is ready** shows, press **Copy link** and send it by email, chat or any way you like.

The recipient needs no account and no app: the link opens in a current version of Chrome, Edge, Firefox or Safari, on a computer or a phone.

## What happens while it uploads

- Your browser cuts each file into pieces and seals every piece with AES-256-GCM before it leaves your device. Only sealed pieces are uploaded.
- Pieces go up several at a time. If the connection drops, the upload goes on by itself when it comes back, and only the piece that failed is sent again.
- No file is held in memory as a whole, so a {{ f.size }} transfer works on an ordinary laptop or phone.
- Keep the tab open until the upload is done: closing it stops the upload.

## After sending

- **Share**, beside **Copy link**, shows the link as a QR code: point a phone's camera at it and the link opens there. It also saves the code as a picture, and sends the link by email or through your device's own sharing. The code is made in your browser, so the link is not sent anywhere to make it. If the link has a password, the password is not in the code: pass it on another way.
- **Delete now**, on the page that shows the link, deletes the transfer at once. The link then answers "not found".
- Signed in to an [account](../account/), every link you send is saved and listed in [Drive](../my-files/), under **Kept links** or **Temporary links**, to copy or delete later from any device.
- If you choose files you already sent and their link still works, RuneDrop says **You already sent these files** and offers that link again, so nothing is uploaded twice. **Upload again anyway** makes a new link.

QR Code is a registered trademark of DENSO WAVE INCORPORATED.

## Limits at a glance

| | Free | On a plan |
|:--|:--|:--|
| Size of one transfer | {{ f.size }} | {{ f.planSize }} |
| Files in one transfer | {{ f.files }} | {{ f.files }} |
| How long it lasts | {{ f.idleDays }} days after the last download, or 1 hour to {{ f.days }} days | Also until you delete it |
| Account needed | No | Yes |

## Related

- [Download files from a link](../download-a-link/)
- [Security and privacy](../security-and-privacy/)
- [Send large files](https://runedrop.app/send-large-files/) on runedrop.app
