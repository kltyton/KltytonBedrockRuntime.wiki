# 服务端姿态、Bone Socket、生物寻路与 Ragdoll

[English](https://github.com/kltyton/KltytonBedrockRuntime/wiki/Server-Pose-and-Physics) | [简体中文](https://github.com/kltyton/KltytonBedrockRuntime/wiki/Server-Pose-and-Physics.zh-CN) · [首页](https://github.com/kltyton/KltytonBedrockRuntime/wiki/Home.zh-CN)

在 **`0.5.1-lite`** 中，KBR 支持在无需任何客户端在线的情况下，直接在服务端求值基岩骨骼姿态、MoLang 表达式、权威动画关键帧、Bone Socket、OBB 平台寻路承载、原生模型物理与可选 XPBD Ragdoll 物理。

## 服务端权威骨骼求值

让实体实现 `com.kltyton.bedrockruntime.api.server.pose.ServerAnimatedEntity`，并通过数据包（`data/<namespace>/`）或 `ServerBedrockAssetRegistry` 注册 `.geo.json` 与 `.animation.json`：

```java
import com.kltyton.bedrockruntime.api.server.pose.ServerAnimatedEntity;
import com.kltyton.bedrockruntime.model.bedrock.BedrockMolangContext;
import com.kltyton.bedrockruntime.server.pose.ServerSkeletonRuntime;

public final class BossEntity extends PathfinderMob implements ServerAnimatedEntity {
    @Override
    public String kltyton_bedrock_runtime$serverModelId() {
        return "examplemod:geo/boss.geo.json";
    }

    @Override
    public String kltyton_bedrock_runtime$serverAnimationId() {
        return "examplemod:animations/boss.animation.json";
    }

    @Override
    public void kltyton_bedrock_runtime$updateServerAnimations(ServerSkeletonRuntime runtime, long serverTick) {
        runtime.play("main", isAggressive() ? "attack" : "idle");
    }

    @Override
    public void kltyton_bedrock_runtime$populateServerMolang(BedrockMolangContext context, long serverTick) {
        context.setQuery("charge_ratio", getChargeRatio());
    }
}
```

### 三层资产优先级与 `/reload` 热更新

`ServerBedrockAssetRegistry` 按三层优先级解析几何与动画：
1. 数据包 `data/<namespace>/`（支持 `geo/`、`animations/`、`geckolib/models/`、`geckolib/animations/`）——执行 `/reload` 后，场景中已存在的活体实体会自动热切换为新动画片段。
2. Java API 显式注册（`ServerBedrockAssetRegistry.registerGeometryJson(...)` / `registerAnimationJson(...)`）。
3. 模组 JAR 内 `assets/<namespace>/` 回退。

### MoLang 与权威关键帧

`BedrockMolangExpression` / `BedrockMolangContext` 基于内嵌 `mochafloats` 纯 Java 运行，不依赖客户端类。`ServerPoseEvaluator` 默认每 tick 注入 `anim_time`、`life_time`、`ground_speed`、`is_moving`、`is_on_ground`、`is_in_water`、`is_sprinting`、`is_sneaking`、`is_swimming`、`is_riding`、`vertical_speed`、`health`、`max_health`、`hurt_time`、`is_baby`、`head_x_rotation`、`head_y_rotation`、`modified_move_speed`、`modified_distance_moved`、`server_tick`。

每次求值时，`ServerPoseEvaluator` 推进时钟（`AnimationPlaybackClock`）、收集含循环回绕在内的跨帧事件（`KeyframeCrossingCollector`），并在 FK 解算后的精确骨骼或 Locator 世界坐标派发 `SOUND`、`PARTICLE` 与 `INSTRUCTION`（含 `GeoKeyframeSkillEntity` 技能窗口）。

### 统一 `ModelPoseSnapshot`

通过 `ObbServerGeometry.poseSnapshot(entity)` 获取不可变完整姿态快照：

```java
ObbServerGeometry.poseSnapshot(entity).ifPresent(snapshot -> {
    PoseAuthoritySource source = snapshot.source(); // SERVER_EVALUATED 或 CLIENT_SYNCED
    snapshot.locatorWorldPosition("muzzle").ifPresent(pos -> spawnBeam(pos));
    Vec3 handVelocity = snapshot.boneWorldVelocity("right_hand");
});
```

对未接入服务端求值的实体，`poseSnapshot(entity)` 会自动以 `PoseAuthoritySource.CLIENT_SYNCED` 回退到最近同步的 `ServerObbStore` 快照。

## OBB 空间索引与求值 LOD

- **空间索引**：`ServerObbStore` 使用维度级 3D `SpatialHashGrid`（`ObbSpatialWorldIndex`）执行 AABB 与线段粗筛，并结合可快速 `refit` 的实体级 `ObbBvhTree` 窄相剪枝。
- **分层求值 LOD**：`EvaluationLodPolicy` 与 `EntityLodScheduler` 按距离和可见性划分 `L0_FULL`、`L1_INTERPOLATED`、`L2_COARSE` 与 `L3_DORMANT`，处于战斗关键状态的实体始终受保护保持 `L0_FULL`。

## Bone Socket 骨骼挂点

通过 `com.kltyton.bedrockruntime.api.socket.BoneSockets` 定义命名挂点（可分别控制 `inheritPosition`、`inheritRotation`、`inheritScale`），支持挂载实体、物品、子模型与粒子：

```java
BoneSockets.registerModelSocket("examplemod:geo/boss.geo.json",
        new BoneSocketDefinition("weapon_tip", "right_hand",
                new Vector3f(0.0F, 0.0F, 1.0F), new Vector3f(), new Vector3f(1.0F, 1.0F, 1.0F),
                true, true, true));

BoneSockets.attach(entity, BoneSocketAttachment.item("blade_visual", "weapon_tip", "minecraft:diamond_sword"));
BoneSockets.worldPosition(entity, "weapon_tip").ifPresent(tip -> handleTip(tip));
```

实体挂载在服务端更新位姿；`ITEM`、`SUB_MODEL` 与 `PARTICLE` 挂载通过 `BoneSocketSyncPayload` / `BoneSocketRenderSync` 同步至客户端并在世界空间渲染。

## 原版生物寻路与移动 OBB 平台承载

将硬碰撞骨骼标记 `ObbBuiltinDataKeys.CARRIES_ENTITIES` 后，不仅支持玩家，也完整支持服务端原版生物：
- `ServerObbMovementSolver` 在服务端提供连续 swept OBB 碰撞裁剪、台阶抬升与平台平移承载。
- `WalkNodeEvaluator`、`PathNavigation` 与 `GroundPathNavigation` 钩子（`AutoShapePathClassifier`、`MovingPlatformNavigationAdapter`）使原版生物能够寻路并走上 `CompoundShape` 斜面及纯 OBB 支撑的悬空/移动甲板。

## 可选 XPBD Ragdoll 物理

实现 `com.kltyton.bedrockruntime.api.ragdoll.RagdollEntity`（`RagdollMode.DISABLED`、`FULL`、`PARTIAL_POWERED`）可按需启用关节刚体 XPBD 物理与受击姿态混合：

```java
Ragdolls.setMaxActivePerLevel(16);
Ragdolls.applyImpulse(entity, "torso", new Vec3(0.0, 8.0, 4.0), hitPos);
```

可使用 `RagdollDefinition.fromModel(asset)` 自动生成基础刚体骨架，或通过 `RagdollDefinition.builder(...)` 自定义刚体与球铰/铰链关节。`RagdollXpbdSolver` 会探测世界方块与 OBB 碰撞，支持多岛休眠迟滞，静止后自动休眠并在施加冲量时自动唤醒。

## 大规模服务端动画、原生模型物理与生态契约（`0.5.1-lite`）

- **服务端动画与碰撞优化**：脏骨骼传播（`DirtyBoneTracker`）、相同动画状态安全共享（`SharedPoseCache`）、预编译连续内存 SoA 轨道（`CompiledAnimationClip`）、MoLang 常量折叠与表达式缓存、`BoneDependencyMask`、SAH 自适应 `ObbBvhTree`、`CollisionQueryBatcher`、延迟补偿历史快照（`PoseHistoryBuffer`）、基于不可变输入的并行求值（`ParallelPoseEvaluator`）、非关键计算帧预算调度（`TickBudgetScheduler`）、面向消费者的分层 LOD，以及双端一致性校验（`ServerClientParityVerifier`）。
- **原生模型物理**：4 点 `PersistentContactManifold` 持久接触流形与 Warm Starting（`ObbSequentialImpulseSolver`）、高速旋转骨骼连续碰撞（`RotationalCcdSolver`）、6-DOF `MovingReferenceFrame` 移动参考系、多关节机械碰撞（`ArticulatedCollisionSolver`）、动态骨骼表面速度（`BoneSurfaceVelocity`）、逐部位物理材质（`ObbCollisionMaterial` 摩擦与显式弹性反弹）、可破坏部位（`DestructibleModelParts`，破坏与恢复即时同步至碰撞、射线与承载路径）、运行时组合形状（`DynamicCompoundShape`）、复杂体型寻路净空计算（`NavigationClearanceCalculator`）与 `HybridCollisionResolver` 混合碰撞。
- **零硬依赖生态契约**：提供 `api.interop`（统一坐标语义、姿态采样、Socket、带阶段与挂点的 `KeyframeEventContract` 去重键及 MoLang 桥接）、`api.metrics`（`RuntimeMetrics` 统一统计）与 `api.capability`（`KbrCapabilities` 能力探测）。

完整服务端接口详见[注册、同步与事件参考](https://github.com/kltyton/KltytonBedrockRuntime/blob/lite/docs/server_sync_api.md)。
