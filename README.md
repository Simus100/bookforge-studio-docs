<p align="center"><img src="docs/immagini/studio.svg" alt="BookForge Studio" width="108"></p>

<h1 align="center">BookForge Studio</h1>
<p align="center"><strong>Scrivi il romanzo scena per scena, ascolta come suona<br>e scegli quali revisioni far entrare nel manoscritto.</strong></p>

<p align="center">
<img alt="versione 1.0.0-beta.8" src="badges/versione.svg">
<img alt="ascolto voci locali" src="badges/ascolto.svg">
<img alt="AI facoltativa" src="badges/ai.svg">
<img alt="lingua italiano" src="badges/lingua.svg">
<img alt="licenza proprietaria" src="badges/licenza.svg">
</p>

<p align="center">
<a href="#studio-e-suite">Studio e Suite</a> ·
<a href="#regia-del-libro">Regia</a> ·
<a href="#tre-modalità-di-consegna">AI</a> ·
<a href="#come-funziona-la-revisione">Revisione</a> ·
<a href="docs/guida.md">Guida illustrata</a>
</p>

---

**BookForge Studio** è un ambiente di scrittura e revisione per chi lavora su romanzi, racconti e serie. Puoi cominciare da una pagina vuota o da un manoscritto già scritto, ascoltare un capitolo e raccogliere le correzioni mentre leggi. Con la **Suite** puoi anche disporre le scene su una tavola, consultare le regole del mondo narrativo e chiedere una nuova stesura a un modello linguistico.

La [skill BookForge](https://github.com/Simus100/BookForge-docs) fornisce il metodo editoriale. Studio e Suite ti danno uno spazio in cui mettere alla prova le proposte sul testo e decidere quali conservare.

> **Documentazione pubblica** · Per una dimostrazione o per richiedere i sorgenti, scrivi a [Simone Macelloni](mailto:admin@universalis.it).

![Il manoscritto al centro e, sulla destra, una correzione da confrontare con il testo originale](docs/screenshots/revisione-chiara.png)

*Esempio di revisione in Studio con un testo dimostrativo.*

## Una revisione in cuffia

Al terzo ascolto di un dialogo ti accorgi che padre e figlia usano le stesse parole. Premi **Annota qui** sulla battuta della figlia. Studio ferma la lettura e aggancia la nota alla frase. Scrivi «Lei ha già deciso di partire. Falle evitare la domanda» e riprendi l’ascolto.

| | Testo |
|---|---|
| Originale | «Hai preso il biglietto?» «Sì, papà. Ho deciso di partire domattina.» |
| Variante | «Hai preso il biglietto?» «La sveglia in cucina funziona ancora?» |

La seconda battuta lascia al lettore il compito di intuire la partenza. Se la sveglia è già comparsa nel libro, può anche richiamare una scena precedente. Se quel dettaglio stona, puoi scartare la variante e conservare l’originale.

### Leggere al proprio ritmo

In Studio puoi importare testo semplice o Markdown, passare da un capitolo all’altro e richiudere i pannelli laterali. Il lettore vocale evidenzia la frase in corso. Puoi tornare indietro di una frase, rallentare la voce o interrompere lo scorrimento. Una volta scaricate le voci locali compatibili, la sintesi avviene sul computer.

<details>
<summary>Guarda la lettura in tema scuro e la revisione su smartphone</summary>

<p align="center"><img src="docs/screenshots/modalita-scura.png" alt="Manoscritto e strumenti di lettura nel tema verde scuro" width="100%"></p>
<p align="center"><img src="docs/screenshots/mobile-revisioni.png" alt="Schede di revisione a tutta larghezza sul telefono" width="340"></p>

</details>

## Studio e Suite

| Ambiente | A chi serve | Funzioni principali |
|---|---|---|
| Studio locale | A chi scrive e rilegge sul proprio computer | Capitoli, voci locali, annotazioni e revisione asincrona |
| Suite locale con Regia | A chi pianifica e riorganizza la storia | Scene, schede del mondo, stesura assistita e confronto delle proposte |
| Suite online | Agli utenti autorizzati dall’autore | Accesso via browser e libreria associata all’account |

Le librerie dei diversi ambienti sono separate. Per trasferire un libro conserva un backup del progetto e verifica che la destinazione supporti le sue schede e la struttura delle scene.

## Regia del libro

![Due capitoli con scene da raccordare dopo lo spostamento](docs/screenshots/regia.png)

Immagina di voler aprire il romanzo con la partenza della figlia e raccontare solo dopo la cena con il padre. In **Regia** ogni scena ha una posizione, un punto di vista e un obiettivo. Puoi provare un nuovo ordine e capire dove intervenire.

1. **Dividi il capitolo** al cursore per isolare la cena e la partenza. Se parti da una scaletta, crea direttamente le schede vuote.
2. **Sposta la scena** trascinandola o scegliendo il capitolo e la posizione con il comando *Sposta*.
3. **Rileggi i raccordi evidenziati**. Ora il lettore conosce già la destinazione della figlia. La cena può ruotare intorno a ciò che il padre sospetta.
4. **Riadatta il passaggio** a mano oppure chiedi una variante. Confrontala con la scena di partenza prima di accettarla.

Per una prima stesura scegli **Scrivi** sulla singola scena o **Scrivi capitolo** per lavorare su più scene insieme. Indica l’intenzione narrativa e la lunghezza desiderata. Dopo la tua approvazione, **Prossima stesura** porta alla prima parte ancora vuota.

## Che cosa sa il modello del tuo libro?

La Suite ti mostra i riferimenti scelti prima della consegna. Per un dialogo puoi includere il profilo dei due interlocutori e lasciare fuori la geografia del romanzo. Per una fuga attraverso la città, la mappa descritta nelle note può diventare il riferimento principale.

| Materiale | Come lo usi nella Suite |
|---|---|
| **Carta del libro** | Definisci premessa, lettore, voce e vincoli. Accompagna il testo di lavoro anche quando escludi la Bibbia. |
| **Bibbia** | Correggi le note per sezione, controlla i riferimenti inclusi e la stima dei token. Puoi scaricare la selezione in Markdown prima di inviarla. |
| **Stato BookForge** | Importa il registro 2.0, modifica i campi consentiti e scarica il JSON aggiornato o la versione leggibile in Markdown. I dati tecnici e storici restano protetti. |
| **Worldbuilding** | Rivedi luoghi, personaggi e regole del mondo nei file JSON, Markdown o TXT. Esporta i riferimenti modificati dalla libreria. |
| **Taccuino** | Conserva idee private e soluzioni alternative fuori dalle richieste al modello. È incluso nel backup completo. |

## Tre modalità di consegna

Puoi scrivere e correggere a mano per tutto il tempo che vuoi. Quando desideri una proposta, la Suite offre tre modalità di consegna.

| Modalità | Come funziona | Quando sceglierla |
|---|---|---|
| **Manuale e asincrona** | Scarichi le richieste, le consegni tu a un assistente e importi le risposte strutturate. | Vuoi raccogliere le note senza collegare un servizio o riprendere la revisione più tardi. |
| **Assistente collegato** | Un assistente compatibile con MCP, come ChatGPT con il collegamento configurato, legge le richieste condivise e restituisce le proposte. | Vuoi discutere una scena in chat e tornare alla Suite per valutarla. |
| **Provider personale** | Scegli servizio, indirizzo, modello ed eventuale chiave API. Sono supportati OpenAI, OpenRouter e servizi compatibili con Chat Completions, anche locali. | Vuoi scegliere direttamente il modello che prepara la stesura o la revisione. |

Per i servizi locali contano i permessi di rete del browser e la compatibilità del server. I provider esterni possono applicare costi e conservare i testi ricevuti. Verifica il destinatario prima di confermare l’invio.

## Come funziona la revisione

Ecco il percorso manuale in Studio. Puoi raccogliere più richieste e consegnarle insieme.

```mermaid
flowchart TD
    A[Leggi e seleziona] --> B[Scrivi la tua indicazione]
    B --> C[Esporta il pacchetto JSON]
    C --> D[AI esterna]
    F[Skill BookForge e regole del libro] --> D
    D --> E[Importa le proposte]
    E --> G[Confronta e approva]
    G --> A
```

1. **Leggi o ascolta** il capitolo e seleziona il passaggio da rivedere.
2. **Aggiungi la tua richiesta**, per esempio: «Rendi il dialogo meno esplicativo, mantenendo la voce del personaggio».
3. **Esporta le richieste**. Il file include anche i capitoli interessati per fornire contesto all’AI.
4. **Allega il pacchetto all’assistente che preferisci**, usando eventualmente la skill [BookForge](https://github.com/Simus100/BookForge-docs). Puoi continuare a leggere mentre la revisione viene svolta.
5. **Importa la risposta strutturata**. Le proposte compaiono accanto alle tue annotazioni.
6. **Confronta, approva oppure archivia**. L’importazione, da sola, non modifica il manoscritto.

### Se il testo cambia nel frattempo

La riscrittura rimane un lavoro generativo dell’AI esterna. Studio gestisce in modo strutturato l’esportazione e l’applicazione: verifica libro, pacchetto, richiesta e testo originale, quindi applica esattamente la sostituzione approvata.

Se hai cambiato il brano nel frattempo, oppure due interventi si sovrappongono, la sostituzione viene bloccata e segnalata. L’app non risolve il conflitto inventando una nuova versione del testo.

Il pacchetto contiene un modello di risposta e un JSON Schema. I formati sono `bookforge.requests.v1` e `bookforge.responses.v1`.

## Dati e controllo dell’autore

**Per continuare a lavorare in Suite**, salva le bozze e scarica il backup JSON del progetto. Le bozze separate restano fuori dal backup. Per mantenere la struttura delle scene, ripristina il progetto in una versione dotata di Regia.

**Per condividere un estratto**, esporta il capitolo confermato o i singoli riferimenti necessari. Controlla il contenuto prima della consegna, perché il pacchetto di revisione può includere capitoli interi e il backup completo contiene anche gli appunti privati.

Leggi la [guida alle funzioni](docs/guida.md), segui [un esempio di lavoro](docs/panoramica.md) oppure consulta le [note su verifiche e limiti](docs/NOTE_METODOLOGICHE.md).

## Autore e progetto

BookForge Studio fa parte del [portfolio di Simone Macelloni](https://github.com/Simus100). Lo sviluppo ha utilizzato assistenza AI sotto la direzione dell’autore. Le schermate mostrano testi dimostrativi.

## Proprietà e accesso ai sorgenti

© 2025–2026 Simone Macelloni. Tutti i diritti riservati.

**BookForge Studio è un progetto proprietario.** Questo repository pubblico contiene documentazione e immagini dimostrative. I sorgenti, le istruzioni operative della skill e i pacchetti di distribuzione sono riservati.

Per richiedere il codice sorgente, contatta direttamente l’autore **Simone Macelloni** all’indirizzo **[admin@universalis.it](mailto:admin@universalis.it)**. Indica il progetto, l’uso previsto e l’eventuale contesto professionale o di ricerca. L’accesso è soggetto ad autorizzazione scritta.

La pubblicazione della documentazione non concede una licenza open source sul software. Rimangono salvi i diritti previsti dalla legge e dai termini della piattaforma. I materiali di terzi restano soggetti alle rispettive licenze.
