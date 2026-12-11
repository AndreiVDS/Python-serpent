# Snake

The classic **Snake** game, rendered on an HTML `<canvas>`. Eat the food, grow longer,
don't hit the wall or yourself.

> The repo name is a play on words (*snake → serpent → python*) — the game itself is
> written in **JavaScript**, not Python.

## Features

- 30 px grid on a 600×600 canvas.
- Score +10 per food; food spawns at a random cell with a random colour.
- Plays on **phone and desktop**: the board scales to any screen; swipe on the board or use the
  on-screen pad (shown on touch devices); arrow keys or WASD on a keyboard.
- Direction changes are applied once per tick, so two quick key presses can't reverse the snake into itself.
- Best score saved in the browser; Enter restarts after a game over.
- Self- and wall-collision detection, game-over screen with a replay button.
- Sound effect on eating.

## Stack

`HTML` · `CSS` · `Vanilla JavaScript` (Canvas API) — no libraries, no build.

## Play

Live: <https://python-serpent.vercel.app> — or open `index.html` in a browser.
