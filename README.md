<div align="center">

# 🎮 so_long

**A tiny 2D game engine built from scratch with MiniLibX. Collect items. Find the exit. Don't get eaten.**

![C](https://img.shields.io/badge/language-C-blue?style=for-the-badge&logo=c)
![42](https://img.shields.io/badge/school-42-black?style=for-the-badge)
![Score](https://img.shields.io/badge/score-125%2F100-brightgreen?style=for-the-badge)

**[Play it in your browser](https://houdaifa.dev/work/so-long/)**, made by [Houdaifa Drahm](https://houdaifa.dev/)

</div>

---

## 🧠 What is so_long?

`so_long` is a 42 graphical project where you build a small **2D top-down game** using the **MiniLibX** library. Load a map from a `.ber` file, render tiles, move your character, collect all collectibles, and reach the exit — while tracking your move count.

---

## 🕹️ Gameplay

- **W/A/S/D or Arrow Keys** — Move the player
- **ESC** — Quit the game
- Collect all items `C` before stepping on the exit `E`
- Move count is displayed in the terminal (and optionally on screen)

---

## 🗺️ Map Format (`.ber`)

Maps are text files with the following characters:

| Symbol | Meaning |
|--------|---------|
| `1` | Wall |
| `0` | Empty floor |
| `P` | Player start position |
| `E` | Exit |
| `C` | Collectible |

**Rules:**
- Must be rectangular
- Must be surrounded by walls (`1`)
- Must contain exactly 1 `P`, 1 `E`, and at least 1 `C`
- Must have a valid path from `P` to all `C`s and `E`

---

## 🚀 Usage

```bash
git clone https://github.com/Houdaifa1/so_long
cd so_long
make
./so_long maps/map.ber
```

---

## 🔧 Build

```bash
make        # Compile
make clean  # Remove objects
make fclean # Full cleanup
make re     # Rebuild
```

---

## 📁 Project Structure

```
so_long/
├── src/          # Game logic, rendering, input
├── textures/     # Sprite images (.xpm or .png)
├── maps/         # .ber map files
├── includes/     # Header files
└── Makefile
```

---

## 🖼️ Dependencies

- **MiniLibX** — 42's minimal X11/OpenGL graphics library
- **X11** (Linux) or **AppKit** (macOS)

---

<div align="center">
<i>So long as you collect everything, you'll find your way out.</i>
</div>
