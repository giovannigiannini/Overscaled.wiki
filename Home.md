# Wiki di Overscaled
**OVERSCALED** è un videogioco RPG 2D a turni focalizzato sulla progressione continua e sullo scaling progressivo delle statistiche. Il gioco offre un'esperienza di esplorazione e combattimento dinamica su mappa a griglia, in cui il giocatore affronta creature ostili che diventano sempre più forti man mano che si collezionano vittorie, creando una sfida tattica ad ingrandimento costante.

Il progetto è stato sviluppato seguendo le regole del Clean Code, dei principi SOLID e il pattern MVC.
# Descrizione delle funzionalità implementate
Il sistema offre un'esperienza di gioco incentrata sullo scaling progressivo delle statistiche del personaggio e dei nemici:
* **Configurazione e Scelta Equipaggiamento**: Inserimento del nome utente e selezione iniziale dell'arma (Spada, Lancia e Scudo, Ascia ), ognuna caratterizzata da un set unico di statistiche base e formule di scaling.
* **Esplorazione Mappa 2D**: Movimento su griglia interattiva tramite tastiera (tasti WASD oppure Frecce direzionali) renderizzata dinamica su Canvas 2D.
* **Incontri Casuali**: Ogni volta che il giocatore si sposta sulla griglia ha il 20% di probabilità di affrontare un nemico tra i 3 disponibili(Serpente,Lupo,Gorilla).
* **Sistema di Combattimento a Turni**: Il giocatore sferra il primo attacco il danno resta costante in tutto il combattimento, il nemico risponderà e ad ogni turno in cui attacca farà più danno.
* **Scaling e Progressione**: Alla vittoria di ogni scontro, il giocatore (e tutte le tipologie di nemico) incrementa in modo permanente punti vita massimi e danno d'attacco, curando una percentuale della salute mancante in base al nemico sconfitto.
* **Persistenza e Classifica**: Salvataggio automatico delle partite su file locale alla sconfitta del giocatore, con visualizzazione della classifica aggiornata nella schermata di benvenuto con apposito pulsante classifica.


## TODO Possibili Sviluppi futuri

Piccoli miglioramenti da aggiungere in futuro per arricchire l'esperienza di gioco:

* **Nuovi Nemici e Armi:** Aggiungere un paio di classi extra (es. *Bow* per l'arma o *Dragon* per il nemico) per aumentare la varietà(come detto in precedenza).
* **Effetti visivi sul Canvas:** Piccole animazioni di impatto o testi con i danni che "volano" via durante gli attacchi.
* **Consumabili rapidi:** Una pozione di cura monouso da attivare in mappa prima di uno scontro.
* **Schermata di opzioni:** Un semplice menu per resettare la classifica locale.