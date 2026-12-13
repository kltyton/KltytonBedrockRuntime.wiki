# Kltyton Bedrock Runtime Wiki

[English](https://github.com/kltyton/KltytonBedrockRuntime/wiki) | [简体中文](https://github.com/kltyton/KltytonBedrockRuntime/wiki/Home.zh-CN)

**Kltyton Bedrock Runtime (KBR)** extends GeckoLib with Bedrock model and particle runtime capabilities, animation composition, and model-part selection and collision. This Wiki documents the core library APIs up to **0.5.2-lite**.

## Lite edition vs. full edition

- **KBR Lite (`0.5.2-lite`, [`lite` branch](https://github.com/kltyton/KltytonBedrockRuntime/tree/lite))**: Contains the core library APIs documented in this Wiki — 1D/2D BlendSpace and layered/compiled animation graphs, inertialization, distance matching, stride/orientation/slope warping, montages, hot-reloadable `animation_graphs/*.json`, state machines and sync groups, IK and bone constraints, procedural animation and cross-rig retargeting, Tree/Baked models, Bedrock `poly_mesh` geometry with automatic `_e.png` fullbright emissive overlays and per-render-instance weighted held-item skinning (`HeldSkinnedMeshes` / `Gecko5SkinnedMeshes` / `Gecko4SkinnedMeshes` / `SkinnedPoseBuffer`), Bedrock particles and Molang (billboard and 3D model particles), GPU-driven entity rendering (frustum/Hi-Z culling, compaction, indirect multi-draw, geometry LOD, skinning, GPU `EMISSIVE`, and 26.3 Renderpearl/Vulkan OIT), large-scale server-authoritative pose/keyframe evaluation (dirty bones, shared/parallel pose evaluation, compiled SoA tracks, pose history, tick budget scheduler, unified `ModelPoseSnapshot`), Minecraft-native model physics (persistent contact manifolds with warm starting, rotational CCD, 6-DOF moving frames, articulated collision, `ObbCollisionMaterial` friction/restitution, `DestructibleModelParts`, `DynamicCompoundShape`, mob platform navigation, and optional XPBD ragdolls), Bone Sockets, GeckoLib keyframe skills, model-based block shapes, and zero-hard-dependency `api.interop` / `api.metrics` / `api.capability` contracts. It omits the Bedrock add-on runtime (running original Bedrock resource/behavior packs, `.mcpack`/`.mcaddon`, Script API, add-on entities/items/blocks/worldgen).
- **Shared identity**: Lite uses the same mod ID (`kltyton_bedrock_runtime`), Java packages (`com.kltyton.bedrockruntime`), CurseForge project page, and Maven artifact IDs as the full edition, with versions suffixed `-lite`. Install either Lite or the full edition, not both.

## Choose your starting point

| You want to… | Read |
| --- | --- |
| Install a dependency for another mod | [Installation](https://github.com/kltyton/KltytonBedrockRuntime/wiki/Installation) |
| Add KBR to a mod project | [Getting started](https://github.com/kltyton/KltytonBedrockRuntime/wiki/Getting-Started) |
| Blend movement, aim and additive poses | [Animation graphs](https://github.com/kltyton/KltytonBedrockRuntime/wiki/Animation-Graphs) |
| Load polygon models or declare static geometry | [Models and poly_mesh](https://github.com/kltyton/KltytonBedrockRuntime/wiki/Models) |
| Create billboard and model particles | [Particles and Molang](https://github.com/kltyton/KltytonBedrockRuntime/wiki/Particles) |
| Register body parts, handle contacts or query hits | [Collision and events](https://github.com/kltyton/KltytonBedrockRuntime/wiki/Collision-and-Events) |
| Evaluate server poses/keyframes, Bone Sockets, mob OBB platforms or XPBD ragdolls | [Server pose, sockets & physics](https://github.com/kltyton/KltytonBedrockRuntime/wiki/Server-Pose-and-Physics) |
| Batch models with GPU instancing, skeletal skinning or 26.3 OIT | [GPU rendering & OIT](https://github.com/kltyton/KltytonBedrockRuntime/wiki/GPU-Rendering-and-OIT) |
| Opt players into part OBBs | [Player part OBBs](https://github.com/kltyton/KltytonBedrockRuntime/wiki/Player-OBB-Opt-In) |
| Build model-derived block shapes | [Block geometry](https://github.com/kltyton/KltytonBedrockRuntime/wiki/Block-Geometry) |
| Resolve resource or integration mistakes | [FAQ](https://github.com/kltyton/KltytonBedrockRuntime/wiki/FAQ) |

## How the pieces fit

```mermaid
flowchart LR
    R[GeckoLib models and animation clips] --> G[Native model and renderer]
    A[KBR animation graph] --> G
    M[Opted-in poly_mesh and static declarations] --> G
    G --> C[Part selection and geometry snapshots]
    C --> S[Server queries and contact events]
    P[Particle definitions and Molang] --> V[Billboard or model-particle rendering]
```

GeckoLib remains a required dependency. KBR does not embed another copy of it. Enhanced graphs and model declarations are opt-in; ordinary GeckoLib resource conventions remain in use.

Particles are client visual effects. Collision, damage and skill rules belong to the integrating mod's server logic. Register the geometry and interactions you actually intend to use.

## Project links

- [Source and issue tracker](https://github.com/kltyton/KltytonBedrockRuntime)
- [Complete Lite API reference notes](https://github.com/kltyton/KltytonBedrockRuntime/tree/lite/docs)
- [Development examples](https://github.com/kltyton/KltytonBedrockRuntime/tree/main/examples)
- [License](https://github.com/kltyton/KltytonBedrockRuntime/blob/main/LICENSE)
