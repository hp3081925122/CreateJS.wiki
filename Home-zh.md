**语言：** [English](Home) | **简体中文**

# CreateJS 文档（Wiki）

**CreateJS** 是面向 **Minecraft 1.21.1 NeoForge + Create 6.0 + KubeJS 7** 的现代全功能整合包开发附属模组。  
本模组从零构建以完整替代已停更的旧版 `KubeJS Create`（`kubejs_create`），在保持原有脚本语法兼容的同时，修复了历史配方解析缺陷，并全面开放 Create 6.0 的官方注册表、DataMap、高级物流、列车网络、机器离散事件与客户端提示扩展能力。

---

## 环境依赖

| 依赖项 | 版本要求 |
| --- | --- |
| Minecraft | `1.21.1` |
| NeoForge | `21.1+` |
| Create | `6.0+` |
| KubeJS | `2101.7+` |

> **冲突保护提示**：CreateJS 完整替代旧版 `kubejs_create`，请勿同时安装两者。若同时存在，CreateJS 会在加载阶段主动检测并抛出明确的中英文报错提示。

---

## 文档导航

| 文档页面 | 内容简介 |
| --- | --- |
| [配方与概率输出](Recipes-and-Outputs-zh) | 全部 17 种 Create 6.0 配方 Schema、`#tag` 物品/流体判别修复、`CreateItem` 与 `@ 50%` 概率简写、`CreateFluid`、`replaceOutput` 概率保留、序列组装与动力合成 |
| [自定义物品构建器](Item-Builders-zh) | `create:sequenced_assembly`、`create:sandpaper`（支持自定义最大耐久）、`create:package`（Create 6.0 自定义包裹） |
| [原版兼容启动期事件](Classic-Events-zh) | 兼容旧版脚本的三大启动期事件：`boilerHeatHandler`、`pipeFluidEffect`、`spoutHandler` |
| [Create 6.0 官方扩展点](Create-6-Extensions-zh) | 自定义鼓风机加工类型与热重载规则、热重载方块应力 `stress`、烈焰人燃烧室燃料 DataMap、土豆炮弹药、动力臂交互、动态结构行为、流体管道碰撞反应、显示链接、蓝图大炮与列车传送门轨道 |
| [物流、列车与机器离散事件](Logistics-Railways-and-Machines-zh) | `CreateLogistics` 与 `CreateRailways` 全局绑定、拆包/容器识别/过滤器属性注册，以及打包机、青蛙港、列车、轨道图、工作盆、机械手、注液器与动态结构装拆离散事件 |
| [客户端 Tooltip、护目镜与 ProbeJS](Client-Tooltips-and-Goggles-zh) | 支持热重载的 Create 调色板物品说明（`CreateEvents.tooltip`）、工程师护目镜悬停面板（`CreateEvents.goggleTooltip`）与内置 `createjs.d.ts` |
| [事件总表与常见问题](Reference-and-FAQ-zh) | 全部事件所属脚本阶段、是否支持 `/reload`、是否可取消汇总表、KubeJS 7 注意事项、DataComponentType 自动注册与 MIT 协议 |

---

## 快速开始

### 1. 添加配方（`kubejs/server_scripts/create_recipes.js`）

```js
ServerEvents.recipes(event => {
    // 粉碎轮配方：同时支持概率简写（'物品 @ 50%'）与 CreateItem.of
    event.recipes.create.crushing(
        [
            'minecraft:iron_ingot',
            '2x minecraft:iron_nugget @ 50%',
            CreateItem.of('minecraft:redstone', 0.25)
        ],
        'minecraft:raw_iron'
    ).processingTime(200)

    // 搅拌配方：物品标签 + 显式流体输入 + 加热要求
    event.recipes.create.mixing(
        '2x create:brass_ingot',
        ['#c:ingots/copper', '#c:ingots/zinc', CreateFluid.of('minecraft:lava', 100)]
    ).heated()

    // 机械手装配：直接使用物品标签（已修复旧版误判为流体输入的问题）
    event.recipes.create.deploying(
        'create:electron_tube',
        ['#c:plates/iron', 'create:polished_rose_quartz']
    )
})
```

### 2. 注册自定义物品（`kubejs/startup_scripts/create_items.js`）

```js
StartupEvents.registry('item', event => {
    event.create('kubejs:incomplete_core', 'create:sequenced_assembly')

    event.create('kubejs:diamond_sandpaper', 'create:sandpaper')
        .maxDamage(128)

    event.create('kubejs:reinforced_package', 'create:package')
        .dimensions(12, 12)
        .rare(false)
})
```

### 3. 动态调整应力与烈焰人燃料（`kubejs/server_scripts/create_balance.js`）

```js
// 支持 /reload 热重载！
CreateEvents.stress(event => {
    event.setImpact('create:mechanical_mixer', 8.0)
    event.setCapacity('create:water_wheel', 64.0)
})

// 自动生成 NeoForge DataMap，支持 /reload 热重载！
CreateEvents.blazeBurnerFuel(event => {
    event.addRegular('minecraft:blaze_powder', 1200)
    event.addSuperheated('minecraft:nether_star', 24000)
})
```

---

## 从旧版 `KubeJS Create` 迁移

1. 从 `mods/` 文件夹移除旧版 `kubejs_create` JAR，放入 **CreateJS**。
2. 原有 `event.recipes.create.*`、`CreateItem.of(...)`、`CreateEvents.boilerHeatHandler`、`CreateEvents.pipeFluidEffect`、`CreateEvents.spoutHandler`、`create:sequenced_assembly` 和 `create:sandpaper` 脚本可直接沿用。
3. 过去在 `deploying` / `mixing` / `filling` 中因 `#物品标签` 被误判为流体而做的绕路写法，现在可以直接写 `'#c:plates/iron'`；流体标签请显式使用 `CreateFluid.tag('#c:water', 250)` 或 `'250x fluid:#c:water'`。
4. 所有新增事件均统一挂在 `CreateEvents` 命名空间下，并自动按脚本目录（`startup_scripts` / `server_scripts` / `client_scripts`）区分阶段。

---

## 开源协议

CreateJS 采用 [MIT 协议](https://github.com/hp3081925122/CreateJS/blob/1.21.1-neoforge/LICENSE) 开源。
