# Labyrinth

A paper-and-pencil-style logic game: explore a hidden labyrinth with keys, doors and teleports, without knowing where you are. Piece your map fragments together and find the exit.

An easy labyrinth:

![An easy labyrinth](Screenshot1.png)

Gameplay:

![Gameplay](Screenshot2.png)

[Playable version on my home page (possibly temporary)](https://chmykh.ee/progr/labyrinth.html)

[Wikipedia on the game family](https://en.wikipedia.org/wiki/Labyrinth_(paper-and-pencil_game))

## How to play

*Goal:* find the exit marked !. You don’t know where you are, so map the labyrinth as you go. Keys open doors: match the teeth to the strokes.

*Size:* 5 × 5 tiles. Easy games are sometimes 4 × 4, as shown at the top.

*Teleports:* stepping onto one sends you to another, and you start a new map. A teleport always leads to the same place, except for one on Hard, which alternates between two.

*Landmarks:* animals, plants and mushrooms never move, and each appears only once. If two maps show the same one, it’s the same spot.

*Maps:* drag a map and drop it onto another to merge them. A merge with no conflicts may still be wrong; ↶ undoes it.

## Files

- `spec.md`: the specification, should be enough to regenerate the HTML using AI
- `labyrinth.html`: the game (plain JavaScript and canvas, no dependencies)
- `LICENSE.txt`: GPL v2
- `README.md`: this file

## Author and license

(c) 2026 Alexander Serkov \* GPL v2 \* [chmykh.ee](https://chmykh.ee) \* [github.com/chmykh/labyrinth](https://github.com/chmykh/labyrinth)

See `LICENSE.txt` for the full license text.
