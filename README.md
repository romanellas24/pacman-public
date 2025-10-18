# Pacman – Laboratorio di Programmazione (Informatica per il Management) A.A. 2024/2025

**Corso:** Laboratorio di Programmazione — Informatica per il Management  
**Anno Accademico:** 2024/2025  
**Progetto:** Implementazione di *Pacman* con focus sui componenti sotto `gameObjects/`

---

## Obiettivo 🎯
L’obiettivo del progetto è **implementare tutti i file presenti nella cartella `gameObjects/`** per completare la logica del gioco *Pacman*.  
Ogni classe in questa cartella rappresenta un oggetto del gioco e deve essere sviluppata in conformità con le interfacce e le astrazioni fornite nel progetto (`abstracts/`, `core/`, `canvas/`, `utils/`).

> **Vincolo principale:** tutti i file sotto `gameObjects/` (`Wall.java`, `Ghost.java`, `Player.java`, `Food.java`) devono essere implementati e integrati correttamente nel gioco.

---

## Classi da implementare (`gameObjects/`) 🧩

### `Player.java` 🟡
Rappresenta Pacman (il giocatore).  
**Responsabilità principali:**
- Gestire l’input.
- Muovere Pacman nella mappa secondo la direzione scelta.
- Interagire con gli oggetti (`Food`, `Ghost`, `Wall`).
- Gestire vite, punteggio e stato (ad esempio, se è “vivo” o “morto”).
- Comunicare aggiornamenti al `GameUpdater`.

---

### `Ghost.java` 👻
Rappresenta un fantasma nemico.  
**Responsabilità principali:**
- Movimento automatico (AI semplice o casuale).
- Collisione con Pacman (uccide o viene mangiato a seconda dello stato).
- Aggiornamento della posizione in base al `Map` e `Direction`.

---

### `Food.java` 🍒
Rappresenta il cibo presente sulla mappa.  
**Responsabilità principali:**
- Fornire punteggio quando viene raccolto dal giocatore.
- Rimuoversi dalla mappa dopo essere stato mangiato.

---

### `Wall.java` 🧱
Rappresenta un muro o una barriera.  
**Responsabilità principali:**
- Impedire il passaggio a Pacman e ai fantasmi.
- Fornire informazioni di collisione al `Map` e agli altri oggetti.
- Potenzialmente disegnato tramite `WallTile`.

---

## Dipendenze e interfacce 🧠

Le classi sotto `gameObjects/` interagiscono con:
- **`abstracts/Controllable.java`** — definisce il comportamento controllabile da input.
- **`abstracts/Drawable.java`** — definisce come disegnare un oggetto a schermo.
- **`utils/Coordinates.java`** e **`utils/Direction.java`** — gestione delle posizioni e direzioni di movimento.
- **`core/Map.java`** — contiene la mappa e i riferimenti alle celle.
- **`canvas/Tile`** e derivate — rendering grafico degli oggetti.

---


## Specifiche di comportamento 🕹
- Il giocatore si muove con le frecce direzionali o WASD.
- I fantasmi si muovono in modo autonomo e ciclico.
- Il gioco termina quando:
    - Tutto il cibo è stato raccolto (livello completato);
    - Il giocatore perde tutte le vite (game over).
- Il punteggio viene aggiornato in base ai cibi raccolti e ai fantasmi mangiati.

---

## Compilazione ed esecuzione 🛠

```bash
javac Main.java
java Main
