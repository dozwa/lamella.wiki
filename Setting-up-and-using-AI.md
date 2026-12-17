> Diese Seite auf Deutsch: [[KI einrichten und nutzen|KI-einrichten-und-nutzen]]

# Setting up and using AI

> **In short**
> - AI is switched off until you set it up. You choose the service yourself.
> - An AI suggestion is **never a vote**. You decide, and only your decision counts.
> - Everything an AI has suggested is in the log and in the methods text.

## Setting up

![The AI settings](images/en/ki-einstellungen.png)

Under **Settings → AI support**:

| Field | Meaning |
|---|---|
| AI suggestions | switches on the buttons on the screening page and in the form |
| Address | the address of an OpenAI-compatible interface, for instance `http://localhost:11434/v1` for Ollama. If it uses `http://` to a computer outside your own network, the app warns: the key and texts would then cross the internet unencrypted. |
| Model | the name as the service expects it |
| API key | is kept in the keychain of the Mac or in the Credential Manager of Windows, not in the settings. A local model usually needs none. |
| Test connection | sends a short probe |

With a model on your own computer (Ollama, LM Studio) nothing leaves your computer.

## Suggestion in screening

On the screening page, **“AI suggestion”** (key `A`) requests a suggestion for the open record. The AI receives the title and question of the review, the criteria of the stage, terms from the glossary and the title and abstract of the record. Authors, journal and DOI are only sent if you switch that on.

The dialog shows the suggestion and the reason. **Enter** accepts it as your decision, **Esc** rejects it. The request can be stopped.

## Suggestion for extraction

On the entry page, **“AI suggestion from the full text”** suggests values for the fields, each with a quotation and page. You choose for each field what you accept; only fields where you have not yet entered anything are ticked in advance. A click on the page jumps to the place in the full text.

In doing so the **text of the full text** goes to the AI service. Check whether the licence and the agreement with the provider allow that.

## What the Owner decides

- **Switching AI off for a review:** in the review under “Settings” → “For the whole team”. This applies to everyone as soon as they have imported the next package.
- **Own prompts:** in the settings of the program or per review.

## An AI screening from outside

If an AI screening ran in another tool, the Owner reads in the result on the page of the stage with **“AI screening”**: model, prompt, number of runs and the decision for each record. It never counts as a vote. In a stage with “one person with verification”, however, it can trigger a second human vote when the AI includes what the person has excluded.

## What is in the report

The methods text names, for each station, the model, the number of suggestions and what happened to them. The group **“AI evaluation”** in the report compares the suggestions with the final decisions: sensitivity, specificity, false exclusions, kappa, each with a confidence interval. As long as a stage is blinded, it is not counted there.
