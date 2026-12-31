# SuperDecor pack format reference

What a data pack's `manifest.json` and `.glb` files may contain, and how SuperDecor reads them. Two formats exist:

| Format | `formatVersion` | Read by | Adds |
|---|---|---|---|
| 1 | `1` (or absent) | SuperDecor 2.0 and later | Models, icons, transform, placement, collision, mesh animation, material overrides |
| 2 | `2` | SuperDecor 2.4.0 and later | Real lights, bulb groups with patterns and halos, light shows, particles, sounds, interaction actions, day state, wall, ceiling and table placement, light strings (drape, spiral), Shop variants, glass, water, ice and flame materials |

Format 2 is frozen for SuperDecor 2.4.0: the field names, types, defaults and glTF conventions below will not change.
Later additions are additive. Full glTF materials (section 4) apply to every pack on 2.4.0, whatever its format; section 1,
policy 3, lists everything that changes for a format 1 pack.

Other docs: the no-code walkthrough is [Creating packs](CREATING_PACKS.md), custom logic is in
[Code packs](CODE_PACKS.md), and the C# API is in the [API reference](API_REFERENCE.md). Where those disagree with
this file on the format, this file is right.

Statements marked *(inferred)* are reasoned from code or documentation and not seen in the game.

## Contents

1. Format versions and older SuperDecor
2. Conventions
3. Format 1 fields
4. Materials from the glTF file (every format)
5. Format 2: the pack level and a full example
6. Lights
7. Bulb groups, patterns and halos
8. Light shows
9. Particles
10. Sounds
11. Interaction
12. Day state
13. Placement surfaces
14. Light strings: drape and spiral
15. Shop variants
16. glTF node and clip names
17. Blender export settings
18. Limits
19. Deterministic IDs

---

## 1. Format versions and older SuperDecor

### What SuperDecor 2.3.1 does with a manifest

- **`formatVersion` absent:** read as 1.
- **`formatVersion` other than 1:** the pack is skipped before it is registered, with this warning in
  `BepInEx/LogOutput.log`:
  `[DataPackLoader] '<packId>' manifest formatVersion 2 is unsupported (expected 1); skipping the pack. Update SuperDecor or the pack to match.`
  None of the pack's items reach the Shop. A `<packId>.zip` is extracted first and then skipped the same way.
- **Unknown fields:** ignored without a message.
- **A known field with another JSON type** (an object where a string is expected): the whole pack is skipped with
  `[DataPackLoader] Failed to load manifest '<path>': <reason>`.

So a pack that kept `"formatVersion": 1` and added the new fields would load on 2.3.1 with every item but without its
lights, sounds or patterns, and with no message. A pack that says `"formatVersion": 2` is refused by 2.3.1 with a reason
in the log. That is why format 2 exists.

### What SuperDecor 2.4.0 does with a manifest

SuperDecor 2.4.0 reads `formatVersion` 1 and 2 and skips any other value. It checks a format 2 pack's
`minSuperDecorVersion`, names the format 2 fields of a format 1 manifest in one warning and ignores them, and names the
unknown fields of a format 2 manifest in one warning. Each line is logged once per pack. A known field with another
JSON type still skips the pack, except a format 2 field in a format 1 manifest, which is removed first, so the pack
loads as it did on 2.3.1. The exact lines are in the policy below.

### The policy

1. A pack that uses any format 2 field or glTF convention sets `"formatVersion": 2`. SuperDecor 2.4.0 honors format 2
   fields only in a format 2 manifest; in a format 1 manifest it ignores them and logs one warning per pack that names
   them and says to set `formatVersion` 2.
2. A format 2 pack names the oldest SuperDecor it works with in `minSuperDecorVersion` (section 5). Absent means
   `"2.4.0"`. SuperDecor 2.4.0 and later compare the numbers `MAJOR.MINOR.PATCH` and ignore any pre-release suffix
   (a `2.4.0-rc.1` build counts as 2.4.0). If the pack needs a newer SuperDecor, or the value is not a version, the pack
   is skipped with `[DataPackLoader] '<packId>' needs SuperDecor <min> or newer (this is <version>); skipping the pack.`
3. Format 1 packs load on 2.4.0 as before, with exactly two changes, both to fields that were already documented and
   did not work:
   - **Materials.** The `.glb` materials are read in full as section 4 describes: metal-roughness, normal, occlusion
     and emissive maps, `KHR_materials_emissive_strength`, `MASK` and `BLEND`, `doubleSided`, sampler wrap modes,
     mipmaps and compression, and `COLOR_0` multiplied into the base color. This includes the dark-metal fix: a model
     that kept its metal amount in a texture with `metallicFactor` 1 no longer renders as dark solid metal.
     `materialOverrides` keep their 2.3.1 meaning (every field applied, defaults included).
   - **`lighting.receiveShadows`** works. Left at its default `true`, nothing changes; set to `false`, the item stops
     receiving shadows.

   Nothing else changes for a format 1 pack. Its `sounds.placement` and `sounds.interaction` stay silent, as on 2.3.1,
   with one warning per pack in the log naming the items; they play only in a format 2 manifest. The reason:
   no player or author has ever heard those files (2.3.1 never played them), so their volume, length and format were
   never checked, and an existing pack must not change beyond the accepted materials fix. An author who wants the
   sounds moves the pack to format 2 and checks them against section 10. Inside a format 1 pack's `.glb`, lights,
   the named nodes of section 16 (`bulbs.`, `light.`, `fx.`, `state.`) and the special materials (`glass`, `water`,
   `ice`, `flame`, `extras.sdShader`, `KHR_materials_transmission`) are ignored, and the model is merged into one mesh
   as on 2.3.1 unless it is animated.
4. Format 2 never changes the JSON type or the meaning of a format 1 field. There are two differences in behavior: in
   `materialOverrides`, a format 2 field left out leaves the glTF material's value alone (section 4); and
   `sounds.placement` and `sounds.interaction` are played only in format 2 (policy 3).
5. In a format 2 manifest, SuperDecor 2.4.0 logs one warning per pack that lists unknown fields (up to ten), to catch
   typos. The pack still loads.
6. Later SuperDecor versions add fields to format 2 and the pack raises `minSuperDecorVersion` to use them. A
   `formatVersion` of 3 is kept for a change that 2.4.x would misread.
7. The Expansion Pack Generator writes `formatVersion` 2 and `minSuperDecorVersion` only when a pack uses a format 2
   field, so a simple pack keeps loading on 2.3.1.

### What a player sees

| SuperDecor | Format 1 pack | Format 2 pack |
|---|---|---|
| 2.3.1 | Loads | Not loaded. The log names the pack and says its format is unsupported (fact, from the code above). No message in the game *(inferred: the skip path only writes the log)* |
| 2.4.0 and later | Loads. Looks the same except for the full materials (the dark-metal fix included) and a working `receiveShadows` (policy 3). Its sounds stay silent and its `.glb` lights and named nodes are ignored, as on 2.3.1 | Loads when `minSuperDecorVersion` is not newer than the running SuperDecor; otherwise not loaded, with the warning of policy 2 |

Earlier 2.x versions were not checked. Pack pages should say "Needs SuperDecor 2.4.0 or newer". Placed items from a
format 2 pack in a save opened on 2.3.1 do not show: 2.3.1 skips them with one warning (`Reload: skipped <n> saved decor
item(s) whose pack is no longer registered`) and loads the rest of the store. Nothing is written until the player
saves, and a save made on 2.3.1 then drops those items.

---

## 2. Conventions

- **Vectors** are `[x, y, z]` arrays of numbers.
- **Colors** are `"#RRGGBB"` or `"#RRGGBBAA"` hex strings.
- **Paths** (`model`, `icon`, sound files, cue files, cookies) are relative to the pack root, with forward slashes.
- **Units:** meters, seconds, degrees, and candela for light intensity (section 6).
- **Names:** clip, node, material, group and style names are matched without regard to case. The glTF names SuperDecor
  looks for are made of parts separated by dots (`bulbs.tree`, `state.7.open`); parts after the ones a convention
  uses are ignored, so Blender's `.001` on duplicated objects and counters such as `light.a.3` do no harm. Group, style
  and anchor names are lowercase letters, digits and underscores (no dots).
- **Optional fields** left out take the default in the tables. A block left out entirely switches its feature off.
- **Unknown fields:** see section 1.

---

## 3. Format 1 fields

These fields are valid in both formats and keep their meaning in format 2.

### Example (format 1)

```jsonc
{
  "formatVersion": 1,
  "packId": "com.yourname.basicdecor",         // feeds every item's ID: never rename
  "packName": "Basic Decor Pack",
  "version": "1.0.0",
  "author": "Your Name",
  "dependencies": [],

  "items": [
    {
      "internalName": "modern_sculpture",        // feeds this item's ID: never rename
      "displayName": "Modern Sculpture",
      "description": "Large sculptural piece",
      "category": "Sculptures",
      "price": 300.0,
      "baseReferenceId": 3,

      "model": "models/modern_sculpture.glb",
      "icon": "icons/modern_sculpture.png",
      "textures": [],

      "transform": { "scale": [1, 1, 1], "offset": [0, 0, 0], "rotation": [0, 0, 0] },
      "placement": { "tags": ["Floor", "Ground"], "isWalkable": false, "allowClipping": false },
      "collision": { "mode": "convexMesh" },
      "scaling": { "allowed": true },
      "interaction": { "isInteractable": true, "text": "Move" },
      "lighting": { "castShadows": true, "receiveShadows": true },
      "sounds": { "placement": "", "interaction": "" },
      "materialOverrides": [],
      "animation": { "autoplay": true, "clip": "idle", "loop": true, "speed": 1.0 }
    }
  ]
}
```

### Pack fields

| Field | Type | Required | Notes |
|---|---|---|---|
| `formatVersion` | int | no (absent = 1) | `1` or `2` (section 1) |
| `packId` | string | yes | Reverse-domain id. Feeds every item's ID: never rename |
| `packName` | string | yes | Shown name |
| `version` | string | yes | The pack's own version |
| `author` | string | no | |
| `dependencies` | string[] | no | Other pack ids this pack needs |
| `items` | object[] | yes | One entry per item |

### Item fields

| Field | Type | Default | Notes |
|---|---|---|---|
| `internalName` | string | required | `lowercase_with_underscores`, unique in the pack. Feeds the item's ID: never rename |
| `displayName` | string | `internalName` | Shown in the Shop and the Furnitures page |
| `description` | string | `""` | |
| `category` | string | `"Misc"` | Groups the item in the Shop. Standard names in the [API reference](API_REFERENCE.md#decorcategories); any other string shows as written |
| `price` | float | `100` | The sell price is half |
| `baseReferenceId` | int | `100` | Picks the game furniture the item is built on and its box size (see below) |
| `model` | string | `""` | A binary `.glb`. A textual `.gltf` is refused with a warning and the placeholder box is used |
| `icon` | string | `""` | PNG. Without one, a placeholder is shown |
| `textures` | string[] | `[]` | Loose textures only; a `.glb` carries its own |
| `transform.scale` | vector | `[1,1,1]` | |
| `transform.offset` | vector | `[0,0,0]` | Meters |
| `transform.rotation` | vector | `[0,0,0]` | Degrees |
| `placement.tags` | string[] | `["Floor","Ground"]` | Passed to the game's own placing tags. For walls, ceilings and tables use `placement.surface` (section 13) |
| `placement.isWalkable` | bool | `false` | `true`: the player walks through the item, and shoppers and passers-by walk over it. Other decor stands on it only with `placement.carriesDecor` (section 13). With `collision.mode` `meshExact` it falls back to a convex collider. `false`: from SuperDecor 2.4.0 shoppers and passers-by walk around each part of the item that is solid between 0.15 m and 2 m above its base, at the item's placed size (so they walk through an arch's opening and under anything higher); a low, wide item, under 0.1 m tall and at least four times as wide or deep as it is tall, such as a rug, is walked over either way |
| `placement.allowClipping` | bool | `false` | `false`: placing over another object is refused, with no red tint. `true`: always allowed |
| `collision.mode` | string | `"convexMesh"` | `convexMesh`, `box` (best for thin items) or `meshExact`. For an item the player walks through, such as an arch, use `meshExact` (with `placement.isWalkable` `false`): a convex collider fills the opening |
| `scaling.allowed` | bool | `true` | Whether Precision Mode may resize the item |
| `interaction.isInteractable` | bool | `true` | Read but not used yet; a non-default value logs a warning |
| `interaction.text` | string | `"Move"` | Read but not used: the game's own hold-to-carry prompt is shown. Format 2 actions are in section 11 |
| `lighting.castShadows` | bool | `true` | |
| `lighting.receiveShadows` | bool | `true` | Has no effect in 2.3.1 *(inferred: URP reads a material keyword, not the renderer flag)*; works from 2.4.0 in both formats (policy 3) |
| `sounds.placement` | string | `""` | Sound file played when the item is placed, in a format 2 manifest only (section 10). In a format 1 manifest it stays silent, on 2.3.1 and 2.4.0 alike (policy 3); 2.3.1 logs a warning for each item that sets it, 2.4.0 one warning per pack that names the items and says to set `"formatVersion": 2` |
| `sounds.interaction` | string | `""` | Sound file played on an interaction action (section 11), in a format 2 manifest only; silent in format 1, as `sounds.placement` |
| `materialOverrides` | object[] | `[]` | Section 4 |
| `animation` | object | none | Mesh animation, below |
| `textureAnimation` | object | none | UV scroll or flipbook. Read but not played; logs a warning. Not part of 2.4.0 |

### Mesh animation (`animation`)

SuperDecor plays animation clips from the `.glb` with its own keyframe player: node movement, morph targets and skinned
meshes, with `LINEAR` and `STEP` keys (`CUBICSPLINE` is played as `LINEAR`). A model with no clips, skins or morph
targets takes the faster static path.

| Field | Type | Default | Notes |
|---|---|---|---|
| `animation.autoplay` | bool | `false` | Start the clip when the item appears |
| `animation.clip` | string | `""` | The idle clip by name. Empty: the first clip whose name is not reserved (section 16) |
| `animation.loop` | bool | `true` | |
| `animation.speed` | float | `1.0` | Playback rate |

### `baseReferenceId`

`baseReferenceId` selects the game furniture an item is built on, and that choice also sets its box size. There is no
separate box-size field. The generator can offer friendly box-size choices, but it writes `baseReferenceId`.

### How packs are found

SuperDecor 2.4.0 reads pack folders only: each folder directly in `BepInEx/plugins/SuperDecor/Packs/` with a
`manifest.json` at its top (`Packs/<packId>/manifest.json`), in name order. A `.zip` is not read: extract it into its own
folder; the log names each zip it finds. To remove a pack, delete its folder. (SuperDecor 2.3.1 and older also read
`<packId>.zip` archives, unpacking each next to itself.) For each pack it registers the pack first, then each item.

---

## 4. Materials from the glTF file (every format)

From SuperDecor 2.4.0, every pack's `.glb` materials are read in full. SuperDecor 2.3.1 read only the base color, its
texture, `metallicFactor` and `roughnessFactor`; a model that kept its metal amount in a texture with `metallicFactor` 1
rendered as dark solid metal. That is fixed. Packs that worked around it with an override keep working.

| glTF | What SuperDecor does |
|---|---|
| `baseColorFactor`, `baseColorTexture` | Base color |
| `metallicFactor`, `roughnessFactor`, `metallicRoughnessTexture` | Blue channel is metal, green is roughness, each multiplied by its factor |
| `normalTexture` with `scale` | Normal map (OpenGL convention, green up, as Blender exports) |
| `occlusionTexture` with `strength` | Ambient occlusion from the red channel |
| `emissiveFactor`, `emissiveTexture`, `KHR_materials_emissive_strength` | Glow. Strength above 1 makes bulbs brighter than white. Bloom exists only on the game's High quality *(observed: HDR is on at High only)*; halos (section 7) make bulbs read on the other levels |
| `alphaMode` `OPAQUE` | Solid |
| `alphaMode` `MASK` with `alphaCutoff` (default 0.5) | Cut-out: pine needles, tinsel, holly |
| `alphaMode` `BLEND` | See-through. Drawn after the solid scene. In the light studies, glass ornaments, a snow globe and an ice block looked the same with 16 to 160 real lights in view, on High and Low (judged from photos) |
| `doubleSided` | Both faces drawn, each lit from its own side (with SuperDecor's shader bundle; without it the back faces of glossy materials look pale) |
| Sampler `wrapS`, `wrapT` | `REPEAT`, `CLAMP_TO_EDGE`, `MIRRORED_REPEAT` |
| Sampler filters | Honored; mipmaps are always built, and textures are compressed when they load |
| `COLOR_0` | Multiplied into the base color (needle and bulb variation) |
| `KHR_materials_transmission`, `KHR_materials_ior` | Glass (section 4, "Special materials"); format 2 only |

Textures are PNG or JPEG, inside the `.glb` or next to it. All maps use the first UV set (`TEXCOORD_0`). Not supported:
KTX2 or Basis textures, WebP, Draco or meshopt compression, `KHR_texture_transform`, `KHR_materials_variants`, and the
clearcoat, sheen and specular extensions (ignored).

The game's own Lit shader holds only the combinations of maps and modes that the game's materials use *(read from the
game's files)*. SuperDecor checks each material's combination of normal, metal and occlusion maps, emission, alpha test,
see-through and shadow receiving against that list, after the overrides. A material whose combination is missing, for
example an occlusion map with no normal, metal or emissive map, or a see-through material with a normal map and no metal
map, is drawn with SuperDecor's Lit shader from the shader bundle instead, with the same maps and settings, so every map
shows. Every other material keeps the game's Lit shader. Pack authors need do nothing. Without the shader bundle such a
material stays on the game's Lit shader and can lose a map or draw wrongly *(the switch seen in game on High, Medium
and Low)*.

### Special materials (format 2)

A material picks a SuperDecor shader in one of four ways, first match wins:

1. The material's `extras.sdShader` (in Blender: a custom property `sdShader` on the material).
2. A `materialOverrides` entry with `shaderName` set to one of the names below.
3. The material's name: a first part of `glass`, `water`, `ice` or `flame` (`glass`, `ice.pond`) picks that shader.
4. `KHR_materials_transmission` with a factor above 0 (in Blender: Transmission Weight above 0) gives `glass`.

Settings that the glTF material cannot carry come from `extras` (Blender custom properties on the material) and
otherwise take the defaults below.

| `sdShader` | `shaderName` | Use | Settings |
|---|---|---|---|
| `lit` | none | The normal material (default) | none |
| `glass` | `SuperDecor/Glass` | Ornaments that reflect the store, the snow globe's dome | Tint from the base color, smoothness from roughness, `ior` from `KHR_materials_ior` (default 1.5), `extras.sdDistortion` 0 to 1 (default 0: reflects only; above 0 bends the view behind it) |
| `water` | `SuperDecor/Water` | Snow-globe water | Tint from the base color, `extras.sdDistortion` (default 0.3) |
| `ice` | `SuperDecor/Ice` | Ice sculptures, the village pond | Tint from the base color, `extras.sdFrost` 0 to 1 (default 0.4), normal map honored |
| `flame` | `SuperDecor/Flame` | Candles, the fireplace | The emissive or base color texture as the flame; `extras.sdFlipbook` `[columns, rows, framesPerSecond]` for a flipbook (default one frame, moved by the shader) |

Glass, water, ice and flame are see-through or glowing and are drawn after the solid scene. Opaque SuperDecor shaders
write into the game's deferred lighting like the game's own materials. From game v1.7.4 the High quality level no longer
uses deferred lighting by itself. SuperDecor 2.4.1 turns it back on while a store is loaded, so packs need no changes.

### `materialOverrides[]` element

| Field | Type | Default | Notes |
|---|---|---|---|
| `materialIndex` | int | `0` | The material slot to change |
| `materialName` | string | `""` | **Format 2.** The glTF material's name. When set, it is used instead of `materialIndex`, and every material with that name changes |
| `shaderName` | string | `"Standard"` | `Standard` keeps the current shader; the names in the table above pick a SuperDecor shader |
| `baseColor` | color | `#FFFFFFFF` | |
| `baseTexture` | string | `""` | Loose texture path |
| `metallic` | float | `0.0` | |
| `smoothness` | float | `0.5` | |
| `normalMap` | string | `""` | Loose texture path |
| `normalStrength` | float | `1.0` | |
| `emissiveColor` | color | none | **Format 2.** Replaces the glow color |
| `emissiveTexture` | string | none | **Format 2.** Loose texture path |
| `emissiveStrength` | float | none | **Format 2.** 0 to 100 |

In format 1, every field is applied, with its default when left out, as in 2.3.1. In format 2, only the fields the entry
contains are applied; the others keep the glTF material's values. One model with several items, each with its own
override (for example eight ornament finishes or warm white and multicolor strings), is the way to make variants.

---

## 5. Format 2: the pack level and a full example

| Field | Type | Default | Notes |
|---|---|---|---|
| `formatVersion` | int | required | `2` |
| `minSuperDecorVersion` | string | `"2.4.0"` | Oldest SuperDecor the pack works with (section 1) |
| `stringStyles` | object[] | `[]` | Light-string and garland styles (section 14) |

### Example (format 2)

```jsonc
{
  "formatVersion": 2,
  "minSuperDecorVersion": "2.4.0",
  "packId": "com.yourname.christmas",
  "packName": "Christmas Decor",
  "version": "1.0.0",
  "author": "Your Name",

  "stringStyles": [
    {
      "id": "c9_multi",
      "kind": "bulbs",
      "bulbModel": "models/c9_bulb.glb",
      "bulbColors": ["#FF2A1EFF", "#1EC83CFF", "#2A50FFFF", "#FF8C1EFF", "#FFC832FF"],
      "colorOrder": "repeat",
      "spacing": 0.30,
      "wire": { "diameter": 0.006, "color": "#1E3A1EFF" },
      "channels": 5,
      "pattern": "steady",
      "patterns": ["steady", "channelBlink", "chase"],
      "lightsEvery": 5,
      "light": { "intensity": 40, "range": 2.0 },
      "halo": { "size": 0.12, "strength": 1.0 }
    }
  ],

  "items": [
    {
      "internalName": "tree_full_warm",
      "displayName": "Christmas Tree",
      "category": "Seasonal",
      "price": 450.0,
      "baseReferenceId": 3,
      "model": "models/tree_full.glb",
      "icon": "icons/tree_full_warm.png",

      "lights": { "schedule": "always", "priority": 80 },
      "bulbGroups": [
        {
          "id": "tree",
          "pattern": "twinkle",
          "patterns": ["twinkle", "steady", "fade"],
          "speed": 1.0,
          "emission": 4.0,
          "lightsEvery": 100,
          "light": { "intensity": 60, "range": 3.0 },
          "halo": { "size": 0.04, "strength": 1.0 }
        }
      ],
      "interaction": { "actions": [ { "action": "nextPattern" }, { "action": "toggleLights" } ] },
      "shop": { "variantGroup": "tree_full", "variantLabel": "Warm white" },
      "spiralBounds": { "bottomRadius": 0.85, "topRadius": 0.08, "height": 1.9, "baseOffset": 0.25 }
    },
    {
      "internalName": "snow_globe",
      "displayName": "Giant Snow Globe",
      "category": "Seasonal",
      "price": 600.0,
      "baseReferenceId": 3,
      "model": "models/snow_globe.glb",
      "placement": { "surface": "table" },
      "particles": [
        { "id": "flakes", "node": "fx.globe", "preset": "flurry", "volume": [0.5, 0.5, 0.5], "insideGlass": true,
          "burst": { "action": "shake", "count": 200 } }
      ],
      "sounds": {
        "clips": { "carol": { "file": "sounds/silent_night.ogg", "bus": "music", "loop": false, "maxDistance": 12 } }
      },
      "interaction": {
        "actions": [
          { "action": "shake", "clip": "action", "particles": "flakes" },
          { "action": "toggleMusic", "sound": "carol" }
        ]
      }
    },
    {
      "internalName": "c9_string_7m",
      "displayName": "C9 Light String (7.5 m)",
      "category": "Lighting",
      "price": 80.0,
      "baseReferenceId": 100,
      "model": "models/c9_coil.glb",
      "string": { "style": "c9_multi", "maxLength": 7.5, "modes": ["drape", "spiral"] }
    }
  ]
}
```

### Format 2 item fields at a glance

| Field | Section |
|---|---|
| `lights` | 6 |
| `bulbGroups` | 7 |
| `show`, `showChannel` | 8 |
| `particles` | 9 |
| `sounds.clips`, `sounds.ambient`, `sounds.ambientWhen` | 10 |
| `interaction.actions`, `master` | 11 |
| `dayState` | 12 |
| `placement.surface` | 13 |
| `string`, `spiralBounds` | 14 |
| `shop.variantGroup`, `shop.variantLabel` | 15 |

---

## 6. Lights

Point and spot lights in the `.glb` (`KHR_lights_punctual`, which Blender writes for its point and spot lights) become
real lights on the item. They move and turn with the item, follow node animation (a light under an animated node moves
with it), and their range grows with the item's largest scale axis. Directional lights in a decor model are ignored
with a warning.

### Units and the Blender exporter

- **Intensity in the file is in candela,** as `KHR_lights_punctual` defines for point and spot lights.
- **Export with Lighting Mode "Standard"** in Blender's glTF exporter (the default). It converts Blender's watts into
  candela. "Unitless" and "Raw" write numbers SuperDecor cannot tell apart from candela, so they are not supported.
- **How SuperDecor maps it:** the game uses URP, which has no physical light units. SuperDecor sets
  `Light.intensity = candela × 4π / 683 × K`. The first part undoes Blender's conversion, so with `K = 1` a Blender point
  light of 10 W becomes a Unity light of intensity 10. `K` is one framework constant: **`K = 1`**, from two light
  studies. On the Low quality level, which has no post-processing, the game's photos of a reference spot light on
  the road match a Blender render of it on the road's albedo within about 0.3 EV in the light's pool (the diffuse model
  within 0 to 13 %); on Medium and High the game's color grade comes on top, for decor and the store alike. To match the
  game, a Blender render needs +5.30 EV (log2 of 4π²) plus the game's +0.3 post exposure. Packs never carry `K`.
- **Color** is linear RGB as glTF defines it; SuperDecor converts it for Unity.
- **Range:** the glTF `range` when present; otherwise the item's `lights.defaultRange`. Capped at 20 m.
- **Spot cones:** `outerConeAngle` and `innerConeAngle` (glTF half angles, defaults π/4 and 0) become Unity's full spot
  angle and inner spot angle. A spot shines down its node's −Z axis, as in Blender and glTF.

### How bright a candela value is

The table uses the formula above with `K = 1`. Choose values by how bright one light should be next to another.
The game's street lamps are spot lights of intensity 20 and range 10 m *(observed)*.

| Candela in the file (`light.intensity`) | Blender point light, Lighting Mode Standard | Unity intensity at `K = 1` | Share of a street lamp | Lights a surface as brightly as a street lamp lights one 3 m away, from | Typical use |
|---|---|---|---|---|---|
| 5 | 0.09 W | 0.09 | 1/217 | 0.20 m | A faint accent |
| 10 | 0.18 W | 0.18 | 1/109 | 0.29 m | A tea light |
| 20 | 0.37 W | 0.37 | 1/54 | 0.41 m | A candle; a mini-light string's light |
| 40 | 0.74 W | 0.74 | 1/27 | 0.58 m | A C9 string's light (the example in section 5) |
| 80 | 1.47 W | 1.47 | 1/14 | 0.81 m | A lantern; a lit inflatable |
| 160 | 2.94 W | 2.94 | 1/7 | 1.15 m | A projector; a fireplace |
| 1,087 | 20 W | 20 | 1 | 3 m | As bright as a street lamp |

The fifth column assumes light falls with the square of the distance, as URP's point and spot lights do until they fade
out toward their range *(seen in the light studies within about 0.3 EV near the light; farther out a spot's pool falls
off faster, at the edge of its cone)*: at the distance shown, the decor light is as bright on a surface as
a street lamp at 3 m. Real lights add to the bulbs' glow and halos (section 7), which carry most of what a player sees
from a distance.

### Item `lights` block

| Field | Type | Default | Range | Notes |
|---|---|---|---|---|
| `lights.schedule` | string | `"always"` | see below | When the item's lights, bulbs and halos come on by themselves: its auto lights ("Auto lights and the switch" below) |
| `lights.startOn` | bool | `true` | | The item's own switch when it is first placed with its auto lights off (section 11, `toggleLights`) |
| `lights.followMaster` | bool | `true` | | Obeys the master switch for all decor lights (section 11) |
| `lights.priority` | int | `50` | 0 to 100 | When too many lights are near, the lowest priority goes off first, then the farthest |
| `lights.shadows` | bool | `false` | | May cast shadows. Only the nearest few lights that may cast shadows get them |
| `lights.intensityScale` | float | `1.0` | 0 to 10 | Multiplies every light of the item |
| `lights.defaultRange` | float | `4.0` | 0.1 to 20 | Range in meters for lights whose glTF has none |
| `lights.nodes` | object[] | `[]` | | Settings for single lights, below |
| `lights.hideWhenOff` | string[] | `[]` | at most 16 | Nodes of the model drawn only while the item's lights are on, with everything under them: flame cards on the flame shader (section 4), which no bulb group can dim. They stay their own parts of the model, out of the item's collider, as day-state parts do (section 12). A name the model does not have hides nothing |

Schedules:

| Value | On when |
|---|---|
| `always` | Always. Auto lights start off, so the item's switch decides |
| `dusk` | The game's street lamps are on. The game switches them on at 7 PM game time and off when a new day starts *(decor lights with this schedule seen switching with the street lamps in game; the 7 PM switch is read from the game's code)* |
| `storeOpen` | The store is open: follows the open sign. How it behaves in co-op is not confirmed yet |
| `duskWhileOpen` | Both: dusk until closing |
| `manual` | Never by itself. Auto lights start off, so the item's switch decides (section 11) |

### Auto lights and the switch

A schedule never holds an item's lights off: the player can switch every lit item on or off at any time of day. Each
item is in one of two modes, which the player changes in the item's menu (section 11, `toggleAutoLights`):

- **Auto lights on.** The schedule switches the lights (`dusk`: on with the street lamps, and so on). The item's switch
  flips them until the schedule next changes: lights switched on in the afternoon stay on through the evening and go
  off with the schedule in the morning; lights switched off at night come back on the next evening. Turning auto
  lights on hands the lights to the schedule at once.
- **Auto lights off.** Only the item's switch decides, day or night. Turning auto lights off keeps the lights as they
  are.

An item starts with auto lights on when its schedule is `dusk`, `storeOpen` or `duskWhileOpen`, and off when it is
`always` or `manual`; with auto lights turned on, an `always` or `manual` item follows `dusk`. `lights.startOn` is the
switch of an item placed with its auto lights off. The master switch still holds every item that follows it off.

The mode and the switch are saved with the item. A switch made against the schedule is not saved: an item with auto
lights comes back following its schedule. An item switched off in a save from before 2.4.0's auto lights comes back
off, with its auto lights off.

### `lights.nodes[]` element

| Field | Type | Default | Notes |
|---|---|---|---|
| `node` | string | required | The light's node name (section 16) |
| `priority` | int | item's | |
| `shadows` | bool | item's | |
| `intensityScale` | float | `1.0` | Multiplies the item's scale |
| `range` | float | glTF's | Overrides the glTF range |
| `group` | string | from the name | Bulb group whose pattern this light follows (section 7) |
| `cookie` | string | `""` | Spot lights only: a grayscale PNG (white lets light through), square, 256 to 1024 px, projected as a pattern |
| `cookieSpin` | float | `0` | Degrees per second the pattern turns around the spot's axis. A turning node does the same |

Cookies:

- **What a cookie is.** A cookie is a stencil for a spot light: a black-and-white picture the light shines through.
  White lets the light through and black blocks it, so the spot throws the picture's shape (a snowflake, a star, a
  window frame) onto the floor or wall it lights, instead of a plain round pool of light.
- **One texture per file.** Every light and item that names the same file shares one texture, loaded once. The game
  packs every cookie in view into one atlas per frame, and on Low a 512 px atlas holds a single 512 px cookie, so two
  different cookies in view are drawn at half size there *(inferred from URP's code)*. Reuse one file per pattern and
  keep projectors few.
- **What SuperDecor reads from the image.** A color PNG is reduced to its gray value, and a transparent pixel blocks
  the light. The light's own color tints the pattern.
- **Refused with one warning, the light shining as a plain spot:** a file that is missing or not a PNG, an image that is
  not square or not 256 to 1024 px, and a cookie on a point light.
- **The spin** turns the spot light about its own beam while the light is on, so the pattern turns on the surface at
  `cookieSpin` degrees per second about the spot's axis. A positive value turns the pattern counterclockwise as seen
  from the light, looking along the beam (measured in game: 30 turned a downward spot's pattern once in about 12 s,
  counterclockwise seen from above); a negative value turns it clockwise. Without a cookie `cookieSpin` does nothing.
- **Where it shows.** Only on placed items, like every real light: not in the Shop preview, the buy menu or while the
  item is held for placement. The pattern lights the floor and walls on every quality level the game has *(seen in game
  on High, Medium and Low)*; on Low and Medium a see-through or glowing decor surface may show the
  light without its pattern *(inferred)*.
- **Only inside the cone.** The pattern lands only where the spot shines. The game's renderer (URP 17.3) has a flaw:
  with a cookie light in view, the game's two fill directional lights either repeated the cookie over everything they
  light or went dark. While any decor light has a cookie, SuperDecor gives the scene's directional lights a plain white
  cookie, which avoids it *(seen in game on High, Medium and Low, with the street lamps on and off)*. Nothing in a
  pack changes.

### The light manager

Lights are managed for frame time, like the game's street lamps: farther lights fade out by distance, and shadows go
only to the nearest few. The distances, the number of lights on at once and the number of shadowed lights are
SuperDecor settings (`[Decor Lights]` in the config), not pack fields. Defaults: every light within 80 m is on (Max
Active Lights 100000, so the count never cuts in and no light pops on as the player walks closer), 4 of them with
shadows, lights fading from 60 m and off beyond 80 m, shadows within 17 m. A player whose machine does not keep up
can set a limit, with no upper bound, or place fewer lights; 0 turns decor lights off. Under a limit the manager picks
the highest priority, then the nearest: when a nearer light comes into the picked set, it fades in over about six
frames while the light it replaces fades out by as much, so the number of lights on stays at the limit. A light keeps
its shadow a little beyond the shadow distance once it has one (to about 19 m), so shadows do not flicker at the edge.
The pack must still look right with 64 lights picked, the value to suggest for slower machines.

What the limit costs (second light study, one machine, High, 2560 x 1440, night): pack-like layouts of 124 to 174
lights cost +0.5 to +1.3 ms per frame at the median with 96 picked; the worst case, hundreds of small lights crowded in
view, costs about +2 ms with 96 picked and about +1.2 ms with 64. Each shadowed light adds about 0.1 to 0.2 ms.
A light on every bulb (third study, the same machine, High, night, frame rate uncapped; C9 strings 18.7 m long
with 63 lights each, 3 candela, range 0.6 m): one string adds about 0.4 ms per frame; three strings (189 lights) add 1.6
to 2.3 ms with every light on, and about 0.5 ms less with 96 picked (the run's baseline drifted by up to 0.5 ms).

Budget from the first light study: estimates of the workload, not guarantees (lights in view at once, shadows off,
about ±25 %; measured with every light on in tight grids, at 2560 x 1440 on one machine, inside the store and on the
sidewalk at night; a slower graphics card makes every light dearer):

| Light type and range | Low | Medium | High |
|---|---|---|---|
| Point, range up to 2 m | 100 | 100 | 80 |
| Point, range 2 to 6 m | 25 | 20 | 15 |
| Spot, range up to 4 m | 100 | 100 | 100 |
| Spot, range 4 to 8 m | 35 | 50 | 35 |
| Shadowed (any type) | 4 | 4 | 4 |

Indoors, range costs far more than count: keep string and small lights at range 2 m or less, and use long ranges for a
few hero lights only (each costs like 6 to 10 small ones). Ship lights with shadows off (`lights.shadows` false). Where
lights crowd together, give each less intensity, or the surface under them washes out white.

A light without shadows lights every surface that faces it within its range, also behind a thin wall or under a floor
(as the game's own lamps do), so keep ranges short near walls; with more lights in range than the limit, the farthest
stay off, also when the nearer ones are behind a wall. Lights are drawn on each player's machine by its own manager:
nothing about them is sent over the network in co-op.

---

## 7. Bulb groups, patterns and halos

A bulb group is a set of bulbs that light up together: the bulbs on a tree, a string, a marquee letter. Each bulb node
is drawn as one mesh (one draw, even for hundreds of bulbs), and each bulb carries its number in a vertex attribute, so
patterns can run bulb by bulb on the graphics card. A group can also be a single glowing part (an inflatable's body, a
lantern's paper): anything that should glow only when the lights are on goes into a bulb group.

### In the `.glb`

- A mesh node named `bulbs.<group>` holds bulbs of that group, drawn as one mesh. Several nodes may share a group: each
  node is drawn and gets its halos on its own, and the group's bulbs are counted node by node, then by bulb number
  (this order places `lightsEvery` lights).
- **Per-bulb identity**, one of two ways (the same value on every vertex of one bulb; bulbs numbered 0, 1, 2, ... in
  the order they run along the string):
  1. The U coordinate of the second UV set (`TEXCOORD_1`; in Blender, the mesh's second UV map) is the bulb number.
     Only U is read.
  2. A float vertex attribute `_BULB_INDEX`. In Blender: a float attribute on the Point domain with that name, exported
     with Data > Mesh > Attributes on (the exporter writes attributes whose names start with an underscore).
  When both exist, `_BULB_INDEX` wins; when neither exists, the whole group is bulb 0. Both ways work with Blender 5.3's exporter (glTF I/O 5.3.43): a second UV map that no material uses is written as
  `TEXCOORD_1`, and a float Point attribute named `_BULB_INDEX` is written with Attributes on. A single bulb model for a light string
  (`string_c9_bulb.glb`, section 14) carries neither and needs neither: SuperDecor numbers the bulbs it places along
  the wire.
- **Color circuit** (for `channelBlink` and `colorCycle`): an optional float attribute `_BULB_CHANNEL` (0 to 7); else
  the group's `channel` field; else the bulb's number modulo the group's `channels`. A multicolor string can be one
  group with circuits, or one group per color (groups `a` to `e`, each with its own `channel` 0 to 4 and the same
  `patterns` list; `nextPattern` steps them together).
- **The bulb's color**, which its halo and the real lights that follow it take: the emissive color of the bulb's
  material after `materialOverrides` (emissive factor times emissive strength; the emissive texture is not read for
  this), divided by its brightest channel so that only its hue counts; or, when that color is black, the material's
  base color factor as it is. When a bulb has several materials, the first one that glows decides. When the mesh has
  `COLOR_0`, the bulb's average vertex color multiplies in, and the bulb's own glow is tinted by its vertex colors in
  the same way, so glow, halo and light match. Emissive strength therefore sets how bright the bulb itself glows, not
  the color or brightness of its halo and lights (those come from `halo.strength` and the light's intensity). A
  material with no emissive color does not glow (unless the group has `colors`), but its halo and lights still take its
  base color. `halo.color` and `light.color` replace the color when set.
- Color variants can share one model and recolor by override (section 4, `materialOverrides[]`). An override reaches
  a bulb material only through `materialName`: on an item with bulb groups, `materialIndex` counts the item's other
  parts only.
- The material is opaque; its glow is driven by the pattern. Bulb meshes are not part of the item's collider, except in
  a model made only of bulbs, which gets its collider from them.
- Bulb meshes stay their own objects in the game. A group's bulb glow, its halos and the real lights that follow it run
  on one pattern clock per group, so they never drift apart. A skinned or morphing bulb node is drawn rigid, following
  its node.

### Item `bulbGroups[]` element

| Field | Type | Default | Range | Notes |
|---|---|---|---|---|
| `id` | string | required | | Matches `bulbs.<id>` |
| `pattern` | string | `"steady"` | see below | The pattern when the item is placed |
| `patterns` | string[] | `[pattern]` | up to 8 | The order `nextPattern` steps through (section 11) |
| `speed` | float | `1.0` | 0.05 to 10 | Higher is faster |
| `seed` | int | `0` | | Changes the random patterns |
| `minLevel` | float | `0.0` | 0 to 1 | Brightness of a bulb a pattern has turned "off" |
| `emission` | float | `1.0` | 0 to 100 | Multiplies the bulb material's glow |
| `channels` | int | `1` | 1 to 8 | Color circuits, for `channelBlink` and `colorCycle` |
| `channel` | int | none | 0 to 7 | The circuit of every bulb in the group, for one group per color |
| `colors` | color[] | none | up to 8 | Palette for `colorCycle`; absent, and under every other pattern, the bulbs keep their own colors |
| `period` | int | `4` | 2 to 64 | For `chase`: bulbs per repeat |
| `cue` | string | `""` | | Track name in a light show (section 8); empty: the track named by the group's `id` |
| `lightsEvery` | int | `0` | 0 to 400 | One real light per this many bulbs; 0 for none |
| `light.intensity` | float | `50` | 0 to 10000 | Candela per generated light |
| `light.range` | float | `2.0` | 0.1 to 20 | Meters |
| `light.color` | color | the bulb's | | |
| `light.shadows` | bool | `false` | | |
| `light.priority` | int | item's | 0 to 100 | |
| `halo.size` | float | `0` | 0 to 2 | Halo diameter in meters; 0 for no halo. Minis about 0.04, C9 about 0.12 |
| `halo.strength` | float | `1.0` | 0 to 4 | |
| `halo.color` | color | the bulb's | | |

### Patterns

| Name | What it looks like |
|---|---|
| `steady` | Always on |
| `twinkle` | Each bulb dims and returns at its own random moments |
| `chase` | A wave runs along the string in bulb order, one bright bulb in every `period` |
| `fade` | The whole group fades down and up together |
| `colorCycle` | Every bulb steps through `colors`, each channel a step apart |
| `flicker` | Candle-like unsteady glow, a little different per bulb |
| `channelBlink` | Each color channel blinks on its own timer, like classic multicolor sets |
| `show` | Follows the `cue` track of a light show (section 8); `steady` when no show is running |

### How the patterns are computed

Every pattern is a function of time, the bulb's number, its color channel, and the group's `speed`, `seed`,
`period`, `channels` and `minLevel`. The bulbs' glow, the halos and the real lights all use the same function, so they
stay in step.

- **Time.** The pattern clock runs in seconds and starts again at 0 every 1024 seconds (about 17 minutes). The group's
  `speed` multiplies it: at `speed` 2 everything runs twice as fast. At `speed` 1 every pattern fits a whole number of
  times into 1024 seconds (a `chase` when its `period` is 2, 4, 8, 16, 32 or 64, a `colorCycle` when it has 1, 2, 4 or 8
  colors), so the restart cannot be seen. Otherwise a pattern may jump once at the restart.
- **Level.** A pattern gives each bulb a level from 0 to 1, then SuperDecor maps it onto `minLevel` to 1:
  `level = minLevel + (1 − minLevel) × value`. So `minLevel` 0.2 keeps "off" bulbs at a fifth of their glow.
- **Random patterns** (`twinkle`, `flicker`, the timers of `channelBlink`) take their randomness from a hash of the
  bulb's number (for `channelBlink`, the channel's number), the group's `seed` and the time step. The same item always
  plays the same way, and two groups with different seeds play differently.

In the formulas, `s` is time × `speed` in seconds, `frac(x)` is the part of x after the decimal point, `abs(x)` is x
without its sign, and `smooth(u) = 3u² − 2u³` is an S curve from 0 to 1.

| Pattern | Curve |
|---|---|
| `steady` | Always 1 |
| `twinkle` | Time is cut into one second slots, shifted per bulb so bulbs do not change slot together. In each slot a bulb dips with a chance of 1 in 4. A dip dims the bulb smoothly to its lowest point in the middle of the slot and back, by 55% to 100% of the way to `minLevel` (random per dip): `value = 1 − depth × smooth(1 − abs(2p − 1))`, where `p` is how far through the slot the bulb is |
| `chase` | The chase steps 4 times a second. At step `n`, bulb `b` is on when `b mod period = n mod period`, and every other bulb is at `minLevel`. So one bulb in every `period` is lit, and the lit bulb moves one bulb further along the string each step, in the order the bulbs are numbered |
| `fade` | The whole group breathes together once every 4 seconds: `value = smooth(abs(2 × frac(s / 4) − 1))`. Full at 0 s, `minLevel` at 2 s, full again at 4 s |
| `colorCycle` | Brightness stays at 1. The color steps through `colors` every 2 seconds, and each channel is one color ahead of the channel before it: color number `(floor(s / 2) + channel) mod (number of colours)` |
| `flicker` | A candle: two smooth random wobbles mixed together, a fast one with a new random target 10 times a second (60%) and a slow one 2.5 times a second (40%). The level stays between 55% and 100% of the way from `minLevel` to 1, so a flickering bulb never goes out. Each bulb flickers on its own |
| `channelBlink` | Each channel blinks on its own timer: channel `c` blinks `(12 − c) / 16` times a second (channel 0 every 1.33 s, channel 7 every 3.2 s), on for the first half of each blink and at `minLevel` for the second half. The timers start at random points set by `seed`. Every bulb on one channel blinks together, so a five channel string shows five colors drifting in and out of step |
| `show` | The level of the group's `cue` track in a running light show (section 8). With no show running, the same as `steady` |

`speed` 1 gives the times in the table; `speed` 0.5 makes each of them twice as long. Pattern names and fields will not
change.

### Real lights follow the pattern

A group with `lightsEvery` N gets one point light per N bulbs. Light k sits at the center of the bulb at position
`k × N + floor(N / 2)` in the group's bulb order (counting from 0, node by node, then by bulb number; the last bulb if
that is past the end). It takes that bulb's pattern level and, unless `light.color` is set, that bulb's color. So a
chasing string's lights chase, and on a multicolor string each light takes the color of the bulb it stands for. A
light authored in the `.glb` joins a group through its name (`light.<group>`, for example `light.a.3`) or
`lights.nodes[].group`; it then follows the level and color of the group's bulb nearest to it (found once when the
model loads). Under `colorCycle` such a light also takes the palette color its bulb shows, step by step, at full
brightness with the hue kept, as a steady bulb's light does; with `light.color` set it keeps that color. Authored lights
spread along a string so they cycle through groups `a` to `e` give a multicolor string's real light all five colors.

**Bulbs take no light from real lights.** A bulb is lit by its own glow, the sun or moon and the sky, never by a real
light (a decor light or a street lamp), so a dimmed bulb beside a light keeps an even look instead of a lit half and a
dark half. Parts in a bulb group (an inflatable's body, a lantern's paper) follow the same rule: they do not catch the
light of a street lamp at night, so give them a glow or a `minLevel` if they must read in the dark.

### Halos

A halo is a soft glow facing the camera, one per bulb, built by SuperDecor from the bulb centers (one draw per bulb
node). It follows the bulb's pattern level and color and is hidden when the lights are off. Halos are see-through and
need no real light, so they cost little even for hundreds of bulbs, and they make bulbs read on Low and Medium, where
there is no bloom. A halo never counts toward the item's size when it is placed.

Patterns and halos need SuperDecor's shader bundle. Without it the bulbs keep their glTF material: a steady glow that
`COLOR_0` does not tint and `lights.schedule` does not switch. They get no halos, and their real lights stay steady and
take the bulb's color without `COLOR_0`; those lights still follow the schedule.

---

## 8. Light shows

A show controller item plays a music clip and a cue file; every bulb group with pattern `show` on items with the same
`showChannel` within the controller's radius follows its track. Strings sold as kits (section 14) join a show through
their style's `pattern` and `cue` and the kit item's `showChannel`: a string's track is its style's `cue`, else the
style's `id`, and its place for the radius is its first point.

### Controller item `show` block

| Field | Type | Default | Range | Notes |
|---|---|---|---|---|
| `show.music` | string | required | | Name of a clip in `sounds.clips` (section 10) |
| `show.cues` | string | required | | Path to the cue file |
| `show.channel` | string | `"default"` | | |
| `show.radius` | float | `20` | 1 to 60 | Meters. When two controllers on a channel reach a group, the nearer one drives it |
| `show.schedule` | string | `"manual"` | `always`, `dusk`, `storeOpen`, `duskWhileOpen`, `manual` | When the show runs by itself; `manual` means only by the `toggleMusic` action |
| `show.loop` | bool | `true` | | Start again at the end |

Follower item field: `showChannel` (string, default `"default"`).

A controller with `songs` (section 10) plays the song it is on: the song's `sound` as the music and its `cues` as the
cue file (a song without `cues` keeps `show.cues`). `nextSong` (section 11) puts the show on the next song and starts
it from the beginning.

### Cue file

```json
{
  "length": 64.0,
  "interpolation": "step",
  "tracks": {
    "red":   [[0.0, 0.0], [0.5, 1.0], [1.0, 0.0]],
    "green": [[0.25, 1.0], [0.75, 0.0]]
  }
}
```

| Field | Type | Default | Notes |
|---|---|---|---|
| `length` | float | the music's length | Seconds |
| `interpolation` | string | `"step"` | `step` or `linear` |
| `tracks` | object | required | Track name to a list of `[time, level]` pairs: seconds from the start of the music, ascending; level 0 to 1. Before the first pair the level is the first pair's; after the last it holds. Up to 64 tracks and 20,000 pairs in all |

Show time is the music's playback position: the position of the playing sound when it has one, else the music's own
timeline (out of hearing range, or waiting for one of the 16 decor voices), so the lights stay with the music after a
stall and while it is out of earshot *(seen in game after a 1.5 s stall; out of earshot inferred)*. While the music cannot play at all (decor
sounds off, or the clip cannot be loaded) the show runs on its own clock from when it started. With `loop` the show
starts again with its music, at the end of the music; without `loop`, it stops at `length` and stays stopped until the
schedule next changes or the next `toggleMusic`. So `length` matters in two cases only: it ends a show without `loop`,
and it is where a looping show starts again while it runs on its own clock. For a looping show with music, write the cue
for the music's length (leaving `length` out does that).

A bulb group follows the track its `cue` names; a group with no `cue` follows the track named by its `id`. Track and
channel names are compared without regard to case. When two controllers on a channel reach a group, the nearer one
drives it (on an exact tie, the one that started first); when it stops, the next nearest running one takes over in the
same frame. A group that no running controller reaches, or whose controller's cue file has no such track, plays
`steady`. The group's level is `minLevel + (1 - minLevel) x the track's level`, and its halos and real lights follow it.

`toggleMusic` starts or stops the show until its schedule next changes. A `dusk`, `storeOpen` or `duskWhileOpen` show
does not start by itself while SuperDecor cannot read the game's clock (its `dusk-switch` compatibility group is off).

Cue file times are ascending; two pairs may share a time (with `linear`, an instant jump). A cue file larger than 4 MB
is refused without being read. A cue file that is not valid JSON, has no `tracks`, a pair that is not `[time, level]`, a
negative time, times that go back, or more than 64 tracks or 20,000 pairs is refused with one warning: the show plays
its music and its groups play `steady`. Levels outside 0 to 1 are clamped.

---

## 9. Particles

Particle effects start from empty nodes named `fx.<name>` in the `.glb`. They move with the item and with node
animation, and grow with the item's scale. A node whose `<name>` is a preset name (`fx.smoke`, `fx.embers`,
`fx.flurry`, `fx.sparkle`) and that no `particles[]` entry names runs that preset with its defaults, so simple effects
need no manifest entry.

### Item `particles[]` element

| Field | Type | Default | Range | Notes |
|---|---|---|---|---|
| `id` | string | required | | Used by interaction bursts |
| `node` | string | required | | An `fx.` node |
| `preset` | string | required | see below | |
| `rate` | float | `1.0` | 0 to 4 | Times the preset's rate |
| `size` | float | `1.0` | 0.1 to 10 | Times the preset's particle size |
| `color` | color | preset's | | |
| `volume` | vector | `[0.3, 0.3, 0.3]` | up to 5 m per axis | Box centered on the node that the particles stay in (`flurry`) or start in (`sparkle`): its full size in meters per axis at item scale 1 (not a half extent), so `[0.3, 0.3, 0.3]` is a 30 cm cube |
| `insideGlass` | bool | `false` | | Draw after the item's glass so flakes show inside a globe *(seen in game: the flakes swirl inside the glass)* |
| `when` | string | `"always"` | `always`, `lightsOn`, `running` | `lightsOn`: while the item's lights are on, that is its `lights.schedule`, the master switch (when it follows it) and its own switch together; `running`: while a `toggleRun` action is on (section 11) |
| `burst.action` | string | none | | An action that fires a burst (`shake`) |
| `burst.count` | int | `100` | 1 to 300 | |

### Presets and budgets

| Preset | Looks like | Space | Most live particles per emitter |
|---|---|---|---|
| `flurry` | Snowflakes drifting down in the `volume` box. None leaves it: flakes start in its upper half and fall at most half its height, and drift sideways at most a quarter of its narrower side, starting that far in from each side. The box and the flakes turn and scale with the item; a flat box (1 cm or less) holds no fall, and its flakes fall below it | Moves with the item | 300 |
| `smoke` | Rising puffs (the train's chimney) | Stays in the world | 80 |
| `sparkle` | Short glints around the node | Moves with the item | 60 |
| `embers` | Rising glowing sparks (the fireplace) | Stays in the world | 60 |

Budgets: at most 4 emitters per item; at most 4,000 live decor particles in the store, nearest items first; emitters
farther than 30 m from the camera pause. These are the 2.4.0 numbers. In game, with 27 items of four emitters each in
view, 9 items ran and 18 waited over the budget, with 3,880 of the 4,000 particles granted.

---

## 10. Sounds

### Which items play sounds

| Item from | Sounds |
|---|---|
| A format 1 pack | Never played, on 2.3.1 and 2.4.0 alike. The log has one warning per pack that names the items setting `sounds.placement` or `sounds.interaction`. To play them, set `"formatVersion": 2` (SuperDecor 2.4.0 or later) |
| A format 2 pack | Played, by the rules of this section |
| A code pack | Played only when the item sets `DecorItemData.PlaySounds = true` (default `false`, so a code pack written for 2.3.x stays silent as before) |

### Files

| What | Format 2 rule |
|---|---|
| File types | OGG Vorbis (`.ogg`, preferred for size) and WAV (`.wav`, 16-bit PCM), both seen playing in game |
| Sample rate | 48,000 Hz; 44,100 Hz is accepted |
| Channels | Mono. Every decor sound plays from the item's position; a stereo file is accepted but plays from one point |
| Loudness | Music and loops about −20 LUFS integrated; one-shots peaking near −6 dBFS; true peak at most −1 dBTP. A starting target: how it sits beside the game's own sounds is judged by ear |
| Loops | The whole file loops, so it must end where it starts. No loop-point metadata |
| Length | Up to 180 s; music for a music box or a show is usually 30 to 90 s |

### Item `sounds` block (format 2 additions)

| Field | Type | Default | Notes |
|---|---|---|---|
| `sounds.placement` | string | `""` | File path or a clip name; played once when the item is placed from its box. Putting down an item that was picked up to move it is silent |
| `sounds.interaction` | string | `""` | File path or a clip name; played when an action names no sound |
| `sounds.clips` | object | `{}` | Clip name to a clip definition, below |
| `sounds.ambient` | string | `""` | A clip name that loops while `ambientWhen` holds (the fireplace crackle). The ambient sound always loops, whatever its clip's `loop` |
| `sounds.ambientWhen` | string | `"always"` | `always`, `lightsOn` (the item's lights are on: the master switch and its own lights, section 6), `running` |

Clip definition:

| Field | Type | Default | Range | Notes |
|---|---|---|---|---|
| `file` | string | required | | |
| `volume` | float | `1.0` | 0 to 1 | |
| `minDistance` | float | `1.0` | 0.1 to 50 | Full volume within this distance, in meters |
| `maxDistance` | float | `15.0` | 1 to 100 | Silent beyond this distance |
| `loop` | bool | `false` | | For the music of `toggleMusic`: `true` repeats until the next press, `false` plays once and the next press starts it again. `toggleRun`'s sound and the ambient sound loop whatever this says (section 11) |
| `bus` | string | `"sfx"` | `sfx`, `music` | Follows the game's sound effects volume or its music volume, and the master volume |
| `node` | string | the item | | An `fx.` node the sound plays from |

At most 8 clips per item and 16 decor sounds playing at once in the store, nearest first.

### Item `songs[]` element

An item that plays music can have several songs; the player steps through them with `nextSong` (section 11).

| Field | Type | Default | Notes |
|---|---|---|---|
| `sound` | string | required | A clip name in `sounds.clips` (or a file path). A song without one is dropped with a warning |
| `cues` | string | `""` | On a light show controller, the cue file the show plays with this song (section 8) |

- The item is always on one song. `toggleMusic` and `windUp` play it when their `sound` is empty or is one of the
  songs; a light show controller plays it with its cue file.
- Until the player picks another, the item is on the song its music action's `sound` (or `show.music`) names, else
  the first. The song it is on is saved with the item.
- An item with two or more songs gets `nextSong` in its menu. At most 8 songs per item.

---

## 11. Interaction

The player uses an item through actions. SuperDecor shows the prompt in the player's language, so actions come from a
fixed list and packs do not write prompt text.

### Item `interaction.actions[]` element

| Field | Type | Default | Notes |
|---|---|---|---|
| `action` | string | required | From the list below |
| `clip` | string | `"action"` for `windUp`, `shake`, `toggleRun` | Animation clip to play |
| `sound` | string | `""` | Clip name (or file path) to play; for `toggleMusic` the music. Empty: the item's `sounds.interaction` |
| `particles` | string | `""` | Particle `id` to burst (`shake`) |
| `group` | string | all groups | Bulb group for `nextPattern` |

### Actions

| Action | Prompt (English) | What it does |
|---|---|---|
| `toggleLights` | Switch lights | Turns the item's lights, bulbs and halos off or back on, at any time of day (section 6, "Auto lights and the switch"). Saved with the item |
| `nextPattern` | Change pattern | Steps each group (or `group`) to the next entry of its `patterns`. On a string kit it steps the built string through its style's `patterns` (its group is `string`). Saved with the item |
| `toggleMusic` | Play / stop music | Starts or stops `sound` (empty: the item's `sounds.interaction`, or its song when it has `songs`); on a show controller, the show. The music follows its clip's `loop`: with `true` it repeats until the next press stops it; with `false` it plays once, and the next press starts it again |
| `windUp` | Wind up | Plays `clip` once and `sound` once, together (a music box). A press while its clip or its sound still plays does nothing: it runs until it winds down (also when `toggleMusic` plays the same sound) |
| `shake` | Shake | Plays `clip` once and fires the `particles` burst (a snow globe) |
| `toggleRun` | Start / stop | Starts or stops `clip` looping, with `sound` looping (empty: the item's `sounds.interaction`) and `running` particles (a toy train). The sound loops while the item runs, whatever its clip's `loop`, and stops with it |
| `masterLights` | Switch all decor lights | Turns the master switch for all decor lights that follow it. Saved with the store |
| `toggleAutoLights` | Auto lights at night: On / Off ("while open" and "at night when open" for `storeOpen` and `duskWhileOpen`) | Turns the item's auto lights on or off (section 6). Saved with the item |
| `toggleFire` | Extinguish / Light fire | `toggleLights` with a fire's prompts. List the flame cards in `lights.hideWhenOff` (section 6) |
| `toggleMute` | Mute / Unmute | Silences every sound of the item; they play on silently, so unmuting picks them up where they are. Saved with the item |
| `nextSong` | Next song | Steps the item to its next song (section 10, `songs`) and plays it: a music box winds up again, other music starts the new song, a light show starts it with its cue file. Saved with the item |
| `flipBulbs` | Flip bulbs | On a light string kit whose style has bulbs: turns the built string's bulbs the other way up (section 14). Saved with the string |

A clip an action or a day state plays wins over the idle clip (`animation.clip`) on every node property both of them
move, while it plays and while it holds its pose afterward, so an idle loop does not undo a wind-up or an open door.
Between two such clips, the one playing wins, and of two holding their poses, the one played last.

### How the player runs an action

An item lists up to three actions, numbered 1 to 3 in the order of `interaction.actions`. SuperDecor adds, after them,
the actions for what the item has:

- every item with lights (real lights, bulb groups, or a light string kit with bulbs), except a master timer:
  `toggleLights` (unless the item lists `toggleLights` or `toggleFire`) and `toggleAutoLights`;
- an item with two or more `songs`: `nextSong`;
- a light string kit whose style has bulbs: `flipBulbs`.

A pack may list any of them itself to choose its number. The menu numbers them all, up to nine. This scheme is frozen
for 2.4.0.

| Input | When | What it does |
|---|---|---|
| A tap of **E** (SuperDecor's `[Decor Actions] Use Key`) | Aiming at the item, hands empty | Runs action 1 |
| Holding **E** (about a third of a second) | Aiming at the item, hands empty | Opens the item's menu when it has two or more actions; runs its only action otherwise |
| **1**, **2**, **3** (the number keys above the letters) | Aiming at the item, hands empty | Runs action 1, 2 or 3. A number with no action does nothing |
| **1** to **9** (the number keys or the keypad) | In the item's menu | Picks that action |
| The game's **Use** (left click) | Aiming at the item | The game's own: holding it picks the item up to move it. SuperDecor runs nothing on it |

- **The menu.** Holding E opens a small window in the middle of the screen: the item's name as its title, one button
  per action with its number and, where it has one, its state ("Auto lights at night: On", "Extinguish"), a red X,
  and the line "Click an option or press its number". The player stands still and
  the cursor shows while it is open. A click on a button or the action's number picks it; the X, a right click or Esc
  closes it, as do the pause menu, a save, or the item going away. Esc also opens the game's pause menu.
- **No prompt line.** SuperDecor shows no help line for E or for holding it. Under the aim it shows only why a wall,
  ceiling or table item cannot be put down where it is aimed. The action names are the menu's labels in the table
  above; packs do not write prompt text.
- **Why these keys.** Left click is the game's Use: a hold of it carries the item, so it runs no decor action.
  E is the game's Open/Close key for a box in hand and its Next key with Q; SuperDecor
  reads it only with empty hands at decor, so a box in hand keeps the game's meaning. The number keys are bound neither
  by the game's default keys (W, A, S, D, the arrows, Space, Shift, Ctrl, Q, E, R, F, G, C, X, T, P, M, Tab, Enter,
  Esc, Backspace, F5, `=`, `-` and the mouse buttons) nor by SuperDecor (B, G, H, Tab, Y, U, Z, Alt, F4, the arrows
  and the editing keys of Decor Edit Mode).
- **When actions do not run.** In Decor Edit Mode (B) and Precision Mode (G), while the player holds or places
  anything, and while a menu, the computer or a text field is open. In those states the keys keep their usual meaning.
- **Gamepad.** Actions have no gamepad input in 2.4.0 (the gamepad's Use carries the item, as in the game).
- **Rebinding.** The use key and the number keys are SuperDecor settings (`[Decor Actions] Use Key`, default E;
  `Action 1 Key` to `Action 3 Key`, defaults 1, 2 and 3); whatever the player sets, action N is always the Nth entry of
  `interaction.actions`, so a pack can rely on the order.
- `sounds.interaction` plays when an action that names no `sound` runs (format 2 only, policy 3).

### Master switch and timer (`master` block)

An item with a `master` block is a timer for all decor lights: while it is placed, the master switch follows its
schedule. The `masterLights` action still flips the switch until the schedule next changes. With several timers in a
store, the most recently placed one rules: the order of placement is saved with the store, so the same timer rules after
a reload.

- **Moving the ruling timer** (Decor Edit Mode or the game's hold-to-carry) is not a new placement; it keeps ruling.
- **Boxing it up, selling it, or the ruling timer's pack being removed** ends its rule at once. The most recently placed
  of the remaining timers rules from that moment and its schedule applies at once. Placing a boxed timer again is a new
  placement, so it rules again.
- **When no timer is left,** the master switch turns on and stays on until a `masterLights` action flips it. A store
  without timers never has its decor lights held off by a timer that is gone.

| Field | Type | Default | Notes |
|---|---|---|---|
| `master.schedule` | string | `"manual"` | `always`, `dusk`, `storeOpen`, `duskWhileOpen`, `manual` |

---

## 12. Day state

An item can show state N, where N grows by one each in-game day after it was placed. The advent calendar opens door N
on day N.

### Item `dayState` block

| Field | Type | Default | Range | Notes |
|---|---|---|---|---|
| `dayState.max` | int | required | 1 to 31 | The state stays here once reached |
| `dayState.start` | int | `1` | 0 to `max` | The state on the day the item is placed |
| `dayState.sound` | string | `""` | | Clip name played when a new state is reached while the player is near |

State = the smaller of `max` and `start` + (game days since placement). Game days are the game's own day counter, the
"Day N" of the store: `DayCycleManager.CurrentDay`, saved in the game's save as `ProgressionContainer.CurrentDay`
*(names read from the game code)*, which SuperDecor reads once a second. The day the item is placed (the counter's value
at that moment) is saved with it, in SuperDecor's placement file beside the save. The state counts days since placement, not calendar
dates: an advent calendar placed on day 40 shows door 1 that day and door 24 on day 63, whenever that falls.

| What happens | The state |
|---|---|
| A new day starts (the game's next-day start, after the day is finished) | Moves on by one. The new state's clip plays and `dayState.sound` plays if the player is near |
| The save is loaded | Worked out again from the saved placement day and the save's day counter. Every clip up to the state jumps to its last frame; no sound plays |
| The day counter moves by more than one at once (a mod or an edited save) | Moves on by the whole difference, up to `max`; the clips of the states passed over jump to their last frame, the newest one plays, and the sound plays once |
| The day counter is lower than the placement day (an edited save) | `start` |
| The item is moved (Decor Edit Mode, Precision Mode or the game's hold-to-carry) | Kept |
| The item is boxed up and placed again | Starts again at `start` from the day it is placed again: a boxed item has no placement and carries no state |
| The item is sold | Forgotten with the item |

To move a day-state item without losing its state, players move it rather than box it up; the pack's description
should say so.

### In the `.glb`

| Name | Kind | Behavior |
|---|---|---|
| `state.<n>.open` | node | Shown only when the state is at least n |
| `state.<n>.closed` | node | Shown only when the state is below n |
| `state.<n>` | animation clip | Played once when the state reaches n, then held at its last frame. When a save loads at a later state, every clip up to it jumps to its last frame |

`<n>` is a whole number from 1; a leading zero is allowed (`state.07.open`). An advent calendar uses either a closed
door `state.<n>.closed` and an open door `state.<n>.open`, or one door node per day with a clip `state.<n>` that swings
it open. Day-state parts are not part of the item's collider.

---

## 13. Placement surfaces

### Item fields

| Field | Type | Default | Values |
|---|---|---|---|
| `placement.surface` | string | `"floor"` | `floor`, `wall`, `ceiling`, `table` |
| `placement.carriesDecor` | bool | `false` | `true`: other decor can be placed on the item ("Decor that carries decor" below) |

`placement.tags` keeps its meaning (the game's own placing tags). Walls, ceilings and tables have their own field
because the tags go straight into the game's placing code.

### Pivots and the forward axis

Build every model in Blender with **+Z up** and its **front facing −Y** (toward the viewer in Blender's Front view).
The exporter turns that into glTF's +Y up and +Z front, and SuperDecor handles the rest. The object origin is the pivot:

| Surface | Pivot (object origin) | Orientation | Placed on |
|---|---|---|---|
| `floor` | Bottom center | Front −Y | Floors and the ground outside, as today |
| `wall` | Center of the back face, the side that touches the wall | Back is +Y, front −Y faces into the room, +Z up | Walls inside and outside; the back is laid flat on the wall and the player turns the item only around the wall's normal |
| `ceiling` | The top attach point (hook or string top) | +Z toward the ceiling, the model hangs down, front −Y | Ceilings; the player turns it around the vertical |
| `table` | Bottom center | Front −Y | Floors and the ground outside, and the upward-facing tops of tables, shelves, checkouts and decor that carries decor |

*(Inferred, not yet seen in the game: SuperDecor's loader mirrors glTF's Z axis, so the front ends up on the model's
local −Z in the game, and wall placement takes the item's back as its local +Z.)* A table item goes on any surface that
faces up within about 25 degrees of level: the floor, the storage floor and the ground outside as well as table, shelf
and counter tops. A wall, a slope or a ceiling is refused. `transform.offset` and `transform.rotation` still apply
after the surface rule.

### Decor that carries decor

With `placement.carriesDecor` `true`, a placed item is a surface for other decor, as the game's shelves and counters
are: table and floor items stand on its tops, wall items hang on its sides and ceiling items hang under it, by the rules
above (a table item needs a top within about 25 degrees of level). A fireplace takes candles on its mantel and
stockings on its front; a display mat takes a tree. Without it, decor aimed at the item goes through to whatever is
behind or below it, as in earlier versions, and that includes items with `placement.isWalkable`.

- The item's collider (`collision.mode`) is the surface. The default `convexMesh` collider wraps the whole item, so
  decor sits on its outside: across the top of a hollow and in front of a recess. `meshExact` follows the model, so
  decor also goes on inner shelves; `box` gives the item's box.
- What stands on an item stays where it was put: moving or removing the item does not move what was placed on it.
- A light-string kit never carries decor: a kit that sets it keeps `false` and its pack logs a warning.
- Resting on a carrier is not an overlap: the overlap check measures how deep the held item's box reaches into the
  carrier's collider, and up to 2 cm passes, so the outline stays green and the game's own click places it. A wall item
  stays upright, so on a leaning front it reaches in by half its height times the lean. Deeper is an overlap as against
  any furniture: a tall item pushed into an upper shelf turns red.
- A format 1 manifest ignores the field, with the format warning (section 1, policy 1).

---

## 14. Light strings: drape and spiral

A light string, garland or tinsel is sold as a **kit**: one Shop item with a maximum length. Placing it opens a tool in
which the player sets anchor points; SuperDecor builds the string between them (the wire sags between anchors), places
bulbs at the style's spacing, and saves it with the store. Anchors can be set on any surface the player aims at,
including the fronts of shelves and checkouts, so tinsel along fixtures is a drape. Undo works as for other decor edits.

Anchors are positions in the store, not attached to what they were set on: a string laid along a shelf front stays
where it was built when that shelf moves, and a spiral keeps its cone when its tree moves. Moving a kit's handle, in
Decor Edit Mode or Precision Mode, moves only the handle; picking the handle up and putting it down again reopens its
string in the tool.

### Pack `stringStyles[]` element

| Field | Type | Default | Range | Notes |
|---|---|---|---|---|
| `id` | string | required | | |
| `kind` | string | `"bulbs"` | `bulbs`, `segments`, `icicle` | `segments`: a repeated mesh along the wire (garland, tinsel) |
| `bulbModel` | string | required for `bulbs`, `icicle` | | One bulb `.glb`: origin at the socket where it meets the wire, the bulb body along Blender +Z, Blender +Y along the wire ("Axes" below). Each bulb color multiplies both the base color and the emissive color factor of every glowing material of the bulb model (a material whose emissive factor is not black, or that has an emissive texture); emissive strength and an emissive texture apply as usual, so a grayscale hot-core texture works. Build the glowing material white (base color and emissive factor 1, 1, 1) and each bulb shows its color as given, as colored glass by day and as glow at night; other materials (the socket) keep theirs. Halos and the lights that follow string bulbs take the resulting color, as in section 7. Lights, named nodes and animation inside it are ignored: the style's fields drive the glow, the real lights and the halos |
| `bulbAim` | string | `"down"` | `down`, `up`, `alternate` | Which way bulbs point from the wire: `down` hangs them below it, `up` stands them above it, `alternate` gives bulb 0 down, bulb 1 up, and so on ("Axes" below). The player can turn a string's bulbs the other way up ("Flipping the bulbs" below) |
| `bulbColors` | color[] | `["#FFD2A0FF"]` | 1 to 8 | Warm white by default |
| `colorOrder` | string | `"repeat"` | `repeat`, `random` | `random` uses a fixed seed per string, so it looks the same after loading |
| `spacing` | float | `0.30` | 0.05 to 2 | Meters between bulbs (C9 and C7 about 0.30, minis about 0.10). Not used by an `icicle` style, whose bulbs follow `icicle.dropSpacing` and `icicle.bulbSpacing` |
| `wire.diameter` | float | `0.006` | 0 to 0.05 | 0 for no wire |
| `wire.color` | color | `#1E3A1EFF` | | Green; white sets use white |
| `segmentModel` | string | required for `segments` | | One segment `.glb`: origin on the wire's center line at the segment's start, running along Blender +Y to `(0, segmentLength, 0)`, Blender +Z its up ("Axes" below). Lights, named nodes and animation inside it are ignored |
| `segmentLength` | float | `0.5` | 0.05 to 5 | Meters along Blender +Y that one segment model covers |
| `sag` | float | `0.05` | 0 to 0.5 | Sag at the middle as a share of the span; the player can change it in the tool |
| `icicle.dropSpacing` | float | `0.10` | 0.05 to 1 | Meters between drops along the line |
| `icicle.dropLengths` | float[] | `[0.15, 0.3, 0.45]` | 0.05 to 2 | Drop lengths, repeated in order |
| `icicle.bulbSpacing` | float | `0.10` | 0.03 to 1 | Meters between bulbs along each drop; a drop of length d carries floor(d / bulbSpacing) + 1 bulbs, the first on the line |
| `pattern`, `patterns`, `speed`, `seed`, `minLevel`, `emission`, `channels`, `colors`, `period`, `cue` | | | | As in bulb groups (section 7) |
| `lightsEvery` | int | `0` | 0 to 400 | One real light every this many bulbs. 1 gives every bulb a small spot on the wall behind it (with `light.intensity` about 3 and `light.range` about 0.6 m); for a light every 2 m with C9 at 0.30 m, use 7 |
| `light`, `halo` | | | | As in bulb groups |

### Item `string` block (the kit)

| Field | Type | Default | Range | Notes |
|---|---|---|---|---|
| `string.style` | string | required | | A style id of this pack |
| `string.maxLength` | float | `30` | 0.5 to 200 | Meters of string the kit covers. Bulbs = floor(length / spacing) + 1 |
| `string.modes` | string[] | `["drape", "spiral"]` | `drape`, `spiral` | Another name is dropped with a warning |
| `string.spiralBounds` | object | none | | The cone a spiral winds on when its target has no `spiralBounds` of its own ("Spiral bounds" below) |

- **Drape:** anchors one after another; each span sags, except on the ground ("On the ground" below).
- **Spiral:** the player picks a tree (or a point) and the string winds round it from the bottom up, on the cone of
  "Spiral bounds" below; turns and spacing are set in the tool.

The kit item's own `model` is its look in the Shop and in its box. Its `lights` block (schedule, priority, shadows) and
`showChannel` apply to the built string. A `nextPattern` action on the kit (section 11) steps the built string through
its style's `patterns`; the choice is saved with the string.

**Flipping the bulbs.** The player can turn a string's bulbs the other way up: the string tool's V key while building
it (shown in the tool's panel for a style with bulbs), or the kit's `flipBulbs` (section 11) on a built string.
`down` becomes `up` and the other way round, and `alternate` starts with bulb 0 up. The choice is saved with the
string. Spans lying on the ground keep their bulbs up either way.

### Axes: bulbs and segments

Model bulbs and segments in Blender with the axes below; the Blender exporter and SuperDecor's loader turn them the
same way for every model, so nothing else needs setting. Bulb models are usually round, but a socket clip or a flat face
shows which way they turn, so the bulb's +Y matters too.

```
Bulb model, Blender Right view (numpad 3): +Y to the right, +Z up

        +Z
        ^
        |   .-.
        |  (   )   the bulb body extends along +Z
        |   '-'
        |   |=|    socket
  ------o-------> +Y   origin: where the socket meets the wire; the wire runs along +Y

Segment model, same view

        +Z (the segment's up)
        ^
        |~~~~~~~~~~~~~~~~~~~~|   garland or tinsel above, around or below the line
  ------o====================o-------> +Y
    (0, 0, 0)       (0, segmentLength, 0)

A built string, seen from the side (T runs left to right)

         ( )      ( )      ( )      bulbAim "up": each bulb's +Z on +N
          |        |        |
  start --o--------o--------o-----> T, toward the end of the string
          |        |        |
         ( )      ( )      ( )      bulbAim "down": each bulb's +Z on −N
  bulbAim "alternate": bulb 0 down, bulb 1 up, bulb 2 down, ...
```

Along the wire, T is the direction of increasing distance from the string's start (the first anchor of a drape, the
bottom of a spiral). U is world up. N is the up direction
across the wire: N = normalize(U − (U·T)T).

| Axis of the model | In Blender | In the `.glb` (exporter, +Y Up on) | In the game (after the loader's mirror) | On the string |
|---|---|---|---|---|
| Bulb body | +Z | +Y | local +Y | −N for `down`, +N for `up` |
| Along the wire | +Y | −Z | local +Z | T |
| Across the wire | +X | +X | local +X | The right-hand side when looking along T with the bulb's +Z up |
| Segment's up | +Z | +Y | local +Y | +N |

The exporter writes a Blender point (x, y, z) as glTF (x, z, −y); SuperDecor's loader mirrors glTF's Z axis, so a Blender point ends
up at (x, z, y) in the model's space in the game. In Unity terms, a bulb's rotation on the string is
`Quaternion.LookRotation(T, A)` with A = −N or +N.

- **Bulbs** sit at distance i × `spacing` from the start (bulb i), on the wire's center line.
- **Segments** are laid end to end from the start and bent to follow the wire: a point at Blender (x, y, z) of a segment
  goes to the point of the wire at distance (segment start + y × stretch), moved x across the wire and z along N. The
  count is max(1, round(length / `segmentLength`)) and the stretch is length / (count × `segmentLength`), so the last
  segment ends at the string's end.
- **Nearly vertical stretches.** Where the wire is within about 18 degrees of vertical (|U·T| above 0.95), N is not
  defined well, so SuperDecor uses an outward direction O instead: in a spiral, horizontally away from the cone's axis;
  in a drape, out of the surface the nearer anchor of that span was set on. If O is itself nearly along T (a span
  between a floor and a ceiling), O is the horizontal direction toward
  where the player stood when setting the span, saved with the string. There N = normalize(O − (O·T)T) and every bulb
  points out along N, whatever `bulbAim` says; segments take N as their up. Between |U·T| of 0.90 and 0.95 the two
  directions are blended, so no bulb snaps round as a wire turns vertical.
- **On the ground.** A span between two anchors set on surfaces that face up (the ground, a floor, a ramp, the top of
  a table, shelf or counter: the placement rules' floor class, U·n above 0.7) lies straight along them, whatever the
  sag. A span whose lower anchor (or one at most 5 cm higher than the other end) is on such a surface and whose sag
  would take it below that anchor leaves it level instead (its sag depth becomes a quarter of its rise), so it never
  goes under the ground. On both, the bulbs point up (+N), whatever `bulbAim` says. Anchor 0, the kit's handle, holds no
  span up: its saved normal is the kit's up, which a kit on a wall has too.
- **Icicle drops** hang straight down from the line. Their bulbs hang straight down too: each bulb's +Z points down and
  its +Y points out from the store; `bulbAim` applies only to bulbs on the line itself. Bulbs are numbered along the line,
  drop by drop, each drop from the top down.

### Spiral bounds

A tree is a cone, so a spiral winds on a cone, not a cylinder. The cone is a format 2 object of four numbers in meters,
measured in the model as exported:

| Field | Type | Default | Range | Notes |
|---|---|---|---|---|
| `bottomRadius` | float | `0.5` | 0.01 to 10 | Radius of the bottom ring |
| `topRadius` | float | `0.05` | 0 to 10 | Radius of the top ring; 0 for a point |
| `height` | float | `1.5` | 0.05 to 20 | From the bottom ring to the top ring |
| `baseOffset` | float | `0` | 0 to 20 | From the model's origin up to the bottom ring, to skip a pot or a trunk |

The cone's axis is the model's up axis (Blender +Z) through its origin. SuperDecor applies the item's `transform` and
the player's Precision Mode scale to the cone as to the mesh: heights follow the vertical scale, radii the larger of the
two horizontal scales. The string winds on the cone's surface, outside it by the wire's radius.

Where the cone comes from, first match wins:

1. **The target item's `spiralBounds`** (an item field, format 2). Put it on trees and anything else meant to be
   wound: the tree knows its own shape, and every string from every pack then fits it.
2. **The kit's `string.spiralBounds`**, standing on the point the player picks. For a kit meant for one shape (a
   wreath wrap, a post wrap) or for winding round game fixtures and other packs' items.
3. **Neither:** a cylinder fitted to the target's bounding box (radius half its larger horizontal size, from its bottom
   to its top), or 0.3 m wide and 1.5 m high on a bare point.

The string runs from the bottom ring upward until `maxLength` is used or the top ring is reached. The tool starts with
the turn spacing at which a full-length string just reaches the top ring (between 1 and 40 turns); a string too short to
reach the top at one turn stops partway up. The player changes the spacing with the scroll wheel. A cone in a `.glb` (a pair of named nodes) is not part of the format: an empty
node cannot carry a radius without custom properties, and one place for the numbers keeps the generator and the
manifest in step.

### Caps per string

Each built string (every drape and spiral, and each icicle line) has these caps.

| Per built string | Most |
|---|---|
| Anchors the player sets (drape) | 64 |
| Bulbs, icicle drop bulbs included | 2,048 (as a bulb group, section 18) |
| Halos | One per kept bulb, so 2,048 |
| Real lights from `lightsEvery` | 2,048, as many as the bulbs (as an item, section 18) |
| Segments (`kind` `segments`) | 2,048 |

When a string would exceed a cap, SuperDecor thins it evenly along its whole length and never cuts one end off:

- **Bulbs.** With length L and `spacing` s, a string asks for n = floor(L / s) + 1 bulbs. Over the cap C = 2,048, the
  spacing becomes s' = L / (C − 1) and bulb k sits at k × s' for k = 0 to C − 1, so both ends keep a bulb. The kept
  bulbs are numbered 0 to C − 1 in order, and colors, circuits and patterns run over them as over any string. A kit
  reaches the cap only when its length over its spacing is more than 2,047 (200 m at 0.1 m is 2,001 bulbs; at 0.05 m
  it asks for 4,001 and keeps 2,048).
- **Icicle drops.** Over the cap, the drop spacing becomes the smallest value of at least `dropSpacing` × B / C (B the
  bulbs asked for) at which the line has C bulbs or fewer. Drop lengths and the bulbs on each drop do not change; the
  drops spread evenly over the whole edge.
- **Real lights.** With N = `lightsEvery` and n kept bulbs, the string asks for ceil(n / N) lights (section 7). Their cap
  is the bulb cap, so a string always gets every light it asks for, a light on every bulb (`lightsEvery: 1`) included.
- **Segments.** Over the cap, the count is C and the stretch grows to L / (C × `segmentLength`), so the garland stays
  whole.
- **Halos** follow the kept bulbs.

When it thins a string, SuperDecor logs one warning for that string, once per session, naming the item, the string's
length, what it asked for and what it kept. Every real light of a string also counts against the light manager's
whole-store budget (section 6), like any other decor light.

---

## 15. Shop variants

| Field | Type | Default | Notes |
|---|---|---|---|
| `shop.variantGroup` | string | `""` | Items of one pack with the same group show as one Shop entry with a choice |
| `shop.variantLabel` | string | `displayName` | The choice's label (for example "Red", "Warm white") |

Each variant is still its own item with its own `internalName` and ID. A SuperDecor that does not group variants shows
each as its own entry, so the pack works either way.

What the player sees in SuperDecor 2.4.0's Shop:

- **One card per group,** with the number of variants in its corner ("3 options"). The card stands for the group
  with the first variant that the category, search and pack filters let through, in the Shop's current sort order:
  its picture, name and price are on the card. A search that matches only one variant's name still finds the group.
- **A choice in the detail panel:** a button per variant, in the order the manifest lists them, labeled by
  `variantLabel`. Picking one shows that variant's picture, name, price and description; **Add to cart** buys the
  chosen one. Give every variant a name that reads well on its own (for example "Glass Ornament, Red"), because the
  cart, the box and the game's furniture list show the name, not the label.
- Groups are per pack: two packs with the same group name show two cards. Leading and trailing spaces in the group
  name are ignored; otherwise names must match exactly.

---

## 16. glTF node and clip names

Names are Blender object, material and action names, lowercase by convention; matching ignores case, and parts after
the ones listed are ignored (section 2).

| Name | Kind | Meaning | Section |
|---|---|---|---|
| any node with a `KHR_lights_punctual` light | light | A real light | 6 |
| `light.<group>` | light node | A light that follows bulb group `<group>` | 7 |
| `bulbs.<group>` | mesh node | Bulbs of group `<group>`, drawn as one mesh per node | 7 |
| `fx.<name>` | empty node | Anchor for particles and sounds; `fx.<preset>` runs that preset by itself | 9, 10 |
| `state.<n>.open`, `state.<n>.closed` | node | Day-state parts | 12 |
| `glass`, `water`, `ice`, `flame` | material | Picks that SuperDecor shader | 4 |
| `idle` | clip | The usual idle clip name (`animation.clip`) | 3 |
| `action` | clip | Default clip of `windUp`, `shake`, `toggleRun` | 11 |
| `state.<n>` | clip | Day-state clips; reserved, never picked as the idle clip | 12 |

Blender 5.3 writes each light on its own node, named after the Blender light object, with a rotation of −90 degrees
about X and no child nodes *(observed in the exporter's output)*. SuperDecor
reads the light and its name from that node, so name the Blender light object; the name of the light data does not
matter. A spot shines down that node's −Z axis, which is the way the spot shines in Blender. A child node named
`<name>_Orientation` that carries the light, as an older exporter writes, is still read: the light then takes its
parent's name.

A model that carries any of these node names, or any light, keeps its node tree in the game (as animated models already do),
so every named node is a real object that lights and particles can hang from. A model with none of them is merged into
one mesh as before.

Material `extras` read by SuperDecor (Blender custom properties on the material): `sdShader`, `sdDistortion`, `sdFrost`,
`sdFlipbook` (section 4).

---

## 17. Blender export settings

For Blender 5.3's glTF exporter:

| Setting | Value |
|---|---|
| Format | glTF Binary (`.glb`) |
| Transform > +Y Up | On (default) |
| Data > Mesh | UVs, Normals on; Vertex Colors only when the model uses `COLOR_0`; Attributes on for bulb groups |
| Data > Lighting > Punctual Lights | On for items with lights |
| Data > Lighting > Lighting Mode | Standard (in Python: `export_import_convert_lighting_mode='SPEC'`) |
| Include > Custom Properties | On when materials use `sdShader` or other extras |
| Data > Compression | Off (no Draco) |
| Images | Automatic (PNG) or JPEG; not WebP |
| Animation | Actions, with the clip names of section 16 |

---

## 18. Limits

| What | Most per item |
|---|---|
| Bulb groups | 16 |
| Bulbs per group | 2,048 |
| Real lights (authored and generated) | 2,048 |
| Particle emitters | 4 |
| Sound clips | 8 |
| Interaction actions | 3 (the menu adds SuperDecor's own, section 11, up to 9) |
| Songs | 8 |
| `lights.hideWhenOff` nodes | 16 |
| Day states | 31 |
| Bulbs, halos, real lights and segments per built light string | Section 14, "Caps per string" |

What happens over a limit, and who says so:

- **Bulb groups, particle emitters, sound clips, actions, songs and `hideWhenOff` nodes** beyond the limit are dropped in list order, and every
  number outside its range is clamped, when the item is registered (`DecorItemData.Validate`). From SuperDecor 2.4.0 the
  log names each one: one warning for the parts dropped over a limit, and one for each clamped value with the value
  written and the value used (a code pack's items as `[ExpansionAPI]` warnings that name the item and the field).
- **`dayState.max`** above 31 is clamped to 31, with the same warning.
- **Bulbs per group and real lights per item** depend on the model, so they are applied when the model loads: the
  parts beyond the limit are dropped with one warning per item and limit.
- **Light strings** have their own caps and thin evenly, with one warning per string (section 14, "Caps per string").
- **The manifest itself** is checked once per pack by the format gate: one warning for format 2 fields in a format 1
  manifest, one for unknown fields in a format 2 manifest (section 1).

Whole-store budgets (lights on at once, particles, sounds) are in sections 6, 9 and 10.

---

## 19. Deterministic IDs

Every item gets a permanent in-game ID computed from `packId` and `internalName` alone. Data packs and code packs use the
same algorithm, so an item keeps its ID if a pack moves from one kind to the other. Format 2 does not change it.

### The algorithm

```csharp
const int EXPANSION_ID_START = 760000;
const int EXPANSION_ID_END   = 999999;

string combined  = $"{packId}:{internalName}";
byte[] hashBytes = SHA256.HashData(Encoding.UTF8.GetBytes(combined));
uint   hashValue = BitConverter.ToUInt32(hashBytes, 0);          // first 4 bytes, little-endian
int    range     = EXPANSION_ID_END - EXPANSION_ID_START;        // 239999, no +1
int    id        = EXPANSION_ID_START + (int)(hashValue % range); // 760000 to 999998
```

### The rules

- The hash input is `packId`, a colon, then `internalName`, UTF-8 encoded. The pack's id feeds the hash, never
  SuperDecor's own id.
- The divisor is `END` minus `START` (239,999) with no +1, so the highest ID is 999998 and 999999 is never produced.
  This is deliberate: every placed item in every save was given its ID with this divisor, and changing it would move most
  IDs and lose placed decor.
- `IsExpansionItem(id)` accepts 760000 to 999999, including 999999.
- If two different items hash to the same ID, the second retries with `internalName` plus `_1` up to `_99`.
- Two items with the same `packId` and `internalName` are refused.

### Why `packId` and `internalName` never change

A player's save stores the ID of each placed item. Rename the pack id or an internal name and the ID no longer matches,
so placed items vanish from saved stores. Everything else (shown name, description, price, model, transform, every
format 2 field) can change between versions. Variants, kits and day-state items are ordinary items with their own
internal names.

---

## Checklist for pack authors

- [ ] `formatVersion` is `1`, or `2` with `minSuperDecorVersion` when any format 2 field or glTF convention is used.
- [ ] `packId` is reverse-domain (`com.yourname.packname`) and will never change.
- [ ] Every `internalName` is `lowercase_with_underscores`, unique in the pack, and will never change.
- [ ] Every path (model, icon, sounds, cues, cookies, bulb and segment models) matches a file in the pack.
- [ ] Models are `.glb`, +Z up and front −Y in Blender, origin at the pivot of their surface (section 13).
- [ ] Trees and anything else meant to be wound by a spiral string carry `spiralBounds` (section 14).
- [ ] Lights were exported with Lighting Mode Standard; bulbs carry their number in `TEXCOORD_1` or `_BULB_INDEX`.
- [ ] Sounds are mono OGG or WAV at 48 kHz.
- [ ] Vectors are `[x, y, z]`; colors are `"#RRGGBB"` or `"#RRGGBBAA"`.
- [ ] The pack page says which SuperDecor version it needs.
