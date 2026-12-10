**Language:** **English** | [简体中文](Logistics-Railways-and-Machines-zh)

# Logistics, Railways & Discrete Machine Events

CreateJS exposes Create 6.0's high-level logistics & railway APIs as well as **zero-polling discrete runtime events** (every Mixin hook short-circuits immediately with zero overhead when no script listener is registered).

---

## 1. Global Script Bindings

### `CreateLogistics`

Inspect packages, create addressed packages, match glob address patterns, query Stock Networks, and broadcast automated stock requests:

| Method | Return | Description |
| --- | --- | --- |
| `CreateLogistics.isPackage(stack)` | `boolean` | Returns `true` if `stack` is a Create `PackageItem` |
| `CreateLogistics.createPackage(items, address?, packageItemId?)` | `ItemStack` | Packs items into a Create package (or custom `create:package` item) |
| `CreateLogistics.getPackageContents(box)` | `ItemStack[]` | Lists non-empty items inside the package |
| `CreateLogistics.getPackageAddress(box)` | `string` | Gets the package routing address |
| `CreateLogistics.setPackageAddress(box, address)` | `ItemStack` | Sets address on a package and returns it |
| `CreateLogistics.clearPackageAddress(box)` | `ItemStack` | Clears the package address |
| `CreateLogistics.matchAddress(boxAddress, pattern)` | `boolean` | Matches an address string against a Create wildcard filter |
| `CreateLogistics.matchPackageAddress(box, pattern)` | `boolean` | Matches a package's address against a filter |
| `CreateLogistics.getAllNetworkIds()` | `string[]` | Lists all active Stock Network UUIDs |
| `CreateLogistics.getNetwork(networkUuid)` | `LogisticsNetwork \| null` | Gets the raw `LogisticsNetwork` object |
| `CreateLogistics.getNetworkStock(networkUuid, stack)` | `number` | Counts total stock of an item across the network |
| `CreateLogistics.getNetworkSummary(networkUuid, accurate?)` | `Array<{ item, count }>` | Summarizes all items stored in the network |
| `CreateLogistics.broadcastRequest(networkUuid, items, address)` | `boolean` | Broadcasts a package request on the Stock Network to `address` |

```js
// Example: create a routed package and check address matching
let pkg = CreateLogistics.createPackage([Item.of('minecraft:iron_ingot', 16)], 'factory/smeltery')
if (CreateLogistics.matchPackageAddress(pkg, 'factory/*')) {
    console.log('Matched contents:', CreateLogistics.getPackageContents(pkg))
}
```

### `CreateRailways`

Query active trains and stations globally from any script:

| Method | Return | Description |
| --- | --- | --- |
| `CreateRailways.getTrains()` | `TrainJS[]` | Lists all trains |
| `CreateRailways.getTrain(uuid)` | `TrainJS \| null` | Looks up a train by UUID string |
| `CreateRailways.findTrainsByName(name)` | `TrainJS[]` | Finds trains by exact name (case-insensitive) |
| `CreateRailways.getStations()` | `StationJS[]` | Lists all `GlobalStation` instances |
| `CreateRailways.findStation(name)` | `StationJS \| null` | Finds a station by name |

**`TrainJS` members**: `id`, `name` (get/set), `speed`, `derailed`, `invalid`, `fuelTicks`, `carriageCount`, `currentStationName`, `paused` (get/set), `addFuel(ticks)`, `honk()`, `getRaw()`.

**`StationJS` members**: `id`, `name`, `pos`, `dimension`, `assembling`, `presentTrain`, `imminentTrain`, `getRaw()`.

---

## 2. Logistics Official Extension Registries (`startup_scripts`)

### A. Custom Unpacking Handler (`CreateEvents.unpackingHandler`)

```js
CreateEvents.unpackingHandler(event => {
    event.register('modid:custom_machine', (level, pos, state, side, items, orderContext, simulate) => {
        if (simulate) return true
        // Insert unpacked items into your custom block and return true on success
        return true
    })
})
```

### B. Multi-Block Inventory Identifier (`CreateEvents.inventoryIdentifier`)

Helps Packagers / Stock Links treat multi-block inventories cleanly:

```js
CreateEvents.inventoryIdentifier(event => {
    event.registerSingle('modid:single_storage_block')

    event.register('modid:multiblock_storage', (level, state, face) => {
        // Return a Create InventoryIdentifier or null
        return null
    })
})
```

### C. Custom Attribute Filter Rules (`CreateEvents.itemAttribute`)

Adds new filterable item attributes to Create's Attribute Filter:

```js
CreateEvents.itemAttribute(event => {
    // Uses default translation key "<namespace>.<path>" or explicit key as 2nd argument
    event.register('kubejs:high_durability', 'kubejs.high_durability', (stack, level) => {
        return stack.maxDamage >= 500
    })
})
```

---

## 3. Logistics Runtime Events (`server_scripts`)

### `CreateEvents.packagerSend` *(Cancellable)*

Fired when a Packager is about to send out a created package.
- Properties: `packager`, `level`, `pos`, `block`, `packageStack`, `fromRequestQueue`, `address` (read/write), `contents`
- Calling `event.cancel()` safely aborts sending **without losing items** (items remain inside the source inventory).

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

### `CreateEvents.packagerUnpack` *(Cancellable)*

Fired before a Packager unpacks an incoming package into an adjacent inventory.
- Properties: `packager`, `level`, `pos`, `block`, `packageStack`, `address`, `contents`
- Calling `event.cancel()` keeps the package intact without unpacking.

### `CreateEvents.frogportTransfer`

Fired whenever a Package Frogport deposits a package onto a Chain Conveyor (`event.deposit`) or picks one up (`event.pickup`).
- Properties: `frogport`, `level`, `pos`, `block`, `packageStack`, `deposit`, `pickup`, `portAddressFilter`, `packageAddress`, `contents`

```js
CreateEvents.frogportTransfer(event => {
    if (event.pickup) {
        console.log(`Frogport at ${event.pos} picked up package for ${event.packageAddress}`)
    }
})
```

---

## 4. Railway Runtime Events (`server_scripts`)

| Event | Properties | When It Fires |
| --- | --- | --- |
| `CreateEvents.trackGraphMerge` | `graphMergedInto`, `graphMergedFrom`, `mergedIntoId`, `mergedFromId` | Two Create track graphs merge |
| `CreateEvents.trainArrive` | `train` (`TrainJS`), `station` (`StationJS`), `stationName` | A train arrives at a station |
| `CreateEvents.trainDepart` | `train` (`TrainJS`), `station` (`StationJS \| null`), `stationName` | A train departs from a station |
| `CreateEvents.trainDerail` | `train` (`TrainJS`) | A train derails |

```js
CreateEvents.trainArrive(event => {
    event.train.honk()
    event.train.addFuel(200)
    console.log(`Train ${event.train.name} arrived at ${event.stationName}`)
})

CreateEvents.trainDepart(event => {
    console.log(`Train ${event.train.name} departed from ${event.stationName}`)
})

CreateEvents.trainDerail(event => {
    console.warn(`Train ${event.train.name} derailed!`)
})
```

---

## 5. Machine & Contraption Runtime Events (`server_scripts`)

### `CreateEvents.basinRecipeComplete` *(Cancellable in `event.before`)*

Fired twice per Basin recipe cycle (Mechanical Mixer / Mechanical Press with Basin):
- When `event.before === true`: fires **before** the recipe executes; call `event.cancel()` to block execution and preserve all inputs.
- When `event.after === true`: fires **after** the recipe succeeds.
- Properties: `operator`, `basin`, `recipe`, `before`, `after`, `level`, `pos`, `block`

```js
CreateEvents.basinRecipeComplete(event => {
    if (event.before && event.level.isRainingAt(event.pos.above())) {
        event.cancel()
    }
})
```

### `CreateEvents.deployerActivate` *(Cancellable)*

Fired when a Mechanical Deployer activates (`USE` or `PUNCH` mode).
- Properties: `deployer`, `level`, `pos`, `targetPos`, `facing`, `targetBlock`, `heldItem`, `mode`, `fakePlayer`

```js
CreateEvents.deployerActivate(event => {
    if (event.heldItem.id === 'minecraft:tnt') {
        event.cancel()
    }
})
```

### `CreateEvents.spoutFill` *(Cancellable)*

Fired right before a Spout fills either a belt/depot item (`event.itemFill === true`) or a world block (`event.blockFill === true`).
- Properties: `spout`, `level`, `pos`, `targetPos`, `targetBlock`, `fluid`, `targetItem`, `blockFill`, `itemFill`

```js
CreateEvents.spoutFill(event => {
    if (event.itemFill && event.targetItem.id === 'minecraft:stick') {
        event.cancel()
    }
})
```

### `CreateEvents.contraptionAssemble` *(Cancellable with optional reason)*

Fired when any contraption (Mechanical Bearing, Piston, Gantry, Rope Pulley, Minecart, Clockwork, Elevator, etc.) finishes scanning blocks right before assembly commits.
- Properties & methods: `contraption`, `level`, `anchorPos`, `contraptionType`, `blockCount`, `cancelReason` (get/set), `containsBlock(blockId)`, `getUniqueBlockIds()`, `cancel()`

```js
CreateEvents.contraptionAssemble(event => {
    if (event.blockCount > 256) {
        event.cancelReason = 'Contraption exceeds 256-block limit!'
        event.cancel()
    } else if (event.containsBlock('minecraft:spawner')) {
        event.cancelReason = 'Spawners cannot be moved!'
        event.cancel()
    }
})
```

### `CreateEvents.contraptionDisassemble`

Fired when a moving contraption entity disassembles back into world blocks.
- Properties: `entity`, `contraption`, `level`, `pos`, `contraptionType`, `blockCount`

```js
CreateEvents.contraptionDisassemble(event => {
    console.log(`Disassembled ${event.contraptionType} (${event.blockCount} blocks) at ${event.pos}`)
})
```
