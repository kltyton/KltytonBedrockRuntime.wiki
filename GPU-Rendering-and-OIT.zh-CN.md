# GPU 模型实例化、骨骼蒙皮与 OIT

[English](https://github.com/kltyton/KltytonBedrockRuntime/wiki/GPU-Rendering-and-OIT) | [简体中文](https://github.com/kltyton/KltytonBedrockRuntime/wiki/GPU-Rendering-and-OIT.zh-CN) · [首页](https://github.com/kltyton/KltytonBedrockRuntime/wiki/Home.zh-CN)

从 **`0.5.0-lite`** 起，`com.kltyton.bedrockruntime.client.render.gpu` 为全部十个目标提供可选的 GPU 实例化合批、4 骨骼线性混合蒙皮（LBS）及 26.3 加权混合顺序无关透明（OIT），并在光影模组启用时自动回退至 CPU 路径。

## 公共管线与数据布局

| 类型 | 职责 |
| --- | --- |
| `SkinnedMeshCompiler` / `SkinnedMeshData` | 将 `BedrockModelAsset` 编译为 56 字节交错顶点（位置、法线、UV、4 骨骼索引、4 权重） |
| `BoneMatrixPaletteBuilder` | 将 3x4 仿射蒙皮矩阵打包为骨骼调色板，并提供同口径 CPU LBS 求值 |
| `GpuInstanceBatcher` / `InstanceData` | 按 `InstancedBatchKey` 与 `GpuMaterialMode`（`SOLID`、`CUTOUT`、`TRANSLUCENT`、`TRANSLUCENT_OIT`）合批 64 字节实例数据 |
| `GpuShaderConflictDetector` | 检测外部光影包（如 Iris）活动状态，必要时无缝让位给 CPU 回退渲染 |

```java
SkinnedMeshData mesh = SkinnedMeshCompiler.compile(modelAsset);
InstancedBatchKey key = new InstancedBatchKey(
        modelAsset.resourceId(), modelAsset.generation(), textureId,
        GpuMaterialMode.CUTOUT, false);

batcher.submitSkinned(key, mesh, boneSkinMatrices, worldMatrix, 0xFFFFFFFF, overlay, packedLight);
GpuInstanceBatcher.FlushStats stats = batcher.flush((batchKey, instances) -> renderCpuFallback(batchKey, instances));
```

## 各版本图形后端

| Minecraft 目标 | 后端实现 | 能力说明 |
| --- | --- | --- |
| **26.3**（Fabric / NeoForge） | `RenderpearlGpuModelBackend` | 原生适配 Renderpearl **Vulkan** 与 **OpenGL** `GpuDevice` / `RenderPass`，256 字节对齐 Uniform、4 槽零偏移 `GpuBuffer` 纹理缓冲环蒙皮，以及加权混合 OIT（`OitPipelineSet`） |
| **26.2**（Fabric / NeoForge） | `GpuModelBackend` | 原生 Blaze3D `GpuDevice` 实例化（`stepRate = 1`）与零偏移 `TEXEL_BUFFER` 骨骼环蒙皮 |
| **26.1.2 / 1.21.1 / 1.20.1**（Fabric / NeoForge / Forge） | `Gl33GpuModelBackend` | OpenGL 3.2 Core + `ARB_instanced_arrays` / `ARB_texture_buffer_object`（带显式扩展能力检测） |

## 光影兼容与回退

当 Iris 等外部光影处于激活状态、当前版本不具备 OIT 管线或后端拒绝提交批次时，`GpuInstanceBatcher.flush(...)` 会将实例交回调用方的 CPU 回退回调（可使用 `SkinnedMeshData.emitAsQuads(...)` 直接发射四边形顶点），保证画面不丢失。

更多后端与依赖边界详见[动画与模型依赖说明](https://github.com/kltyton/KltytonBedrockRuntime/blob/lite/docs/dependencies/animation-models.md)。
