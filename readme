# 🎛️ Gizmo

**A handheld smart-home controller you run in your browser.**

The Gizmo is a little device with a screen and buttons for controlling your house —
lights, locks, climate, music, alarms, and a few games for when the chores are done.
This repo is its web UI: **15 screens + 12 games**, a dark neon theme, per-user
profiles with their own colors, and a background music player that follows you
around the whole app.

Built by a kid and a dad, with Friday (the AI assistant living inside the Gizmo)
keeping us company.

| Home | Games |
| --- | --- |
| ![Home screen](screenshots/home.png) | ![Games hub](screenshots/games.png) |

| Lights | Pixel Snake (actually running) |
| --- | --- |
| ![Lights](screenshots/lights.png) | ![Snake](screenshots/snake.png) |

---

## ✨ Features

- **Profile login** with an on-screen PIN pad — each profile gets its own name,
  avatar, theme color, welcome message, and home-screen shortcuts
- **HOME / AWAY routines** — one tap unlocks the doors and lights up, or locks up and dims
- **Lights** — per-room on/off and dimmers, scene buttons (Home, Away, Movie), house power stats
- **Climate** — big dial, °F/°C readout, quick presets (Beach, Sleep, Away…), humidity, fan, power
- **Locks** — front/back/garage/basement with live status
- **TV remote** and **music player** with a mini-player bar on every screen
- **Alarms & reminders**, **calendar**, **notes** (saved through the API)
- **Voice messages** with text-to-speech
- **Themes** — pick an accent color that sticks to your profile
- **Security panel** with status overview
- **Friday** — a chat assistant that can run on a local [Ollama](https://ollama.com) model
- **12 games** — Snake, Snake.io, Tetris, Pong, Breakout, Frogger, Space Invaders,
  Memory, Rock Hero, Crystal Caves, Pixel FPS, and a Mario-style platformer
- **Background music** with chiptune tracks synthesized live in the browser

![Login screen](screenshots/login.png)
![Temperature](screenshots/temperature.png)

## 🚀 Quick start

### Option A — the full version (with saving)

```bash
python3 server.py
# then open http://localhost:8090
```

Python 3 standard library only — **no packages to install**. On first run it
creates `data/gizmo.db` and its tables automatically. This version backs the
Notes screen, HOME/AWAY routines, and house state with a real database.

### Option B — the one-file version

Open **`gizmo-single.html`** in any browser. The entire UI (all 27 pages,
styles, scripts, and game images) is packed into that single file — it works
straight from disk, from a USB stick, or hosted anywhere. Only the
server-backed features (Notes saving, routines) are inactive in this mode.

> **Demo login:** pick any profile and enter PIN **`1234`** (Guest too).
> Names are placeholders: `Example Name 1` … `Example Name 5`.

## 🗂️ API

Used by the Notes, routines, and house-state screens:

| Method | Endpoint | What it does |
| --- | --- | --- |
| `GET` | `/api/notes` | List notes for a user |
| `POST` | `/api/notes` | Create / update a note |
| `POST` | `/api/routines/run` | Run the `home` or `away` routine |
| `GET` | `/api/routines/recent` | Recent routine history |
| `GET` | `/api/house/state` | Full house state (lights, locks, climate…) |
| `PUT` | `/api/house/state` | Update one state value |

## 📦 How the one-file bundle works

`build_single.py` merges the whole app into `gizmo-single.html`:

1. **Pages → sections.** Every page becomes a `<section>`; a tiny router shows one
   at a time and rewires `href="lights.html"` links to in-file navigation.
2. **Scoped CSS.** Each page's styles get prefixed (`#page-lights .title`) so pages
   can't accidentally restyle each other — same isolation as separate files.
3. **Per-page JavaScript sandbox.** Each page's code runs inside its own function
   with a private `document` (so every game can have its own `#gameCanvas`),
   and only runs while that page is open. Timers, listeners, and animation
   frames are cleaned up on exit, just like unloading a real page.
4. **Inlined assets.** Game images are embedded as data URIs, so there are zero
   external files.

Rebuild it after changing anything:

```bash
python3 build_single.py
```

## 🗃️ Project structure

| Path | Purpose |
| --- | --- |
| `index.html` + `app.js` | Home screen and profile personalization |
| `login.html` | Profile picker + PIN pad |
| `lights/temperature/locks/tv/music…` | One file per screen |
| `games/` | The 12 games (+ `games/assets/` sprites) |
| `friday.html` + `friday-ai.js` | Friday, the chat assistant |
| `server.py` | Static server + REST API + SQLite |
| `style.css` | Shared theme (neon-on-dark, honeycomb background) |
| `build_single.py` | Builds the one-file bundle |
| `SCRATCH-CHEATSHEET.md` | Scratch → JavaScript translation notes |

## 🧠 A note on privacy

All people in this repo are placeholders (`Example Name 1`, PIN `1234`) —
there is no real personal data here. Runtime data (`data/`), caches, and the
name-scrubbing tool are excluded via `.gitignore`.

## 📜 License

MIT — go build something cool.
