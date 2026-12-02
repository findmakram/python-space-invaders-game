# Space Invaders (Pygame)

A 2D space shooter written in Python with [Pygame](https://www.pygame.org/). Fly your ship, shoot down waves of enemy ships, and survive as long as you can.

## Features

- Player ship with a health bar, movement in four directions and a laser cannon
- Red, green and blue enemy ships that descend and fire back
- Each new level adds more enemies
- Lives and level counters, with a "You Lost!" screen when you run out of lives or health

## Requirements

- Python 3.8+
- Pygame 2.5+ (installed from `requirements.txt`)

## Getting started

```bash
git clone https://github.com/findmakram/python-space-invaders-game.git
cd python-space-invaders-game
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
python main.py
```

Click the window to start.

## Controls

| Key | Action |
| --- | --- |
| `W` `A` `S` `D` | Move |
| `Space` | Shoot |

## Project structure

```
main.py           Game loop, ships, lasers, collisions and menus
assets/           Ship, laser and background sprites
requirements.txt  Python dependencies
```

## Author

Makram Ibrahim: [findmak.com](https://www.findmak.com) · [GitHub](https://github.com/findmakram) · [LinkedIn](https://www.linkedin.com/in/mak-ibrahim/)
