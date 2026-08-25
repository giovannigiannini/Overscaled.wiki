# Responsabilità e Classi
Questa pagina descrive l'organizzazione architetturale di OVERSCALED, la suddivisione delle responsabilità, i design pattern applicati e le scelte di gestione dei dati e di estendibilità del software.

## Architettura MVC e Responsabilità
Il progetto adotta il pattern **Model-View-Controller (MVC)** affiancato da un gestore della navigazione centralizzato per isolare la logica di gioco dall'interfaccia grafica (SceneManager):
* **Model** (it.unicam.cs.mpgc.rpg130670.overscaled.model): E' il fulcro del gioco, contiene le entità e le regole del dominio (calcolo danni, formule di scaling, gestione salute).
* **View** (it.unicam.cs.mpgc.rpg130670.overscaled.view): Si occupa esclusivamente del rendering grafico (Canvas 2D, layout HUD, bottoni, carte di selezione e classifiche).
* **Controller** (it.unicam.cs.mpgc.rpg130670.overscaled.controller): Intercetta le azioni dell'utente, aggiorna il Model e passa alla View le informazioni elaborate necessarie per il rendering.
* **SceneManager**: Centralizza la gestione dello Stage JavaFX e la transizione tra le schermate (Welcome, Weapon Selection, Game, Battle, End Game).