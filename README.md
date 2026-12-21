# World of Crafters

A 3D browser game of exploration, crafting and turn-based card battles. Inspired by Wizard101, with its own world, characters, art, names and cards.

Game names and numbers below are starting proposals. Change them freely.

---

## 1. Prototype goal

A single player, in 10 to 15 minutes, can:

1. Start at a title screen and pick a discipline
2. Walk around a small hub with a third-person camera
3. Talk to a quest giver and accept a quest
4. Gather 3 materials
5. Craft 1 new card
6. Fight and beat 1 enemy in a turn-based card battle
7. Turn in the quest, then reload the page and keep their progress

**Not in the prototype:** multiplayer, accounts, chat, shops, gear, pets, more than one area.

## 2. Tech and setup

- TypeScript (strict mode) and Vite
- Better-Three-js pinned to `v0.1.2` (particles first arrived in 0.1.2)
- HTML and CSS over the canvas for all UI
- JSON files for cards, enemies, recipes and dialogue
- A browser with WebGPU. Show a clear message when it is missing.

```bash
npm create vite@latest . -- --template vanilla-ts
npm install github:FlamingPhoenixOfficial/Better-Three-js#v0.1.2
npm run dev
```

The create command may ask what to do with existing files. Keep them.

### Folder layout

```
index.html
public/
  models/   textures/   audio/
src/
  main.ts            start the game, load assets, switch states
  state.ts           game states: title, explore, dialogue, battle, menu
  player/            movement, animation state, discipline
  world/             hub layout, colliders, spawn points, interactables
  battle/            rules, turn order, enemy AI, effects
  crafting/          recipes, inventory
  quests/            quest state, dialogue runner
  ui/                HUD, dialogue box, hand, menus
  save/              save data and version number
  data/              cards.json, enemies.json, recipes.json, dialogue.json
tests/               battle, crafting and save tests
```

Keep battle and crafting rules free of rendering code, so they can be tested alone and moved to a server later.

## 3. Controls

| Action | Keyboard and mouse | Touch | Gamepad |
|---|---|---|---|
| Move | WASD or arrows | Left side stick | Left stick |
| Turn camera | Drag | Drag right side | Right stick |
| Zoom | Wheel | Buttons (pinch later) | Buttons (later) |
| Interact | E or click | Tap | A |
| Menu | Esc | Button | Start (later) |

Movement is relative to the camera. The character turns to face the way it moves.

## 4. World

One hub, about 60 x 60 units: **Cinderwick Village**.

- Ground, boundary walls, 4 to 6 buildings, trees, lamps
- Quest giver at the workshop
- Crafting table
- 3 material spots (ember shard, moss fiber, river glass)
- Battle circle with 1 enemy
- Box colliders on anything solid
- An "E to interact" prompt within 2 units

## 5. Disciplines

| Discipline | Style | Health | Signature card |
|---|---|---|---|
| Forge | Big damage | 90 | Hammerfall |
| Bloom | Healing | 110 | Mending Vine |
| Gear | Shields | 100 | Brass Ward |

## 6. Battle rules

- Player goes first, then the enemy
- Energy: start with 1, gain 1 at the start of each later turn, maximum 7
- Deck of 15 cards, hand of 5, draw back to 5 each turn
- On your turn: play one card, discard any number, or pass
- Unused energy carries over
- A shield absorbs damage before health and does not stack; the newer one replaces it
- An empty deck reshuffles the discard pile
- Win: enemy health reaches 0. Lose: return to the hub at full health, with no items lost.

### Starter cards

| Card | Cost | Effect | Who |
|---|---|---|---|
| Spark | 1 | 10 damage | All |
| Bolt | 2 | 22 damage | All |
| Patch | 2 | Heal 18 | All |
| Guard | 1 | Shield 12 | All |
| Hammerfall | 4 | 50 damage | Forge |
| Mending Vine | 3 | Heal 35 | Bloom |
| Brass Ward | 2 | Shield 28 | Gear |

Starter deck: 6 Spark, 4 Bolt, 2 Patch, 2 Guard, 1 signature card.

### Enemy: Soot Imp

- 80 health
- Each turn: 60% Scratch (8 damage), 30% Cinder (14 damage), 10% Hiss (nothing)

## 7. Crafting, quest and save

- Recipe: 1 ember shard + 1 moss fiber + 1 river glass = **Glasswing** (cost 3, 34 damage). It replaces one Spark.
- Quest "Trouble at the Workshop": talk, gather, craft, defeat the Soot Imp, return.
- Quest states: not started, gathering, crafting, fighting, returning, done.
- Save: version, discipline, position, inventory, deck, quest state. Save on each quest step and after battles.

## 8. UI screens

- [ ] Loading bar and "WebGPU not supported" message
- [ ] Title: New game, Continue
- [ ] Discipline picker
- [ ] HUD: health, objective, interact prompt
- [ ] Dialogue box
- [ ] Inventory and crafting
- [ ] Battle: hand, costs, energy, both health bars and shields, turn label, pass, discard
- [ ] Victory and defeat
- [ ] Pause: resume, volume, reset save

## 9. Assets

Use your own work or assets whose license allows it. Record each source and license in `CREDITS.md`. Do not use anything from Wizard101.

- **Models (.glb):** wizard, quest giver, Soot Imp, 2 buildings, tree, lamp, crafting table, 3 materials
- **Animations:** wizard idle, walk, cast, hit; imp idle, attack, hit, defeat
- **Textures:** ground, building, wood, stone, spell particles
- **Card art:** 8 images (7 starter cards and Glasswing)
- **Sounds:** footsteps, click, pickup, craft, cast, hit, heal, shield, win, lose, village music

Until real models exist, use cubes, spheres and planes.

## 10. Build order

| Step | Work | Done when |
|---|---|---|
| 1 | Project setup, ground, cube wizard | Runs with `npm run dev` |
| 2 | Movement, camera, collisions | You can walk around without passing through walls |
| 3 | Interact prompt and dialogue | You can accept the quest |
| 4 | Battle rules with tests | A battle can be won and lost in tests |
| 5 | Battle screen and effects | A battle is playable |
| 6 | Gathering, inventory, crafting | Glasswing enters your deck |
| 7 | Quest flow and save | Progress survives a reload |
| 8 | Models, animation, audio, polish | The goal in section 1 works start to finish |

Steps 1 to 7 work with placeholder shapes.

## 11. Testing checklist

- [ ] Battle: energy cap, shields, healing cap, reshuffle, win and loss
- [ ] Crafting: missing material, materials used once
- [ ] Save: reload at each quest step, broken save data
- [ ] Chrome, Edge and a phone with WebGPU
- [ ] A browser without WebGPU shows the message
- [ ] Window resize and portrait screens
- [ ] A new player finishes without help

---

## 12. Better-Three-js: what's missing

From reading the README, changelog and main source files on 2026-12-21, without running the code.

### A. Bugs and traps to fix first

- [ ] **Touch taps are not reported** (`core/input.ts`). The touch branch of `pointerdown` never sets `pointer.down` or `pointer.pressed`. Report a tap when a touch ends quickly with little movement.
- [ ] **Volume is applied twice** (`modules/audio.ts`). `volume` sets the master gain and also multiplies each sound, so 0.8 plays at 0.64. Changing `volume` later does not update the master gain.
- [ ] **glTF node transforms are ignored** (`gltf.ts`). Parts lose position, rotation and scale.

### B. Needed for the prototype's final look

- [ ] **Skeletal animation:** joints, weights, clips, GPU skinning for main and shadow passes, play, loop, crossfade, "finished" event, safe culling bounds
- [ ] **Multiple materials** per model
- [ ] **Picking:** screen point to ray to entity
- [ ] **World to screen position**, for name tags and damage numbers over characters
- [ ] **Camera collision** so walls do not block the view
- [ ] **Camera smoothing** for follow and battle transitions

Until picking and projection exist, use distance checks for interaction and HTML panels for health and damage.

### C. Visual quality

- [ ] Transparent meshes and alpha cutout
- [ ] Mipmaps
- [ ] sRGB and linear color handling
- [ ] Anti-aliasing (MSAA)
- [ ] Sky and fog
- [ ] Point lights
- [ ] Emissive materials for glowing crystals and runes
- [ ] Cylinder, capsule and cone shapes
- [ ] Texture tiling control, for large ground planes

### D. Gameplay helpers

- [ ] Height-aware physics: gravity, slopes, stairs, terrain height (collision is flat X/Z only)
- [ ] Rotated box and mesh colliders (boxes are axis-aligned)
- [ ] More gamepad buttons (only A and B are read)
- [ ] Pinch to zoom
- [ ] Music controls: fades and separate music and effects volume
- [ ] Loading progress for many assets

### E. Needed as the game grows

- [ ] Change an entity's mesh or texture after spawning
- [ ] Free unused models, textures and draw batches
- [ ] glTF sparse accessors and normalized integer attributes

### Handled in the game
Battle rules, quests, dialogue, inventory, menus and later the multiplayer server.
