> Diese Seite auf Deutsch: [[Kennzahlen verstehen|Kennzahlen-verstehen]]

# Understanding the measures

> **In short**
> - The measures on the page of a stage say **how far the team agreed**. They appear as soon as the stage is unblinded and at least 10 records have been rated twice.
> - **Percent** is easy to read, but overestimates agreement when almost everything is excluded. That is why the app shows **kappa**, **PABAK** and **alpha** next to it.
> - Every number has a **confidence interval**. If it is wide, the number says little.

![The page of a screening stage](images/en/stufe.png)

## What the numbers are for

In screening everyone should understand the criteria in the same way. Whether that works is shown by the agreement: how often did two people who saw the same record decide the same? This matters especially in the **pilot**: if agreement is too low, the team sharpens the criteria before all records have their turn.

## The measures

| Measure | What it says | How to read it |
|---|---|---|
| **Agreement in percent** | share of the records on which everyone decided the same | 80% means: agreed on 8 of 10 records |
| **Cohen's kappa** | agreement between two people, adjusted for the agreement that would arise by chance alone | 1 = always agreed, 0 = no better than chance, below 0 = agreed less often than by chance |
| **PABAK** | kappa, adjusted for a skewed distribution (for instance 95% exclusions) | stands next to kappa; if the two are far apart, see below |
| **Fleiss' kappa** | like Cohen's kappa, for more than two people together | like kappa |
| **Krippendorff’s alpha** | agreement across all people, even if not everyone has seen every record | like kappa; from 0.80 it is usually regarded as reliable, from 0.67 as tentative |

With more than two people the app shows Cohen's kappa and PABAK **for every pair**. This lets you see whether a single person understands the criteria differently from the others.

### What is a good value?

There is no fixed limit that holds for every review. The classification by Landis and Koch (1977) for kappa is often cited:

| Kappa | Agreement |
|---|---|
| below 0 | worse than chance |
| 0 to 0.20 | slight |
| 0.21 to 0.40 | fair |
| 0.41 to 0.60 | moderate |
| 0.61 to 0.80 | substantial |
| above 0.80 | almost perfect |

The templates set their own thresholds: in the JBI Scoping Review, for instance, 75% agreement in the pilot, in the Rapid Review a Cohen's kappa of at least 0.80. Which threshold a station requires is shown at the station; the Owner can change it in the table of rules.

### High percent, low kappa

A common case in screening: 95% agreement, but a kappa of 0.3. That is not an error. If almost all records are excluded, two people agree almost always by chance alone. Kappa subtracts this share and looks at how far you agreed on the **few inclusions**, and those are exactly the ones that count. PABAK shows what the agreement would look like without the skewed distribution.

If kappa and PABAK are far apart, look at the records on which you disagreed: mostly they are the ones the review is about.

## The confidence interval

Behind every number there is a range, for instance “0.72 (0.55–0.86)”. It says: with these records the true value lies in this range with 95% certainty. The app computes it with a bootstrap: it draws at random from your records many times and recalculates. The seed of the random draw is in the report, so that others can recompute it.

- The interval is **wide** when few records have been rated twice. Then the number alone says little.
- **With fewer than 10 records rated twice** the app shows no measure at all, but “too few cases”.
- A gate can require the **lower bound** of the interval instead of the number. Then it passes only if agreement is sufficient even in the unfavourable case. This is shown at the station.

## When the gate does not pass

If a gate depends on a measure, that measure comes first on the page of the stage, with the requirement next to it. The app evaluates it when the stage is closed. If the gate does not pass:

1. Look at the records on which you disagreed, and talk about the reasons.
2. Sharpen the criteria and publish them as a new version.
3. Open a further round of the pilot with a new sample.

The Owner can also override the gate with a reason. The report says so.

## Further numbers

- **Stopping test of the relevance ranking:** says how many of the relevant records have been found at least, with 95% certainty. It decides nothing. See [Screening](Screening-records#relevance-ranking).
- **AI evaluation:** how often the suggestions of an AI matched the decisions of the team (sensitivity, specificity, kappa). See [[Setting up and using AI|Setting-up-and-using-AI]].
- **Sensitivity of the decision rule:** how many records would have turned out differently had another decision rule applied. It is in the report.
