> Diese Seite auf Deutsch: [[Installieren und erster Start|Installieren-und-erster-Start]]

# Installing and first start

> **In short**
> - Lamella runs on the Mac with Apple Silicon (M1 and newer), macOS 11 or newer, from version 0.5.2 on Windows 10 and 11 (64-bit) and from version 0.6.0 on Linux (x64).
> - At the first start you create your **identity**: a name and a key with which the app signs your decisions.
> - Back up the identity straight away. Without it you cannot continue working in your reviews.

## Installing

**Mac:** Download the disk image from the [releases page](https://github.com/dozwa/lamella/releases) and drag the app into the “Applications” folder. Since version 0.4.0 the app has been signed and notarised; macOS opens it without a detour.

**Intel Macs:** From version 0.5.0 Lamella is only available for Apple Silicon, because Intel Macs cannot be tested in the project. On an Intel Mac you stay with version 0.4.1.

**Windows** (from version 0.5.2): Download `Lamella_<Version>_x64-setup.exe` from the [releases page](https://github.com/dozwa/lamella/releases) and start the file. The installer sets Lamella up only for you, in your user profile; you do not need administrator rights. Because the installer is not signed by Microsoft, Windows warns at the start with “Windows protected your PC”. Choose **“More info”** and then **“Run anyway”**. Lamella can be removed like any program under Settings → Apps; your reviews are kept as long as you do not expressly have the app's data deleted as well.

**Linux** (from version 0.6.0, x64): There are two forms on the [releases page](https://github.com/dozwa/lamella/releases).

- **AppImage** (`Lamella_<Version>_x64.AppImage`) runs without installation: make the file executable (`chmod +x Lamella_*.AppImage` or in the file's properties) and start it. Only the AppImage updates itself. If FUSE is missing on newer Ubuntu versions, `sudo apt install libfuse2` helps (Ubuntu 24.04: `libfuse2t64`).
- **Package for Debian and Ubuntu** (`lamella_<Version>_amd64.deb`): `sudo apt install ./lamella_<Version>_amd64.deb`. You install a new version in the same way; the app tells you when there is one.

Lamella keeps the private key in the system keyring (Secret Service, such as GNOME Keyring or KWallet); it must be running. The Linux version is new and has so far only been built in the automatic checks, not yet tried by hand on many systems. If something does not work, please report it with **“Report a bug”**.

Version 0.3.0 is still called “Open Review Tool” on the releases page and in the Finder. This is the same app under its former name; your data are kept when you change to a newer version.

## Updates

At start, Lamella checks whether there is a newer version, shows what has changed, and installs it on request with **“Install and restart”**. On Windows the installer of the new version runs briefly for this; on Linux only the AppImage replaces itself, the package for Debian and Ubuntu you install anew. The check is only a fetch of one file from GitHub; it can be switched off under **Settings → “About Lamella”** (“Check for updates at start”), where **“Check now”** also checks by hand.

## Creating the identity

At the first start the app asks for your name and explains in one sentence what the key is for; details are behind “More”. It generates a key pair for this:

- The **private key** is stored on the Mac in the keychain under “open-review-tool”. After an update, macOS may ask once for your password; with “Always Allow” it does not ask again. On Windows it is stored in the **Credential Manager** under “open-review-tool”.
- The **public key** and your name are in your **identity file** (`.ortid`). You give this file to the Owner of a review so that they can add you.

In a review the log holds only a pseudonymous identifier. Your name is kept separately from it and is missing from everything that is published.

## Backing up the identity

**Settings → Identity → “Back up identity”** writes a file (`.ortkey`) that contains your key encrypted with a password. Keep the file and the password in separate places. The app stores the password nowhere; without it the backup is worthless.

On a new computer you choose “I already have an identity” at the first start and restore it from the backup.

> **One identity, one computer.** Do not work on two computers at the same time under the same identity. Otherwise the chains of your decisions fork, and when they are merged a part is rejected.

## Trying things out first

On the start page there is the area **“Getting started”**: “Create examples …”, “Guided tour in the user guide” (opens [[First steps|First-steps]]) and the keys for screening. As long as you have no review of your own, it is at the very top.

**“Create examples …”** creates ready-made example reviews in different states: freshly set up, in the middle of screening, in the pilot, at the full texts, with a finished report, and one for trying out together. Records and team members are invented. An example can be deleted again like any review (in the review under “Settings”).

Which example is good for what, and what you can try out in it, is shown by the guided tour [[First steps|First-steps]].

Under **“Your reviews”** every review shows its state: how many stations are done and what is next.

## Where the data are

| What | Where |
|---|---|
| Reviews (one file per review) | Mac: `~/Library/Application Support/org.openreviewtool.desktop/reviews/`<br>Windows: `%APPDATA%\org.openreviewtool.desktop\reviews\`<br>Linux: `~/.local/share/org.openreviewtool.desktop/reviews/` |
| Settings | `settings.json` in the same folder |
| private key, API key of the AI | Mac: keychain<br>Windows: Credential Manager<br>Linux: system keyring (Secret Service) |

Under **Settings → Storage locations**, “Show in Finder” (Windows: “Show in Explorer”, Linux: “Show in file manager”) shows the folder.

For a backup, a copy of this folder is enough, together with the backup of the identity. Do not put the folder in a cloud: a sync service can damage the files. What is passed on are packages, never the review files themselves.

## Language and appearance

Under **Settings** (on the Mac also ⌘,, on Windows and Linux through the sidebar) you choose the language (German, English), light or dark appearance, text size, density and the keyboard shortcuts. A review can override individual values; this is there under “Settings”.
