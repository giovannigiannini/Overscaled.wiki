# 🤖 Dichiarazione uso strumenti di AI

## Strumenti utilizzati

* **Gemini (Google)** - Usato come "copilota di pensiero" per confrontarmi su alcune idee di design, bilanciare le formule, capire JavaFX e risolvere bug.
* **GitHub Copilot** - Usato nell'IDE semplicemente per l'autocompletamento rapido del codice di routine.

## In cosa mi hanno aiutato

### 1. Studio ed esplorazione di JavaFX
* **Capire il funzionamento generale:** Ho chiesto chiarimenti su come coordinare al meglio `Stage`, `Scene` e `Canvas 2D`.
* **Navigazione tra schermate:** Spunto per strutturare `SceneManager.java` in modo da cambiare vista in modo pulito senza sovrapporre le finestre.
* **Rendering su Canvas:** Consigli su come gestire il ridisegno della mappa e l'ascolto dei tasti da tastiera (WASD / Frecce).

### 2. Risoluzione errori di compilazione e configurazione
* Chiarimenti sugli `import` mancanti ed errori di sintassi Java.
* Risoluzione di problemi di configurazione nel file `build.gradle` e nella gestione dei moduli JavaFX per il caricamento degli asset grafici.

### 3. Confronto su idee di codice e progettazione dei metodi
* **Metodo di vittoria in `Player.java`:** Chiesto un confronto su come organizzare il metodo `onVictory()` (o gestione dello scaling), ricevendo lo spunto per applicare i bonus di HP e Danno richiamando i metodi dell'arma e del nemico sconfitto.
* **Flusso del combattimento (`BattleController.java`):** Confronto sull'idea di come strutturare la sequenza dei turni, gestendo l'attacco del giocatore e la risposta del nemico.
* **Comportamento dei nemici (`Gorilla.java`, `Wolf.java`, `Snake.java`):** Idea su come diversificare i metodi di attacco (es. calcolo dei colpi critici ogni N turni) per rendere i nemici unici.
* **Formule per le armi (`Sword.java`, `Axe.java`, `SpearAndShield.java`):** Suggerimenti su quali formule matematiche usare nei metodi di scaling per non rendere le armi subito troppo forti o troppo deboli.
* **Interfaccia e Dialoghi in `WelcomeView.java`:** Idee su come strutturare i dialoghi popup modali (`Modality.APPLICATION_MODAL`) per mostrare la guida di gioco (`showHelpDialog()`) e la classifica TOP 10 (`showLeaderboardDialog()`) leggendo i dati direttamente da `SaveManager`.
* **Rendering Mappa e Input in `GameView.java`:** Suggerimento su come strutturare il disegno della griglia 2D tramite `GraphicsContext` su `Canvas` e gestire il movimento del giocatore (`handleKeyPress`) per rilevare l'ingaggio dei nemici e attivare il cambio di scena.
* **Gestione Interfaccia e Flusso Scontro in `BattleView.java`:** Chiesto un consiglio sull'aggiornamento dinamico dell'HUD, l'auto-scroll del log di combattimento (`logArea`)
* **Type Erasure e deserializzazione JSON in `SaveManager.java`:** Comprensione e applicazione del `TypeToken` per superare la *Type Erasure* di Java, fornendo a Gson il tipo generico esatto `ArrayList<PlayerData>` per evitare `ClassCastException` o la corruzione dei salvataggi durante la lettura del file.

### 4. Supporto a bilanciamento e stile grafico
* **Bilanciamento dello scaling:** Calcolo delle percentuali matematiche per la crescita dei nemici ad ogni vittoria, così da mantenere il gioco sfidante.
* **Palette colori (`UIStyle.java`):** Suggerimenti sui codici esadecimali dei colori per avere un'interfaccia grafica scura ma ben leggibile e coerente.

### 5. Debug e risoluzione problemi specifici
* **Salvataggio dati (`SaveManager.java`):** Risolto un bug sul percorso relativo del file (pathing) che impediva la creazione o la lettura corretta del file dei punteggi.
* **Transizione Mappa-Battaglia:** Correzione di un problema grafico nel passaggio dalla mappa (`GameView.java`) alla schermata di scontro (`BattleView.java`) e ritorno.
### 6. Individuare le viste o controller con responsabilità eccessive
* **Separazione delle responsabilità tra `GameView.java` e `GameController.java`:** Riconfigurazione della gestione della navigazione delegando alla Vista (tramite `SceneManager`) la reazione diretta agli eventi di input (click sui bottoni e pressioni dei tasti) per il cambio schermata, mantenendo il Controller focalizzato esclusivamente sulla logica di gioco e sullo stato del player.

---

### GitHub Copilot è stato utilizzato per:

1. **Coding più veloce**
   * Scrittura veloce di `getter`, `setter` e metodi semplici (es. calculateDamage nelle varie classi di nemici).Creazione rapida delle strutture base per i record di dati (`Stats.java`, `PlayerData.java`) e dei costruttori standard

---

## Contributo personale

Tutto il codice è stato ideato, scritto e integrato da me. I suggerimenti dell'AI sono stati:
* **Valutati criticamente** e applicati solo se coerenti con la mia idea di gioco.
* **Adattati e modificati a mano** per integrarsi nell'architettura di OVERSCALED.
* **Testati sul campo** tramite varie sessioni di gameplay per verificare che non ci fossero bug.

## Conclusione

L'AI è stata un semplice strumento di supporto, usata per confrontarmi su alcune idee, velocizzare i tempi e superare qualche blocco di debug. Nessun pezzo di codice è stato inserito a scatola chiusa.

Dall'architettura MVC alla gestione della mappa, fino a concetti come la Type Erasure con Gson o la separazione delle responsabilità tra View e Controller, ogni scelta l'ho analizzata, testata e implementata direttamente.