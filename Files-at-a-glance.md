> Diese Seite auf Deutsch: [[Dateien im Überblick|Dateien-im-Ueberblick]]

# Files at a glance

> **In short**
> - Lamella stores everything in one folder on your computer. Every review is a file of its own. These files are **not encrypted**; they are protected only by your Mac (login, FileVault).
> - Encrypted are your private key (in the Mac’s keychain, in the Credential Manager of Windows or in the system keyring under Linux), your backup (`.ortkey`) and everything you exchange (`.ortpkg`, `.ortvotes`, files in the shared folder).
> - Every decision in the log is signed. The signature shows who decided something and that nobody changed it afterwards. It hides nothing.
> - Lamella keeps a technical log without content, names and paths (`diagnostics.log`, can be switched off). It sends usage figures only with your consent, separately for each of the three parts (see [[Privacy|Privacy]]).

This page lists every kind of file Lamella creates or reads: what it is for, how it is structured, what it contains and what of it is encrypted. What goes over the network is described on the page [[Privacy|Privacy]].

## The data folder

On the Mac: `~/Library/Application Support/org.openreviewtool.desktop/`. Under Windows: `%APPDATA%\org.openreviewtool.desktop\`. Under Linux: `~/.local/share/org.openreviewtool.desktop/`. The development build “Lamella Dev” has a folder of its own (`…desktop.dev`) and an entry of its own in the keychain or in the Credential Manager.

| File | What for | Structure | What it contains | Protection |
|---|---|---|---|---|
| `identity.json` | your identity | JSON: ID, name, public key | your name, your ID (a random identifier) | readable |
| private key | signs your decisions | Ed25519 key | your secret key | in the **keychain** of the Mac, in the **Credential Manager** of Windows or in the **Secret Service** under Linux (service `open-review-tool`, for Lamella Dev `open-review-tool-dev`), never as a file |
| AI key | access to your AI service | text | the API key | in the **keychain** or in the **Credential Manager** (account `ai-api-key`), never in the settings |
| `settings.json` | settings of the app | JSON | language, display, keyboard shortcuts, address, model and prompts of the AI, folders for exports and packages, address of the timestamping service | readable |
| `key-access`, `support.json`, `update.json`, `terms.json` | the app’s memos: whether the notice about the keychain was shown, when the question about support comes, which version has already been announced, which version of the terms you agreed to and when | text or JSON | nothing personal | readable |
| `usage.json` | your consents to the three parts of the usage figures | JSON | your answers, as long as you have consented the random number of the installation, and figures still waiting to be sent | readable |
| `diagnostics.log` | technical log to find errors (can be switched off, is cut to the newer half from 400 kB) | text, one line per event with time | names of commands and pages, duration, error messages without paths, file names, addresses, quotations, keys and names | readable |
| `reviews/<ID>.ortreview` | **one review** (with `-wal` and `-shm` as long as it is open) | SQLite database, see below | records with abstracts, all decisions and notes, names of the members | **not encrypted**; every event signed |
| `embeddings.sqlite` | vectors for the semantic relevance ranking | SQLite: model, checksum of title and abstract, vector | no text, but the vectors allow rough conclusions about the content | readable |
| `thesauri/<Name>.sqlite` | loaded standard thesauri (MeSH, AGROVOC, GEMET) | SQLite: terms, labels, definitions, broader and narrower terms | public vocabularies; plus the name of the file if you chose it yourself | readable |
| `beispiele/` | PDFs of the example reviews | PDF | only invented material | readable |
| `uebungen/<ID>/` | practice files of a tutorial: files of hits, search string, PDFs, and for the tutorial for two the practice partner's identity file and return files | RIS, text, PDF, `.ortid`, `.ortvotes` | only invented material | readable; the return files, like any `.ortvotes`, only for you |
| `uebungen/.partner-<ID>/` | the practice partner of the tutorial for two: their key and their copy of the practice review | JSON, SQLite | an invented name, their **private key unencrypted**, the invented records | readable; the key is valid for this practice review only and is deleted with it |
| `erhalten/<ID>/`, `bibliothek/<ID>/` (from 0.6.1) | full texts the owner sent as a file; an unpacked Citavi archive | PDF; Citavi project with attachments | what the PDFs and the project contain | readable |

In addition, the interface stores data in the system’s storage (Mac: `~/Library/WebKit/org.openreviewtool.desktop/`, Windows: `%LOCALAPPDATA%\org.openreviewtool.desktop\`, Linux: in the storage of WebKitGTK under the name of the app): only the detected keyboard layout.

**Deleted reviews** go to the Trash, readable as before, until you empty it.

### What a review file contains

An `.ortreview` is an SQLite database. Any program that can read SQLite can open it.

| Table | Content | Goes to others? |
|---|---|---|
| `event` | The **log**: every decision as an event with type, time (to the second), person (only as an ID), content, hash of the previous event and signature. Cannot be changed or deleted. It contains votes, reasons, notes, consensuses, criteria, searches, forms and values, highlighted passages from full texts (verbatim), the names of imported files and the paths of the full texts relative to the folder. **No names.** | yes, in packages and in the reproduction package |
| `person` | The **names** of the members for their IDs. The only place with names; it can be deleted without breaking the log. | in packages, not in the reproduction package |
| `record` | The records: title, **abstract**, authors, year, journal, DOI, PMID, keywords and all fields of the import file | in packages; in the reproduction package without abstract and without the other fields |
| `import_batch` | Which file was imported when and by whom, with checksum | yes |
| `stage_assignment` | Which records are in which stage | yes |
| `meta` | **Only on this computer:** settings of the review (colour, prompts, archive), folder of the full texts and the shared folder (as a path), memory of the sync via the shared folder, duration of AI requests, for a practice review the tutorial and its state | never |

The events are chained like this: the hash is SHA-256 over the event in a fixed JSON form (RFC 8785), the signature Ed25519 over this hash. Every person has chains of their own per review, one for owner actions and resolution and one per stage for their votes.

## Files for exchange

| File | What for | Structure | Readable | Encrypted |
|---|---|---|---|---|
| `.ortid` | identity file, you send it to the owner | JSON | name, ID, public key | nothing; not secret |
| `.ortkey` | backup of your identity, for a new computer | JSON | name, ID, public key | the **private key**: XSalsa20-Poly1305, key derived from your password with Argon2id (64 MiB, 3 passes). Password at least 10 characters, stored nowhere. Reviews are not included. |
| `.ortpkg` | package from the owner to a member | envelope (JSON) with encrypted content | only the IDs of review, sender and recipient and the kind of file | the **whole content**: packed (gzip) and encrypted as a *sealed box* only for the receiving person (X25519, XSalsa20-Poly1305) |
| `.ortvotes` | return file from a member to the owner | like `.ortpkg` | like `.ortpkg` | like `.ortpkg`, only for the owner |
| `…ortx` in the shared folder | the same automatically via a shared folder | like `.ortpkg`; name `<review>.<from>.<to>.<pkg/votes>.ortx` | IDs in the name and in the envelope; whoever runs the folder sees when something changes | like `.ortpkg` |
| `.ortfiles` (from 0.6.1) | full texts from the owner to members | a readable header line (JSON), then every PDF encrypted individually | IDs of review, sender and recipients, number of files | only the named recipients |

**What a package holds** (decrypted): title of the review, the names of all members, all records with abstracts, the assignment to stages and the log. As long as a stage is blinded, the votes of the others are missing from it.

**What a return file holds:** only your own events and your name, no records.

The encryption does not say who wrote a file; that is shown by the signatures of the events in it. Packages from versions before the shared folder were unencrypted; Lamella still reads them.

If several people lead a review together, each owner gets a return file of their own; their **name is then in the file name**.

## Reproduction package

A folder `reproduktionspaket-<date>/` for a repository such as Zenodo or OSF. Nothing in it is encrypted; it is meant for publishing.

| File | Content |
|---|---|
| `reproduktionspaket.ortpub` | The whole log, signed, plus the records **without abstract** and without the other fields of the import file, **no names**. With a confirmation by the owner that records the state. |
| `metadata.json`, `README.md` | Title, description, licence, registration, number of records and events and the fingerprint of each member’s key |
| Report files | Flow diagram, methods text, search appendix, tables, checklist, glossary and more, depending on what the review contains. The RIS file of the included records is without abstracts here. |

**Pseudonymous does not mean anonymous.** The package names people only by IDs, but contains times, notes, verbatim passages from full texts and the names of the import files. Anyone who knows the team can attribute votes. Read through the notes before publishing. The package can be checked with `ort-verify`, see [[Audit trail|Audit-trail]].

## Exports

Everything you export ends up readable and unsigned where you save it.

| Export | Content you should pay attention to |
|---|---|
| Stage as CSV or JSON | decisions per person; in the CSV the **names of the members are column headers**, the JSON contains notes. While a stage is blinded, there is no export. |
| Form (extraction, appraisal) as CSV or JSON | the values per source |
| Report files | as in the reproduction package, but the RIS file **with abstracts**; the list of retractions with notes |
| Registration as Markdown | your texts for the registration |
| Timestamp `.tst` | the token of the service: a hash and its certificate, nothing of the content |

“Report a bug” only opens a draft in the mail program or a page on GitHub; the app stores and sends nothing in doing so.

## Files Lamella only reads

| File | What remains of it |
|---|---|
| Search results (RIS, BibTeX, PubMed) | all fields in the table `record`; name and checksum of the file in the log |
| Decisions from another program (CSV) | your votes, with the name of the file |
| AI screening from outside (CSV) | result, model and prompt details in the log |
| Full texts (PDF) in the linked folder, in Zotero or (from 0.6.1) in a library of EndNote, Citavi or JabRef linked for the team | only the path in the folder, the Zotero key or the path within the library, plus checksum and size. The PDFs are never changed; they are copied into the full-text folder only at your request. |
| Library of a reference manager (`.enl`, `.ctv6`, `.ctv6archive`, `.bib`) or an export, from 0.6.1 | on your computer: where it is and which file belongs to which record (table `meta`). If the owner links it, additionally in the log: program and file name. A Citavi archive is unpacked into the data folder (`bibliothek/`) until you remove the link. |
| Thesaurus files (MeSH, AGROVOC, GEMET) | the index in the data folder |
| `.ortid`, `.ortkey`, `.ortpkg`, `.ortvotes` | see above |

## What never leaves your device

Settings, folder paths, AI keys, vectors, thesaurus indexes, the memory of the shared folder and the archive flag never enter the log or a package.

## What you should pay attention to

- **Protect your computer.** Review files and deleted reviews in the Trash are readable, with abstracts, names and all decisions. FileVault encrypts the whole disk.
- **Exports and reports are readable.** Pass on a CSV with votes only if the names belong in it.
- **Feel free to send packages by email or cloud.** They are encrypted; only IDs are visible there.
- **Read notes and highlighted passages** before you publish a reproduction package.
- **Keep the backup `.ortkey` separate from the password.** With both, someone can sign in your name.
