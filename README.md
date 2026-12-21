# World of Crafters

A 3D browser game of exploration, crafting and turn-based card battles, inspired by Wizard101, with its own world, characters and art.

## Core ideas
- Pick a crafting discipline that shapes your deck
- Explore themed worlds from a central hub town
- Gather materials and craft new cards and gear
- Fight turn-based battles, solo or with friends

## Planned tech
- TypeScript and [Better-Three-js](https://github.com/FlamingPhoenixOfficial/Better-Three-js) (our WebGPU 3D library), pinned to a version tag
- Vite for development and builds
- Node.js server for multiplayer (later)

## First milestone
One small area where you can walk around, talk to a character and win a single card battle. Single player only.

## Better-Three-js: what's missing

Based on a read of the library's README and main source files. Ordered by priority.

### 1. Needed for the first milestone

- [ ] **glTF node transforms** (`src/gltf.ts`). The loader reads `meshes` directly and ignores `nodes`, so each part's position, rotation and scale is lost, and a mesh reused by several nodes appears once.
  - Done when: a model with offset, rotated and scaled parts looks the same as in Blender.
- [ ] **Skeletal animation** (`src/gltf.ts`, renderer, shaders). No skins, joints, weights or animation clips are read.
  - Needs: joint and weight vertex data, inverse bind matrices, keyframe sampling, GPU skinning in both the main and shadow shaders, and play/loop/crossfade controls.
  - Also: culling bounds that still cover a model when a pose reaches further than the rest pose.
  - Done when: a character blends smoothly between idle, walk and cast.
- [ ] **Multiple materials per model** (`src/gltf.ts`). Everything is merged into one mesh using the first color and first texture found.
  - Done when: a character with separate skin, robe and hat materials renders correctly.
- [ ] **Picking** (not found in the game or world code). Turn a click or tap into the object under it, for choosing targets and talking to characters.

### 2. Needed for a good-looking world

- [ ] **Transparent meshes.** The main pipeline has no blending. Needs a blended pass drawn back to front, plus alpha cutout for leaves and hair.
- [ ] **Mipmaps.** Textures have one level, so distant surfaces will shimmer.
- [ ] **sRGB color handling.** Textures load as `rgba8unorm` and are lit without conversion to linear color.
- [ ] **Anti-aliasing** (MSAA) for smoother edges.
- [ ] **Sky and fog.** The background is a single color.
- [ ] **Point lights** for lamps and spells. There is one directional light now.

### 3. Needed as the game grows

- [ ] **Change an entity's mesh or texture** after spawning, for swapping gear.
- [ ] **Free unused models and textures** when changing areas. Draw batches are kept until the renderer is destroyed.
- [ ] **More glTF support:** sparse accessors and normalized integer attributes.

## Handled in the game, not the library
Card battle rules, quests, dialogue, menus (HTML over the canvas) and the multiplayer server.
