# Corpus Fiber

Corpus Fiber is an offline baker that turns a short cloth or surface recipe into a tileable PBR map set.

![Close-up of blue-green and honey yarns crossing in a herringbone weave on folded cloth.](https://media.vespuc.ci/v1/fiber/herringbone.jpg)

*Herringbone wool. A Blender close-up uses the 2048 × 2048 maps from the recipe below. The 16-bit height map gives the twisted strands their relief.*

The cloth path targets opaque woven upholstery and writes an analytic height field — backing, yarns, loops and bundle microdetail — with no network access, account, renderer, GPU, model weights or language runtime beyond the Blood standard library. The maps are appearance estimates for the engine version that produced them, not physical measurements, and Fiber is not a textile production simulator or a validated replacement for a DCC. See [Scope and limits](#scope-and-limits).

## Quick Start

Use the macOS arm64 build of **Blood 0.0.22** and Clang. Extract the SDK as a unit so `blood`, `share/` and `std-store/` stay together. Put the extracted directory on `PATH`. From the repository root, confirm `blood -V` reports `0.0.22`.

```sh
mkdir -p out
blood -V
blood load .
blood check
blood lint
blood build --release -o out/csfiber
cat > out/tweed.fiber <<'EOF'
preset = wool
warp = #174352
weft = #E6BA80
warp_plies = 3
weft_plies = 2
warp_turns = 11
weft_turns = -9
fiber_density = 0.95
melange = 0.65
EOF
./out/csfiber bake out/tweed.fiber out/tweed 2048 --profile layered
./out/csfiber quality out/tweed
```

The `wool` preset supplies the herringbone pattern. The recipe twists three strands into the warp and two into the weft, then adds fine fiber detail.

A successful bake exits 0 and writes a new output directory containing `manifest.json`, `recipe.fiber`, `source.fiber`, `quality.json` and, for the layered profile, ten PNG maps: `albedo.png`, `normal.png`, `height.png`, `roughness.png`, `metallic.png`, `ao.png`, `sheen.png`, `axis.png`, `field.png` and `fiber.png`. No account or hosted service is needed at any step.

Always supply a **new** output directory inside an existing parent. The CLI refuses to overwrite an existing directory (exit 1, `E_EXISTS`) and preserves its previous bytes; retry in a new directory. A bake is complete only when it exits 0 and `manifest.json` is present.

## A small edit: recolor the warp

Change the blue-green warp to rust. Keep the warm weft, twist and seed fixed.

```sh
sed 's/#174352/#9D3724/' out/tweed.fiber > out/rust.fiber
./out/csfiber bake out/rust.fiber out/rust 2048 --profile layered
./out/csfiber quality out/rust
cmp out/tweed/normal.png out/rust/normal.png
```

Only `albedo.png` changes. All nine other maps, including `normal.png` and `height.png`, are byte-for-byte identical. At chair distance the two yarn colors blend; the close-ups show the individual strands.

![Two upholstered chairs, with a matching close-up of the petrol and rust yarns beneath each chair.](https://media.vespuc.ci/v1/fiber/armchair.jpg)

*Petrol warp on the left, rust on the right. Both chairs use the same 40 mm weave repeat. The furniture and close-ups were rendered in Blender.*

## Procedural surfaces

Use `surface` for a single material without a weave or preset. Each example is a complete one-line recipe. `surface check` reports only that family's editable `fields` with effective values, defaults, units, limits and `changes_mask`. SIZE is 128–2048 px, default 512.

| Example | Recipe | Color (sRGB) | Additional settings and defaults | Example edit |
| --- | --- | --- | --- | --- |
| [American walnut](examples/walnut.fiber) | `family = walnut` | `75452E` | `grain_mm = 5.5` (2–16 mm), `grain_flow = 0.7`, `varnish = 0.5` | `varnish = 0.85` changes only roughness |
| [Painted steel](examples/painted-metal.fiber) | `family = painted_metal` | `347397` | `scratch_density = 0.45`, `paint = 0.5` | `color = B54732` recolors paint, not exposed steel |
| [Fine concrete](examples/mineral.fiber) | `family = mineral` | `B8B2A6` | `pore_depth_mm = 0.32` (0–1 mm), `polish = 0.5` | `pore_depth_mm = 0.75` changes height and normal, not pore locations |

Ratios run from 0 to 1. `varnish`, `paint` and `polish` control the finish, not the tint. `color` accepts six hex digits with an optional leading `#`. `seed` is an unsigned 64-bit integer (42 by default). `tile_mm` sets the square repeat (50–1000 mm, default 100). A larger tile covers more material at the same nominal feature size. Increase pixel count to resolve fine features; resolution does not set their spacing. A seamless tile can still show recognizable repeats.

```sh
./out/csfiber surface check examples/walnut.fiber 512
./out/csfiber surface bake examples/walnut.fiber out/walnut 512
./out/csfiber surface quality out/walnut

# Edit each original separately. jq is only used to read the CLI's JSON.
change() {
  src="examples/$1.fiber"
  rev=$(./out/csfiber surface check "$src" | jq -er .revision) &&
  result=$(./out/csfiber surface edit "$src" --revision "$rev" --scope recipe --field "$2" --value "$3") &&
  printf '%s' "$result" | jq -ej .source > "out/$1-edited.fiber"
}
change walnut varnish 0.85
change painted-metal color B54732
change mineral pore_depth_mm 0.75
./out/csfiber surface bake out/painted-metal-edited.fiber out/red-steel 512
```

Edits return a candidate without writing it. `mask_locked = true` protects placement: to change seed, repeat, grain or scratch density, first edit `mask_locked` to `false`, save the returned `source` and use its new revision. A stale revision fails with `E_REVISION`. The lock applies to `surface edit`, not to authoring a new file. `material_layers` groups the structure and finish controls; an empty mask means the whole tile. Only the paint layer uses the inverse of exposed steel coverage.

Use `albedo.png` as sRGB and the other five maps as linear data. The family mask (`grain.png`, `scratches.png` or `pores.png`) is for editing; do not multiply it into the finished maps. `metallic.png` equals exposed coverage for steel and is zero otherwise. Use `roughness.png` and **either** OpenGL +Y `normal.png` **or** 16-bit `height.png` (normalized sample × `height_scale_mm`), not both at full strength. Normals use wrapped differences of the exported height. Repeat each map at the declared `repeat_mm`.

`surface quality` rebuilds all six maps from the saved source and checks the manifest, standalone `recipe.fiber` and decoded PNG samples. To replay, bake `recipe.fiber` into a fresh directory at the same size with the same version. The maps repeat; the revision tracks source bytes and engine version, so expanding the original can change it.

## Automation

After building, start with fresh paths. The input is one line: `preset = linen`. Ask `describe` about one setting or use `schema --json` for the full recipe schema. The client, not Fiber, changes `threads` back to 48.

```sh
./out/csfiber --version
./out/csfiber describe threads --json
./out/csfiber check examples/linen.fiber 512 --profile layered
printf 'preset = linen\nthreads = 999\n' > out/bad.fiber
./out/csfiber check out/bad.fiber 512 --profile layered || test "$?" = 2
sed 's/threads = 999/threads = 48/' out/bad.fiber > out/fixed.fiber
./out/csfiber check out/fixed.fiber 512 --profile layered
./out/csfiber preview out/fixed.fiber out/preview
./out/csfiber bake out/fixed.fiber out/fixed 512 --profile layered
./out/csfiber quality out/fixed
```

Version is plain text. Read success JSON on stdout (exit 0). Invalid input returns 2 and JSON on stderr: `E_RANGE`, field `threads`, expected 4–512 yarns per edge. File errors return 1. A successful check is only a plan (`baked: false`); the preview is not the final texture. Read `out/fixed/manifest.json`, open the listed PNGs and check the quality report. For the separate warp edit above, compare albedo and normal at the same seed.

## Requirements and building

Use Blood 0.0.22. The build has no package dependencies. The build has been exercised on macOS arm64 and Linux x86-64.

The executable is `out/csfiber` (shown as `./out/csfiber` above). Exit codes are 0 for success, 1 for I/O errors (including `E_EXISTS`) and 2 for invalid input. `--help` and `--version` print human-readable text on stdout.

## Discovery and validation

```sh
./out/csfiber list presets
./out/csfiber list presets examples/presets --json
./out/csfiber describe linen
./out/csfiber describe examples/presets/indigo.preset --json
./out/csfiber describe threads --json
./out/csfiber expand examples/linen.fiber
./out/csfiber check examples/linen.fiber 512 --profile layered
```

- `list presets [DIR]` lists the built-in presets plus any `.preset` files directly in `DIR`, without loading them.
- `describe` accepts a preset name, a file path, a control or a technical key.
- `expand` prints an editable, preset-free recipe; it does not check pixel density.
- `check` validates the resolved material and sample density and describes the planned layers (`baked: false`) without producing images.

### Inspect a recipe without writing it

```sh
./out/csfiber schema examples/linen.fiber --json
./out/csfiber schema examples/collection.fiber --json
```

`schema --json` still describes the vocabulary. `schema RECIPE --json` resolves and validates the whole document, including referenced presets and palettes, and returns `fiber/fields/1`. It does not bake, check a requested pixel size or change files.

- `targets[]` contains one `scope: "recipe"` with an empty `variant`, or one `scope: "variant"` per section, in source order. Within a document, select by **scope, variant and field `id`**, never by color, array position or source offset. `lagoon` and `twill` both request `lagoon` (`497C83`) but have different targets and value spans.
- Join `fields[].id` to `name` in the general schema for choices, rules and help. `role` distinguishes `control`, `color` and technical `parameter`. `sheen` appears only once, as a control. `effective` is text, including for seeds. An unspecified control with no single numeric value reads `inherit`; inspect the affected parameters for their actual values. `color` is the requested sRGB target, not the resulting yarn colors.
- `written` is the local `{value, span}` or `null` if that key was not written in the target. `origin` identifies the winning definition: `scope` (`default`, `parent`, `preset`, `recipe`, `header` or `variant`), `name` (file, built-in or variant), `key`, original `value` and `span`. A control or dye can supply another key. Spans are zero-based, half-open UTF-8 byte ranges of the value **in the original file** (`source` for a variant), or `[]` for built-ins and defaults. They are not edit instructions. With `preset = linen`, `threads` is `"48"` from preset `linen`, with no local assignment. Without a preset it comes from `default`.
- For a zero weft override, `inherits` names the field supplying the effective value; otherwise it is empty. `bounds` describes the effective numeric range, including pitch-dependent diameters and active loop and fiber limits. `[]` means no numeric range is supplied. Whole repeats and other coupled rules still require validation. `derived` reports pitches, the resolved weave mask and minimum bake size.
- `editable` indicates whether a local assignment can be targeted independently, not permission to change the origin. For example, a variant cannot assign `palette`, and a local dye controls its selected yarn colors.

### Inspect one field or isolate one job

```sh
./out/csfiber schema examples/linen.fiber --field threads --json
./out/csfiber schema examples/collection.fiber --field color --variant twill --json
job=$(mktemp -d out/member.XXXXXX) &&
./out/csfiber expand examples/collection.fiber --variant twill > "$job/recipe.fiber" &&
./out/csfiber preview "$job/recipe.fiber" "$job/detail" 128
```

`schema RECIPE --field ID [--variant NAME] --json` returns one target and one field in `fiber/fields/1`, including the field rule, choices when applicable, effective bounds, origin and `derived.minimum_pixels`. Use `--variant` only for collections, where it is required. The revision still covers the entire source and its dependencies. Use `describe ID --json` for general help.

For a known member ID, `expand RECIPE --variant NAME` prints a standalone recipe, not a collection. Both scoped operations check all section names and the shared header, then resolve only the requested member. A bad assignment in `lagoon` does not block `twill`, even when both use the same color. Duplicate IDs and invalid shared settings still fail. Unfiltered `schema RECIPE --json`, `expand`, `check`, `bake` and `edit` retain whole-document validation.

Keep the original revision and member ID with each job. Run `check`, `preview` or `bake` on the standalone recipe only after expansion succeeds. Correct the failing member in a fresh source copy and repeat just its expansion and job if the shared inputs and other members are unchanged. The caller manages the queue and retries.

On exit 2, read `code`, `field`, `value`, `rule` and `alternatives` from stderr. Layer errors include `scope` (`recipe`, `header` or `variant`), `variant` for a named member, and numeric `bounds` when available. Bounds do not replace coupled validation. `E_SIZE` includes numeric `minimum_pixels` and `maximum_pixels`: `check examples/linen.fiber 128` reports 192 and 4096. CPU proofs have separate limits (`scope: "proof"`, 128–512). A successful 512 px Standard linen bake and `quality` can report `W_FINE_DETAIL`; this is a warning, not a failed job.

### Edit one field without overwriting the original

`edit` validates the whole candidate and prints `fiber/edit/1` JSON without writing files. This example uses `jq` to recolor only `lagoon`, leaving `twill` and the shared palette unchanged. For a single recipe, use `--scope recipe` without `--variant`.

```sh
src=examples/collection.fiber
rev=$(./out/csfiber schema "$src" --json | jq -er .revision)
candidate=$(./out/csfiber edit "$src" --revision "$rev" \
  --scope variant --variant lagoon --field color --value '#9D3724') &&
dir=$(mktemp -d out/edit.XXXXXX) &&
cp -R examples/palettes "$dir/" &&
printf '%s' "$candidate" | jq -ej .source > "$dir/collection.fiber" &&
./out/csfiber check "$dir/collection.fiber" 512
```

Save `source` in a fresh directory with all referenced files at the same relative paths. `jq -j` adds no newline. Fiber replaces only the local value or inserts an override after the target’s last assignment, preserving comments, other settings, CRLF and any missing final newline. `recipe` is the expanded standalone material for the selected target only. Run `check` and `bake` before publishing.

`previous_revision` is the opaque token you supplied; `revision` belongs to the candidate. If the source or a referenced file changes, refresh `schema RECIPE --json` and review the target before retrying (`E_REVISION`). Wrong targets, unknown or read-only fields, file reference changes, empty or multiline values, and invalid or oversized candidates also exit 2 with JSON on stderr and no candidate.

## Cloth export profiles and output contract

`check` and `bake` take `[SIZE] [--profile standard|layered]` last. Defaults are 1024 px and `standard`. Unknown profiles fail with `E_PROFILE`.

- **Standard** is one self-contained PBR set of eight maps: albedo, normal, height, roughness, metallic, AO, sheen and a signed anisotropy axis.
- **Layered** adds two linear dye multipliers: `field.png` for broad tonal variation and `fiber.png` for fine variation that follows the yarns.

Square sizes run from 64 to 4096 px, at least 4 px per yarn and, for a print, 8 px per print repeat; active loops can raise the minimum.

`bake` saves the expanded recipe as `recipe.fiber`, the exact input as `source.fiber`, and the engine version, effective settings, size, profile and layer metadata in `manifest.json` (schema `fiber/1`). Replay `recipe.fiber` with the same executable, size and profile. No preset or palette file is needed for replay.

## Quality checks

Every bake reopens its own PNGs before marking the output complete. `quality.json` records per-map measurements, per-material density and a warning count. The `quality BAKE_DIR` command rechecks a completed bake or collection **from the same engine version**, prints fresh JSON and writes nothing; it reads the manifest, resolved recipe and native PNGs rather than a cached pass/fail flag.

- `E_SIZE` rejects undersampling before the bake. `W_FINE_DETAIL` warns when sampling falls below 24 px per yarn while variation is enabled.
- `E_MANIFEST`, `E_PNG` and `E_PBR` indicate invalid metadata, damaged or mismatched native images, or an invalid cloth signal.
- `W_SEAM_X` and `W_SEAM_Y` flag an unusually large jump across the repeat. Warnings do not fail the bake.

## Previews, swatches and exploration

These commands produce fast CPU details. They are not final bakes, PBR maps or tileable images.

```sh
./out/csfiber preview examples/linen.fiber out/detail
./out/csfiber swatch examples/collection.fiber out/colors
./out/csfiber explore examples/study.fiber out/study --vary irregularity=0.12:0.92 --vary coarseness=0.1:0.9 --count 6 --seed 18
```

- `preview` writes `preview.png`. `swatch` assembles an annotated `swatch.png`. Collections get the sheet plus individual previews from either command. The optional size after the new directory is 128–512 px per detail (default 384); the crop is centered on the tile, normally 18 mm wide.
- `explore` takes one material and at least one `--vary KEY=MIN:MAX` with `0 <= MIN < MAX <= 1`; see `schema --json` under `inspection.vary` for the supported keys. The default is six alternatives (range 1–24) with exploration seed 42. That seed does not replace the fabric seed.
- A proof `manifest.json` (schema `fiber/proof/1`, `baked: false`) records the drawn `values` and resolved `effective` fields. Match an alternative such as `v04` to its `v04/recipe.fiber`, and copy just that editable file to reproduce the choice. `source.fiber` preserves the original input. All proof commands require a fresh directory.

Once you have chosen an alternative, bake its `recipe.fiber` as a normal material and run `quality` on the result.

## Color and collections

```sh
./out/csfiber list colors examples/palettes/studio.palette --json
./out/csfiber describe color_mode
./out/csfiber check examples/collection.fiber 2048 --profile layered
./out/csfiber bake examples/collection.fiber out/studio 2048 --profile layered
```

- `color` accepts `RRGGBB`, `#RRGGBB`, a built-in name or a palette entry. Names are case-sensitive lowercase identifiers; a palette adds `name = HEX` lines without replacing built-ins. Relative paths are local to the recipe or preset declaring the palette.
- The default `color_mode = mean` targets the linear RGB mean of `albedo.png` for `main`. `color_mode = direct` assigns the literal color to every selected slot. To set the two yarn directions independently, specify `warp` and `weft` without `color`.
- Put `preset` and `palette` in the header. Each of up to 64 `[variant name]` sections starts from the same resolved header. Variant names are unique and match `[a-z][a-z0-9_-]{0,47}`. Each variant directory has a full `recipe.fiber` and `manifest.json`; the root contains the source, the expanded collection and a `fiber/collection/1` manifest written last.

For example, [the collection recipe](examples/collection.fiber) uses a common header followed by independent sections:

```text
preset = linen
palette = palettes/studio.palette
seed = 42

[variant sage]
color = sage

[variant lagoon]
color = lagoon

[variant clay]
color = clay

[variant plum]
color = plum

[variant sand]
color = #D1B898

[variant twill]
color = lagoon
weave = twill
coarseness = 0.8
slub = 0.32
```

## Fabrics and appearance controls

Choose `linen`, `cotton`, `denim`, `canvas`, `wool` or `satin` as a preset; each name has a matching file in `examples/`, and `describe` shows its settings. These are appearance models, not physical measurements.

All six controls accept 0..1. Omission inherits the preset. Within each layer controls run first, then explicit technical assignments, independent of line order. `expand` emits the resulting technical values, not another layer of controls. `schema --json` lists `controls` separately from the technical `parameters`.

| Control | Technical effect |
| --- | --- |
| `softness` | `compression = x`, `anisotropy = 1-x` |
| `irregularity` | `width_variation`, `drift`, `slub` = x |
| `fuzziness` | `fuzz = x` |
| `coarseness` | Scale inherited tile, diameters, loop lengths and fiber-bundle lengths together by `2^(2x-1)`. At 0.5 the scale is unchanged. |
| `sheen` | The existing direct technical weight |
| `contrast` | `fiber_tone`, `yarn_tone`, `field_tone` = x |

## Recipes and presets

The complete [linen recipe](examples/linen.fiber) is `preset = linen`. For a reusable variation, save a file such as [the indigo preset](examples/presets/indigo.preset):

```text
extends = linen
weave = twill
warp = 24394E, 2D4761
weft = 53667A
slub = 0.42
```

Precedence is defaults, then parent, then preset, then recipe, regardless of line order. Each preset must be valid on its own. A parent can be a built-in or a `.preset` file without `extends`; longer chains and cycles fail. Relative paths resolve from the file that mentions them.

Use regular UTF-8 files of up to 64 KiB each, including the expanded recipe. Write one `key = value` per line; blank lines and lines starting with `#` are ignored. Unknown or repeated fields fail. Without a preset, omitted fields use the same defaults as linen:

| Key | Default | Meaning |
| --- | --- | --- |
| `weave` | `plain` | `plain`, `basket`, `twill`, `herringbone`, `satin`, or a rectangular binary repeat such as `10/01`. |
| `threads`, `weft_threads` | `48`, `0` | Warp count and optional weft override (0 inherits). Each resolved count is 4–512 yarns. |
| `tile_mm` | `40` | Physical side of the square repeat, 1–2000 mm. |
| `diameter_mm`, `weft_diameter_mm` | `0.78`, `0` | Each diameter must be 70–110% of its pitch. |
| `seed` | `42` | Unsigned 64-bit seed, reported as text. |
| `variation` | `0.72` | Master for irregularity, relief detail and dye variation. |
| `warp`, `weft` | `C3AC8C`, `E3D1B6` | Comma-separated sRGB hex triplets or color names. |
| `print` | `none` | Independent `dots`, `diamond` or `chevron` ink mask. |
| `ink`, `repeats` | `213447`, `4` | Ink sRGB and integer print repeats per edge, 1–128. |

## Yarn and loop construction

Start with the members of `examples/collection.fiber`. Keep `tile_mm` fixed when comparing structure.

- `weft_threads` and `weft_diameter_mm` independently override the warp defaults. `warp_turns` and `weft_turns` are signed whole turns per tile. `warp_plies` and `weft_plies` select 1–6 strands.
- `loopiness` controls the share of active paths (0 = off); `loop_yarn` chooses `warp`, `weft` or `both`.
- Set `fiber_density = 0.8` for bundles (the default zero gives classic rendering). `fiber_width_mm` is nominal bundle spacing, not an individual hair diameter. `fiber_length_mm` is an approximate exposed run.

## Cloth material hookup

Set the UV repeat to the `tile_mm` recorded in the manifest, and use repeat wrapping. Assign `albedo.png` as **sRGB** base color; use **non-color / linear** sampling for everything else.

`normal.png` is tangent-space OpenGL +Y (invert green for DirectX), derived by centered differences of the wrapped 16-bit `height.png`. Height in millimeters is the normalized gray value times `height_scale_mm`, with zero at the backing. `roughness.png` is a perceptual estimate, `metallic.png` is zero, and `ao.png` is a separate local four-direction cavity approximation, not a shadow pass. `source.fiber` stores the exact input; use `recipe.fiber` for replay.

`sheen.png` is linear sheen weight. Decode `axis.png` as `(255 * linear_sample - 128) / 127`; use the absolute value as anisotropy, positive along warp (V) and negative along weft (U). Filter the signed map before decoding.

In `manifest.json` (schema `fiber/1`), each `layers[]` entry declares `file`, `role`, `purpose`, square `pixels`, `bits`, `color_space`, physical `repeat_mm`, `compose`, `scale` and `bias`. With UVs in weave repeats, sample at `UV * tile_mm / repeat_mm`, then decode `linear_sample * scale + bias` after color conversion.

For Layered, compose with `linear_albedo * field_gain * fiber_gain`. Each gain is `1 + sample - 128/255`, with byte 128 neutral. Do not apply either multiplier to roughness or the normal.

## Scope and limits

The cloth model works on an independent-pitch square tile with analytic yarns, statistical microdetail and an opaque backing. Because the height field is analytic, it cannot represent air below a loop, true self-shadowing, loose fibers or a changed silhouette. Assess distance filtering, repetitions and realism on production geometry.

## License

MIT. See [LICENSE](LICENSE).

[Contributing](CONTRIBUTING.md) · [Security policy](SECURITY.md)
