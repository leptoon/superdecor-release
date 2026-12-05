# In-game features

What SuperDecor adds to Supermarket Simulator, and how to use it.

## Decor items

SuperDecor lets you purchase and place decorative items throughout your store. The base mod and most expansion packs are cosmetic props, but the framework supports considerably more:

- **Static props:** signs, plants, carts, baskets, bins, and the like.
- **Animated decor:** items that animate on their own, such as a wall clock, a pedestal fan, or a spinning sign. The motion plays automatically once the item is placed; no player setup is required.
- **Interactive decor:** items you can use. A pack can give an item up to three actions: switch its lights, change its bulb pattern, play music, wind up a music box, shake a snow globe, or start a toy train. Code packs can go further: the first-party Showcase aquarium has fish that swim, rising bubbles, and an internal light you can toggle.
- **Lit decor:** lamps, spotlights, light strings and trees with real lights and glowing bulbs. Bulbs can twinkle, chase or fade, and each item comes on when its pack says: always, at dusk when the street lamps come on, while the store is open, or by its own switch.
- **Decor with sound and effects:** music, sounds that play when you place or use an item, and particles such as snow, smoke, sparkles and embers.
- **Physics decor:** props with genuine physics that you can bump and roll around the store, like the example Orange Physics Ball. The framework holds them steady while you reposition them and restores their resting place when you reload.

## Buying decor: the SuperDecor Shop

Expansion decor is purchased through the **SuperDecor Shop**, a browsing overlay you open from the in-game market computer. It presents every installed item, organized by category, with a detail panel for the current selection, and it adds your choices to the cart and checks out through the game's standard purchase flow. The Shop reads whatever packs you have installed, so newly added packs appear without any configuration.

By default, expansion decor is kept off the vanilla Furnitures page, so the Shop is its single, uncluttered home. If you would rather browse it alongside the stock furniture as well, set `Show Decor Only In SuperDecor Shop` to `false` in the `[SuperDecor Shop]` section of the config file.

## Placing and editing decor

Placed decor behaves like any other furniture. On top of the game's placement, SuperDecor provides two editing modes for precise control.

### Decor Edit Mode (press B)

The primary mode for adjusting items already placed in your store. While it is active:

- Aim at a placed item and **Left-Click** to select it for editing, or to switch your selection to a different item.
- Adjust its **height**, **anchor it to or release it from** the surface, and **rotate** it.
- **Fine-nudge** the item along the surface with the arrow keys (and `Y` / `U` along the surface normal).
- The item you are aiming at is outlined. Press **H** to cycle the outline between aimed, all, and off.

Press **B** again with empty hands to leave Decor Edit Mode.

### Precision Mode (press G)

A sub-mode of Decor Edit Mode for exact placement. While editing an item, press **G** for on-screen **move, rotate, and scale gizmos** plus a numeric panel with **undo and redo** and snapping. The camera detaches for free navigation: **WASD** moves you across the floor, **Space** and **Z** ascend and descend (a creative-style fly, with no gravity), and **holding the middle mouse button** lets you look around freely with no screen-edge limit. Press **Esc** or right-click to return to Decor Edit Mode; an airborne exit settles gently back to the ground.

### Keybinds

| Key | When | Action |
|---|---|---|
| `B` | anytime | Toggle Decor Edit Mode. With an item held, the first press releases it in place; a second press (empty hands) closes the mode. |
| Left-Click | Decor Edit Mode, empty hands | Select the item you are aiming at. |
| `G` | editing an item | Toggle Precision Mode (gizmos and numeric panel). |
| `H` | Decor Edit Mode | Cycle the outline: aimed, all, off. |
| Arrow keys, `Y`, `U` | item held | Fine-nudge along the surface and its normal (hold a modifier for a coarser step). |
| Scroll, `Q`, `E` | item held | Rotate (hold `Alt` to pitch, `Ctrl` for 45-degree steps). |
| `Tab` | item held | Anchor to, or release from, the surface. |
| Right-Click | item held | Two-stage: anchor, then commit. In Precision Mode, the first right-click exits Precision Mode. |
| `WASD`, `Space`, `Z`, MMB | Precision Mode | Free navigation: WASD moves, Space and Z fly up and down, hold the middle mouse button to look around. |
| `Esc` | layered | Step back one layer at a time: Precision Mode, then Decor Edit Mode, then the game menu. |
| `F4` | anytime | Show or hide the edit-mode info bar (returns to shown on restart). |
| Quick press of Use (Left-Click) | aiming at decor that has actions, empty hands | Run the item's first action. Holding Use still picks the item up. |
| `1`, `2`, `3` | aiming at decor that has actions, empty hands | Run the item's action 1, 2 or 3. |

Light-string kits have their own keys while you lay a string; see [Light strings](#light-strings-and-the-roofline).

## Using decor items

Aim at a placed item that has actions, with empty hands, and a line under the game's own hint lists them with their keys, for example `[LMB] [1] Shake   [2] Play / stop music`. The line is in your game language.

- A quick press of the game's Use (left mouse button unless you changed it in the game's settings) runs action 1.
- The number keys `1`, `2` and `3` run actions 1, 2 and 3. You can change these keys in the `[Decor Actions]` section of the config file.
- Holding Use picks the item up to move it, as before.

Actions don't run in Decor Edit Mode or Precision Mode, while you hold or place something, or while a menu, the computer or a text field is open. On a gamepad, a quick press of Use runs action 1.

Whether an item's lights are switched off and which pattern it shows are saved with your store.

### The decor light timer

Some items are timers for all decor lights. While one is placed, the decor lights that follow it switch on and off on its schedule, for example at dusk, while the store is open, or from dusk until closing. Its action switches all of them by hand until the schedule next changes. With several timers placed, the one placed last is in charge. Box it up and the one placed before it takes over; with no timer left, the decor lights stay on until you switch them.

## Lights

Decor lights are real lights: they light the floor, the walls and the shelves around them, and bulbs glow in their own colours by day and by night. SuperDecor keeps their cost down the way the game handles its street lamps: lights near you stay on, farther ones fade out, and only the nearest few cast shadows. If your frame rate drops in a store full of lights, lower `Max Active Lights` in the `[Decor Lights]` section of the config file. 96 is the default and 64 suits slower machines.

A light without shadows also shines through thin walls and floors, the same as the game's own lamps, so keep lit decor a little away from walls you don't want lit from behind.

## Light strings and the roofline

A light-string kit is bought and placed like any other decor. When you place it from its box, the string tool opens:

| Key | Action |
|---|---|
| Left-Click | Drape: add an anchor point where you aim. Spiral: pick the tree (or other item) to wind the string around. |
| `Backspace` | Remove the last anchor. |
| Scroll | Drape: more or less sag. Spiral: more or fewer turns. |
| `M` | Switch between drape and spiral, when the kit offers both. |
| Right-Click or `Enter` | Finish the string. |
| `Esc` | Cancel. A new string is dropped and the kit stays where you put it. |
| `Ctrl+Z`, `Ctrl+Y` | Undo and redo inside the tool. |

Each kit covers a set length of string; the tool stops an anchor where the string runs out. The kit item is the string's handle. Pick it up in Decor Edit Mode and put it down again to reopen its string in the tool. Box it up, sell it or trash it, and the string goes with it. In Decor Edit Mode with empty hands, `Ctrl+Z` and `Ctrl+Y` undo and redo a whole string.

A roofline kit needs no drawing. About a second after you place it, its lights run along the top edge of your store, and they fit the outline again when the store grows: after an expansion, or a new floor with SuperStructures.

## Walls, ceilings and tables

Decor made for a wall hangs on walls, ceiling decor hangs from the ceiling, and table decor stands on table tops. Each kind places only on its own surface; everything else stands on the floor as before.

## Variants in the Shop

Items that come in several versions, such as colours or sizes, show as one card in the SuperDecor Shop with the number of options in its corner. Pick a version in the detail panel, then add it to the cart.

## Expansion packs

Anyone can add more decor through expansion packs. To install one, extract its `.zip` into its own folder in `<game>/BepInEx/plugins/SuperDecor/Packs/`, so the pack's `manifest.json` is at `Packs/<packId>/manifest.json`. SuperDecor loads pack folders only. Installed packs appear in the SuperDecor Shop automatically.

Packs that use lights, sounds, actions, strings or the other 2.4.0 features need SuperDecor 2.4.0 or later. An older SuperDecor skips such a pack and names it in `BepInEx/LogOutput.log`; packs made for earlier versions keep working.

To create your own, see [Creating packs](CREATING_PACKS.md) (no code) and [Code packs](CODE_PACKS.md) (custom C#).

## Save compatibility

Each decor item carries a permanent in-game ID derived from its pack and item names, so the decor you place persists across reinstalls and game updates. What SuperDecor adds on top of the game's own furniture data (light strings, switched-off lights, patterns, the timer in charge, an advent calendar's day) is kept in its own file next to the game's save. See [Save-safe naming](API_REFERENCE.md#deterministic-ids) in the API reference for the details that matter to pack authors.
