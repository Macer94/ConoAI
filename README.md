# ConoAI — Common Node AI

**Individual resources. Collective intelligence.**

ConoAI is a proposal for a community-powered AI inference infrastructure that makes voluntary, heterogeneous computing resources available collectively.

The goal is to explore whether people can access open-weight models they cannot run on their own hardware, through a lightweight and efficient distributed network.

ConoAI è un progetto in fase di definizione: non esiste ancora un prototipo funzionante. Il nome è definitivo per la fase di avvio; le scelte tecniche devono essere validate.

## Principi

- Essenzialità ed efficienza: minimizzare l'overhead computazionale e di rete.
- Adattabilità: valorizzare hardware eterogeneo, considerando capacità e vincoli reali.
- Partecipazione volontaria: poter scegliere quali risorse condividere e interrompere la condivisione.
- Apertura: privilegiare il riuso e l'interoperabilità; rispettare le licenze dei modelli.
- Trasparenza: misurare latenza, memoria, traffico, stabilità e costi energetici, senza nascondere risultati negativi.
- Sicurezza: non promettere la riservatezza dei dati su nodi non fidati.

## Documentazione

- [Manifesto](MANIFESTO.md): visione e principi fondanti.

- [PRD 0.1](docs/PRD.md): requisiti di prodotto, priorità e soglie del pilota.
- [SRS 0.1](docs/SRS.md): architettura, requisiti tecnici e piano di collaudo.
- [Documenti Word originali](docs/originali/): versioni del 17 dicembre 2026 conservate senza modifiche.

Le due specifiche sono bozze di progetto, non prestazioni già dimostrate. La prima fase prevede un gruppo su invito, un singolo modello attivo per gruppo, un coordinatore e due esecutori eterogenei. L’accesso è possibile anche senza contribuire.

## Primo traguardo

Il modello prescelto deve superare la quota di memoria di entrambi gli esecutori presi singolarmente; un client senza GPU deve ricevere il testo generato dai due nodi. Le soglie proposte comprendono almeno 95 risposte complete su 100, latenza al primo token p95 non superiore a 10 s e almeno 3 token/s mediani, nelle specifiche condizioni di test. Non sono benchmark già ottenuti.

## Come contribuire

In questa fase cerchiamo persone interessate a valutare la fattibilità e a confrontare soluzioni esistenti, fra cui [Petals](https://github.com/bigscience-workshop/petals), [exo](https://github.com/exo-explore/exo) e [prima.cpp](https://github.com/Lizonghang/prima.cpp).

Sono benvenute revisioni critiche, proposte tecniche, benchmark riproducibili, documentazione e disponibilità di hardware di test. Non è indispensabile essere sviluppatori per contribuire.

La prima domanda è se abbia senso creare un nuovo componente o contribuire a qualcosa che esiste già.

Non inviare credenziali, prompt riservati o dati personali nelle issue. La licenza e le regole di partecipazione saranno concordate prima di accettare contributi di codice.
