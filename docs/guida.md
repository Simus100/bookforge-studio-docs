# BookForge Studio · Guida illustrata

[Presentazione](../README.md) · [Note metodologiche](NOTE_METODOLOGICHE.md)

## Leggere e ascoltare in Studio

### Lavorare sul testo

- **Manoscritto al centro**, con navigazione per capitoli e pannelli laterali richiudibili.
- **Importazione TXT e Markdown** come testo semplice, creazione di nuovi capitoli e modifica manuale.
- **Selezione di un brano e annotazione contestuale**: spiega cosa migliorare e cosa preservare.
- **Richieste organizzate** per voce, ritmo, dialoghi, continuità, chiarezza, refusi o revisione libera.
- **Carta del libro** con indicazioni editoriali condivise nelle esportazioni.
- **Tre temi: Chiaro, Verde e Nero**, con preferenza conservata nel browser e dimensione del testo regolabile.
- **Layout adattabile**: revisioni più leggibili, navigazione dei capitoli compatta su tablet e schede a tutta larghezza su smartphone.

### Supervisionare le proposte

- **Esportazione delle richieste in JSON** con originale, commento, contesto, identificativi e formato di risposta.
- **Importazione delle riscritture** restituite da un’AI esterna, da file o incollando il JSON.
- **Confronto visivo** delle parti rimosse e aggiunte, con motivazione dell’intervento.
- **Approvazione esplicita** prima di sostituire il testo; possibilità di archiviare una richiesta.
- **Controllo dei conflitti** se il brano cambia o un altro intervento modifica una selezione sovrapposta.
- **Importazioni ripetibili senza duplicazioni**, annullamento dell’ultima operazione e backup del progetto.

### Ascoltare il testo

- **Sintesi vocale sul computer**, con modelli scaricabili e audio conservato localmente.
- **Evidenziazione della frase in ascolto** collegata al segmento audio effettivamente riprodotto.
- **Pausa, ripresa, frase precedente e successiva**, velocità e scorrimento automatico disattivabile.
- **Annota qui** per fermare la lettura e lasciare una richiesta sulla frase corrente.
- **Preparazione anticipata e cache dell’audio**, con modelli mantenuti in memoria durante l’uso.
- **Scelta automatica fra le voci installate** sulla base delle prestazioni misurate.

## Tre temi per leggere

![BookForge Studio in modalità scura](screenshots/modalita-scura.png)

*Il verde scuro usa toni riposanti e accenti salvia; il tema nero offre superfici neutre e testo chiaro. Il selettore in alto a destra passa fra Chiaro, Verde e Nero e ricorda la preferenza. I temi si applicano a manoscritto, annotazioni, moduli di modifica e lettore vocale.*

![BookForge Studio nel tema nero](screenshots/modalita-nera.png)

<details>
<summary>Anteprima delle revisioni su smartphone</summary>

<img src="screenshots/mobile-revisioni.png" alt="Vista mobile: capitoli in alto, lettura e revisioni a tutta larghezza" width="390">

</details>

## Voci locali e prestazioni

| Profilo | Motore | Impiego previsto | Stato |
|---|---|---|---|
| **Leggera · Paola** | Piper, italiano medium | Lettura su CPU, senza GPU dedicata | Sintesi e riproduzione verificate |
| **Essenziale · Riccardo** | Piper, italiano x_low | Modello più piccolo per macchine meno potenti | Sintesi e riproduzione verificate |
| **Studio · Narratore** | Qwen3-TTS 1.7B CustomVoice | Narrazione generativa con GPU NVIDIA/CUDA compatibile | Integrazione presente; collaudo GPU ancora da effettuare |

Le voci si scaricano dalle impostazioni di ascolto. Dopo l’installazione, la sintesi avviene localmente senza un servizio TTS cloud. Il download dei modelli e l’installazione delle dipendenze richiedono Internet.

L’installazione di Studio è facoltativa e può richiedere diversi GB. Verifica la GPU ed esegue una breve sintesi locale prima di rendere il modello selezionabile. Naturalezza, accento italiano e fluidità vanno provati sul proprio manoscritto e hardware.

L’audio viene generato per frase, così l’evidenziazione segue il testo pronunciato. Il primo caricamento è più lento; le frasi successive riutilizzano il modello. Questo approccio è pensato per la revisione e non offre ancora la continuità prosodica di una produzione per paragrafi con allineamento fonetico.

## Lavorare con la Suite

- **Regia e AI** permette di pianificare, scrivere e spostare scene. Le proposte richiedono l’approvazione dell’autore.
- **Organizza** riunisce le note della Bibbia, lo stato del progetto e i documenti del mondo narrativo. Il registro può essere esportato in JSON con una vista leggibile in Markdown.
- **Revisiona** permette di preparare una richiesta singola o un gruppo. Il contesto facoltativo si può selezionare in automatico, per intero o voce per voce.
- **Esporta** permette di scaricare un documento, il manoscritto confermato o un backup comprensivo di appunti.

Sul telefono, seleziona un brano e tocca **Revisiona** sulla barra inferiore. Una breve anteprima aiuta a verificare il testo anche se l’evidenziazione del browser scompare.

## Compatibilità

Studio locale e Suite hanno requisiti diversi. La disponibilità delle voci dipende dall’hardware e dall’ambiente scelto. Prima di affidare il testo a un servizio esterno, verifica i dati inviati e le condizioni del fornitore. I modelli vocali, le voci e i componenti di terzi conservano le proprie licenze.

## Proprietà e accesso ai sorgenti

© 2025–2026 Simone Macelloni. Tutti i diritti riservati.

**BookForge Studio è un progetto proprietario.** Questo repository pubblico contiene documentazione e immagini dimostrative. I sorgenti, le istruzioni operative della skill e i pacchetti di distribuzione sono riservati.

Per richiedere il codice sorgente, contatta direttamente l’autore **Simone Macelloni** all’indirizzo **[admin@universalis.it](mailto:admin@universalis.it)**. Indica il progetto, l’uso previsto e l’eventuale contesto professionale o di ricerca. L’accesso è soggetto ad autorizzazione scritta.

La pubblicazione della documentazione non concede una licenza open source sul software. Rimangono salvi i diritti previsti dalla legge e dai termini della piattaforma. I materiali di terzi restano soggetti alle rispettive licenze.
