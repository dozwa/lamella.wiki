> Diese Seite auf Deutsch: [[Im Team arbeiten|Im-Team-arbeiten]]

# Working in a team

> **In short**
> - There is no server. Every person has their own copy of the review; the state travels as a file.
> - The Owner distributes **packages**, the members send **return files** back.
> - With a **shared folder** both happen on their own.
> - Blinding does not depend on the interface: what a person must not see is not in their file.

## Adding members

![The Members area](images/en/mitglieder.png)

1. Every person saves their **identity file** (`.ortid`): on the overview or in the settings.
2. They send the file to the Owner.
3. The Owner chooses the file and a role in the **Members** area.

Next to each member is the fingerprint of their key. Compare it once by another route (on the phone, in conversation); then it is certain that the file comes from the right person.

## As a member: the short route

You have been invited to a review and only want to take part? You need no more than these steps:

1. **Install the app and create an identity** ([[Installing and first start|Installing-and-first-start]]).
2. **Send the identity file:** save it on the start page or under Settings and send it to the Owner (mail, chat). It contains your name and your public key, nothing secret.
3. **Import the package:** The Owner sends you a package (`.ortpkg`) or tells you which shared folder to link. **“Import package”** turns it into the review on your Mac.
4. **Work:** In the review, **“Next”** in the **Workflow** area leads to your open work. How screening works is described under [[Screening|Screening-records]].
5. **Send back:** Save a **return file** in the **Exchange** area and send it to the Owner. With a shared folder **“Sync”** is enough; often this happens on its own.
6. **Repeat:** When the Owner opens a new round or unblinds, you receive a new package. Import it as you did the first time.

To practise before it gets serious: [[First steps|First-steps]].

## Exchanging by hand

![The Exchange area](images/en/austausch.png)

| File | Who creates it | Content |
|---|---|---|
| Package (`.ortpkg`) | the Owner, one per member | the state of the review for this person |
| Return file (`.ortvotes`) | every member | their own signed decisions |

The cycle:

1. The Owner saves a package for each member and sends it (mail, chat, USB stick).
2. The member imports it with **“Import package”**. The first time, this creates the review.
3. The member works and saves a **return file**.
4. The Owner imports the return files, unblinds, resolves, closes and distributes new packages.

Importing the same file twice changes nothing.

## Shared folder

Instead of sending files by hand, every member links the same folder of a sync service or drive (Nextcloud, Seafile, university drive) in the **Exchange** area.

- **“Sync”** reads in what is new for you in the folder and writes your state there. This happens on its own when you open the review, when you open the screening page (before voting) and after every step by the Owner that the team needs to know about: opening a round, unblinding, closing, new rules, new form.
- Without a linked folder the app reminds the Owner after such steps: “Send the members a new package under “Exchange”.”
- Every file (`.ortx`) is encrypted for exactly one person. The folder may belong to the whole team without the blinding suffering.
- A new member reads in their `.ortx` file from the folder once and is then in the review and linked to the folder.
- The app reports a half-synchronised file as “not readable yet” and tries again at the next sync.

> **The review file itself does not belong in the folder.** Only the exchange files that the app puts there go into the folder.

## Blinding

As long as a stage is blinded, a package contains only the own votes of the person who receives it. The Owner sees how many votes each person has cast, but not who voted how on which record. Only **“Unblind”** makes the votes visible; after that, conflicts can be resolved. No follow-up stage can be opened from a blinded stage, because its records would reveal the inclusions.

## When something is rejected

On import the app checks every decision: signature, unbroken chain, rights of the person, rules of the stage. Whatever does not fit is rejected individually and named with the reason, for instance a vote in a stage that is already closed. A file with a wrong signature or from an unknown person is rejected as a whole.

Also rejected are a role assignment by someone who was not Owner or Admin at that point, and an event whose timestamp lies more than 24 hours in the future or before the previous event of the same person, for instance because a clock is wrong. Such an event is not stored; the file can be imported again later. Versions older than 0.6.3 do not check this yet, so everyone in the team should update.

If your vote or a form value reaches the Owner only after they have closed the stage, you learn of it with the next package: “In “…”, your work on … arrived only after the stage was closed and does not count.” Such notes and rejections stay in the **Exchange** area until someone chooses **“Seen”**, and after that they do not reappear at every sync.

If a file is meant for someone else, the message says for whom, and what your own file in the folder is called.
