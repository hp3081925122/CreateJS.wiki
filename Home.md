**Language:** **English** | [简体中文](Home-zh)

# CreateJS Wiki

**CreateJS** is a modern, full-featured **KubeJS 7** addon for **Minecraft 1.21.1 NeoForge** and **Create 6.0**.  
It replaces the discontinued legacy `KubeJS Create` (`kubejs_create`) addon while preserving compatible script syntax, fixing legacy recipe parsing bugs, and exposing Create 6.0's official registries, data maps, logistics, railways, discrete runtime events, and client tooltip APIs.

---

## Requirements

| Dependency | Version |
| --- | --- |
| Minecraft | `1.21.1` |
| NeoForge | `21.1+` |
| Create | `6.0+` |
| KubeJS | `2101.7+` |

> **Conflict Protection:** CreateJS fully replaces `kubejs_create`. Do **not** install both mods together — CreateJS checks for `kubejs_create` during mod loading and halts startup with a clear error message if both are present.

---

## Documentation Map

| Guide | What You'll Find |
| --- | --- |
| [Recipes & Outputs](Recipes-and-Outputs) | All 17 Create 6.0 recipe schemas, `#tag` item-vs-fluid fix, `CreateItem` / `@ 50%` chance shorthand, `CreateFluid`, `replaceOutput` chance preservation, `sequenced_assembly`, `mechanical_crafting` |
| [Item Builders](Item-Builders) | `create:sequenced_assembly`, `create:sandpaper` (custom durability), `create:package` (custom Create 6.0 boxes) |
| [Classic Events](Classic-Events) | Legacy-compatible startup events: `boilerHeatHandler`, `pipeFluidEffect`, `spoutHandler` |
| [Create 6.0 Extensions](Create-6-Extensions) | Custom fan processing & reloadable rules, reloadable `stress`, `blazeBurnerFuel` DataMaps, `potatoAmmo`, `armInteraction`, `contraptionBehaviour`, `pipeFluidFlow` / `pipeFluidSpill`, `displayLink`, `schematic`, `portalTrack` |
| [Logistics, Railways & Machines](Logistics-Railways-and-Machines) | `CreateLogistics` & `CreateRailways` globals, `unpackingHandler`, `inventoryIdentifier`, `itemAttribute`, plus runtime events for Packagers, Frogports, Trains, Track Graphs, Basins, Deployers, Spouts & Contraptions |
| [Client Tooltips & Goggles](Client-Tooltips-and-Goggles) | Hot-reloadable Create palette item tooltips (`CreateEvents.tooltip`), Engineer's Goggles hover panels (`CreateEvents.goggleTooltip`), and ProbeJS `createjs.d.ts` |
| [Reference & FAQ](Reference-and-FAQ) | Full event & reload matrix, script stage rules, KubeJS 7 gotchas, DataComponentType support, MIT License |

---

## Quick Start

### 1. Recipes (`kubejs/server_scripts/create_recipes.js`)

```js
ServerEvents.recipes(event => {
    // Crushing with chance shorthand ('item @ 50%') and CreateItem.of
    event.recipes.create.crushing(
        [
            'minecraft:iron_ingot',
            '2x minecraft:iron_nugget @ 50%',
            CreateItem.of('minecraft:redstone', 0.25)
        ],
        'minecraft:raw_iron'
    ).processingTime(200)

    // Mixing with item tags + explicit fluid input + heated requirement
    event.recipes.create.mixing(
        '2x create:brass_ingot',
        ['#c:ingots/copper', '#c:ingots/zinc', CreateFluid.of('minecraft:lava', 100)]
    ).heated()

    // Deploying with an item tag (legacy #tag misparsing bug is fixed!)
    event.recipes.create.deploying(
        'create:electron_tube',
        ['#c:plates/iron', 'create:polished_rose_quartz']
    )
})
```

### 2. Custom Items (`kubejs/startup_scripts/create_items.js`)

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

### 3. Create 6.0 Stress & Blaze Fuel (`kubejs/server_scripts/create_balance.js`)

```js
// Supports /reload!
CreateEvents.stress(event => {
    event.setImpact('create:mechanical_mixer', 8.0)
    event.setCapacity('create:water_wheel', 64.0)
})

// Generates NeoForge DataMap entries, supports /reload!
CreateEvents.blazeBurnerFuel(event => {
    event.addRegular('minecraft:blaze_powder', 1200)
    event.addSuperheated('minecraft:nether_star', 24000)
})
```

---

## Migrating from Legacy `KubeJS Create`

1. Remove the old `kubejs_create` JAR from your `mods/` folder and install **CreateJS**.
2. Existing `event.recipes.create.*`, `CreateItem.of(...)`, `CreateEvents.boilerHeatHandler`, `CreateEvents.pipeFluidEffect`, `CreateEvents.spoutHandler`, `create:sequenced_assembly`, and `create:sandpaper` scripts continue to work.
3. For recipes that previously needed workarounds around `#item_tags` in `deploying` / `mixing` / `filling`, you can now pass item tags directly (e.g. `'#c:plates/iron'`). For fluid tags, use `CreateFluid.tag('#c:water', 250)` or `'250x fluid:#c:water'`.
4. All new CreateJS events live under the unified `CreateEvents` namespace, automatically scoped by script type (`startup_scripts`, `server_scripts`, or `client_scripts`).

---

## License

CreateJS is open-source software licensed under the [MIT License](https://github.com/hp3081925122/CreateJS/blob/1.21.1-neoforge/LICENSE).
