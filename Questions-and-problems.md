> Diese Seite auf Deutsch: [[Fragen und Fehler|Fragen-und-Fehler]]

# Questions and problems

## Frequent questions

**Windows warns: “Windows protected your PC”.**
The installer is not signed by Microsoft. Choose “More info”, then “Run anyway”. It comes from the project’s releases page; after that the app checks updates itself with its built-in signature.

**macOS says the app cannot be opened.**
Since version 0.4.0 the app is signed and notarised. With an older version you allow it under System Settings → Privacy & Security → “Open Anyway”.

**Does Lamella run on my Intel Mac?**
Up to version 0.4.1. Newer versions exist only for Apple Silicon (M1 and newer).

**macOS asks for my password.**
The app reads your key from the keychain. With “Always Allow”, macOS does not ask again.

**A station is locked.**
An earlier station has not yet passed its check. Under “Workflow”, the locked station says what it is waiting for.

**I cannot see the others’ votes.**
The stage is blinded. The owner unblinds it when everyone is finished; after that you need a new package or a sync.

**My votes do not reach the owner.**
You have to save a return file and send it, or sync in the shared folder. The owner has to import it.

**My work “does not count”.**
Your votes or form values reached the owner only after the owner had closed the stage. You learn this with the next package in the “Exchange” area.

**Events were rejected on import.**
The report after the import names the reason for each event. Frequent ones: the stage was already closed, or an earlier event of the same person is missing. In the second case a new, complete return file helps. If a timestamp lies more than 24 hours in the future, a clock is wrong; the file can be imported again later.

**Can I work on two computers?**
Not at the same time under the same identity. For a move: back up the identity, restore it on the new computer, copy the data folder, stop using the old one. This also works from a Mac to a Windows computer and back.

**Can I delete a decision?**
No. You can replace it with a new one as long as the stage is open. The earlier one stays in the log.

**Is there Lamella for Windows or Linux?**
For Windows from version 0.5.2 (64 bit, installer on the releases page), for Linux from version 0.6.0 (x64, as an AppImage and as a package for Debian and Ubuntu). The verification tool exists for all three systems. In a team, each person can use their own system; the exchange files are the same.

**Does Lamella compute a meta-analysis?**
No. You export the extracted values as CSV and continue in R or another program.

## Limits

- The app is an early version.
- It does not search databases itself.
- It writes nothing to Zotero.
- The app checks for and installs updates itself (see [[Installing and first start|Installing-and-first-start]]); it supports an Intel Mac only up to version 0.4.1.

## Reporting a bug

**“Report a bug”** in the sidebar asks a few questions and then opens a draft in the mail program or a filled-in issue on GitHub. It is sent only there, by you. The report contains what you write, the version of the app and of macOS and the page you were on, without identifiers of reviews.

Do not attach review files to a public issue: they contain names and decisions.

Directly: [Issues on GitHub](https://github.com/dozwa/lamella/issues)
