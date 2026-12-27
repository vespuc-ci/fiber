# Corpus Fiber

Fiber bakes a plain-text `.fiber` recipe into tileable PBR maps for woven cloth, wood, painted metal or concrete. It runs offline on the CPU.

![Blue-green and honey yarns crossing in a herringbone weave on folded cloth.](https://media.vespuc.ci/v1/fiber/herringbone.jpg)

*Herringbone wool rendered in Blender using the 2048 × 2048 maps below. The 16-bit height map gives the twisted strands their relief.*

## Build

Use Blood **0.0.22** and Clang. Keep `blood`, `share/` and `std-store/` together and add the SDK directory to `PATH`. Run from the repository root:

```sh
mkdir -p out
blood -V
blood load .
blood check && blood lint && blood build --release -o out/csfiber
```

## Bake the fabric

Run both examples in the same shell. Each bake needs a new output directory. `mktemp` gives this run its own workspace.

```sh
work=$(mktemp -d out/tweed.XXXXXX)
cat > "$work/tweed.fiber" <<'EOF'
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
./out/csfiber bake "$work/tweed.fiber" "$work/petrol" 2048 --profile layered
./out/csfiber quality "$work/petrol"
```

After a successful bake, open `manifest.json` in the `petrol` directory to locate the ten maps. Keep `recipe.fiber` to reproduce them and `source.fiber` for the original input.

## Change the warp to rust

`edit` returns a candidate without writing a file. Use `jq` to save its `source` exactly:

```sh
src="$work/tweed.fiber"
rev=$(./out/csfiber schema "$src" --field warp --json | jq -er .revision)
./out/csfiber edit "$src" --revision "$rev" --scope recipe \
  --field warp --value '#9D3724' | jq -ej .source > "$work/rust.fiber"
./out/csfiber bake "$work/rust.fiber" "$work/rust" 2048 --profile layered
./out/csfiber quality "$work/rust"
```

Only `albedo.png` changes. The other nine maps stay identical.

![Two upholstered chairs with close-ups of the petrol and rust yarns.](https://media.vespuc.ci/v1/fiber/armchair.jpg)

*Petrol on the left, rust on the right. Both use a 40 mm weave repeat. The chairs and close-ups were rendered in Blender.*

For other materials, start with [painted metal](MATERIALS.md#recolor-painted-metal). For cloth, try `./out/csfiber schema examples/linen.fiber --field threads --json` to see one field’s value, origin and limits.

[Selective and 8K surface exports](MATERIALS.md#export-surface-channels) · [Map hookup](MATERIALS.md#connect-the-maps) · [Examples](examples/) · [Contributing](CONTRIBUTING.md) · [Security](SECURITY.md) · [MIT license](LICENSE)
