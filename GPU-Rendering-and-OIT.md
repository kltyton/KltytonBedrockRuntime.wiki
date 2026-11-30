# GPU model instancing, skeletal skinning and OIT

[English](https://github.com/kltyton/KltytonBedrockRuntime/wiki/GPU-Rendering-and-OIT) | [简体中文](https://github.com/kltyton/KltytonBedrockRuntime/wiki/GPU-Rendering-and-OIT.zh-CN) · [Home](https://github.com/kltyton/KltytonBedrockRuntime/wiki/Home)

Starting in **`0.5.0-lite`**, `com.kltyton.bedrockruntime.client.render.gpu` provides optional GPU instancing, 4-bone linear blend skinning (LBS), and weighted blended Order-Independent Transparency (OIT) across all ten loader targets, with automatic CPU fallback when external shaderpacks are active.

## Shared pipeline and data layout

| Type | Role |
| --- | --- |
| `SkinnedMeshCompiler` / `SkinnedMeshData` | Compiles `BedrockModelAsset` geometry into 56-byte interleaved vertices (`pos`, `normal`, `uv`, 4 bone indices, 4 weights) |
| `BoneMatrixPaletteBuilder` | Packs 3x4 affine skinning matrices into a palette buffer and provides matching CPU LBS evaluation |
| `GpuInstanceBatcher` / `InstanceData` | Batches 64-byte per-instance payloads (`modelMatrix`, tint, overlay, light, palette offset) by `InstancedBatchKey` and `GpuMaterialMode` (`SOLID`, `CUTOUT`, `TRANSLUCENT`, `TRANSLUCENT_OIT`) |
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
| **26.3** (Fabric / NeoForge) | `RenderpearlGpuModelBackend` | Native **Vulkan** and **OpenGL** through Renderpearl `GpuDevice` / `RenderPass`, 256-byte aligned uniforms, 4-slot zero-offset `GpuBuffer` texel-buffer ring for skinning palettes, and weighted blended OIT (`OitPipelineSet`) |
| **26.2** (Fabric / NeoForge) | `GpuModelBackend` | Native Blaze3D `GpuDevice` instanced (`stepRate = 1`) and skinned (`TEXEL_BUFFER` zero-offset bone ring) rendering |
| **26.1.2 / 1.21.1 / 1.20.1** (Fabric / NeoForge / Forge) | `Gl33GpuModelBackend` | OpenGL 3.2 Core + `ARB_instanced_arrays` / `ARB_texture_buffer_object` (`glVertexAttribDivisor` and TBO bone palette) with explicit capability detection |

## Shaderpack coexistence and fallback

When a shader mod such as Iris is active, when OIT is requested on a target without OIT pipelines, or when the graphics backend declines a batch, `GpuInstanceBatcher.flush(...)` routes those instances to the supplied CPU fallback consumer (`SkinnedMeshData.emitAsQuads(...)` is available for direct quad emission).

See [Animation and model dependencies](https://github.com/kltyton/KltytonBedrockRuntime/blob/lite/docs/dependencies/animation-models.md) for backend and resource details.
