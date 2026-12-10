**语言：** [English](Create-6-Extensions) | **简体中文**

# Create 6.0 官方扩展点

CreateJS 将 Create 6.0 新增的官方注册表、NeoForge DataMap、数据包注册表以及原生 NeoForge 事件全部统一桥接至 `CreateEvents` 下。

---

## 1. 自定义鼓风机加工系统

拆分为“启动期类型注册 + 服务端热重载规则表”两段式结构，兼顾原生注册规范与 `/reload` 调试体验。

### A. 注册鼓风机加工类型（`startup_scripts`：`CreateEvents.fanProcessing`）

| 构建器方法 | 说明 |
| --- | --- |
| `.priority(int)` | 催化方块重叠时的优先级（越大越优先） |
| `.catalystBlock(blockId)` | 添加鼓风机前方的催化方块 |
| `.catalystTag(tagId)` | 添加催化方块标签 |
| `.catalystFluid(fluidId)` | 添加催化流体 |
| `.catalystFluidTag(tagId)` | 添加催化流体标签 |
| `.catalystPredicate((level, pos, state) => boolean)` | 自定义催化方块判断回调 |
| `.airFlowColor(rgb)` | 气流颜色（十六进制 RGB，如 `0x55FFFF`） |
| `.airFlowAlpha(alpha)` | 气流粒子透明度（`0.0`–`1.0`） |
| `.extraParticle(particleId, speedMultiplier)` | 气流附加环境粒子 |
| `.processingParticle(particleId)` | 物品加工时的粒子效果 |
| `.canProcess((stack, level) => boolean)` | 可选自定义物品预检回调（与热重载规则表同时生效） |
| `.process((stack, level) => ItemStack[] \| null)` | 可选自定义物品转换回调（与热重载规则表同时生效） |
| `.affectEntity((entity, level) => void)` | 气流对实体的持续效果 |

```js
// kubejs/startup_scripts/custom_fan.js
CreateEvents.fanProcessing(event => {
    event.create('kubejs:freezing')
        .priority(400)
        .catalystBlock('minecraft:blue_ice')
        .catalystTag('#minecraft:ice')
        .airFlowColor(0x88E5FF)
        .airFlowAlpha(0.75)
        .processingParticle('minecraft:snowflake')
        .affectEntity((entity, level) => {
            if (!level.clientSide) {
                entity.setTicksFrozen(Math.min(entity.ticksFrozen + 4, 200))
            }
        })
})
```

### B. 热重载鼓风机加工规则表（`server_scripts`：`CreateEvents.fanProcessingRules`）

支持 `/reload` 热重载！为上述自定义鼓风机类型挂载物品转换规则：

```js
// kubejs/server_scripts/custom_fan_rules.js
CreateEvents.fanProcessingRules(event => {
    event.addSingle('kubejs:freezing', 'minecraft:water_bucket', 'minecraft:ice')
    event.add('kubejs:freezing', 'minecraft:magma_block', ['minecraft:obsidian', 'minecraft:basalt'])
})
```

---

## 2. 可热重载方块应力系统（`CreateEvents.stress`）

同时支持 **`startup_scripts`**（启动期基础配置）与 **`server_scripts`**（支持 `/reload` 热重载覆盖）。  
每次 `/reload` 前会自动恢复原版或启动期原始快照，再重新应用服务端覆盖，绝不残留旧值。

| 方法 | 说明 |
| --- | --- |
| `event.setImpact(blockId, impact)` | 设置动力机器的应力消耗倍率（SU / RPM） |
| `event.setCapacity(blockId, capacity)` | 设置动力源的应力产出倍率（SU / RPM） |
| `event.setGeneratorRpm(blockId, rpm, mayGenerateLess?)` | 设置发电机基础转速（`mayGenerateLess` 默认 `false`） |
| `event.removeImpact(blockId)` | 清除应力消耗（归零） |
| `event.removeCapacity(blockId)` | 清除应力产出（归零） |

```js
// kubejs/server_scripts/stress_balance.js（支持 /reload！）
CreateEvents.stress(event => {
    event.setImpact('create:mechanical_mixer', 12.0)
    event.setCapacity('create:water_wheel', 48.0)
    event.setGeneratorRpm('create:water_wheel', 12, true)
})
```

---

## 3. 烈焰人燃烧室燃料 DataMap（`server_scripts`：`CreateEvents.blazeBurnerFuel`）

自动生成虚拟 NeoForge DataMap（`create:data_maps/item/blaze_burner_fuel_regular.json` 与 `blaze_burner_fuel_special.json`），支持 `/reload` 热重载！

| 方法 | 说明 |
| --- | --- |
| `event.addRegular(itemOrTag, burnTimeTicks)` | 新增普通加热燃料 |
| `event.addSuperheated(itemOrTag, burnTimeTicks)` | 新增超级加热燃料 |
| `event.removeRegular(itemOrTag)` | 移除指定普通燃料 |
| `event.removeSuperheated(itemOrTag)` | 移除指定超级加热燃料 |
| `event.replaceAllRegular(boolean)` | 为 `true` 时清空原版全部普通燃料列表 |
| `event.replaceAllSuperheated(boolean)` | 为 `true` 时清空原版全部超级加热燃料列表 |

```js
CreateEvents.blazeBurnerFuel(event => {
    event.addRegular('minecraft:stick', 400)
    event.addRegular('#minecraft:logs', 1600)
    event.addSuperheated('minecraft:blaze_rod', 3200)
    event.removeRegular('minecraft:coal')
})
```

---

## 4. 土豆加农炮弹药（`server_scripts`：`CreateEvents.potatoAmmo`）

自动生成 Create 6.0 `create/potato_projectile/type/<path>.json` 数据包注册表条目。

> **重载说明**：在 Minecraft 1.21.1 中，动态数据包注册表（`RegistryAccess`）在**重新进入存档 / 重启服务端**时生效，不随 `/reload` 动态增删。

| 构建器方法 | 默认值 | 说明 |
| --- | --- | --- |
| `.item(itemOrTag)` / `.items(list)` | — | 弹药物品 ID（列表）或单个 `#物品标签` |
| `.reloadTicks(ticks)` | `10` | 射击冷却（tick） |
| `.damage(damage)` | `1` | 基础弹丸伤害 |
| `.split(split)` | `1` | 单发霰弹分裂数 |
| `.knockback(knockback)` | `1.0` | 击退倍率 |
| `.drag(drag)` | `0.99` | 空气阻力系数 |
| `.velocityMultiplier(mult)` | `1.0` | 初速倍率 |
| `.gravityMultiplier(mult)` | `1.0` | 重力倍率 |
| `.soundPitch(pitch)` | `1.0` | 发射音高 |
| `.sticky(boolean)` | `false` | 是否黏附目标 |
| `.dropStack(itemId, count)` | 无 | 命中后掉落物品 |
| `.renderMode(mode)` | 默认 | `'billboard'`、`'tumble'`、`'toward_motion'`、`'stuck_to_entity'` |
| `.renderModeTowardMotion(offset, spin)` | — | 带角度偏移与旋转速度的 `create:toward_motion` 渲染 |
| `.preEntityHit(actionType, extraFields?)` | 无 | 命中实体前的 Create 动作 JSON |
| `.onEntityHit(actionType, extraFields?)` | 无 | 命中实体时的 Create 动作 JSON |
| `.onBlockHit(actionType, extraFields?)` | 无 | 命中方块时的 Create 动作 JSON |

```js
CreateEvents.potatoAmmo(event => {
    event.create('kubejs:amethyst_shard_ammo')
        .item('minecraft:amethyst_shard')
        .damage(9)
        .reloadTicks(12)
        .split(3)
        .knockback(1.2)
        .velocityMultiplier(1.35)
        .renderModeTowardMotion(45, 0.5)
        .onEntityHit('create:set_on_fire', { seconds: 4 })
})
```

---

## 5. 动力臂交互点（`startup_scripts`：`CreateEvents.armInteraction`）

让动力臂可以向任意第三方模组方块存入或取出物品。

```js
CreateEvents.armInteraction(event => {
    event.create('kubejs:custom_pedestal_arm')
        .priority(10)
        .block('minecraft:chiseled_bookshelf')
        .mode('both') // 'both' | 'deposit_only' | 'take_only' | 'insert_only' | 'extract_only'
        .interactionOffset(0.0, 0.25, 0.0)
        // 可选自定义谓词：
        // .predicate((level, pos, state) => true)
})
```

---

## 6. 动态结构移动规则与挂载行为（`startup_scripts`：`CreateEvents.contraptionBehaviour`）

直接对接 Create 的 `BlockMovementChecks`、`MovementBehaviour`、`MovingInteractionBehaviour` 与 `MountedDispenseBehavior`。

```js
CreateEvents.contraptionBehaviour(event => {
    // 1. 移动与黏附规则
    event.movementCheck(checks => {
        checks.preventMovement('minecraft:beacon')
        checks.allowMovement('minecraft:reinforced_deepslate')
        checks.makeSticky('minecraft:honeycomb_block')
        checks.makeBrittle('minecraft:tinted_glass')
        checks.makeNecessary('minecraft:lodestone')
        checks.makeNotSupportive('minecraft:scaffolding')
        checks.customMovable((state, level, pos) => true)
        checks.customAttached((state, level, pos, direction) => false)
    })

    // 2. 指定方块随动态结构运动时的生命周期回调
    event.movement('minecraft:bell', builder => {
        builder.onStartMoving(ctx => { /* 结构开始移动 */ })
        builder.onStopMoving(ctx => { /* 结构停止移动 */ })
        builder.onVisitNewPosition((ctx, pos) => { /* 方块移动到新坐标 */ })
    })

    // 3. 动态结构上的玩家右键交互与实体碰撞回调
    event.movingInteraction(
        'minecraft:note_block',
        (player, hand, contraption, localPos) => {
            return true // 返回 true 表示交互已处理
        },
        (entity, contraption, localPos) => {
            // 可选实体碰撞处理
        }
    )

    // 4. 挂载发射器的自定义物品发射行为
    event.mountedDispense('minecraft:snowball', (stack, context, pos) => {
        return stack
    })
})
```

---

## 7. 流体管道碰撞与溢出反应（`server_scripts`：`CreateEvents.pipeFluidFlow` / `pipeFluidSpill`）

桥接 Create 6.0 原生 `PipeCollisionEvent.Flow`（管道内双流体交汇）与 `PipeCollisionEvent.Spill`（流体从开口管道涌入世界流体）。

```js
// 管道内两种流体相遇
CreateEvents.pipeFluidFlow(event => {
    if (event.matches('minecraft:water', 'minecraft:lava')) {
        event.setResultBlock('minecraft:obsidian')
    }
})

// 管道流体溢出接触世界流体
CreateEvents.pipeFluidSpill(event => {
    if (event.matches('minecraft:water', 'create:chocolate')) {
        event.setResultBlock('minecraft:brown_terracotta')
    }
    // 或取消原版碰撞造石反应：
    // event.clearResult()
})
```

可用字段与方法：
- `pipeFluidFlow`：`level`、`pos`、`block`、`firstFluid`、`secondFluid`、`firstFluidId`、`secondFluidId`、`resultState`、`matches(fluidA, fluidB)`、`setResultBlock(blockId)`、`clearResult()`
- `pipeFluidSpill`：`level`、`pos`、`block`、`worldFluid`、`pipeFluid`、`worldFluidId`、`pipeFluidId`、`resultState`、`matches(worldFluidId, pipeFluidId)`、`setResultBlock(blockId)`、`clearResult()`

---

## 8. 显示链接源与目标（`startup_scripts`：`CreateEvents.displayLink`）

为自定义方块或方块实体接入 Create 显示链接（`DisplaySource` 数据源 / `DisplayTarget` 显示目标）。

```js
CreateEvents.displayLink(event => {
    event.createSource('kubejs:furnace_status')
        .forBlock('minecraft:furnace')
        .provideLines((context, stats) => {
            let state = context.getSourceBlockState()
            return [
                state.getValue(Java.loadClass('net.minecraft.world.level.block.AbstractFurnaceBlock').LIT)
                    ? '状态：燃烧中'
                    : '状态：空闲'
            ]
        })

    event.createTarget('kubejs:custom_sign_target')
        .forBlock('minecraft:jukebox')
        .dimensions(4, 32)
        .acceptLines((line, lines, context) => {
            // 处理收到的 MutableComponent 列表
        })
})
```

两个构建器均同时支持 `.forBlockEntity(blockEntityTypeId)`。

---

## 9. 蓝图大炮钩子（`startup_scripts`：`CreateEvents.schematic`）

控制蓝图与羽毛笔保存 NBT、计算建材需求以及打印方块状态时的过滤逻辑。

```js
CreateEvents.schematic(event => {
    // 清理蓝图中的不安全 NBT 字段
    event.safeNbt('minecraft:chest', (blockEntity, tag, registries) => {
        tag.remove('CustomUnsafeTag')
    })

    // 自定义方块 / 方块实体 / 实体的蓝图建材清单
    event.blockRequirement('minecraft:spawner', (state, blockEntity) => {
        return [Item.of('minecraft:iron_bars', 4)]
    })

    event.blockEntityRequirement('minecraft:beacon', (blockEntity, state) => {
        return [Item.of('minecraft:beacon')]
    })

    event.entityRequirement('minecraft:armor_stand', entity => {
        return [Item.of('minecraft:armor_stand')]
    })

    // 打印时过滤/修正方块状态
    event.stateFilter('minecraft:farmland', (blockEntity, state) => state)
})
```

---

## 10. 列车跨维度传送门轨道（`startup_scripts`：`CreateEvents.portalTrack`）

允许 Create 列车穿过其他模组添加的自定义维度传送门。

```js
CreateEvents.portalTrack(event => {
    // 适用于实现了 net.minecraft.world.level.block.Portal 接口的传送门方块
    event.addPortal('modid:custom_portal', 'minecraft:overworld', 'modid:custom_dimension')

    // 适用于自定义逻辑的非标准传送门方块
    event.addCustom('modid:special_gate', (serverLevel, inboundTrackFace) => {
        // 返回 PortalTrackProvider.Exit 或 null
        return null
    })
})
```
