**Tic Tac Toe Game (Java)**
**Overview**

Tic Tac Toe is a console-based Java game where two players take turns marking spaces on a 3×3 board using X and O. The game checks for winning combinations across rows, columns, and diagonals and declares the winner or a draw accordingly.

**Features**
- Two-player gameplay
- Interactive console interface
- Input validation for row and column positions
- Prevents overwriting occupied cells
- Automatic winner detection
- Draw match detection
- Simple and beginner-friendly implementation
  
**Technologies Used**
- Java
- Arrays (2D Arrays)
- Methods
- Loops
- Conditional Statements
- Scanner Class
  
**Project Structure**
```text
Java-Tic-Tac-Toe/
│
├── Screenshots/
│   ├── game_start.png
│   ├── player_x_win.png
│   └── draw_match.png
│
├── tic_tac_toe.java
└── .gitignore
└── .gitignore
```

**Compile the program:**
```bash
javac tic_tac_toe.java
```
**Run the program:**
```bash
java tic_tac_toe
``` 
**Game Rules**
- Player X starts the game.
- Players enter row and column values between 0 and 2.
- A player cannot place a mark in an occupied cell.
- The first player to complete a row, column, or diagonal wins.
- If all cells are filled and no player wins, the game ends in a draw.
  
**Screenshots**

### Game Start
Game Start[game_start.png]

### Player X Wins
Player X Wins[player_x_win.png]

### Draw Match
Draw Match[draw_match.png]

**Concepts Practiced**
- 2D Array Manipulation
- Method Creation
- Game Logic Design
- Input Validation
- Control Flow Statements
- Problem Solving
