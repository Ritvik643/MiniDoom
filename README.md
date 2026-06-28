# DoomPy: 3D Raycasting Engine & Game

A retro-style 3D raycasting game engine built from scratch in Python. Inspired by classic shooters like *Wolfenstein 3D* and *DOOM*, this project uses Pygame for graphics rendering/sound and Numba for high-performance CPU-based raycasting math.

---

## 🚀 Features

* **3D Raycasting Engine**: Dynamic field-of-view (FOV) wall projection and depth scaling.
* **Textured Walls & Sprites**: Real-time rendering of textured environments, animated decor sprites, and enemy NPCs.
* **High Performance**: Optimized raycasting loops compiled on-the-fly using Numba's `@njit` JIT compiler.
* **Combat & Weapon System**: Animated shotgun weapons with muzzle flash, impact SFX, and target hit detection.
* **Mini-Map Overlay**: Real-time 2D top-down map showing player position, orientation vector, and surrounding walls.
* **Atmospheric Audio**: Playback of background soundscapes, weapon discharge audio, and enemy pain/elimination sound effects.
* **Interactive Environment**: Destructible barrels, flame animations, and interactive doors.

---

## 🎮 Controls

| Action | Control |
| :--- | :--- |
| **Move / Strafe** | `W` `A` `S` `D` |
| **Look / Turn** | Mouse Movement *or* `Left` / `Right` Arrow Keys |
| **Shoot** | `Left Mouse Click` |
| **Quit Game** | `Esc` *or* Click Window Close button |

---

## ⚙️ Installation & Running

### Prerequisites
Make sure you have **Python 3.9+** installed on your system.

### 1. Clone or Download
Ensure your terminal is navigated to the project directory:
```bash
cd /path/to/Python-DOOM-master
```

### 2. Install Dependencies
Install the required packages (`pygame` and `numba`):
```bash
python3 -m pip install -r requirements.txt
```

### 3. Run the Game
Execute the main entry point:
```bash
python3 main.py
```

---

## 🛠️ How it Works

The engine runs a two-step raycasting algorithm to construct the 3D projection:
1. **Vertical Grid Checks**: Casts rays looking for grid intersections along the vertical lines of the 2D matrix map.
2. **Horizontal Grid Checks**: Casts rays looking for grid intersections along the horizontal lines of the 2D matrix map.

The ray caster compares the distance to the vertical and horizontal intersections, selects the closer one, applies a fish-eye correction factor, and projects the corresponding texture slice scaled by depth. 

Performance critical portions of code inside `ray_casting.py` and `interaction.py` are JIT-compiled with **Numba** to bypass Python's execution overhead, achieving stable 60+ FPS gameplay.

---

## 📄 License & Attribution

This project is licensed under the **MIT License** - see the [LICENSE](LICENSE) file for details.

*Original engine implementation by [Stanislav Petrov](https://github.com/StanislavPetrovV).*
