# Fiber materials

## Start without a recipe

After [building Fiber](README.md#build), choose a material and inspect a field before baking:

```sh
work=$(mktemp -d out/materials.XXXXXX)
./out/csfiber list materials --json
./out/csfiber describe walnut --json
./out/csfiber describe walnut --field finish --json
./out/csfiber generate walnut "$work/desk" 512 --set finish=satin --set seed=83
./out/csfiber surface quality "$work/desk"
./out/csfiber describe linen --field coarseness --json
./out/csfiber generate linen "$work/napkin" 512 --set coarseness=fine --set color=sage
./out/csfiber quality "$work/napkin"
```

`generate` accepts the fields listed by `describe`. Named settings resolve to numbers in `source.fiber`: `finish=satin` sets `varnish=0.5` on walnut, while `generate satin` selects a fabric. An explicit `--set varnish=0.7` wins in either order. For an invalid setting, read `alternatives` on stderr and retry with the same unused directory.

Edit `source.fiber` using `schema` and `edit` for cloth, or `surface check` and `surface edit` for other materials. To reproduce the maps, use `recipe.fiber` at the original size and profile. Run `bake` for [woven cloth](README.md#bake-the-fabric) or `surface bake` for [walnut](examples/walnut.fiber), [painted metal](examples/painted-metal.fiber) and [concrete](examples/mineral.fiber).

## Bake a cloth collection

```sh
./out/csfiber generate linen "$work/samples" 640 --set seed=83 \
  --vary sheen=0.1:0.6 --count 3 --variation-seed 91
./out/csfiber quality "$work/samples"
./out/csfiber bake "$work/samples/v02/recipe.fiber" "$work/replay" 640
```

The variation seed selects the sheen values; the material seed keeps the weave fixed. `--vary` uses the same ranges as `explore` (`schema --json` → `inspection.vary`), but writes final maps for 1–24 members. Each member has a standalone `recipe.fiber`. Edit a named variant in the collection's `source.fiber` to keep its siblings unchanged.

## Upholstery, housings, grips and composite panels

Each name is a complete recipe. `describe NAME --json` lists the effective settings for a 100 mm tile. Use `--set` to change them or start a file with `family = NAME`.

| Starting materials | Structure mask | Finish control |
|---|---|---|
| `full_grain`, `suede`, `synthetic_leather` | `pores.png` | `dressing` |
| `abs`, `acrylic`, `polypropylene` | `mold.png`, plus `micrograin.png` when enabled | `gloss` |
| `rubber`, `silicone`, `foam` | `cells.png` | `sheen` |
| `carbon_fiber`, `fiberglass` | `weave.png` | `resin` |

```sh
./out/csfiber generate full_grain "$work/seat" 512 --set color=673728
./out/csfiber generate abs "$work/case" 512 --set finish=soft-touch
./out/csfiber generate foam "$work/pad" 512 --set porosity=0.35 --set relief_mm=0.4
./out/csfiber generate carbon_fiber "$work/panel-carbon" 512 --set resin=0.85
```

Higher finish values lower roughness without relocating the pattern. On plastics, `finish=soft-touch` sets `gloss=0.15`; it describes appearance, not elasticity. On composite panels, `resin` controls surface roughness over the weave, not a separate refractive coat. A layered shader needs its own coat thickness and index of refraction.

For `acrylic`, the PNGs describe the surface only: base color, roughness, metallic, height, normal and authoring masks. Read `transmission` (shader weight), `ior` (dimensionless) and `thickness_mm` (sheet thickness, not relief) from `recipe.fiber` or `manifest.json` → `fields[].effective`. Apply them in a transmission-capable shader with suitable geometry. The maps do not implement refraction, volume absorption or transparency; changing these constants alone leaves every PNG intact.

## Wood, bare metal and stone

Each name below is a complete starting recipe: use `family = oak` in a file or `generate oak` directly. Try the settings on a fresh bake, then edit its `source.fiber`. Spacings are approximate: whole passes, rings or cells must fit the repeating tile.

```sh
./out/csfiber generate oak "$work/table" 512 --set cut=quarter --set knot_mm=4
./out/csfiber generate steel "$work/panel" 512 --set brush_direction=vertical --set finish=glossy
./out/csfiber generate marble "$work/counter" 512 --set branching=0.9 --set vein_spacing_mm=35
```

| Starting material | Structure to inspect | Try with `--set` |
|---|---|---|
| `oak` | Open vessels grouped along the earlywood of a tabletop | `cut=quarter` |
| `walnut` | Finer vessels and flowing grain | `grain_flow=0.3` |
| `pine` | Growth bands bending around a knot | `knot_mm=8` |
| `plywood` | Alternating veneer ends on a cut edge | `ply_mm=2` |
| `steel` | Brushed appliance panel | `brush_direction=vertical` |
| `aluminium` | Fine tracks on an extrusion | `brush_mm=0.23` |
| `copper` | Rolled sheet without tool passes | `machining=0.4` |
| `brass` | Milled hardware | `machining_mm=1.6` |
| `marble` | Secondary veins separating from the main veins of a counter | `branching=0` to remove forks |
| `granite` | Mica clusters among lighter grains | `crystal_mm=4` |
| `travertine` | Elongated cavities along the bedding planes | `cavity_density=0.35` |

`varnish` on wood and `polish` on metal and stone change roughness, not placement. On oak and pine, `seed` places the knot, `knot_mm=0` removes it, and `cut` selects `flat` or `quarter`. Bare metals have full metallic coverage. Their directional marks affect relief and roughness, not a separate optical anisotropy channel. `color` changes the metal tint or stone base without moving the pattern. Use `painted_metal` for a coating over exposed steel.

## Masonry, ceramics, glass and paper

Each name below works as `family = NAME` or with `generate`. The square repeat is 100 mm by default except for brick (240 mm). Increase the pixel count or reduce `tile_mm` to resolve finer detail.

| Surface | Structure | Finish |
| --- | --- | --- |
| `mineral` (concrete) | `pore_depth_mm` changes relief without moving pores | `polish` |
| `brick` | `mortar_mm` sets the joint width in a staggered repeat | `polish` |
| `plaster`, `asphalt` | `aggregate_mm` sets grain scale | `polish` |
| `porcelain`, `glazed_ceramic`, `terracotta` | `body_mm` sets fired grain size | `glaze` changes roughness over the same grain and pits |
| `paper`, `cardboard`, `kraft` | `fiber_mm` sets approximate strand length | `coating` reduces roughness; `color` only tints the sheet |
| `glass` | `frost_mm` sets etch spacing | `polish=1` is clear; lower values expose frosting |

```sh
work=$(mktemp -d out/glass.XXXXXX)
./out/csfiber generate glass "$work/clear" 512
./out/csfiber generate glass "$work/frosted" 512 --set polish=0.15 --set frost_mm=0.8
./out/csfiber generate glass "$work/tinted" 512 --set color=97C5AE --set thickness_mm=8
./out/csfiber surface quality "$work/tinted"
```

All three glass bakes supply an sRGB tint, roughness, zero metallic, height and normal maps. `frost.png` is an authoring mask, not opacity. At full polish the mask remains available but the relief is flat. Read `transmission` (default 1), `ior` (1.52, dimensionless) and `thickness_mm` (6 mm unless overridden) from `recipe.fiber` or the manifest's `fields[].effective`. These constants do not change the PNGs. Set transmission and IOR on a refractive shader and supply the pane thickness in the target application. Use the tint for transmission, not opaque paint. Fiber does not simulate refraction or distance-dependent absorption.

## Natural surfaces, food and optical materials

Try a pair of skin tiles with the same pores but different relief:

```sh
work=$(mktemp -d out/skin.XXXXXX)
./out/csfiber describe skin --field pore_depth_mm --json
./out/csfiber surface bake examples/mat07-skin.fiber "$work/base" 512
./out/csfiber generate skin "$work/deep" 512 --set seed=123 --set tile_mm=50 --set pore_depth_mm=0.15
./out/csfiber surface quality "$work/deep"
```

Only `height.png` and `normal.png` change. For other examples, use `examples/mat07-<name>.fiber` (`fruit-skin.fiber` uses the family `fruit_skin`). `polish` adjusts roughness without moving features. Unlock the mask before editing placement fields such as `aggregate_mm` or `fiber_direction`.

| Family | Structure and control |
|---|---|
| `soil`, `sand` | `aggregate_mm` scales clusters with fine grains or raised grains from the shared pore grid. |
| `rock`, `bark` | The same pitch controls tilted strata with cracks or wandering longitudinal fissures. Both use periodic fields and micrograin. |
| `skin`, `bone` | Shared pore cells cut fine follicles along creases or sparse cavities in a dense matrix. `pore_depth_mm` changes depth only. |
| `fur` | Periodic filaments bend in bundles. Set `fiber_mm` and `fiber_direction` (`vertical` or `horizontal`). This is a surface, not groom geometry. |
| `fruit_skin`, `bread`, `chocolate` | Adjust `pore_depth_mm` for dimples with raised rims, two scales of crumb or bubbles in a moulded tablet. All combine pore cells and micrograin. |
| `water`, `ice`, `wax`, `emissive` | `detail_mm` spaces periodic wave crests, frost, cooling patterns or diffuser lenses. The mask describes surface structure, not opacity or emitted light. |

The last four recipes export unlit base color, roughness, zero metallic, height, normal and a mask. Read the following **constants** from `recipe.fiber` or `manifest.json` → `fields[].effective`. Changing them alone does not alter any PNG:

- Water and ice need a refractive shader with `ior`, `transmission` and a physical path length (`thickness_mm`). Waves are static relief, not a fluid simulation.
- Wax needs subsurface scattering. Use `subsurface` as the weight and convert `scattering_mm` to the application's distance units.
- For an emissive panel, use `emission_color` (sRGB) and `luminance_cd_m2` (cd/m²) on a compatible emission shader. Calibrate intensity in the target application. `color` remains the reflective tint.

## Lay out ceramic or wood pieces

```sh
work=$(mktemp -d out/layout.XXXXXX)
./out/csfiber generate porcelain "$work/grid" 512 --set layout=grid --set joint_color=81796C
./out/csfiber surface bake examples/mat08-herringbone.fiber "$work/oak" 1024
./out/csfiber surface quality "$work/oak"
```

Use `layout` on porcelain, glazed ceramic, terracotta, oak, walnut or pine. The default `none` takes no piece or joint settings. `piece_width_mm` and `piece_length_mm` include the joint and must divide `tile_mm`. Set `joint_mm` below the narrowest cut. The recessed mineral filler has independent `joint_color` and `joint_roughness`. White in `joint.png` means filler; the grain or body mask remains separate.

`grid` aligns the pieces. `offset` and `brick_bond` shift alternate rows by a quarter and half pitch respectively. Both need even row counts, as do `hexagon` and `chevron` (horizontal intercept and vertical run at 45°). `mosaic` subdivides alternate cells and needs even counts on both axes. `herringbone` needs even rows and a length equal to two or more whole widths. `random_plank` varies end cuts around a nominal length greater than the width, with at least two lengths per repeat.

Set `layout_direction=horizontal` for a quarter turn and `layout_x_mm` / `layout_y_mm` to shift the origin. `layout_seed` controls plank cuts and `piece_variation` controls texture offsets, tone and square-piece rotation. Use `color` and the family finish for the face. For cloth stripes or checks, use repeating `warp` colors alone or with `weft` colors instead of a surface layout.

## Recolor painted metal

This changes the paint without moving the scratches. Run from the repository root after [building Fiber](README.md#build). The example uses `jq` to read JSON.

```sh
src=examples/painted-metal.fiber
work=$(mktemp -d out/steel.XXXXXX)
./out/csfiber surface bake "$src" "$work/blue" 512
rev=$(./out/csfiber surface check "$src" 512 | jq -er .revision)
./out/csfiber surface edit "$src" --revision "$rev" --scope recipe \
  --field color --value B54732 | jq -ej .source > "$work/red.fiber"
./out/csfiber surface bake "$work/red.fiber" "$work/red" 512
./out/csfiber surface quality "$work/red"
cmp "$work/blue/scratches.png" "$work/red/scratches.png"
```

`cmp` should print nothing. Compare `albedo.png` to see the new color. Exposed steel stays the same. Use `color` for tint and `paint` for the finish.

`mask_locked` protects placement by default. To change a field marked `changes_mask`, first edit `mask_locked` to `false`, save the returned `source`, then run `surface check` on that file for its new revision. Unlocking alone does not move the pattern.

## Match wear on ABS and painted steel

```sh
work=$(mktemp -d out/wear.XXXXXX)
./out/csfiber generate abs "$work/abs" 512 --set scratch_density=0.8
./out/csfiber surface bake examples/mat09-rust.fiber "$work/steel" 512
cmp "$work/abs/scratches.png" "$work/steel/scratches.png"
```

Match `tile_mm`, `scratch_density` and `scratch_seed` (`auto` follows `seed`). ABS defaults to clean and develops pale, shallow cuts without metal. Painted steel defaults to density 0.45. `scratches.png` records through-cuts, not every light scuff. On steel, `rust` replaces exposed metal with rough oxide. `rust.png` is absolute coverage inside the cut, not another multiplier. Change `rust_seed` to move oxidation only. Set `rust=0` to remove it and `scratch_density=0` for intact paint.

## Add raised grain to concrete or paint

Save either recipe as a `.fiber` file. Run `surface check`, then `surface bake` as above.

```text
family = mineral
micrograin = 0.8
micrograin_mm = 0.72
micrograin_depth_mm = 0.036
```

```text
family = painted_metal
micrograin = 0.55
micrograin_mm = 0.38
micrograin_depth_mm = 0.012
```

`micrograin` sets the strength (0–1). Zero is the default and writes no extra map. `micrograin_mm` sets the approximate spacing (0.1–4 mm). Grains roughen and raise the remaining cement paste or paint, fading out in pores and scratches. `micrograin.png` shows that coverage. The added height in millimetres is coverage times `micrograin_depth_mm` (0–0.06 mm), up to rounding.

`micrograin_seed = auto` follows the recipe seed. Set it to an unsigned 64-bit integer, including `0`, to move the grains without moving pores or scratches. Unlock the mask before editing seed, spacing or strength. Depth and color can change while locked.

## Edit one cloth variant

```sh
./out/csfiber schema examples/collection.fiber --field color --variant twill --json
```

Use `--scope variant --variant twill` with `edit` to target just that member. A value may come from a shared header, palette or preset. Don't overwrite the origin to change one variant. Keep relative references valid when saving `source`; use `expand` for a standalone recipe.

## Use an existing texture

To wear just part of a painted panel, put `inputs/panel.png` and
`inputs/wear.png` next to `panel.fiber` in an `inputs/` subdirectory.
For two 256 × 128 images, use this recipe:

```ini
family = painted_metal
tile_mm = 100
input_albedo = inputs/panel.png
input_mask = inputs/wear.png
```

```sh
./out/csfiber surface check panel.fiber 256x128
./out/csfiber surface bake panel.fiber out/panel 256x128
./out/csfiber surface quality out/panel
./out/csfiber surface bake out/panel/recipe.fiber out/replay 256x128
```

Black keeps the original albedo. White uses the full procedural material,
including its paint color and scratches. Gray blends by coverage in linear
light. The uncovered base uses the supplied color and height (otherwise the
recipe color and zero height), roughness 0.5 and metallic 0. Generated masks
also follow coverage. Normals can change one pixel across a relief boundary.

For `material_layers` with `invert: true`, subtract the exported mask from
the referenced `coverage` image (`input_mask`), or from 1 if absent. The
mask already includes coverage. For example, paint occupies coverage minus
scratches, and a tiled substrate occupies coverage minus joints. Selecting
channels without that mask drops the coverage reference and its inversion.

| Optional field | Non-interlaced PNG, no alpha | Meaning |
| --- | --- | --- |
| `input_albedo` | RGB, 8 bits per channel | sRGB base color |
| `input_mask` | Grayscale, 8 bits | Linear procedural coverage, 0–255 |
| `input_height` | Grayscale, 16 bits | Linear elevation, black = 0 mm, white = `height_scale_mm` from `surface check` |

Without a mask, supplied planes replace just those procedural maps. For a
normal from a scan, set `input_height = inputs/scan.png`, omit the mask and
select `--channels normal`. Fiber takes wrapped differences of the final
height using `tile_mm` on both axes. Rows run from top to bottom; native
normals use tangent +Y up. Each image covers one square physical repeat even
at rectangular resolution. Match the requested pixel dimensions exactly;
Fiber does not resize, flip or repair seams. Export without ICC or EXIF
metadata. Untagged samples use the color space in the table; conflicting
gamma or sRGB tags are rejected.

Use `inputs/name.png` relative to the recipe (working directory for
`generate --set`). Use a plain `inputs/` directory and regular files, not
symlinks. Keep both the directory and files stable throughout the command.
Start the name with a lowercase letter; use up to 48
lowercase letters, digits, hyphens or underscores. Set `none` to disable an
input. Run `surface check` at the intended size after editing. The revision
identifies recipe text; `inputs` lists each file and its SHA-256 separately.
Move the entire bake, including its byte-for-byte `inputs/` copies, to replay
or run `surface quality` without the originals. Use a new output directory.

## Export surface channels

```sh
f=./out/csfiber
work=$(mktemp -d out/export.XXXXXX)
r=examples/mat09-rust.fiber
"$f" surface check "$r" 512
"$f" surface bake "$r" "$work/mask" 1024x512 --channels rust
"$f" surface bake "$r" "$work/metal" 512 --channels normal,roughness,metallic --target gltf
"$f" surface quality "$work/metal"
"$f" surface bake "$work/metal/recipe.fiber" "$work/replay" 512 --channels normal,roughness,metallic --target gltf
"$f" generate glass "$work/pane" 4096 --set tile_mm=100 --channels roughness,normal
```

`surface check`, `surface bake` and surface `generate` accept a square side or `WIDTHxHEIGHT` (128–8192 per axis). Start at 128–512 for previews. Each pixel integrates four fresh samples. Both axes still span `tile_mm`: a rectangular image changes texel spacing, not the physical shape of a tile. Memory scales with pixels and selected maps; a full 8192² set can require over a GiB of RAM. Use a fresh directory for each bake.

Read `layers[].file` from native `surface check` without `.png` for valid input names. Omit `--channels` for the whole set. Select `normal` without writing its intermediate height map. Use named coverage masks such as `joint`, `scratches` or `rust` rather than assuming a numeric material ID. In extended manifests, `delivery` records width, height, input channels (empty means all) and target for replay; `pixels` is the width. Older square native manifests need only `pixels`. `layers` lists the actual PNGs, not shader connections.

| `--target` | Texture convention |
|---|---|
| `native` (default), `blender` | Separate maps, OpenGL +Y normal, roughness. Use Non-Color for data in Blender. |
| `gltf` | glTF 2.0 +Y. Request both roughness and metallic for `metallic_roughness.png`: G roughness, B metallic, unused R 255 (not baked AO). A single requested scalar stays separate. |
| `unreal` | Separate maps, DirectX −Y normal. Do not flip green again on import. |
| `unity` | Custom Shader Graph inputs, +Y normal, separate `smoothness.png` (1 − roughness), not an HDRP mask map. |

These are texture conventions, not complete scene files. Albedo excludes lighting and AO. Surface PNGs are 8-bit except 16-bit height. For glass and acrylic read `ior`, `transmission` and `thickness_mm` from effective fields and use a compatible shader. Transmission is not opacity. Missing maps return `E_CHANNEL` before writing: no fabricated opacity, emission, specular, coat weight/roughness/normal, subsurface, thickness, transmission or ID textures. Separate AO, sheen and signed anisotropy direction/strength are cloth outputs, not generic surface channels. Cloth keeps its square size limits and `--profile standard|layered`; it does not take these surface options.

## Connect the maps

Use `manifest.json` to find the files, color spaces and physical repeats. A larger pixel size resolves more detail; it does not enlarge the pattern.

- Decode `albedo.png` as sRGB. Treat the other maps as linear data. Surface masks (for example `grain`, `brush`, `veins` and `micrograin`) are for editing, not another multiplier on the finished material.
- Use the tangent-space OpenGL +Y normal (−Y for Unreal), or drive displacement from the 16-bit height. Using both at full strength doubles the relief. Height in millimetres is the normalized sample times `height_scale_mm`.
- For woven cloth, `axis.png` encodes signed anisotropy. Decode `(255 * sample - 128) / 127` after filtering. Magnitude gives strength; positive follows warp (V), negative follows weft (U).
- With `--profile layered`, multiply linear albedo by the field and fiber gains. Each gain is `1 + (byte - 128) / 255`, where byte 128 is neutral. When one UV unit spans one weave tile, sample each layer at `UV * tile_mm / repeat_mm` with repeat wrapping. The field spans multiple weave tiles.

## Recover from a failed command

Use a fresh bake directory on `E_EXISTS` (exit 1). For invalid input (exit 2), read `code`, `field`, `rule` and `alternatives` on stderr. On `E_REVISION`, refresh `schema` for cloth or `surface check` for other materials. A successful `check` describes a plan, not a completed bake.
