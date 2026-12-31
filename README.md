<p align="center">
  <img src="assets/superdecor-logo.png" alt="SuperDecor" width="480">
</p>

**SuperDecor** is a decoration framework for **Supermarket Simulator**. It gives players and creators the tools to build the store they want, turning the game into a creative sandbox with a public API for expansion content.

Items can be simple static props, animated decor like a spinning sign or a working clock, lit decor with real lights and twinkling bulbs, light strings you lay yourself, or interactive pieces that respond to the player. It's compatible with the IL2CPP version of the game.

This repo is mostly for creators who want to make expansion content for SuperDecor. My goal is to make it as easy as possible for anyone to create their own SuperDecor packs for release on Nexus or for personal use.

| What | Where |
|---|---|
| **Expansion Pack Generator**, turn a 3D model into a decor pack with no code | **[SuperDecor Expansion Pack Generator](https://leptoon.github.io/superdecor-release/)** |
| **SuperDecor mod**, downloadable builds | [Nexus Mods](https://www.nexusmods.com/supermarketsimulator/mods/1225) |
| **First-party decor content**, official packs by Leptoon | [SuperDecor Christmas Pack](https://www.nexusmods.com/supermarketsimulator/mods/1999) on Nexus Mods, listed in [`packs/`](packs/) |

> **SuperDecor runs on the current version of Supermarket Simulator (Unity 6, IL2CPP).** Download it from
> [Nexus Mods](https://www.nexusmods.com/supermarketsimulator/mods/1225). The Expansion Pack Generator
> above is live, so you can begin building packs with no other tools.

## Make your own decor

There are two ways to build a pack, and both register the same items with the same permanent IDs:

- **No code (the common case).** Open the [Expansion Pack Generator](https://leptoon.github.io/superdecor-release/),
  drop in a `.glb` / `.gltf` / `.fbx` / `.obj` model (static or animated), fill in a name, price, and
  category, and export a `<packId>.zip`. Extract it into its own folder in `<game>/BepInEx/plugins/SuperDecor/Packs/`. No
  Unity, no .NET, nothing to compile. See [Creating packs](docs/CREATING_PACKS.md).
- **With C# (for custom behavior).** When an item needs logic of its own, write a small code pack. Lights,
  particles, sounds and simple actions don't need code from SuperDecor 2.4.0: they are manifest fields. See
  [Code packs](docs/CODE_PACKS.md).

Item IDs are derived deterministically from `packId` and each item's `internalName`, so a player's
placements survive reinstalls and updates. The caveat: renaming a `packId` or an item re-IDs it and
breaks existing saves, so treat those names as permanent once a pack is released. The full rule is in the
[API reference](docs/API_REFERENCE.md#deterministic-ids).

## Documentation

- [In-game features](docs/FEATURES.md): what the mod does and the keybinds.
- [Creating packs](docs/CREATING_PACKS.md): the no-code path, the generator, and asset prep.
- [Code packs](docs/CODE_PACKS.md): building a C# pack, the spawn hook, and a complete example.
- [Pack format reference](docs/MANIFEST_FORMAT.md): every `manifest.json` field and `.glb` naming rule, formats 1 and 2.
- [API reference](docs/API_REFERENCE.md): the manifest schema, the C# API, and the deterministic-ID rules.

## What it does in-game

- Purchase decor from the built-in **SuperDecor Shop**, which presents every installed item by category. (Expansion decor is kept off the vanilla Furnitures page by default; a config option restores it there.)
- Refine placement with two editing modes: **Decor Edit Mode** (select, move, rotate, raise, swap) and **Precision Mode** (on-screen move/rotate/scale gizmos, fine nudging, a numeric panel, undo/redo, and a free-fly camera).
- Animated decor moves on its own; physics decor can be bumped and rolled around the store.
- From 2.4.0: real lights and glowing bulbs with patterns, music and sounds, snow, smoke and sparkle effects, items you use with `E` or the number keys, light strings you drape or wind round a tree, decor for walls, ceilings and tables, and variants grouped in the Shop.
- Add more decor by installing expansion packs.

Full details and the keybinds are in [In-game features](docs/FEATURES.md).

## For players

### Requirements

- Supermarket Simulator v1.7.4 or v1.7.3 for SuperDecor 2.4.1.
- Tobey's BepInEx Pack for Supermarket Simulator, the IL2CPP variant (0.10.0 or later).

### Install the mod

1. Install **Tobey's BepInEx Pack for Supermarket Simulator** (the IL2CPP variant, 0.10.0 or later).
2. Download the latest **SuperDecor** release from [Nexus Mods](https://www.nexusmods.com/supermarketsimulator/mods/1225).
3. Extract it so that the `SuperDecor/` folder lands in `<game>/BepInEx/plugins/`.

### Add expansion packs

Extract a pack's `.zip` into its own folder in `<game>/BepInEx/plugins/SuperDecor/Packs/`, so that the
pack's `manifest.json` ends up at `Packs/<packId>/manifest.json`. On Windows, put the zip in `Packs`,
right-click it, choose Extract All and keep the suggested folder. SuperDecor loads pack folders only, so a
`.zip` left in `Packs` is not read. Installed packs appear in the SuperDecor Shop automatically. To remove a
pack, delete its folder.

## FAQ

**Do I need to code or use Unity to make decor?**
No. The Expansion Pack Generator is a browser tool with no code and nothing to install. You only need C# (a code pack) for behavior of your own that the manifest doesn't cover. Lights, particles, sounds and simple actions are manifest fields from SuperDecor 2.4.0.

**Where do expansion packs go?**
Extract the pack's `.zip` into its own folder in `<game>/BepInEx/plugins/SuperDecor/Packs/`, so its `manifest.json` is at `Packs/<packId>/manifest.json`. It then appears in the SuperDecor Shop. A `.zip` that is not extracted is not loaded.

**Is it save-safe? Will my placed decor persist?**
Yes. Every item carries a stable ID derived from its pack and item names, so placements survive reinstalls and updates, provided a pack does not rename those two values.

**What happens if I remove a pack or the mod?**
Items from a removed pack stop loading, and placements of those specific items are dropped the next time you load. The rest of your store is unaffected. SuperDecor saves your decor after the game's own furniture, so if you remove the whole mod the game still loads all of your other furniture. Save once with 2.4.0 or later before you remove it. Your placed decor stays in the save and comes back when you put SuperDecor back. To remove the mod for good, box up or sell your decor first.

**Will a game update break it?**
SuperDecor loads through BepInEx, and a large game update can break BepInEx mods until they are updated. If decor stops loading after an update, check the Nexus page for a new build.

**Does it work in co-op?**
SuperDecor is built for singleplayer. I do not test co-op and cannot promise it works there. Co-op is on the planned-updates list below.

**Do players who install my pack need anything?**
They need the base SuperDecor mod and Tobey's BepInEx pack. Your pack is a `.zip` they extract into SuperDecor's `Packs` folder.

**Can I share or sell the packs I make?**
Yes. The framework, the generator, and the documentation are Apache 2.0, so you are free to build and distribute packs. The assets in your pack are yours. Please do not reuse the first-party Leptoon assets; those are All Rights Reserved.

**Can I change my pack after I release it?**
Yes, except for `packId` and each item's `internalName`. Those set the permanent in-game IDs; rename them and players lose their placements of that item. Names, prices, models, and everything else are safe to change.

**My item is not showing up. Where should I look?**
Check the SuperDecor Shop first; that is where expansion decor appears. Then confirm the base mod loaded, the pack is in the Packs folder, the model path matches the file on disk, and each `internalName` is unique within the pack. `BepInEx/LogOutput.log` records registration warnings. See [Creating packs](docs/CREATING_PACKS.md) for more.

**Does it affect performance?**
Decor items are just meshes and materials. Keep models reasonable (a few thousand triangles and modest textures), and a normal amount of decor has little impact. Decor lights are real lights, and every light that is on costs frame time. SuperDecor keeps every decor light within 80 m on by default, so nothing pops on as you walk closer. If a store full of lights runs slowly, use fewer lights, or set `Max Active Lights` in the config file (96 or 64 suit slower machines); SuperDecor then keeps the lights nearest to you on. On the High graphics setting, SuperDecor 2.4.1 uses the game's earlier lighting method while you play, so more lamps can light your decor. That can lower your frame rate. If it does, try Medium.

## Planned updates

This is a rough direction, not a promise, and it will change. I will keep this list updated.

- More first-party decor packs.
- Inter-mod compatibility hardening
- Animated textures (scrolling and flipbook materials).
- Co-op testing and support. SuperDecor is built for singleplayer today.
- Snap grid. Added with game update 1.5.0, more testing is needed for SuperDecor integration.
- Select and move multiple items in precision edit mode
- UI polish, more detailed stats and a debug mode for creators
- More options for creators, such as store level requirements and custom pack icons/banners

## Known issues

- In format 1 packs, glass and water render as translucent rather than refractive. From 2.4.0, format 2 packs can use SuperDecor's own glass, water, ice and flame materials.
- A format 1 pack's placement and interaction sounds stay silent. Sounds play from 2.4.0 in format 2 packs.
- Objects don't move with you as you WASD in precision mode
- Some mods break the highlighting system
- Typing a `B` into another mod's text field, such as one on Mod Settings Tool's Mods tab, turns on Decor Edit Mode. Press `B` again after you leave the field to turn it off.

Found something else? [PM me on Nexus Mods](https://forums.nexusmods.com/profile/4786734-leptoon/). Alternatively, report it on the [issues](https://github.com/leptoon/superdecor-release/issues) page here or on the Bugs tab on Nexus.

## Credits

SuperDecor is built on [BepInEx](https://github.com/bepinex/bepinex) and loads through [Tobey's BepInEx Pack for Supermarket Simulator](https://www.nexusmods.com/supermarketsimulator/mods/9). Thanks to those projects and to the Supermarket Simulator modding community.

## License

- **Mod framework code, the Expansion Pack Generator, and documentation:** Apache License 2.0, intended to
  facilitate third-party expansion packs.
- **Decor assets (meshes, textures, icons) authored by Leptoon**, in the base mod or in first-party packs,
  are **All Rights Reserved.** Do not redistribute, alter, or sell them without explicit written
  permission.
- **Third-party expansion packs:** governed by their own authors' licenses.

---

*SuperDecor is not affiliated with or endorsed by the creators of Supermarket Simulator.*
