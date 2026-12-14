> Diese Seite auf Deutsch: [[Screening|Screening]]

# Screening

> **In short**
> - The owner opens a **stage**. Its rules are fixed from then on.
> - You decide with **I** (Include), **E** (Exclude) or **M** (Maybe); you choose the exclusion reason with **1** to **9**.
> - As long as a stage is **blinded**, you see only your own votes.

## The page of a stage

![The page of a screening stage](images/en/stufe.png)

The page shows your progress, the distribution of the decisions and, as soon as the stage is unblinded, the agreement with confidence interval (per cent, Cohen's kappa with PABAK, Fleiss, Krippendorff's alpha). If a gate depends on a measure (such as Cohen's kappa), it comes first, with the requirement next to it. Below 10 records rated twice, it says “too few cases” there instead of the measures.

Buttons of the owner:

| Button | Effect |
|---|---|
| Unblind | everyone sees all votes; conflicts become visible |
| Change rules | change the decision rule, votes, conflict rule and verification of an open round, with a reason |
| Close | evaluates the gate of the station. After that nothing can be resolved any more. What still arrives afterwards does not count; the member learns of it with the next package. |
| CSV, JSON | export the decisions of the stage (not as long as it is blinded) |

## Opening a round

The owner opens a round in the “Workflow” area at the station. Besides the rules, they set:

- **Who votes.** Anyone who does not vote is presented with nothing and is not listed in the team with open records. If a third person resolves the conflicts, the owner is not selected at first.
- **Sample size** (for the pilot). If the template's sample would already be everything there is, the app suggests about a fifth; the total number is shown next to it.

**Working alone:** If you are the only person voting, conflicts, resolution and agreement do not apply. The page hides agreement, alpha and subsets; the rules take effect as soon as further members vote.

## Screening records

![The screening page with list, record and criteria](images/en/screening.png)

On the left the list, in the middle the record, on the right the criteria of the stage.

| Key | Effect |
|---|---|
| `I` | Include |
| `E` | Exclude |
| `M` | Maybe (if the stage allows it) |
| `1` to `9` | Exclusion reason |
| `A` | Request an AI suggestion (if set up) |
| `F` | Focus mode: just the record, full screen |
| `Esc` | Leave focus mode |

The letters can be changed in the settings; the digits and `Esc` are fixed.

- **Exclusion reason:** If the stage requires a reason (for instance in full-text screening), every exclusion needs exactly one primary reason.
- **For discussion:** flags a record that you cannot decide. It is then called “Undecidable”.
- **On the decision button** your own vote is marked as filled.
- **Changing a vote:** simply decide again as long as the stage is open. The earlier vote stays in the log; the last one counts.
- **Filtering the list:** by decision, keyword, search text, order and subset. As long as the stage is blinded, the filters for conflicts and other people's votes are locked.

## Resolving conflicts

After unblinding, the “Conflict” filter shows the records with contradictory votes. The conflict rule sets how they are resolved:

- **Discussion:** A person who has voted records the result as consensus.
- **Third person:** Someone who has not voted on this record decides.
- **Decision by the lead:** for a single record, always with a reason.

The consensus has a field **“Note on the consensus”**. If you have voted yourself and decide against the majority of the votes, the app asks you to confirm.

**Reasons differ:** If everyone excludes but names different primary reasons, the record is ready on the page of the stage under “Reasons differ”; with “Set reason” you choose the reason. This holds nothing up: without a setting, the first reason in the order of the criteria applies, and the methods text states the number.

Except in sample stages such as the pilot, a stage can only be closed once no conflict is open any more.

## Decision rules

| Rule | Meaning |
|---|---|
| unanimous | all votes must agree, otherwise conflict |
| liberal | one Include is enough |
| one person with verification | one person decides; a second verifies a defined set, as a rule the exclusions |

## Subsets

The owner can split a stage into subsets (randomly with a seed, by title, author, year or position) and assign people. A subset only determines what you are offered; a vote outside it remains valid.

With “One vote, a second person verifies”, subsets distribute only the first vote (one person per subset). Any person who votes can verify, including records from other subsets.

## Relevance ranking

On the page of a screening stage, the owner can switch on the **relevance ranking**. The list then shows first, during screening, what looks most likely to be relevant according to the decisions so far; “Next record” follows this order. The method corresponds to the default model of ASReview (ELAS u5): a linear SVM learns anew from title and abstract after every decision. Before the first inclusion and exclusion, the keywords for inclusion together with synonyms from the glossary do the ranking.

- **It excludes nothing.** Every record stays in the list and needs its votes as usual.
- **Blinded,** each person's ranking learns only from that person's own votes; it reveals nothing about the others.
- **Stopping:** Under “Relevance ranking” it says how many relevant records have at least been found with 95% confidence (test after Callaghan & Müller-Hansen 2020; it appears from 20 records and only as long as records are still unscreened). Exclusions in a row are only a hint. Whether to stop early is the owner's decision.
- The **methods text** names the method, values and seed.

Two methods are available:

- **classic (words):** as above, fast and without AI.
- **semantic (words and meaning):** in addition, meaning vectors of a model (like ASReview ELAS h5), so that matching records that are worded differently also move forward. Each person computes the vectors once with “Compute” through their AI access from the settings, ideally a local Ollama: `ollama pull mxbai-embed-large`. In doing so, title and abstract go to this access; the vectors stay on the computer. Until all are computed, the list ranks classically. If the owner switches off AI functions for the review, this method is not available.
- **AI prior knowledge (words and rating by the AI):** With “Have them rated” the owner has every record rated once by their AI according to title, abstract and criteria (0 to 19, locally about one to six seconds per record). The numbers are in the log and go to everyone with the package. They order the list until the first record is included; after that they continue to count as long as they fit the decisions so far (otherwise the ranking learns like “classic”). In simulations, the small local model `qwen3.5:4b` rated best, in about half a second per record. A rating is never a vote.

## Ending screening

If the relevance ranking is on, the button **“End screening …”** (owner only) is under “Relevance ranking”. When the stopping test says enough, you use it to record, with a reason, that screening ends here. The stage stays open until you close it. Whatever remains without a vote until then counts as “not screened” in the flow diagram instead of as open; the methods text names the reason, the state of the test and the limitation. As long as the stage is open, this can be revoked with “Withdraw”.

## Pilot

The pilot is a sample. Its gate requires a minimum agreement (75% in the JBI template). If it is missed: sharpen the criteria, publish a new version, open a further round with a new sample.

**Taking over pilot votes into the main round:** If you have already rated records of the main round in the pilot, the page of the stage says so. With **“Accept”** you choose the pilot as the earlier round; your votes become votes in this stage. On the screening page, above the record, it says how it was decided in the pilot.
