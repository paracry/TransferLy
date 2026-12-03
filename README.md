# TransferLy

<img src="icon-192.png" alt="TransferLy icon" width="72" height="72">

**Send files and folders as package text or direct QR.** TransferLy prepares and verifies packages in your browser. No account or TransferLy upload server is required.

### Send and receive

1. On the sender, add files or a folder, review the selection, and choose **Generate package**.
2. For **package text**, share the copied text with the receiver. On the receiving device, open **Receive → Paste Package**, paste all parts together, and verify.
3. For **direct QR**, use **Receive → Scan QR** on the nearby device. Scan the setup QR first, then start playback on the sender. Allow camera access if prompted.
4. Download the verified files. For folder transfers, extract the ZIP to recover the folder structure.

Direct QR is best for smaller transfers. Use package text if scanning would take too long. Package text contains the files and is not encrypted by TransferLy, so share it only with the intended recipient through a channel you trust.

### Publish on GitHub Pages

Place the files from this ZIP in the root of your TransferLy repository's publishing source. Keep `index.html`, the manifest, and the PNG icons together. For GitHub Pages using a branch, select that branch and `/(root)` in **Settings → Pages**. Use the published HTTPS URL to test camera access.

### Show TransferLy in HubLy

Publish the public repository under the GitHub account configured in HubLy. The repository name must end in `ly` (for example, `TransferLy`), and GitHub Pages must be enabled. HubLy reads the name, short description, icon, and theme color from `manifest.webmanifest`. Once the site is live, tap **Refresh** in HubLy. Copy the line from `description.txt` into the GitHub repository's **About** description for a consistent fallback.

### Credits

Built by **Ashu**. The bundled QR libraries retain their existing source attribution: node-qrcode, QR Code for JavaScript and dijkstrajs (MIT), and jsQR (Apache-2.0).
