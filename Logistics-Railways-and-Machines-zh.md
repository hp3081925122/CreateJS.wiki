**语言：** [English](Logistics-Railways-and-Machines) | **简体中文**

# 物流、列车与机器离散事件

CreateJS 完整开放了 Create 6.0 高级物流与列车网络接口，并提供一组**零每 tick 轮询的离散运行时事件**（所有 Mixin 钩子在无监听脚本时立即短路，零额外性能开销）。

---

## 1. 全局脚本工具对象

### `CreateLogistics`

用于检测包裹、构造带地址包裹、匹配通配地址、查询库存网络存量以及发起网络广播请求：

| 方法 | 返回值 | 说明 |
| --- | --- | --- |
| `CreateLogistics.isPackage(stack)` | `boolean` | 判断物品是否为 Create `PackageItem` |
| `CreateLogistics.createPackage(items, address?, packageItemId?)` | `ItemStack` | 将物品打包为包裹（可指定自定义 `create:package` 物品 ID） |
| `CreateLogistics.getPackageContents(box)` | `ItemStack[]` | 读取包裹内的非空物品列表 |
| `CreateLogistics.getPackageAddress(box)` | `string` | 读取包裹路由地址 |
| `CreateLogistics.setPackageAddress(box, address)` | `ItemStack` | 修改包裹地址并返回该包裹 |
| `CreateLogistics.clearPackageAddress(box)` | `ItemStack` | 清空包裹地址 |
| `CreateLogistics.matchAddress(boxAddress, pattern)` | `boolean` | 使用 Create 通配符语法比对地址字符串 |
| `CreateLogistics.matchPackageAddress(box, pattern)` | `boolean` | 比对包裹地址是否符合通配模式 |
| `CreateLogistics.getAllNetworkIds()` | `string[]` | 获取所有活跃库存网络 UUID 列表 |
| `CreateLogistics.getNetwork(networkUuid)` | `LogisticsNetwork \| null` | 获取原始 `LogisticsNetwork` 对象 |
| `CreateLogistics.getNetworkStock(networkUuid, stack)` | `number` | 查询某物品在指定库存网络中的总存量 |
| `CreateLogistics.getNetworkSummary(networkUuid, accurate?)` | `Array<{ item, count }>` | 汇总库存网络内全部物品与数量 |
| `CreateLogistics.broadcastRequest(networkUuid, items, address)` | `boolean` | 向库存网络广播发送包裹请求至 `address` |

```js
// 示例：打包物品并校验地址通配符
let pkg = CreateLogistics.createPackage([Item.of('minecraft:iron_ingot', 16)], 'factory/smeltery')
if (CreateLogistics.matchPackageAddress(pkg, 'factory/*')) {
    console.log('包裹内容：', CreateLogistics.getPackageContents(pkg))
}
```

### `CreateRailways`

用于在脚本中全局查询并操作列车与车站：

| 方法 | 返回值 | 说明 |
| --- | --- | --- |
| `CreateRailways.getTrains()` | `TrainJS[]` | 获取所有列车 |
| `CreateRailways.getTrain(uuid)` | `TrainJS \| null` | 按 UUID 查找列车 |
| `CreateRailways.findTrainsByName(name)` | `TrainJS[]` | 按名称查找列车（忽略大小写） |
| `CreateRailways.getStations()` | `StationJS[]` | 获取所有 `GlobalStation` 车站 |
| `CreateRailways.findStation(name)` | `StationJS \| null` | 按名称查找车站 |

**`TrainJS` 成员**：`id`、`name`（可读可写）、`speed`、`derailed`、`invalid`、`fuelTicks`、`carriageCount`、`currentStationName`、`paused`（可读可写）、`addFuel(ticks)`、`honk()`、`getRaw()`。

**`StationJS` 成员**：`id`、`name`、`pos`、`dimension`、`assembling`、`presentTrain`、`imminentTrain`、`getRaw()`。

---

## 2. 物流官方扩展点注册（`startup_scripts`）

### A. 自定义拆包处理器（`CreateEvents.unpackingHandler`）

```js
CreateEvents.unpackingHandler(event => {
    event.register('modid:custom_machine', (level, pos, state, side, items, orderContext, simulate) => {
        if (simulate) return true
        // 将拆包出的 items 放入自定义方块并返回 true
        return true
    })
})
```

### B. 多方块容器统一识别（`CreateEvents.inventoryIdentifier`）

让打包机与库存链接正确识别多方块容器边界：

```js
CreateEvents.inventoryIdentifier(event => {
    event.registerSingle('modid:single_storage_block')

    event.register('modid:multiblock_storage', (level, state, face) => {
        // 返回 Create InventoryIdentifier 或 null
        return null
    })
})
```

### C. 自定义属性过滤器词条（`CreateEvents.itemAttribute`）

为 Create 属性过滤器新增自定义物品判断规则：

```js
CreateEvents.itemAttribute(event => {
    // 第二个参数为可选语言键，省略时默认 "<命名空间>.<路径>"
    event.register('kubejs:high_durability', 'kubejs.high_durability', (stack, level) => {
        return stack.maxDamage >= 500
    })
})
```

---

## 3. 物流运行时事件（`server_scripts`）

### `CreateEvents.packagerSend` *（可取消）*

打包机即将打包发出包裹时触发。
- 属性：`packager`、`level`、`pos`、`block`、`packageStack`、`fromRequestQueue`、`address`（可读可写）、`contents`
- 调用 `event.cancel()` 会安全中止本次打包发件且**不会吞掉容器内物品**。

```js
CreateEvents.packagerSend(event => {
    if (event.address === 'vip') {
        event.address = 'priority/vip'
    }
    if (event.address === 'blocked') {
        event.cancel()
    }
})
```

### `CreateEvents.packagerUnpack` *（可取消）*

打包机即将把收到的包裹拆包送入相邻容器前触发。
- 属性：`packager`、`level`、`pos`、`block`、`packageStack`、`address`、`contents`
- 调用 `event.cancel()` 会拦截拆包并保留包裹原样。

### `CreateEvents.frogportTransfer`

包裹青蛙港向链式传动带放货（`event.deposit`）或从链式传动带抓货（`event.pickup`）时触发。
- 属性：`frogport`、`level`、`pos`、`block`、`packageStack`、`deposit`、`pickup`、`portAddressFilter`、`packageAddress`、`contents`

```js
CreateEvents.frogportTransfer(event => {
    if (event.pickup) {
        console.log(`位于 ${event.pos} 的青蛙港抓取了发往 ${event.packageAddress} 的包裹`)
    }
})
```

---

## 4. 列车与轨道运行时事件（`server_scripts`）

| 事件 | 可用属性 | 触发时机 |
| --- | --- | --- |
| `CreateEvents.trackGraphMerge` | `graphMergedInto`、`graphMergedFrom`、`mergedIntoId`、`mergedFromId` | 两张列车轨道图合并时 |
| `CreateEvents.trainArrive` | `train`（`TrainJS`）、`station`（`StationJS`）、`stationName` | 列车进站停靠时 |
| `CreateEvents.trainDepart` | `train`（`TrainJS`）、`station`（`StationJS \| null`）、`stationName` | 列车离站出发时 |
| `CreateEvents.trainDerail` | `train`（`TrainJS`） | 列车脱轨时 |

```js
CreateEvents.trainArrive(event => {
    event.train.honk()
    event.train.addFuel(200)
    console.log(`列车 ${event.train.name} 已抵达车站 ${event.stationName}`)
})

CreateEvents.trainDepart(event => {
    console.log(`列车 ${event.train.name} 已离开车站 ${event.stationName}`)
})

CreateEvents.trainDerail(event => {
    console.warn(`列车 ${event.train.name} 发生脱轨！`)
})
```

---

## 5. 机器与动态结构运行时事件（`server_scripts`）

### `CreateEvents.basinRecipeComplete` *（`event.before` 阶段可取消）*

工作盆配方（搅拌器 / 动力辊压机 + 工作盆）每个完成周期触发两次：
- `event.before === true`：配方**执行前**触发；调用 `event.cancel()` 可阻止加工并保留全部原料。
- `event.after === true`：配方**执行完成后**触发。
- 属性：`operator`、`basin`、`recipe`、`before`、`after`、`level`、`pos`、`block`

```js
CreateEvents.basinRecipeComplete(event => {
    if (event.before && event.level.isRainingAt(event.pos.above())) {
        event.cancel()
    }
})
```

### `CreateEvents.deployerActivate` *（可取消）*

机械手激活（`USE` 右键或 `PUNCH` 攻击模式）前触发。
- 属性：`deployer`、`level`、`pos`、`targetPos`、`facing`、`targetBlock`、`heldItem`、`mode`、`fakePlayer`

```js
CreateEvents.deployerActivate(event => {
    if (event.heldItem.id === 'minecraft:tnt') {
        event.cancel()
    }
})
```

### `CreateEvents.spoutFill` *（可取消）*

注液器向传送带/置物台上的物品灌注（`event.itemFill === true`）或向世界方块灌注（`event.blockFill === true`）前触发。
- 属性：`spout`、`level`、`pos`、`targetPos`、`targetBlock`、`fluid`、`targetItem`、`blockFill`、`itemFill`

```js
CreateEvents.spoutFill(event => {
    if (event.itemFill && event.targetItem.id === 'minecraft:stick') {
        event.cancel()
    }
})
```

### `CreateEvents.contraptionAssemble` *（可取消并支持自定义原因）*

任意动态结构（动力轴承、动力活塞、龙门、绳索滑轮、矿车装配器、发条轴承、电梯等）扫描方块完成、正式提交组装前触发。
- 属性与方法：`contraption`、`level`、`anchorPos`、`contraptionType`、`blockCount`、`cancelReason`（可读可写）、`containsBlock(blockId)`、`getUniqueBlockIds()`、`cancel()`

```js
CreateEvents.contraptionAssemble(event => {
    if (event.blockCount > 256) {
        event.cancelReason = '动态结构方块数超过 256 上限！'
        event.cancel()
    } else if (event.containsBlock('minecraft:spawner')) {
        event.cancelReason = '禁止移动刷怪笼！'
        event.cancel()
    }
})
```

### `CreateEvents.contraptionDisassemble`

运动中的动态结构实体解体还原为世界方块时触发。
- 属性：`entity`、`contraption`、`level`、`pos`、`contraptionType`、`blockCount`

```js
CreateEvents.contraptionDisassemble(event => {
    console.log(`动态结构 ${event.contraptionType}（${event.blockCount} 方块）已在 ${event.pos} 解体`)
})
```
