> Diese Seite auf Deutsch: [[Suche, Import und Dubletten|Suche-Import-und-Dubletten]]

# Search, import and duplicates

> **In short**
> - Lamella does not search databases itself. You record **what was searched where** and read in the hits as a file.
> - Every import belongs to a search version. The numbers in the flow diagram and the search appendix later come from this.
> - The import detects exact duplicates; the app suggests similar ones: the safe ones all at once, the rest one by one.

## Recording the search

![The Search area with search versions](images/en/suche.png)

In the **Search** area you create one search per source (MEDLINE, Scopus, hand search …): search string, date, limits and the reported number of hits. If you wish, line by line with the hits per line.

- A changed search is a **new version** with a note on the change. The old one stays visible.
- **“Record peer review”** records who reviewed the search (for instance following PRESS).
- A term from the glossary can be inserted into a search line with its synonyms as an OR block.

## Reading in the hits

![The Import area](images/en/import.png)

In the **Import** area:

1. Choose the search and version the file belongs to. A search you have just created is already preselected.
2. Choose the origin (database, register, citation search, other source).
3. Choose the file: **RIS**, **BibTeX** or **PubMed (nbib)**, from version 0.6.1 also **EndNote XML** (in EndNote: File → Export, file type XML). Files in UTF-16 or Windows-1252, such as older EndNote and Citavi exports, are read with correct accented letters.

From version 0.6.1 there are two further ways:

- **Taking over from the reference manager:** If a library is linked (Zotero, EndNote, Citavi, JabRef or an export, see [[Full texts|Full-texts]]), “Take over from …” takes over its records with title, authors, year, journal, abstract, DOI and keywords as an import, with the chosen search or source. With Zotero it is the linked library or collection, otherwise always the whole library.
- **Add a record by hand:** for a single find without a file, for instance from hand searching. Only the title is required.

RIS and BibTeX exports often name the PDF for a record. Lamella remembers these references on your computer during the import and later suggests the files in the “Full texts” area; the paths do not go into the log or to the team.

The import detects records with the same DOI or the same title and year as duplicates and does not screen them. From version 0.6.0 this applies only if nothing contradicts it: a different title with the same DOI (conference proceedings often give all abstracts of a supplement the same DOI), years more than one apart or a different first page turn it into a pair to check.

## Possible duplicates

What is only similar appears below as a pair. You decide for each pair: duplicate (and which record stays) or different. In the JBI template the pilot only opens once no pair is open any more.

From version 0.6.0 Lamella compares several fields, modelled on ASySD (Hair et al. 2023): title (Jaro-Winkler), authors, year, DOI, PMID, journal, volume, issue, first page and abstract. Each pair carries a level:

- **safe:** title and authors match, one further field confirms it (same DOI or PMID, two of volume, issue and page, abstract or journal), and nothing speaks against it.
- **check:** similar, but not confirmed, or one field speaks against it: different DOI, PMID, volume or first page, an erratum or comment on only one side, different years of a Cochrane review (mostly versions).

Below each pair, one line says what each field tells (“Authors 100% · Volume = · Abstract missing”); what speaks against it is red.

- The suggested record that is to stay is always on the left; **“Accept suggestion”** is the main button.
- After a decision the buttons are locked briefly so that a second click does not already decide the next pair.
- The pairs to check are ordered so that what the fields support most comes first. The keys **1**, **2** and **3** decide the top pair like the three buttons (accept suggestion, keep right, not a duplicate).
- **“Confirm all … safe pairs”** decides the safe pairs all at once and shows beforehand which ones they are. The pairs to check remain yours.

### Rules for suggestions and expert mode

Above the pairs, the owner chooses how strictly the app suggests:

| Setting | Suggest from title similarity | safe from | Authors match from |
|---|---|---|---|
| Careful | 90% | 97% | 75% |
| Standard (default) | 85% | 95% | 75% |
| Thorough | 75% | 95% | 65% |

In **expert mode** the owner sets the thresholds themselves, plus the largest number of years apart (default 1, because “online-first” and “print” are often a year apart) and which fields are compared besides title, year, DOI and PMID. The rules apply to the whole team, travel with the package and are stated in the methods text (PRISMA-S item 16). Pairs already decided stay as they are. The limits of a threshold apply once you leave the field.

**Duplicates after screening:** If one of the two records is already assigned to a stage, the app suggests keeping it. If the owner keeps the other one anyway, the decision on the removed record counts for the kept one: an inclusion goes on to the next stage, the full texts and the report.

How well this works is described under [[Measurements|Measurements]]: with “Standard” the app found 93% of the duplicates in five test data sets as exact or safe, 99.3% with the checked pairs; 15 of 114,033 studies were lost.

**Duplicates from other applications:** If you already removed duplicates in Zotero or EndNote before the import, you enter the number here. The app has never seen these records; the number appears in the flow diagram, and the methods text says that it was entered by the owner.

## Taking over decisions from other programs

On the page of a stage:

- **“Accept”** reads in your own decisions from a file from Rayyan or Covidence, or takes them over from an earlier round of this review, such as the pilot (see [[Screening|Screening-records]], section “Pilot”). They become ordinary, signed votes with a note saying where they come from. A trial run shows beforehand what could be matched.
- **“AI screening”** (owner only) records an AI screening that ran outside the app. It never counts as a vote. See [[Setting up and using AI|Setting-up-and-using-AI]].

## Searching again later

An update needs nothing special: new search version, new import, further round. A further round of a station gets the records that were in no earlier round of this station and those that a closed round left without a decision. In the dialog this scope is called “New and undecided records”; the methods text names the ones taken over.

If, for instance, the citation search brings new records that are not yet in any round, the station in the workflow shows **“Open follow-up round in “Title/abstract””** and leads straight to the dialog.
