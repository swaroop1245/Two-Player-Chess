# Two-Player Chess Game

A fully functional two-player chess game built with Python and Tkinter. This project was created during my early days as a computer science student, representing one of my first attempts at building a complete desktop application with a graphical user interface.

## 🎯 Project Overview

This chess application provides a complete chess playing experience for two players on the same machine. It features a clean, intuitive interface with all standard chess rules implemented, including special moves like castling and pawn promotion.

## ✨ Features

- **Complete Chess Rules**: All standard chess piece movements (pawn, rook, knight, bishop, queen, king)
- **Special Moves**: 
  - Castling (kingside and queenside)
  - Pawn promotion with piece selection
  - En passant detection
- **Game Mechanics**:
  - Turn-based gameplay with visual indicators
  - Check and checkmate detection
  - Move validation to prevent illegal moves
  - Time control with customizable time limits and increments
- **User Interface**:
  - 8x8 chessboard with alternating square colors
  - Visual piece representation using images
  - Timer display for both players
  - Coordinate labels (a-h, 1-8) for easy navigation
  - Game over notifications

## 🛠️ Technologies Used

- **Python 3**: Core programming language
- **Tkinter**: GUI framework for the desktop application
- **PIL (Pillow)**: Image processing for chess piece graphics

## 📋 Requirements

- Python 3.x
- tkinter (usually included with Python)
- Pillow library (`pip install Pillow`)

## 🚀 How to Run

1. Clone this repository:
   ```bash
   git clone https://github.com/yourusername/Two-Player-Chess.git
   cd Two-Player-Chess
   ```

2. Install required dependencies:
   ```bash
   pip install Pillow
   ```

3. Run the game:
   ```bash
   python Code.py
   ```

4. Select your preferred time control when prompted (e.g., 5|0, 10|10, etc.)

## 🎮 How to Play

1. **Starting the Game**: Launch the application and select your time control format
2. **Making Moves**: 
   - Click on a piece to select it (highlighted in cyan)
   - Click on the destination square to move the piece
3. **Special Moves**:
   - **Castling**: Move the king two squares toward a rook (if conditions are met)
   - **Pawn Promotion**: When a pawn reaches the 8th rank, a dialog will appear to choose the promotion piece
4. **Time Control**: Each player has a timer that counts down. Time increments are added after each move based on your selected format

## 📁 Project Structure

```
Two-Player-Chess/
├── Code.py              # Main game logic and GUI
├── TimeSelector.py      # Time control selection interface
├── White/               # White chess piece images
│   ├── bishop.png
│   ├── king.png
│   ├── knight.png
│   ├── pawn.png
│   ├── queen.png
│   └── rook.png
└── Black/               # Black chess piece images
    ├── bishop.png
    ├── king.png
    ├── knight.png
    ├── pawn.png
    ├── queen.png
    └── rook.png
```

## 🎓 Learning Experience

This project was developed as a learning exercise during my college years. It demonstrates:

- Object-oriented programming concepts
- GUI development with Tkinter
- Game logic implementation
- Event-driven programming
- Image handling and display
- State management in game applications

## 🔮 Future Improvements

While this was an early project, potential enhancements could include:
- AI opponent implementation
- Move history and undo functionality
- Save/load game functionality
- Online multiplayer support
- Enhanced graphics and animations
- Sound effects

## 📝 Notes

This project represents my journey as a beginner programmer. The code structure and implementation reflect my learning process at the time. I'm sharing it to showcase my growth and early passion for software development.

## 👤 Author

Created as a student project during my computer science studies.

---

*Note: This project was created during my early programming days. While the code may not follow all modern best practices, it represents a complete, functional application that demonstrates fundamental programming concepts and problem-solving skills.*
