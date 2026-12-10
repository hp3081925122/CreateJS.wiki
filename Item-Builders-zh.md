**语言：** [English](Item-Builders) | **简体中文**

# 自定义物品构建器

CreateJS 在 `StartupEvents.registry('item', ...)` 中注册了三种原生 Create 物品构建器。  
所有物品注册脚本均需放在 **`kubejs/startup_scripts/`** 目录中。

---

## 1. 序列组装半成品（`create:sequenced_assembly`）

创建原生 Create `SequencedAssemblyItem`，可在序列组装配方中自动渲染组装进度条与步骤提示。

```js
StartupEvents.registry('item', event => {
    event.create('kubejs:incomplete_reactor_core', 'create:sequenced_assembly')
        .displayName('未完成的反应堆核心')
})
```

---

## 2. 自定义砂纸（`create:sandpaper`）

创建原生 Create `SandPaperItem`，具备以下特性：
- 自动附加 `create:sandpaper` 物品标签。
- 支持通过 **`.maxDamage(int)`** 自定义最大耐久（已正确覆盖原版 `SandPaperItem` 硬编码的 8 点耐久限制）。
- 默认复用 Create 原版砂纸的按住 Shift 说明（可通过 `.referVanillaTooltip(boolean)` 关闭）。

### 可用方法

| 方法 | 默认值 | 说明 |
| --- | --- | --- |
| `.maxDamage(durability)` | `8`（原版默认） | 覆盖砂纸的最大耐久值 |
| `.referVanillaTooltip(boolean)` | `true` | 是否复用原版砂纸的 Create 说明文本键 |

### 示例

```js
StartupEvents.registry('item', event => {
    event.create('kubejs:diamond_sandpaper', 'create:sandpaper')
        .displayName('钻石砂纸')
        .maxDamage(128)
        .referVanillaTooltip(true)
})
```

---

## 3. 自定义物流包裹（`create:package`）

创建原生 Create 6.0 `PackageItem`，完整支持打包机、链式传动带、青蛙港、库存网络运输与右键拆包。

### 可用方法

| 方法 | 默认值 | 说明 |
| --- | --- | --- |
| `.styleType(string)` | 物品路径（`id.getPath()`） | `PackageStyles.PackageStyle` 样式类型标识 |
| `.dimensions(width, height)` | `12, 10`（最小 `4`） | 包裹尺寸（像素） |
| `.riggingOffset(float)` | `21.0` | 悬挂在链式传动带或青蛙港时的挂钩垂直偏移 |
| `.rare(boolean)` | `false` | 是否归入稀有包裹样式池 |
| `.useOwnTranslationKey(boolean)` | `true` | 为 `true` 时使用自身语言键 `item.<命名空间>.<路径>`，否则沿用原版纸箱通用语言键 |

> 最大堆叠数自动设为 `1`。

### 示例

```js
StartupEvents.registry('item', event => {
    event.create('kubejs:reinforced_crate', 'create:package')
        .displayName('强化物流箱')
        .styleType('reinforced_crate')
        .dimensions(12, 12)
        .riggingOffset(21)
        .rare(false)
        .useOwnTranslationKey(true)
})
```

在 `server_scripts` 中可通过 `CreateLogistics.createPackage(items, address, 'kubejs:reinforced_crate')` 直接以自定义包裹类型打包物品，详见 [物流、列车与机器离散事件](Logistics-Railways-and-Machines-zh)。
