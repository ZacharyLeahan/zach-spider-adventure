# Zach's Spider Adventure

A retro-style platformer game. Play it in any **browser on desktop or mobile** (`index.html`), or run the original **Python/Pygame** version (`main.py`).
<img width="991" height="785" alt="image" src="https://github.com/user-attachments/assets/b76fd8da-0a19-4634-91d5-5214f730adab" />
<img width="991" height="776" alt="image" src="https://github.com/user-attachments/assets/bba209b8-4c08-4fa9-8433-e7f61f483d05" />


## How to Play

- **Move**: Arrow keys or WASD (desktop) · on-screen ◀ ▶ buttons (mobile)
- **Jump**: Spacebar, Up arrow, or W (desktop) · JUMP button (mobile)
- **Goal**: Jump on spiders to defeat them and progress through levels
- **Lives**: You start with 2 blocks (lives) and can grow to 3
- **Combo System**: Chain kills in the air for bonus points
- **Restart**: Press 'R' (desktop) or tap the screen (mobile) when game over

## Features

- 10 levels with increasing difficulty
- Combo scoring system with multipliers
- High score tracking
- Procedural audio effects
- Level-specific background music

## Play in a browser (desktop & mobile)

The browser version is a single self-contained `index.html`. Because it loads the
`sound/` audio files, it needs to be served over HTTP (opening the file directly
disables audio in most browsers).

```bash
# From the project folder, start any static server, e.g.:
python -m http.server 8000
# then open http://localhost:8000/ on your computer or phone (same Wi-Fi)
```

To publish it for free, push the repo to GitHub and enable **GitHub Pages**
(Settings → Pages → deploy from `main` / root). It works on iOS Safari, Android
Chrome, and desktop browsers, and can be "Added to Home Screen" for fullscreen play.

- High scores are saved in the browser (`localStorage`).
- Progress and difficulty match the desktop version (10 levels, combo scoring).

## Run the Python/Pygame version (desktop)

### Requirements

- Python 3.6+
- Pygame
- NumPy

### Installation

```bash
pip install pygame numpy
```

### Run

```bash
python main.py
```

## Game Mechanics

- Jump on spiders from above to defeat them
- Avoid side/bottom collisions (they cost lives)
- Build combos by staying airborne
- Complete all 10 levels to win
