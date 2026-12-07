# Creating packs (no code)

This is the path most people will take, you have a 3D model and want it to appear in Supermarket Simulator as
a purchasable, placeable decoration, without writing any C#, installing Unity, or installing the .NET SDK. If
you can export a `.glb` (or even just an `.fbx` or `.obj`), you can make a pack.

If you need scripted behavior of your own, see [Code packs](CODE_PACKS.md) instead. Everything else is
data, and data packs cover it: meshes, materials, textures, placement rules, price, and animation, and from
SuperDecor 2.4.0 also real lights, glowing bulbs with patterns, sounds, particles, actions the player can
run (switch the lights, play music, shake a snow globe), light strings, and wall, ceiling and table
placement. See [What format 2 adds](#what-format-2-adds).

## The idea: a pack is data, not a program

A decor item is a set of values: a name, a price, a model file, a few placement settings. The framework
already implements the behavior (collision, placement, move, rotate, height adjust, box-up, selling at
50%); your pack just selects that behavior with data. So a pack is a folder of files described by one
`manifest.json`. No compiled DLL is required.

```
com.yourname.yourpack/
  manifest.json                 the file that describes your pack and its items
  models/coffee_machine.glb     your 3D model (mesh, material, and textures in one .glb)
  icons/coffee_machine.png      optional store icon (the generator can render this for you)
```

Release that folder's contents as a `.zip`. Players extract it into its own folder in `BepInEx/plugins/SuperDecor/Packs/`.

## The recommended path: the Expansion Pack Generator

The [Expansion Pack Generator](https://leptoon.github.io/superdecor-release/) is a free browser tool. No
install, no account, nothing leaves your machine.

1. Open the generator.
2. Set your **pack details**: a name, your author name, a version, and a **pack id** in reverse-domain
   form (`com.yourname.yourpack`). Lock the pack id. It is permanent once you release (see
   [The two names you can never change](#the-two-names-you-can-never-change)).
3. For each item, click **Add item** and drop in your model (`.glb`, `.gltf`, `.fbx`, or `.obj`, plus any
   loose texture files). The tool converts it to a single `.glb` with the textures embedded, so you never
   have to pick a format.
4. Fill in the short form: display name, description, price, category, a base reference (pick by
   footprint), and placement tags.
5. The tool renders a store **icon** for you automatically. You can upload your own instead.
6. If your model is **animated**, enable **autoplay** and select the clip in the Animation section. (The
   section only appears when your file actually contains an animation. If it is missing, your export
   dropped the clip; see [Asset tips](#asset-tips).)
7. Optional, for SuperDecor 2.4.0 and later: the **Lights** tab sets when the model's lights are on and
   makes its bulbs glow in patterns; the **Effects** tab adds particles, sounds, actions, a light timer and
   day states; the **Strings** tab makes an item a light-string kit and holds the pack's string styles;
   **Placement** has the wall, ceiling and table surfaces; **Basics** groups items as Shop variants.
8. Click **Export data pack**. You get a `<packId>.zip`. Extract it into its own folder,
   `<game>/BepInEx/plugins/SuperDecor/Packs/<packId>/`.

To change a pack later, open it in the generator again: its folder (an installed pack's folder in `Packs/` works) or its
`.zip`. The generator keeps nothing between visits, so export before you close the page. It asks first if you try to
leave with unsaved changes.

The generator can author every supported manifest field, including material tints, sounds, scaling, pack
dependencies, and a custom base reference. It marks the pack as format 2 only when you use a 2.4.0
feature, so a simple pack keeps loading on older SuperDecor versions. For the full field list, see the
[pack format reference](MANIFEST_FORMAT.md).

## The two names you can never change

Two values become a permanent in-game ID:

- `packId` (per pack), for example `com.yourname.cafepack`.
- `internalName` (per item), for example `espresso_machine`.

The framework turns `packId` plus `internalName` into the item's permanent ID. That ID is written into a
player's save when they place your item. **If you rename either in a later version, the item gets a new ID
and players who placed the old one will see it vanish from their saved stores.** Pick these two carefully,
once, and treat them as permanent. Display names, descriptions, prices, and even the model file are safe
to change anytime. Only the two ID inputs are frozen. Full rules: [Save-safe naming](API_REFERENCE.md#deterministic-ids).

Use reverse-domain form for `packId` and `lowercase_with_underscores` for `internalName`, unique within
your pack.

## Choosing a base reference

The base reference tells the framework which existing furniture your item should behave like, and that
choice also sets the item's delivery box size. You do not set box size separately. Start with a small,
medium, or large base that roughly matches your item's footprint, then test in-game and adjust. Common
references are `2` (small), `3` (medium), and `4` (large).

## Asset tips

### Model

- A single `.glb` carries the mesh, the PBR material, and the textures together, which is why it is the
  no-fuss format. Export `.glb` from Blender (File, Export, glTF 2.0, format glTF Binary) or from Unity
  with a glTF exporter, or let the generator convert your `.fbx` or `.obj`.
- Keep meshes reasonable: a few thousand triangles for a typical prop, not hundreds of thousands.
- Textures of 512 by 512 or 1024 by 1024 are plenty for a store prop. Embed them in the `.glb`.
- Model to roughly real-world scale and face the model forward. The framework applies your manifest
  transform (scale, offset, rotation) on top of the model, so you can nudge placement without
  re-exporting.
- Author a standard PBR metallic-roughness material. That maps cleanly onto the game's renderer. Exotic
  shader graphs do not survive export; bake what you need into the base-color, normal, and
  metallic-roughness maps.

### Animation (optional, still no code)

Animated decor is a normal data pack with an animated `.glb`. The framework plays the clip at runtime.

- Put the motion in an animation clip and give it a clear name (`Spin`, `Idle`, `Swim`).
- Export with animation enabled, then confirm the clip survived by opening the `.glb` in any glTF viewer.
  If there is no animation track, it will not play in-game.
- In the generator (or the manifest), enable autoplay and select the clip.

The framework supports node motion (a spinning blade), morph or blend-shape deformation, and full
skeletal rigs (a fish that bends as it swims).

### Icon

Optional. If you skip it, the generator renders one. For a hand-made icon, supply a square PNG (128 by 128
or 256 by 256) of your model on a clean background.

## What format 2 adds

SuperDecor 2.4.0 reads a second manifest format. A pack that uses any of the features below sets
`"formatVersion": 2` and `"minSuperDecorVersion": "2.4.0"`. Players then need SuperDecor 2.4.0 or later:
an older version skips the pack and names it in `BepInEx/LogOutput.log`. Packs in format 1 keep loading as
before. Everything is in the [pack format reference](MANIFEST_FORMAT.md); this is the short version.

- **Lights.** Point and spot lights in your `.glb` become real lights in the game. In Blender, export with
  Lighting Mode set to Standard, so the brightness in the file is in candela. Keep string and small lights
  at a range of 2 m or less, and ship them without shadows. Parts of the model, such as flame cards, can be
  drawn only while the lights are on.
- **Bulbs.** A mesh named `bulbs.<group>` (for example `bulbs.tree`) is a group of bulbs that glow and can
  run a pattern: steady, twinkle, chase, fade and others. Groups can add soft halos and real lights.
- **Particles.** An empty named `fx.<name>` marks where snow, smoke, sparkles or embers start.
- **Sounds.** `.ogg` or `.wav` files for placing the item, using it, music and loops.
- **Songs.** Up to 8 songs for an item that plays music. Players step through them with Next song in its
  menu, and a light show can play each song with its own cue file.
- **Actions.** Up to three things the player can do with the item, picked from a fixed list (switch lights,
  change pattern, play or stop music, wind up, shake, start or stop, switch all decor lights, auto lights,
  put out or light a fire, mute, next song, flip bulbs). SuperDecor shows them in the item's menu in the
  player's language, so you write no prompt text. It adds the switch and auto lights to every lit item, Next
  song to an item with two or more songs, and Flip bulbs to a string kit with bulbs.
- **Day state.** Parts named `state.<n>` change with the game day, like the doors of an advent calendar.
- **Light strings.** A style says what a string looks like (bulbs on a wire, garland or icicles); a kit
  item says which style it lays and how long the string can be. Players lay it as a drape or a spiral.
- **Surfaces.** An item can hang on a wall, hang from the ceiling, or stand on a table top (or the floor).
- **Shop variants.** Items of one pack with the same `shop.variantGroup` show as one card in the Shop.
- **Glass, water, ice and flame.** Materials with these names (or the settings in the reference) get
  SuperDecor's own shaders.

Keep your `.glb` as Blender exported it. The generator ships an uploaded `.glb` byte for byte, but it has
to convert a `.gltf`, `.fbx` or `.obj`, and the conversion removes the dots from node names, so
`bulbs.tree` would become `bulbstree` and SuperDecor would not find the group.

SuperDecor 2.4.0 also reads every `.glb` material in full, whatever the pack's format: metal-roughness,
normal, occlusion and emissive maps, transparency and two-sided faces. A model that kept its metal amount in
a texture with the metallic factor at 1 no longer renders as dark solid metal.

## Authoring a pack by hand (optional)

You do not have to use the generator. With a text editor and a `.glb` exporter you can write the
`manifest.json` yourself, drop your model under `models/`, add an optional icon under `icons/`, and zip
the folder. That is exactly what the generator produces. The full schema is in the
[pack format reference](MANIFEST_FORMAT.md).

## Install and test

1. Extract the `.zip` into its own folder, `<game>/BepInEx/plugins/SuperDecor/Packs/<packId>/`, so the manifest is at
   `Packs/<packId>/manifest.json`. SuperDecor loads pack folders only: a `.zip` left in `Packs/` is not read, and the
   log says so.
2. Launch the game. Open the Market app on the in-game computer and press the **SuperDecor Shop** button, then find
   your item, buy it and place it.
3. If an item does not appear, the most common causes are a pack that is still a `.zip` or was extracted straight into
   `Packs/` instead of its own folder, a malformed `manifest.json`, a `model` path
   that does not match the file on disk, or a duplicate `internalName` within the pack. Check
   `BepInEx/LogOutput.log` for registration warnings. In a format 2 pack the log also lists fields it does
   not know (usually a typo) and anything it had to cut back to a limit, such as too many bulbs on one
   string.

## Versioning safely

- **Safe to change anytime:** display name, description, price, category, the model file, icon, transform,
  placement settings, lighting, sounds, and the pack `version`.
- **Never change after release:** `packId` and any item's `internalName`. These set the permanent IDs.
- Bump `version` on every release so players can tell builds apart.
- Moving a pack to format 2 means players need SuperDecor 2.4.0 or later. Say so on your pack's page.
