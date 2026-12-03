<img src="./stork-icon.png" alt="NextDrop app icon" width="120">

# NextDrop

**Direct uploads to Nextcloud for Mac.**

When your Nextcloud folder in Finder stops updating or macOS File Provider stalls, NextDrop lets you keep uploading. It sends files and folders directly to your Nextcloud server from their original location, without staging a second copy in the local sync folder.

## Download for Mac

NextDrop requires an **Apple silicon Mac** and a **Nextcloud account**.

| macOS | Release | Upload recovery |
| --- | --- | --- |
| macOS Tahoe 26 or later | [NextDrop 1.6.2](https://github.com/maxsticca/nextdrop/releases/tag/v1.6.2) | Pause after the current file and resume saved uploads |
| macOS Sequoia 15 | [NextDrop 1.2.1](https://github.com/maxsticca/nextdrop/releases/tag/v1.2.1) | Original upload workflow |
| macOS Ventura 13 or Sonoma 14 | [NextDrop 1.2](https://github.com/maxsticca/nextdrop/releases/tag/v1.2) | Original upload workflow |

> **Upgrading from NextDrop 1.2?** Its update notice may offer 1.2.1 even on macOS Tahoe. If your Mac runs Tahoe 26 or later, you can install [NextDrop 1.6.2](https://github.com/maxsticca/nextdrop/releases/tag/v1.6.2) directly. On Sequoia 15, choose 1.2.1.

## What you can do

- **Preview an upload.** See which files will be added, replaced, or kept online before you confirm.
- **Choose how to handle existing files.** Skip them, update changed files while keeping newer cloud copies, or overwrite matching paths.
- **Verify transfers.** Check that uploaded files are present on Nextcloud and match the expected sizes.
- **Compare folders.** Get a file-by-file report of matching, missing, and different files. Content comparison can detect changes even when file sizes match.
- **Pause and resume uploads.** Finish the current file, close the app and reopen it to continue a saved upload.
- **Check space and packages.** See the quota reported by Nextcloud and inspect notices about macOS packages, including Lightroom previews.
- **Send from Finder.** Right-click a file or folder and choose **Services → Upload with NextDrop**.
- **Troubleshoot Finder sync.** Check for known Nextcloud File Provider issues and, when needed, manually restart the desktop client and its extension.

## Install and update

Download the `AppleSilicon.zip` file under **Assets** on the release page, extract it, and move `NextDrop.app` to Applications. Quit the app before replacing an older copy. The **Guide** button opens the included Italian or English guide. Both PDFs are also in the [1.6.2 release assets](https://github.com/maxsticca/nextdrop/releases/tag/v1.6.2#assets).

From version 1.2.1, **Check for Updates** selects the newest release compatible with the macOS version on your Mac. Download and install it manually from GitHub.

### First launch on macOS

If macOS says it can’t verify NextDrop, click **Done**. If you downloaded the ZIP from this repository and trust the copy, open **System Settings → Privacy & Security**, find the NextDrop notice, click **Open Anyway**, and confirm. These releases use a local signature and have no Apple notarization. [Apple’s instructions](https://support.apple.com/en-us/102445) · [Istruzioni Apple in italiano](https://support.apple.com/it-it/102445).

#### Credits

Created by **Massimiliano “Maxfe@r” Sticca** · [www.sticca.it](https://www.sticca.it/)

NextDrop uses **[rclone](https://rclone.org/)** as its transfer engine. Copyright © 2012 Nick Craig-Wood. Rclone is distributed under the [MIT License](https://rclone.org/licence/), and the full license notice is included in the app.
