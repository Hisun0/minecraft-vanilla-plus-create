# Minecraft Vanilla+ Create 6.0

Auto-updating client modpack metadata (`packwiz`) for **Minecraft `1.21.1` + NeoForge `21.1.268`**.  
Contains **93 client mods**, configs, and the Complementary Unbound shaderpack.

## Quick Install (MultiMC / Prism Launcher)

1. Open **MultiMC** or **Prism Launcher** → **Add Instance** → **Import from zip**.
2. Paste this URL:
   ```text
   https://raw.githubusercontent.com/Hisun0/minecraft-vanilla-plus-create/main/VanillaPlus-Create-Prism.zip
   ```
3. Click **OK** → **Launch**.  
   On the first and every subsequent launch, `packwiz` automatically downloads/updates all mods, configs, and shaders.

**Pack URL (`pack.toml`):**
```text
https://raw.githubusercontent.com/Hisun0/minecraft-vanilla-plus-create/main/pack.toml
```

### Notes
- **Java:** Java 21 · **Memory:** `6144 MB` (configured in `instance.cfg`).
- **Keybinds** (via Default Options): `V` voice chat · `B` backpack · `J` new Xaero waypoint.
- **Shaders:** `ComplementaryUnbound_r5.10.1.zip` is pre-installed (enable manually in *Video Settings → Shader Packs*).
- **Configs included:** `modernfix-mixins.properties` (`dynamic_resources=false`), `toastcontrol-client.toml` (recipe toasts disabled), `defaultoptions/keybindings.txt`.

---

## Mod List (93)

### Create & Tech (10)
- **Create** (`6.0.10`) — core kinetics, trains, and Create 6.0 logistics
- **Create Aeronautics** (`1.3.3`) — physics-driven airships, planes, and vehicles
- **Create: Steam 'n' Rails** (`0.2.1`) — expanded trains and rails
- **Create: Bells & Whistles** (`0.4.7`) — train decorations and details
- **Create Crafts & Additions** (`1.7.2`) — electricity, wires, motors, and alternators
- **Create: Enchantment Industry** (`2.4.2`) — XP and enchanting automation
- **Create: Power Loader** (`2.0.5`) — Create chunk loaders
- **Create Ore Excavation** (`1.6.8`) — finite underground ore veins
- **Create Slice & Dice** (`4.3.4`) — Create + Farmer's Delight slicing/cooking automation
- **Create: Central Kitchen** (`2.6.2b`) — deep Create + Farmer's Delight addon automation

### Food, Farming & Seasons (13)
- **Farmer's Delight** (`1.3.4`) — cooking, crops, and meals
- **Brewin' And Chewin'** (`4.5.0`) — cheeses, fermentation, and drinks
- **Dungeon's Delight** (`1.5.2`) — dungeon and mob-based cuisine
- **My Nether's Delight** (`1.10.4.1`) — Nether cooking
- **Ocean's Delight** (`1.0.4`) — ocean cuisine
- **Miner's Delight** (`1.4.5`) — cave cooking and cups
- **End's Delight** (`2.6.1`) — End cuisine
- **Display Delight** (`1.7.0`) — placeable food displays
- **Cooking for Blockheads** (`21.1.26`) — multiblock kitchen and recipe book
- **Spice of Life: Carrot Edition** (`1.16.6`) — food variety grants bonus hearts (server configured up to 20)
- **Serene Seasons** (`10.1.0.9`) — seasons and greenhouse farming
- **EverCrops** (`4.4.1`) — catch-up crop growth in unloaded chunks (required by EverCrops: Farmer's Delight)
- **EverCrops: Farmer's Delight** (`2.0.0`) — catch-up growth for Farmer's Delight crops

### Building, Decor & Social (10)
- **Supplementaries** (`4.1.8`) — vanilla-style decor and utilities
- **Amendments** (`2.3.7`) — vanilla block improvements
- **Macaw's Bridges** (`3.1.2`) — bridges
- **Macaw's Furniture** (`3.4.1`) — furniture
- **Macaw's Lights and Lamps** (`1.1.5`) — lamps, lanterns, and torches
- **Macaw's Paths and Pavings** (`1.1.1`) — paths and pavings
- **WATERFrAMES** (`2.1.23`) — in-game screens and projectors for video/images
- **Exposure** (`1.9.21`) — film cameras, developing, albums, and frames (Create integration)
- **Hold Hands** (`1.0.0`) — hold hands with other players (`Shift + RMB` with empty hands)
- **Customizable Elytra** (`2.2.8`) — custom dyed and patterned elytras

### Exploration, Survival & QoL (11)
- **Waystones** (`21.1.48`) — fast-travel waystones (no cross-dim, XP cost, 5 min hard CD, 15 min soft fatigue CD, warp plate disabled, scrolls moved to loot/expensive return scroll)
- **Sophisticated Backpacks** (`3.26.27.2292`) — upgradeable backpacks
- **Yori3o's Grappling Hooks** (`5.4.0`) — grappling hooks
- **Carry On** (`2.2.7`) — pick up chests and mobs
- **Comforts** (`9.0.5`) — sleeping bags and hammocks
- **Corpse** (`1.1.22`) — lootable corpse on death
- **Charm of Undying** (`9.1.0`) — Curios slot for Totem of Undying
- **Nature's Compass** (`3.4.0`) — biome locator
- **Explorer's Compass** (`3.4.0`) — structure locator
- **Guard Villagers** (`2.4.14`) — armed village guards
- **Simple Voice Chat** (`2.6.22`) — proximity voice chat (`V`)

### World Generation & Trees (4)
- **Dynamic Trees** (`1.7.2`) — dynamic growing trees
- **Dynamic Trees Plus** (`1.3.2`) — extended dynamic trees
- **Dynamic Trees - Terralith** (`1.3.0`) — Terralith tree compatibility
- **Terralith** (`2.6.2`) — overhauled biomes

### Graphics, UI, Audio & Performance (24)
- **Sodium** (`0.8.15`) — rendering optimization
- **Iris Shaders** (`1.8.14-beta.1`) — shader support
- **Colorwheel** (`1.3.3`) — Iris + Create Flywheel + Sable shader compatibility
- **Distant Horizons** (`3.4.1`) — LOD distant rendering
- **ImmediatelyFast** (`1.6.15`) — immediate-mode rendering optimization
- **Entity Culling** (`1.12.3`) — hide occluded entities
- **More Culling** (`1.0.11`) — additional block/leaf culling
- **ModernFix** (`5.28.0`) — startup, memory, and bug fixes
- **FerriteCore** (`7.0.3`) — memory optimization
- **JEI** (`19.76.1.484`) — recipes and Create integration
- **Polymorph** (`1.1.0`) — recipe conflict switcher
- **Jade** (`15.10.6`) — block/entity HUD info
- **Jade Addons** (`6.1.2`) — modded Jade support
- **AppleSkin** (`3.0.9`) — food saturation HUD
- **Xaero's Minimap** (`26.6.0`) — minimap
- **Xaero's World Map** (`1.47.0`) — explored-only world map
- **Advancement Plaques** (`1.6.8`) — stylized advancement popups
- **Toast Control** (`9.0.1`) — hides recipe unlock toasts
- **Controlling** (`19.0.7`) — keybind search and conflict filter
- **Chat Heads** (`0.15.7`) — player heads in chat
- **Default Options** (`21.1.8`) — default keybind presets
- **Sound Physics Remastered** (`1.5.5`) — cave/room reverb and acoustics
- **AmbientSounds 6** (`6.4.1`) — ambient nature audio
- **Inventory Profiles Next** (`2.2.5`) — inventory sorting, profiles, and locked slots

### Libraries & Media (21)
- **Sable** (`2.0.7`) — physics sub-levels library for Create Aeronautics
- **Create: Dragons Plus** (`1.11.9`) — library for Enchantment Industry & Central Kitchen
- **Balm** (`21.0.68`) — library for Waystones & Cooking for Blockheads
- **GlitchCore** (`2.1.0.2`) — library for Serene Seasons
- **Moonlight Lib** (`3.9.6`) — library for Amendments & Supplementaries
- **MezzConfig** (`0.7.6`) — library for JEI
- **Sophisticated Core** (`1.5.52.2544`) — library for Sophisticated Backpacks
- **Lithostitched** (`1.8.1`) — library for Terralith
- **CreativeCore** (`2.13.59`) — library for WATERFrAMES & AmbientSounds
- **WaterVision** (`0.1.0-alpha`) — library for WATERFrAMES
- **WATERMeDIA** (`2.1.36`) — media engine for WATERFrAMES
- **Curios API** (`9.6.1`) — accessory slots API
- **YetAnotherConfigLib (YACL)** (`3.8.2`) — library for Grappling Hooks
- **Kotlin for Forge** (`5.13.0`) — Kotlin language provider (Slice & Dice)
- **RunicLib** (`5.0.7`) — library for Dungeon's Delight
- **Lodestone** (`1.8.2`) — library for Miner's Delight
- **Cloth Config** (`15.0.166`) — library for More Culling & Sound Physics
- **Searchables** (`1.0.2`) — library for Controlling
- **Iceberg** (`1.3.3`) — library for Advancement Plaques
- **Placebo** (`9.9.4`) — library for Toast Control
- **libIPN** (`6.6.3`) — library for Inventory Profiles Next
