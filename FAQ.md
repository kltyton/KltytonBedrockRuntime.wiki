# FAQ and troubleshooting

[English](https://github.com/kltyton/KltytonBedrockRuntime/wiki/FAQ) | [简体中文](https://github.com/kltyton/KltytonBedrockRuntime/wiki/FAQ.zh-CN) · [Home](https://github.com/kltyton/KltytonBedrockRuntime/wiki/Home)

## Dependencies and scope

**GeckoLib is required.** KBR extends its resource and renderer ecosystem. Install the release belonging to your Minecraft/loader target, not an arbitrary GeckoLib major version.

KBR supplies runtime APIs. New creatures, animation layers and authored particle effects come from the integrating mod or its resources. **KBR Lite (`0.5.1-lite`)** ships the full core library APIs (animation graphs, inertialization/warping/montages, state machines/sync groups, IK/constraints/procedural/retargeting, Tree/Baked/`poly_mesh` with automatic `_e.png` emissive overlays, GPU-driven entity rendering/skinning/OIT, server pose/keyframes, Bone Sockets, LOD, Bedrock particles/Molang, OBB selection/collision/materials/destructible parts/mob platform navigation, keyframe skills, model blocks, optional XPBD ragdoll, and shared `api.interop`/`api.metrics`/`api.capability` contracts) without the Bedrock add-on runtime. Lite and full share the mod ID `kltyton_bedrock_runtime` — install only one.

The visual particle editor is not included. You do not need to install donor projects' old-version mod JARs to supply KBR's integrated runtime.

## Resources and animation

| Symptom | What to check |
| --- | --- |
| Model not found | Full resource ID, namespace, and GeckoLib 4 `geo/` versus GeckoLib 5 `geckolib/models/` path |
| Clip not found | The animation node's `animation` value must be a key in the GeckoLib animation file |
| Inline graph not found | Model registration, `kltyton_bedrock_runtime.graph` and the current baked resource |
| Graph reference error | Node names, output, cycles and `velocity_input` used only as a Hermite velocity |
| A masked bone is rejected | Real bone names and the current skeleton generation |
| Geometry visible from only one side | Authored winding/normals and the model's explicit `double_sided` choice |
| Baked mode does not merge a group | `static_bones`, preserved/consumed bones, and at least two eligible geometry bones |
| Particle not found | `particle_definitions/<id>.json` and `description.identifier` |
| Model particle is missing | Descriptor ID, `model_id`, texture sprite and the chosen variant's registered/baked geometry |

Client resources reload with F3+T. Capture game parameters before deferred rendering; do not read mutable world state from repeated bone draw callbacks.

## Events and collision

Graph sampling produces poses. Keep sound, particle and custom instruction events in the native GeckoLib handler, and append the KBR keyframe bridge where skills are used. Do not emit gameplay actions from each sample or render pass.

For part queries, implement `BoneHitboxEntity` and register matching selectors. The selection display is opt-in, and not every entity in the game implements the contract.

Mesh ray selection and movement collision are separate: enhanced `poly_mesh` can provide triangle hits, while motion uses OBBs. Register server model data/entity bindings when exact mesh lookup is needed.

For client-assisted `BoneHitboxEntity` instances, server geometry is based on recent client poses, so an empty snapshot means no current report is available. Entities that opt into `ServerAnimatedEntity` evaluate poses, OBBs, and authoritative keyframes directly on the server without requiring any client reporter — see [Server pose, sockets & physics](https://github.com/kltyton/KltytonBedrockRuntime/wiki/Server-Pose-and-Physics). Skills and damage still need server-owned authorization.

## Versions and migration

KBR uses `kltyton_bedrock_runtime`, `com.kltyton.bedrockruntime` and Maven artifacts beginning with `kltyton_bedrock_runtime-`. It does not publish aliases for the former BoneHitboxLib package or coordinates. Consumers update their imports, dependency and resource declarations.

Minecraft 26.x uses `Identifier`, 1.21.1 uses `ResourceLocation.fromNamespaceAndPath`, and 1.20.1 uses the `ResourceLocation` constructor. GeckoLib 4 uses `software.bernie.geckolib`; GeckoLib 5 uses `com.geckolib`. Version-specific APIs are listed on the corresponding page.

## Reporting an issue

Use the [issue tracker](https://github.com/kltyton/KltytonBedrockRuntime/issues). Include your Minecraft, loader, Java, KBR and GeckoLib versions; the relevant resource ID; a short reproduction; and the associated log or resource error. Remove credentials and unrelated private data.

## License and source acknowledgements

KBR is LGPL-3.0-only. GeckoLib remains an external dependency. ParticleStorm and ThreeDimensionParticle provide particle-runtime reference work; mochafloats provides MIT-licensed lexer/parser/interpreter sources powering both particle Molang and pure-Java server animation Molang. SimpleBedrockModel's model concepts and MAE's animation work are also acknowledged.

See the [source and license notes](https://github.com/kltyton/KltytonBedrockRuntime/blob/lite/docs/dependencies/animation-models.md) and [project license](https://github.com/kltyton/KltytonBedrockRuntime/blob/main/LICENSE).
