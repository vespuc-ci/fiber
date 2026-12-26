# Contributing to Corpus Fiber

Thanks for considering a change. Fiber is a small, offline Blood project: keep contributions focused, verified with the real CLI, and free of generated output.

## Build and verify

Use Blood 0.0.22 for your platform, with `blood` on `PATH`. From the repository root:

```sh
mkdir -p out
blood load .
blood check
blood lint
blood build --release -o out/csfiber
```

Run the checks in that order — load, check, lint, then build — and fix anything they report before opening a change.

Then exercise a small example end to end, always into a new output directory:

```sh
./out/csfiber check examples/linen.fiber 512 --profile layered
./out/csfiber bake examples/linen.fiber out/contrib-check 512 --profile layered
./out/csfiber quality out/contrib-check
```

The bake must exit 0 and write `manifest.json`; `quality` must accept the result. If you changed CLI behavior, schemas or recipes, also replay a saved `recipe.fiber` and confirm the maps and manifest match the original bake.

## What belongs in the repository

- Edit only source inputs: `src/`, `examples/` recipes, presets and palettes, and the documentation.
- Generated output belongs in `out/` and is not committed. Do not commit bakes, PNG maps, preview images or built executables.
- Keep files small. Do not add large binaries, archives or generated data; if a change seems to need one, raise it for discussion first instead of uploading it.
- Keep the change set scoped to one concern, and update the README reference sections when you change commands, fields, profiles or limits.

## Recipes and examples

- Recipes are UTF-8 text, one `key = value` per line, at most 64 KiB per file including the expanded form.
- Validate new or changed recipes with `check` at the size and profile you intend to document, and confirm that `expand` output is still an editable, preset-free recipe.
- When a preset changes, verify that it is valid on its own and that dependent recipes still resolve.

## Reporting bugs

Include the output of `./out/csfiber --version`, the exact command and working directory, the recipe fields involved, sample size and profile, the exit code, and whether the diagnostic arrived on stdout or stderr. Remove secrets, tokens and private material from anything you attach.

Please do not post vulnerability details in a public issue. See `SECURITY.md` for the current reporting status.

By contributing, you agree that your contribution is licensed under the MIT License.

Keep reproducible outputs in `out/`. Do not commit generated assets, archives or binaries, regardless of size. Explain any required source file larger than 1 MiB.
