## Organizzazione dei Dati e Persistenza

La gestione dei dati è divisa in due livelli per tenere separato lo stato di gioco in memoria dal salvataggio su disco:

* **In Memoria:** Le statistiche del personaggio durante la partita sono gestite dalle classi `Player` e `Stats`. Quando la sessione finisce, i dati definitivi vengono presi e racchiusi nel record immutabile `PlayerData`.
* **Persistenza su File (JSON):** Della persistenza si occupa la classe `SaveManager`. Quando il giocatore perde, i dati della partita (nome, arma usata, vittorie e data) vengono convertiti in JSON e salvati su un file locale.
* **Classifica:** All'avvio del gioco, `SaveManager` legge il file JSON, ordina i dati in base alle vittorie e passa alla `WelcomeView` la lista per popolare la classifica delle Top 10 partite.

## Meccanismi di Estendibilità

L'architettura segue il principio **Open/Closed (SOLID)**, così da poter aggiungere contenuti senza dover toccare il codice già scritto:

* **Nuovi Nemici:** Per aggiungere un nuovo nemico basta creare una classe che estende la classe astratta `Enemy`, definendo i parametri di scaling e la logica di attacco in `calculateDamage`.
* **Nuove Armi:** Per inserire un'arma basta estendere `Weapon` (es. *Bow*, *Staff*) e impostare le statistiche base e le formule di scaling personalizzate per danno e salute.
* **Nuove Schermate UI:** Grazie alla separazione con il pattern MVC e alla gestione tramite `SceneManager`, per aggiungere una nuova schermata basta creare la relativa classe `View` e registrarla nello `SceneManager`.

## TODO Possibili Sviluppi futuri

Piccoli miglioramenti da aggiungere in futuro per arricchire l'esperienza di gioco:

* **Nuovi Nemici e Armi:** Aggiungere un paio di classi extra (es. *Bow* per l'arma o *Dragon* per il nemico) per aumentare la varietà(come detto in precedenza).
* **Effetti visivi sul Canvas:** Piccole animazioni di impatto o testi con i danni che "volano" via durante gli attacchi.
* **Consumabili rapidi:** Una pozione di cura monouso da attivare in mappa prima di uno scontro.
* **Schermata di opzioni:** Un semplice menu per resettare la classifica locale.

