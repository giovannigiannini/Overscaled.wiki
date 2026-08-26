## Organizzazione dei Dati e Persistenza

La gestione dei dati del gioco è strutturata in due livelli distinti per separare lo stato di gioco in memoria dalla sua persistenza:

* **In Memoria:** Le statistiche e i dati del personaggio in esecuzione sono modellati dalle classi `Player` e `Stats`. I dati della partita vengono incapsulati nella record class immutabile `PlayerData` al termine della sessione.
* **Persistenza su File (JSON):** La persistenza viene gestita dalla classe `SaveManager`. Alla sconfitta del giocatore, i dati di riepilogo (nome, arma utilizzata, numero di vittorie e data) vengono serializzati ed esportati in un file `.json` locale.
* **Classifica:** All'avvio dell'applicazione, il `SaveManager` si occupa di deserializzare il file JSON, ordinare i record in base alle vittorie decrescenti e fornire i dati necessari per popolare la Top 10 visualizzabile nella `WelcomeView`.

## Meccanismi di Estendibilità

Il sistema è stato progettato seguendo il principio **Open/Closed (SOLID)**, rendendo l'architettura facilmente estendibile senza dover modificare il codice esistente:

* **Aggiunta di Nuovi Nemici:** Per introdurre una nuova tipologia di nemico basta creare una classe che estenda la classe astratta `Enemy`, definendo i relativi parametri di scaling e comportamento nei metodi `calculateDamage` e nei bonus di vittoria.
* **Aggiunta di Nuove Armi:** Per aggiungere un'arma è sufficiente creare una classe derivata da `Weapon` (es. *Bow*, *Staff*), specificando le statistiche base e la propria formula di scaling per danni e HP.
* **Nuove Schermate UI:** Il flusso dell'applicazione è disaccoppiato tramite il pattern MVC e orchestrato dal `SceneManager`. Per aggiungere una nuova schermata è sufficiente creare la rispettiva classe `View` e registrarne il passaggio all'interno dello `SceneManager`.