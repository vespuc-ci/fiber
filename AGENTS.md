# Working on Fiber

Agent workflow: follow ~/.agents/workflow/WORKFLOW.md.

## Where to start

- To change a sample, edit the `.fiber` input in `examples/`. Never edit a bake to fix its recipe.
- For wood, painted metal or mineral fields, start at `finish_recipe` in `src/surfaces.blood`. For the actual pattern, follow `sample_surface` to `src/wood.blood`, `src/metal.blood` or `src/mineral.blood`.
- For cloth, `src/schema.blood` defines parameters. `src/fields.blood` resolves the effective field and its origin; `src/edit.blood` targets the recipe or one named variant. An inherited value is not permission to edit the parent.

## Verify from the repository root

Use Blood 0.0.22 and Clang. Run `blood load .` on a fresh checkout.

```sh
mkdir -p out
blood check && blood lint && blood build --release -o out/csfiber
./out/csfiber schema examples/linen.fiber --field threads --json
./out/csfiber surface check examples/painted-metal.fiber 512
```

For map changes, bake before and after to fresh directories under `out/`. Use `quality` for cloth and `surface quality` for procedural surfaces. A paint recolor must change albedo without moving the scratches. Keep generated files out of Git.
