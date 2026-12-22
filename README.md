# Game Arcade

🕹️ A growing collection of playable, zero-install HTML5 browser games.

- **Portfolio:** [dhavaldoriya.github.io](https://dhavaldoriya.github.io/)
- **Author:** [@dhavaldoriya](https://github.com/dhavaldoriya)

## Games

| Game | Genre | Play |
| :--- | :--- | :--- |
| **DEEPVEIN** | Arcade · Adventure · Endless | [`./deepvein/index.html`](./deepvein/index.html) |

## Run Locally

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000` in your browser.

## Add a New Game

1. Create a folder for your game (e.g., `my-game/`) with its own `index.html` and WebP images.
2. Add an entry to the `GAMES` array in [`index.html`](./index.html).
3. Refresh — the hub grid and tag filters update automatically.
