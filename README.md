<div align="center">

# Java Snake Game

A classic Snake game for the desktop, built in Java with Swing and shipped as a runnable JAR.

![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Swing](https://img.shields.io/badge/GUI-Swing-5382A1?style=flat-square)
![License](https://img.shields.io/badge/license-MIT-blue?style=flat-square)

</div>

## Overview

A personal project implementing the classic Snake game: steer the snake to eat apples, grow longer and avoid the walls and your own body. The game runs on a Swing `javax.swing.Timer` game loop and renders everything with Java 2D in a single `JPanel`.

## Features

- 600 x 600 play field on a 25 px grid, ticking every 100 ms
- Arrow-key controls with protection against reversing directly into yourself
- Randomly placed apples; each one grows the snake and increments the score
- Live score display and collision detection for walls and the snake's own body
- Game-over screen showing the final score; press any key to restart
- Prebuilt executable `SnakeGame.jar`

## Tech Stack

| Layer | Technology |
|-------|------------|
| Language | Java (switch expressions with `->`, Java 14+) |
| GUI | Swing / AWT (Java 2D rendering, `KeyAdapter`, `Timer`) |
| Packaging | Executable JAR (`MANIFEST.MF`, `Main-Class: com.patric.SnakeGame`) |

## Getting Started

### Prerequisites
- To run the committed `SnakeGame.jar`: Java 17 or newer (built with `--release 17`)
- To build from source: JDK 14 or newer

### Installation & Run
```bash
git clone https://github.com/patricnilackshan/snake-game-java.git
cd snake-game-java

# Option 1: run the prebuilt JAR (Java 17+)
java -jar SnakeGame.jar

# Option 2: compile and run from source (JDK 14+)
javac --release 17 -d bin src/com/patric/*.java
java -cp bin com.patric.SnakeGame
```

### Building the JAR
```bash
javac --release 17 -d bin src/com/patric/*.java
cd bin
jar cvfm ../SnakeGame.jar ../MANIFEST.MF com/patric/*.class
```

The `--release 17` flag keeps the JAR runnable on any Java 17+ runtime (17 is a widely deployed LTS release). Lower it (14 or later) for older runtimes.

## Usage

- Use the arrow keys to change the snake's direction
- Eat the red apples to grow and increase your score
- Avoid hitting the walls or your own body
- Press any key on the game-over screen to restart

## Project Structure

```
snake-game-java/
├── src/com/patric/
│   ├── SnakeGame.java    # Entry point
│   ├── GameFrame.java    # Game window (JFrame)
│   └── GamePanel.java    # Game loop, logic, input and rendering
├── MANIFEST.MF           # JAR manifest (Main-Class)
├── SnakeGame.jar         # Prebuilt executable JAR
├── README.md
└── LICENSE
```

## License

Distributed under the MIT License. See [`LICENSE`](LICENSE) for details.

## Author

**Patric Nilackshan** — [GitHub](https://github.com/patricnilackshan) · [LinkedIn](https://linkedin.com/in/patricnilackshan)
