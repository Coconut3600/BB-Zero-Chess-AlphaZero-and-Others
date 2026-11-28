# BB-Zero: Chess AlphaZero & Others

**BB-Zero** is a multi-game, AlphaZero-style engine built around a shared pure reinforcement learning pipeline (PUCT, MCTS, Dirichlet noise, and self-play with no heuristics). 

The purpose of this project is straightforward: **train neural networks for weeks through continuous self-play** across several classic board games—including **Chess**—to see if they can challenge and defeat some of the strongest engines in the world, such as **Stockfish**.

Once training is completed, I plan to release a simple standalone program so anyone can play directly against the trained neural networks.

---

## Origin & Top Priority: Spanish Checkers

This project started with **BB-Zero for Spanish Checkers** ([view original repository](https://github.com/Coconut3600/BB-Zero)). Although I have expanded the same training pipeline to support multiple games, **Spanish Checkers remains my favorite game and my #1 priority**, with the main goal still being to challenge and defeat **Profound**.

---

## How It Works

Instead of building a new engine from scratch for each game, BB-Zero reuses the same core search and training pipeline while swapping only the game-specific rules:

* **Hybrid C++ / Python Engine:** Fast C++ bitboard self-play generation paired with GPU training (FP16).
* **Persistent `tt3` Search Tree:** A custom memory architecture developed independently (similar to *Structure of Arrays*) that recycles memory and scales to **512+ concurrent workers** on an RTX 4060 (16 GB RAM).
* **Two Network Sizes:** **Small (6×128)** for high-volume self-play and fast testing, and **Large (10×192)** for maximum playing strength.
* **Long-Term Self-Play:** Automated sliding-window training cycles designed to run 24/7 for weeks with automatic backups.

---

## Supported Games & Target Engines

| Game | Board / Policy | Target Engine |
| :--- | :--- | :--- |
| **Chess** | 8×8 | **Stockfish** |
| **Spanish Checkers** *(Priority)* | 8×8 · Pol 1024 | **Profound** |
| **International Draughts (FMJD)** | 10×10 · Pol 2500 | **Scan** |
| **English Checkers** | 8×8 · Pol 1024 | **KingsRow / Cake** |
| **Inverse Spanish Checkers** | 8×8 · Pol 1024 | **Torquemada / Adameuqrot** |
| **Othello / Reversi** | 8×8 · Pol 65 | **EDAX** |
| **Connect 4** | 6×7 · Pol 7 | **Velena** |

---

## GUI Previews

### Chess
![BB-Zero Chess](images/chess.png)

### International Draughts (10×10)
![BB-Zero International Draughts](images/damas_internacionales.png)

### Othello / Reversi
![BB-Zero Othello](images/othello.png)

---

## Status & Release Plan

The multi-game training pipeline is ready and running. As each neural network finishes its training cycles, I will publish match results against the target engines and release a simple program with the trained models included so anyone can play against them.

**Author:** Alberto Cervantes  
**Keywords:** AlphaZero, Chess, Stockfish, Spanish Checkers, International Draughts, English Checkers, Othello, Connect 4, MCTS, PUCT, Reinforcement Learning, Neural Networks, C++, Python.
