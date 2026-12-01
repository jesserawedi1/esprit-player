# 🔫 Esprit John Wick – 2D Game (Player Module)

A 2D side-view game written in **C** with **SDL2**, developed as an Esprit school project. This repository contains the **player module** (the "R4D" player code): movement, animation, physics, lives and score, and the on-screen HUD.

## ✨ Features

- 🏃 **Movement**: walk and run, with left/right facing
- 🦘 **Jumping** with gravity and ground collision
- 🔫 **Shoot** and 🥊 **melee attack** actions with their own animations
- 🎞️ **Sprite-sheet animation** driven by a state machine (idle, walk, run, jump, shoot, attack, hit, death)
- ❤️ **Lives and score system** (3 lives, game over when they reach 0)
- 💥 **Hit reaction** and **death animation**
- 📊 **HUD** showing player name, score and lives
- 🖼️ **Fallback background** drawn in code if no background image is found
- ⏱️ Fixed **60 FPS** game loop

## 🛠️ Tech Stack

| Area | Technology |
| --- | --- |
| Language | C (C99+) |
| Graphics / input | SDL2 |
| Image loading | SDL2_image (PNG) |
| Text rendering | SDL2_ttf |
| Build | Make + GCC |

## 📁 Project Structure

```
game/
├── assets/
│   ├── joueur1.png     # Player 1 sprite sheet (1536x1536, 6x6 frames of 256x256)
│   ├── joueur2.png     # Player 2 sprite sheet (not used yet)
│   ├── immobile.png    # Standing/idle image
│   ├── shoot.mp3       # Shooting sound (not used yet)
│   └── fond.png        # (optional) background image
├── header.h            # Structs (Joueur, Jeu) and function prototypes
├── main.c              # Entry point and main game loop
├── sources.c           # SDL setup, rendering, player logic, input
└── Makefile
```

## 🚀 Getting Started

### Prerequisites

You need GCC, Make and the SDL2 development libraries. On Ubuntu / Debian:

```bash
sudo apt update
sudo apt install build-essential libsdl2-dev libsdl2-image-dev libsdl2-ttf-dev fonts-dejavu-core
```

> The HUD font is loaded from `/usr/share/fonts/truetype/dejavu/DejaVuSans-Bold.ttf`, which is provided by `fonts-dejavu-core` on Debian-based systems. If it's missing, the game still runs but the HUD text won't be shown.

### Build and run

```bash
git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>/game
make
./prog
```

> Run the game **from inside the `game/` folder**, because assets are loaded with relative paths (`assets/...`).

To clean and rebuild:

```bash
rm -f prog *.o
make
```

## 🎮 Controls

| Key | Action |
| --- | --- |
| `D` / `→` | Move right |
| `A` / `←` | Move left |
| `Shift` + direction | Run |
| `W` / `↑` | Jump |
| `F` | Shoot |
| `G` | Melee attack |
| `Esc` | Quit |

## 🧠 How It Works

- **State machine**: the player is always in one state (`IDLE`, `MARCHE`, `COURSE`, `SAUT`, `TIR`, `ATTAQUE`, `MORT`). `changerEtat()` picks the matching row of the sprite sheet, frame count and animation speed.
- **Sprite sheet**: each frame is 256x256 in a 6x6 grid. Each row is one animation, and `animerJoueur()` advances the frames based on elapsed time.
- **Physics**: `appliquerPhysique()` applies gravity, horizontal friction on the ground and screen-edge limits.
- **Game loop** (`main.c`): events → input → physics → animation → render, capped at 60 FPS.

## 📌 Current Status and Next Steps

This is the player part of a larger game, so some pieces are still to come:

- [ ] Enemies and damage (`perdreVie()` and `ajouterScore()` are ready but not triggered yet)
- [ ] Bullets and hit detection for `tirerJoueur()` / `attaquerJoueur()`
- [ ] Player 2 (`joueur2.png` is included)
- [ ] Sound effects (`shoot.mp3`) with SDL2_mixer
- [ ] Background image and levels
- [ ] Menu and restart after game over

## 👥 Authors

Developed at **Esprit** by `<your name / team members>`.

## 📄 License

Educational project. Add a license of your choice (for example, MIT) in a `LICENSE` file.
