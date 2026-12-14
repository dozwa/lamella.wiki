> Diese Seite auf Deutsch: [[Datenschutz|Datenschutz]]

# Privacy

> **In short**
> - Lamella has no server and no account. Your reviews stay on your computer.
> - At the first start you agree to the [terms of use](https://github.com/dozwa/lamella/blob/main/docs/TERMS.md); if they or the privacy statement change, the app asks again. This is no consent to usage figures.
> - The developers receive something from the app only if you consent, separately for each of the **three parts of the usage figures** (see below): a sign of use at start, the figures of a session, which functions are used. All of it encrypted, never anything from your reviews. Without consent they get nothing.
> - The **technical log** stays on your computer until you attach it to a bug report yourself.
> - Otherwise, by itself the app only checks for updates (can be switched off). Every other request happens only once you trigger the function or have set up the service.

The binding version is the [privacy statement](https://github.com/dozwa/lamella/blob/main/docs/PRIVACY.md) in the repository (the German version, [DATENSCHUTZ.md](https://github.com/dozwa/lamella/blob/main/docs/DATENSCHUTZ.md), is the authoritative one). This page summarises it. Which files Lamella creates and what of them is encrypted is described under [[Files at a glance|Files-at-a-glance]].

## What goes where

| Function | What is sent | To whom |
|---|---|---|
| AI suggestion in screening | title and research question of the review, criteria, terms, title and abstract of the record | the service you entered |
| AI suggestion for extraction | in addition the fields of the form and the text of the full text | the same service |
| Relevance ranking “AI prior knowledge”: “Have them rated” (owner only) | as for the AI suggestion in screening, for every record of the stage | the same service |
| Relevance ranking “semantic”: “Compute” | title and abstract of every record of the stage, the name of the model | the same service |
| Check for retractions | the DOIs of the checked records | Crossref |
| Importing a registration | the identifier of the registration | OSF |
| Timestamps | a hash value | the service you entered |
| Loading a thesaurus | nothing but the request for the file | NLM (MeSH) or FAO (AGROVOC) |
| Check for updates (at every start, can be switched off under Settings → “About Lamella”) | nothing but the request for a file; no version, no identifier | GitHub |
| Installing an update | nothing but the request for the file of the new version | GitHub |
| Sign of use at start (only with consent, Settings → “About Lamella” → “Usage figures”) | a random number of the installation, the version of the app, the kind of system; encrypted | the developers’ server (`usage-lamella.dorianzwanzig.de`) |
| Figures of a session, when closing (separate consent) | in addition: minutes, number of AI requests by kind of provider and model, number of reviews opened and of decisions; encrypted | the same server |
| Functions used, when closing (separate consent) | in addition: how often each function was used, under fixed names such as `tab:criteria`; encrypted | the same server |
| Zotero | requests to Zotero on your own computer | nobody outside |

With an AI on your own computer, nothing leaves your computer here either.

## What you pass on yourselves

- **Packages and return files** contain records, decisions and the names of the members.
- **Files in the shared folder** are each encrypted for one person. Whoever runs the folder sees that and when files are exchanged.
- **The reproduction package** contains no names and no abstracts, but pseudonymous identifiers.
- **A bug report with the log** contains, if you tick it, the last 30 minutes of the technical log. You see it beforehand and send it yourself.

## Pages in the browser

“Report a bug”, “User guide”, “Star on GitHub” and “Buy a coffee” open a page in the browser or a draft in the mail program. The app sends nothing in doing so. An issue on GitHub is public.

## Usage figures

Once, the app asks on the overview whether it may send figures, separately for each of the three parts. Nothing is ticked in advance; a no changes nothing about what the app can do. Anyone who has already been asked about the sign of use alone is asked once again. A development version never sends.

1. **Sign of use at start:** a random number that is created on your computer when you first consent (not derived from your name or your computer), the version of the app and the kind of system, for instance “macos aarch64”.
2. **Figures of a session,** when closing: how long the app was open, how many AI requests went to which kind of provider (“openai”, “local” …) and which model (never the address), how many reviews were opened and how many decisions were taken, as numbers.
3. **Functions used,** when closing: how often each function was used, under names from a fixed list in the app (for instance `tab:criteria`, `look:focus`, `did:voteCast`). Not when, not in which order, not in which review.

- **Never sent:** names, email addresses, titles, abstracts, criteria, notes, individual decisions, full texts, file names, paths, identifiers of reviews, API keys.
- **Viewing:** the app shows exactly the messages as they would be sent under Settings → “About Lamella” → “Usage figures”.
- **Encrypted:** the app encrypts every message for the developers’ server before it leaves your computer. On the way it passes through Cloudflare’s network, which cannot read the content but, as with any request, does see your internet address and the time.
- **Stored:** only the message and the day, on a Hetzner server in Germany, for 365 days; backup copies up to 14 days longer. Your internet address is not stored. Because an installation can be recognised by its number, the data are pseudonymous, not anonymous.
- **Changing:** Settings → “About Lamella” → “Usage figures” → “Change …”, for each part individually. If you withdraw all three, the number is deleted from your computer.
- **Having it deleted:** write the number of the installation to the address in the [privacy statement](https://github.com/dozwa/lamella/blob/main/docs/PRIVACY.md); the data are deleted immediately and have also disappeared from the backup copies after 14 days at the latest.

## Technical log

So that an error can be found, Lamella records in the file `diagnostics.log` in the data folder which commands and pages were used, how long they took and which error message came. The app takes out paths, file names, addresses, everything in quotation marks and everything that looks like a key before it writes; titles, abstracts, decisions and names do not go in.

- **It stays on your computer.** In “Report a bug” you can view the last 30 minutes and attach them, or save them as a file and attach it to an email yourself.
- **Switching off and deleting:** Settings → “About Lamella” → “Keep a technical log” and “Delete log”.
