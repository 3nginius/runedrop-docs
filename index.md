---
nav_exclude: true
permalink: /
description: "Guides to RuneDrop, end-to-end encrypted file sharing: send large files, make links expire, add passwords, keep files in your Drive, plans and API keys."
---
{% assign f = site.data.facts %}
# RuneDrop Help Center

RuneDrop sends files as a link, encrypted in your browser before anything is uploaded. The key is part of the link, after the `#`, so RuneDrop stores only sealed data and cannot open what you send. Sending up to {{ f.size }} is free and needs no account. The encryption core and the command-line program are [open source](https://github.com/3nginius/runedrop-cli).

These guides explain every feature, one question at a time.
{: .fs-5 .fw-300 }

[Send files at runedrop.app](https://runedrop.app/){: .btn .btn-primary .mr-2 }
[See the plans](https://runedrop.app/plans/){: .btn }

## Sending

- [Send large files](send-large-files/): up to {{ f.size }} free, {{ f.planSize }} on a plan, files or whole folders.
- [Link expiry and download limits](link-expiry/): when a link ends, and how to choose.
- [Password-protected links](password-protected-links/): a second secret that is not in the link.

## Receiving

- [Download files from a link](download-a-link/): one by one or as a .zip, with resume and checks.
- [View pictures, watch videos and read text and PDFs in the browser](view-pictures-videos-and-text/): without downloading first.
- [Download speed](download-speed/): {{ f.fastPerDay }} a day at full speed, and what changes on a plan.

## Your account and plans

- [Your RuneDrop account](account/): email or Google, what it remembers, settings.
- [Recovery code and forgotten passwords](recovery-code-and-passwords/): what opens your account, and what happens without it.
- [Plans and pricing](plans-and-pricing/): Free, Basic, Ultimate and Pay as you go side by side.
- [Pay as you go](pay-as-you-go/): credit, automatic top-ups and what happens when it runs out.

## Drive

- [Drive: your private encrypted storage](my-files/): upload, folders, selecting, moving, the Trash.
- [Share files from your Drive](share-from-my-files/): one link to one file or to many.
- [Save files from a link to your Drive](save-to-drive/): keep what somebody shared, with nothing to download first.

## For developers

- [API keys](api-keys/): let your own programs send links and use your Drive.
- [The runedrop command-line program](command-line/): open source, installed with one command.

## Help

- [Security and privacy](security-and-privacy/): what is encrypted, what we can and cannot see.
- [Troubleshooting](troubleshooting/): links that do not open, stopped downloads, videos that do not play.
- [Report a link or contact us](report-a-link/): illegal content, copyright, your data.
