# 🐍 Snake Game

The classic Snake game built with Python and Turtle graphics — featuring collision detection, score tracking, and increasing difficulty.

---

## Features

- **Classic Gameplay:** Control the snake, eat food, grow longer
- **Score System:** Points for each food eaten, high score persistence
- **Collision Detection:** Game over on wall or self-collision
- **Smooth Controls:** Arrow key movement with no reverse allowed
- **OOP Design:** Separate classes for Snake, Food, and Scoreboard

---

## Screenshot

```
┌─────────────────────────────────────┐
│  Score: 12        High Score: 23    │
├─────────────────────────────────────┤
│                                     │
│         ■ ■ ■ ■ ■ ●                │
│                   ■                 │
│                   ■                 │
│                        ◆ (food)     │
│                                     │
└─────────────────────────────────────┘
```

---

## Controls

| Key | Action |
|-----|--------|
| ↑ | Move Up |
| ↓ | Move Down |
| ← | Move Left |
| → | Move Right |

---

## Project Structure

```
snake-game/
├── main.py        # Game loop and setup
├── snake.py       # Snake class (movement, growth)
├── food.py        # Food class (random placement)
├── scoreboard.py  # Score display and high score
└── data.txt       # High score persistence
```

---

## How It Works

1. Snake starts in center, moving right
2. Food appears at random positions
3. Eating food: snake grows, score increases
4. Collision with wall or body: game over
5. High score saved to file for next session

---

## Tech Stack

- **Python 3**
- **Turtle** — Graphics and animation
- **OOP** — Modular class design

---

## Run Locally

```bash
git clone https://github.com/umbutun/snake-game.git
cd snake-game
python main.py
```

---

## What I Learned

- Game loop design and frame timing
- Coordinate-based collision detection
- Class inheritance (Snake segments)
- File I/O for saving high scores
- Event-driven programming (keyboard listeners)

---

## Part Of

🐍 [100 Days of Code — Python Projects](https://github.com/umbutun/python-100-days-of-code)

---

## License

[MIT License](LICENSE)
