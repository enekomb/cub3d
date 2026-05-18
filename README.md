# cub3d — 3D Raycasting Engine in C

> 42 Urduliz — Common Core project

A 3D game engine built from scratch using **raycasting** — the same technique used by Wolfenstein 3D. Renders a first-person 3D view of a maze defined in a `.cub` map file.

---

## Features

- First-person 3D rendering via DDA raycasting algorithm
- Textured walls (different texture per cardinal direction)
- Configurable floor and ceiling colors (RGB)
- Player movement: `W` `A` `S` `D` + arrow key rotation
- Map validation with detailed error reporting
- Custom `.cub` map format

## Build & Run

```bash
make
./cub3d maps/good/dungeon.cub
```

## Map Format

```
NO ./textures/north.xpm
SO ./textures/south.xpm
WE ./textures/west.xpm
EA ./textures/east.xpm
F 220,100,0
C 225,30,0

111111
100001
1000N1
100001
111111
```

## Project Structure

```
cub3d/
├── main.c          # Entry point
├── cube.h          # Shared header
├── parse/          # Map and asset parsing
├── ray/            # Raycasting engine
├── game/           # Game loop, rendering
├── get_next_line/  # GNL utility
├── utils/          # libft utilities
├── textures/       # XPM texture files
├── maps/           # Test maps (good & bad)
└── mlx_linux/      # MiniLibX graphics library
```

## Technical Highlights

| | |
|---|---|
| Rendering | DDA raycasting algorithm |
| Graphics | MiniLibX (X11) |
| Textures | XPM format |
| Map parsing | Full validation + error handling |

## Skills

`C` `Raycasting` `3D Graphics` `Mathematics` `Game Development` `MiniLibX`

---

## Academic Integrity

This repository is shared for **educational and portfolio purposes only**.

**For 42 students:**
- Do not copy this code for your own project submissions
- Use it as a reference to understand concepts and approaches
- Write your own original solution — that is the only way to actually learn

*42's core values are learning through practice, peer collaboration, and genuine problem-solving.*

---

## License

MIT — see [LICENSE](LICENSE) for details.
Copyright (c) 2026 Eneko Muñoz Bordona