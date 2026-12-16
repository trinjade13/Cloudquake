# CLOUTQUAKE 3D asset pipeline

## Current models are TEMPORARY placeholders

| File (public/models) | Source (assets-src/models) | Role | Status |
|---|---|---|---|
| hero.glb | three.js example `readyplayer.me.glb` (Ready Player Me avatar) | lead male, has `mouthOpen` / `mouthSmile` morphs | TEMP |
| michelle.glb | three.js example `Michelle.glb` (Mixamo character) | lead female, also supplies the dance clip | TEMP |
| bruiser.glb | three.js example `Soldier.glb` (Mixamo character) | security / big guy | TEMP |
| anims.glb | three.js example `Xbot.glb`, meshes stripped | shared clip library (idle, walk, run, nod, head shake, sad, sneak) | TEMP |

These were chosen because they ship with the three.js examples and share
Mixamo-style bone names. Before any commercial release, replace them with
original characters you own, and confirm the license of anything you keep.

## Replacing a character

1. Export a GLB with a humanoid skeleton using Mixamo-style bone names
   (`Hips, Spine, Spine1, Spine2, Neck, Head, LeftShoulder, LeftArm, LeftForeArm,
   LeftHand, LeftUpLeg, LeftLeg, LeftFoot`, plus the Right side). A
   `mixamorig:` prefix is fine. Any rest pose works: clips are retargeted in
   world space at load time (`src/three/assets.js`).
2. For facial animation add ARKit-style blendshapes; the actor drives
   `mouthOpen` (or `jawOpen`) and `mouthSmile` today. Brows/blinks can be added
   the same way.
3. Name materials with `top`, `bottom`, `hair`, `shoe` in them so outfits can
   be recolored per character.
4. Drop the raw file in `assets-src/models/`, add it to `tools/build-assets.mjs`
   and `BASES` in `src/three/assets.js`, then run `node tools/build-assets.mjs`.
   The script dedupes, resizes textures to WebP (1024px), quantizes and
   meshopt-compresses.

## Adding animation clips

Any Mixamo-rig clip can be added to the library (`CLIP_MAP` in assets.js).
Actions not covered by clips (cheer, punch, film, selfie, wave, point, shock,
jump, fall) are procedural layers in `src/three/Actor.jsx`.

## Environments

The 12 sets in `src/three/sets.jsx` are built from simple geometry with
per-set lighting presets (`SET_LIGHT`) and camera bounds (`SET_BOUNDS`).
Any set can be swapped for a modeled GLB: keep floor at y=0, center at 0,0,
camera side toward +Z.

## Performance notes (mobile)

- Pixel ratio capped at 1.75, no shadow maps (blob shadows under each actor).
- One shared loader cache; clips retargeted once per character type.
- Devices without WebGL2 (or `localStorage['cq-3d']='off'`) use the 2D lives.
