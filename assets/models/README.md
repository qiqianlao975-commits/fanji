# GLB model assets

This directory is the asset location for the game's GLB-first 3D pipeline.

## Required files

| File | Purpose | Expected content |
|---|---|---|
| story-soldier.glb | Story NPC soldier | Full character mesh; optional skeleton and idle/walk/talk clips |
| civilian.glb | Civilian NPC | Full character mesh; optional skeleton and idle/walk clips |
| street-car.glb | Period street vehicle | Complete exterior with wheels and glass |
| nanjing-building-a.glb | Street building variant A | Exterior facade, roof, windows, door |
| nanjing-building-b.glb | Street building variant B | Distinct exterior facade and roof |
| street-rubble.glb | Environment prop group | Small non-interactive street debris |

## Import conventions

- Export as binary glTF 2.0 (.glb), with embedded textures.
- Use meters; character height should be approximately 1.6–1.9 units.
- Place the model origin at the ground center for world props and at the feet center for characters.
- Character forward direction should be local -Z.
- Keep meshes optimized for mobile; avoid unnecessarily dense geometry and oversized textures.
- If a character has animation, include named clips such as Idle, Walk, and Talk.
- Only add assets with redistribution permission compatible with this public repository. Record creator, source URL, license, and any attribution text in MODEL_CREDITS.md.

## Current state

The runtime loader and fallback handling are wired in index.html. The files listed above are asset slots, not included model binaries yet. Until each real GLB is added, the game deliberately keeps its fallback geometry visible. Do not mark a slot as complete merely because the loader request was attempted.
