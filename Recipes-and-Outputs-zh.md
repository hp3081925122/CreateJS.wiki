**语言：** [English](Recipes-and-Outputs) | **简体中文**

# 配方与概率输出

CreateJS 内置全部 **17 种 Create 6.0 配方 Schema**，彻底修复了旧版 `#tag` 物品标签被误判为流体输入的缺陷，新增简洁的概率输出简写语法，并在 `event.replaceOutput(...)` 替换产物时完整保留原概率与数据组件。

---

## 支持的配方类型（共 17 种）

所有配方均在 `ServerEvents.recipes(event => { ... })` 中通过 `event.recipes.create.<配方名>(...)` 注册：

| 方法名 | 参数签名 | 链式方法 / 说明 |
| --- | --- | --- |
| `basin` | `(results, ingredients, processingTime?)` | `.heated()`、`.superheated()`、`.processingTime(ticks)` |
| `compacting` | `(results, ingredients, processingTime?)` | `.heated()`、`.superheated()`、`.processingTime(ticks)` |
| `conversion` | `(results, ingredients, processingTime?)` | 神秘转化（用于 JEI / EMI 展示配方） |
| `crushing` | `(results, ingredients, processingTime?)` | 总是写出 `processing_time`（默认 `100` tick） |
| `cutting` | `(results, ingredients, processingTime?)` | 总是写出 `processing_time`（默认 `100` tick） |
| `deploying` | `(results, [基底物品, 手持物品], processingTime?)` | `.keepHeldItem()` |
| `emptying` | `(results, ingredients, processingTime?)` | 支持流体 + 物品输出 |
| `filling` | `(results, ingredients, processingTime?)` | 支持物品 + 流体输入 |
| `haunting` | `(results, ingredients, processingTime?)` | 鼓风机缠魂 |
| `item_application` | `(results, [目标方块物品, 手持物品], processingTime?)` | `.keepHeldItem()` |
| `mechanical_crafting` | `(result, pattern, keyMap)` | 继承有序合成 Schema；支持 `.acceptMirrored(boolean)`（默认 `true`） |
| `milling` | `(results, ingredients, processingTime?)` | 总是写出 `processing_time`（默认 `100` tick） |
| `mixing` | `(results, ingredients, processingTime?)` | `.heated()`、`.superheated()`、`.processingTime(ticks)` |
| `pressing` | `(results, ingredients, processingTime?)` | 动力辊压机 |
| `sandpaper_polishing` | `(results, ingredients, processingTime?)` | 砂纸打磨 |
| `sequenced_assembly` | `(results, ingredient, sequence, transitionalItem?, loops?)` | `.transitionalItem(item)`、`.loops(count)`（默认 `5`） |
| `splashing` | `(results, ingredients, processingTime?)` | 鼓风机洗涤 |

> **加热条件说明**：`.heated()` 设置 `heat_requirement` 为 `"heated"`（普通加热），`.superheated()` 设置为 `"superheated"`（超级加热），默认 `"none"`。

---

## 概率输出（`CreateItem` 与简写语法）

CreateJS 全局绑定了 `CreateItem` 及其别名 `CreateProcessingOutput`，并在所有 `create:processing_output` 输出位自动支持以下全部写法：

| 写法类型 | 示例 | 生效概率 |
| --- | --- | --- |
| 普通物品 / 带数量 | `'2x minecraft:iron_nugget'` | `1.0`（100%） |
| 百分比简写 | `'2x minecraft:iron_nugget @ 50%'` | `0.5` |
| 小数简写 | `'minecraft:diamond @ 0.25'` | `0.25` |
| `CreateItem.of(stack, chance)` | `CreateItem.of('minecraft:gold_nugget', 0.15)` | `0.15` |
| `CreateItem.chance(stack, chance)` | `CreateItem.chance('2x minecraft:coal', 0.3)` | `0.3` |
| 对象写法（含 `output`） | `{ output: '2x minecraft:flint', chance: '25%' }` | `0.25` |
| 对象写法（含 `id`） | `{ id: 'minecraft:clay_ball', count: 2, chance: 0.4 }` | `0.4` |

概率值会自动约束在 `[0.0, 1.0]` 区间内。

### `replaceOutput` 概率与组件保留

对已有 Create 配方（如 `create:crushing/gravel`）调用 `event.replaceOutput(...)` 时，`ProcessingOutputRecipeComponent` 会：
- 在新产物未指定概率时，**自动保留原产物的产出概率**；
- 在新产物显式传入 `CreateItem.of(...)` 或 `'物品 @ 50%'` 时，采用新概率并保留其 Data Components。

```js
ServerEvents.recipes(event => {
    // 将砂砾粉碎产物中的燧石替换为石英，同时保留原来的 12% 产出概率
    event.replaceOutput(
        { id: 'create:crushing/gravel' },
        'minecraft:flint',
        'minecraft:quartz'
    )
})
```

---

## 流体输入与 `#tag` 修复（`CreateFluid`）

在旧版 `KubeJS Create` 中，`deploying`、`mixing`、`filling` 等配方若直接写物品标签（例如 `'#c:plates/iron'`），会被 `EitherRecipeComponent` 的左侧流体分支抢占并包装为流体标签，引发 `Recipe has more fluid inputs than supported` 报错。

CreateJS 通过 `CreateSizedFluidIngredientComponent` 彻底修复了这一问题：
- **裸 `#tag` 字符串**（如 `'#c:plates/iron'`）**一律按物品标签解析**，绝不会被流体分支误判。
- **流体输入**支持以下任意明确写法：

| 写法 | 示例 |
| --- | --- |
| `CreateFluid.of(fluidId, amount)` | `CreateFluid.of('minecraft:water', 250)` |
| `CreateFluid.of(FluidStack)` | `CreateFluid.of(Fluid.of('minecraft:lava', 500))` |
| `CreateFluid.tag(tagId, amount)` | `CreateFluid.tag('#c:water', 250)` 或 `CreateFluid.tag('c:water', 250)` |
| `CreateFluid.tagIngredient(tagId)` | `CreateFluid.tagIngredient('#c:milk')`（默认 `1000` mB） |
| 显式 `fluid:` 前缀字符串 | `'250x fluid:minecraft:water'`、`'500x fluid:#c:water'`、`'fluid:minecraft:lava'` |
| 兼容旧版流体对象 / JSON | `{ fluid: 'minecraft:water', amount: 250 }` 或 `{ fluidTag: 'c:water', amount: 250 }` |
| KubeJS 原生 `Fluid.of(...)` | `Fluid.of('minecraft:water', 250)` |

> **建议**：虽然仅存在于流体注册表（不与物品重名）的裸流体 ID 也能识别，但仍推荐统一使用 `CreateFluid.of(...)`、`CreateFluid.tag(...)` 或 `'250x fluid:...'` 以保证可读性与无歧义。

---

## 完整配方示例

### 粉碎、磨制、切割、辊压、打磨与鼓风机配方

```js
ServerEvents.recipes(event => {
    event.recipes.create.crushing(
        ['minecraft:diamond', '2x minecraft:coal @ 35%'],
        'minecraft:coal_block'
    ).processingTime(300)

    event.recipes.create.milling(
        ['3x minecraft:bone_meal', 'minecraft:bone_meal @ 50%'],
        'minecraft:bone'
    ).processingTime(80)

    event.recipes.create.cutting('6x minecraft:oak_slab', 'minecraft:oak_planks')
        .processingTime(50)

    event.recipes.create.pressing('create:iron_sheet', '#c:ingots/iron')
    event.recipes.create.sandpaper_polishing('create:polished_rose_quartz', 'create:rose_quartz')
    event.recipes.create.splashing(['minecraft:clay_ball', 'minecraft:gold_nugget @ 12%'], 'minecraft:sand')
    event.recipes.create.haunting('minecraft:soul_lantern', 'minecraft:lantern')
})
```

### 搅拌、塑形、注液与分液

```js
ServerEvents.recipes(event => {
    event.recipes.create.mixing(
        [Fluid.of('create:chocolate', 250)],
        ['minecraft:sugar', 'minecraft:cocoa_beans', CreateFluid.tag('c:milk', 250)]
    ).heated()

    event.recipes.create.compacting(
        'minecraft:blaze_rod',
        ['4x minecraft:blaze_powder', CreateFluid.of('minecraft:lava', 100)]
    ).superheated()

    event.recipes.create.filling(
        'minecraft:wet_sponge',
        ['minecraft:sponge', '1000x fluid:minecraft:water']
    )

    event.recipes.create.emptying(
        ['minecraft:sponge', Fluid.of('minecraft:water', 1000)],
        'minecraft:wet_sponge'
    )
})
```

### 机械手装配与手动应用

```js
ServerEvents.recipes(event => {
    // 索引 0 为基底物品，索引 1 为机械手手持物品
    event.recipes.create.deploying(
        'minecraft:gilded_blackstone',
        ['minecraft:blackstone', '#c:nuggets/gold']
    )

    // 不消耗手持工具/物品
    event.recipes.create.deploying(
        'minecraft:chiseled_stone_bricks',
        ['minecraft:stone_bricks', 'minecraft:iron_axe']
    ).keepHeldItem()

    event.recipes.create.item_application(
        'create:andesite_casing',
        ['#minecraft:logs', 'create:andesite_alloy']
    )
})
```

### 动力合成器

```js
ServerEvents.recipes(event => {
    event.recipes.create.mechanical_crafting('minecraft:beacon', [
        'GGGGG',
        'G N G',
        'GNSNG',
        'G N G',
        'OOOOO'
    ], {
        G: 'minecraft:glass',
        N: 'minecraft:nether_star',
        S: 'create:precision_mechanism',
        O: 'minecraft:obsidian'
    }).acceptMirrored(false)
})
```

### 序列组装

```js
ServerEvents.recipes(event => {
    const inter = 'kubejs:incomplete_core'

    event.recipes.create.sequenced_assembly(
        [
            'minecraft:nether_star @ 80%',
            'create:precision_mechanism @ 20%'
        ],
        'create:brass_sheet',
        [
            event.recipes.create.deploying(inter, [inter, '#c:gems/diamond']),
            event.recipes.create.filling(inter, [inter, CreateFluid.of('minecraft:lava', 100)]),
            event.recipes.create.pressing(inter, inter)
        ]
    ).transitionalItem(inter).loops(3)
})
```
