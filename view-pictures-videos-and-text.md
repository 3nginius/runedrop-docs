---
title: View pictures, watch videos and read text and PDFs in the browser
nav_order: 6
permalink: /view-pictures-videos-and-text/
redirect_from: /watch-videos-and-read-text/
description: "View pictures, watch videos with subtitles and read text files and PDFs from a RuneDrop link or your Drive without downloading them first, decrypted on your device."
---
{% assign f = site.data.facts %}
# View pictures, watch videos and read text and PDFs in the browser

Some files open right in the page, on a download page and in your [Drive](../my-files/). They are decrypted on your device, as a download would be.

## View a picture

Press **View** beside a picture, or click it in your Drive. The picture is decrypted on your device and checked against the sender's fingerprint before it is shown.

- A picture larger than the window fits it at first. Click it, or press the magnifier, for its actual size, then drag or scroll to move around it. Click again to fit it to the window.
- Of several pictures, go to the next or the previous one with the arrows at the sides, the arrow keys or a swipe on a phone. The top bar says which picture you are on, such as **2 of 12**.
- **Download** saves the picture itself. A transparent part of a picture shows as faint squares.

It offers JPG, PNG, GIF, WebP, AVIF, BMP and ICO files, and HEIC and TIFF where the browser can show them (Safari can). If the browser cannot show a picture, the page says so: download it and open it in another app. Pictures up to {{ f.viewSize }} open in the page; larger ones are downloaded.

SVG drawings are never shown in the page, only downloaded: an SVG file can carry code, and RuneDrop does not run anything that someone sends you.

## Watch a video

Press **Watch** beside a video. RuneDrop's own player decrypts the video as it plays, with:

- play and pause, a position bar and the time,
- volume and mute,
- playback speed,
- subtitles,
- picture in picture and full screen.

It offers MP4, M4V, MOV, WebM, OGV and MKV files. Whether a given video plays depends on the browser and the video's format. If the browser cannot play it, the page says so: download the video and open it in another app.

Some private windows do not let pages play videos this way. The page then says **This browser does not let pages play videos this way**; download the video instead.

### Subtitles and sound files

Subtitles sent along with a video, as an `.srt` or `.vtt` file, turn on by themselves when they belong to it:

- they are named like the video, as in `film.mp4` and `film.srt`, or `film.en.srt` with the language in the name, or
- the video is the only one in its folder. Then the subtitles can have any name.

They can also be in a folder beside the video called `Subs` or `Subtitles`. If there are several, those in the language of the page come first.

Press **Subtitles** in the player, or the C key, to turn them off, choose another language, or open subtitles of your own with **Choose a file…**. Your file is read on your device and is not uploaded.

A sound file named like the video, as in `film.mp4` and `film.m4a`, can play in place of the video's own sound. Press **Subtitles and sound** and choose it under **Sound**. If the browser finds no sound in the video itself, the file plays without being chosen.

## Read a text file

Press **Read** beside a text file, such as `.txt`, `.md`, `.log`, `.csv`, `.json`, subtitles, configuration files and source code. The reader has:

- **Wrap long lines**, to fit long lines to the window,
- **Copy the text**, to copy all of it,
- **Download**, for the file itself.

A very large file shows its beginning; download it to read all of it. A file that does not hold text is not shown.

## Read a PDF

Press **Read** beside a PDF, or click it in your Drive. Its pages are drawn on your device, under one another, and the bar says which one you are on.

- **Zoom in** and **Zoom out** change the size, and so do the + and − keys. **Fit to width** makes the page as wide as the window; press it again to go back.
- Text can be selected and copied, unless the PDF is a scan.
- **Download** saves the PDF itself.

Nothing in the PDF is run or followed: links in it cannot be clicked, and a form cannot be filled in. Download it for that.

Some PDFs leave text, notes or form entries for the app that opens them to draw. The page then says that something may be missing: download the file to see all of it. A PDF with a password, a damaged one and a very complex one do not open in the page. PDFs up to {{ f.viewSize }} open in the page; larger ones are downloaded.

## Previews of pictures and videos

A preview is a small picture shown in the list of files: a small copy of a photo, or one frame of a video. Your browser makes it when you send a file or add it to your Drive, and encrypts it on your device, as it does the file. RuneDrop cannot see it.

- Whoever opens your link sees the previews before downloading. If the link has a password, they show once it is entered.
- **Show previews** turns them on or off for each link. It is on to begin with, except on a link with a download limit.
- If it is off when you send files, no previews are made. If it is off when you share from your Drive, the link does not show them.
- Looking at previews does not use up a download.

A file whose picture your browser cannot read, such as HEIC in most browsers, shows an icon instead.

## Downloads and limits

Viewing a picture, watching a video or reading a file or a PDF counts as a download, also against a [download limit](../link-expiry/). On a link with one download left, the first picture, video, text or PDF you open uses it up; the rest of that link's files can still be opened and downloaded from the same page.

## Related

- [Download files from a link](../download-a-link/)
- [Drive](../my-files/)
