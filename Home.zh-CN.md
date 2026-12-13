# Kltyton Bedrock Runtime 中文 Wiki

[English](https://github.com/kltyton/KltytonBedrockRuntime/wiki) | [简体中文](https://github.com/kltyton/KltytonBedrockRuntime/wiki/Home.zh-CN)

**Kltyton Bedrock Runtime（KBR）** 为 GeckoLib 扩展基岩版模型与粒子运行能力、动画组合，以及模型部位选择和碰撞。本 Wiki 对应基础库 API（已更新至 **0.5.2-lite**）。

## Lite 版与完整版

- **KBR Lite（`0.5.2-lite`，[`lite` 分支](https://github.com/kltyton/KltytonBedrockRuntime/tree/lite)）**：仅包含本 Wiki 文档对应的基础库 API——1D/2D BlendSpace 与多层/编译动画图、惯性过渡、距离匹配、步幅/朝向/斜坡变形、蒙太奇、可热重载独立 `animation_graphs/*.json`、动画状态机与同步组、IK 与骨骼约束、程序化动画与骨骼重定向、Tree/Baked 模型、带 `_e.png` 自动全亮自发光层与每渲染实例加权持物蒙皮（`HeldSkinnedMeshes` / `Gecko5SkinnedMeshes` / `Gecko4SkinnedMeshes` / `SkinnedPoseBuffer`）的基岩版 `poly_mesh` 网格模型、基岩版粒子与 MoLang（Billboard 与 3D 模型粒子）、GPU 驱动实体渲染（视锥/Hi-Z 剔除、实例压缩、间接多绘制、几何 LOD、骨骼蒙皮、GPU `EMISSIVE` 与 26.3 Renderpearl/Vulkan OIT）、大规模服务端权威骨骼/关键帧求值（脏骨骼传播、姿态共享与并行求值、预编译 SoA 轨道、历史姿态缓存、帧预算调度与统一 `ModelPoseSnapshot`）、原生模型物理（4 点持久接触流形与 Warm Starting、旋转 CCD、6-DOF 移动参考系、多关节碰撞、`ObbCollisionMaterial` 摩擦与弹性反弹、`DestructibleModelParts` 动态破坏与恢复、`DynamicCompoundShape`、生物平台寻路承载与可选 XPBD Ragdoll）、Bone Socket、GeckoLib 关键帧技能、模型方块，以及跨项目零硬依赖的 `api.interop` / `api.metrics` / `api.capability` 契约；不含完整版的基岩附加包运行时（原样加载基岩资源包/行为包/`.mcpack`/`.mcaddon`、Script API、附加包实体/物品/方块/世界生成等）。
- **共用标识**：Lite 版与完整版使用相同的模组 ID（`kltyton_bedrock_runtime`）、Java 包名（`com.kltyton.bedrockruntime`）、CurseForge 项目页和 Maven 产物名，版本号以 `-lite` 结尾。Lite 版与完整版二选一安装，不要同时放入 `mods/`。

## 从哪里开始

| 你的目标 | 页面 |
| --- | --- |
| 给其他模组安装前置 | [安装](https://github.com/kltyton/KltytonBedrockRuntime/wiki/Installation.zh-CN) |
| 在模组工程中接入 KBR | [开发入门](https://github.com/kltyton/KltytonBedrockRuntime/wiki/Getting-Started.zh-CN) |
| 混合移动、瞄准和增量动作 | [动画图](https://github.com/kltyton/KltytonBedrockRuntime/wiki/Animation-Graphs.zh-CN) |
| 使用多边形模型或声明静态结构 | [模型与 poly_mesh](https://github.com/kltyton/KltytonBedrockRuntime/wiki/Models.zh-CN) |
| 制作 Billboard 与模型粒子 | [粒子与 MoLang](https://github.com/kltyton/KltytonBedrockRuntime/wiki/Particles.zh-CN) |
| 注册部位、处理接触和射线查询 | [碰撞与事件](https://github.com/kltyton/KltytonBedrockRuntime/wiki/Collision-and-Events.zh-CN) |
| 服务端骨骼/关键帧求值、Bone Socket、OBB 生物寻路或 XPBD Ragdoll | [服务端姿态、挂点与物理](https://github.com/kltyton/KltytonBedrockRuntime/wiki/Server-Pose-and-Physics.zh-CN) |
| 使用 GPU 实例化合批、骨骼蒙皮或 26.3 OIT | [GPU 渲染与 OIT](https://github.com/kltyton/KltytonBedrockRuntime/wiki/GPU-Rendering-and-OIT.zh-CN) |
| 为玩家显式接入部位 OBB | [玩家部位 OBB](https://github.com/kltyton/KltytonBedrockRuntime/wiki/Player-OBB-Opt-In) |
| 从模型生成方块形状 | [方块几何](https://github.com/kltyton/KltytonBedrockRuntime/wiki/Block-Geometry.zh-CN) |
| 排查资源与接入问题 | [常见问题](https://github.com/kltyton/KltytonBedrockRuntime/wiki/FAQ.zh-CN) |

## 各部分怎样协作

```mermaid
flowchart LR
    R[GeckoLib 模型与动画片段] --> G[原生模型与渲染器]
    A[KBR 动画图] --> G
    M[显式 poly_mesh 与静态结构声明] --> G
    G --> C[部位选择与几何快照]
    C --> S[服务端查询与接触事件]
    P[粒子定义与 MoLang] --> V[Billboard 或模型粒子渲染]
```

GeckoLib 仍是必需依赖，KBR 不内嵌另一份 GeckoLib。增强图与模型声明由使用方显式启用，普通 GeckoLib 资源约定继续适用。

粒子是客户端视觉效果。碰撞、伤害与技能规则由接入模组的服务端逻辑决定；请注册实际需要参与处理的几何和交互。

## 项目资料

- [源码与问题反馈](https://github.com/kltyton/KltytonBedrockRuntime)
- [完整 Lite API 参考说明](https://github.com/kltyton/KltytonBedrockRuntime/tree/lite/docs)
- [开发示例](https://github.com/kltyton/KltytonBedrockRuntime/tree/main/examples)
- [许可证](https://github.com/kltyton/KltytonBedrockRuntime/blob/main/LICENSE)
