# Server pose, Bone Sockets, navigation and ragdoll

[English](https://github.com/kltyton/KltytonBedrockRuntime/wiki/Server-Pose-and-Physics) | [简体中文](https://github.com/kltyton/KltytonBedrockRuntime/wiki/Server-Pose-and-Physics.zh-CN) · [Home](https://github.com/kltyton/KltytonBedrockRuntime/wiki/Home)

In **`0.5.1-lite`**, KBR evaluates Bedrock skeleton poses, Molang expressions, authoritative keyframes, Bone Sockets, OBB platform navigation, native model physics, and optional XPBD ragdolls directly on the server without requiring any rendering client.

## Server-authoritative skeletal evaluation

Implement `com.kltyton.bedrockruntime.api.server.pose.ServerAnimatedEntity` on an entity and register its Bedrock `.geo.json` and `.animation.json` assets via datapacks (`data/<namespace>/`) or `ServerBedrockAssetRegistry`:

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

### Asset precedence and `/reload` hot-swap

`ServerBedrockAssetRegistry` resolves geometry and animation files in three layers:
1. Datapack files under `data/<namespace>/` (`geo/`, `animations/`, `geckolib/models/`, `geckolib/animations/`) — live entities automatically pick up updated animation clips after `/reload`.
2. Programmatic Java registrations via `ServerBedrockAssetRegistry.registerGeometryJson(...)` and `registerAnimationJson(...)`.
3. Mod-JAR `assets/<namespace>/` fallback.

### Molang and authoritative keyframes

`BedrockMolangExpression` / `BedrockMolangContext` run on embedded `mochafloats` with zero client class dependencies. `ServerPoseEvaluator` automatically populates `anim_time`, `life_time`, `ground_speed`, `is_moving`, `is_on_ground`, `is_in_water`, `is_sprinting`, `is_sneaking`, `is_swimming`, `is_riding`, `vertical_speed`, `health`, `max_health`, `hurt_time`, `is_baby`, `head_x_rotation`, `head_y_rotation`, `modified_move_speed`, `modified_distance_moved`, and `server_tick`.

On every evaluated tick, `ServerPoseEvaluator` advances animation clocks (`AnimationPlaybackClock`), detects keyframe crossings including loop wraps (`KeyframeCrossingCollector`), and dispatches `SOUND`, `PARTICLE`, and `INSTRUCTION` events (including `GeoKeyframeSkillEntity` skill windows) at the exact post-FK bone or locator world position.

### Unified `ModelPoseSnapshot`

Query an immutable pose snapshot through `ObbServerGeometry.poseSnapshot(entity)`:

```java
ObbServerGeometry.poseSnapshot(entity).ifPresent(snapshot -> {
    PoseAuthoritySource source = snapshot.source(); // SERVER_EVALUATED or CLIENT_SYNCED
    snapshot.locatorWorldPosition("muzzle").ifPresent(pos -> spawnBeam(pos));
    Vec3 handVelocity = snapshot.boneWorldVelocity("right_hand");
});
```

When an entity is not server-animated, `poseSnapshot(entity)` automatically falls back to `PoseAuthoritySource.CLIENT_SYNCED` using the latest synced `ServerObbStore` snapshot.

## OBB spatial indexing and evaluation LOD

- **Spatial indexing**: `ServerObbStore` uses a dimension-scoped 3D `SpatialHashGrid` (`ObbSpatialWorldIndex`) for AABB and segment broadphase queries paired with refittable per-entity `ObbBvhTree` narrow-phase pruning.
- **Tiered evaluation LOD**: `EvaluationLodPolicy` and `EntityLodScheduler` classify entities into `L0_FULL`, `L1_INTERPOLATED`, `L2_COARSE`, and `L3_DORMANT` by distance and visibility while keeping combat-active entities protected at `L0_FULL`.

## Bone Sockets

Use `com.kltyton.bedrockruntime.api.socket.BoneSockets` to define sockets with independent `inheritPosition`, `inheritRotation`, and `inheritScale` flags and attach entities, items, sub-models, or particles:

```java
BoneSockets.registerModelSocket("examplemod:geo/boss.geo.json",
        new BoneSocketDefinition("weapon_tip", "right_hand",
                new Vector3f(0.0F, 0.0F, 1.0F), new Vector3f(), new Vector3f(1.0F, 1.0F, 1.0F),
                true, true, true));

BoneSockets.attach(entity, BoneSocketAttachment.item("blade_visual", "weapon_tip", "minecraft:diamond_sword"));
BoneSockets.worldPosition(entity, "weapon_tip").ifPresent(tip -> handleTip(tip));
```

Entity attachments update on the server; `ITEM`, `SUB_MODEL`, and `PARTICLE` attachments synchronize to tracking clients via `BoneSocketSyncPayload` / `BoneSocketRenderSync` and render in world space.

## Vanilla mob navigation and moving OBB platforms

Entities carrying hard OBB surfaces marked with `ObbBuiltinDataKeys.CARRIES_ENTITIES` support both players and server-simulated vanilla mobs:
- `ServerObbMovementSolver` handles continuous swept OBB collision clipping, step-up, and platform displacement carrying on the server.
- `WalkNodeEvaluator`, `PathNavigation`, and `GroundPathNavigation` hooks (`AutoShapePathClassifier`, `MovingPlatformNavigationAdapter`) let vanilla mobs pathfind onto `CompoundShape` ramps and OBB-only suspended or moving decks.

## Optional XPBD ragdoll simulation

Implement `com.kltyton.bedrockruntime.api.ragdoll.RagdollEntity` (`RagdollMode.DISABLED`, `FULL`, `PARTIAL_POWERED`) to blend or switch bone transforms to articulated XPBD rigid-body physics:

```java
Ragdolls.setMaxActivePerLevel(16);
Ragdolls.applyImpulse(entity, "torso", new Vec3(0.0, 8.0, 4.0), hitPos);
```

`RagdollDefinition.fromModel(asset)` can synthesize a default rig from a `BedrockModelAsset`, or you can define custom bodies and ball-socket/hinge joints with `RagdollDefinition.builder(...)`. `RagdollXpbdSolver` probes world blocks and OBBs, automatically sleeps settled ragdolls with multi-island hysteresis, and wakes them on impulses.

## Large-scale server animation, native physics and ecosystem contracts (`0.5.1-lite`)

- **Server animation & collision throughput**: `DirtyBoneTracker` (dirty-bone propagation), `SharedPoseCache` (safe pose sharing across identical animation states), `CompiledAnimationClip` (precompiled SoA tracks), constant-folded and cached Molang expressions, `BoneDependencyMask`, SAH-adaptive `ObbBvhTree`, `CollisionQueryBatcher`, lag-compensated `PoseHistoryBuffer`, immutable-input `ParallelPoseEvaluator`, `TickBudgetScheduler`, consumer-aware LOD scheduling, and `ServerClientParityVerifier`.
- **Minecraft-native model physics**: 4-point `PersistentContactManifold` with warm starting (`ObbSequentialImpulseSolver`), `RotationalCcdSolver` (continuous collision for fast-rotating bones/weapons), 6-DOF `MovingReferenceFrame`, `ArticulatedCollisionSolver`, `BoneSurfaceVelocity`, per-part `ObbCollisionMaterial` (friction and explicit restitution rebound), `DestructibleModelParts` (live bone/OBB destruction and restore synchronized across collision, ray queries, and carrying), `DynamicCompoundShape`, `NavigationClearanceCalculator`, and `HybridCollisionResolver`.
- **Zero-hard-dependency ecosystem contracts**: Shared `api.interop` (`CoordinateConvention`, `PoseQueryContract`, `SocketContract`, `KeyframeEventContract` with phase- and locator-aware deduplication, `MolangBridgeContract`), `api.metrics` (`RuntimeMetrics`), and `api.capability` (`KbrCapabilities`).

See [Registration, sync and events](https://github.com/kltyton/KltytonBedrockRuntime/blob/lite/docs/server_sync_api.md) for the complete server API reference.
