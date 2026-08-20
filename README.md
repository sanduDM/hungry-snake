# 🐍 Hungry Snake

A classic Snake game built in C++ for the Windows console, made as a first-year project for INTE 11223 - Programming Concepts.

## How to Play
- Start playing by selecting **1** from the start menu
- Earn **10 points** every time you eat a normal fruit
- After every **50 score**, a big fruit appears on screen for more than 4 seconds
- Eating the big fruit increases your score by **20**
- When your score hits **200, 400, and 600**, the game layout changes to harder gameplay
- You begin with **3 lives**
- If your snake hits the borders or walls, your life count decreases by 1
- When your life count reaches 0, the game is over
- Restart the game anytime by pressing **R**

## Controls
| Key | Action |
|-----|--------|
| W | Move Up |
| A | Move Left |
| S | Move Down |
| D | Move Right |
| X | Exit Game |
| R | Restart (after Game Over) |

## How to Compile & Run
This project uses Windows-specific libraries (`Windows.h`, `conio.h`), so it needs to be compiled on Windows.

**Using g++ (MinGW):**
```bash
g++ "HUNGRY SNAKE.cpp" -o HungrySnake.exe
./HungrySnake.exe
```

**Using Visual Studio / VS Code:**
Just open the `.cpp` file and build/run it — no external dependencies needed.

## Project Info
Made as part of the Programming Concepts module, Semester 1, First Year — MIT.

**Group 08**