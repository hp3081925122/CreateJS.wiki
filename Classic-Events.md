**Language:** **English** | [简体中文](Classic-Events-zh)

# Classic Startup Events

These three startup events maintain full compatibility with legacy `KubeJS Create` scripts while adding clean Create 6.0 helper methods.  
All three belong in **`kubejs/startup_scripts/`**.

---

## 1. Boiler Heat Handlers (`CreateEvents.boilerHeatHandler`)

Registers custom blocks or block states as heat sources underneath Create Steam Engine boilers.

### Constants & Methods

| Member | Description |
| --- | --- |
| `event.PASSIVE_HEAT` | Constant (`0`) for passive boiler heat (equivalent to Campfire / Blaze Burner smouldering) |
| `event.NO_HEAT` | Constant (`-1`) indicating no heat output |
| `event.add(block, block => heat)` | Registers a dynamic heat callback for a specific block ID (replaces existing registration safely) |
| `event.addAdvanced(predicate, block => heat)` | Registers a `BlockStatePredicate`-based dynamic heat callback |
| `event.addPassive(block)` | Shorthand to register a block as a constant passive heat source (`PASSIVE_HEAT`) |
| `event.addConstant(block, heat)` | Shorthand to register a block with a fixed active heat level (e.g. `1` = Kindled, `2` = Seething) |

### Example

```js
CreateEvents.boilerHeatHandler(event => {
    // Magma block acts as a passive boiler heater
    event.addPassive('minecraft:magma_block')

    // Beacon provides constant level-2 (Superheated-equivalent) heat
    event.addConstant('minecraft:beacon', 2)

    // Dynamic heat based on block state property
    event.add('minecraft:furnace', block => {
        return block.properties.lit == 'true' ? 1 : event.NO_HEAT
    })

    // Advanced predicate matching a block tag or state filter
    event.addAdvanced('#minecraft:campfires', block => {
        return block.properties.lit == 'true' ? event.PASSIVE_HEAT : event.NO_HEAT
    })
})
```

---

## 2. Open Pipe Fluid Effects (`CreateEvents.pipeFluidEffect`)

Defines custom world effects when an open-ended Create Fluid Pipe pours a matching fluid into the world. Backed directly by Create 6.0's `OpenPipeEffectHandler.REGISTRY` (zero Mixin, tag-reload aware).

### Methods

| Method | Description |
| --- | --- |
| `event.add(fluidIngredient, (level, area, fluid) => void)` | Registers an effect for a fluid or `FluidIngredient` |
| `event.addTag(tagId, (level, area, fluid) => void)` | Registers an effect for a fluid tag (accepts `'#c:water'` or `'c:water'`) |

Callback parameters:
- `level`: `Level`
- `area`: `AABB` (the spill impact bounding box)
- `fluid`: `FluidStack`

### Example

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

## 3. Custom Spout Block Fill Handlers (`CreateEvents.spoutHandler`)

Allows Create Spouts to interact with custom world blocks or block entities directly beneath them.

### Methods

| Method | Description |
| --- | --- |
| `event.add(id, blockStatePredicate, (block, fluid, simulate) => consumedMb)` | Registers a spout handler matching a block / `BlockStatePredicate` |
| `event.addByBlockEntity(blockEntityTypeId, (block, fluid, simulate) => consumedMb)` | Registers a spout handler by `BlockEntityType` ID |

Callback parameters:
- `block`: KubeJS `LevelBlock` directly under the spout
- `fluid`: `FluidStack` currently available in the spout
- `simulate`: `boolean` — **`true`** when Create checks whether filling can begin; **`false`** when actually performing the fill!
- **Return value**: `number` (millibuckets of fluid consumed; return `0` if incompatible)

> **Important:** Always respect `simulate`! Only modify the block or world state when `!simulate`.

### Example

```js
CreateEvents.spoutHandler(event => {
    // Allow pouring 1000 mB of water onto a dry sponge to turn it into a wet sponge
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
