**Language:** **English** | [简体中文](Create-6-Extensions-zh)

# Create 6.0 Official Extensions

CreateJS exposes Create 6.0's official registries, NeoForge DataMaps, datapack registries, and native NeoForge events under the unified `CreateEvents` namespace.

---

## 1. Custom Encased Fan Processing

Split into two complementary events so **types** register cleanly during startup while **item conversion rules** can be hot-reloaded with `/reload`.

### A. Register Fan Processing Type (`startup_scripts`: `CreateEvents.fanProcessing`)

| Builder Method | Description |
| --- | --- |
| `.priority(int)` | Priority when multiple catalysts overlap (higher wins) |
| `.catalystBlock(blockId)` | Adds a catalyst block in front of the fan |
| `.catalystTag(tagId)` | Adds a catalyst block tag |
| `.catalystFluid(fluidId)` | Adds a catalyst fluid |
| `.catalystFluidTag(tagId)` | Adds a catalyst fluid tag |
| `.catalystPredicate((level, pos, state) => boolean)` | Custom catalyst check |
| `.airFlowColor(rgb)` | Hex RGB color of the fan air stream (e.g. `0x55FFFF`) |
| `.airFlowAlpha(alpha)` | Air stream particle opacity (`0.0`–`1.0`) |
| `.extraParticle(particleId, speedMultiplier)` | Extra ambient particle in the air stream |
| `.processingParticle(particleId)` | Particle spawned on items while processing |
| `.canProcess((stack, level) => boolean)` | Optional custom item predicate (evaluated in addition to reloadable rules) |
| `.process((stack, level) => ItemStack[] \| null)` | Optional custom item processor (evaluated in addition to reloadable rules) |
| `.affectEntity((entity, level) => void)` | Effect applied to entities standing in the air stream |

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

### B. Reloadable Fan Processing Rules (`server_scripts`: `CreateEvents.fanProcessingRules`)

Supports `/reload`! Attach item conversions to any custom fan type registered above:

```js
// kubejs/server_scripts/custom_fan_rules.js
CreateEvents.fanProcessingRules(event => {
    event.addSingle('kubejs:freezing', 'minecraft:water_bucket', 'minecraft:ice')
    event.add('kubejs:freezing', 'minecraft:magma_block', ['minecraft:obsidian', 'minecraft:basalt'])
})
```

---

## 2. Reloadable Block Stress System (`CreateEvents.stress`)

Works in **both** `startup_scripts` (base defaults) and `server_scripts` (reloadable overrides with `/reload`).  
Server overrides automatically restore clean original values on every `/reload` before reapplying your script.

| Method | Description |
| --- | --- |
| `event.setImpact(blockId, impact)` | Sets stress impact (SU per RPM) for a kinetic consumer block |
| `event.setCapacity(blockId, capacity)` | Sets stress capacity (SU per RPM) for a kinetic generator block |
| `event.setGeneratorRpm(blockId, rpm, mayGenerateLess?)` | Sets generator base RPM (`mayGenerateLess` defaults to `false`) |
| `event.removeImpact(blockId)` | Clears stress impact (sets to `0`) |
| `event.removeCapacity(blockId)` | Clears stress capacity (sets to `0`) |

```js
// kubejs/server_scripts/stress_balance.js (supports /reload!)
CreateEvents.stress(event => {
    event.setImpact('create:mechanical_mixer', 12.0)
    event.setCapacity('create:water_wheel', 48.0)
    event.setGeneratorRpm('create:water_wheel', 12, true)
})
```

---

## 3. Blaze Burner Fuel DataMaps (`server_scripts`: `CreateEvents.blazeBurnerFuel`)

Emits virtual NeoForge DataMap JSON (`create:data_maps/item/blaze_burner_fuel_regular.json` & `blaze_burner_fuel_special.json`). Supports `/reload`!

| Method | Description |
| --- | --- |
| `event.addRegular(itemOrTag, burnTimeTicks)` | Adds a normal (Kindled) Blaze Burner fuel |
| `event.addSuperheated(itemOrTag, burnTimeTicks)` | Adds a Superheated (Seething) Blaze Burner fuel |
| `event.removeRegular(itemOrTag)` | Removes an existing regular fuel entry |
| `event.removeSuperheated(itemOrTag)` | Removes an existing superheated fuel entry |
| `event.replaceAllRegular(boolean)` | If `true`, replaces all vanilla regular fuel entries |
| `event.replaceAllSuperheated(boolean)` | If `true`, replaces all vanilla superheated fuel entries |

```js
CreateEvents.blazeBurnerFuel(event => {
    event.addRegular('minecraft:stick', 400)
    event.addRegular('#minecraft:logs', 1600)
    event.addSuperheated('minecraft:blaze_rod', 3200)
    event.removeRegular('minecraft:coal')
})
```

---

## 4. Potato Cannon Ammo (`server_scripts`: `CreateEvents.potatoAmmo`)

Emits Create 6.0 `create/potato_projectile/type/<path>.json` datapack registry entries.

> **Reload Note:** In Minecraft 1.21.1, dynamic datapack registries (`RegistryAccess`) are loaded on **world load / server restart**, not via `/reload`.

| Builder Method | Default | Description |
| --- | --- | --- |
| `.item(itemOrTag)` / `.items(list)` | — | Ammo item ID(s) or a single `#item_tag` |
| `.reloadTicks(ticks)` | `10` | Cooldown ticks between shots |
| `.damage(damage)` | `1` | Base projectile damage |
| `.split(split)` | `1` | Number of projectiles per shot (shotgun spread) |
| `.knockback(knockback)` | `1.0` | Knockback multiplier |
| `.drag(drag)` | `0.99` | Air drag factor |
| `.velocityMultiplier(mult)` | `1.0` | Launch velocity multiplier |
| `.gravityMultiplier(mult)` | `1.0` | Gravity multiplier |
| `.soundPitch(pitch)` | `1.0` | Firing sound pitch |
| `.sticky(boolean)` | `false` | Whether the projectile sticks |
| `.dropStack(itemId, count)` | none | Item dropped on impact |
| `.renderMode(mode)` | default | `'billboard'`, `'tumble'`, `'toward_motion'`, `'stuck_to_entity'` |
| `.renderModeTowardMotion(offset, spin)` | — | Detailed `create:toward_motion` render mode |
| `.preEntityHit(actionType, extraFields?)` | none | Create potato hit action JSON before entity hit |
| `.onEntityHit(actionType, extraFields?)` | none | Create potato hit action JSON on entity hit |
| `.onBlockHit(actionType, extraFields?)` | none | Create potato hit action JSON on block hit |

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

## 5. Mechanical Arm Interaction Points (`startup_scripts`: `CreateEvents.armInteraction`)

Allows Mechanical Arms to deposit into or extract from custom modded blocks.

```js
CreateEvents.armInteraction(event => {
    event.create('kubejs:custom_pedestal_arm')
        .priority(10)
        .block('minecraft:chiseled_bookshelf')
        .mode('both') // 'both' | 'deposit_only' | 'take_only' | 'insert_only' | 'extract_only'
        .interactionOffset(0.0, 0.25, 0.0)
        // Optional custom check:
        // .predicate((level, pos, state) => true)
})
```

---

## 6. Contraption Movement Checks & Behaviours (`startup_scripts`: `CreateEvents.contraptionBehaviour`)

Hooks directly into Create's `BlockMovementChecks`, `MovementBehaviour`, `MovingInteractionBehaviour`, and `MountedDispenseBehavior`.

```js
CreateEvents.contraptionBehaviour(event => {
    // 1. Movement / attachment rules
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

    // 2. Movement lifecycle callbacks for a specific block on a moving contraption
    event.movement('minecraft:bell', builder => {
        builder.onStartMoving(ctx => { /* contraption started moving */ })
        builder.onStopMoving(ctx => { /* contraption stopped */ })
        builder.onVisitNewPosition((ctx, pos) => { /* entered a new block pos */ })
    })

    // 3. Player right-click & entity collision on moving contraptions
    event.movingInteraction(
        'minecraft:note_block',
        (player, hand, contraption, localPos) => {
            return true // return true if interaction was handled
        },
        (entity, contraption, localPos) => {
            // optional entity collision handler
        }
    )

    // 4. Mounted Dispenser behaviour for a specific item
    event.mountedDispense('minecraft:snowball', (stack, context, pos) => {
        // return remaining ItemStack
        return stack
    })
})
```

---

## 7. Pipe Fluid Reactions (`server_scripts`: `CreateEvents.pipeFluidFlow` & `pipeFluidSpill`)

Bridges Create 6.0's native `PipeCollisionEvent.Flow` (two fluids meeting inside pipes) and `PipeCollisionEvent.Spill` (a pipe fluid spilling into a world fluid).

```js
// Two fluids colliding inside pipes
CreateEvents.pipeFluidFlow(event => {
    if (event.matches('minecraft:water', 'minecraft:lava')) {
        event.setResultBlock('minecraft:obsidian')
    }
})

// Pipe fluid spilling into an existing world fluid
CreateEvents.pipeFluidSpill(event => {
    if (event.matches('minecraft:water', 'create:chocolate')) {
        event.setResultBlock('minecraft:brown_terracotta')
    }
    // Or cancel a vanilla collision reaction:
    // event.clearResult()
})
```

Properties available:
- `pipeFluidFlow`: `level`, `pos`, `block`, `firstFluid`, `secondFluid`, `firstFluidId`, `secondFluidId`, `resultState`, `matches(fluidA, fluidB)`, `setResultBlock(blockId)`, `clearResult()`
- `pipeFluidSpill`: `level`, `pos`, `block`, `worldFluid`, `pipeFluid`, `worldFluidId`, `pipeFluidId`, `resultState`, `matches(worldFluidId, pipeFluidId)`, `setResultBlock(blockId)`, `clearResult()`

---

## 8. Display Links (`startup_scripts`: `CreateEvents.displayLink`)

Register custom `DisplaySource` providers and `DisplayTarget` receivers for Create Display Links and Display Boards.

```js
CreateEvents.displayLink(event => {
    event.createSource('kubejs:furnace_status')
        .forBlock('minecraft:furnace')
        .provideLines((context, stats) => {
            let state = context.getSourceBlockState()
            return [
                state.getValue(Java.loadClass('net.minecraft.world.level.block.AbstractFurnaceBlock').LIT)
                    ? 'Status: Burning'
                    : 'Status: Idle'
            ]
        })

    event.createTarget('kubejs:custom_sign_target')
        .forBlock('minecraft:jukebox')
        .dimensions(4, 32)
        .acceptLines((line, lines, context) => {
            // Handle incoming MutableComponent list
        })
})
```

Both builders also support `.forBlockEntity(blockEntityTypeId)`.

---

## 9. Schematiccannon Hooks (`startup_scripts`: `CreateEvents.schematic`)

Customize how Create's Schematic & Quill and Schematiccannon serialize NBT, compute material requirements, and filter block states.

```js
CreateEvents.schematic(event => {
    // Strip unsafe NBT tags when saving schematics
    event.safeNbt('minecraft:chest', (blockEntity, tag, registries) => {
        tag.remove('CustomUnsafeTag')
    })

    // Override material requirements by block, block entity, or entity
    event.blockRequirement('minecraft:spawner', (state, blockEntity) => {
        return [Item.of('minecraft:iron_bars', 4)]
    })

    event.blockEntityRequirement('minecraft:beacon', (blockEntity, state) => {
        return [Item.of('minecraft:beacon')]
    })

    event.entityRequirement('minecraft:armor_stand', entity => {
        return [Item.of('minecraft:armor_stand')]
    })

    // Transform BlockState during schematic printing
    event.stateFilter('minecraft:farmland', (blockEntity, state) => state)
})
```

---

## 10. Train Portal Tracks (`startup_scripts`: `CreateEvents.portalTrack`)

Allow Create Trains to travel through modded dimension portals.

```js
CreateEvents.portalTrack(event => {
    // For blocks implementing net.minecraft.world.level.block.Portal
    event.addPortal('modid:custom_portal', 'minecraft:overworld', 'modid:custom_dimension')

    // For custom portal blocks without vanilla's Portal interface
    event.addCustom('modid:special_gate', (serverLevel, inboundTrackFace) => {
        // Return a Create PortalTrackProvider.Exit or null
        return null
    })
})
```
