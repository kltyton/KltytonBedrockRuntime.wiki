# GPU 驱动实体渲染、骨骼蒙皮、OIT 与自发光层

[English](https://github.com/kltyton/KltytonBedrockRuntime/wiki/GPU-Rendering-and-OIT) | [简体中文](https://github.com/kltyton/KltytonBedrockRuntime/wiki/GPU-Rendering-and-OIT.zh-CN) · [首页](https://github.com/kltyton/KltytonBedrockRuntime/wiki/Home.zh-CN)

在 **`0.5.2-lite`** 中，`com.kltyton.bedrockruntime.client.render.gpu` 与 `com.kltyton.bedrockruntime.api.client.skinning` 为全部十个加载器目标同时提供 GPU 驱动实体渲染管线与每渲染实例加权持物/实体 `poly_mesh` 蒙皮能力，并在光影模组启用时自动安全回退至 CPU 路径。

## 公共管线与数据布局

| 类型 | 职责 |
| --- | --- |
| `SkinnedMeshCompiler` / `SkinnedMeshData` | 将 `BedrockModelAsset` 编译为 56 字节交错顶点（位置、法线、UV、4 骨骼索引、4 权重） |
| `SkinnedMeshLodGenerator` / `GpuLodSelector` | 生成多级几何 LOD 网格，并按相机距离与屏幕覆盖率选择渲染精度 |
| `BoneMatrixPaletteBuilder` / `BonePalettePool` | 将 3x4 仿射蒙皮矩阵打包至零偏移池化骨骼调色板缓冲，并提供同口径 CPU LBS 求值 |
| `PersistentGeometryBuffer` / `GpuResourceLifecycle` | 静态网格顶点/索引缓冲跨帧常驻显存，配合帧栅栏延迟释放与活跃显存字节统计 |
| `GpuFrustumCuller` / `HiZOcclusionCuller` | 执行视锥平面剔除与支持反转 Z / 标准 Z 的 Hi-Z 深度金字塔遮挡剔除 |
| `GpuInstanceCompactor` / `IndirectDrawCommandBuffer` | 压缩可见实例并生成 20 字节 `DrawElementsIndirectCommand` 批次，配合 `MaterialBatchSorter` 跨实体材质合批 |
| `DecoupledRenderPipeline` | 将每帧渲染解耦为 Extraction -> Submission -> Drawing 三阶段不可变快照 |
| `GpuInstanceBatcher` / `InstanceData` | 按 `InstancedBatchKey` 与 `GpuMaterialMode`（`SOLID`、`CUTOUT`、`TRANSLUCENT`、`TRANSLUCENT_OIT`、`EMISSIVE`）合批 64 字节实例数据 |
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
| **26.3**（Fabric / NeoForge） | `RenderpearlGpuModelBackend` | 原生适配 Renderpearl **Vulkan** 与 **OpenGL** `GpuDevice` / `RenderPass`，256 字节对齐 Uniform、零偏移 `BonePalettePool` 纹理缓冲环蒙皮、原生 `drawIndexedIndirect`、全亮 `EMISSIVE` 管线及加权混合 OIT（`OitPipelineSet`） |
| **26.2**（Fabric / NeoForge） | `GpuModelBackend` | 原生 Blaze3D `GpuDevice` 实例化（`stepRate = 1`）、零偏移 `TEXEL_BUFFER` 骨骼环蒙皮与全亮 `EMISSIVE` 管线 |
| **26.1.2 / 1.21.1 / 1.20.1**（Fabric / NeoForge / Forge） | `Gl33GpuModelBackend` | OpenGL 3.2 Core / 4.3 + `ARB_instanced_arrays` / `ARB_texture_buffer_object`（带显式扩展能力检测与可用时启用间接绘制） |

## 每渲染实例加权持物与 `poly_mesh` 蒙皮（`0.5.2-lite`）

针对需要平滑 4 骨骼线性混合蒙皮（LBS）的柔性兵器、双持折扇等单一网格持物与实体 `poly_mesh` 模型，KBR Lite 提供直接融入 GeckoLib 原生 `VertexConsumer` 通道的公开接入点（完整保留 `PoseStack`、光照、半透明、深度遮挡、`_e.png` 自发光与外部 `GeoRenderLayer` 兼容）：

- **编译与 `F3+T` 热重载缓存**：通过 `SkinnedMeshCompiler.compileWeightedMesh(...)`（含共享顶点去重）或 `WeightedModelCache.getOrCompile(...)` / `Gecko5SkinnedMeshes.getOrCompile(...)` / `Gecko4SkinnedMeshes.getOrCompile(...)` 编译与按代次缓存；客户端资源重载时自动驱逐旧代次缓存。
- **绑定空间与握把锚定**：坐标与矩阵均采用 Minecraft 模型空间（右手系米制，`16 px = 1 格`，与 `BedrockMeshParser` 一致的 X 镜像）。通过 `SkinnedPoseBuffer.fromRelativeBoneModelMatrices(mesh, anchorBoneIndex, boneModelMatrices)` 锁定握把锚点（`skin[anchor] == Identity`），第一人称与第三人称共享同一套矩阵构建。
- **逐实例隔离与左手镜像**：GeckoLib 5 通过 `Gecko5SkinnedMeshes.attach(pass, attachment)`（或跨版本 `HeldSkinnedMeshes.attachToRenderState`）将不可变 `WeightedMeshAttachment` 绑定至单次渲染的 `GeoRenderState`；GeckoLib 4 通过 `try (var s = Gecko4SkinnedMeshes.pushScope(attachment))` 绑定渲染作用域。外层负行列式 `PoseStack` 镜像会自动翻转绕序并采用符号余子式法线，骨骼空间镜像可使用 `SkinnedPoseBuffer.mirrorX()`（$M \cdot S \cdot M^{-1}$）。
- **能力探测**：`KbrCapabilities.hasCapability("kltyton_bedrock_runtime:weighted_held_skinning")`。

## `poly_mesh` 可选 `_e.png` 自动全亮自发光层

对于 GeckoLib `poly_mesh` 模型（涵盖实体、手持物品与掉落物），KBR Lite 在全部 10 个目标上会自动探测同名伴生贴图 `<原贴图>_e.png` 并叠加全亮自发光渲染层（GeckoLib 5 通过 `SubmitNodeCollector.order(1)` 提交以确保 Vulkan 与 OpenGL 下均在主通道之后绘制，GeckoLib 4 在主几何之后回放）。缺少 `_e.png` 时不产生额外绘制开销，并在 `F3+T` 资源重载时自动刷新。

## 光影兼容与回退

当 Iris 等外部光影处于激活状态、当前版本不具备 OIT 管线或后端拒绝提交批次时，`GpuInstanceBatcher.flush(...)` 会将实例交回调用方的 CPU 回退回调（可使用 `SkinnedMeshData.emitAsQuads(...)` 直接发射四边形顶点），保证画面不丢失。

更多后端与依赖边界详见[动画与模型依赖说明](https://github.com/kltyton/KltytonBedrockRuntime/blob/lite/docs/dependencies/animation-models.md)。
