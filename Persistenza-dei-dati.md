# 💾 Persistenza dei Dati

La gestione della persistenza dei dati in **QuestCraft** è stata progettata per garantire il salvataggio e il caricamento permanente sia dello stato di gioco corrente (`savegame.json`), sia della classifica storica dei punteggi e delle statistiche di partita (`leaderboard.json`).

---

## 1. Struttura dei Dati e DTO (`ScoreEntry` & `GameState`)

La rappresentazione e la modellazione dei dati da salvare sul disco sono affidate a classi Data Transfer Object (DTO) dedicate, collocate nel pacchetto `it.unicam.cs.mpgc.rpg126280.persistence`:

- **Data Transfer Object (DTO):** Le classi fungono da contenitori di dati completamente disaccoppiati sia dalla logica di dominio che dai componenti grafici JavaFX.
- **Sicurezza e Incapsulamento:** I campi chiave (es. `playerName`, `score`, `monstersDefeated`, `levelReached`, `timestamp`) garantiscono la coerenza dei dati e ne prevengono la manipolazione accidentale durante il flusso di esecuzione.
- **Modellazione dei Dati:**
  - `ScoreEntry`: Modellazione del singolo record per la classifica storica (nome giocatore, mostri sconfitti, livello raggiunto e punteggio finale calcolato).
  - `GameState`: Modellazione dello stato di salvataggio/caricamento di una partita in corso (coordinate dell'Eroe, punti vita rimasti, livello, inventario pozioni e disposizione dei mostri sulla griglia).

---

## 2. Gestione I/O e Serializzazione JSON

Le operazioni di lettura e scrittura su disco sono gestite in modo centralizzato dalle classi `JsonSaveManager` e `LeaderboardManager` tramite la libreria **Gson**.

- **Formato JSON:** I dati vengono serializzati in testo strutturato JSON umano-leggibile e deserializzati automaticamente in oggetti Java.
- **Principio di Responsabilità Unica (SRP):** I manager di persistenza si occupano unicamente delle operazioni di Input/Output su file. Il `GameController` invoca semplicemente i metodi di salvataggio/caricamento senza doversi occupare dei dettagli di formattazione o della gestione dello stream di I/O.
- **Robustezza e Gestione delle Eccezioni:** Le operazioni su file gestiscono le eccezioni di I/O (`IOException`) in modo sicuro con blocchi `try-catch`, garantendo che eventuali errori di lettura o file mancanti non causino mai il crash dell'applicazione (fornendo valori di fallback o creando automaticamente i file JSON al primo avvio).

### 🔄 Flusso di Salvataggio e Classifica
1. **Raggiungimento della Meta / Vittoria:** Quando l'Eroe raggiunge la casella della Meta `(4,4)`, il `GameController` intercetta la condizione di vittoria.
2. **Calcolo Statistiche & Punteggio:** Viene calcolato il punteggio complessivo dell'Eroe combinando mostri eliminati, livello raggiunto e salute residua.
3. **Scrittura su File:** `LeaderboardManager` aggiunge il nuovo oggetto `ScoreEntry` alla lista globale, ordina i punteggi in modo decrescente e aggiorna il file `leaderboard.json`.

---

## 3. Visualizzazione della Classifica nella View

La schermata della classifica trasforma i dati grezzi memorizzati sul file JSON in un'interfaccia visiva chiara ed elegante per l'utente:

- All'apertura della sezione **Classifica** dal menu principale o dalla schermata finale di gioco, la View richiede al `GameController` di caricare i record memorizzati.
- `LeaderboardManager` legge il file `leaderboard.json` e restituisce la lista ordinata dei punteggi migliori.
- L'interfaccia JavaFX formatta e popola la tabella della classifica presentando in modo ordinato i nomi dei giocatori, il numero di nemici sconfitti, il livello raggiunto e il punteggio totalizzato.