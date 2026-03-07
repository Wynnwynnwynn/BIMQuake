# BIMQuake

Walk through BIM models in first-person. BIMQuake is a feature of [modelplanr](https://github.com/Wynnwynnwynn/modelplanr).

## What it does

BIMQuake converts IFC/Revit models into glTF/glb and lets you navigate them as a first-person 3D experience in the browser. It is integrated directly into modelplanr as a viewer mode alongside the xeokit federated viewer.

```
IFC upload (modelplanr)
  → ifc_to_gltf.py (ifcopenshell + pygltflib)
  → model.glb + metadata.json (stored in object storage)
  → Three.js FPS viewer (BIMQuakePage in frontend)
```

## Architecture

This repo contains the architecture plan (`REVIT_FPS_IFC_Pipeline_Plan.docx`).

All production code lives in **modelplanr**:

| Component | Location in modelplanr |
|---|---|
| Python IFC→glTF script | `packages/workers/src/python/ifc_to_gltf.py` |
| BullMQ conversion worker | `packages/workers/src/bimquake-worker.ts` |
| API routes | `packages/api/src/routes/bimquake.ts` |
| Three.js FPS viewer | `packages/frontend/src/BIMQuake/` |
| Shared types | `packages/shared/src/bimquake.ts` |
| Backlog | `planning/09-backlog/bimquake-tasks.md` |

## Controls (FPS mode)

| Key / Input | Action |
|---|---|
| Click canvas | Enter FPS mode (pointer lock) |
| W A S D | Move forward / left / back / right |
| Mouse | Look around |
| ESC | Exit FPS mode → return to orbit |
| Level checkboxes | Toggle storey visibility |

## Conversion pipeline

The Python script `ifc_to_gltf.py` uses **ifcopenshell** + **pygltflib** to:

1. Extract geometry for walls, slabs, columns, beams, doors, windows, stairs, spaces
2. Strip empty/null property values (3-pass cleaning)
3. Rotate vertices from IFC Z-up to glTF/Three.js Y-up
4. Emit one glb with IFC metadata embedded in node `extras`
5. Write `metadata.json` with levels, spaces, families, and stats

Nodes flagged `collidable: true` in extras are added to the Three.js collision raycaster so the player cannot walk through walls or fall through floors.

## Dependencies

**Python (worker container)**
- `ifcopenshell >= 0.8`
- `pygltflib >= 1.16`
- `numpy >= 1.26`

**JavaScript (frontend)**
- `three >= 0.164` (Three.js, GLTFLoader, OrbitControls)
