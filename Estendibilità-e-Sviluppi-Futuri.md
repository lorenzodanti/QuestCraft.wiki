# 🚀 Estendibilità e Sviluppi Futuri

La progettazione dell'applicazione **QuestCraft** è stata guidata fin dal principio dall'obiettivo di garantire la massima flessibilità, facilitando sia l'integrazione di nuove funzionalità di gioco sia il futuro porting su altre piattaforme technological.

---

## 1. Meccanismi di Estendibilità del Codice

### 🧟 Introduzione di Nuovi Mostri e Creatura
Grazie all'adozione della classe astratta `Entity` e dell'implementazione del **Factory Pattern** tramite la classe `MonsterFactory`, l'aggiunta di una nuova tipologia di nemico non richiede alcuna modifica al ciclo di gioco o al controller di combattimento:
- È sufficiente definire un nuovo nome e le relative statistiche (salute base, potere di attacco, punti esperienza rilasciati) all'interno di `MonsterFactory`.
- È sufficiente aggiungere la nuova icona PNG (es. `skeleton.png`) nella cartella `src/main/resources/images/` e mappare la risorsa all'interno del metodo di rendering in `App.java`.

### 🧪 Espansione dell'Inventario e Nuovi Oggetti Consumabili
L'architettura dell'inventario è progettata intorno all'interfaccia astratta `Item`:
- **Nuovi Consumabili ed Equipaggiamenti:** È possibile creare nuove classi che implementano `Item` (es. *Pozione della Forza*, *Scudo Protettivo*, *Tomo dell'Esperienza*) senza dover alterare la struttura della classe `Inventory` o della gestione degli slot.
- **Interattività della Mappa:** È possibile introdurre casse del tesoro o trappole interattive sulla griglia 5x5 estendendo la logica di controllo collisioni gestita in `GameController`.

---

## 2. Portabilità su altre Piattaforme

Il progetto rispetta rigorosamente i requisiti di estendibilità multi-dispositivo grazie alla rigida separazione architetturale garantita dal pattern **MVC**:

- **Model Completamente Agnostico:** Il pacchetto `model` (`Player`, `Monster`, `GameMap`, `Position`, `Inventory`) e le relative classi di supporto non contengono alcuna dipendenza da librerie grafiche JavaFX o framework specifici. La logica pura può essere riutilizzata senza alcuna modifica per:
  - Un'applicazione a riga di comando (**CLI**) per testing o debug rapido.
  - Un'applicazione Web basata su microservizi (es. **Spring Boot**).
  - Un'applicazione mobile Android nativa.
- **Sostituibilità dello Strato View:** Poiché la View comunica con il `GameController` tramite chiamate dirette ed eventi disaccoppiati, l'interfaccia grafica JavaFX può essere sostituita da un'altra tecnologia di frontend senza dover riscrivere la logica delle entità o della persistenza.

---

## 3. Sviluppi Futuri e Release Successive

Per le versioni successive dell'applicativo sono stati individuati i seguenti sviluppi naturali:

- **Mappe Dinamiche, Ostacoli e Generazione Procedurale:** Introduzione di mappe di dimensioni variabili (es. 8x8 o 10x10) con generazione casuale di ostacoli infrangibili/non attraversabili (mura, fossati) per aumentare il grado di sfida tattica.
- **Sistema a Livelli Progressivi (Dungeon Piani Multipli):** Una volta raggiunta la casella di Meta/Vittoria, anziché terminare la partita, l'Eroe può scendere al livello successivo del dungeon con mostri progressivamente più forti.
- **Persistenza su Database Remoto / Cloud:** Estensione delle classi `JsonSaveManager` e `LeaderboardManager` per supportare il salvataggio dei punteggi della classifica su un database relazionale (es. PostgreSQL/MySQL) o tramite API REST tramite l'applicazione del pattern **DAO (Data Access Object)**.