# Human-First Prompts

Una raccolta originale di prompt pratici, indipendenti dal modello e progettati per lasciare **decisione, verifica e responsabilità alle persone**.

[README principale](README.md) · [Sfoglia i prompt](#raccolte) · [Adattatori per modello](models/README.md) · [Contribuisci](CONTRIBUTING.md) · [Sostieni](#sostieni-il-progetto)

## Prova un prompt QA

Parti da un input piccolo e controllabile: **una modifica all'email di ricevuta, un controllo riportato come superato e nessuna evidenza sui retry**. L'output utile distingue fatti, lacune e responsabili della review.

Leggi l'[esempio QA](examples/qa-evidence-review.md), poi usa il [prompt QA 4](prompts/qa-testing.md#4-prepare-a-release-readiness-evidence-review). Non serve installare nulla per leggere e copiare; l'esecuzione richiede uno strumento AI a scelta e le relative condizioni. L'esempio è illustrativo, non un risultato misurato.

**Una domanda per te:** quale affermazione della bozza metteresti in dubbio per prima, e perché? [Condividi un breve feedback sull'esempio](https://github.com/mr-jonam/human-first-prompts/issues/new?template=example-feedback.md). Va bene anche un commento sulla sola lettura: non serve eseguire un modello o proporre un nuovo prompt. Sono benvenuti italiano e inglese; usa solo dettagli inventati.

## Perché esiste

Molte librerie puntano sul numero di prompt. Questa punta sulla qualità di ciò che succede dopo la risposta: assunzioni visibili, output controllabili, fonti separate dalle inferenze e un controllo umano esplicito.

Ogni prompt segue il modello **CLEAR**:

- **Context:** situazione, pubblico e input disponibili.
- **Limits:** limiti, rischi, tono e non-obiettivi.
- **Evidence:** fatti forniti, fonti e divieto di inventare.
- **Answer shape:** formato concreto della risposta.
- **Review:** dubbi, punti deboli e verifica umana successiva.

## Raccolte

- [Vita personale](prompts/personal-life.md)
- [Creatività](prompts/creative-studio.md)
- [Lavoro e carriera](prompts/work-career.md)
- [Comunicazione e decisioni](prompts/communication-decisions.md)
- [Apprendimento e ricerca](prompts/learning-research.md)
- [Scrittura e contenuti](prompts/writing-content.md)
- [Marketing e vendite](prompts/marketing-sales.md)
- [Business e operazioni](prompts/business-operations.md)
- [Sviluppo software](prompts/development.md)
- [QA e testing](prompts/qa-testing.md)

Sono disponibili **100 prompt originali: 10 per ciascuna delle 10 raccolte**. I prompt sono in inglese per essere riutilizzabili da una comunità internazionale. Puoi chiedere al modello di produrre l'output in italiano aggiungendo: `Write the final answer in Italian.`

Per ChatGPT, Claude, Gemini, Microsoft Copilot, Perplexity, Grok, Mistral/Le Chat e DeepSeek non servono copie separate dello stesso prompt: scegli il prompt base e aggiungi il relativo [adattatore](models/README.md).

## Usi l'AI per QA e testing?

Parti dalla [raccolta QA e testing](prompts/qa-testing.md), scegli una domanda sulle evidenze e usa uno scenario sintetico o approvato e non riservato. Verifica le ipotesi della bozza: il risultato utile è una domanda più chiara per il confronto su rilascio, API o requisiti non funzionali. I prompt non eseguono test e non valutano il sistema AI stesso.

<p><a href="prompts/qa-testing.md"><img src="assets/cta-qa.svg" width="290" height="60" alt="Prova un prompt per preparare il confronto QA" /></a> <a href="https://www.linkedin.com/in/manoj-rollo/"><img src="assets/cta-discuss-it.svg" width="290" height="60" alt="Parliamo della tua sfida QA su LinkedIn" /></a></p>

Se un cambiamento reale su **SAP, ServiceNow, Salesforce, Dynamics 365, piattaforme web o AI** richiede evidenze, esplora [Quality Engineering 360: opzioni di supporto professionale](https://github.com/mr-jonam/quality-engineering-360/blob/main/README.it.md#scegliere-da-dove-partire). Indica il prompt, la decisione e il dubbio che richiede revisione specialistica. Perimetro, attività e condizioni commerciali si concordano separatamente.

## Uso responsabile

L'output dell'AI è una bozza. Verifica nomi, date, calcoli, citazioni, ipotesi e conseguenze. Per salute, diritto, finanza, sicurezza, accessibilità, selezione del personale e conformità serve il confronto con un professionista qualificato.

La sezione QA aiuta a preparare analisi e domande, ma non sostituisce test sul prodotto, evidenze reali né il giudizio di uno specialista.

## Licenza

Puoi usare, modificare e condividere i contenuti, anche commercialmente, secondo [CC BY 4.0](LICENSE). Devi citare **Human-First Prompts**, collegare `https://github.com/mr-jonam/human-first-prompts` e indicare le modifiche. Trovi un testo pronto in [NOTICE](NOTICE).

## Sostieni il progetto

[GitHub Sponsors](https://github.com/sponsors/mr-jonam) · [Ko-fi](https://ko-fi.com/mrjonam) · [Buy Me a Coffee](https://www.buymeacoffee.com/mrjonam) · [PayPal](https://www.paypal.me/manorollo)
