**语言：** [English](Client-Tooltips-and-Goggles) | **简体中文**

# 客户端 Tooltip、护目镜与 ProbeJS

所有客户端 UI 事件均写在 **`kubejs/client_scripts/`** 中，完整支持**客户端脚本热重载**（如 `/kubejs reload client_scripts` 或 `F3 + T`）。重载前 CreateJS 会自动还原先前覆盖的原始提示。

---

## 1. Create 调色板物品提示（`CreateEvents.tooltip`）

为任意物品（原版物品、第三方模组物品或 KubeJS 自定义物品）附加 Create 原生“按住 Shift 查看简介/条件/行为”风格提示，或挂载动态修改回调。

### 方法

| 方法 | 说明 |
| --- | --- |
| `event.describe(itemId, palette?)` | 使用物品自身语言键（`item.<命名空间>.<路径>.tooltip.*`）挂载 Create `ItemDescription` |
| `event.useKey(itemId, translationKey, palette?)` | 使用自定义语言键前缀挂载 Create `ItemDescription` |
| `event.referKey(itemId, targetItemId, palette?)` | 复用另一个物品的 Create 说明文本 |
| `event.modify(itemId, (stack, lines, flag) => void)` | 动态追加或修改物品 Tooltip 文本行 |

### 内置调色板名称

默认值为 `'standard'`，支持以下全部 12 种调色板：

`'standard'`、`'blue'`、`'green'`、`'yellow'`、`'red'`、`'purple'`、`'gray'`、`'all_gray'`、`'gray_and_blue'`、`'gray_and_white'`、`'gray_and_gold'`、`'gray_and_red'`

### 示例

```js
// kubejs/client_scripts/create_tooltips.js
CreateEvents.tooltip(event => {
    // 使用物品自身语言键 + Create 蓝色调色板
    event.describe('kubejs:reinforced_crate', 'blue')

    // 指定自定义语言键前缀
    event.useKey('minecraft:lodestone', 'tooltip.kubejs.magnetic_core', 'gray_and_gold')

    // 复用原版 Create 物品的说明文本
    event.referKey('kubejs:diamond_sandpaper', 'create:sand_paper', 'standard')

    // 动态追加自定义提示行
    event.modify('minecraft:compass', (stack, lines, flag) => {
        lines.add(Text.aqua('已针对机械动力列车网络校准'))
    })
})
```

### `describe` / `useKey` 语言文件写法

在 `kubejs/assets/<命名空间>/lang/zh_cn.json`（或 `en_us.json`）中按 Create/Ponder 规范编写翻译键（下划线 `_词组_` 会按调色板高亮）：

```json
{
  "item.kubejs.reinforced_crate.tooltip.summary": "适用于_高吞吐量_工厂产线的_重型_物流包裹。",
  "item.kubejs.reinforced_crate.tooltip.condition1": "右键使用时",
  "item.kubejs.reinforced_crate.tooltip.behaviour1": "将内部存储的全部物品拆包放出。"
}
```

---

## 2. 工程师护目镜悬停面板（`CreateEvents.goggleTooltip`）

为**任意原版或模组方块 / 方块实体**附加 Create 原生样式的工程师护目镜悬停信息面板。

### 注册方法

| 方法 | 是否要求佩戴护目镜 | 目标类型 |
| --- | --- | --- |
| `event.forBlock(blockId, ctx => void)` | 是（佩戴工程师护目镜时显示） | 方块 ID |
| `event.forBlockAlways(blockId, ctx => void)` | 否（注视时始终显示） | 方块 ID |
| `event.forBlockEntity(blockEntityTypeId, ctx => void)` | 是（佩戴工程师护目镜时显示） | `BlockEntityType` ID |
| `event.forBlockEntityAlways(blockEntityTypeId, ctx => void)` | 否（注视时始终显示） | `BlockEntityType` ID |

### `GoggleContext`（`ctx`）成员

| 成员 | 类型 / 签名 | 说明 |
| --- | --- | --- |
| `ctx.level` | `Level` | 客户端世界 |
| `ctx.pos` | `BlockPos` | 当前注视方块坐标 |
| `ctx.state` | `BlockState` | 当前注视方块状态 |
| `ctx.blockEntity` | `BlockEntity \| null` | 方块实体（如有） |
| `ctx.blockEntityData` | `CompoundTag` | 方块实体 NBT 快照（`saveWithoutMetadata`） |
| `ctx.wearingGoggles` | `boolean` | 玩家是否佩戴了工程师护目镜 |
| `ctx.sneaking` | `boolean` | 玩家是否处于潜行状态 |
| `ctx.lines` | `List<Component>` | 原始悬停面板文本行列表 |
| `ctx.blankLine()` | `void` | 插入空分隔行 |
| `ctx.header(title)` | `void` | 添加带缩进的白色标题行 |
| `ctx.headerKey(key)` | `void` | 添加带缩进的白色翻译键标题行 |
| `ctx.line(text)` | `void` | 添加带缩进的自定义文本行 |
| `ctx.lineKey(key, ...args)` | `void` | 添加带缩进的灰色翻译键文本行 |
| `ctx.stat(labelKey, value)` | `void` | 添加灰色标签 + 青色数值的状态行 |

### 示例

```js
// kubejs/client_scripts/create_goggles.js
CreateEvents.goggleTooltip(event => {
    event.forBlock('minecraft:furnace', ctx => {
        ctx.header(Text.literal('熔炉状态监控'))
        let lit = ctx.state.getValue(Java.loadClass('net.minecraft.world.level.block.AbstractFurnaceBlock').LIT)
        ctx.stat('运行状态：', lit ? '燃烧中' : '空闲')
        if (ctx.sneaking) {
            ctx.line(Text.gray(`坐标：${ctx.pos.x}, ${ctx.pos.y}, ${ctx.pos.z}`))
        }
    })
})
```

---

## 3. ProbeJS 与 IDE 智能补全

CreateJS 开箱即提供完整的开发辅助体验：
- 内置 `docs/createjs.d.ts` 并通过 `probejs.documents.txt` 自动挂载，安装 ProbeJS 后即可自动获得 `CreateEvents`、`CreateItem`、`CreateFluid`、`CreateLogistics`、`CreateRailways` 与全部构建器的 TypeScript 类型提示。
- 自动将 Create 6.0 全部公开的 `AllDataComponents` 注册到 KubeJS `DataComponentTypeInfoRegistry`，方便编写与补全物品组件。
- 编译开启 `-parameters`，导出类型时保留清晰可读的 Java 参数名。
