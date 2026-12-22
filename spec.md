# Labyrinth game: specification

## 1. Overview and technical form

A single-screen logic game: a 5 x 5 labyrinth in which the player cannot see the whole map, does not know where they are on the board, and loses all map knowledge when teleported. The player keeps earlier knowledge as maps ("fragments") lying on one big board, and may try to merge them by hand.

- One self-contained HTML file with plain JavaScript and a canvas. No frameworks, no build step, no browser storage.
- All graphics are generated procedurally at runtime; there are no image files (see 4a).
- Controls: arrow keys and on-screen arrow buttons move the player. Mouse or finger: drag empty paper to pan, drag a map to move or merge it. Mouse wheel and on-screen buttons zoom; on touch screens a two-finger pinch zooms and pans (below).

## 1a. Difficulty levels

The level is chosen with the buttons Easy, Medium, Hard (section 9) and holds until the next game. Below, "board size" is 5, or 4 on easy when the 1/2 draw says so.

- **Easy.** Exactly 3 teleports in one loop (1→2→3→1). The board is 4 x 4 with probability 1/2, otherwise 5 x 5. A collected key stays on the map, dimmed, on every map (section 3). **The board size is shown to the player in the header** next to the level name (for example "Easy, 4 × 4"); on medium and hard the header shows only the level name, because the board is always 5 × 5.
- **Medium.** 6 teleports; with equal probability two loops of 3, or three loops of 2 (in a loop of 2 the two teleports lead to each other). **Keys:** a key is shown when first collected and stays dimmed on that live map and later on that fragment. On any other map (a later live map or another fragment) a key that is already collected is not shown: entering its tile gives an ordinary pen dot there. A key tile and an empty tile count as **equal** when maps are compared for merging; a merged tile that is a key on one map and a dot on the other shows the key, dimmed.
- **Hard.** Like medium, but one random teleport is **sneaky**: it belongs to two different loops, so there are 6 teleports in total, either two loops of 3 and 4 sharing the sneaky one, or three loops (2, 2 and 3) where the sneaky one is shared either by the two loops of 2 or by one loop of 2 and the loop of 3 (equal probability). It leads to one of two target tiles (the next teleport in each of its loops). The first target is chosen at random at game start, then the two targets **strictly alternate** on every use. Which target was used is not shown (the jump arrow shows only the jump made).

## 2. Board and tiles

- Board: 5 x 5 tiles (4 x 4 on easy with probability 1/2, see 1a). Everywhere below, "5" and "5 x 5" mean the board size.
- Tile types: empty; start; finish; teleport entry; decoration; collectable key.
- **Start** is an empty tile with no mark at all; it is indistinguishable from an ordinary empty tile. **Finish** is an empty tile marked with a hand-drawn exclamation mark. A decoration only makes a tile visually distinct.
- **Decoration sets.** There are three sets of three decorations. A random set is chosen on each New game, and all 3 decorations of that game come from it:
  - Set 1: kitten face (with a cheerful mouth shaped like ω, corners pointing up), puppy face, bird.
  - Set 2: coniferous tree, deciduous tree, shrub.
  - Set 3: daisy, leaf, mushroom.
  - **Extra decoration.** Each set has one extra: fish (set 1), snag (set 2), forest nut (set 3). On New game, with probability 1/10, one of the 3 decorations (chosen at random) is replaced by the extra of the same set. At most one extra appears per game.
  - All icons are very simplified, childish, hand drawn, outline only.
- **Keys** come in 3 kinds, told apart by the number of teeth: one, two or three. A key tile holds one key.
- Boundary between two adjacent tiles is one of: free passage; door; wall. A **door** is opened by the key with the same number of teeth.
- Counts: 3 decorations, 3 keys (one, two and three teeth), 3 door kinds (one per key kind) on 3 to 5 door edges (a kind can appear on more than one edge, see section 10), teleports as set by the difficulty level (1a).
- Walls: the generator starts from a perfect maze (16 walls on 5 x 5, 9 on 4 x 4) and removes 1 or 2. The removals create 1 or 2 loops.

## 3. Player rules

- The player starts on the start tile with an empty key inventory.
- Moving in one of 4 directions:
  - Wall, or a door whose key is not in the inventory: the player does not move, and that boundary becomes known.
  - Free passage, or a door whose key is held: the player moves, and the new tile becomes known (the crossed boundary too).
  - The board's outer edge acts as a wall and is shown as an ordinary wall after bumping. It is not distinguishable from an inner wall.
- Keys are never used up; one key opens every door of its kind, any number of times. Keys are kept across teleports.
- Entering a key tile adds the key to the inventory. The key icon stays at full strength while the player stands there. After the player leaves, the key stays on the map **dimmed**. On medium and hard, which maps keep showing it is set by the key rule in 1a.
- Teleports: their number and loops depend on the level (1a). In a loop each teleport leads to the next and the last to the first. Walking onto a teleport tile moves the player to the next teleport's tile in its loop (for a sneaky teleport, to the target chosen by the alternation in 1a). Arriving by teleport does not trigger the tile the player lands on; they must step off and back on to use it.
- Reaching the finish shows a message. The game continues until the player starts a new game (Easy, Medium or Hard).
- **Status line.** A text line under the board describes what just happened, in plain sentences. Each new event replaces the previous text.
  - **Picking up a key:** names the key by its Roman numeral and tooth count, e.g. "You picked up key II (2 teeth)." Entering the tile of a key already held says so (e.g. "You already have key II.").
  - **Bumping a locked door:** says which key is needed, e.g. "A locked door. It needs key III (3 teeth)." Bumping a wall says "A wall."
  - **Stepping on a decoration:** a short free-form sentence about that decoration, picked at random from a few variants per icon, e.g. kitten "You pet a kitten!", conifer "You bump into a spruce tree.", mushroom "Oops, a shroom!". Every decoration icon has its own variants.
  - Other events (teleport, finish, merge, undo, rejected drop) keep their own messages.
  - **Merge accepted:** the message says that the absence of conflicts does not prove the merge is true, and points to the ↶ button: "Maps merged. Nothing conflicts, but that doesn’t prove this is how they really fit. Press ↶ on the map to undo."

## 4. Knowledge, visibility and the main view

- At the start, only the start tile is known. The player sees only tiles they have entered, and only boundaries they have bumped into or crossed.
- **The player must not learn their position on the board.** The main view is one unlimited sheet of paper that scrolls (pan) in both directions and zooms. Zoom is 12 to 90 px per tile (default 44). Everything the player knows lies on this sheet as maps. The map the player is currently exploring is the **live map**; its first tile (game start, or the landing tile after a teleport) is where it began, and the live map grows around it.
- Every teleport leaves the live map behind as a fragment on the sheet and starts a new, blank live map at the landing tile. The new live map is placed on a blank spot of the sheet, usually 6 to 10 tiles from the previous one (farther if other maps are in the way). **The spot is chosen without using the true jump**, so it reveals nothing about the real board, and the camera glides there in a fixed 0.7 s for every jump. The player is not told how far they jumped.
- Camera: the view follows the player when they walk near the screen edge. Controls: drag empty paper to pan, wheel or ＋/− to zoom around the cursor, **two-finger pinch** on touch screens (zoom follows the distance between the fingers, around the midpoint between them; moving both fingers together pans; the same 12–90 px limits apply; a second finger landing cancels any map drag in progress and the map jumps back; after a pinch, a remaining finger does nothing until all fingers are lifted), **Center on me** (◎), **Fit all** (⤢).
- The player's tile is shown by a yellow highlighter-style box (no icon, so tile decorations stay visible). **The box exists only on the live map.** When a teleport turns the live map into a fragment, the box is removed from it: a fragment never shows a highlighted tile, including the teleport tile the player stepped on. If a fragment is merged into the live map, the box is shown only on the player's current tile.
- Unknown areas show blank notebook paper (see 4a). Known tiles show only their drawing (finish, teleport, decoration, key; a visited empty tile, including the start, is a pen dot). Known walls are wavy ink lines; known doors are dotted wavy lines crossed by one, two or three short strokes (matching the key's teeth).
- **Header.** Info on the left: "Labyrinth", the level (with the board size on easy), and the key inventory, shown as "Keys:" followed by the held keys only (I, II, III for one, two, three teeth) or "Keys: none". Buttons on the right. If both do not fit on one row, the header has two rows: info, then buttons (still right-aligned).

- **Statistics.** The bottom right corner shows "Moves: N" and "Teleports: N" for the current game (stacked on narrow screens). Moves counts every attempt to move (arrow key or on-screen button), including bumps into walls and locked doors. Teleports counts teleport jumps. Both reset on a new game; merging and undo do not change them.

## 4a. Visual style (hand-drawn)

Approach assessed and chosen: procedural drawing at runtime instead of pre-generated images. Reasons: no image generator is available and a published page cannot load external images; fixed sprites would repeat identically and would need variants for every wall orientation, door type and tile size; embedded images would enlarge the file. A seeded random generator keeps each wall and icon looking the same on every redraw.

- **Color:** every graphic (walls, doors, keys, teleports, finish, decorations, dots) uses the same dark-blue ink as the walls. Exceptions: the paper background, the jump arrows (purple) and the player box (yellow). **No fills** are used in tile drawings; everything is outlined.
- **Paper:** gray-white notebook paper with a rough texture (soft, very transparent blotches, grain, fibres) tiled over the whole sheet, and a pale blue grid. One grid cell equals one tile, aligned with the tile edges. **The texture and the grid are both attached to the sheet:** they move and scale with pan and zoom, together with the maps. The texture is a repeating tile that spans a fixed block of 20 × 20 grid cells in sheet coordinates, so at any zoom the grain, blotches and fibres keep their size relative to the tiles and slide under the cursor when the paper is dragged.
- **Known tiles:** no background and no frame; a tile consists only of its image. A visited empty tile (and the start) is a small pen dot **close to the center** (small random offset, ±6% of a tile, stable between redraws). There is no scrap of paper behind a map.
- **Very small zoom:** door strokes and key teeth are hard to count. Accepted: the current drawing works well enough.
- **Walls:** slightly wavy ink lines (two pen passes at larger zoom). **Doors:** dotted wavy line crossed by 1, 2 or 3 short strokes.
- **Icons:**
  - Finish: a hand-drawn exclamation mark.
  - Teleport: a wobbly circle, slightly open where the pen overshoots. A teleport used to leave has no special outline.
  - Key: drawn upright, head (ring, 1.5 times the size of the original) on top, shaft vertical, 1, 2 or 3 teeth at the bottom pointing right. A collected key is dimmed.
  - Decorations: see section 2 (three sets and extras).
    - **Conifer:** 7 straight strokes: one long vertical trunk, and 3 branches on each side, each pair symmetrical about the trunk, all branches of equal length, slanting **downward** and outward.
    - **Deciduous tree:** symmetrical about the vertical axis, like the digit 8: a smaller loop on top of a larger loop, touching at one point, with a single straight trunk stroke below the loops, **at the center**.
    - **Forest nut:** a hazelnut: a rounded shell with a pointed tip, sitting in a cup-shaped husk with a zigzag rim (a straight rim below 30 px).
    - **Shrub:** a cloud outline (three bumps on top, a flat base) with three short strokes below it arranged like \ | /, converging downward. The strokes **start on the base line** of the cloud, so they touch it.
  - Below 30 px per tile a simpler drawing is used: teleport is a plain circle without wobble; decoration details (whiskers, wing, spots, veins, scales and similar) are omitted.
- **Player:** yellow highlighter-style box with a thin dark outline.
- **Maps being dragged** get a soft outline (see 6); resting maps have none.
- **Cheat view** uses the same style on the paper.

## 5. Saved maps (fragments on the board)

- When the player teleports, the live map stays on the sheet as a fragment. Fragments are placed by the game (see 4) and can then be moved by the player anywhere on the sheet.
- A map is stored as data, not an image: each tile stores a frozen appearance (finish, teleport, decoration + set + icon, key + tooth count, empty; the start is stored as empty); each boundary stores its type (wall, door kind, free, for crossed passages). Each map also remembers where its original maps ended up, so jump arrows stay attached after merges.
- Maps are drawn at the board's zoom, like everything else (4a).
- A map may be at most 5 x 5 tiles.

## 6. Merging maps (player-driven)

- The game never merges automatically; the player decides.
- **Gesture:** grab a map by any known tile and drag it. The map snaps to the grid and the grabbed tile follows the cursor. The merge target is the map whose known tiles the dragged map's known tiles lie on; the grabbed tile does not have to be one of the shared tiles.
- **Preview while dragging:** a soft outline around the dragged map is gray over blank paper, **green** if it can merge with the target, **red** if not. A short message under the board gives the reason.
- **Drop:** on green the maps merge. On red the dragged map jumps back to where it was, with the reason. On blank paper the map simply stays where it was dropped.
- **No overlap without merging:** known tiles may lie on known tiles of another map only as part of a valid merge. Overlapping two or more other maps at once is rejected: the outline is red and the map jumps back.
- Tile rule: a tile known in only one map is taken as is. A tile known in both must be equal. Equal means the same appearance; any two teleports are equal; a key must have the same tooth count, and a collected key still counts as a key (on medium and hard a key also equals an empty tile, see 1a); a decoration must be the same icon of the same set (an extra never equals a regular decoration). The start looks like an empty tile, so it matches an empty tile.
- Boundary rule: a wall, door (of a given kind) or free passage known in one map merges only if the other has the same type or does not know that boundary.
- If the result would be wider or taller than 5 tiles, the merge is rejected.
- Accepted: both maps are replaced by the merged map at the target's position. It can be dragged and merged again.
- **Redraw after merge:** the wobble of walls and icons from the dragged map can change slightly after a merge (and back after undo). Accepted.
- **The live map can be merged**, in either direction (drag an old map onto it or the live map onto an old map). The result stays the live map, keeps its frame, and the player keeps exploring inside it. **Explicit decision.** It makes teleports less punishing, which is accepted.
- An accepted merge need not match the true labyrinth (it is only checked for consistency). This is an intentional part of the gameplay.
- Mouse and finger drag both work (pointer events).

## 7. Jump arrows

- For each teleport jump there is one thin curved arrow (purple) from the teleport tile that was used, to the tile where the player landed, drawn on the board between the maps.
- This includes the latest jump: its landing is on the live map, so it has an arrow too.
- Arrows scale with zoom and follow their maps when these are dragged or merged. Merged maps can have several incoming or outgoing arrows, arrows to different maps, or an internal arrow (curved) inside one map. If both ends are the same tile, a small loop is drawn. Arrows stop just short of the tile centers so they do not cover the icons.
- An arrow crossing other maps can cover parts of them (accepted).

## 8. Undo of merges

- Every merged map has a small ↶ button at its top-right corner (also the live map). It undoes that specific merge and restores the two maps it was made from, at their positions before the merge, in their original relative order.
- Undoing a merge of the live map keeps everything the player discovered since the merge; only the absorbed old map is split off again.
  - **Experienced tiles and edges count as discovered even when the absorbed map already knew them.** After the merge, if the player walks over a tile that the absorbed fragment already showed, or bumps into or crosses a wall, door or passage the fragment already showed, the live map must still record that tile as visited and that edge as known when the merge is undone (the fragment keeps its own copy too). In other words, the live map gets back everything the player experienced since the merge, not only what was new to the merged map.
- Undo is per map (not a stack) and unlimited; earlier merges can be undone independently of later ones.
- Undo never changes which map is live: if the merged map is a fragment (for example the player has teleported away since the merge), both restored maps are fragments and neither shows the yellow box.
- **Explicit decision:** there is no undo of moves (not even limited).

## 9. Buttons

- **Easy / Medium / Hard** (replacing New game): each starts a new game at that level with a new labyrinth and a new decoration set. Hover text: "Start a new easy / medium / hard game".
- **＋ / −:** zoom. **Center on me (◎):** the camera glides to the player. **Fit all (⤢):** zooms and centers so every map is visible.
- **Cheat 👁:** toggles a view of the true board in place of the live map: all tiles, walls (including the outer border), doors, and the player's real position, drawn in the same hand-drawn style (collected keys appear dimmed). The state is kept when a new game is started.
  - **Automatic off:** the cheat view is switched off as soon as the player successfully moves to another tile. Bumping a wall or a locked door does not switch it off. The player can switch it on again with the button.
  - **Teleport ids (cheat view only).** Each teleport circle contains its id, written in the same ink and hand-drawn style, small enough to fit inside the circle. The ids follow the loops: the first loop is numbered **1, 2, 3** (1→2→3→1), the second **1', 2', 3'**, the third **1'', 2'', 3''** (a loop of 2 uses only 1 and 2). The number tells where stepping on it leads: to the next id in the same loop. A sneaky teleport is the first tile of both its loops and shows both ids, e.g. **1/1'**. Ids are not shown outside the cheat view, and below 30 px per tile they are omitted like other small details.
- **? (next to Cheat):** opens a small popup with the game rules; closed by its Close button, Esc, or a click outside it. Arrow keys do not move the player while it is open.

**Rules popup text (use verbatim in the game):**

> **How to play**
>
> **Goal:** find the exit marked **!**. You don’t know where you are, so map the labyrinth as you go. Keys open doors: match the teeth to the strokes.
>
> **Size:** 5 × 5 tiles. Easy games are sometimes 4 × 4, as shown at the top.
>
> **Teleports:** stepping onto one sends you to another, and you start a new map. A teleport always leads to the same place, except for one on Hard, which alternates between two.
>
> **Landmarks:** animals, plants and mushrooms never move, and each appears only once. If two maps show the same one, it’s the same spot.
>
> **Maps:** drag a map and drop it onto another to merge them. A merge with no conflicts may still be wrong; ↶ undoes it.

**Author and license line (use verbatim):** `(c) 2026 Alexander Serkov * GPL v2 * chmykh.ee * github.com/chmykh/labyrinth`

It appears in two places in the HTML file: as a comment right after the doctype, and at the very bottom of the rules popup (small text, below the Close button). In the popup, `chmykh.ee` and `github.com/chmykh/labyrinth` are https links that open in a new tab; the visible text stays exactly as above.

## 10. Labyrinth generation

Steps 1 to 7 build one candidate maze with plain random choices; step 8 accepts or rejects it. A rejected candidate is discarded and everything is generated again from step 1.

1. **Maze:** a perfect maze (uniformly random spanning tree, by loop-erased random walks, Wilson's algorithm). Every boundary that is not a passage is a wall.
2. **Doors:** three different random **passages** (never walls) become doors. Door kinds (1, 2, 3 strokes) are assigned randomly. In a perfect maze every passage is the only walking route between its two sides, so at this point no door can be walked around.
3. **Wall removal:** 1 or 2 walls (random, 50/50) are removed, one at a time. A wall may be removed only if **both of its end points touch another wall or the edge of the map**, so no loose wall end is left behind. Doors do not count as walls here. The condition is checked again before the second removal. Each removal creates a loop.
   - If the removal creates a way to walk around a door (ignoring keys and teleports) that could not be walked around before, then with probability 1/2 the new edge becomes a **door of the same kind** as the bypassed door (a random one if several) instead of a free passage.
   - Result: 14 or 15 walls, and 3 to 5 door edges.
4. **Teleports:** the level's number of distinct tiles (3 on easy, otherwise 6), drawn by weighted random choice without replacement. The weight of a tile doubles with every passage: 1, 2, 4, 8 for tiles with 1, 2, 3, 4 passages (doors count as passages), so crossroads are favored. They are grouped into loops as in 1a, in the order drawn (on hard the first tile drawn is the sneaky one and is placed first in both its loops).
5. **Areas.** An **area** is a set of tiles reachable without keys: passages connect, doors block, and the tiles of one teleport loop are linked to each other (a sneaky teleport links both of its loops, so they form one area). A **sub-area** is a group of non-teleport tiles joined by plain passages: sub-areas are separated from each other by walls, doors and teleport tiles. **A teleport tile belongs to no sub-area** and never joins two sub-areas together, even if it is a crossroads. Both are computed after the teleports are placed.
6. **Start, finish and keys are placed by area** (all on distinct tiles that are not teleports):
   - **A** = the largest area that contains teleports (loops can lie in different areas, which is rare). The **start** is in A.
   - **B** = the smallest other area (ties random). The **finish** is in B. If there is no other area, the finish is in A.
   - **C** and **D** = the remaining areas, C the larger. The key that opens B lies in C, and the key that opens C lies in D. If C or D does not exist, that key lies in A. The key that opens D, and every key not tied to an area, lies in A.
   - "The key that opens an area" is the kind of a door on the border of that area, using a kind that was not used for another area. If no such kind exists, the candidate is rejected.
   - **Position inside an area.** In an area other than A that has exactly one door on its border, the tile is the one farthest (by walking) from that door, ties random; this applies when all its free tiles can be reached on foot from the door. Otherwise the tile is random, preferring a sub-area that holds no start, finish or key yet: first a random such sub-area, then a random free tile in it, and any free tile if every sub-area is taken. Teleports do not count as occupying a sub-area, since they belong to none. Keys are placed in random order of kind. If an area has no free tile, the candidate is rejected.
   - No other conditions: the finish need not be a dead end, and there is no minimum distance between start and finish.
7. **Decorations:** a random set is chosen; three random free tiles get its three decorations, preferring a sub-area that holds no start, finish, key, or decoration yet. **Effect:** in the final maze no sub-area holds both a key and a decoration as long as some sub-area holds none of start, finish, key and decoration. With probability 1/10 one of them (random) is replaced by the set's extra.
8. **Acceptance.** The candidate is accepted only if all of the following hold:
   - The placement of step 6 worked.
   - **No dead-end lock:** a player landing on a teleport must not be able only to step onto teleports that send them back. Reject if (a) every free side of a teleport leads to a non-sneaky teleport whose next tile is this one (any number of free sides; e.g. two such neighbours of the sneaky teleport), or (b) the tile has exactly one free side and it leads to the sneaky teleport with this tile as one of its two targets. A sneaky neighbour does not count in (a) when there are other free sides, because its alternating target lets the player out.
   - **No door trap:** every teleport tile has at least one side that is a free passage (walls, the map edge and doors do not count). Otherwise a player landing there without the right key cannot leave, so such a candidate is rejected regardless of where the keys are.
   - **Solvable:** a search over (position, keys held, next sneaky target), including teleports, finds the finish; the search starts from the randomly chosen first sneaky target.
   - **3 or 2 keys are needed:** for at least 2 keys, the finish cannot be reached when that key is ignored.

## 11. Rejected or dropped ideas

- Prim's algorithm was tried next to the chosen one and removed.
- Pre-generated images for the graphics: rejected in favor of procedural drawing (see 4a).
- Colored keys and doors (red, green, blue): replaced by tooth count (keys) and stroke count (doors).
- Solution-first generator (a random winning walk is carved first, the rest of the maze is filled in around it): built and tested, rejected because its mazes looked unlike those drawn by a human.
- Teleport weights 1, 2, 3, 4 (too flat) and 1, 2, 6, 16 (too steep): replaced by 1, 2, 4, 8.
- Accepting unsolvable mazes and mazes in which no key is needed: replaced by rejection and regeneration (step 8 of section 10).
- Counting teleports as "special tiles" when preferring empty sub-areas: dropped. Teleport tiles are not part of any sub-area at all (they act as separators), so they cannot occupy one.
- 6 teleports in one cycle of 6: replaced by two cycles of 3 (areas end up almost the same either way).

- Hard difficulty as "the key disappears when the player leaves": replaced by the medium/hard key rule in 1a.

## 12. Working preferences of the author

- Keep answers short (below one screen) unless elaboration is requested.
- State assumptions after each version; make one change at a time.
