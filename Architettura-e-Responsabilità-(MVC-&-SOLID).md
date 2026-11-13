# 🏛️ Architettura e Responsabilità (MVC & SOLID)

L'architettura del software **QuestCraft** è stata progettata seguendo il pattern **MVC (Model-View-Controller)** e applicando rigorosamente i principi **SOLID** per garantire una netta separazione delle responsabilità, un codice pulito, facilità di manutenzione e l'estendibilità futura dell'applicazione.

---

## 1. Modello MVC (Model-View-Controller)

La struttura del progetto si articola nei tre componenti principali dell'architettura MVC:

### 🧩 Modello (`model` & `persistence`)
- **Responsabilità:** Gestisce esclusivamente la logica di dominio, le regole dell'universo di gioco, il calcolo delle statistiche e lo stato della partita.
- **Separazione delle dipendenze:** Il pacchetto `model` è totalmente indipendente da JavaFX o da qualsiasi componente grafico. Questo rende la logica di gioco portabile, testabile tramite JUnit 5 e riutilizzabile su altre piattaforme.
- **Classi e Interfacce principali:**
  - `Entity` *(abstract class)*: Classe base astratta per tutti gli esseri viventi del gioco (Eroe e Mostri) che definisce la gestione di salute, punti vita e potere di attacco.
  - `Player`: Rappresenta l'Eroe giocante. Gestisce il livello, l'esperienza (EXP), la salute massima e le azioni d'attacco.
  - `Monster`: Rappresenta le entità nemiche.
  - `MonsterFactory`: Implementazione del **Factory Pattern** per istanziare dinamicamente i vari tipi di mostri (`Goblin`, `Orc`, `Dragon`) con statistiche bilanciate.
  - `GameMap`: Gestisce la griglia 5x5, il tracciamento delle posizioni tramite l'oggetto `Position`, le collisioni, i confini e le condizioni di vittoria.
  - `Position`: Record/Classe immutabile per rappresentare le coordinate `(row, col)` sulla griglia.
  - `Inventory` e `Item`: L'inventario a capienza limitata del giocatore e l'interfaccia per gli oggetti consumabili (es. `HealthPotion`).
  - `JsonSaveManager` e `LeaderboardManager`: Classi responsabili della serializzazione/deserializzazione JSON tramite la libreria Gson per il salvataggio dello stato di gioco (`GameState`) e della classifica storica (`ScoreEntry`).

### 🖼️ Vista (`View` - `App.java`)
- **Responsabilità:** Gestisce la resa visiva dei componenti grafici JavaFX, il layout della griglia, il caricamento del tileset PNG e l'intercezione degli input dell'utente.
- **Inversione del Controllo:** Le componenti visive non contengono alcuna logica decisionale o di business. Si limitano a mostrare lo stato corrente e a delegare la gestione degli eventi di input al `GameController`.
- **Componenti principali dell'Interfaccia:**
  - **Menu Principale:** Schermata d'avvio per l'inserimento con validazione del nome dell'Eroe e l'accesso alla classifica.
  - **Griglia di Gioco (GridPane):** Rappresentazione grafica 5x5 dinamica con rendering condizionale di icone PNG trasparenti (`player.png`, `goblin.png`, `orco.png`, `dragon.png`, `winner.png`).
  - **Pannello Laterale (VBox):** Barra della salute (`ProgressBar`), statistiche dell'Eroe, pulsante interattivo dell'inventario pozioni e registro log.
  - **Finestra Modal di Combattimento (Stage Modale):** Interfaccia popup dedicata agli scontri in tempo reale con barre della vita dinamiche, attacchi automatici del nemico e opzioni per Attaccare o Difendersi.
  - **Dialoghi di Fine Gioco & Classifica:** Finestre modali per la gestione della vittoria/sconfitta e per la consultazione della tabella punteggi.

### 🎮 Controller (`controller.GameController`)
- **Responsabilità:** Agisce da coordinatore (ponte) tra il `Model` e la `View`.
- **Gestione Flusso:** Intercetta gli eventi sollevati dall'interfaccia grafica o dalla tastiera (frecce direzionali / WASD), aggiorna lo stato interno del Modello, valuta l'innesco dei combattimenti o della vittoria, calcola i punteggi finali e gestisce l'interazione con i manager di persistenza JSON.

---

## 2. Principi SOLID e Design Pattern Applicati

### 🎯 Single Responsibility Principle (SRP)
Ogni classe risponde a un'unica responsabilità ben definita:
- `JsonSaveManager` si occupa unicamente della persistenza su file dello stato di gioco.
- `LeaderboardManager` è responsabile esclusivamente del tracciamento, ordinamento e salvataggio dei punteggi in classifica (`leaderboard.json`).
- `GameMap` è responsabile soltanto della logica spaziale e delle regole di posizionamento sulla scacchiera.
- `MonsterFactory` accentra esclusivamente la logica di creazione e bilanciamento dei mostri.

### 🔓 Open/Closed Principle (OCP)
L'architettura è aperta alle estensioni ma chiusa alle modifiche:
- L'interfaccia `Item` permette di aggiungere nuove tipologie di oggetti consumabili o equipaggiamenti nell'inventario senza modificare le classi `Inventory` o `Player`.
- La classe astratta `Entity` permette di introdurre nuovi tipi di personaggi o creature nel gioco senza alterare la struttura del sistema di combattimento.

### 🔄 Liskov Substitution Principle (LSP)
- Le classi `Player` e `Monster` derivano dalla classe astratta `Entity`. Entrambe possono essere utilizzate in modo polimorfico in qualsiasi contesto che richieda un'entità dotata di punti vita, gestione dei danni e calcolo dello stato in vita/sconfitta (`isAlive()`).

### 🛠️ Design Pattern Utilizzati
- **Model-View-Controller (MVC):** Pattern architetturale primario per disaccoppiare la logica dalla grafica.
- **Factory Pattern (`MonsterFactory`):** Centralizza e isola la creazione dei diversi tipi di mostri (`Goblin`, `Orc`, `Dragon`).
- **Data Transfer Object (DTO) / State Pattern (`GameState`, `ScoreEntry`):** Classi immutabili create appositamente per trasferire e modellare i dati di gioco verso lo strato di persistenza JSON.
- **Strategy Pattern (Combattimento):** Gestione dinamica delle azioni di combattimento, dove la scelta dell'azione (Attacco o Difesa con riduzione del 50% dei danni) applica strategie differenti sulla risoluzione del turno.