# Fiber materials

Use `bake` for [woven cloth](README.md#bake-the-fabric). Use `surface bake` for [walnut](examples/walnut.fiber), [painted metal](examples/painted-metal.fiber) or [concrete](examples/mineral.fiber). Start with the one-line example and ask `surface check` for that family's fields and limits.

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

## Edit one cloth variant

```sh
./out/csfiber schema examples/collection.fiber --field color --variant twill --json
```

Use `--scope variant --variant twill` with `edit` to target just that member. A value may come from a shared header, palette or preset. Don't overwrite the origin to change one variant. Keep relative references valid when saving `source`; use `expand` for a standalone recipe.

## Connect the maps

Use `manifest.json` to find the files, color spaces and physical repeats. A larger pixel size resolves more detail; it does not enlarge the pattern.

- Decode `albedo.png` as sRGB. Treat the other maps as linear data. Surface masks (`grain`, `scratches`, `pores`) are for editing, not another multiplier on the finished material.
- Use the tangent-space OpenGL +Y normal, or drive displacement from the 16-bit height. Using both at full strength doubles the relief. Height in millimetres is the normalized sample times `height_scale_mm`.
- For woven cloth, `axis.png` encodes signed anisotropy. Decode `(255 * sample - 128) / 127` after filtering. Magnitude gives strength; positive follows warp (V), negative follows weft (U).
- With `--profile layered`, multiply linear albedo by the field and fiber gains. Each gain is `1 + (byte - 128) / 255`, where byte 128 is neutral. When one UV unit spans one weave tile, sample each layer at `UV * tile_mm / repeat_mm` with repeat wrapping. The field spans multiple weave tiles.

## Recover from a failed command

Use a fresh bake directory on `E_EXISTS` (exit 1). For invalid input (exit 2), read `code`, `field`, `rule` and `alternatives` on stderr. On `E_REVISION`, refresh `schema` for cloth or `surface check` for other materials. A successful `check` describes a plan, not a completed bake.
