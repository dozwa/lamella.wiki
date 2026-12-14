> Diese Seite auf Deutsch: [[Bericht, Registrierung und Reproduktionspaket|Bericht-Registrierung-und-Reproduktionspaket]]

# Report, registration and reproduction package

> **In short**
> - The report is **computed from the log** every time it is opened. Nothing in it is stored or entered by hand.
> - Decisions of a blinded stage appear nowhere.
> - The reproduction package is meant for a repository and contains neither names nor abstracts.

## The report

![The Report area with the flow diagram](images/en/bericht.png)

| Part | Content |
|---|---|
| Flow diagram | following PRISMA; as SVG or PNG. If records are still open at a level, it says for instance “48 assigned, 30 decided, still open: 18”; after “End screening” the rest counts as “not screened” |
| Methods text | search, selection, agreement, extraction, appraisal, use of AI, deviations; as Markdown |
| Search appendix | every search with search string, date and hits |
| Table of included sources | CSV |
| excluded full texts | with reason, CSV |
| included sources | RIS, for the reference manager |
| Checklist | PRISMA-ScR, PRISMA 2020, PRIOR or ENTREQ, with status for each item |
| Deviations from the protocol | what has changed since the registration |
| Glossary | the terms of the review |

In addition, depending on the review: critical appraisal as a traffic-light plot and per domain, overlap of primary studies (umbrella review; the report names primary studies with similar spellings until their labels have been aligned in reconciliation), findings (qualitative), AI evaluation, sensitivity of the decision rule, retractions.

- **Meta-aggregation** (qualitative reviews, following JBI): The Owner combines reconciled findings into categories and categories into synthesised findings, each with the credibility (U/C/NS) of the findings it contains. Findings that are not supported (NS) do not enter the synthesis. The methods text names the result, `meta-aggregation.csv` contains the assignment.
- **Timeline and frequencies:** If a field of the form names a timeline under “Analysis”, the report shows the reconciled sources by year with highlighted turning points (`timeline.svg`, also as PNG). For choice fields whose analysis names a frequency, it shows the frequency per category. Both are also in the methods text; this is mainly how the template “State-of-the-art review” works.

The checklist reports the items on the table as fulfilled only when all included sources have been extracted and reconciled, and until then says how many there are already.

You choose the **output language** (German or English) above the diagram. It translates the texts of the app; what you have written yourselves stays as it is.

The methods text is a template. Whether it is complete and meets the requirements of the journal is for you to check.

## Registration

The **Registration** area leads through the 65 items of the OSF form for systematic reviews. For each item the app makes a suggestion from the review; you add your own text.

- The export is a Markdown file. **The app submits nothing.** You register yourself.
- **PROSPERO:** In the step “Submit”, under “For PROSPERO”, the same texts are arranged by PROSPERO's required fields, each field ready to copy. The Markdown file has its own section for this.
- After that you record registry, identifier and date with “Record registration”. The app checks the identifier (PROSPERO: “CRD” and 11 digits; OSF: five characters, also as an address or DOI) and asks if there are still fields without text. From this point on every change to criteria, search, workflow or form counts as a **deviation** and appears in the report.
- **“Import from OSF”** takes over the texts of an existing, public registration.

## Retractions and corrections

At the end of the **Sources** area the Owner checks the DOIs of the included sources at Crossref for retractions, corrections and concerns. For every serious case they record, with a reason: stays, is set aside or does not apply. In most templates the report opens only after that.

## Reproduction package

At the end of the report the Owner creates the **reproduction package**: a folder with all events of the log, the report files, a README and metadata.

- **No names, no abstracts.** People appear only with a pseudonymous identifier and the fingerprint of their key.
- Anyone who knows the team may be able to match identifiers to people. Settle within the team whether that is acceptable to you.
- As long as a stage is blinded, there is no package.
- Others check the package with the verification tool. See [[Audit trail|Audit-trail]].
