**语言：** [English](Reference-and-FAQ) | **简体中文**

# 事件总表与常见问题

## `CreateEvents` 全量事件阶段总表

| 事件名称 | 脚本目录 | 是否支持热重载 | 是否可取消 | 分类 |
| --- | --- | --- | --- | --- |
| `CreateEvents.boilerHeatHandler` | `startup_scripts` | 需重启 | 否 | 原版兼容 |
| `CreateEvents.pipeFluidEffect` | `startup_scripts` | 需重启（标签自动刷新） | 否 | 原版兼容 |
| `CreateEvents.spoutHandler` | `startup_scripts` | 需重启 | 否 | 原版兼容 |
| `CreateEvents.fanProcessing` | `startup_scripts` | 需重启 | 否 | Create 6.0 注册表 |
| `CreateEvents.fanProcessingRules` | `server_scripts` | 支持（`/reload`） | 否 | Create 6.0 规则 |
| `CreateEvents.stress` | `startup_scripts` 或 `server_scripts` | 支持（写在 `server_scripts` 时） | 否 | Create 6.0 应力 |
| `CreateEvents.blazeBurnerFuel` | `server_scripts` | 支持（`/reload`） | 否 | NeoForge DataMap |
| `CreateEvents.potatoAmmo` | `server_scripts` | 重进存档 / 重启服务端生效 | 否 | 数据包注册表 |
| `CreateEvents.armInteraction` | `startup_scripts` | 需重启 | 否 | Create 6.0 注册表 |
| `CreateEvents.contraptionBehaviour` | `startup_scripts` | 需重启 | 否 | Create 6.0 行为 |
| `CreateEvents.pipeFluidFlow` | `server_scripts` | 支持（`/reload`） | 可用 `clearResult()` 清空 | 运行时流体事件 |
| `CreateEvents.pipeFluidSpill` | `server_scripts` | 支持（`/reload`） | 可用 `clearResult()` 清空 | 运行时流体事件 |
| `CreateEvents.displayLink` | `startup_scripts` | 需重启 | 否 | Create 6.0 注册表 |
| `CreateEvents.schematic` | `startup_scripts` | 需重启 | 否 | Create 6.0 钩子 |
| `CreateEvents.portalTrack` | `startup_scripts` | 需重启 | 否 | Create 6.0 注册表 |
| `CreateEvents.unpackingHandler` | `startup_scripts` | 需重启 | 否 | 物流注册表 |
| `CreateEvents.inventoryIdentifier` | `startup_scripts` | 需重启 | 否 | 物流注册表 |
| `CreateEvents.itemAttribute` | `startup_scripts` | 需重启 | 否 | 物流注册表 |
| `CreateEvents.packagerSend` | `server_scripts` | 支持（`/reload`） | **是** | 物流运行时 |
| `CreateEvents.packagerUnpack` | `server_scripts` | 支持（`/reload`） | **是** | 物流运行时 |
| `CreateEvents.frogportTransfer` | `server_scripts` | 支持（`/reload`） | 否 | 物流运行时 |
| `CreateEvents.trackGraphMerge` | `server_scripts` | 支持（`/reload`） | 否 | 列车运行时 |
| `CreateEvents.trainArrive` | `server_scripts` | 支持（`/reload`） | 否 | 列车运行时 |
| `CreateEvents.trainDepart` | `server_scripts` | 支持（`/reload`） | 否 | 列车运行时 |
| `CreateEvents.trainDerail` | `server_scripts` | 支持（`/reload`） | 否 | 列车运行时 |
| `CreateEvents.basinRecipeComplete` | `server_scripts` | 支持（`/reload`） | **是**（`event.before`） | 机器运行时 |
| `CreateEvents.deployerActivate` | `server_scripts` | 支持（`/reload`） | **是** | 机器运行时 |
| `CreateEvents.spoutFill` | `server_scripts` | 支持（`/reload`） | **是** | 机器运行时 |
| `CreateEvents.contraptionAssemble` | `server_scripts` | 支持（`/reload`） | **是**（支持 `cancelReason`） | 动态结构运行时 |
| `CreateEvents.contraptionDisassemble` | `server_scripts` | 支持（`/reload`） | 否 | 动态结构运行时 |
| `CreateEvents.tooltip` | `client_scripts` | 支持（客户端重载） | 否 | 客户端界面 |
| `CreateEvents.goggleTooltip` | `client_scripts` | 支持（客户端重载） | 否 | 客户端界面 |

---

## 全局绑定与物品构建器汇总

- **全局绑定对象**：`CreateItem`、`CreateProcessingOutput`（别名）、`CreateFluid`、`CreateLogistics`、`CreateRailways`
- **物品构建器（`StartupEvents.registry('item', ...)`）**：`create:sequenced_assembly`、`create:sandpaper`、`create:package`
- **配方组件**：`create:processing_output`、`create:sized_fluid_ingredient`、`create:heat_condition`

---

## 常见问题（FAQ）

### 为什么启动时报错 `Conflict detected: legacy mod 'kubejs_create'`？
CreateJS 完整替代了已停更的旧版 `KubeJS Create`（`kubejs_create`），并复用相同的 `CreateEvents` 命名空间、配方 Schema 与物品构建器。请从 `mods/` 文件夹移除旧版 `kubejs_create` 后重新启动。

### 为什么修改 `CreateEvents.potatoAmmo` 后执行 `/reload` 没有立刻生效？
在 Minecraft 1.21.1 中，Create 的 `potato_projectile/type` 属于动态数据包注册表（`RegistryAccess`），原版仅在重新载入世界或重启服务端时重建。而 `CreateEvents.stress`、`CreateEvents.blazeBurnerFuel`、`CreateEvents.fanProcessingRules` 以及各类配方均支持 `/reload` 即时生效。

### 为什么在 `server_scripts` 里不能给 `global` 赋值？
这是 KubeJS 7 的既有机制：`server_scripts` 阶段不允许直接写入 `global`。如需在服务端脚本中共享状态或计数器，请改用 `server.persistentData` 或脚本模块内局部变量。

### 没用到的运行时事件会影响服务器 TPS 吗？
不会。CreateJS 的所有运行时 Mixin 钩子均在入口处优先检测 `CreateEvents.<事件>.hasListeners()`，未监听时立即短路返回、不分配任何事件对象；且全模组零每 tick 轮询事件。

### CreateJS 使用什么开源协议？
CreateJS 采用 **MIT 协议** 开源，允许自由加入整合包、二次开发与贡献代码，详见 [LICENSE](https://github.com/hp3081925122/CreateJS/blob/1.21.1-neoforge/LICENSE)。
