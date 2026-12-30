---
title: "Drive: your private encrypted storage"
nav_order: 12
permalink: /my-files/
description: "Drive is RuneDrop's private, end-to-end encrypted storage on every plan: upload files and folders, organise, select, move, search, preview and restore from the Trash."
---
{% assign f = site.data.facts %}
# Drive: your private encrypted storage

Drive comes with every [plan](../plans-and-pricing/). What you put there is encrypted on your device and never expires, and no link leads to it unless you make one. Your files, their names and your folders are encrypted on your device with AES-256-GCM before anything is uploaded; RuneDrop stores only sealed data.

Open it at [drive.runedrop.app](https://drive.runedrop.app/). If it asks, unlock it with your password or [recovery code](../recovery-code-and-passwords/).

## Add files

- **Drop** files or folders anywhere on the page. They go into the folder you are looking at.
- Or press **Upload**, then **Upload files** or **Upload a folder**.
- **New folder** makes a folder.
- One file can be up to {{ f.planSize }}.

**Uploads and downloads** shows each file's progress, speed and time left. Keep the tab open until it is done. A file that is already in the folder is skipped, with **Upload anyway** to add it again.

## Move about

- **The folders at the side.** Every folder is listed under **Drive**. The small arrow before a folder unfolds the folders inside it, and the list opens by itself along the way to the folder you are in.
- **The path.** Inside a folder, the folders above it stand in front of its name, each as a button: click one to go there.
- **The back arrow** before the path opens the folder above. **Alt+↑** (⌥+↑ on a Mac) does the same.

On a phone the path is a strip above the folder's name, and the folders at the side are not shown.

## Open, download and preview

- **Click** a file to open it: a video plays, a picture, a text file or a PDF shows, a folder opens, and any other file shows its details, with **Download** and **Share a link**.
- **Download** saves a file, or every file you selected, decrypted on your device.
- **View**, **Watch** and **Read** work as on a download page: see [View pictures, watch videos and read text and PDFs](../view-pictures-videos-and-text/).

## Previews, and list or grid

Pictures and videos show a small preview in place of an icon. **List** and **Grid**, above the files, change how they are laid out, and your browser remembers which one you chose.

If a picture or a video has no preview yet, your browser makes one while you look at the folder. It has to download the file for that, and those downloads count toward your plan. A very large picture, and a file you saved from somebody else's link, get their preview when you open them. A browser that is set to save data makes none by itself.

Previews are encrypted on your device, like the files. See [Previews of pictures and videos](../view-pictures-videos-and-text/#previews-of-pictures-and-videos).

## The menu

Right-click a file or a folder for its menu:

| Item | What it does |
|:--|:--|
| **View**, **Watch** or **Read** | For a picture, a video, a text file or a PDF: opens it in the page |
| **Download** | Saves it, decrypted on your device |
| **Rename** | A new name; names cannot have `/`, `\` or `:` in them |
| **Move to…** | Into another folder |
| **Share a link…** | A link to a copy: see [Share files from your Drive](../share-from-my-files/) |
| **Details** | Type, size, space it takes, when it was added and changed, its folder and share links |
| **Move to trash** | Into the Trash for {{ f.trashDays }} days |

Right-click an empty space to upload files, upload a folder or make a new folder.

## Select several

- **Drag a box** around files with the mouse.
- **Ctrl-click** (⌘-click on a Mac) adds or removes one file.
- **Shift-click** selects a range.
- **Ctrl+A** (⌘+A) selects everything in the folder.

Then right-click the selection to download, move, share or trash it all at once. **Clear the selection**, or Esc, lets go.

## Move

Drag files onto a folder: in the list, in the path or at the side. Dropped on the back arrow, they go one folder up. Or use **Move to…** and **Move here**. A folder cannot be moved into itself.

## Keyboard

| Key | Does |
|:--|:--|
| Delete (⌘+Backspace on a Mac) | Moves the selection to the Trash |
| F2 | Renames the selected file |
| Ctrl+A / ⌘+A | Selects everything here |
| Alt+↑ (⌥+↑ on a Mac) | Opens the folder above |
| Esc | Clears the selection, or closes a menu |

## Find things

- **Search your files** finds names in every folder.
- **Sort** orders by **Newest first**, **By name** or **Largest first**.
- **Recent** lists what you added most recently, wherever it is.

## Trash and undo

- **Move to trash** keeps a file or folder for **{{ f.trashDays }} days**, then deletes it for good. Until then it still counts toward your storage.
- **Restore** brings it back to its folder, or to the top of your Drive if that folder is gone.
- After a move or a trip to the Trash, **Undo** shows for 10 seconds.
- **Delete for good** and **Empty trash** cannot be undone, by you or by RuneDrop. Whoever [saved a file](../save-to-drive/) from a link of yours keeps it.
- If you turned on **Ask for my password before files are deleted for good** on the [account page](../account/), both ask for your password first. An account that signs in with Google is asked to sign in again if its last sign-in was more than ten minutes ago. Moving files to the Trash asks for nothing.

## A suggestion at the top

Once your Drive holds a file, it may suggest one thing that makes it more secure: for an account with a password, a [code by email at sign-in](../account/#a-code-by-email-at-sign-in), and for an account that signs in with Google, an [authenticator app](../account/#an-authenticator-app-at-sign-in). **Not now** closes it in that browser until you log out.

## Links you sent

Signed in, links you send from the home page are listed here too:

- **Kept links**: transfers your plan keeps. Their links work until you delete them.
- **Temporary links**: transfers that end by themselves, listed until their link stops working.

Each shows when it was sent and how often it was downloaded, with **Copy** and **Delete**.

## Storage

Your plan's storage is shown beside the folders: what is used of your plan's room. **Get more room** opens the plans.

## When a plan ends

You can still download your files for {{ f.afterPlan }} days, one by one or all at once with **Download everything**. Nothing new can be added until the plan is back, and your folders, names and Trash stay as they are. {{ f.removalDays }} days after the end, the files are deleted for good unless you renew first.

## Related

- [Share files from your Drive](../share-from-my-files/)
- [Save files from a link to your Drive](../save-to-drive/)
- [Plans and pricing](../plans-and-pricing/)
- [API keys](../api-keys/), to use your Drive from your own programs
