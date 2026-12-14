> Diese Seite auf Deutsch: [[Glossar|Glossar]]

# Glossary

> **In short**
> - Here every term of the app is given in one or two sentences, with a pointer to the page that explains it in more detail.
> - Technical terms of the method (PRISMA, PICo, kappa …) are given here only as far as you need them to use the app. The method itself is explained by the app under **“?”** and in the **Guideline** area.
> - There is also the **Terms** area in a review; it is something different: there you maintain the technical terms of your topic (see below).

## The review and its workflow

- **Review:** Your project in Lamella: a file on your computer with all records and decisions. Every person in the team has their own copy. Note: in an umbrella review the sources are also called “reviews”.
- **Review type, template:** Determines on creation which stations the review has and which rules apply (for instance JBI Scoping Review or Rapid Review). Which one fits: [[Setting up a review|Setting-up-a-review]].
- **Setup assistant:** Leads step by step, after creation, through workflow, rules, team, criteria, search and forms. It can be reopened until the first stage is open.
- **Workflow:** The start page of a review: all stations from left to right with their state, and above them “Next”.
- **Station:** A step of the workflow, for instance “Pilot”, “Title/abstract”, “Full text” or “Report”. The template prescribes the stations. States: locked, open, running, completed.
- **Stage:** The concrete round of work at a station, with fixed records, people and rules. The Owner opens a stage; after that its rules are fixed. In the sidebar the stages are indented under “Workflow”.
- **Round:** A station can have several stages one after another, counted as round 1, 2 …: for instance a second pilot after sharpened criteria or a round for records found later.
- **Check, gate:** A condition at a station, for instance “at least 75% agreement” or “Search documented”. Until it is met, all later stations are locked. The Owner can override it with a reason; this is in the report.
- **Pilot:** A small sample on which the team practises before all records have their turn. Its gate checks whether everyone understands the criteria in the same way. See [Screening](Screening-records#pilot).
- **Closing:** The Owner ends a stage. In doing so the app evaluates the gate. After that nothing more can be resolved, and whatever still arrives does not count.

## Records and sources

- **Record:** A bibliographic reference from the import: title, authors, abstract and so on. A template can use a different word for it.
- **Import:** Reading in the hits of a search from a file (RIS, BibTeX, PubMed). See [[Search, import and duplicates|Search-import-and-duplicates]].
- **Duplicate:** The same record several times, for instance from two databases. The app recognises exactly identical ones on import; it suggests similar ones as a pair, and someone decides.
- **Source, study, bundling:** Several records can belong to one study (article, protocol, conference contribution). When **bundling**, the Owner combines them; then the study counts once. See [[Extraction and appraisal|Extraction-and-appraisal]].
- **Full text:** The PDF for a record. It is in a folder on your computer or in Zotero, never in the review file. See [[Full texts|Full-texts]].

## Deciding

- **Screening:** Going through the records against the criteria, first by title and abstract, then in the full text.
- **Criteria:** The inclusion and exclusion criteria with a code (I1, E1 …). The codes of the exclusion criteria are the exclusion reasons.
- **Keywords:** Words for the criteria that the app highlights in the text: green for inclusion, red for exclusion.
- **Vote:** Your decision on a record: **Include** (key I), **Exclude** (E) or **Maybe** (M). It is saved immediately. A new vote replaces the old one as long as the stage is open.
- **Exclusion reason, primary reason:** Why a record does not fit, chosen with the digits 1 to 9. Where the stage requires it (mostly at full text), every exclusion needs exactly one primary reason.
- **Undecidable:** With “For discussion” you mark a record that you cannot decide, for instance because the abstract is missing.
- **Decision rule:** How the votes become a decision: **unanimous** (all the same, otherwise a conflict), **liberal** (one Include is enough) or **one person with verification** (one decides, a second checks a part). See [Screening](Screening-records#decision-rules).
- **Conflict:** The votes on a record differ. A conflict must be resolved before the stage closes.
- **Consensus, resolution:** The recorded outcome of a conflict. Who records it is set by the **conflict rule**: a person who has voted (discussion), or a third who has not voted.
- **Agreement:** How often the team decided the same, in percent and as measures such as Cohen's kappa. See [[Understanding the measures|Understanding-the-measures]].
- **Blinding, unblinding:** As long as a stage is blinded, every person sees only their own votes; this way nobody influences anybody. The Owner unblinds when everyone has finished; then conflicts become visible.
- **Subset:** A part of a stage that the Owner assigns to particular people so that the work is spread.
- **Relevance ranking:** Orders the list so that records that probably fit come first. It excludes nothing. See [Screening](Screening-records#relevance-ranking).

## Forms

- **Form, extraction, charting:** For every included source you enter in a form what it contains (country, design, results …). JBI calls this charting, Cochrane extraction.
- **Appraisal, risk of bias:** A form that judges how reliable a study is, following an instrument such as RoB 2 or the JBI checklist.
- **Reconciling:** If two people have filled in the same form, the app shows the differences, and someone records the correct value.

## Team and exchange

- **Owner, Admin, Reviewer, Viewer:** The roles. The Owner sets up, opens and closes stages and resolves conflicts; Admins manage the review with them; Reviewers vote and extract; Viewers only see.
- **Identity, identity file (`.ortid`):** Your name and your key. You give the file to the Owner so that they can add you. See [[Installing and first start|Installing-and-first-start]].
- **Package (`.ortpkg`):** The state of the review that the Owner sends to a member. The first import creates the review from it.
- **Return file (`.ortvotes`):** Your own decisions, which you send back to the Owner.
- **Shared folder:** A folder on a sync service through which packages and return files travel on their own. See [[Working in a team|Working-in-a-team]].
- **Fingerprint:** A short string of characters that belongs to a key. If you compare it once on the phone, it is certain that the identity file comes from the right person.

## Audit trail and report

- **Log:** The list of all decisions of a review. Nothing in it is ever changed or deleted; a new decision is added.
- **Signed:** Every decision carries a signature made with your key. From it everyone can see who it comes from and that it is unchanged. See [[Audit trail|Audit-trail]].
- **Report, methods text, flow diagram:** What the app produces from the review for publication: numbers, text and diagram following PRISMA. See [[Report, registration and reproduction package|Report-registration-and-reproduction-package]].
- **Registration, protocol:** The plan of the review, deposited publicly in advance (for instance at OSF). Whatever is done differently afterwards is named by the report as a **deviation**.
- **Reproduction package:** A folder for a repository with which others can check that the report matches the decisions.
- **Guideline:** Short versions of what JBI, Cochrane or PRISMA require at a given point, in the app under **“?”** and in the **Guideline** area.
- **Terms (area in the review):** Thesaurus and glossary of your topic: technical terms with synonyms and narrower terms, which count when highlighting. See [Setting up a review](Setting-up-a-review#terms).
