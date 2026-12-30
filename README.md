# GrimPORTAL

**Share photos, files and notes with family and friends.** Create a portal for up to eight people. Drop in a photo and it travels directly to the other computers in your group when they’re connected. No cloud storage account is required.

[**Download for Windows**](https://github.com/akgrim/GrimPORTAL/releases/latest/download/Install-GrimPORTAL.exe) · [All downloads](https://github.com/akgrim/GrimPORTAL/releases/latest) · [Report a problem](https://github.com/akgrim/GrimPORTAL/issues)

![Six shared files floating around the portal](portal.png)

## Get the app

| Computer | Download | Getting started |
| --- | --- | --- |
| Windows x64 | [Windows installer](https://github.com/akgrim/GrimPORTAL/releases/latest/download/Install-GrimPORTAL.exe) | Run setup and choose the newest version. The installer also works offline. |
| Windows x64, portable | [Portable ZIP](https://github.com/akgrim/GrimPORTAL/releases/latest/download/GrimPORTAL-windows-x64.zip) | Extract the entire archive and open **GrimPORTAL.exe**. |
| Mac with Apple silicon | [Mac arm64 DMG](https://github.com/akgrim/GrimPORTAL/releases/latest/download/GrimPORTAL-mac-arm64.dmg) | Open the disk image and drag **GrimPORTAL** into **Applications**. |
| Mac with Intel | [Mac x64 DMG](https://github.com/akgrim/GrimPORTAL/releases/latest/download/GrimPORTAL-mac-x64.dmg) | Open the disk image and drag **GrimPORTAL** into **Applications**. |

**Mac installation (macOS 13 or later)**

1. If the preview is running, choose **Quit GrimPORTAL**. Closing its window keeps sharing active.
2. Open the DMG for your Mac, drag **GrimPORTAL** to **Applications**, then eject the disk image.
3. Open **GrimPORTAL** from Applications. You no longer need to run a Terminal command. Keep your existing shared folders.

The Windows preview is unsigned. The Mac app is ad hoc signed and has no Apple Developer ID signature or notarization. Your system may display a security warning or block launch. The older Mac ZIPs are retained for compatibility.

[Mac DMG checksums](https://github.com/akgrim/GrimPORTAL/releases/latest/download/SHA256SUMS-mac.txt) · [Windows and legacy ZIP checksums](https://github.com/akgrim/GrimPORTAL/releases/latest/download/SHA256SUMS.txt) · [Release notes](https://github.com/akgrim/GrimPORTAL/releases/latest)

## Start a family portal

1. Connect both computers to the same trusted home network or a private VPN that lets the devices reach each other.
2. Choose **Create new**, enter a name, and select a local folder outside cloud sync. GrimPORTAL creates its own subfolder. Existing files stay private.
3. Click **Invite**, choose contributor or viewer access, and send the code privately. Each code works once for 15 minutes. Stay online until the person joins.
4. On the second computer, choose **Join with code**, paste the invitation, and pick a local folder. Start with a test photo.

## Everyday controls

- Press **Ctrl + Shift + Space** on Windows or **Command + Shift + Space** on Mac to show or hide the portal.
- Drop at the rim to **copy**. Drop in the center to **move**. After confirmation and local verification, the original goes to Trash or the Recycle Bin.
- Click a bundle to fan out its contents. **Show all** opens Explorer when the files no longer fit. Click the center arrow or press Escape to go back.
- A solid orbiting dot marks a confirmed save. A hollow dot means someone started dragging a copy out. Automatic syncing is separate.
- Use **Notes** to leave a short message. Closing the window keeps sharing active. Use **Quit GrimPORTAL** to disconnect.

## Before sharing

Invite only people you trust. Joining syncs existing and new portal content to that computer. Personal copies are enabled by default, can use extra disk space and remain after removal. The app does not add encryption at rest. This preview has no member revocation. Start a new portal if your group changes.

Peers need overlapping online time. There is no public relay. If a guest network blocks connections between devices, try your regular home network. Keep backups of important files.

When reporting a problem, leave out invitation codes, private files, device addresses and personal details.

---

**GrimLIFE Studio** · This repository hosts downloads and documentation. The application source is private. GitHub’s automatic source archives contain only the files on this page.
