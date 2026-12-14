> Diese Seite auf Deutsch: [[Extraktion und Bewertung|Extraktion-und-Bewertung]]

# Extraction and appraisal

> **In short**
> - The owner builds a **form**; the team confirms it after a pilot.
> - Each person fills in the form for each source, next to the full text. Differences are reconciled after unblinding.
> - Critical appraisal runs the same way, with an appraisal form.

## Bundling sources

In the **Sources** area the owner combines several records into one source (such as protocol and results article of the same study), chooses the primary record and sets the source type. A bundle counts once in the report.

## The form

In the **Form** area:

- Field types: text, whole number, decimal number, single choice, multiple choice, quote and “Finding” (with illustration, page and credibility, for qualitative reviews).
- A **repeatable section** holds several entries per source, for instance per arm or per outcome. The first field is the label of the entry.
- The **note on filling in** may have several lines. A new field can be assigned to an existing section.
- **Analysis** says how a field is analysed. If, for a choice field, it names a frequency (such as “Frequency per category”), the report shows the frequency per category; if it names “Timeline”, the report gets a timeline of the sources by year, and a text field with “Timeline” marks turning points in it. This is how the “State-of-the-art review” template works, for example.
- **“The entries are primary studies (overlap matrix)”** is available for the repeatable section only in umbrella reviews and the free template.
- **Confirm** records that the form is settled after the pilot. After that every new version needs a note on the change. If there has been no pilot yet, the app asks first; the methods text then names the missing pilot as a limitation.
- **“Further form”** offers skeletons for appraisal instruments (RoB 2, ROBINS-I, AMSTAR 2, ROBIS, JBI checklists). For licensing reasons the app supplies only domains and levels, not the signalling questions; the original is authoritative.

## An extraction stage

![The page of an extraction stage](images/en/formular-stufe.png)

The owner opens a round in the “Workflow” area. In the dialog the scope “All included …” is at the top, below it for the pilot “Trial: sample per source type”. If the station still lacks the form, the dialog says so straight away and leads to the tab with **“Create form”**. The free workflow has no form station; to extract, create a review with another template.

The table shows the state of each source: open, extracted, conflict, to be added, done.

**Values from the pilot:** If there are reconciled values from the extraction pilot for sources, the stage offers “Take over values”. They become your own values, which you check here; you report each source as completed yourself.

## Extracting

![The entry page next to the full text](images/en/extraktion.png)

On the left the full text, on the right the form.

- **Taking over from the full text:** select text in the PDF. In the bar above, “Take over into “Field”” takes it into the field chosen last, “Take into field …” into another text field of the form; “Copy” puts it on the clipboard. Text taken over is highlighted at the same time, and the field remembers the passage; “p. n ↗” jumps back there later.
- **Saving happens by itself:** Every field is saved as soon as you leave it; the page shows “Saved at …” with the time. You can stop at any time, go to the next source with “Next” and come back later; nothing is lost.
- **“Report as completed and continue”** only says that your entry for this source is complete. The page names missing required fields above it. Changes are still possible afterwards.
- **Focus** (`F`) hides everything except full text and form.

## Reconciling

After unblinding, the stage shows for each field where the entries diverge. A consensus value is recorded for each field. With “one person with verification”, one person extracts, a second checks and corrects.

If only some of the sources have been reported as completed by enough people, “Unblind” asks first and states the number.

**Repeatable sections** (such as findings or primary studies): Even those who have extracted themselves resolve differences there, under their own entries in “Reconcile “Section”” with the buttons for setting values. If two people have probably named the same entry differently, Lamella suggests them as a pair; “Merge as “…”” takes over the matching values and names those still to be set.

Except in the pilot, a stage can only be closed once no difference is open any more. If a round was nevertheless closed too early, a further round of the station also gets the sources that it did not reconcile; the methods text names them.

## Appraisal

An appraisal station can run several forms side by side, one per study design: when opening a round you choose the form and the source types. A second instrument for the same sources (such as ROBIS alongside AMSTAR 2) you open as a round of its own.

The report shows the judgements under **“Critical appraisal”** as a traffic-light plot and as “Appraisal by domain”. In the traffic light, signs stand next to the colours; “Not applicable” has its own (–).

## Exporting

On the page of the stage (not as long as it is blinded):

| File | Content |
|---|---|
| Table (CSV) | one row per source |
| Long format (CSV) | one row per entry of a repeatable section, for instance per arm or outcome |
| Frequencies (CSV) | count of the choice fields |
| JSON | form, values and frequencies |

Decimal values stay text and arrive character for character: “12,50” stays “12,50”. Lamella does not compute a meta-analysis.
