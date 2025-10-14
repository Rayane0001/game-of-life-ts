# 🎮 Conway's Game of Life

> **TypeScript implementation of Conway's Game of Life with interactive controls, predefined patterns, and real-time statistics.**

[![TypeScript](https://img.shields.io/badge/TypeScript-5.6.2-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Vite](https://img.shields.io/badge/Vite-6.0.5-646CFF?logo=vite&logoColor=white)](https://vitejs.dev/)

![Game Screenshot](images/game_of_life_screenshot.png)

---

## 🚀 Quick Start

```bash
# Clone and setup
git clone https://github.com/Rayane0001/game-of-life-ts.git
cd game-of-life-ts

# Install and run
npm install && npm run dev
```

**Access:** `http://localhost:5173`

---

## ✨ Features

🎯 **Start/Stop/Reset Controls** - Full simulation flow management  
📏 **Dynamic Grid Sizes** - Petit, Moyen, Grand, Très Grand options  
⚡ **Speed Adjustment** - Real-time simulation speed control  
🎨 **Predefined Patterns** - Pentomino, Base, Croix, Canon templates  
✏️ **Live Editing** - Add/remove cells during pause  
⏱️ **Step Duration Control** - Adjustable evolution delay  
📊 **Live Statistics** - Real-time living/dead cell counts  
💾 **Save/Load State** - Preserve and restore simulations  

---

## 🛠️ Tech Stack

### Core Technologies
- **TypeScript** `~5.6.2` - Type-safe JavaScript superset
- **Vite** `^6.0.5` - Modern build tool and dev server
- **HTML5 Canvas** - Grid rendering and visualization
- **CSS3** - Responsive UI styling

### Architecture
- **Game Logic** - Conway's rules implementation
- **State Management** - Cell grid and simulation state
- **Event Handling** - User interactions and controls
- **Template System** - Predefined pattern loading

---

## 📁 Project Structure

```
dom-ts-app/
├── src/
│   ├── main.ts          # Application entry point
│   ├── conway.ts        # Game of Life logic
│   ├── editeur.ts       # Editor and UI controls
│   ├── constantes.ts    # Constants and configurations
│   └── style.css        # Styling
├── images/
│   └── game_of_life_screenshot.png
├── package.json
├── tsconfig.json
└── vite.config.ts
```

---

## 🎮 How to Play

1. **Choose Grid Size** - Select from 4 size options
2. **Load Pattern** - Pick a predefined template or create your own
3. **Start Simulation** - Watch cells evolve following Conway's rules
4. **Adjust Speed** - Use slider to control evolution rate
5. **Live Edit** - Pause and manually add/remove cells
6. **Save State** - Preserve interesting patterns for later

---

## 📐 Conway's Rules

The simulation follows these simple rules:

1. **Underpopulation** - Cell dies if < 2 neighbors
2. **Survival** - Cell survives with 2-3 neighbors
3. **Overpopulation** - Cell dies if > 3 neighbors
4. **Reproduction** - Dead cell becomes alive with exactly 3 neighbors

---

## 🎯 Predefined Patterns

- **Pentomino** - Classic chaotic pattern
- **Base** - Stable foundation structure
- **Croix** - Cross-shaped configuration
- **Canon** - Glider gun pattern

---

## 🎓 Educational Value

This project demonstrates:

- **Cellular Automata** - Emergence from simple rules
- **Game Logic** - State management and evolution
- **TypeScript Classes** - OOP implementation
- **DOM Manipulation** - Dynamic UI updates
- **Event Handling** - User interaction management
- **Canvas Rendering** - Visual grid representation

---

## 📈 Project Highlights

✅ **Interactive Simulation** - Real-time cell evolution  
✅ **Multiple Grid Sizes** - Flexible canvas dimensions  
✅ **Pattern Library** - Predefined configurations  
✅ **Live Statistics** - Population tracking  
✅ **State Persistence** - Save/load functionality  
✅ **Type-Safe Code** - Full TypeScript implementation  

---

## 🔧 Development

```bash
# Run development server
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview
```

---

<div align="center">

**Developed with ❤️ using TypeScript** 🎮

[⭐ Star this repository](https://github.com/Rayane0001/game-of-life-ts)

</div>
