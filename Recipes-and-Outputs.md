**Language:** **English** | [简体中文](Recipes-and-Outputs-zh)

# Recipes & Outputs

CreateJS provides complete KubeJS 7 recipe schemas for all **17 Create 6.0 recipe types**, fixes the legacy `#tag` fluid-vs-item parsing bug, introduces clean chance output shorthand, and preserves output chance & data components when running `event.replaceOutput(...)`.

---

## Supported Recipe Types (17 Schemas)

All recipes are registered inside `ServerEvents.recipes(event => { ... })` using `event.recipes.create.<type>(...)`:

| Method | Signature | Extra Builders / Notes |
| --- | --- | --- |
| `basin` | `(results, ingredients, processingTime?)` | `.heated()`, `.superheated()`, `.processingTime(ticks)` |
| `compacting` | `(results, ingredients, processingTime?)` | `.heated()`, `.superheated()`, `.processingTime(ticks)` |
| `conversion` | `(results, ingredients, processingTime?)` | Mysterious Conversion (JEI/EMI display recipe) |
| `crushing` | `(results, ingredients, processingTime?)` | Always writes `processing_time` (default `100` ticks) |
| `cutting` | `(results, ingredients, processingTime?)` | Always writes `processing_time` (default `100` ticks) |
| `deploying` | `(results, [base, heldItem], processingTime?)` | `.keepHeldItem()` |
| `emptying` | `(results, ingredients, processingTime?)` | Supports fluid + item outputs |
| `filling` | `(results, ingredients, processingTime?)` | Supports item + fluid inputs |
| `haunting` | `(results, ingredients, processingTime?)` | Bulk Haunting |
| `item_application` | `(results, [blockItem, heldItem], processingTime?)` | `.keepHeldItem()` |
| `mechanical_crafting` | `(result, pattern, keyMap)` | Extends shaped schema; `.acceptMirrored(boolean)` (default `true`) |
| `milling` | `(results, ingredients, processingTime?)` | Always writes `processing_time` (default `100` ticks) |
| `mixing` | `(results, ingredients, processingTime?)` | `.heated()`, `.superheated()`, `.processingTime(ticks)` |
| `pressing` | `(results, ingredients, processingTime?)` | Mechanical Press |
| `sandpaper_polishing` | `(results, ingredients, processingTime?)` | Sandpaper Polishing |
| `sequenced_assembly` | `(results, ingredient, sequence, transitionalItem?, loops?)` | `.transitionalItem(item)`, `.loops(count)` (default `5`) |
| `splashing` | `(results, ingredients, processingTime?)` | Bulk Washing |

> **Heat Requirement:** `.heated()` sets `heat_requirement` to `"heated"`; `.superheated()` sets it to `"superheated"`. Default is `"none"`.

---

## Chance Outputs (`CreateItem` / Shorthand)

CreateJS binds both `CreateItem` and its alias `CreateProcessingOutput` globally, and automatically wraps any `create:processing_output` slot using all of the following formats:

| Format | Example | Resulting Chance |
| --- | --- | --- |
| Plain item / count | `'2x minecraft:iron_nugget'` | `1.0` (100%) |
| Percentage shorthand | `'2x minecraft:iron_nugget @ 50%'` | `0.5` |
| Decimal shorthand | `'minecraft:diamond @ 0.25'` | `0.25` |
| `CreateItem.of(stack, chance)` | `CreateItem.of('minecraft:gold_nugget', 0.15)` | `0.15` |
| `CreateItem.chance(stack, chance)` | `CreateItem.chance('2x minecraft:coal', 0.3)` | `0.3` |
| Object / Map with `output` | `{ output: '2x minecraft:flint', chance: '25%' }` | `0.25` |
| Object / Map with `id` | `{ id: 'minecraft:clay_ball', count: 2, chance: 0.4 }` | `0.4` |

Chance values are automatically clamped to `[0.0, 1.0]`.

### `replaceOutput` Chance Preservation

When calling `event.replaceOutput(...)` on Create recipes (such as `create:crushing/gravel`), CreateJS's `ProcessingOutputRecipeComponent`:
- Preserves the original output's **chance** if the replacement does not specify a new chance.
- Preserves the replacement's **data components** and custom chance if explicitly provided via `CreateItem.of(...)` or `'item @ 50%'`.

```js
ServerEvents.recipes(event => {
    // Replaces minecraft:flint in gravel crushing while keeping its original 12% chance!
    event.replaceOutput(
        { id: 'create:crushing/gravel' },
        'minecraft:flint',
        'minecraft:quartz'
    )
})
```

---

## Fluid Inputs & the `#tag` Fix (`CreateFluid`)

In legacy `KubeJS Create`, bare item tags like `'#c:plates/iron'` in `deploying`, `mixing`, or `filling` were mistakenly intercepted by the left fluid branch of `EitherRecipeComponent`, causing `Recipe has more fluid inputs than supported`.

CreateJS solves this with `CreateSizedFluidIngredientComponent`:
- **Bare `#tag` strings** (e.g. `'#c:plates/iron'`) are **always** parsed as **item tags**, never as fluid tags.
- **Explicit fluids** can be written in any of these unambiguous forms:

| Format | Example |
| --- | --- |
| `CreateFluid.of(fluidId, amount)` | `CreateFluid.of('minecraft:water', 250)` |
| `CreateFluid.of(FluidStack)` | `CreateFluid.of(Fluid.of('minecraft:lava', 500))` |
| `CreateFluid.tag(tagId, amount)` | `CreateFluid.tag('#c:water', 250)` or `CreateFluid.tag('c:water', 250)` |
| `CreateFluid.tagIngredient(tagId)` | `CreateFluid.tagIngredient('#c:milk')` (defaults to `1000` mB) |
| Explicit `fluid:` string prefix | `'250x fluid:minecraft:water'`, `'500x fluid:#c:water'`, `'fluid:minecraft:lava'` |
| Legacy fluid object / JSON | `{ fluid: 'minecraft:water', amount: 250 }` or `{ fluidTag: 'c:water', amount: 250 }` |
| KubeJS `Fluid.of(...)` | `Fluid.of('minecraft:water', 250)` |

> **Tip:** Bare fluid IDs that exist **only** in the fluid registry (not the item registry) also work, but using `CreateFluid.of(...)`, `CreateFluid.tag(...)`, or `'250x fluid:...'` is strongly recommended for clarity and safety.

---

## Complete Recipe Examples

### Crushing, Milling, Cutting, Pressing & Fan Recipes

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

### Mixing, Compacting, Filling & Emptying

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

### Deploying & Item Application

```js
ServerEvents.recipes(event => {
    // Base item is index 0, held item is index 1
    event.recipes.create.deploying(
        'minecraft:gilded_blackstone',
        ['minecraft:blackstone', '#c:nuggets/gold']
    )

    // Keep the held tool/item without consuming it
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

### Mechanical Crafting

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

### Sequenced Assembly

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
