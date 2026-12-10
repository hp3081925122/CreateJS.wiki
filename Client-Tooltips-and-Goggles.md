**Language:** **English** | [简体中文](Client-Tooltips-and-Goggles-zh)

# Client Tooltips, Engineer's Goggles & ProbeJS

All client UI events live in **`kubejs/client_scripts/`** and support **client script hot reload** (e.g. `/kubejs reload client_scripts` or `F3 + T`). CreateJS automatically restores previous vanilla/mod tooltips before re-applying your overrides.

---

## 1. Create Palette Item Tooltips (`CreateEvents.tooltip`)

Attach Create's native Hold-Shift summary/condition/behaviour tooltip style or dynamic tooltip modifiers to any item — including vanilla items, modded items, and your own KubeJS custom items.

### Methods

| Method | Description |
| --- | --- |
| `event.describe(itemId, palette?)` | Attaches Create `ItemDescription` using the item's own lang keys (`item.<ns>.<path>.tooltip.*`) |
| `event.useKey(itemId, translationKey, palette?)` | Attaches Create `ItemDescription` using a custom lang key prefix |
| `event.referKey(itemId, targetItemId, palette?)` | Reuses another item's Create tooltip description |
| `event.modify(itemId, (stack, lines, flag) => void)` | Appends or mutates tooltip `Component` lines dynamically |

### Built-in Palette Names

Default palette is `'standard'`. Supported values:

`'standard'`, `'blue'`, `'green'`, `'yellow'`, `'red'`, `'purple'`, `'gray'`, `'all_gray'`, `'gray_and_blue'`, `'gray_and_white'`, `'gray_and_gold'`, `'gray_and_red'`

### Example

```js
// kubejs/client_scripts/create_tooltips.js
CreateEvents.tooltip(event => {
    // Use item's own lang keys with Create's blue palette
    event.describe('kubejs:reinforced_crate', 'blue')

    // Point to a custom translation key prefix
    event.useKey('minecraft:lodestone', 'tooltip.kubejs.magnetic_core', 'gray_and_gold')

    // Reuse an existing Create item's description
    event.referKey('kubejs:diamond_sandpaper', 'create:sand_paper', 'standard')

    // Dynamically append formatted lines
    event.modify('minecraft:compass', (stack, lines, flag) => {
        lines.add(Text.aqua('Calibrated for Create Railways'))
    })
})
```

### Lang File Format for `describe` / `useKey`

Create reads standard Ponder/Create tooltip translation keys (in `kubejs/assets/<namespace>/lang/en_us.json` or `zh_cn.json`):

```json
{
  "item.kubejs.reinforced_crate.tooltip.summary": "A _heavy-duty_ logistics package built for _high-throughput_ factory lines.",
  "item.kubejs.reinforced_crate.tooltip.condition1": "When Right-Clicked",
  "item.kubejs.reinforced_crate.tooltip.behaviour1": "Unpacks all stored items into the world."
}
```

---

## 2. Engineer's Goggles Hover Panels (`CreateEvents.goggleTooltip`)

Add native Create Engineer's Goggles overlay info panels to **any** block or block entity (vanilla or modded).

### Registration Methods

| Method | Requires Goggles? | Target |
| --- | --- | --- |
| `event.forBlock(blockId, ctx => void)` | Yes (wearing Engineer's Goggles) | Block ID |
| `event.forBlockAlways(blockId, ctx => void)` | No (always shown on look) | Block ID |
| `event.forBlockEntity(blockEntityTypeId, ctx => void)` | Yes (wearing Engineer's Goggles) | `BlockEntityType` ID |
| `event.forBlockEntityAlways(blockEntityTypeId, ctx => void)` | No (always shown on look) | `BlockEntityType` ID |

### `GoggleContext` (`ctx`) Members

| Member | Type / Signature | Description |
| --- | --- | --- |
| `ctx.level` | `Level` | Client level |
| `ctx.pos` | `BlockPos` | Looked-at block position |
| `ctx.state` | `BlockState` | Looked-at block state |
| `ctx.blockEntity` | `BlockEntity \| null` | Block entity if present |
| `ctx.blockEntityData` | `CompoundTag` | Serialized block entity NBT (`saveWithoutMetadata`) |
| `ctx.wearingGoggles` | `boolean` | Whether the player is wearing Engineer's Goggles |
| `ctx.sneaking` | `boolean` | Whether the player is crouching |
| `ctx.lines` | `List<Component>` | Raw tooltip component list |
| `ctx.blankLine()` | `void` | Adds an empty separator line |
| `ctx.header(title)` | `void` | Adds an indented white header component |
| `ctx.headerKey(key)` | `void` | Adds an indented white translatable header |
| `ctx.line(text)` | `void` | Adds an indented component line |
| `ctx.lineKey(key, ...args)` | `void` | Adds an indented gray translatable line |
| `ctx.stat(labelKey, value)` | `void` | Adds a gray label + aqua value stat line |

### Example

```js
// kubejs/client_scripts/create_goggles.js
CreateEvents.goggleTooltip(event => {
    event.forBlock('minecraft:furnace', ctx => {
        ctx.header(Text.literal('Furnace Telemetry'))
        let lit = ctx.state.getValue(Java.loadClass('net.minecraft.world.level.block.AbstractFurnaceBlock').LIT)
        ctx.stat('Status:', lit ? 'Active' : 'Idle')
        if (ctx.sneaking) {
            ctx.line(Text.gray(`Pos: ${ctx.pos.x}, ${ctx.pos.y}, ${ctx.pos.z}`))
        }
    })
})
```

---

## 3. ProbeJS & IDE Autocompletion

CreateJS ships with:
- Bundled `docs/createjs.d.ts` registered via `probejs.documents.txt` so ProbeJS automatically loads rich TypeScript definitions for `CreateEvents`, `CreateItem`, `CreateFluid`, `CreateLogistics`, `CreateRailways`, and all builders.
- Automatic registration of all Create 6.0 `AllDataComponents` into KubeJS's `DataComponentTypeInfoRegistry` for component validation and autocompletion.
- Compiled with `-parameters` so ProbeJS displays readable Java parameter names.
