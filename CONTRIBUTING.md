# Contributing to Fiber

[Build the CLI](README.md#build), then run the example closest to your change. For cloth:

```sh
work=$(mktemp -d out/linen.XXXXXX)
./out/csfiber check examples/linen.fiber 512 --profile layered
./out/csfiber bake examples/linen.fiber "$work/bake" 512 --profile layered
./out/csfiber quality "$work/bake"
```

Use a new output directory each time. For other surfaces, [recolor painted metal](MATERIALS.md#recolor-painted-metal). A successful bake exits 0 and writes a manifest. Check that `quality` accepts the result. For export changes, bake the saved `recipe.fiber` at the same size and profile and compare all maps.

Keep editable recipes, presets and palettes in `examples/`. Use UTF-8, one assignment per line, and stay within 64 KiB per file, including the expanded recipe. Check any changed preset on its own and through recipes that inherit it. Keep generated maps, previews, archives and executables out of Git. Discuss any source file over 1 MiB before submitting it.

For bugs, include `./out/csfiber --version`, working directory, command, recipe, size, profile, exit code and output. Remove private data. Report vulnerabilities through the [security policy](SECURITY.md).

Contributions are licensed under the [MIT license](LICENSE).
