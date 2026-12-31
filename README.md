# GrimPORTAL

**Share photos, files and notes with family and friends.** Create a portal for up to eight people. Share selected files directly from your computer while you’re online. No cloud storage account is required.

[**Download for Windows**](https://github.com/akgrim/GrimPORTAL/releases/latest/download/Install-GrimPORTAL.exe) · [All downloads](https://github.com/akgrim/GrimPORTAL/releases/latest) · [Report a problem](https://github.com/akgrim/GrimPORTAL/issues)

![Floating files and a photo thumbnail in GrimPORTAL](portal.png)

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

The Windows preview is unsigned. The Mac app is ad hoc signed and has no Apple Developer ID signature or notarization. Your system may display a security warning or block launch. The Mac ZIPs are retained for compatibility.

[Mac DMG checksums](https://github.com/akgrim/GrimPORTAL/releases/latest/download/SHA256SUMS-mac.txt) · [Windows and legacy ZIP checksums](https://github.com/akgrim/GrimPORTAL/releases/latest/download/SHA256SUMS.txt) · [Release notes](https://github.com/akgrim/GrimPORTAL/releases/latest)

## Start a family portal

1. Update all computers to **v0.3.0**. Earlier releases automatically replicated files and cannot connect to the new sharing protocol. Quit the old app from the tray or menu bar before opening the update. Keep any previous GrimPORTAL storage folders connected.
2. Use the same trusted home network or a private VPN that lets the computers reach each other.
3. Select **Create new**, enter your name and name your portal. Hover over the portal to reveal **Invite**. Choose contributor or viewer access and send the invitation privately. Each code works once for 15 minutes.
4. On the second computer, choose **Join with code**. Keep the first computer online while joining. Start with a test photo.

## Everyday controls

- Press **Ctrl + Shift + Space** on Windows or **Command + Shift + Space** on Mac. The shortcut shows the portal and files. Move the pointer over the portal with an empty hand to see controls.
- Drop individual files anywhere on the portal. Each file is shared as a snapshot. The original stays where it was. Folders on disk and later edits stay private.
- Click a picture to preview it. Common JPEG, PNG, WebP, GIF, AVIF and BMP images up to 48 MiB use a still preview. Download larger or unsupported pictures to view them.
- Choose **Download** to save in your system Downloads folder. Change the destination in **Settings → Download folder** or drag a file out to another location. Name collisions get numbered copies.
- Turn on **Settings → Auto-fetch** to download current and new files from other people as they become available. This setting starts off for each portal on each device. It saves downloads and keeps an extra app copy for offline access. Use it only with trusted people and enough free disk space.
- Open one of your files and choose **Stop sharing** to withdraw it. The listing and its offline portal copy disappear on sync. Originals and copies saved outside the portal remain. Leave the app open so others receive the change.
- Click a bundle or folder to fan out its contents. **Show all** opens Explorer when items no longer fit. A solid dot marks a saved download, including Auto-fetch. A hollow dot marks a drag that started.
- **Notes** posts short messages. Closing the window keeps the app running. Use **Quit GrimPORTAL** to go offline.

## Before sharing

Only the sender serves file contents. Both computers must be online and able to reach each other for a new download. Members can still see file names and notes offline. Peers exchange listings, download activity and withdrawals. Someone who saved a copy can keep it. This preview has no member revocation or encryption at rest. Create a new portal if your group changes. Keep backups of important files.

When reporting a problem, leave out invitation codes, private files, device addresses and personal details.

---

**GrimLIFE Studio** · This repository hosts downloads and documentation. Application source is private. GitHub’s automatic archives contain only the files on this page.