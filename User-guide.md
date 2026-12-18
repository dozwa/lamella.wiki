> Diese Seite auf Deutsch: [[Start|Home]]

<p align="center"><img src="images/lamella-logo.jpg" alt="Lamella" width="420"></p>

Lamella is an app for Mac, Windows and Linux for screening and extraction in scoping reviews and systematic reviews. This user guide describes how to use it. It applies to version 0.6.

> **Alpha:** Lamella is an early version that has been tried on few reviews so far; the app names its state at the bottom of the sidebar. Please report errors with “Report a bug” in the app.

> **In short**
> - **No server, no account.** Every person has the app and their own copy of the review. Decisions travel as files or through a shared folder.
> - **Every decision is signed** and cannot be changed afterwards, only replaced by a new one.
> - **The workflow comes from a template** (JBI Scoping Review, Systematic review, Rapid Review and others). It consists of steps, the stations; a station only opens once the previous one passes its check.
> - **New here?** First [[Installing and first start|Installing-and-first-start]], then the tutorial [[Quick review on your own|Tutorial-Quick-review]] (from version 0.7.0), in which you carry out a small review yourself, or the guided tour [[First steps|First-steps]] with finished examples. The [[Glossary|Glossary]] explains unfamiliar words.

![The overview with your own reviews](images/en/uebersicht.png)

## What would you like to do?

| I would like to … | Page |
|---|---|
| install the app and create my identity | [[Installing and first start|Installing-and-first-start]] |
| get to know Lamella with an example | [[First steps|First-steps]] |
| play through a small review myself (20 minutes, from version 0.7.0) | [[Tutorial: Quick review on your own|Tutorial-Quick-review]] |
| practise working as a pair, even on my own (from version 0.7.0) | [[Tutorial: Scoping review for two|Tutorial-Scoping-review-for-two]] |
| create and set up a review | [[Setting up a review|Setting-up-a-review]] |
| record the search, read in hits, resolve duplicates | [[Search, import and duplicates|Search-import-and-duplicates]] |
| screen titles and abstracts or full texts | [[Screening|Screening-records]] |
| assign full texts and highlight in them | [[Full texts|Full-texts]] |
| extract data or appraise studies | [[Extraction and appraisal|Extraction-and-appraisal]] |
| work together with others | [[Working in a team|Working-in-a-team]] |
| let an AI make suggestions | [[Setting up and using AI|Setting-up-and-using-AI]] |
| output the flow diagram, methods text and tables | [[Report, registration and reproduction package|Report-registration-and-reproduction-package]] |
| understand what kappa and the other measures say | [[Understanding the measures|Understanding-the-measures]] |
| prove that nothing has been changed | [[Audit trail|Audit-trail]] |
| look up a word | [[Glossary|Glossary]] |
| know what the app sends where | [[Privacy|Privacy]] |
| report a bug | [[Questions and problems|Questions-and-problems]] |

## How a review runs

```mermaid
flowchart LR
    A["Setting up<br/>template, rules, team, criteria"] --> B["Search and import"]
    B --> C["Pilot"]
    C --> D["Title/abstract"]
    D --> E["Full texts"]
    E --> F["Extraction<br/>and appraisal"]
    F --> G["Report"]
```

## Where the method is explained

This user guide explains how to use the app. The method itself, that is, what JBI, Cochrane or PRISMA require at a given point, is explained by the app, to suit the review type:

- **“?” at the top right** on every page of a review opens the entries that belong to the open page or station: for the pilot, for example, how large the sample should be and what to do if agreement is too low.
- The area **Guideline** in the review shows all entries in order, each with its source and a link to the original.

If you are new to reviews, it is best to read the whole guideline once before your own review begins.

## Roles

| Role | May |
|---|---|
| Owner | everything: set up, open and close stages, resolve conflicts, distribute packages |
| Admin | manages the review together with the Owner |
| Reviewer | vote, extract, highlight |
| Viewer | view |

What you do first depends on your role: as **Owner** you create the review ([[Setting up a review|Setting-up-a-review]]). As a **member** you send the Owner your identity file and wait for a package ([As a member: the short way](Working-in-a-team#as-a-member-the-short-route)). **Alone** you are the Owner and the only person who votes ([Working alone](Setting-up-a-review#working-alone)).
