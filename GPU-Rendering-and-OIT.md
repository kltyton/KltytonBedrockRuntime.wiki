# GPU-driven entity rendering, skinning, OIT and emissive overlays

[English](https://github.com/kltyton/KltytonBedrockRuntime/wiki/GPU-Rendering-and-OIT) | [简体中文](https://github.com/kltyton/KltytonBedrockRuntime/wiki/GPU-Rendering-and-OIT.zh-CN) · [Home](https://github.com/kltyton/KltytonBedrockRuntime/wiki/Home)

In **`0.5.2-lite`**, `com.kltyton.bedrockruntime.client.render.gpu` and `com.kltyton.bedrockruntime.api.client.skinning` provide both a GPU-driven entity rendering pipeline and per-render-instance weighted held-item / entity `poly_mesh` skinning across all ten loader targets, with automatic CPU fallback when external shaderpacks are active.

## Shared pipeline and data layout

| Type | Role |
| --- | --- |
| `SkinnedMeshCompiler` / `SkinnedMeshData` | Compiles `BedrockModelAsset` geometry into 56-byte interleaved vertices (`pos`, `normal`, `uv`, 4 bone indices, 4 weights) |
| `SkinnedMeshLodGenerator` / `GpuLodSelector` | Builds multi-LOD mesh levels and selects geometry LOD by distance and screen-space coverage |
| `BoneMatrixPaletteBuilder` / `BonePalettePool` | Packs 3x4 affine skinning matrices into a zero-offset pooled palette buffer with matching CPU LBS evaluation |
| `PersistentGeometryBuffer` / `GpuResourceLifecycle` | Retains static mesh vertex/index buffers in VRAM across frames with frame-fenced deferred disposal and live-byte accounting |
| `GpuFrustumCuller` / `HiZOcclusionCuller` | Performs frustum plane tests and reverse-Z / standard-Z Hi-Z depth pyramid occlusion culling |
| `GpuInstanceCompactor` / `IndirectDrawCommandBuffer` | Compacts visible instances and emits 20-byte `DrawElementsIndirectCommand` batches grouped by `MaterialBatchSorter` |
| `DecoupledRenderPipeline` | Decouples per-frame Extraction, Submission, and Drawing into immutable stage snapshots |
| `GpuInstanceBatcher` / `InstanceData` | Batches 64-byte per-instance payloads (`modelMatrix`, tint, overlay, light, palette offset) by `InstancedBatchKey` and `GpuMaterialMode` (`SOLID`, `CUTOUT`, `TRANSLUCENT`, `TRANSLUCENT_OIT`, `EMISSIVE`) |
| `GpuShaderConflictDetector` | Detects active external shaderpacks (e.g. Iris) so batching yields cleanly to the CPU fallback path |

```java
SkinnedMeshData mesh = SkinnedMeshCompiler.compile(modelAsset);
InstancedBatchKey key = new InstancedBatchKey(
        modelAsset.resourceId(), modelAsset.generation(), textureId,
        GpuMaterialMode.CUTOUT, false);

batcher.submitSkinned(key, mesh, boneSkinMatrices, worldMatrix, 0xFFFFFFFF, overlay, packedLight);
GpuInstanceBatcher.FlushStats stats = batcher.flush((batchKey, instances) -> renderCpuFallback(batchKey, instances));
```

## Graphics backends by Minecraft version

| Minecraft targets | Backend | Capabilities |
| --- | --- | --- |
| **26.3** (Fabric / NeoForge) | `RenderpearlGpuModelBackend` | Native **Vulkan** and **OpenGL** through Renderpearl `GpuDevice` / `RenderPass`, 256-byte aligned uniforms, zero-offset `BonePalettePool` texel-buffer ring, native `drawIndexedIndirect`, fullbright `EMISSIVE` pipelines, and weighted blended OIT (`OitPipelineSet`) |
| **26.2** (Fabric / NeoForge) | `GpuModelBackend` | Native Blaze3D `GpuDevice` instanced (`stepRate = 1`), zero-offset `TEXEL_BUFFER` bone ring skinning, and fullbright `EMISSIVE` pipelines |
| **26.1.2 / 1.21.1 / 1.20.1** (Fabric / NeoForge / Forge) | `Gl33GpuModelBackend` | OpenGL 3.2 Core / 4.3 + `ARB_instanced_arrays` / `ARB_texture_buffer_object` (`glVertexAttribDivisor`, TBO bone palette, indirect draw when available) with explicit capability detection |

## Per-instance weighted held-item and `poly_mesh` skinning (`0.5.2-lite`)

For held weapons, dual-wielded articulated items, and single-mesh `poly_mesh` models requiring smooth per-instance 4-bone Linear Blend Skinning inside GeckoLib's native render pass (`PoseStack`, lighting, translucency, depth occlusion, `_e.png` emissive overlay, and external `GeoRenderLayer` compatibility):

- **Compilation & `F3+T` reload cache**: Compile weighted meshes with `SkinnedMeshCompiler.compileWeightedMesh(...)` (with shared vertex deduplication) or `WeightedModelCache.getOrCompile(...)` / `Gecko5SkinnedMeshes.getOrCompile(...)` / `Gecko4SkinnedMeshes.getOrCompile(...)`. Resource reloads automatically evict outdated model generations.
- **Bind space & grip anchoring**: All coordinates and matrices use Minecraft model space (right-handed meters, `16 px = 1 block`, X-mirrored to match `BedrockMeshParser`). Use `SkinnedPoseBuffer.fromRelativeBoneModelMatrices(mesh, anchorBoneIndex, boneModelMatrices)` to lock grip vertices (`skin[anchor] = Identity`) across first-person and third-person views.
- **Per-instance isolation & left-hand mirroring**: Attach immutable `WeightedMeshAttachment` instances per `GeoRenderState` via `Gecko5SkinnedMeshes.attach(pass, attachment)` (or cross-version `HeldSkinnedMeshes.attachToRenderState`) on GeckoLib 5, or via `try (var s = Gecko4SkinnedMeshes.pushScope(attachment))` on GeckoLib 4. Negative-determinant `PoseStack` reflections automatically reverse winding and apply signed cofactor normals; `SkinnedPoseBuffer.mirrorX()` conjugates skin matrices across the X plane ($M \cdot S \cdot M^{-1}$).
- **Capability probe**: `KbrCapabilities.hasCapability("kltyton_bedrock_runtime:weighted_held_skinning")`.

## Automatic `_e.png` emissive overlays for `poly_mesh`

For GeckoLib `poly_mesh` models (entities, held items, and dropped items), KBR Lite automatically resolves a companion `<texture>_e.png` texture when present and renders it as a fullbright emissive overlay pass across all 10 targets (submitted via `SubmitNodeCollector.order(1)` on GeckoLib 5 for consistent ordering after primary passes across Vulkan and OpenGL, and replayed after primary geometry on GeckoLib 4). Missing companion textures incur no extra draw pass and resource reloads (`F3+T`) refresh the lookup automatically.

## Shaderpack coexistence and fallback

When a shader mod such as Iris is active, when OIT is requested on a target without OIT pipelines, or when the graphics backend declines a batch, `GpuInstanceBatcher.flush(...)` routes those instances to the supplied CPU fallback consumer (`SkinnedMeshData.emitAsQuads(...)` is available for direct quad emission).

See [Animation and model dependencies](https://github.com/kltyton/KltytonBedrockRuntime/blob/lite/docs/dependencies/animation-models.md) for backend and resource details.
