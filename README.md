# Mancala
**Authors:** Hannah Roddy, Johnny Tsai, Nishan Bhattarai

A two-player Mancala game in Java Swing, built around the MVC architecture with the Observer and Strategy design patterns.

## Use Cases and Design Diagrams
- Class diagram: docs/mancala_class_diagram.png
- Sequence diagram: docs/sequence_diagram.png
- Use cases: docs/use_cases.pdf

## Features
- Choice of board style (Wood or Metal) and starting stones per pit (3 or 4).
- Undo up to 3 times per turn, so a player can review a move before confirming it.
- Window can be resized, with stones keeping a stable, mostly non-overlapping layout in each hole.

## Setup and Running
**Requirements:** JDK 17 or newer. No external libraries are needed.
 
From the project root:
```bash
javac -d bin src/*.java
java -cp bin MancalaTest
```
Or open the project in an IDE such as VS Code, Eclipse, or IntelliJ and run `MancalaTest.java`.

## How to Play
1. Choose a board style, then the number of starting stones per pit.
2. Player A goes first. On your turn, pick up all stones from one of your own pits.
3. Use **Undo** to take back the move, or **Confirm Move** to end your turn.

## Rules
- **Board:** Each player has 6 pits on their side and a store (the Mancala) on their right.
- **Sowing:** Stones are dropped one per hole, counterclockwise, starting with the next pit.
  - Drop a stone into your own store when you pass it.
  - Skip your opponent's store.
- **Free turn:** If your last stone lands in your own store, you go again immediately. No confirmation is needed.
- **Capture:** If your last stone lands in an empty pit on your side, you capture it plus all stones in the opposite pit and move them to your store.
- **Game end:** The game ends when all pits on one side are empty. The other player moves their remaining stones into their own store.
- **Winner:** The player with the most stones in their store wins.
- **Undo limit:** Up to 3 undos per turn, and you can't undo twice in a row without making a move in between.

## Architecture
### Model 
- `MancalaBoard`: Holds stone counts for all 14 holes (12 pits and 2 stores) as an int array.
- `MancalaModel`: Contains all game logic, including sowing, captures, free turns, turn confirmation, and end-game detection. It notifies listeners whenever the state changes.
- `UndoManager`: Saves board snapshots before each move and enforces the undo limits.
 
### View and Controller
- `MancalaViewController`: Implements `MancalaListener` to repaint when the model changes. It also acts as the controller, turning pit clicks and button presses into model calls.
- `ConfigurationScreen`: Lets players pick a board style and starting stone count before the game begins.
 
### Design Patterns
- **Observer:** `MancalaListener` decouples the model from the view. The model calls `boardChanged()` on every registered listener.
- **Strategy:** `BoardStyle` is the interface for interchangeable board styles. `ConfigurationScreen` assigns the chosen style to the view at runtime.
  - `GradientBoardStyle`: An abstract base class with shared rendering code. It caches geometry, paints, and stone positions, and recomputes them only when the window is resized.
  - `WoodStyle` and `MetalStyle`: Concrete styles that supply their own colors.
 
### Entry Point
- `MancalaTest`: Creates the model and view, connects them, and opens the configuration screen.
