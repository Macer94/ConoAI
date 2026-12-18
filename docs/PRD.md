# PRD — Accesso condiviso ai modelli AI

> Versione originale 0.1 — 17 dicembre 2026. Trascrizione Markdown della specifica originale di ConoAI (all’epoca Rete AI cooperativa). [Documento Word originale](originali/PRD_Rete_AI_v0.1.docx).

**Obiettivo di prodotto.** Una persona con un comune portatile deve poter usare un modello linguistico a pesi aperti che supera la memoria del suo computer. Chi mette a disposizione risorse deve poter continuare a lavorare e ritirarle in qualsiasi momento.

## 1. La prima esperienza da dimostrare

Anna apre l’app, sceglie un modello e vede il tempo stimato per iniziare a leggere la risposta. Il suo portatile può restare solo un client. Due computer del gruppo conservano parti diverse del modello e collaborano per generare il testo.

Uno dei due proprietari riprende a usare il computer e sospende la condivisione. Anna conserva il testo già ricevuto. Se la risposta è incompleta, l’app lo segnala e le permette di riprovare. Il proprietario vede quando la memoria torna disponibile.

I pesi sono i dati che definiscono il modello. Un token è un’unità di testo elaborata dal modello, per esempio una parola o una sua parte. La velocità di risposta si misura in token al secondo.

## Le priorità del progetto

| **Priorità**     | **Scelta da verificare**                                             | **Criterio pratico**                                                      |
|------------------|----------------------------------------------------------------------|---------------------------------------------------------------------------|
| **Essenzialità** | Un’app, un registro dei nodi e un solo modello attivo per gruppo.    | Una sessione già avviata continua se il registro si arresta.              |
| **Efficienza**   | Conservare i pesi sui nodi e scegliere pochi passaggi veloci.        | Misurare separatamente download, traffico a riposo e byte per risposta.   |
| **Adattabilità** | Provare il lavoro effettivo su ogni dispositivo prima di assegnarlo. | La stessa app assegna ruoli diversi e spiega perché un nodo resta client. |
| **Controllo**    | Lasciare al proprietario l’ultima parola su ogni risorsa.            | Si può ridurre la quota o fermare il contributo durante una risposta.     |

## Ipotesi di partenza

Il primo gruppo è su invito e usa dati di prova. L’accesso è possibile anche senza contribuire. Il coordinatore conosce le disponibilità e assegna i lavori. I dati della conversazione passano direttamente tra i partecipanti selezionati.

La visione di lungo periodo è l’accesso a modelli open weight di fascia alta. La bozza propone un pilota per valutare la fattibilità. Le soglie riportate sono obiettivi da validare.

## 2. Cosa deve poter fare l’utente

La schermata iniziale separa **Usa un modello** da **Condividi risorse**. Chi attiva entrambe le funzioni può sospendere il contributo senza perdere l’accesso come client.

| **ID**  | **Funzione** | **Comportamento richiesto nel pilota**                                                                                                                         |
|---------|--------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **P01** | Accesso      | Mostrare modello, versione, stato e gruppo che elaborerà i dati. Prima dell’invio spiegare cosa vedranno i partecipanti e chiedere conferma.                   |
| **P02** | Quote        | Partire con condivisione spenta. Impostare CPU, GPU, memoria, spazio su disco e banda nei due sensi. Mostrare i valori assoluti dietro ogni percentuale.       |
| **P03** | Idoneità     | Dopo il consenso eseguire una prova breve e proporre un ruolo. Se manca memoria o il collegamento è lento, indicare il vincolo e conservare l’uso come client. |
| **P04** | Richiesta    | Mostrare attesa stimata e stato della richiesta. Restituire il testo progressivamente, consentire l’annullamento e indicare quando la risposta è completa.     |
| **P05** | Controllo    | Visualizzare consumo attuale, traffico cumulativo e limiti. Offrire pausa immediata, ripresa esplicita e rimozione dei pesi salvati sul disco.                 |
| **P06** | Interruzioni | Segnalare risorsa assente, coda piena o nodo perso. Lasciare visibile la risposta parziale. Riprovare solo su richiesta, senza cambiare modello o gruppo.      |
| **P07** | Equità       | Applicare lo stesso limite di richieste per ogni partecipante. Chi offre una GPU più veloce non acquisisce una precedenza automatica.                          |
| **P08** | Gestione     | Consentire al gestore di approvare e revocare nodi, verificare la copertura del modello e vedere tempi, errori e consumo aggregato senza leggere i testi.      |

## Esempio di configurazione

Su un PC con 16 GiB di RAM, il 25% equivale a un tetto di 4 GiB. La persona può concedere anche il 20% di CPU, 5 Mbit/s in uscita e nessuna GPU. Se il blocco minimo richiede 5 GiB, l’app mostra il motivo del rifiuto e lascia le quote invariate.

Esempio illustrativo. La percentuale di memoria indica il massimo concesso, senza obbligo di riservarlo subito. L’app distingue i limiti garantiti dalle stime.

## 3. Quando estendere la rete

**Decisione dopo il pilota.** Estendere la prova a più gruppi solo se il modello distribuito offre un vantaggio di accesso misurabile, i limiti locali tengono e l’interazione resta utilizzabile. La SRS definisce prove ripetibili per ciascuna condizione.

| **Esito**         | **Soglia proposta per il via libera**                                                                                                             | **Prove SRS** |
|-------------------|---------------------------------------------------------------------------------------------------------------------------------------------------|---------------|
| **Accesso reale** | Due nodi eseguono insieme un modello che nessuno dei due può caricare per intero entro le proprie quote. Un client senza GPU riceve la risposta.  | T01, T04      |
| **Correttezza**   | La generazione distribuita supera il confronto con un’esecuzione di riferimento dello stesso modello.                                             | T04           |
| **Controllo**     | Nessuna violazione dei limiti vincolanti. La pausa blocca nuovi incarichi entro 1 secondo e libera le risorse di calcolo entro 5 secondi.         | T02, T03      |
| **Leggerezza**    | A riposo il servizio usa al massimo 100 MiB di RAM e 1 KiB/s di traffico medio per nodo, nelle condizioni di prova.                               | T05           |
| **Esperienza**    | Con modello già caricato, almeno 95 richieste su 100 completate, primo token entro 10 s al 95° percentile e velocità mediana di almeno 3 token/s. | T06           |
| **Resilienza**    | Un guasto produce un esito esplicito, senza duplicare testo. Il gruppo respinge nodi revocati e versioni incompatibili.                           | T07, T08      |
| **Equità**        | Un partecipante che invia molte richieste non scavalca chi è già in attesa.                                                                       | T09           |

## Se una prova fallisce

Se il tempo dipende soprattutto dalla rete, ridurre i passaggi o restringere il gruppo alla rete locale e ripetere la prova. Se falliscono quote, isolamento o correttezza, bloccare l’estensione fino alla correzione. Conservare anche i risultati negativi.

## Scelte rinviate

Restano aperti la selezione del modello pubblico, gli eventuali incentivi e la gestione di nodi sconosciuti. Addestramento, pagamenti, app mobili e distribuzione dei singoli esperti di un modello sparso sono fuori dal primo rilascio.
