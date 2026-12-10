**Language:** **English** | [简体中文](Item-Builders-zh)

# Item Builders

CreateJS registers three custom KubeJS item builder types under `StartupEvents.registry('item', ...)`.  
All item builders belong in **`kubejs/startup_scripts/`**.

---

## 1. Sequenced Assembly Transitional Item (`create:sequenced_assembly`)

Creates a native Create `SequencedAssemblyItem` that displays assembly progress bars and step tooltips automatically during Sequenced Assembly recipes.

```js
StartupEvents.registry('item', event => {
    event.create('kubejs:incomplete_reactor_core', 'create:sequenced_assembly')
        .displayName('Incomplete Reactor Core')
})
```

---

## 2. Custom Sandpaper (`create:sandpaper`)

Creates a native Create `SandPaperItem` that:
- Automatically receives the `create:sandpaper` item tag.
- Supports **custom `.maxDamage(int)`** — CreateJS properly overrides `SandPaperItem`'s hardcoded 8-durability default via `DataComponents.MAX_DAMAGE`.
- References vanilla Create's Sandpaper tooltip description by default (configurable via `.referVanillaTooltip(boolean)`).

### Methods

| Method | Default | Description |
| --- | --- | --- |
| `.maxDamage(durability)` | `8` (Create default) | Overrides maximum durability of the sandpaper |
| `.referVanillaTooltip(boolean)` | `true` | Whether to inherit Create's vanilla Sandpaper Hold-Shift description |

### Example

```js
StartupEvents.registry('item', event => {
    event.create('kubejs:diamond_sandpaper', 'create:sandpaper')
        .displayName('Diamond Sandpaper')
        .maxDamage(128)
        .referVanillaTooltip(true)
})
```

---

## 3. Custom Logistics Package (`create:package`)

Creates a native Create 6.0 `PackageItem` with full support for Packagers, Chain Conveyors, Frogports, Stock Networks, and right-click unpacking.

### Methods

| Method | Default | Description |
| --- | --- | --- |
| `.styleType(string)` | Item path (`id.getPath()`) | Style type identifier used in `PackageStyles.PackageStyle` |
| `.dimensions(width, height)` | `12, 10` (min `4`) | Visual/collision box dimensions in pixels |
| `.riggingOffset(float)` | `21.0` | Vertical rigging offset when hanging from Chain Conveyors / Frogports |
| `.rare(boolean)` | `false` | Marks the package style as rare in Create's package style pools |
| `.useOwnTranslationKey(boolean)` | `true` | Uses `item.<namespace>.<path>` instead of Create's shared cardboard box translation key |

> Default stack size is automatically set to `1`.

### Example

```js
StartupEvents.registry('item', event => {
    event.create('kubejs:reinforced_crate', 'create:package')
        .displayName('Reinforced Logistics Crate')
        .styleType('reinforced_crate')
        .dimensions(12, 12)
        .riggingOffset(21)
        .rare(false)
        .useOwnTranslationKey(true)
})
```

You can also spawn or pack items into your custom package from `server_scripts` using `CreateLogistics.createPackage(items, address, 'kubejs:reinforced_crate')` — see [Logistics, Railways & Machines](Logistics-Railways-and-Machines).
