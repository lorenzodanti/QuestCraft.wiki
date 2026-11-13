# ⚔️ QuestCraft - Wiki del Progetto

**QuestCraft** è un videogioco RPG a griglia 2D sviluppato in Java e JavaFX per il corso di *Metodologie di Programmazione e Gestione del Codice (MPGC)* presso l'Università di Camerino (UNICAM). 

Il gioco offre un'esperienza di esplorazione a griglia 5x5 combinata con un sistema di combattimento tattico in tempo reale. Lo scopo del giocatore è guidare l'Eroe attraverso le insidie del dungeon, reagendo rapidamente agli attacchi continui di mostri dalle caratteristiche uniche e gestendo le proprie risorse di cura per raggiungere la casella di vittoria e conquistare il punteggio migliore in classifica.

---

## 1. Meccaniche di Gioco

- **Mappa Esplorabile (5x5):** La mappa presenta un posizionamento dinamico di nemici e risorse. L'Eroe parte sempre dalla casella iniziale `(0,0)` in alto a sinistra, mentre l'obiettivo finale (la Meta/Tesoro) è posizionato nell'angolo opposto `(4,4)` in basso a destra.
- **Sistema di Combattimento Modale in Tempo Reale:** Quando l'Eroe incontra un mostro sulla mappa, si apre una finestra modale dedicata che mostra le barre della vita dinamiche di entrambi i combattenti. Il nemico attacca automaticamente a intervalli regolari (ogni 1,5 secondi), costringendo il giocatore a reagire rapidamente scegliendo tra due azioni:
  - **Attaccare:** Infligge danni basati sul potere d'attacco dell'Eroe.
  - **Difendersi:** Riduce del 50% il danno subito dal prossimo attacco del nemico.
- **Varietà di Nemici:** Il dungeon è popolato da diverse tipologie di mostri creati tramite Factory Pattern:
  - **Goblin:** Nemico base veloci e con danni moderati.
  - **Orco:** Nemico intermedio con punti vita più elevati.
  - **Drago:** Il Boss del dungeon, caratterizzato da un'elevata quantità di salute e un potente attacco.
- **Progressione dell'Eroe & Livello:** Sconfiggendo i nemici, l'Eroe guadagna Punti Esperienza (EXP). Al raggiungimento di determinate soglie di esperienza, l'Eroe sale di livello aumentando le sue statistiche.
- **Gestione dell'Inventario e Pozioni:** Il giocatore dispone di un inventario a capienza limitata (`Inventory`). Le pozioni di cura (+25 PV) sono consumabili finiti: una volta utilizzate per ripristinare la salute, vengono rimosse dall'inventario.
- **Classifica e Persistenza JSON:** Il sistema traccia i risultati delle partite e li salva su file JSON (`leaderboard.json`). La classifica ordina i giocatori in base al punteggio totale ottenuto, calcolato combinando i mostri sconfitti, il livello raggiunto e i punti vita rimasti.
- **Controlli di Movimento Fluidi:** Il movimento dell'Eroe all'interno della griglia è gestito tramite Event Filter globale JavaFX, permettendo il controllo sia tramite **frecce direzionali** sia tramite tasti **WASD**.

---

## 2. Requisiti Architetturali

Il progetto è stato sviluppato in piena conformità con le direttive del corso di *Metodologie di Programmazione e Gestione del Codice (MPGC)*, adottando:

- **Pattern MVC (Model-View-Controller):** Netta separazione delle responsabilità. Il `Model` è completamente disaccoppiato da JavaFX e gestisce solo le entità e le regole di gioco. La `View` (`App.java`) gestisce il rendering grafico e la cattura degli input. Il `GameController` coordina la logica di gioco, lo stato dei combattimenti e l'interazione con i manager di persistenza.
- **Principi SOLID:** 
  - *SRP:* Classi dedicate per compiti specifici (es. `JsonSaveManager`, `LeaderboardManager`, `MonsterFactory`).
  - *OCP:* Architettura estendibile tramite l'interfaccia `Item` e la classe astratta `Entity`.
  - *LSP & ISP:* Gerarchia pulita delle entità di gioco e delle interfacce.
  - *DIP:* Moduli ad alto livello dipendenti da astrazioni.
- **Interfaccia Grafica Modulare:** Interfaccia JavaFX curata in stile "Dark Mode Gaming", arricchita da un set di icone PNG trasparenti per eroe, mostri, obiettivo e controlli reattivi.
- **Gestione delle Consegne e Build System:**
  - Pacchetto principale conforme alla specifica: `it.unicam.cs.mpgc.rpg126280`.
  - Gestione completa del ciclo di vita tramite **Gradle** con supporto ai comandi `./gradlew build`, `./gradlew run` e `./gradlew test`.
  - Repository GitHub pubblico e tracciabile.
