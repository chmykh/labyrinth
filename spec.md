# Labyrinth game: specification

Current state as of 22 November 2026, matching the implemented and published game. Items marked **⚠ Unsure** are places where my understanding may be wrong or the intent changed and I could not be certain of the final state. Please correct them.

## 1. Overview and technical form

A single-screen logic game: a 5×5 labyrinth in which the player cannot see the whole map, does not know where they are on the board, and loses all map knowledge when teleported. The player keeps earlier knowledge as maps ("pieces") lying on one big board, and may try to merge them by hand.

- One self-contained HTML file with plain JavaScript and a canvas. No frameworks, no build step, no browser storage.
- Code should stay simple and commented (the author is not a web developer).
- All graphics are generated procedurally at runtime; there are no image files (see 4a).
- Controls: arrow keys and on-screen arrow buttons move the player. Mouse or finger: drag empty paper to pan, drag a map to move or merge it. Mouse wheel and on-screen buttons zoom.

## 2. Board and tiles

- Board: 5×5 tiles.
- Tile types: empty; start; finish; teleport entry; decoration; collectable colored key.
- Start and finish are empty tiles with a marker (hand-drawn letter S, star). A decoration only makes a tile visually distinct. Decoration icons are three different fixed icons: a kitten face (with a cheerful mouth shaped like ω, corners pointing up), a puppy face and a bird, very simplified, childish, hand drawn.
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
- **The player must not learn their position on the board.** The main view is one unlimited sheet of paper that scrolls (pan) in both directions and zooms. Zoom is 12 to 90 px per tile (default 44). Everything the player knows lies on this sheet as maps. The map the player is currently exploring is the **live map**; its first tile (game start, or the landing tile after a teleport) is where it began, and the live map grows around it.
- Every teleport leaves the live map behind as a piece of paper on the sheet and starts a new, blank live map at the landing tile. The new live map is placed on a blank spot of the sheet, usually 6 to 10 tiles from the previous one (farther if other maps are in the way). **The spot is chosen without using the true jump**, so it reveals nothing about the real board, and the camera glides there in a fixed 0.7 s for every jump. The player is not told how far they jumped.
- Camera: the view follows the player when they walk near the screen edge. Controls: drag empty paper to pan, wheel or ＋/− to zoom around the cursor, **Center on me**, **Fit all**.
- The player's tile is shown by a yellow highlighter-style box (no icon, so tile decorations stay visible).
- Unknown areas show blank notebook paper (see 4a). Known tiles show only their drawing (start, finish, teleport, decoration, key; a visited empty tile is a pen dot). Known walls are wavy ink lines, known doors are wavy lines in the key's color.
- The key inventory is shown above the board.

## 4a. Visual style (hand-drawn)

Approach assessed and chosen: procedural drawing at runtime instead of pre-generated images. Reasons: no image generator is available and a published page cannot load external images; fixed sprites would repeat identically and would need variants for every wall orientation, door color and tile size; embedded images would enlarge the file. A seeded random generator keeps each wall and icon looking the same on every redraw.

- **Paper:** gray-white notebook paper with a rough texture (soft, very transparent blotches, grain, fibres) tiled over the whole sheet, and a pale blue grid. One grid cell equals one tile, aligned with the tile edges, and the grid moves and scales with pan and zoom.
- **Known tiles:** no background and no frame; a tile consists only of its image. A visited empty tile is a small pen dot near the center (small random offset per tile, stable between redraws). There is no scrap of paper behind a map.
- **Walls:** slightly wavy dark-blue ink lines (two pen passes at larger zoom). **Doors:** wavy, thicker marker lines in the key's color.
- **Icons:** start is a handwritten S; finish is a gold star; teleport is a teal spiral; key is a drawn key in its color; decorations are the kitten, puppy and bird described in section 2. A collected key is dimmed. A teleport tile used to leave has a wobbly orange outline. Below 30 px per tile a simpler drawing is used (gold dot, ring, colored dot; whiskers, mouth and wing details omitted).
- **Player:** yellow highlighter-style box with a thin dark outline.
- **Maps being dragged** get a soft outline (see 6); resting maps have none.
- **Cheat view** uses the same style on the paper.
- **⚠ Unsure:** the S is a font character in a handwriting-style font stack, so its look depends on the player's system fonts. After a merge, a tile's wobble can differ slightly because it is seeded by its position.

## 5. Saved maps (pieces on the board)

- When the player teleports, the live map stays on the sheet as a piece. There is no separate panel and no list; pieces are placed by the game (see 4) and can then be moved by the player anywhere on the sheet.
- A map is stored as data, not an image: each tile stores a frozen appearance (start, finish, teleport, decoration + icon, key + color, empty); each boundary stores its type (wall, door color, free, for crossed passages). Each map also remembers where its original maps ended up, so jump arrows stay attached after merges.
- Maps are drawn at the board's zoom, like everything else (4a).
- A map may be at most 5×5 tiles.

## 6. Merging maps (player-driven)

- The game never merges automatically; the player decides. **Explicit decision.**
- **Gesture:** grab a map by one known tile and drag it. The map snaps to the grid and the grabbed tile follows the cursor. The merge target is the map that has a known tile under the cursor; the two tiles are overlaid and the rest is aligned accordingly.
- **Preview while dragging:** a soft outline around the dragged map is gray over blank paper, **green** if it can merge with the target, **red** if not. A short message under the board gives the reason.
- **Drop:** on green the maps merge. On red the dragged map jumps back to where it was, with the reason. On blank paper the map simply stays where it was dropped.
- **No overlap without merging:** dropping a map so that its known tiles lie on known tiles of any other map, without a valid merge, is red like a conflict and the map jumps back. This also applies to a third map the dragged map happens to touch.
- Tile rule: a tile known in only one map is taken as is. A tile known in both must be equal. Equal means the same appearance; any two teleports are equal; a collected key still counts as a key.
- Boundary rule: a wall, door (of a given color) or free passage known in one map merges only if the other has the same type or does not know that boundary.
- If the result would be wider or taller than 5 tiles, the merge is rejected.
- Accepted: both maps are replaced by the merged map at the target's position. It can be dragged and merged again.
- **The live map can be merged**, in either direction (drag an old map onto it or the live map onto an old map). The result stays the live map, keeps its frame, and the player keeps exploring inside it. **Explicit decision.** It makes teleports less punishing, which is accepted.
- An accepted merge need not match the true labyrinth (it is only checked for consistency). This is an intentional part of the gameplay.
- Mouse and finger drag both work (pointer events). **⚠ Unsure:** pinch zoom is not supported; touch users zoom with the buttons.

## 7. Jump arrows

- For each teleport jump there is one thin curved arrow (purple) from the teleport tile that was used, to the tile where the player landed, drawn on the board between the maps.
- This includes the latest jump: its landing is on the live map, so it has an arrow too.
- Arrows scale with zoom and follow their maps when these are dragged or merged. Merged maps can have several incoming or outgoing arrows, arrows to different maps, or an internal arrow (curved) inside one map. If both ends are the same tile, a small loop is drawn. Arrows stop just short of the tile centers so they do not cover the icons.
- **⚠ Unsure:** an arrow crossing other maps can cover parts of them.

## 8. Undo of merges

- Every merged map has a small ↶ button at its top-right corner (also the live map). It undoes that specific merge and restores the two maps it was made from, at their positions before the merge, in their original relative order.
- Undoing a merge of the live map keeps everything the player discovered since the merge; only the absorbed old map is split off again.
- Undo is per map (not a stack) and unlimited; earlier merges can be undone independently of later ones.
- **Explicit decision:** there is no undo of moves (not even limited).

## 9. Buttons

- **New game:** generates a new labyrinth.
- **＋ / −:** zoom. **Center on me:** the camera glides to the player. **Fit all:** zooms and centers so every map is visible.
- **Cheat: show/hide map:** toggles a view of the true board in place of the live map: all tiles, walls (including the outer border), doors, and the player's real position, drawn in the same hand-drawn style (collected keys appear dimmed). The state is kept when New game is pressed.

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
- Pre-generated images for the graphics: rejected in favor of procedural drawing (see 4a).
- Fixed 9×9 main view and a separate miniature panel with its own arrows: replaced by one unlimited, zoomable sheet.
- White tile backgrounds and a faint scrap of paper behind each map: removed.
- A two-click "pin" gesture for merging: considered; drag with preview was chosen.

## 12. Working preferences of the author

- Keep answers short (below one screen) unless elaboration is requested.
- The author is new to AI and web development and wants guidance, including how to talk to Claude.
- State assumptions after each version; make one change at a time.

## 13. Summary of unsure items

1. 16 walls instead of 5–15.
2. Dimmed keys after collection (testing aid) versus keys disappearing.
3. Landing on a teleport never triggers it.
4. Pinch zoom unsupported on touch screens.
5. Outer walls not distinguished from inner walls.
6. Keys no longer guaranteed to be needed once teleports can skip doors.
7. The letter S depends on system fonts; tile wobble can change slightly after a merge.
8. Arrows crossing other maps can cover parts of them.
9. Where the next map lands can be more than 10 tiles away when the sheet is crowded.
