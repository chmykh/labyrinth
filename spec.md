# Labyrinth game: specification

Current intent as of 11 November 2026, derived from the design conversation. Items marked **⚠ Unsure** are places where my understanding may be wrong or the intent changed and I could not be certain of the final state. Please correct them.

## 1. Overview and technical form

A single-screen logic game: a 5×5 labyrinth in which the player cannot see the whole map, does not know where they are on the board, and loses all map knowledge when teleported. The player keeps earlier knowledge as small maps and may try to merge them by hand.

- One self-contained HTML file with plain JavaScript and a canvas. No frameworks, no build step, no browser storage.
- Code should stay simple and commented (the author is not a web developer).
- Controls: arrow keys and on-screen arrow buttons.

## 2. Board and tiles

- Board: 5×5 tiles.
- Tile types: empty; start; finish; teleport entry; decoration; collectable colored key.
- Start and finish are empty tiles with a marker (letter S, star). A decoration only makes a tile visually distinct. Decoration icons are three different fixed icons.
- Boundary between two adjacent tiles is one of: free passage; colored door; wall.
- Counts: 3 decorations, 3 keys (3 different colors), 3 doors (one per key color), 3 teleports.
- Walls: the original request was about 5–15 walls. The current generator uses a perfect maze with no wall removal, so there are always **16 walls**. **⚠ Unsure:** whether 16 is acceptable or the 5–15 range must be restored.

## 3. Player rules

- The player starts on the start tile with an empty key inventory.
- Moving in one of 4 directions:
  - Wall, or a door whose key is not in the inventory: the player does not move, and that boundary becomes known.
  - Free passage, or a door whose key is held: the player moves, and the new tile becomes known (the crossed boundary too).
  - The board's outer edge acts as a wall and is shown as an ordinary wall after bumping. **⚠ Unsure:** it is not distinguishable from an inner wall, which I assumed is intended.
- Keys are never used up; one key opens every door of its color, any number of times.
- Entering a key tile adds the key to the inventory. The key icon stays visible while the player stands there. After the player leaves, the key stays on the map **dimmed**. **⚠ Unsure:** the dimming was requested "for testing purposes"; the original behavior was that the key disappeared when the player left.
- Teleports: there are 3, forming a cycle (1st leads to the 2nd, 2nd to the 3rd, 3rd to the 1st). Walking onto a teleport tile moves the player to the next teleport's tile. Arriving by teleport does not trigger the tile the player lands on; they must step off and back on to use it. **⚠ Unsure:** whether landing on a teleport should really never trigger it (my assumption, to avoid an endless loop).
- Reaching the finish shows a message. The game continues until the player clicks New game.

## 4. Knowledge, visibility and the main view

- At the start, only the start tile is known. The player sees only tiles they have entered, and only boundaries they have bumped into or crossed.
- **The player must not learn their position on the board.** The main view is a 9×9-tile canvas. The tile where the current "frame" began (game start, or the landing tile after a teleport) is fixed in the center, and the player moves around it. The map does not scroll. A 5×5 board guarantees that everything known fits.
- The player's tile is shown by a yellow border (no icon, so tile decorations stay visible).
- Unknown areas are dark fog. Known tiles show their icons (start, finish, teleport, decoration, key). Known walls are dark lines, known doors are lines in the key's color.
- Every teleport clears all knowledge. The landing tile becomes the new center. The player is not told how far they jumped.
- The key inventory is shown above the board.

## 5. Miniatures (left panel)

- When the player teleports, the knowledge accumulated so far is saved as a miniature in a list to the left of the board, newest on top.
- The list scrolls vertically only when needed. It never shows a horizontal scrollbar. It is never narrower than the largest miniature plus its undo button.
- A miniature is stored as data, not an image. Each tile stores a frozen appearance (start, finish, teleport, decoration + icon, key + color, empty); each boundary stores its type (wall, door color, free, for crossed passages).
- Drawing: tile size 12 px (about 1/7 of the board). **⚠ Unsure:** the original request said about 1/10. Start is a letter S, finish a gold dot, keys a colored dot, teleports a ring, decorations their icon. The teleport tile that was used to leave has an orange outline.

## 6. Merging miniatures (player-driven)

- The game never merges automatically; the player decides. **Explicit decision.**
- Drag a miniature by one specific tile and drop it on one specific tile of another miniature. The two tiles are overlaid and the rest is aligned accordingly.
- Tile rule: a tile known in only one miniature is taken as is. A tile known in both must be equal. Equal means the same appearance; any two teleports are equal; a collected key still counts as a key.
- Boundary rule: a wall, door (of a given color) or free passage known in one miniature merges only if the other has the same type or does not know that boundary.
- If the result would be wider or taller than 5 tiles, the merge is rejected.
- Rejected: both miniatures stay unchanged and a short message says why. Dropping on itself does nothing.
- Accepted: both are removed and the merged miniature is inserted at the target's position. It can be dragged and merged again.
- An accepted merge need not match the true labyrinth (it is only checked for consistency). This is an intentional part of the gameplay.
- Mouse only. **⚠ Unsure:** touch screens are not supported, and I have not tried to make them work.

## 7. Jump arrows

- For each teleport jump there is one thin curved arrow (purple) from the teleport tile that was used, to the tile where the player landed, drawn between miniatures.
- The arrows are inside the scrolling list, so they move with it. Merged miniatures can have several incoming or outgoing arrows, arrows to different miniatures, or an internal arrow (curved) inside one miniature. If both ends are the same tile, a small loop is drawn.
- The latest jump has no arrow, because its landing is on the main board. **⚠ Unsure:** whether an arrow to the main board is wanted.

## 8. Undo of merges

- Every merged miniature has a small ↶ button next to it. It undoes that specific merge and restores the two miniatures it was made from, in their original relative order.
- Undo is per miniature (not a stack) and unlimited; earlier merges can be undone independently of later ones.
- **Explicit decision:** there is no undo of moves (not even limited).

## 9. Buttons

- **New game:** generates a new labyrinth (one button only).
- **Cheat: show/hide map:** toggles a view of the true board: all tiles, walls (including the outer border), doors, and the player's real position, drawn at the same offset as the known map. The state is kept when New game is pressed.

## 10. Labyrinth generation

1. **Maze:** a perfect maze (spanning tree) by loop-erased random walks. No walls are removed afterwards.
2. **Start and finish:** the start is a random tile. The finish is a random tile that is a dead end (exactly one non-wall side; the outer board edge counts as a wall, so it has "3 walls") and at least 6 steps of walking from the start.
3. **Doors:** three edges are chosen among the bridges that separate start from finish (removal of the edge disconnects them). Door colors are assigned randomly.
4. **Keys:** each key is on a free tile on the start side of its own door, so it can be found before the door is needed.
5. **Teleports:** three completely random free tiles, connected in a cycle. They may skip doors.
6. **Decorations:** three random free tiles.
7. **Verification:** the search over (position, keys held), including teleports, must find the finish. Otherwise the attempt is discarded and generation repeats (about 85% of attempts succeed). A different older generator exists in the code as a fallback only.

Not required (explicit decisions):

- Every teleport need not be essential.
- No teleport landing needs a nearby landmark; guessing without landmarks is part of the gameplay.

**⚠ Unsure:** an early requirement was that all keys are actually needed. The current doors lie on bridges between start and finish, which usually makes keys necessary, but teleports can now bypass a door, and the check that every key is needed was removed. I assume this is acceptable.

## 11. Rejected or dropped ideas

- Prim's algorithm was tried next to the chosen one and removed.
- Removing walls next to teleports and removing 1–11 (later 1–3) random walls were both tried and removed.
- Numbered jump badges, hover highlighting and player-drawn arrows were discussed; automatic arrows were chosen.
- Automatic merging, undo of moves, and global merge-undo stack: rejected.

## 12. Working preferences of the author

- Keep answers short (below one screen) unless elaboration is requested.
- The author is new to AI and web development and wants guidance, including how to talk to Claude.
- State assumptions after each version; make one change at a time.

## 13. Summary of unsure items

1. 16 walls instead of 5–15.
2. Dimmed keys after collection (testing aid) versus keys disappearing.
3. Landing on a teleport never triggers it.
4. Miniature size (1/7 versus 1/10).
5. No arrow for the latest jump.
6. Touch screens unsupported.
7. Outer walls not distinguished from inner walls.
8. Keys no longer guaranteed to be needed once teleports can skip doors.
