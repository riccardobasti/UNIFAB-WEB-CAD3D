[README.md](https://github.com/user-attachments/files/35950224/README.md)
# UNIFAB CAD 3D

**CAD parametrico tridimensionale in un unico file HTML.**

UNIFAB CAD è un progetto sviluppato nell'ambito di UNIFAB e basato sull'architettura UNISEFE. L'obiettivo è realizzare un ambiente di progettazione essenziale, autonomo e indipendente da infrastrutture proprietarie, nel quale il documento possa contenere sia il modello sia gli strumenti per consultarlo e modificarlo.

## Versione attuale

**r27 — Standalone (sperimentale)**

| Caratteristica | Specifica |
| --- | --- |
| Dimensione del file originale | 313.727 byte (circa 314 kB) |
| Distribuzione | Un singolo file HTML |
| Tecnologie | HTML, CSS, JavaScript |
| Librerie esterne da caricare | Nessuna |
| Installazione | Non richiesta |
| Connessione Internet | Non necessaria per il CAD autonomo |
| Formato di salvataggio | HTML autonomo |

## Funzionalità

- Disegno geometrico 2D e navigazione 3D.
- Linee continue, tratteggiate e miste, cerchi, archi e testi.
- Quote lineari, angolari e progressive.
- Snap geometrici: punti medi, quadranti, intersezioni, perpendicolari e tangenti.
- Selezione, spostamento, copia, rotazione, specchiatura, taglio, estensione e raccordo.
- Estrusione e rivoluzione.
- Oggetti parametrici, librerie personali, assiemi e sottoassiemi.
- Relazioni tra parametri e aggiornamento delle istanze degli oggetti.
- Interfaccia con menu a slide, orbita 3D e adattamento della vista.
- Apertura e salvataggio di progetti HTML, con modello e libreria incorporati.
- Stampa e produzione PDF attraverso il browser.

## Come iniziare

1. Scaricare `UNIFAB-CAD-r27-STANDALONE.html` dal repository.
2. Aprire il file con un browser desktop moderno, preferibilmente Chrome o Edge.
3. Utilizzare gli strumenti del menu DRAW per creare il modello.
4. Utilizzare **Salva** per generare il documento HTML del progetto.
5. Aprire il documento salvato direttamente nel browser oppure utilizzare **Apri** nel CAD per riprendere il lavoro.

Quando il browser supporta la selezione diretta del file di destinazione, il CAD può utilizzarla; altrimenti genera un download. Non è necessario installare WordPress, configurare un database o creare un account.

## Architettura UNISEFE

Il progetto si sviluppa secondo questi principi:

- Identità permanenti delle entità e valori dinamici.
- Catene di calcolo riutilizzabili e nidificabili.
- Unificazione progressiva dei percorsi di elaborazione.
- Controllo dei risultati attraverso il confronto Δ = A − B e l'indicatore BIT (1 per confronto valido, 0 per confronto non valido).
- Propagazione dell'invalidità nelle dipendenze come obiettivo del CORE.
- Conservazione del modello e delle sue relazioni nel documento HTML.

L'integrazione completa del CORE universale e la verifica matematica dell'intero dominio sono ancora in corso. Un confronto con Δ = 0 dimostra la coincidenza dei valori confrontati, non costituisce da solo una dimostrazione della correttezza generale del metodo.

## Verifiche e limiti

Il sorgente comprende test interni del motore geometrico. La versione r27 autonoma è sperimentale: compatibilità con tutti i browser, completezza delle operazioni CAD e accuratezza geometrica devono essere ulteriormente verificate.

La libreria personale viene incorporata nel progetto al salvataggio. Questa versione non include UNI, il collegamento MCP o il motore di calcolo strutturale completo. Non costituisce uno strumento certificato per la verifica strutturale o la produzione esecutiva.

## Sviluppi previsti

- Completamento dell'integrazione del CORE UNISEFE.
- Estensione delle librerie e delle lavorazioni parametriche.
- Verifiche geometriche e matematiche su casi di riferimento indipendenti.
- Integrazione del calcolo strutturale e dell'intelligenza artificiale.

## Licenza

La licenza di distribuzione non è ancora specificata. La pubblicazione del sorgente non implica automaticamente il rilascio con una licenza open source.

## Progetto

**UNIFAB — UNISEFE CAD**

Sito: [unifab.it](https://unifab.it/)

*Un solo documento. Il modello e gli strumenti per utilizzarlo.*
