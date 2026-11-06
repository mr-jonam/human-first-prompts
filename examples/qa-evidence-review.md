# QA evidence review: a small example / Un esempio breve

## English

Use with [QA prompt 4](../prompts/qa-testing.md#4-prepare-a-release-readiness-evidence-review). Everything below is fictional and synthetic. The response shape is an editorial illustration; no model was run or evaluated for this example.

### Input to supply

```text
Change: receipt email in a demonstration shop.
Reported evidence: one happy-path check passed.
Unknown: retry behaviour, duplicate notifications and decision owner.
Need: a table separating supplied facts, evidence gaps and review questions.
Do not infer that the product is ready or that missing evidence means a defect.
```

### A response you can inspect

| Category | Illustrative entry |
| --- | --- |
| Supplied fact | One happy-path check is reported as passing; execution details were not supplied. |
| Evidence gap | Retry and duplicate-notification behaviour are unknown. |
| Review question | Who owns acceptance and which evidence should that role inspect? |
| Decision | Pending the accountable human review. |

Reject a draft that invents retry results, owners, dates or release approval. Keep only statements traceable to the supplied input; a fluent response is not test evidence.

## Italiano

Usa il [prompt QA 4](../prompts/qa-testing.md#4-prepare-a-release-readiness-evidence-review). Il caso è inventato e sintetico; la risposta illustrativa è redazionale. Nessun modello è stato eseguito o valutato per questo esempio.

**Input:** modifica all'email di ricevuta di un negozio dimostrativo; un controllo sul percorso principale riportato come superato; comportamento con retry, notifiche duplicate e responsabile della decisione sconosciuti. Richiedi una tabella che separi fatti forniti, lacune e domande di review, senza dedurre readiness o difetti dalla mancanza di evidenze.

**Output da verificare:** il risultato riportato resta distinto dalle evidenze mancanti; la domanda riguarda il ruolo responsabile e le evidenze da esaminare; la decisione resta aperta. Scarta una bozza che inventa risultati dei retry, responsabili, date o approvazione del rilascio. Ogni affermazione mantenuta deve essere riconducibile all'input.
