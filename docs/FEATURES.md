# In-game features

What SuperDecor adds to Supermarket Simulator, and how to use it.

## Decor items

SuperDecor lets you purchase and place decorative items throughout your store. The base mod and most expansion packs are cosmetic props, but the framework supports considerably more:

- **Static props:** signs, plants, carts, baskets, bins, and the like.
- **Animated decor:** items that animate on their own, such as a wall clock, a pedestal fan, or a spinning sign. The motion plays automatically once the item is placed; no player setup is required.
- **Interactive decor:** items you can use. A pack can give an item up to three actions: switch its lights, change its bulb pattern, play music, wind up a music box, shake a snow globe, or start a toy train. SuperDecor adds the switch and the auto lights option to the menu of every lit item, Next song to an item with two or more songs, and Flip bulbs to a string kit with bulbs. Code packs can go further: the first-party Showcase aquarium has fish that swim, rising bubbles, and an internal light you can toggle.
- **Lit decor:** lamps, spotlights, light strings and trees with real lights and glowing bulbs. Bulbs can twinkle, chase or fade. Any lit decor can be switched on or off at any time of day. Its auto lights switch it on by themselves at dusk (or while the store is open, as its pack sets), and its menu turns them on or off.
- **Decor with sound and effects:** music, sounds that play when you place or use an item, and particles such as snow, smoke, sparkles and embers. Decor that plays music can change songs from its menu, decor with sounds can be muted, and a fire can be put out and lit again.
- **Physics decor:** props with genuine physics that you can bump and roll around the store, like the example Orange Physics Ball. The framework holds them steady while you reposition them and restores their resting place when you reload.

## Buying decor: the SuperDecor Shop

Expansion decor is purchased through the **SuperDecor Shop**, a browsing overlay you open from the in-game market computer. It presents every installed item, organized by category, with a detail panel for the current selection, and it adds your choices to the cart and checks out through the game's standard purchase flow. The Shop reads whatever packs you have installed, so newly added packs appear without any configuration. A scroll bar beside the list moves through long categories, and an item's detail panel starts with a few short lines on where it goes and what it does, such as when its lights come on or how long its string can be. The category tabs wrap onto more rows when they do not fit. After 9 PM, when the game takes no more orders, the Shop says it is closed.

By default, expansion decor is kept off the vanilla Furnitures page, so the Shop is its single, uncluttered home. If you would rather browse it alongside the stock furniture as well, set `Show Decor Only In SuperDecor Shop` to `false` in the `[SuperDecor Shop]` section of the config file.

## Placing and editing decor

Placed decor behaves like any other furniture. On top of the game's placement, SuperDecor provides two editing modes for precise control.

### Decor Edit Mode (press B)

The primary mode for adjusting items already placed in your store. While it is active:

- Aim at a placed item and **Left-Click** to select it for editing, or to switch your selection to a different item.
- **Rotate** it, **anchor it to or release it from** the surface, and adjust its **height** while it is anchored.
- **Right-Click** to put it down where it is, or press `C` to put it back in its box.
- The item you are aiming at is outlined. Press **H** to cycle the outline between aimed, all, and off.

Press **B** or right-click with empty hands to leave Decor Edit Mode.

### Precision Mode (press G)

A sub-mode of Decor Edit Mode for exact placement. While editing an item, press **G** for on-screen **move, rotate, and scale gizmos** plus a numeric panel with **undo and redo** and snapping. The arrow keys nudge the item along its surface, `Y` nudges it out and `U` nudges it in. The decor item under the mouse cursor is outlined: click it to edit that one next, and the item you were editing stays where it is. The camera detaches for free navigation: **WASD** moves you across the floor, **Space** and **Z** ascend and descend (a creative-style fly, with no gravity), and **holding the middle mouse button** lets you look around freely with no screen-edge limit. Press **Esc** or right-click to return to Decor Edit Mode; an airborne exit settles gently back to the ground.

### Keybinds

| Key | When | Action |
|---|---|---|
| `B` | anytime | Toggle Decor Edit Mode. With an item held, the first press releases it in place; a second press (empty hands) closes the mode. |
| Left-Click | Decor Edit Mode, empty hands | Select the item you are aiming at. |
| Left-Click | item held | Put the item down. Aimed at another decor item, the same click selects that one. |
| Left-Click | Precision Mode, cursor on another decor item | Edit that item next. |
| `G` | editing an item | Toggle Precision Mode (gizmos and numeric panel). |
| `H` | Decor Edit Mode | Cycle the outline: aimed, all, off. |
| Arrow keys, `Y`, `U` | Precision Mode | Fine-nudge along the surface, out from it and into it (hold `Ctrl` for a coarser step). |
| Scroll, `Q`, `E` | item held | Rotate (hold `Alt` to pitch, `Ctrl` for 45-degree steps). |
| `Shift` with Scroll, `Q` or `E` | anchored item held | Raise or lower the item. |
| `Backspace` | item held | Reset the item's rotation and height. |
| `Tab` | item held | Anchor to, or release from, the surface. |
| Right-Click | item held | Put the item down where it is. In Precision Mode, the first right-click exits Precision Mode. |
| Right-Click | Decor Edit Mode, empty hands | Leave Decor Edit Mode. |
| `C` | item held | Put the item back in its box (the game's own key). |
| `WASD`, `Space`, `Z`, MMB | Precision Mode | Free navigation: WASD moves, Space and Z fly up and down, hold the middle mouse button to look around. |
| `Esc` | layered | Step back one layer at a time: Precision Mode, then Decor Edit Mode, then the game menu. |
| `F4` | anytime | Show or hide the edit-mode info bar (returns to shown on restart). |
| `E`, tap | aiming at decor that has actions, empty hands | Run the item's first action. |
| `E`, hold | aiming at decor that has actions, empty hands | Open the item's menu when it has two or more actions; run its only action otherwise. |
| `1`, `2`, `3` | aiming at decor that has actions, empty hands | Run the item's action 1, 2 or 3. |

Light-string kits have their own keys while you lay a string; see [Light strings](#light-strings).

## Using decor items

Aim at a placed item with empty hands and tap `E`, or press `1`, `2` or `3`, to switch its lights, change its pattern, play music, wind it up, shake it or start it. Hold `E` for the item's menu of everything it can do, in your game language.

- Tap `E` to run the item's first action.
- Hold `E` to open the item's menu when it has two or more actions, then click an action or press its number (`1` to `9`). The X, a right click or `Esc` closes the menu; `Esc` also opens the game's pause menu. An item with only one action runs it when you let go.
- The number keys `1`, `2` and `3` run actions 1, 2 and 3. You can change the use key and these keys in the `[Decor Actions]` section of the config file.
- The game's Use (the left mouse button) works as it does in the game: holding it picks the item up to move it.

Actions don't run in Decor Edit Mode or Precision Mode, while you hold or place something, or while a menu, the computer or a text field is open. Actions have no gamepad button yet.

Whether an item's lights are on, its auto lights, its song, whether it is muted and which pattern it shows are saved with your store.

### The decor light timer

Some items are timers for all decor lights. While one is placed, the decor lights that follow it switch on and off on its schedule, for example at dusk, while the store is open, or from dusk until closing. Its action switches all of them by hand until the schedule next changes. With several timers placed, the one placed last is in charge. Box it up and the one placed before it takes over; with no timer left, the decor lights stay on until you switch them.

## Lights

Decor lights are real lights: they light the floor, the walls and the shelves around them, and bulbs glow in their own colors by day and by night. SuperDecor keeps their cost down the way the game handles its street lamps: farther lights fade out, and only the nearest few cast shadows. Every light within 80 m is on by default, so nothing pops on as you walk closer. If your frame rate drops in a store full of lights, use fewer lights, or set `Max Active Lights` in the `[Decor Lights]` section of the config file (96 or 64 suit slower machines); SuperDecor then keeps the lights nearest to you on.

On the High graphics setting, SuperDecor 2.4.1 uses the game's earlier lighting method while you play. This lets more lamps light your decor and can lower your frame rate. Your `Max Active Lights` setting still applies. If the game runs slowly or decor looks dark on High, try Medium.

A light without shadows also shines through thin walls and floors, the same as the game's own lamps, so keep lit decor a little away from walls you don't want lit from behind.

## Light strings

A light-string kit is bought and placed like any other decor. When you place it from its box, the string tool opens:

| Key | Action |
|---|---|
| Left-Click | Drape: add a point where you aim. Spiral: pick the tree (or other item) to wind the string around. |
| `Backspace` | Remove the last point. |
| Scroll | Drape: more or less droop. Spiral: more or fewer turns. |
| `N` | Switch between drape and spiral, when the kit offers both. |
| `V` | Turn the bulbs the other way up, for a string with bulbs. |
| Right-Click or `Enter` | Finish the string. |
| `Esc` | Cancel. A new string is dropped and the kit stays where you put it. |
| `Ctrl+Z`, `Ctrl+Y` | Undo and redo inside the tool. |

A panel shows the next step, every key and how much string is left, for example "12.4 m of 30 m". Each kit covers a set length of string, 30 m unless its pack sets another (up to 200 m). The tool stops a point where the string runs out and shows the part it can't reach in red. Laid along the ground, a floor or a counter top, a string lies flat with its bulbs pointing up. Flip bulbs in the kit's menu turns the bulbs of a string already laid the other way up; the parts lying on the ground keep their bulbs up. A pack can give every bulb of a string its own small light, which throws a soft spot of the bulb's color on the wall behind it. The kit item is the string's handle. Pick it up in Decor Edit Mode and put it down again to reopen its string in the tool. Box it up, sell it or trash it, and the string goes with it. In Decor Edit Mode with empty hands, `Ctrl+Z` and `Ctrl+Y` undo and redo a whole string.

## Walls, ceilings and tables

Decor made for a wall hangs on walls, ceiling decor hangs from the ceiling, and table decor stands on the floor or on table, shelf and counter tops. Each kind places only where it fits: aim somewhere else and its outline turns red, with a line under the crosshair saying where it goes. Everything else stands on the floor as before. Wall decor also goes on the store's windows, from outside or inside: it sits on the glass and can always be picked up and used again.

## Variants in the Shop

Items that come in several versions, such as colors or sizes, show as one card in the SuperDecor Shop with the number of options in its corner. Pick a version in the detail panel, then add it to the cart.

## Expansion packs

Anyone can add more decor through expansion packs. To install one, extract its `.zip` into its own folder in `<game>/BepInEx/plugins/SuperDecor/Packs/`, so the pack's `manifest.json` is at `Packs/<packId>/manifest.json`. SuperDecor loads pack folders only. Installed packs appear in the SuperDecor Shop automatically.

Packs that use lights, sounds, actions, strings or the other 2.4.0 features need SuperDecor 2.4.0 or later. An older SuperDecor skips such a pack and names it in `BepInEx/LogOutput.log`; packs made for earlier versions keep working.

To create your own, see [Creating packs](CREATING_PACKS.md) (no code) and [Code packs](CODE_PACKS.md) (custom C#).

## Save compatibility

Each decor item carries a permanent in-game ID derived from its pack and item names, so the decor you place persists across reinstalls and game updates. What SuperDecor adds on top of the game's own furniture data (light strings, each item's switch and auto lights, patterns, songs, mute, the timer in charge, an advent calendar's day) is kept in its own file next to the game's save. See [Save-safe naming](API_REFERENCE.md#deterministic-ids) in the API reference for the details that matter to pack authors.

SuperDecor saves your decor after the game's own furniture, so if you remove SuperDecor the game still loads all of your other furniture. Save once with 2.4.0 or later before you remove it. Your placed decor stays in the save and comes back when you put SuperDecor back. To remove the mod for good, box up or sell your decor first.
