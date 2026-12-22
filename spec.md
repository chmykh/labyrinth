# Labyrinth game: specification

Current state as of 19 December 2026, matching the implemented and published game, except section 10: it describes the labyrinth generator accepted on a separate test page, which is not yet built into the game. Items marked **⚠ Unsure** are places where my understanding may be wrong or the intent changed and I could not be certain of the final state. Please correct them.

Changes since version 3 (22 November 2026): keys and doors are told apart by tooth count instead of color; all graphics use the wall ink color; the start tile has no mark; new finish, teleport and key drawings; three decoration sets with a rare extra; dot on empty tiles moved toward the center.

Changes since the previous version (18 December 2026): section 10 (labyrinth generation) is replaced by the generator accepted on the test page: perfect maze, 3 doors on passages, 1 or 2 walls removed, weighted placement of teleports, then start, finish and keys placed by area. There are now 6 teleports in two cycles of 3, and only mazes that are solvable, need all 3 keys and contain no dead-end lock are accepted. Sections 2, 3, 11 and 13 are updated accordingly.

## 1. Overview and technical form

A single-screen logic game: a 5×5 labyrinth in which the player cannot see the whole map, does not know where they are on the board, and loses all map knowledge when teleported. The player keeps earlier knowledge as maps ("pieces") lying on one big board, and may try to merge them by hand.

- One self-contained HTML file with plain JavaScript and a canvas. No frameworks, no build step, no browser storage.
- Code should stay simple and commented (the author is not a web developer).
- All graphics are generated procedurally at runtime; there are no image files (see 4a).
- Controls: arrow keys and on-screen arrow buttons move the player. Mouse or finger: drag empty paper to pan, drag a map to move or merge it. Mouse wheel and on-screen buttons zoom.

## 2. Board and tiles

- Board: 5×5 tiles.
- Tile types: empty; start; finish; teleport entry; decoration; collectable key.
- **Start** is an empty tile with no mark at all; it is indistinguishable from an ordinary empty tile. **Finish** is an empty tile marked with a hand-drawn exclamation mark. A decoration only makes a tile visually distinct.
- **Decoration sets.** There are three sets of three decorations. A random set is chosen on each New game, and all 3 decorations of that game come from it:
  - Set 1: kitten face (with a cheerful mouth shaped like ω, corners pointing up), puppy face, bird.
  - Set 2: coniferous tree, deciduous tree, shrub.
  - Set 3: daisy, leaf, mushroom.
  - **Extra decoration.** Each set has one extra: fish (set 1), snag (set 2), pine cone (set 3). On New game, with probability 1/10, one of the 3 decorations (chosen at random) is replaced by the extra of the same set. At most one extra appears per game.
  - All icons are very simplified, childish, hand drawn, outline only.
- **Keys** come in 3 kinds, told apart by the number of teeth: one, two or three. A key tile holds one key.
- Boundary between two adjacent tiles is one of: free passage; door; wall. A **door** is opened by the key with the same number of teeth.
- Counts: 3 decorations, 3 keys (one, two and three teeth), 3 door kinds (one per key kind) on 3 to 5 door edges (a kind can appear on more than one edge, see section 10), 6 teleports in two cycles of 3.
- Walls: the original request was about 5–15 walls. The generator starts from a perfect maze (16 walls) and removes 1 or 2, so there are always **14 or 15 walls**, inside the requested range. The removals create 1 or 2 loops.

## 3. Player rules

- The player starts on the start tile with an empty key inventory.
- Moving in one of 4 directions:
  - Wall, or a door whose key is not in the inventory: the player does not move, and that boundary becomes known.
  - Free passage, or a door whose key is held: the player moves, and the new tile becomes known (the crossed boundary too).
  - The board's outer edge acts as a wall and is shown as an ordinary wall after bumping. **⚠ Unsure:** it is not distinguishable from an inner wall, which I assumed is intended.
- Keys are never used up; one key opens every door of its kind, any number of times. Keys are kept across teleports.
- Entering a key tile adds the key to the inventory. The key icon stays at full strength while the player stands there. After the player leaves, the key stays on the map **dimmed**. **⚠ Unsure:** the dimming was requested "for testing purposes"; the original behavior was that the key disappeared when the player left.
- Teleports: there are 6, forming two cycles of 3 (1st leads to the 2nd, 2nd to the 3rd, 3rd to the 1st; 4th to the 5th, 5th to the 6th, 6th to the 4th). Walking onto a teleport tile moves the player to the next teleport's tile. Arriving by teleport does not trigger the tile the player lands on; they must step off and back on to use it. **⚠ Unsure:** whether landing on a teleport should really never trigger it (my assumption, to avoid an endless loop).
- Reaching the finish shows a message. The game continues until the player clicks New game.

## 4. Knowledge, visibility and the main view

- At the start, only the start tile is known. The player sees only tiles they have entered, and only boundaries they have bumped into or crossed.
- **The player must not learn their position on the board.** The main view is one unlimited sheet of paper that scrolls (pan) in both directions and zooms. Zoom is 12 to 90 px per tile (default 44). Everything the player knows lies on this sheet as maps. The map the player is currently exploring is the **live map**; its first tile (game start, or the landing tile after a teleport) is where it began, and the live map grows around it.
- Every teleport leaves the live map behind as a piece of paper on the sheet and starts a new, blank live map at the landing tile. The new live map is placed on a blank spot of the sheet, usually 6 to 10 tiles from the previous one (farther if other maps are in the way). **The spot is chosen without using the true jump**, so it reveals nothing about the real board, and the camera glides there in a fixed 0.7 s for every jump. The player is not told how far they jumped.
- Camera: the view follows the player when they walk near the screen edge. Controls: drag empty paper to pan, wheel or ＋/− to zoom around the cursor, **Center on me**, **Fit all**.
- The player's tile is shown by a yellow highlighter-style box (no icon, so tile decorations stay visible).
- Unknown areas show blank notebook paper (see 4a). Known tiles show only their drawing (finish, teleport, decoration, key; a visited empty tile, including the start, is a pen dot). Known walls are wavy ink lines; known doors are dotted wavy lines crossed by one, two or three short strokes (matching the key's teeth).
- The key inventory is shown above the board as I, II, III (one, two, three teeth); keys not yet held are faded.

## 4a. Visual style (hand-drawn)

Approach assessed and chosen: procedural drawing at runtime instead of pre-generated images. Reasons: no image generator is available and a published page cannot load external images; fixed sprites would repeat identically and would need variants for every wall orientation, door type and tile size; embedded images would enlarge the file. A seeded random generator keeps each wall and icon looking the same on every redraw.

- **Color:** every graphic (walls, doors, keys, teleports, finish, decorations, dots) uses the same dark-blue ink as the walls. Exceptions: the paper background, the jump arrows (purple) and the player box (yellow). **No fills** are used in tile drawings; everything is outlined.
- **Paper:** gray-white notebook paper with a rough texture (soft, very transparent blotches, grain, fibres) tiled over the whole sheet, and a pale blue grid. One grid cell equals one tile, aligned with the tile edges, and the grid moves and scales with pan and zoom.
- **Known tiles:** no background and no frame; a tile consists only of its image. A visited empty tile (and the start) is a small pen dot **close to the center** (small random offset, ±6% of a tile, stable between redraws). There is no scrap of paper behind a map.
- **Walls:** slightly wavy ink lines (two pen passes at larger zoom). **Doors:** dotted wavy line crossed by 1, 2 or 3 short strokes.
- **Icons:**
  - Finish: a hand-drawn exclamation mark.
  - Teleport: a wobbly circle, slightly open where the pen overshoots. A teleport used to leave has no special outline.
  - Key: drawn upright, head (ring, 1.5 times the size of the original) on top, shaft vertical, 1, 2 or 3 teeth at the bottom pointing right. A collected key is dimmed.
  - Decorations: see section 2 (three sets and extras).
  - Below 30 px per tile a simpler drawing is used: teleport is a plain circle without wobble; decoration details (whiskers, wing, spots, veins, scales and similar) are omitted.
- **Player:** yellow highlighter-style box with a thin dark outline.
- **Maps being dragged** get a soft outline (see 6); resting maps have none.
- **Cheat view** uses the same style on the paper.
- **⚠ Unsure:** after a merge, a tile's wobble can differ slightly because it is seeded by its position. The player box stays yellow because the highlighter look is needed for visibility; say if it should use the ink color. At very small zoom the 1–3 strokes on doors and the key teeth are hard to count.

## 5. Saved maps (pieces on the board)

- When the player teleports, the live map stays on the sheet as a piece. There is no separate panel and no list; pieces are placed by the game (see 4) and can then be moved by the player anywhere on the sheet.
- A map is stored as data, not an image: each tile stores a frozen appearance (finish, teleport, decoration + set + icon, key + tooth count, empty; the start is stored as empty); each boundary stores its type (wall, door kind, free, for crossed passages). Each map also remembers where its original maps ended up, so jump arrows stay attached after merges.
- Maps are drawn at the board's zoom, like everything else (4a).
- A map may be at most 5×5 tiles.

## 6. Merging maps (player-driven)

- The game never merges automatically; the player decides. **Explicit decision.**
- **Gesture:** grab a map by one known tile and drag it. The map snaps to the grid and the grabbed tile follows the cursor. The merge target is the map that has a known tile under the cursor; the two tiles are overlaid and the rest is aligned accordingly.
- **Preview while dragging:** a soft outline around the dragged map is gray over blank paper, **green** if it can merge with the target, **red** if not. A short message under the board gives the reason.
- **Drop:** on green the maps merge. On red the dragged map jumps back to where it was, with the reason. On blank paper the map simply stays where it was dropped.
- **No overlap without merging:** dropping a map so that its known tiles lie on known tiles of any other map, without a valid merge, is red like a conflict and the map jumps back. This also applies to a third map the dragged map happens to touch.
- Tile rule: a tile known in only one map is taken as is. A tile known in both must be equal. Equal means the same appearance; any two teleports are equal; a key must have the same tooth count, and a collected key still counts as a key; a decoration must be the same icon of the same set (an extra never equals a regular decoration). The start looks like an empty tile, so it matches an empty tile.
- Boundary rule: a wall, door (of a given kind) or free passage known in one map merges only if the other has the same type or does not know that boundary.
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

- **New game:** generates a new labyrinth (and picks a new decoration set).
- **＋ / −:** zoom. **Center on me:** the camera glides to the player. **Fit all:** zooms and centers so every map is visible.
- **Cheat: show/hide map:** toggles a view of the true board in place of the live map: all tiles, walls (including the outer border), doors, and the player's real position, drawn in the same hand-drawn style (collected keys appear dimmed). The state is kept when New game is pressed.

## 10. Labyrinth generation

Accepted on the test page on 19 December 2026. Steps 1 to 7 build one candidate maze with plain random choices; step 8 accepts or rejects it. A rejected candidate is discarded and everything is generated again from step 1.

1. **Maze:** a perfect maze (uniformly random spanning tree, by loop-erased random walks, Wilson's algorithm). Every boundary that is not a passage is a wall.
2. **Doors:** three different random **passages** (never walls) become doors. Door kinds (1, 2, 3 strokes) are assigned randomly. In a perfect maze every passage is the only walking route between its two sides, so at this point no door can be walked around.
3. **Wall removal:** 1 or 2 walls (random, 50/50) are removed, one at a time. A wall may be removed only if **both of its end points touch another wall or the edge of the map**, so no loose wall end is left behind. Doors do not count as walls here. The condition is checked again before the second removal. Each removal creates a loop.
   - If the removal creates a way to walk around a door (ignoring keys and teleports) that could not be walked around before, then with probability 1/2 the new edge becomes a **door of the same kind** as the bypassed door (a random one if several) instead of a free passage.
   - Result: 14 or 15 walls, and 3 to 5 door edges.
4. **Teleports:** six distinct tiles, drawn by weighted random choice without replacement. The weight of a tile doubles with every passage: 1, 2, 4, 8 for tiles with 1, 2, 3, 4 passages (doors count as passages), so crossroads are favored. The first three drawn form cycle 1 (1→2→3→1), the next three form cycle 2 (4→5→6→4).
5. **Areas.** An **area** is a set of tiles reachable without keys: passages connect, doors block, and the tiles of one teleport cycle are linked to each other. A **sub-area** is a set of tiles reachable by walking on plain passages only (no keys, no teleports). Both are computed after the teleports are placed.
6. **Start, finish and keys are placed by area** (all on distinct tiles that are not teleports):
   - **A** = the largest area that contains teleports (the two cycles can lie in different areas, which is rare). The **start** is in A.
   - **B** = the smallest other area (ties random). The **finish** is in B. If there is no other area, the finish is in A.
   - **C** and **D** = the remaining areas, C the larger. The key that opens B lies in C, and the key that opens C lies in D. If C or D does not exist, that key lies in A. The key that opens D, and every key not tied to an area, lies in A.
   - "The key that opens an area" is the kind of a door on the border of that area, using a kind that was not used for another area. If no such kind exists, the candidate is rejected.
   - **Position inside an area.** In an area other than A that has exactly one door on its border, the tile is the one farthest (by walking) from that door, ties random; this applies when all its free tiles can be reached on foot from the door. Otherwise the tile is random, preferring a sub-area that holds no start, finish or key yet: first a random such sub-area, then a random free tile in it, and any free tile if every sub-area is taken. Teleports do not count as occupying a sub-area, because every sub-area of A contains a teleport anyway. Keys are placed in random order of kind. If an area has no free tile, the candidate is rejected.
   - No other conditions: the finish need not be a dead end, and there is no minimum distance between start and finish.
7. **Decorations:** a random set is chosen; three random free tiles get its three decorations. With probability 1/10 one of them (random) is replaced by the set's extra.
8. **Acceptance.** The candidate is accepted only if all of the following hold:
   - The placement of step 6 worked.
   - **No dead-end lock:** no teleport tile has walls on 3 sides (the map edge counts as a wall; a door does not) while its 4th side is a teleport that leads back into this same tile. A player landing there could only step to that teleport and be sent back, so they would be trapped even in a solvable maze.
   - **Solvable:** a search over (position, keys held), including teleports, finds the finish.
   - **All 3 keys are needed:** for each key, the finish cannot be reached when that key is ignored.

Measured on the test page (40000 candidates, 6 teleports in two cycles of 3): 7.3% are accepted, so on average about 14 candidates are generated per game, which is instant. The rest are rejected for: not all keys needed 82.5%, unsolvable 4.5%, dead-end lock 3.7%, placement failed 2.0%. The two teleport cycles lie in different areas in about 2% of accepted mazes.

Not required (explicit decisions):

- Every teleport need not be essential.
- No teleport landing needs a nearby landmark; guessing without landmarks is part of the gameplay.

The early requirement that all keys are actually needed is restored and enforced by step 8.

**⚠ Unsure:** the rules about areas were given with the numbering of areas unclear. I read them as: A (start), B (finish), then C and D, and not as areas sorted purely by size, because then the area with the finish would have to hold its own key. Please confirm.

## 11. Rejected or dropped ideas

- Prim's algorithm was tried next to the chosen one and removed.
- Earlier wall-removal variants (walls next to teleports; 1–11, later 1–3, random walls) were tried and removed. The current rule, 1 or 2 walls with the end-point condition, is in section 10.
- Numbered jump badges, hover highlighting and player-drawn arrows were discussed; automatic arrows were chosen.
- Automatic merging, undo of moves, and global merge-undo stack: rejected.
- Pre-generated images for the graphics: rejected in favor of procedural drawing (see 4a).
- Fixed 9×9 main view and a separate miniature panel with its own arrows: replaced by one unlimited, zoomable sheet.
- White tile backgrounds and a faint scrap of paper behind each map: removed.
- A two-click "pin" gesture for merging: considered; drag with preview was chosen.
- Colored keys and doors (red, green, blue): replaced by tooth count (keys) and stroke count (doors).
- Start marker (handwritten S), gold star finish, teal spiral teleport, orange outline on a used teleport, filled decorations and colored accents: removed.
- Earlier generator (doors on bridges between start and finish, keys on the start side of their doors, finish a dead end at least 6 steps from start, uniformly random teleports, verification with retries): replaced by the simpler generator of section 10.
- Solution-first generator (a random winning walk is carved first, the rest of the maze is filled in around it): built and tested, rejected because its mazes looked unlike those drawn by a human.
- Doors on any edge, including walls: rejected, because the doors could often be walked around.
- Teleport weights 1, 2, 3, 4 (too flat) and 1, 2, 6, 16 (too steep): replaced by 1, 2, 4, 8.
- Accepting unsolvable mazes and mazes in which not every key is needed: replaced by rejection and regeneration (step 8 of section 10).
- Counting teleports as "special tiles" when preferring empty sub-areas: dropped, because every sub-area of the home area contains a teleport, so the preference would never act.
- 6 teleports in one cycle of 6: replaced by two cycles of 3 (areas end up almost the same either way).

## 12. Working preferences of the author

- Keep answers short (below one screen) unless elaboration is requested.
- The author is new to AI and web development and wants guidance, including how to talk to Claude.
- State assumptions after each version; make one change at a time.

## 13. Summary of unsure items

1. Dimmed keys after collection (testing aid) versus keys disappearing.
2. Landing on a teleport never triggers it.
3. Pinch zoom unsupported on touch screens.
4. Outer walls not distinguished from inner walls.
5. Meaning of the area numbering (A, B, C, D) and of "the key that opens an area" in section 10.
6. The finish is not guaranteed to be a dead end or far from the start.
7. Tile wobble can change slightly after a merge.
8. Arrows crossing other maps can cover parts of them.
9. Where the next map lands can be more than 10 tiles away when the sheet is crowded.
10. The player box is yellow, not ink-colored.
11. Door strokes and key teeth are hard to count at very small zoom.