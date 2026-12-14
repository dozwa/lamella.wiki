> Diese Seite auf Deutsch: [[Ein Review einrichten|Ein-Review-einrichten]]

# Setting up a review

> **In short**
> - “Create review …” asks only for the title and the review type. After that the **setup assistant** leads through everything else.
> - Every step saves immediately. The assistant can be opened again until the first stage has been opened.
> - The rules of a stage are fixed as soon as it has been opened. Think them over beforehand.

![The setup assistant](images/en/einrichten.png)

## Review types

The type determines which stations the review has and how strict the rules are. Choose according to your question:

| Your question | Type | What that means |
|---|---|---|
| What is there on a topic, and where is research missing? | **JBI Scoping Review** | An overview of a field of research. Two of you select, you collect what the sources investigate, and you do not appraise their quality. |
| Does something work, and how strong is the evidence? | **Systematic review** | A narrowly framed question, answered strictly: everything in duplicate and blinded, plus an appraisal of how reliable each study is. |
| What do the existing reviews say together? | **Umbrella review (JBI)** | Your sources are reviews themselves. The app shows where they count the same studies. |
| How do people experience something? | **Qualitative evidence synthesis (JBI)** | You collect findings from interviews and other qualitative studies, each with a quotation as evidence, and summarise them. |
| I need a robust answer quickly. | **Rapid Review** | First two people practise together until they agree; after that one decides, and a second verifies the exclusions. |
| Where does the field stand right now? | **State-of-the-art review** | One person is enough, nothing is blocked. Good for the introduction of a thesis or for teaching. |
| I just want to try things out first. | **Free workflow** | No requirements, only screening, no forms. |

For specialists, the guideline each type follows:

| Template | Follows |
|---|---|
| JBI Scoping Review | JBI Manual, report according to PRISMA-ScR |
| Systematic review | Cochrane Handbook without meta-analysis, risk-of-bias assessment, PRISMA 2020 |
| Umbrella review (JBI) | JBI Manual, overlap of the primary studies (CCA), PRIOR checklist |
| Qualitative evidence synthesis (JBI) | JBI Manual, question according to PICo, meta-aggregation, ENTREQ checklist |
| Rapid Review | Cochrane Rapid Reviews (2024): pilot in duplicate until kappa 0.8, after that one person with verification |
| State-of-the-art review | one vote, no checks |
| Free workflow | no requirements, nothing is blocked |

When you create a review, every type says in everyday language when it fits. If you do not know, **“Which type fits?”** suggests one through a question (“What do you want to find out?”).

## The steps of the assistant

1. **Workflow.** The stations of the template, first as an overview. **“Looks good (recommended)”** takes them over; with **“Adjust …”** you can leave out stations, rename them and adjust their checks (gates). A station with a gate locks all later ones until the check passes. The assistant only offers checks whose tool the template has.
2. **Rules.** Per station: decision rule (unanimous, liberal, one person with verification), votes per record, blinding, conflict rule (discussion, third person), whether “Maybe” is allowed, whether an exclusion reason is required. What the station itself fixes (such as the primary reason for the full text) is shown as “fixed by the station” and cannot be changed. Verification set and AI second vote appear only where the decision rule uses them (“One vote, a second person verifies”). If you vote alone, the rules are collapsed (“Show rules”).
3. **Team.** Add members through their identity files and assign roles. See [[Working in a team|Working-in-a-team]].
4. **Criteria.** Inclusion and exclusion criteria with a code (I1, E1 …), following the scheme of the template (such as Population, Concept, Context). The codes of the exclusion criteria are later the exclusion reasons. A new criterion is placed after the last one of its kind. If you go to “Next” with unsaved criteria, the assistant asks.
5. **Subsets** (optional). Split a stage into parts and assign people.
6. **Reference manager** (optional, from version 0.6.1). Choose the program with which you manage the literature (Zotero, EndNote, Citavi, JabRef, another one or none), link the library and set the folder for full texts. The PDFs usually only come in after the screening of title and abstract; if the library is linked, Lamella then finds them without a new export. “Take over records” fetches title, abstract and the other details of all records into the review straight away. See [[Full texts|Full-texts]].
7. **Search and import.** See [[Search, import and duplicates|Search-import-and-duplicates]]. Once the hits have been read in, **“Open the first stage”** leads directly to the first stage.
8. **Forms.** Extraction form and appraisal instruments. See [[Extraction and appraisal|Extraction-and-appraisal]].
9. **Overview.** Shows what is still missing.

## Working alone

You can also run a review without a team: you are then the Owner and the only person who votes.

- **Type:** “State-of-the-art review” is made for this. The other types are meant for two votes per record; their checks, such as the agreement in the pilot, presuppose a team.
- **What drops out:** conflicts, resolution, blinding and agreement. The page of a stage hides them, the rules in the assistant are collapsed (“Show rules”).
- **What stays:** everything else, from the import to the report. The methods text names as a limitation that only one person selected.
- **A team later:** if you add members later, the rules take effect as soon as they vote.

## Criteria and keywords

![The criteria editor](images/en/kriterien.png)

The criteria include keywords, which the app highlights in the title and abstract: green for inclusion, red for exclusion. A new wording of the criteria is a new version. A stage always shows and checks the version with which it was opened.

## Terms

![The glossary](images/en/begriffe.png)

The area **Terms** is the thesaurus and glossary of the review. If a keyword names a term, its synonyms and narrower terms are highlighted too. “From thesaurus” takes over terms from MeSH, AGROVOC or your own SKOS file; for this the app loads the thesaurus onto your Mac once.

## The area “Workflow”

![The workflow of a review with its stations](images/en/ablauf.png)

After setting up, “Workflow” is the start page of the review. Every station shows its state (locked, open, running, completed) and its checks. Here you open stages and further rounds.

At the top is **“Next: …”**. A click leads to the open round (“Continue screening”, “Continue working”) or to the station whose turn is next.

- **Changing rules later:** The table of the rules is at the bottom of this page. A change publishes a new version of the workflow with a note and appears in the report as a deviation if the protocol has already been registered. If the Owner has changed the threshold or rule of a station, the text of the station says what applies now.
- **Overriding a gate:** With **“Override …”** (on the right at the station) the Owner can pass over a check that has not passed, giving a reason. This too appears in the report.

## Renaming and deleting

In the review under **Settings**: the title applies to everyone as soon as they have read in the next package. Deleting moves the file to the Mac's Trash; from there it can be moved back. Only your copy is deleted.

## Archiving

From version 0.5.1. A review that you no longer need every day, such as a completed one, you put in the archive: in the review under **Settings** → **Archive** → **“Archive”**. It then disappears from the list of reviews in the sidebar and on the start page.

- **Where it is then:** At the end of the list of reviews there is **“Archive”** with the number of archived reviews. The page shows each one with its state and your role.
- **Continuing to use it:** A click on the title opens the review as usual; you can continue working in it, read in packages and save reports. At the top there is then a notice that it is in the archive.
- **Reactivating:** On the page “Archive”, in the notice at the top of the review, or under **Settings** → **Archive** with **“Reactivate”**. The review is then in the list again.
- **Deleting:** On the page “Archive” with **“Delete …”**, exactly as described under “Renaming and deleting”.

Archiving changes nothing in the review itself: nothing goes into the log and nothing into a package. The archive applies only to your computer; for the other members the review stays where it is.
