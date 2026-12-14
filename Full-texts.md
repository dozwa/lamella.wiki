> Diese Seite auf Deutsch: [[Volltexte|Volltexte]]

# Full texts

> **In short**
> - Full texts stay where they are: in a **folder** on your computer or in your **reference manager**. The app reads them and never changes them.
> - From version 0.6.1 Lamella reads, besides Zotero, also EndNote, Citavi and JabRef directly, and an export from any other program. **Only Zotero has been tried and tested so far;** EndNote, Citavi and JabRef are marked as experimental.
> - Every record gets a status: retrieved, not retrievable or open.
> - Full-text screening only opens once no record is open any more. The owner can release it earlier with a reason.
> - If the PDFs are in a Zotero group, every member needs the group in their own Zotero. Without a shared library the owner hands out the full texts as a file.

![The Full texts area](images/en/volltexte.png)

## Who needs a full text

All records that were included after title and abstract. The numbers at the top show how many are retrieved, not retrievable and open.

## From a folder

1. **“Choose folder”** links a folder with PDFs. Where it lies applies to this computer only and is not in the log; every member links their own. If the folder is missing on your Mac, the PDF reader in screening, in extraction and in the “Full texts” area also shows the “Choose folder” button.
2. **“Search the folder”** suggests matching files for each record (by DOI, author, year, title in the file name). You confirm every assignment.
3. The app remembers the checksum of the file. **“Check files”** shows whether a file is missing or has changed.

## From the reference manager (from version 0.6.1)

The **“Reference manager”** group applies to every program. **“Link …”** opens a dialog: choose the program, read the notes, link. **“Find files”** then reads everything linked anew and suggests the files for the open records; you confirm every assignment. If PDFs are added later, you simply search again. It is best to link the reference manager already during setup, in the “Reference manager” step (see [[Setting up a review|Setting-up-a-review]]).

| Program | What you choose | To note |
|---|---|---|
| **Zotero** | library or collection, through Zotero's local API | Zotero must be running. Only the owner can link. |
| **EndNote** (experimental) | the library `.enl` (on the Mac also `.enlp`); the `.Data` folder must lie next to it | From EndNote X9.3. **Close EndNote** as long as Lamella is reading. Older libraries and `.enlx`: export as XML in EndNote and choose via “Other program”. |
| **Citavi** 6 and 7 (experimental) | the project `.ctv6`; the attachments lie next to it in “Citavi Attachments” | On Mac and Linux and for cloud projects: in Citavi create an archive `.ctv6archive` via File → This project → “Create archive copy” and choose that. An archive is the state of one day; after new PDFs you create a new one. |
| **JabRef** (experimental) | the library `.bib` | Lamella looks for the files in the folders that JabRef records in the library, and next to the file. |
| **Other program** | an export as RIS, BibTeX or EndNote XML, with attachments or file paths | Mendeley, Paperpile, Papers and RefWorks name no usable paths in the export: put the PDFs into the folder and use “Search the folder”. |

“Experimental” means: reading directly has been checked against reconstructed files and a few open examples, not yet against real libraries with PDFs. Check the suggestions before you confirm them, and report what is wrong through “Report a bug”.

**Where the PDF lies afterwards** depends on who linked:

- **The owner links EndNote, Citavi or JabRef:** The library then applies to the team, like a Zotero library. The PDFs stay in the library. The log holds the program, the file name of the library, for each full text the path within the library and the checksum, but no path of your computer. Every member links their own copy of the same library and reads the full texts straight from it; a different file under the same name shows up through the checksum.
- **Otherwise** (a member links for themselves, or it is an export): If the file lies in the linked folder, it is assigned there. If it lies elsewhere, **“Copy into the full-text folder and assign”** copies it in, as “Author - Year - Title.pdf”. The original stays untouched.

Anyone still using version 0.6.0 can only read in a review with a library linked for the team in this way after the update.

The **records** themselves can also be taken over from the linked reference manager, see [[Search, import and duplicates|Search-import-and-duplicates]].

### Zotero

“Link …” (up to version 0.6.0 “Choose library” in a separate “Zotero” group) reads through Zotero's local API (from version 7; switch it on in the Zotero settings under “Advanced”). The app matches records and their PDF attachments. It writes nothing to Zotero.

Which library is linked and which attachment belongs to which record is in the log and comes to the others with every package. The PDFs themselves do not travel along.

### In a team: full texts from a Zotero group

If the PDFs are in a **group library** of Zotero, Lamella reads from each member's own Zotero. You manage the group itself in Zotero, not in Lamella. The Zotero help explains this in detail: [Groups](https://www.zotero.org/support/groups), [Syncing](https://www.zotero.org/support/sync), [Storage](https://www.zotero.org/support/storage).

#### For the owner

1. **Create the group:** in Zotero via File → New Library → “New Group…” or on zotero.org via [“Create a New Group”](https://www.zotero.org/groups/new). A **private** group suits a review: only members see it.
2. **Set the permissions** in the [settings of the group](https://www.zotero.org/support/groups#library_settings): who may read and edit the library and who may edit files. Reading is enough for screening; anyone who helps with retrieving needs write permissions.
3. **Invite members** via “Members Settings” of the group. Every member needs their own Zotero account.
4. **Plan for storage:** The PDFs of a group count towards the storage of the person who owns the group. 300 MB are free; many full texts usually need a [larger storage plan](https://www.zotero.org/storage). WebDAV does not sync group libraries.
5. **File the PDFs,** ideally in a separate collection for the review (such as “Full-text screening”), each as an attachment to the matching record.
6. **Link in Lamella:** Under “Full texts”, choose the group and the collection with “Choose library”, check the suggestions and confirm. Link and assignment come to the members with the next package.

If PDFs are added later (interlibrary loan), you file them in the same collection, assign them in Lamella and send a new package. If you replace a PDF that is already assigned, assign it anew: Lamella recognises the changed file by its checksum.

#### For members

Set up once:

1. Install **Zotero** (version 7 or newer, so also the current one) and sign in with your Zotero account (Settings → Sync).
2. **Join the group:** The owner invites you to the group on zotero.org; accept the invitation. After the next sync the group appears on the left in Zotero.
3. **Have the files downloaded:** Under Settings → Sync → file syncing for groups, choose “Download files: **at sync time**”. With “as needed”, a PDF is only on your Mac once you have opened it in Zotero; otherwise Lamella reports “Zotero has no local file for this attachment.”
4. **Switch on the API:** Settings → Advanced → “Allow other applications on this computer to communicate with Zotero”.
5. **Leave Zotero open** as long as you read full texts in Lamella.

After that you open the owner's package as usual; in full-text screening the PDF is next to the record. You do not have to link anything in Lamella.

Lamella compares every file with the checksum that was stored when it was assigned. If someone has replaced the PDF in Zotero, the app shows this instead of opening a different version. The owner then assigns the new file anew and sends a new package.

Only members of the group get at the PDFs. Anyone working without Zotero gets the files another way: through a shared folder or as a file from the owner (see below).

## Share with the team (from version 0.6.1)

Without a shared library and without a shared folder, the owner packs the retrieved full texts into **one encrypted file** (`.ortfiles`):

1. **Owner:** group “Share with the team” → choose recipients (or all) → **“Create file …”**. “Only those not sent yet” packs only what has been added since the last file.
2. Pass the file on by any route. Only those named as recipients can open it.
3. **Member:** first read in the current package, then **“Read in file …”**. Lamella checks every PDF against the checksum in the log and puts it into the app's data folder. After that you need neither folder nor reference manager.

Whether you may share full texts in the team depends on licence and country; the responsibility lies with you. Lamella sends nothing by itself.

## Not retrievable

A record without a full text gets the status “not retrievable” with a reason. It appears in the flow diagram under “not retrievable”.

## Reading and highlighting in the full text

In full-text screening and during extraction the PDF is next to the record.

- **Highlighting:** select text, choose a colour or “Comment” for a note on it. The highlight is in the log, not in the PDF.
- **Reusing:** Next to the colours are “Copy” and, during extraction, “Take over into “Field”” together with a selection of all text fields of the form. This works directly with the selection, without highlighting it first; text taken over is highlighted at the same time. See [[Extraction and appraisal|Extraction-and-appraisal]].
- **Visibility:** You always see your own highlights. Those of the others only once the stage is unblinded.
- **Terms:** Keywords and terms of the review are also highlighted in the full text.
- **New file:** If a different file is assigned to a record, old highlights are kept and are marked as outdated.

## Full texts found later

If full texts are still missing, for instance from interlibrary loan, screening does not have to wait:

1. The owner releases the station: under “Workflow”, at “Retrieve full texts”, **“Override …”** with a reason. The release is in the list of deviations with reason and date.
2. The first round of full-text screening gets all records whose full text is already there.
3. Once the remaining full texts are there and the first round is closed, the owner opens a **follow-up round**. It gets only the records that were in no earlier round.

The methods text names both rounds.
