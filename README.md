<p align="center">
  <img src="icons/icon-192.png" alt="TransferLy logo" width="96" height="96">
</p>

<h1 align="center">TransferLy</h1>

<p align="center">
  <b>Send files and folders between devices with no account and no upload.</b><br>
  Share a package as text, or scan animated QR codes when the devices are together.
</p>

<p align="center">
  <a href="https://paracry.github.io/TransferLy/"><b>Open the live tool →</b></a>
</p>

> A client-side web tool for moving files between devices. The package is built and checked in the browser.

---

## What it does

TransferLy bundles the files or folder you pick into one ZIP package on your device. You share it as package text or as a series of changing QR codes. The receiver checks the package before downloading anything.

## Why

Moving a few files between two devices usually means cloud storage, a cable or a sign-in. TransferLy needs none of them, and it checks that what arrives is exactly what was sent.

## Features

- **Files or whole folders.** Drop them on the page or browse. Folder structure is kept.
- **Selectable file tree.** Checkboxes, select all, expand all and collapse all. Your selection is remembered for that folder.
- **Package text.** Copy it and send it through any chat or email. Large packages are split into numbered parts, and the receiver pastes all parts into the same box.
- **Direct QR transfer.** The sender shows a setup QR, then plays a series of changing QR codes for the receiver to scan. Playback speed is adjustable from 0.2 to 1 second per frame, and you can pause or step between frames.
- **Fountain mode.** After a full pass, each QR carries mixed data that helps fill whatever the receiver is still missing.
- **Missing-frame recovery.** The receiver shows a request QR or copies the missing frame numbers. The sender scans it, or types the numbers, and replays only those frames.
- **Link QR.** After sharing a package as a link, generate a QR code that opens the link.
- **Integrity checks.** Before download, TransferLy checks the package hash, every file's contents and the folder structure.
- **Smart downloads.** A single file or a few loose files download directly. Folders download as a ZIP.
- **Long QR transfers flagged.** For a large package, TransferLy suggests using text instead of QR.
- **Screen stays awake** during QR playback, where the browser allows it.

## How to use it

### Send

1. Open the [live tool](https://paracry.github.io/TransferLy/) and go to **Send**.
2. **Add files** or **Add folder**, then tick what to include.
3. Click **Generate package**.
4. Choose **Copy package text**, or **Scan QR directly** if both devices are together.

### Receive

1. Open TransferLy and go to **Receive**.
2. **Paste Package** text, or choose **Scan QR** and scan the sender's setup QR first.
3. Click **Verify package**. Open **Verification details** to see each check.
4. Click **Download files**. For a folder, extract the ZIP to see the original structure.

## Privacy

Packages and QR codes are made on your device. TransferLy has no account and no server for your files, and camera frames are only used on the device to read QR codes.

The package text is not encrypted. Anyone who has it, or who sees the QR codes, can open the files, so share it only with the person you intend.

## Browser support

| Browser | Support |
|---|---|
| Current Chrome / Edge / Firefox | Full |
| Other browsers | Opening compressed packages may not work. Use one of the browsers above to receive |

Camera scanning needs a secure page (HTTPS, or localhost), which GitHub Pages provides.

## Tech

- Plain HTML, CSS and vanilla JavaScript in a single file (`index.html`), with no frameworks or build step
- ZIP packages written and read by custom code, using the browser's compression streams
- SHA-256 checks through the Web Crypto API
- [node-qrcode](https://github.com/soldair/node-qrcode) (MIT) to make QR codes and [jsQR](https://github.com/cozmo/jsQR) (Apache-2.0) to read them, bundled in the file
- Hosted on GitHub Pages

## Author

Built by **Ashish Rai**.
