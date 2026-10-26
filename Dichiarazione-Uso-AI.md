# 🤖 Dichiarazione sull'Uso di Strumenti di Intelligenza Artificiale

In conformità con i requisiti di trasparenza stabiliti per la valutazione del progetto, la seguente pagina documenta nel dettaglio l'impiego degli strumenti di Intelligenza Artificiale adottati durante le fasi di studio, progettazione, sviluppo, bilanciamento e debugging dell'applicazione **QuestCraft**.

---

## 1. Strumenti Utilizzati e Ambiti di Applicazione

### 🟢 Gemini (Google)
- **Supporto Architetturale e Design Pattern:** Utilizzato per approfondire e convalidare la corretta applicazione del pattern **MVC (Model-View-Controller)**, la strutturazione dei principi **SOLID** (es. Single Responsibility in `JsonSaveManager` e `LeaderboardManager`) e l'implementazione del **Factory Pattern** (`MonsterFactory`).
- **Debug e Gestione degli Eventi JavaFX:** Consultato per analizzare stack trace, gestire eccezioni di runtime, risolvere problematiche di *focus-stealing* sui campi di testo (`TextField`) e configurare l'**Event Filter globale** da tastiera per garantire un movimento fluido dell'Eroe tramite frecce direzionali e tasti WASD.
- **Logica di Gioco e Bilanciamento:** Impiegato per confrontarsi sulla logica del sistema di combattimento a turni modal, sul bilanciamento delle statistiche delle entità (in particolare per rendere affrontabile il Boss finale Drago) e sul calcolo del punteggio per la classifica storica.
- **Persistenza Dati e Test Unitari:** Utilizzato per strutturare la serializzazione/deserializzazione JSON tramite la libreria **Gson** (`GameState` e `ScoreEntry`) e per impostare la suite di test automatizzati con **JUnit 5**.

### 🔵 ChatGPT / GitHub Copilot (OpenAI / GitHub)
- **Autocompletamento del Codice:** Utilizzato all'interno dell'IDE per velocizzare la stesura di blocchi di codice boilerplate e ripetitivi (getter, setter, costruttori, strutture dati di base e formattazione dei log).
- **Generazione e Ricerca di Asset Grafici:** Impiegato come supporto per identificare e strutturare il caricamento delle risorse visive PNG trasparenti per il tileset della griglia di gioco (`player.png`, `goblin.png`, `orco.png`, `dragon.png`, `winner.png`).
- **Formattazione della Documentazione:** Utilizzato per la generazione di bozze di formattazione Markdown per la documentazione e per il file `README.md`.

---

## 2. Dichiarazione di Responsabilità e Controllo Umano

L'Intelligenza Artificiale è stata impiegata esclusivamente con funzione di **supporto, affiancamento e ottimizzazione del flusso di lavoro**.

- **Analisi Critica:** Nessun blocco di codice generato dagli strumenti di AI è stato integrato acriticamente. Ogni soluzione suggerita è stata analizzata, compresa, collaudata e revisionata nei dettagli.
- **Test e Integrazione:** Il codice è stato testato, modificato e adattato manualmente dall'autore del progetto per garantire la piena aderenza alle specifiche del corso (struttura del pacchetto `it.unicam.cs.mpgc.rpg126280`, vincoli architetturali MVC e conformità alle direttive accademiche).
- **Titolarità del Progetto:** La comprensione profonda della logica di dominio, delle scelte implementative e dell'architettura software rimane interamente in capo all'autore del progetto.