**语言：** [English](Classic-Events) | **简体中文**

# 原版兼容启动期事件

以下三大启动期事件完整兼容旧版 `KubeJS Create` 脚本写法，并补充了更简洁的 Create 6.0 快捷方法。  
全部位于 **`kubejs/startup_scripts/`** 目录。

---

## 1. 锅炉热源注册（`CreateEvents.boilerHeatHandler`）

为 Create 蒸汽引擎锅炉下方的热源方块注册自定义热量值。

### 常量与方法

| 成员 | 说明 |
| --- | --- |
| `event.PASSIVE_HEAT` | 被动热源常量（`0`，等效于营火 / 未点燃烈焰人燃烧室） |
| `event.NO_HEAT` | 无热量常量（`-1`） |
| `event.add(block, block => heat)` | 按方块 ID 注册动态热量回调（安全覆盖已有注册） |
| `event.addAdvanced(predicate, block => heat)` | 按 `BlockStatePredicate` 注册动态热量回调 |
| `event.addPassive(block)` | 快捷注册恒定被动热源（`PASSIVE_HEAT`） |
| `event.addConstant(block, heat)` | 快捷注册恒定热量等级（如 `1` = 普通加热，`2` = 超级加热） |

### 示例

```js
CreateEvents.boilerHeatHandler(event => {
    // 岩浆块作为被动热源
    event.addPassive('minecraft:magma_block')

    // 信标提供恒定 2 级热量
    event.addConstant('minecraft:beacon', 2)

    // 根据方块状态动态返回热量
    event.add('minecraft:furnace', block => {
        return block.properties.lit == 'true' ? 1 : event.NO_HEAT
    })

    // 使用标签或方块状态谓词批量匹配
    event.addAdvanced('#minecraft:campfires', block => {
        return block.properties.lit == 'true' ? event.PASSIVE_HEAT : event.NO_HEAT
    })
})
```

---

## 2. 开口流体管道效果（`CreateEvents.pipeFluidEffect`）

当开口流体管道向世界喷出特定流体时触发自定义效果。直接基于 Create 6.0 官方 `OpenPipeEffectHandler.REGISTRY`（零 Mixin，自动响应标签重载）。

### 方法

| 方法 | 说明 |
| --- | --- |
| `event.add(fluidIngredient, (level, area, fluid) => void)` | 按流体或 `FluidIngredient` 注册效果 |
| `event.addTag(tagId, (level, area, fluid) => void)` | 按流体标签注册效果（支持 `'#c:water'` 或 `'c:water'`） |

回调参数：
- `level`：`Level`
- `area`：`AABB`（流体喷洒影响范围包围盒）
- `fluid`：`FluidStack`

### 示例

```js
CreateEvents.pipeFluidEffect(event => {
    event.addTag('#c:milk', (level, area, fluid) => {
        if (level.clientSide) return
        level.getEntitiesOfClass(Java.loadClass('net.minecraft.world.entity.LivingEntity'), area).forEach(entity => {
            entity.removeAllEffects()
        })
    })
})
```

---

## 3. 注液器自定义方块填充（`CreateEvents.spoutHandler`）

让 Create 注液器能够直接对正下方的任意世界方块或方块实体执行自定义灌注操作。

### 方法

| 方法 | 说明 |
| --- | --- |
| `event.add(id, blockStatePredicate, (block, fluid, simulate) => consumedMb)` | 按方块 / `BlockStatePredicate` 注册注液处理 |
| `event.addByBlockEntity(blockEntityTypeId, (block, fluid, simulate) => consumedMb)` | 按方块实体类型 ID 注册注液处理 |

回调参数：
- `block`：注液器正下方的 KubeJS `LevelBlock`
- `fluid`：注液器内当前可用的 `FluidStack`
- `simulate`：`boolean` —— **`true`** 表示 Create 正在预检能否灌注，**`false`** 表示正式执行灌注
- **返回值**：`number`（本次消耗的流体量 mB；不匹配则返回 `0`）

> **重要提醒**：务必判断 `simulate`，只有在 `!simulate` 时才修改世界方块或容器内容。

### 示例

```js
CreateEvents.spoutHandler(event => {
    // 向干海绵灌注 1000 mB 水，使其变为湿海绵
    event.add('kubejs:wet_sponge_fill', 'minecraft:sponge', (block, fluid, simulate) => {
        if (fluid.id !== 'minecraft:water' || fluid.amount < 1000) {
            return 0
        }
        if (!simulate) {
            block.set('minecraft:wet_sponge')
        }
        return 1000
    })
})
```
