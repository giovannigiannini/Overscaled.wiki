# Responsabilità e Classi
Questa pagina descrive l'organizzazione architetturale di OVERSCALED, la suddivisione delle responsabilità, i design pattern applicati e le scelte di gestione dei dati e di estendibilità del software.

# Architettura MVC
Il progetto adotta il pattern **Model-View-Controller (MVC)** affiancato da un gestore della navigazione centralizzato per isolare la logica di gioco dall'interfaccia grafica (SceneManager):
* **Model** (it.unicam.cs.mpgc.rpg130670.overscaled.model): E' il fulcro del gioco, contiene le entità e le regole del dominio (calcolo danni, formule di scaling, gestione salute).
* **View** (it.unicam.cs.mpgc.rpg130670.overscaled.view): Si occupa esclusivamente del rendering grafico (Canvas 2D, layout HUD, bottoni, carte di selezione e classifiche).
* **Controller** (it.unicam.cs.mpgc.rpg130670.overscaled.controller): Intercetta le azioni dell'utente, aggiorna il Model e passa alla View le informazioni elaborate necessarie per il rendering.
* **SceneManager**: Centralizza la gestione dello Stage JavaFX e la transizione tra le schermate (Welcome, Weapon Selection, Game, Battle, End Game).

# Classi sviluppate e Responsabilità

### Model

| Classe | Responsabilità |
| :--- | :--- |
| `Character` | Classe astratta per entità con statistiche e salute |
| `Player` | Estende Character, gestisce il contatore delle vittorie, lo scaling delle statistiche con l'arma e il ripristino della salute in base al nemico sconfitto |
| `Enemy` | Classe astratta per i nemici del gioco, contiene i bonus che poi riceverà il Player |
| `Gorilla` | Tipo di nemico specifico (nemico con più danno e forza) |
| `Snake` | Tipo di nemico specifico (nemico con meno danno e forza) |
| `Wolf` | Tipo di nemico specifico equilibrato |
| `Weapon` | Classe astratta per il sistema delle armi, ogni arma avrà la reponsabilità di scalare il proprio danno in base alle vittore del Player |
| `Axe` | Arma specifica alto danno poca vita (scaling basato maggiormente sul danno) |
| `SpearAndShield` | Arma specifica alta vita poco danno (scaling basato maggiormente sulla vita) |
| `Sword` | Arma specifica equilibrata |
| `PlayerData` | Record, contiene i dati del giocatore per la persistenza (JSON) |
| `Stats` | Record per la gestione degli attributi numerici (HP, Danno) |

### View
La responsabilità principale per le viste è pensare all'interfaccia e chiamare lo SceneManager in base ai click dei vari bottoni
| Classe | Responsabilità |
| :--- | :--- |
| `WelcomeView` | Schermata iniziale: gestisce l'input del nome, la visualizzazione di guida e classifica, e l'avvio della partita |
| `WeaponSelectionView` | Mostra le armi disponibili con icone e statistiche, permettendo al giocatore di sceglierne una prima di avviare il gioco |
| `GameView` | Rende la mappa 2D su Canvas (sprite ed erba), mostra l'HUD in sovrimpressione e gestisce il movimento del giocatore via tastiera |
| `BattleView` | Mostra la UI del combattimento, aggiorna log/HP e gestisce gli input dell'utente e il cambio schermata |
| `EndGameView` | Schermata di game over, riepilogo e punteggio finale |
| `UIStyle` | Gestione centralizzata del tema visivo e dell'estetica retro dark |

### Controller & Core

| Classe | Responsabilità |
| :--- | :--- |
| `GameController` | Gestisce la posizione del giocatore sulla mappa, valida i limiti di movimento e genera casualmente i nemici in base alle vittorie |
| `BattleController` | Gestisce la logica dei turni di combattimento, il calcolo dei danni, le condizioni di vittoria/sconfitta e l'assegnazione dei bonus |
| `SceneManager` | Gestisce il cambio di schermate (Scene) all'interno dell'app JavaFX |
| `SaveManager` | Coordina la persistenza dei punteggi e dati su file JSON |
| `Launcher` | Entry point dell'applicazione |