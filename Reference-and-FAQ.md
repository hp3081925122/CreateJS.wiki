**Language:** **English** | [简体中文](Reference-and-FAQ-zh)

# Reference Matrix & FAQ

## Complete `CreateEvents` Matrix

| Event | Script Folder | Reloadable? | Cancellable? | Category |
| --- | --- | --- | --- | --- |
| `CreateEvents.boilerHeatHandler` | `startup_scripts` | Restart | No | Classic |
| `CreateEvents.pipeFluidEffect` | `startup_scripts` | Restart (tags auto-refresh) | No | Classic |
| `CreateEvents.spoutHandler` | `startup_scripts` | Restart | No | Classic |
| `CreateEvents.fanProcessing` | `startup_scripts` | Restart | No | Create 6.0 Registry |
| `CreateEvents.fanProcessingRules` | `server_scripts` | Yes (`/reload`) | No | Create 6.0 Rules |
| `CreateEvents.stress` | `startup_scripts` or `server_scripts` | Yes (when in `server_scripts`) | No | Create 6.0 Stress |
| `CreateEvents.blazeBurnerFuel` | `server_scripts` | Yes (`/reload`) | No | NeoForge DataMap |
| `CreateEvents.potatoAmmo` | `server_scripts` | World Load / Restart | No | Datapack Registry |
| `CreateEvents.armInteraction` | `startup_scripts` | Restart | No | Create 6.0 Registry |
| `CreateEvents.contraptionBehaviour` | `startup_scripts` | Restart | No | Create 6.0 Behaviour |
| `CreateEvents.pipeFluidFlow` | `server_scripts` | Yes (`/reload`) | Clear via `clearResult()` | Runtime Fluid Event |
| `CreateEvents.pipeFluidSpill` | `server_scripts` | Yes (`/reload`) | Clear via `clearResult()` | Runtime Fluid Event |
| `CreateEvents.displayLink` | `startup_scripts` | Restart | No | Create 6.0 Registry |
| `CreateEvents.schematic` | `startup_scripts` | Restart | No | Create 6.0 Hooks |
| `CreateEvents.portalTrack` | `startup_scripts` | Restart | No | Create 6.0 Registry |
| `CreateEvents.unpackingHandler` | `startup_scripts` | Restart | No | Logistics Registry |
| `CreateEvents.inventoryIdentifier` | `startup_scripts` | Restart | No | Logistics Registry |
| `CreateEvents.itemAttribute` | `startup_scripts` | Restart | No | Logistics Registry |
| `CreateEvents.packagerSend` | `server_scripts` | Yes (`/reload`) | **Yes** | Logistics Runtime |
| `CreateEvents.packagerUnpack` | `server_scripts` | Yes (`/reload`) | **Yes** | Logistics Runtime |
| `CreateEvents.frogportTransfer` | `server_scripts` | Yes (`/reload`) | No | Logistics Runtime |
| `CreateEvents.trackGraphMerge` | `server_scripts` | Yes (`/reload`) | No | Railway Runtime |
| `CreateEvents.trainArrive` | `server_scripts` | Yes (`/reload`) | No | Railway Runtime |
| `CreateEvents.trainDepart` | `server_scripts` | Yes (`/reload`) | No | Railway Runtime |
| `CreateEvents.trainDerail` | `server_scripts` | Yes (`/reload`) | No | Railway Runtime |
| `CreateEvents.basinRecipeComplete` | `server_scripts` | Yes (`/reload`) | **Yes** (`event.before`) | Machine Runtime |
| `CreateEvents.deployerActivate` | `server_scripts` | Yes (`/reload`) | **Yes** | Machine Runtime |
| `CreateEvents.spoutFill` | `server_scripts` | Yes (`/reload`) | **Yes** | Machine Runtime |
| `CreateEvents.contraptionAssemble` | `server_scripts` | Yes (`/reload`) | **Yes** (+ `cancelReason`) | Contraption Runtime |
| `CreateEvents.contraptionDisassemble` | `server_scripts` | Yes (`/reload`) | No | Contraption Runtime |
| `CreateEvents.tooltip` | `client_scripts` | Yes (client reload) | No | Client UI |
| `CreateEvents.goggleTooltip` | `client_scripts` | Yes (client reload) | No | Client UI |

---

## Global Bindings & Item Builders Summary

- **Global Bindings**: `CreateItem`, `CreateProcessingOutput` (alias), `CreateFluid`, `CreateLogistics`, `CreateRailways`
- **Item Builders (`StartupEvents.registry('item', ...)`)**: `create:sequenced_assembly`, `create:sandpaper`, `create:package`
- **Recipe Components**: `create:processing_output`, `create:sized_fluid_ingredient`, `create:heat_condition`

---

## Frequently Asked Questions (FAQ)

### Why did startup stop with `Conflict detected: legacy mod 'kubejs_create'`?
CreateJS is a full drop-in replacement for the discontinued `KubeJS Create` (`kubejs_create`) mod and registers the same `CreateEvents` namespace, Create recipe schemas, and item builders. Remove `kubejs_create` from your `mods/` folder to avoid duplicate registration conflicts.

### Why didn't my `CreateEvents.potatoAmmo` change appear after `/reload`?
In Minecraft 1.21.1, Create's `potato_projectile/type` is a dynamic datapack registry loaded into `RegistryAccess` when a world starts. Changes to `CreateEvents.potatoAmmo` take effect after re-entering the world or restarting the server. In contrast, `CreateEvents.stress`, `CreateEvents.blazeBurnerFuel`, `CreateEvents.fanProcessingRules`, and recipes all reload live with `/reload`.

### Why can't I write to `global` inside `server_scripts`?
That is a standard KubeJS 7 rule: `global` is frozen/read-only for `server_scripts` to keep script contexts isolated. To share runtime state inside `server_scripts`, use `server.persistentData` or script-scoped variables.

### Do the runtime Mixin events hurt server TPS when unused?
No. Every runtime hook in CreateJS checks `CreateEvents.<EVENT>.hasListeners()` first and immediately short-circuits with zero object allocation when no script listens to that event. CreateJS also strictly avoids per-tick polling hooks.

### What license does CreateJS use?
CreateJS is licensed under the **MIT License** — free to include in modpacks, fork, and contribute to. See [LICENSE](https://github.com/hp3081925122/CreateJS/blob/1.21.1-neoforge/LICENSE).
