> Diese Seite auf Deutsch: [[Messungen|Messungen]]

# Measurements

> **In short**
> - Duplicate detection and relevance ranking have been measured on public data sets with a known answer.
> - Duplicates: in five data sets from ASySD, Lamella with “Standard” finds 93 % of the duplicates by itself (exact or “safe”), and 99.3 % with the checked pairs. 15 of 114,033 studies are lost.
> - Relevance ranking: it computes exactly like ASReview (same order in all 25 runs) and on average saves 60 % of the screening up to 95 % of the inclusions.

This page says how well two methods in Lamella work and how to recompute it. The numbers apply to version 0.6.0 (duplicates) and to the ranking methods with the versions named; another version may compute differently and says so in the methods text.

## Duplicate detection

### Data sets

The five labelled data sets from Hair et al. 2023 (*BMC Biology* 21:189, data on OSF at [osf.io/c9evs](https://osf.io/c9evs/), CC BY 4.0). Every record carries a group: records of the same group are the same article.

| Data set | Records | Studies | Duplicates |
|---|---|---|---|
| Diabetes | 1,845 | 584 | 1,261 |
| Neuroimaging | 3,438 | 2,140 | 1,298 |
| Cardiac | 8,948 | 5,418 | 3,530 |
| SRSR | 53,001 | 36,146 | 16,855 |
| Depression | 79,880 | 69,745 | 10,135 |

### How it was measured

The records run through the same chain as in the app: first the exact matching of the import, then the suggestions according to the respective setting. As in ASySD, counting is per record:

- **Sensitivity:** share of the duplicates that are removed.
- **Specificity:** share of the studies of which one record remains. A lost study is the more serious error: the review lacks it entirely.

Two cases: the owner confirms only the **safe** pairs in one go, or additionally decides every pair **to check** correctly. The second case is the upper limit; the number of these pairs is the effort.

In the data sets the authors are written run together (“Adeli K.Lewis G. F.”) and were brought into the form of an RIS import (“Adeli, K.; Lewis, G. F.”). After that the records ran as an RIS file, as a database outputs it (one `AU` per author, pages as `SP` and `EP`), through the real import of the app. The result was the same, number for number, as with direct matching; the import took 0.1 s for 1,845 records and 3.1 s for 79,880.

### The exact matching at import

The measurement uncovered an error: until now, an identical DOI alone counted as an exact duplicate. But conference proceedings often assign one DOI to all abstracts of a supplement, and updated Cochrane reviews keep their DOI. From version 0.6.0 on, the import merges only if nothing contradicts it (a different title, years more than one apart, a different first page).

| Data set | lost before | lost from 0.6.0 | Sensitivity of the import |
|---|---|---|---|
| Diabetes | 22 | 0 | 0.898 |
| Neuroimaging | 9 | 2 | 0.897 |
| Cardiac | 118 | 0 | 0.733 |
| SRSR | 267 | 2 | 0.924 |
| Depression | 29 | 3 | 0.351 |
| **together** | **445** | **7** | |

### Result with “Standard”

| Data set | safe (of which wrong) | to check (of which duplicates) | safe only: sensitivity | with checked: sensitivity | Specificity | Time |
|---|---|---|---|---|---|---|
| Diabetes | 89 (0) | 71 (45) | 0.967 | 0.998 | 1.0000 | 25 ms |
| Neuroimaging | 66 (0) | 76 (55) | 0.947 | 0.986 | 0.9991 | 68 ms |
| Cardiac | 461 (0) | 561 (443) | 0.863 | 0.988 | 1.0000 | 224 ms |
| SRSR | 543 (1) | 981 (667) | 0.955 | 0.992 | 0.9999 | 1.6 s |
| Depression | 5,618 (7) | 2,464 (1,176) | 0.904 | 0.995 | 0.9999 | 2.2 s |

All five together: sensitivity 0.930 with the safe pairs alone, 0.993 with the checked ones; specificity 0.9999 (15 of 114,033 studies lost: 7 at import, 8 through wrong safe pairs). For comparison, Hair et al. report a sensitivity of 0.973 and a specificity of 0.999 for the automatic removal by ASySD. Lamella never removes by itself; the owner confirms the safe pairs and decides the rest.

Of the 8 wrong “safe” pairs, 7 are pairs with the same title, the same authors, the same journal, the same volume and the same page, which by inspection are the same article and are separate in the gold standard; one is two versions of a Cochrane review from the same year, of which only one carries a DOI. Lamella never classes versions of a Cochrane review from different years as safe; before, these were 4 further wrong pairs.

**Measured again with version 0.6.3** (method version 2: a stricter exact match at import, initials such as “Müller AB” read correctly), old and new state on the same input. Because the CSV files were converted anew for this, the absolute figures are not the same as in the tables here; only old against new is compared. With “Standard”, 5 instead of 9 studies are lost, 2 instead of 7 at import. Sensitivity changes by at most 0.004 per data set; 1% more pairs go to checking. In Depression there is one more wrong safe pair (2 instead of 1).

### Order of the pairs to check

The pairs to check are ordered by what the fields say for them: one point more for each field that matches, two points fewer for each field that speaks against it; ties by title similarity. Measured as AUC, that is, how likely a real duplicate stands before a non-pair:

| Data set | by title similarity | by fields |
|---|---|---|
| Diabetes | 0.64–0.90 | 0.985–0.990 |
| Neuroimaging | 0.32–0.73 | 0.977–0.980 |
| Cardiac | 0.60–0.91 | 0.996–0.998 |
| SRSR | 0.48–0.69 | 0.946–0.952 |
| Depression | 0.76–0.96 | 0.955–0.976 |

(Range across the three settings.) So whoever works through the list from the top decides almost only duplicates first and almost only different works further down.

### The three settings compared

Sums across all five data sets:

| Setting | Thresholds (suggestion / safe / authors) | safe only: sensitivity | with checked: sensitivity | Pairs to check | Studies lost |
|---|---|---|---|---|---|
| Careful | 90 / 97 / 75 % | 0.926 | 0.990 | 3,106 | 15 |
| Standard | 85 / 95 / 75 % | 0.930 | 0.993 | 4,153 | 15 |
| Thorough | 75 / 95 / 65 % | 0.930 | 0.994 | 6,434 | 15 |

### How the settings were chosen

The thresholds were tuned on these data: a grid of 120 combinations (suggestion from 70 to 90 %, safe from 90 to 98 %, authors from 50 to 85 %), computed on all five data sets.

- **Safe from 95 %** is the knee: below it more wrong safe pairs (93 %: 10, 90 %: 16), above it only fewer duplicates found with the same number of errors. The threshold for the authors makes hardly any difference here.
- **Suggestions:** the sensitivity with checked pairs rises from 0.990 (from 90 %) only to 0.994 (from 70 %), the effort meanwhile from 3,000 to 10,000 pairs. The knee is at 85 %.
- **Cross-validation:** with one data set left out each time and a fixed rule for the knee, the choice fell on “safe from 95 %” in 4 of 5 passes and on “suggestion from 85 %” in 3 of 5.
- Compared with the first values (careful 90 / 98 / 85, thorough 80 / 95 / 65), “Careful” is equally good or better in every single data set (more duplicates found, fewer pairs to check, the same number of errors); “Thorough” finds somewhat more duplicates in every data set for 10 to 28 % more pairs. With 97 % for “safe”, “Careful” leaves a margin for data that differ from these five.

### Recomputing

The repository contains the example `dedup_benchmark`:

```bash
cargo run -p ort-core --release --example dedup_benchmark -- [--ris] diabetes.json neuroimaging.json …
```

The input is, per data set, a JSON list with `gold`, `title`, `authors`, `year`, `journal`, `doi`, `abstract`, `volume`, `issue` and `pages`, converted from the CSV files in the folder `duplicates_labelled` of the OSF project. With `--ris` the measurement also reads `diabetes.ris` etc. (the same records, `ID` = position in the list) through the import of the app.

## Relevance ranking

### Against ASReview

Lamella recomputes the methods of ASReview 3.1 (ELAS u4 as “classic” version 1, ELAS u5 as version 2). Checked on five data sets from SYNERGY+ 4.0 (Appenzeller-Herzog 2019, Bos 2018, Hall 2011, Muthu 2020, Wolters 2018), five runs each with the same two starting records:

- The TF-IDF features agree (for Muthu 2020, three of 111,709 do not: Rust splits words with combining characters differently from Python).
- The values after the same decisions have a rank correlation of 1.0.
- All 25 runs screen in the same order as ASReview, for u4 as for u5.
- Lamella needs about half the time for this.

### How much screening is saved

Mean of the 25 runs. **WSS@95** is the share of the records you do not have to screen to find 95 % of the inclusions; **recall after 10 %** is the share of the inclusions found after a tenth of the records (see [[Understanding the measures|Understanding-the-measures]]).

| Method | WSS@95 | Recall after 10 % |
|---|---|---|
| classic, version 1 (ELAS u4) | 0.569 | 0.64 |
| classic, version 2 (ELAS u5) | 0.596 | 0.71 |
| semantic (vectors from `mxbai-embed-large` via Ollama) | 0.607 | 0.77 |

“Semantic” is clearly better or somewhat worse, depending on the data set.

### AI prior knowledge

With the method “AI prior knowledge”, a language model rates every record once in advance (measured locally via Ollama).

- **Mistral 7B** (0.9 to 1.7 s per record): without starting records, the first inclusion came on average after 7.6 instead of 21.2 screened records, with the same WSS@95 (0.592 against 0.596).
- **Qwen 3.5 4B** (0.4 to 0.8 s per record) separates the inclusions better (AUC 0.68 to 0.98 per data set).
- **Version 2** adds the rating as an additional column with weight 0.5, but only as long as it separates the decisions so far with an AUC of at least 0.70. Result: WSS@95 0.681 and recall after 10 % 0.76 with Qwen 4B, 0.630 and 0.73 with Mistral. Without this threshold, the ratings of the 7B model made the ranking worse.

### Recomputing

The example `ranking_simulate` and the script `scripts/ranking-compare.py u4|u5` in the repository repeat the comparison with ASReview. The stopping test is checked by a value of the hypergeometric distribution computed by hand.
