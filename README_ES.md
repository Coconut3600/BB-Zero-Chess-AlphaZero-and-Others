# BB-Zero: Chess AlphaZero y otros

**BB-Zero** es un motor multijuego estilo AlphaZero construido sobre un mismo *pipeline* de aprendizaje por refuerzo puro (PUCT, MCTS, ruido de Dirichlet y *self-play* sin heurísticas).

El objetivo de este proyecto es directo: **entrenar redes neuronales durante semanas mediante *self-play* continuo** en varios juegos de mesa clásicos —incluyendo el **Ajedrez**— para comprobar si logran desafiar y derrotar a algunos de los motores más fuertes del mundo, como **Stockfish**.

Una vez concluidos los entrenamientos, planeo publicar un programa sencillo e independiente para que cualquier persona pueda jugar directamente contra las redes neuronales entrenadas.

---

## Origen y Prioridad Principal: Damas Españolas

Este proyecto comenzó con **BB-Zero para Damas Españolas** ([ver repositorio original](https://github.com/Coconut3600/BB-Zero)). Aunque he expandido el mismo *pipeline* de entrenamiento para soportar múltiples juegos, **las Damas Españolas siguen siendo mi juego favorito y mi prioridad #1**, manteniendo como meta principal desafiar y derrotar a **Profound**.

---

## Cómo Funciona

En lugar de construir un motor desde cero para cada juego, BB-Zero reutiliza el mismo núcleo de búsqueda y entrenamiento, cambiando únicamente las reglas específicas de cada tablero:

* **Motor Híbrido C++ / Python:** Generación rápida de partidas en C++ con *bitboards* combinada con entrenamiento en GPU (FP16).
* **Árbol de Búsqueda Persistente `tt3`:** Diseño propio de memoria desarrollado de forma independiente (similar a *Structure of Arrays*) que recicla memoria y escala a **512+ workers simultáneos** en una RTX 4060 (16 GB RAM).
* **Dos Tamaños de Red:** **Chica (6×128)** para alto volumen de partidas y pruebas rápidas, y **Grande (10×192)** para máxima fuerza de juego.
* **Self-Play a Largo Plazo:** Ciclos automáticos de entrenamiento con ventana deslizante (*sliding window*) diseñados para correr 24/7 durante semanas con respaldos automáticos.

---

## Juegos Soportados y Motores Objetivo

| Juego | Tablero / Política | Motor Objetivo |
| :--- | :--- | :--- |
| **Ajedrez (Chess)** | 8×8 | **Stockfish** |
| **Damas Españolas** *(Prioridad)* | 8×8 · Pol 1024 | **Profound** |
| **Damas Internacionales (FMJD)** | 10×10 · Pol 2500 | **Scan** |
| **Damas Inglesas (Checkers)** | 8×8 · Pol 1024 | **KingsRow / Cake** |
| **Damas Inversas (Españolas)** | 8×8 · Pol 1024 | **Torquemada / Adameuqrot** |
| **Othello / Reversi** | 8×8 · Pol 65 | **EDAX** |
| **Connect 4** | 6×7 · Pol 7 | **Velena** |

---

## Vistas Previas de la Interfaz (GUI)

### Ajedrez (Chess)
![BB-Zero Chess](images/chess.png)

### Damas Internacionales (10×10)
![BB-Zero Damas Internacionales](images/damas_internacionales.png)

### Othello / Reversi
![BB-Zero Othello](images/othello.png)

---

## Estado y Plan de Lanzamiento

El *pipeline* multijuego ya está listo y en funcionamiento. Conforme cada red neuronal termine sus ciclos de entrenamiento, publicaré los resultados de los enfrentamientos contra los motores objetivo y liberaré un programa sencillo con los modelos entrenados incluidos para que cualquiera pueda jugar contra ellos.

**Autor:** Alberto Cervantes  
**Palabras clave:** AlphaZero, Ajedrez, Chess, Stockfish, Damas Españolas, Damas Internacionales, Damas Inglesas, Othello, Connect 4, MCTS, PUCT, Aprendizaje por Refuerzo, Redes Neuronales, C++, Python.
