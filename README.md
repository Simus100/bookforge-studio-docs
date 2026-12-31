<p align="center"><img src="docs/immagini/studio.svg" alt="BookForge Studio" width="76"></p>

<h1 align="center">BookForge Studio</h1>
<p align="center"><strong>Leggi. Ascolta. Annota. Decidi.</strong></p>
<p align="center">Scrittura e revisione del manoscritto sotto il controllo dell’autore.</p>

[Studio e Suite](#studio-e-suite) · [Revisione](#come-funziona-la-revisione) · [Note metodologiche](docs/NOTE_METODOLOGICHE.md) · [Guida illustrata](docs/guida.md)

**Versione 1.0.0-beta.8** · Documentazione pubblica · Software proprietario

> Per richiedere il codice sorgente o una dimostrazione, scrivi all’autore Simone Macelloni a [admin@universalis.it](mailto:admin@universalis.it).

![Il manoscritto al centro e, sulla destra, una correzione da confrontare con il testo originale](docs/screenshots/revisione-chiara.png)

*Esempio di revisione in Studio con un testo dimostrativo.*

## Perché questo progetto

Leggendo ad alta voce un dialogo, ti accorgi che due personaggi parlano allo stesso modo. Selezioni una battuta, spieghi cosa vuoi preservare e continui la lettura. Quando arriva la proposta, puoi confrontare le parole cambiate e decidere se inserirle nel libro.

BookForge Studio raccoglie testo, ascolto e annotazioni nello stesso spazio. La [skill BookForge](https://github.com/Simus100/BookForge-docs) offre il metodo editoriale per lavorare su voce, struttura e continuità.

## Studio e Suite

| Ambiente | A chi serve | Funzioni principali |
|---|---|---|
| Studio locale | A chi scrive e rilegge sul proprio computer | Capitoli, voci locali, annotazioni e revisione asincrona |
| Suite locale con Regia | A chi pianifica e riorganizza la storia | Scene, schede del mondo, stesura assistita e confronto delle proposte |
| Suite online | Agli utenti autorizzati dall’autore | Accesso via browser e libreria associata all’account |

Le librerie dei diversi ambienti sono separate. Per trasferire un libro conserva un backup del progetto e verifica che la destinazione supporti le sue schede e la struttura delle scene.

## Regia del libro

![Due capitoli con scene da raccordare dopo lo spostamento](docs/screenshots/regia.png)

Organizza il capitolo in scene, assegna a ciascuna un obiettivo e un punto di vista. Se sposti una scena, la Regia ti aiuta a riconoscere i raccordi da rileggere. Puoi poi richiedere una variante e valutarla prima di modificare il testo.

La Suite permette di lavorare senza un collegamento AI diretto, usare un assistente collegato oppure configurare un provider personale. Puoi esaminare i riferimenti scelti, aggiungere una scheda e controllare la stima dei token prima di inviare.

## Come funziona la revisione

```mermaid
flowchart LR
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

### Il significato di “deterministico”

La riscrittura rimane un lavoro generativo dell’AI esterna. Studio gestisce in modo strutturato l’esportazione e l’applicazione: verifica libro, pacchetto, richiesta e testo originale, quindi applica esattamente la sostituzione approvata.

Se hai cambiato il brano nel frattempo, oppure due interventi si sovrappongono, la sostituzione viene bloccata e segnalata. L’app non risolve il conflitto inventando una nuova versione del testo.

Il pacchetto contiene un modello di risposta e un JSON Schema. I formati sono `bookforge.requests.v1` e `bookforge.responses.v1`.

## Dati e controllo dell’autore

Il pacchetto manuale può includere capitoli interi. Nella Suite puoi verificare il contenuto in anteprima e scegliere se aggiungere la Bibbia. Il Taccuino è privato e compare nel backup completo. Conserva quel file con la stessa cura del manoscritto.

Leggi la [guida alle funzioni](docs/guida.md), segui [un esempio di lavoro](docs/panoramica.md) oppure consulta le [note su verifiche e limiti](docs/NOTE_METODOLOGICHE.md).

## Autore e progetto

BookForge Studio fa parte del [portfolio di Simone Macelloni](https://github.com/Simus100). Lo sviluppo ha utilizzato assistenza AI sotto la direzione dell’autore. Le schermate mostrano testi dimostrativi.

## Proprietà e accesso ai sorgenti

© 2025–2026 Simone Macelloni. Tutti i diritti riservati.

**BookForge Studio è un progetto proprietario.** Questo repository pubblico contiene documentazione e immagini dimostrative. I sorgenti, le istruzioni operative della skill e i pacchetti di distribuzione sono riservati.

Per richiedere il codice sorgente, contatta direttamente l’autore **Simone Macelloni** all’indirizzo **[admin@universalis.it](mailto:admin@universalis.it)**. Indica il progetto, l’uso previsto e l’eventuale contesto professionale o di ricerca. L’accesso è soggetto ad autorizzazione scritta.

La pubblicazione della documentazione non concede una licenza open source sul software. Rimangono salvi i diritti previsti dalla legge e dai termini della piattaforma. I materiali di terzi restano soggetti alle rispettive licenze.
