# BB-Zero: Chess AlphaZero & Others

**BB-Zero** has evolved from a single-game engine into a **Universal AlphaZero-Style Console** powered by a modular cartridge architecture. Using a single pure reinforcement learning pipeline (PUCT, MCTS, Dirichlet noise, and heuristic-free self-play), it can now train and play multiple classic board games on consumer hardware.

The goal of this new phase is ambitious: **bringing the BB-Zero architecture to Chess to challenge Stockfish**, while also testing its strength against the world's top benchmark engines across several other board games.

---

## The Origin & Top Priority: Spanish Checkers

Everything started with **BB-Zero for Spanish Checkers** ([view original repository](https://github.com/Coconut3600/BB-Zero)). Even though the engine has now expanded into a multi-game platform, **Spanish Checkers remains my favorite game and the project's #1 priority**, keeping the original mission alive: challenging and defeating **Profound**.

---

## Architecture: The "Console" (Family 19)

Instead of rewriting the engine for every game, BB-Zero separates the core search and training pipeline from each game's specific rules ("cartridges"):

* **Hybrid C++ / Python Core:** High-speed C++ bitboard self-play generation paired with GPU training (FP16).
* **Persistent `tt3` Tree (SoA):** A custom memory layout inspired by *Structure of Arrays* that recycles memory and scales to **512+ concurrent workers** on a standard gaming laptop (RTX 4060, 16 GB RAM).
* **Dual Neural Network Sizes:** **Small (6×128)** for high-volume game generation and fast validation, and **Large (10×192)** for maximum playing strength.
* **24/7 Continuous Training:** Automated sliding-window training cycles with periodic backups and seamless pause/resume support.

---

## Cartridge Catalog & Target Rivals

| Cartridge | Game | Board / Policy | Target Rival |
| :--- | :--- | :--- | :--- |
| `chess` | **Chess** | 8×8 | **Stockfish** |
| `damas_esp` | **Spanish Checkers** *(Priority)* | 8×8 · Pol 1024 | **Profound** |
| `dam_intern` | **International Draughts (FMJD)** | 10×10 · Pol 2500 | **Scan** |
| `dam_inglesas` | **English Checkers** | 8×8 · Pol 1024 | **KingsRow / Cake** |
| `damas_inv` | **Inverse Spanish Checkers** | 8×8 · Pol 1024 | **Torquemada / Adameuqrot** |
| `othello` | **Othello / Reversi** | 8×8 · Pol 65 | **EDAX** |
| `connect4` | **Connect 4** | 6×7 · Pol 7 | **Velena** |

---

## Console Preview (GUI)

### Chess
![BB-Zero Chess](images/chess.png)

### International Draughts (10×10)
![BB-Zero International Draughts](images/damas_internacionales.png)

### Othello / Reversi
![BB-Zero Othello](images/othello.png)

---

## Status & Release Plan

The complete pipeline (universal GUI, C++ core, and continuous training scripts) is now operational. As training cycles conclude for each cartridge, benchmark match results against target engines and trained neural networks will be published here.

**Author:** Alberto Cervantes  
**Keywords:** AlphaZero, Chess, Stockfish, Spanish Checkers, International Draughts, Othello, Connect 4, MCTS, PUCT, Reinforcement Learning, Neural Networks, C++, Python.
