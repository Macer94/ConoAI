# SRS — Rete per l’inferenza distribuita

> Versione originale 0.1 — 17 dicembre 2026. Trascrizione Markdown della specifica originale di ConoAI (all’epoca Rete AI cooperativa). [Documento Word originale](originali/SRS_Rete_AI_v0.1.docx). I riferimenti a pagina 8 indicano la pagina del documento Word originale, non la paginazione del Markdown.

**Scopo.** Definire il comportamento verificabile della rete cooperativa descritta nel PRD 0.1. La prima versione genera testo con un modello autoregressivo a pesi aperti. Tutti i requisiti S sono proposti come obbligatori per il pilota. Le prove T ne determinano l’accettazione.

## 1. Architettura minima

| **Componente**              | **Responsabilità**                                                                                          | **Dati trattati**                                                       |
|-----------------------------|-------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------|
| **Client**                  | Seleziona il modello, converte il testo in token, richiede una sessione e presenta la risposta.             | Testo e cronologia locale, identificativi dei token.                    |
| **Coordinatore del gruppo** | Autorizza, registra capacità, gestisce la coda e prenota un percorso. Un solo processo con archivio locale. | Identità del gruppo, versioni, quote disponibili, lunghezze e tempi.    |
| **Esecutore**               | Carica un intervallo di strati, esegue il calcolo e inoltra il risultato al successivo.                     | Pesi locali, stato temporaneo della sessione e dati del proprio tratto. |

## S01 Separazione dei flussi

Client ed esecutore sono ruoli della stessa app. Il coordinatore emette un’autorizzazione di durata limitata. Dopo l’avvio, il client comunica direttamente con il primo e l’ultimo esecutore. Ogni esecutore comunica solo con i vicini autorizzati per la sessione e con il client per i comandi di controllo.

Il primo nodo riceve gli identificativi dei token e calcola le rappresentazioni iniziali. I nodi intermedi scambiano vettori numerici, detti attivazioni. L’ultimo sceglie il token successivo e lo invia al client, che lo restituisce al primo per il passo seguente. Con un solo esecutore il ciclo può rimanere locale al nodo.

## S02 Perimetro del pilota

Usare un gruppo su invito con collegamenti diretti verificati. Se un collegamento è impossibile, escludere il percorso. Il client può restare utilizzabile con connessioni in uscita. Il pilota esclude relay pubblici e inoltro dei tensori tramite il coordinatore.

Precedente tecnico. [<u>Borzunov et al., NeurIPS 2023</u>](https://arxiv.org/abs/2312.08361) descrivono il partizionamento tra dispositivi eterogenei in Petals. La scelta del coordinatore unico è una semplificazione proposta per questo pilota.

## 2. Capacità del dispositivo e limiti locali

**S03 Consenso e profilo.** Al primo avvio abilitare solo il client. Prima di prove di calcolo o download mostrare durata, dimensione e destinazione. Dopo il consenso misurare per massimo 60 s un blocco campione, con i limiti già attivi. Ripetere la misura se cambiano motore, driver o configurazione.

| **Risorsa**             | **Quota mostrata**                                                                                          | **Regola applicata da S04**                                                                                                                                      |
|-------------------------|-------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **CPU**                 | Percentuale della capacità logica totale. Su 8 processori logici, il 25% vale 2 secondi di CPU per secondo. | Applicare una quota del sistema operativo su finestre di 1 s. Includere tutti i processi del servizio di condivisione.                                           |
| **GPU**                 | Disattivata, attiva o percentuale di tempo, se controllabile.                                               | Abilitare la percentuale solo con un limite verificabile. Se manca, richiedere consenso esplicito alla modalità senza tetto di calcolo o lasciare la GPU spenta. |
| **RAM e memoria video** | GiB o percentuale della capacità fisica. Indicare il valore effettivo in GiB.                               | Conteggiare pesi, cache e memoria di lavoro. Su memoria unificata usare un bilancio unico, senza sommare RAM e VRAM.                                             |
| **Disco**               | GiB destinati ai file del modello.                                                                          | Includere file temporanei e download parziali. Rifiutare l’operazione se supera la quota.                                                                        |
| **Rete**                | Mbit/s separati per invio e ricezione. Mostrare anche i byte trasferiti.                                    | Limitare i byte applicativi con crediti di ricezione e regolazione in invio. Includere pesi e controllo. Finestra di 10 s con tolleranza di un frame da 16 KiB.  |

## S04 Applicazione delle quote

Il servizio locale ha priorità sul coordinatore. Se una quota richiesta non è applicabile, disabilitare il ruolo interessato e segnalarlo. Il client ha contatori separati. La quota di rete della condivisione esclude intestazioni di trasporto e ritrasmissioni, da mostrare a parte quando misurabili.

## S05 Pausa e riduzione

Alla pausa o se una nuova quota rende il lavoro incompatibile, bloccare gli incarichi entro 1 s, annullare il lavoro e scaricare i pesi dalla memoria entro 5 s. Su batteria sospendere per impostazione iniziale. Riprendere solo su comando. Mantenere i file su disco finché l’utente ne consente la conservazione.

## 3. Assegnazione dei blocchi

**S06 Profilo di esecuzione.** Ogni motore espone le stesse operazioni di prova, caricamento, elaborazione, annullamento e rilascio. Registrare architettura, motore e versione, formati numerici, memoria utilizzabile, tempi per blocco, banda utile e latenza. Il nome commerciale del dispositivo non determina il ruolo.

| **Profilo**              | **Prima prova proposta**                                 | **Esito ammesso**                                                     |
|--------------------------|----------------------------------------------------------|-----------------------------------------------------------------------|
| **CPU x86-64**           | Linux, esecuzione di riferimento con pesi quantizzati.   | Client o blocco compatibile entro i limiti di tempo.                  |
| **GPU dedicata**         | Linux, GPU con motore CUDA, RAM e VRAM misurate a parte. | Uno o più strati contigui, inclusi gli estremi se compatibili.        |
| **Memoria unificata**    | ARM64 con CPU e GPU nello stesso spazio di memoria.      | Prova di ammissione con budget unico. Calcolo facoltativo nel pilota. |
| **Dispositivo limitato** | Nessuna GPU, memoria insufficiente o rete intermittente. | Solo client, con motivazione visibile. Nessun peso da scaricare.      |

## S07 Verifica della memoria

Per ciascuna area di memoria, il picco stimato deve includere pesi residenti, cache di chiavi e valori per il contesto massimo prenotato, buffer, motore e costi di caricamento. Ammettere il blocco se il picco rientra nel minore fra quota residua e memoria libera utilizzabile, con un margine iniziale del 10%. Verificare di nuovo sul nodo prima della conferma.

**Esempio.** Con 8 GiB di quota residua e 10 GiB liberi sono utilizzabili 7,2 GiB. Un blocco con 5,0 GiB di pesi, 1,3 GiB di cache e 0,7 GiB per motore e buffer rientra. Se la cache prevista sale a 2 GiB, occorre un blocco più piccolo o un altro nodo.

## S08 Compatibilità del modello

Un manifesto firmato specifica revisione, licenza ammessa dal gruppo, tokenizer, quantizzazione, ordine degli strati, formati ai confini e hash dei file. Ogni nodo scarica dalla fonte autorizzata solo i file assegnati, li verifica e li riusa. Una versione diversa o una copertura incompleta impediscono l’avvio.

## Prima assegnazione a rete vuota

Il coordinatore usa i profili iniziali per confrontare i tagli possibili tra strati secondo S09 e S10. Propone a ciascun nodo intervallo e dimensione da scaricare. Solo dopo il consenso e una prova locale completa registra il blocco come pronto. Se un nodo si ritira, conserva gli intervalli validi e cerca prima un sostituto per gli strati scoperti.

## 4. Scelta del percorso e costo della rete

**S09 Percorsi ammessi.** Considerare prima un esecutore che ospiti tutto il modello, poi combinazioni di due o tre esecutori già pronti. Ogni percorso deve coprire tutti gli strati in ordine, una sola volta, comprese le operazioni iniziali e finali. Escludere nodi scaduti, occupati, irraggiungibili o incompatibili con il gruppo.

**S10 Stima del tempo.** Per ogni percorso sommare attesa prevista, preparazione del prompt e tempo per i token successivi. Stimare separatamente il primo token e ogni passo seguente. A parità di modello selezionare il tempo totale minore. Entro il 10% dal minimo, preferire meno passaggi e poi meno byte.

| **Voce**           | **Stima per una richiesta di N token in uscita, con N ≥ 1**                                                                                                                    |
|--------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Primo token**    | Coda e apertura dei canali, più tempi di calcolo e trasferimento dell’intero prompt fino al ritorno del primo token.                                                           |
| **Token seguenti** | Per ogni passo sommare calcolo dei blocchi, propagazione, serializzazione e trasferimenti, incluso il ritorno tramite client. Moltiplicare il valore medio previsto per N − 1. |
| **Singolo invio**  | Usare i byte divisi per la banda utile in byte/s, più la latenza in una direzione. In prima stima usare metà del tempo di andata e ritorno su un collegamento simmetrico.      |

## Quanto costa un passaggio aggiuntivo

Se ogni token produce 4.096 valori da 2 byte, un confine tra due nodi trasferisce **8 KiB per token**. Con 512 token iniziali il primo invio vale 4 MiB. A 20 Mbit/s utili occorrono circa 1,68 s per trasferirli. Ogni passo successivo richiede circa 3,28 ms di sola trasmissione, oltre a latenza e calcolo.

Con 128 token in uscita, il volume teorico a quel confine è (512 + 127) × 8 KiB, ossia **4,99 MiB**. Due confini uguali portano il volume a 9,98 MiB. L’esempio esclude intestazioni, comandi, ritorno dei token e ritrasmissioni.

## S11 Pesi e stato della sessione

Caricare i pesi prima di dichiarare pronto il nodo. Conservare la cache di ciascuno strato sul nodo che lo esegue. Mantenere il percorso per l’intera richiesta. Nessun download di pesi e nessuna interrogazione del registro per singolo token.

Dopo 5 minuti senza richieste, liberare la memoria dei pesi e segnalare lo stato di attesa. Conservare sul disco i blocchi autorizzati. Alla richiesta successiva stimare il tempo di ricarica, riattivare i nodi necessari e prenotare solo quando sono pronti.

## 5. Protocollo e gestione delle interruzioni

**S12 Contratto minimo.** Ogni messaggio include versione, tipo, identificativo della richiesta e scadenza. Dopo la prenotazione includere anche sessione e mittente autorizzato. Rifiutare versioni sconosciute, dati fuori sequenza e dimensioni incompatibili prima di allocare i buffer.

| **Messaggio**           | **Campi specifici**                                                               | **Effetto o risposta**                                                                    |
|-------------------------|-----------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------|
| **REGISTER / PING**     | Identità, profilo, intervalli pronti, disponibilità e versione del manifesto.     | Aggiornare il registro ogni 15 s o al cambio di stato. Escludere dopo 45 s senza rinnovo. |
| **REQUEST**             | Modello, token di ingresso, limite di uscita e gruppo. Solo conteggi per i token. | Restituire posizione, stima o motivo del rifiuto.                                         |
| **RESERVE / ACK**       | Intervallo, budget, contesto, scadenza e vicini.                                  | Prenotare per 5 s. Con un rifiuto liberare tutti gli altri blocchi.                       |
| **START**               | Percorso confermato, autorizzazione firmata e limiti.                             | Avviare solo dopo tutti gli ACK. Durata massima di sessione di 300 s.                     |
| **INPUT / ACT / TOKEN** | Indice del passo, forma, formato, lunghezza e frammento di dati.                  | Trasferire in ordine. Il client mostra una volta sola ogni token confermato.              |
| **CANCEL / END**        | Causa e indice dell’ultimo token confermato.                                      | Arrestare e liberare la cache. Una ripetizione del comando ha lo stesso effetto.          |

## S13 Coda e prenotazione

Consentire una sola richiesta in corso o in coda per identità e una sessione attiva per esecutore. Servire in ordine di arrivo le richieste compatibili. Oltre 20 richieste in attesa restituire CODA_PIENA. Dopo 30 s senza assegnazione restituire ATTESA_SCADUTA. Se manca la copertura anche includendo i blocchi riattivabili, restituire MODELLO_ASSENTE.

## S14 Perdita di un partecipante

Dopo 15 s senza dati né segnale di attività durante il calcolo, chiudere con NODO_PERSO. I nodi attivi inviano un segnale diretto ogni 5 s se non ci sono dati. Liberare lo stato entro 5 s dalla chiusura. Se cade il coordinatore, proseguire le sessioni autorizzate fino alla scadenza e rifiutare i nuovi avvii. Un nuovo tentativo riparte dal prompt in una sessione distinta.

## 6. Fiducia, dati e osservabilità

**S15 Identità e trasporto.** Usare canali autenticati reciprocamente con [<u>TLS 1.3, RFC 8446</u>](https://www.rfc-editor.org/rfc/rfc8446.html). Ammettere solo identità approvate dal gestore. Vincolare l’autorizzazione firmata a sessione, identità, gruppo, modello, ordine dei nodi e scadenza. Rifiutare riutilizzi su altre sessioni.

Il gestore può revocare un nodo. Il registro lo esclude subito dalle nuove prenotazioni e invia la revoca ai partecipanti raggiungibili, che interrompono la sessione. In caso di isolamento del registro la revoca può tardare fino alla scadenza dei 300 s. Mostrare al gestore le revoche in attesa di conferma.

## S16 Informativa prima dell’invio

Come evidenziano le [<u>indicazioni sulla riservatezza di Petals</u>](https://github.com/bigscience-workshop/petals#readme), la partecipazione di altri computer richiede una scelta consapevole. Il client mostra il gruppo e raccoglie conferma prima di inviare dati. Se cambia il gruppo, chiedere un nuovo consenso.

**Testo proposto per l’app.** “Il primo computer può ricostruire la domanda e l’ultimo conosce i token della risposta. Anche i dati intermedi possono rivelare informazioni. Usa soltanto testi di prova privi di dati personali o riservati. Puoi annullare prima dell’invio.”

## S17 Isolamento e conservazione

Eseguire il motore con privilegi minimi e accesso limitato alla cartella del modello. Accettare solo operazioni predefinite e artefatti verificati. Non eseguire codice ricevuto da altri nodi. Disattivare salvataggio delle conversazioni, file di debug con contenuti e riuso della cache tra sessioni.

La cifratura protegge il transito. Un esecutore compromesso può osservare i dati che elabora o alterare il risultato. Il pilota presuppone partecipanti fidati. Il confronto con un riferimento in laboratorio non certifica ogni risposta dal vivo.

## S18 Misure minime

Mostrare sul dispositivo quote, uso corrente, byte per direzione e stato. Per il gruppo raccogliere conteggi di esito, tempi, volumi e numero di nodi per percorso. Eliminare gli eventi tecnici entro 24 ore e conservare solo aggregati senza identificativi per 30 giorni. Escludere testo, token e attivazioni dai registri.

## 7. Piano di collaudo e tracciabilità

Usare due esecutori diversi, uno CPU e uno GPU, più un client senza GPU. Preparare una macchina di riferimento capace di ospitare il modello completo. Registrare configurazione, revisioni, quote e condizioni di rete. Una prova supera il collaudo solo se soddisfa tutte le condizioni della riga.

<table>
<colgroup>
<col style="width: 8%" />
<col style="width: 21%" />
<col style="width: 69%" />
</colgroup>
<thead>
<tr class="header">
<th><strong>Test</strong></th>
<th><strong>Requisiti</strong></th>
<th><strong>Procedura ed esito atteso</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><strong>T01</strong></td>
<td>P01, P03<br />
S01–03, S06</td>
<td>Installare su client, CPU e GPU. Nessuna offerta prima del consenso. Negare l’invio e verificare zero dati di inferenza. Con consenso, ottenere una risposta dal client senza pesi. Escludere un collegamento irraggiungibile.</td>
</tr>
<tr class="even">
<td><strong>T02</strong></td>
<td>P02, P03<br />
S03–04, S07</td>
<td>Saturare le risorse per 10 min. Misurare quote e picchi con contatori indipendenti. Provare memoria unificata con un profilo simulato e un limite non applicabile. Nessuno sforamento oltre la tolleranza di S04 e nessun doppio conteggio.</td>
</tr>
<tr class="odd">
<td><strong>T03</strong></td>
<td>P05<br />
S04–05, S18</td>
<td>Ripetere 10 volte pausa, riduzione incompatibile e passaggio a batteria. Verificare blocco entro 1 s e rilascio entro 5 s. Controllare i contatori e la cancellazione dei pesi su richiesta.</td>
</tr>
<tr class="even">
<td><strong>T04</strong></td>
<td>P01, P04<br />
S06–11</td>
<td>Dimostrare che il modello eccede la quota di ciascun esecutore. Eseguire i 20 casi di riferimento definiti a pagina 8. Verificare percorso, copertura e correttezza.</td>
</tr>
<tr class="odd">
<td><strong>T05</strong></td>
<td>P05, P08<br />
S11–12, S18</td>
<td>Per 30 min tenere attivo il servizio registrato, senza pesi residenti, interfaccia chiusa e nessun lavoro. Verificare picco RAM e medie di CPU e traffico secondo pagina 8.</td>
</tr>
<tr class="even">
<td><strong>T06</strong></td>
<td>P04, P08<br />
S09–13, S18</td>
<td>Eseguire il carico di pagina 8. Confrontare stima e tempi reali, byte per tratta e numero di passaggi. Verificare assenza di download e di chiamate al registro per token.</td>
</tr>
<tr class="odd">
<td><strong>T07</strong></td>
<td>P04–06<br />
S01, S12–14</td>
<td>Annullare, poi in prove distinte scollegare un nodo e il registro. Verificare tempi di S14, testo parziale senza duplicati, chiusura esplicita e completamento con il solo registro assente.</td>
</tr>
<tr class="even">
<td><strong>T08</strong></td>
<td>P01, P08<br />
S08, S15–18</td>
<td>Provare file alterato, versione errata, identità revocata e sessione scaduta. Rifiutare tutti i casi. Cercare una frase sentinella e i suoi token nei log. Verificare le scadenze con orologio simulato.</td>
</tr>
<tr class="odd">
<td><strong>T09</strong></td>
<td>P06, P07<br />
S12–13</td>
<td>Accodare tre identità compatibili e ripetere la prima richiesta. Verificare ordine, assenza di doppia prenotazione, coda piena, scadenza e modello assente con i relativi codici.</td>
</tr>
</tbody>
</table>

## 8. Misure e decisione sul prototipo

**Configurazione comune.** Scegliere una revisione a pesi aperti che consenta il test previsto. Fissare prima delle prove manifesto, tokenizer, quantizzazione, motore e campionamento deterministico. Per ogni collegamento imporre 20 Mbit/s utili per direzione, 30 ms di andata e ritorno e nessuna perdita indotta.

## Criteri di accettazione

<table>
<colgroup>
<col style="width: 21%" />
<col style="width: 78%" />
</colgroup>
<thead>
<tr class="header">
<th><strong>Prova</strong></th>
<th><strong>Metodo e soglia proposta</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><strong>T04<br />
Correttezza</strong></td>
<td>Usare 20 prompt pubblici fissati in anticipo e 32 passi per prompt. Fornire a entrambi i sistemi lo stesso prefisso di riferimento a ogni passo. Richiedere almeno 634 coincidenze su 640 per il token più probabile e nessun valore numerico non finito. Analizzare ogni scarto per motore.</td>
</tr>
<tr class="even">
<td><strong>T05<br />
Riposo</strong></td>
<td>Per ogni esecutore misurare il servizio e i processi figli. Picco di memoria residente ≤ 100 MiB, CPU media ≤ 1% di un core e somma di traffico in entrata e uscita ≤ 1 KiB/s in media, misurata sul collegamento dedicato.</td>
</tr>
<tr class="odd">
<td><strong>T06<br />
Interazione</strong></td>
<td>Dopo 5 richieste di riscaldamento eseguire 100 richieste consecutive, una alla volta, da 512 token in ingresso e 128 in uscita, forzando la lunghezza di prova. Richiedere almeno 95 risposte complete.</td>
</tr>
<tr class="even">
<td><strong>T06<br />
Tempi</strong></td>
<td>Dal comando di invio al primo token visibile, il 95° valore in ordine crescente sui 100 tentativi deve essere ≤ 10 s. Contare come infinito ogni tentativo fallito. Sulle risposte complete, mediana di 127 diviso i secondi tra primo e ultimo token ≥ 3 token/s.</td>
</tr>
</tbody>
</table>

## Esperimenti successivi

Ripetere T06 a 100 ms di andata e ritorno e a 5 Mbit/s. Riportare a parte il costo del primo download e del caricamento. Confrontare a parità di modello uno, due e tre esecutori dove possibile, indicando i casi impossibili per memoria. Misurare anche i joule per risposta se sono disponibili strumenti affidabili.

**Sparsità.** In [<u>Mixtral of Experts</u>](https://arxiv.org/abs/2401.04088) il modello seleziona solo alcuni esperti per token. Provare prima esperti dello stesso strato sul medesimo nodo. Valutare la distribuzione separata solo se riduce il tempo totale a qualità invariata, misurando anche memoria, traffico e attese.

Per ogni test registrare esito, configurazione, valori osservati e anomalie. Un test non eseguito resta aperto. Nessuna soglia di questa versione costituisce una prestazione già misurata.
