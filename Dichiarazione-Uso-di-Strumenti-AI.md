# Dichiarazione uso strumenti di AI

## Strumenti utilizzati

* **Gemini (Google)** — Usato per confrontarmi su alcune idee di design, bilanciare le formule, capire meglio JavaFX e risolvere qualche bug rognoso.
* **GitHub Copilot** — Usato nell'IDE semplicemente per velocizzare l'autocompletamento del codice semplice.

## In cosa mi hanno aiutato

### 1. Studio e chiarimenti su JavaFX
* **Funzionamento generale:** Ho chiesto spiegazioni su come far collaborare al meglio `Stage`, `Scene` e `Canvas 2D`.
* **Navigazione tra schermate:** Spunto per strutturare `SceneManager.java` in modo da passare da una vista all'altra senza sovrapporre le finestre.
* **Rendering su Canvas:** Consigli su come gestire il ridisegno della mappa e l'ascolto dei tasti (WASD / Frecce).

### 2. Risoluzione errori di compilazione e setup
* Chiarimenti su `import` mancanti ed errori di sintassi Java.
* Risoluzione di problemi di configurazione nel file `build.gradle` e nella gestione dei moduli JavaFX per il caricamento degli asset grafici.

### 3. Confronto su idee di codice e logica dei metodi
* **Metodo di vittoria in `Player.java`:** Chiesto un confronto su come organizzare la logica post-vittoria, arrivando all'idea di applicare i bonus di HP e Danno richiamando i metodi dell'arma e del nemico appena sconfitto.
* **Flusso del combattimento (`BattleController.java`):** Chiarimenti su come strutturare la sequenza dei turni, dividendo l'attacco del giocatore dalla risposta del nemico.
* **Comportamento dei nemici (`Gorilla.java`, `Wolf.java`, `Snake.java`):** Idee su come diversificare gli attacchi (es. colpi critici ogni N turni) per dare personalità a ogni nemico.
* **Formule per le armi (`Sword.java`, `Axe.java`, `SpearAndShield.java`):** Suggerimenti sulle formule matematiche per lo scaling, evitando che le armi diventassero subito troppo forti o piatte.
* **Interfaccia e Dialoghi in `WelcomeView.java`:** Idee su come sfruttare i popup modali (`Modality.APPLICATION_MODAL`) per mostrare la guida di gioco (`showHelpDialog()`) e la classifica TOP 10 (`showLeaderboardDialog()`) pescando i dati da `SaveManager`.
* **Rendering Mappa e Input in `GameView.java`:** Consigli su come disegnare la griglia 2D tramite `GraphicsContext` su `Canvas` e gestire il movimento in `handleKeyPress` per far scattare il combattimento al contatto con i nemici.
* **Gestione Interfaccia in `BattleView.java`:** Consigli sull'aggiornamento dell'HUD, l'auto-scroll del log di combattimento (`logArea`) e la centratura dei componenti.
* **Type Erasure e JSON in `SaveManager.java`:** Spiegazione teorica del `TypeToken` per superare la *Type Erasure* in Java, permettendo a Gson di ricostruire la lista `ArrayList<PlayerData>` senza lanciare `ClassCastException` o rovinare i salvataggi.

### 4. Bilanciamento e stile grafico
* **Bilanciamento dello scaling:** Calcolo delle percentuali di crescita dei nemici ad ogni vittoria per mantenere il gioco sempre sfidante.
* **Palette colori (`UIStyle.java`):** Consigli sui codici colore esadecimali per creare un'interfaccia scura, pulita e ben leggibile.

### 5. Debug e risoluzione problemi specifici
* **Salvataggio dati (`SaveManager.java`):** Risolto un bug sul path che impediva la creazione o la lettura del file dei punteggi.
* **Transizione Mappa-Battaglia:** Corretto un glitch grafico nel passaggio dalla mappa (`GameView.java`) allo scontro (`BattleView.java`) e ritorno.

### 6. Separazione delle responsabilità
* **Separazione tra `GameView.java` e `GameController.java`:** Ho preferito togliere al Controller la gestione diretta della navigazione per darla alla Vista (tramite `SceneManager`). In questo modo la View gestisce gli input (click sui bottoni e pressione tasti), mentre il Controller pensa solo alla logica di gioco e allo stato del player.

---

### GitHub Copilot è stato utilizzato per:

1. **Scrittura rapida del codice**
   * Autocompletamento di `getter`, `setter` e metodi lineari (es. `calculateDamage` nei nemici).
   * Generazione veloce della struttura base per i record dei dati (`Stats.java`, `PlayerData.java`) e dei costruttori standard.
2. **Riscrittura dei commenti**

---

## Contributo personale

Tutto il codice è stato pensato, scritto e integrato da me. I suggerimenti dell'AI sono stati:
* **Analizzati criticamente** e usati solo se coerenti con la mia idea di gioco.
* **Adattati e modificati a mano** per incastrarsi bene nell'architettura di OVERSCALED.
* **Testati con varie sessioni di gioco** per scovare ed eliminare eventuali bug.

## Conclusione

L'AI è stata un semplice strumento di supporto, usata per confrontarmi su alcune idee, velocizzare i tempi e superare qualche blocco di debug.

Dall'architettura MVC alla gestione della mappa, fino a concetti come la *Type Erasure* con Gson o la separazione delle responsabilità tra View e Controller, ogni scelta l'ho analizzata, testata e implementata direttamente. Questo percorso mi ha permesso di capire a fondo il funzionamento di ciascun componente.