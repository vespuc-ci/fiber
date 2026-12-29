# Material catalog

A text index of built-in materials for Fiber 0.4.0-f4.dev; the entries are not bakes, rendered materials or visual approvals. The commands generate map bakes from the repository root with a release built as `out/csfiber`. Choose a new output directory for each run.

All bakes below use seed 42 and 512 × 512 pixels. Cloth uses the Standard profile and its natural repeat. Surface repeat is 100 mm except brick, which requires at least 200 mm and uses 240 mm. Surface and cloth normals are tangent-space OpenGL +Y.

For each material, the edit is a separate generation: add the indicated `--set` to its command and use another fresh output directory. The invariant is an expected behavior, not a visual acceptance. Use `./out/csfiber describe ID --field FIELD --json` for bounds and semantics.

Transparent materials such as glass, acrylic, water and ice require a consuming shader that uses the recipe’s optical constants where supplied, plus suitable geometry/thickness and lighting. Albedo alone does not demonstrate transmission or refraction. Map sheets and rendered views are not published in this repository.

Wax needs subsurface scattering: use `subsurface` as the shader weight and convert `scattering_mm` to the application’s distance units. For an emissive panel, use `emission_color` (sRGB) and `luminance_cd_m2` (cd/m²) in a compatible emission shader, calibrating intensity in the target application; `color` remains the reflective tint. These effects are not demonstrated by albedo alone.

## Index

[`linen`](#linen) · [`cotton`](#cotton) · [`denim`](#denim) · [`canvas`](#canvas) · [`wool`](#wool) · [`satin`](#satin) · [`knit`](#knit) · [`velvet`](#velvet) · [`carpet`](#carpet) · [`walnut`](#walnut) · [`painted_metal`](#painted_metal) · [`mineral`](#mineral) · [`oak`](#oak) · [`pine`](#pine) · [`plywood`](#plywood) · [`steel`](#steel) · [`aluminium`](#aluminium) · [`copper`](#copper) · [`brass`](#brass) · [`marble`](#marble) · [`granite`](#granite) · [`travertine`](#travertine) · [`full_grain`](#full_grain) · [`suede`](#suede) · [`synthetic_leather`](#synthetic_leather) · [`abs`](#abs) · [`acrylic`](#acrylic) · [`polypropylene`](#polypropylene) · [`rubber`](#rubber) · [`silicone`](#silicone) · [`foam`](#foam) · [`carbon_fiber`](#carbon_fiber) · [`fiberglass`](#fiberglass) · [`brick`](#brick) · [`plaster`](#plaster) · [`asphalt`](#asphalt) · [`porcelain`](#porcelain) · [`glazed_ceramic`](#glazed_ceramic) · [`terracotta`](#terracotta) · [`glass`](#glass) · [`paper`](#paper) · [`cardboard`](#cardboard) · [`kraft`](#kraft) · [`soil`](#soil) · [`sand`](#sand) · [`rock`](#rock) · [`bark`](#bark) · [`skin`](#skin) · [`fur`](#fur) · [`bone`](#bone) · [`fruit_skin`](#fruit_skin) · [`bread`](#bread) · [`chocolate`](#chocolate) · [`water`](#water) · [`ice`](#ice) · [`wax`](#wax) · [`emissive`](#emissive)

## `linen`

**Type:** cloth · **Use:** linen tablecloths and curtains. · **Repeat:** 40.0 mm · **Resolution:** 512 px · **Seed:** 42.

`./out/csfiber generate linen out/catalog-linen 512 --set seed=42 --profile standard`

**Edit:** `--set warp=#9D3724` on a fresh output. **Expected invariant:** yarn construction and placement.

## `cotton`

**Type:** cloth · **Use:** cotton shirts and bedsheets. · **Repeat:** 40.0 mm · **Resolution:** 512 px · **Seed:** 42.

`./out/csfiber generate cotton out/catalog-cotton 512 --set seed=42 --profile standard`

**Edit:** `--set warp=#9D3724` on a fresh output. **Expected invariant:** yarn construction and placement.

## `denim`

**Type:** cloth · **Use:** denim jeans and jackets. · **Repeat:** 40.0 mm · **Resolution:** 512 px · **Seed:** 42.

`./out/csfiber generate denim out/catalog-denim 512 --set seed=42 --profile standard`

**Edit:** `--set warp=#9D3724` on a fresh output. **Expected invariant:** yarn construction and placement.

## `canvas`

**Type:** cloth · **Use:** canvas tote bags and tents. · **Repeat:** 40.0 mm · **Resolution:** 512 px · **Seed:** 42.

`./out/csfiber generate canvas out/catalog-canvas 512 --set seed=42 --profile standard`

**Edit:** `--set warp=#9D3724` on a fresh output. **Expected invariant:** yarn construction and placement.

## `wool`

**Type:** cloth · **Use:** wool coats and blankets. · **Repeat:** 40.0 mm · **Resolution:** 512 px · **Seed:** 42.

`./out/csfiber generate wool out/catalog-wool 512 --set seed=42 --profile standard`

**Edit:** `--set warp=#9D3724` on a fresh output. **Expected invariant:** yarn construction and placement.

## `satin`

**Type:** cloth · **Use:** satin pillowcases and dress linings. · **Repeat:** 40.0 mm · **Resolution:** 512 px · **Seed:** 42.

`./out/csfiber generate satin out/catalog-satin 512 --set seed=42 --profile standard`

**Edit:** `--set warp=#9D3724` on a fresh output. **Expected invariant:** yarn construction and placement.

## `knit`

**Type:** cloth · **Use:** knitted stitches for sweaters and scarves. · **Repeat:** 40.0 mm · **Resolution:** 512 px · **Seed:** 42.

`./out/csfiber generate knit out/catalog-knit 512 --set seed=42 --profile standard`

**Edit:** `--set color=#9D3724` on a fresh output. **Expected invariant:** yarn construction and placement.

## `velvet`

**Type:** cloth · **Use:** velvet upholstery and cushions. · **Repeat:** 32.0 mm · **Resolution:** 512 px · **Seed:** 42.

`./out/csfiber generate velvet out/catalog-velvet 512 --set seed=42 --profile standard`

**Edit:** `--set warp=#9D3724` on a fresh output. **Expected invariant:** yarn construction and placement.

## `carpet`

**Type:** cloth · **Use:** carpet flooring and rugs. · **Repeat:** 60.0 mm · **Resolution:** 512 px · **Seed:** 42.

`./out/csfiber generate carpet out/catalog-carpet 512 --set seed=42 --profile standard`

**Edit:** `--set warp=#9D3724` on a fresh output. **Expected invariant:** yarn construction and placement.

## `walnut`

**Type:** surface · **Use:** walnut furniture and cabinet doors. · **Repeat:** 100.0 mm · **Resolution:** 512 px · **Seed:** 42.

`./out/csfiber generate walnut out/catalog-walnut 512 --set seed=42 --set tile_mm=100`

**Edit:** `--set color=9D3724` on a fresh output. **Expected invariant:** surface placement and relief.

## `painted_metal`

**Type:** surface · **Use:** painted metal lockers and appliance panels. · **Repeat:** 100.0 mm · **Resolution:** 512 px · **Seed:** 42.

`./out/csfiber generate painted_metal out/catalog-painted_metal 512 --set seed=42 --set tile_mm=100`

**Edit:** `--set color=9D3724` on a fresh output. **Expected invariant:** surface placement and relief.

## `mineral`

**Type:** surface · **Use:** concrete walls and floors. · **Repeat:** 100.0 mm · **Resolution:** 512 px · **Seed:** 42.

`./out/csfiber generate mineral out/catalog-mineral 512 --set seed=42 --set tile_mm=100`

**Edit:** `--set color=9D3724` on a fresh output. **Expected invariant:** surface placement and relief.

## `oak`

**Type:** surface · **Use:** oak flooring and dining tables. · **Repeat:** 100.0 mm · **Resolution:** 512 px · **Seed:** 42.

`./out/csfiber generate oak out/catalog-oak 512 --set seed=42 --set tile_mm=100`

**Edit:** `--set color=9D3724` on a fresh output. **Expected invariant:** surface placement and relief.

## `pine`

**Type:** surface · **Use:** pine shelves and furniture. · **Repeat:** 100.0 mm · **Resolution:** 512 px · **Seed:** 42.

`./out/csfiber generate pine out/catalog-pine 512 --set seed=42 --set tile_mm=100`

**Edit:** `--set color=9D3724` on a fresh output. **Expected invariant:** surface placement and relief.

## `plywood`

**Type:** surface · **Use:** exposed cut edges of plywood shelving and cabinet panels. · **Repeat:** 100.0 mm · **Resolution:** 512 px · **Seed:** 42.

`./out/csfiber generate plywood out/catalog-plywood 512 --set seed=42 --set tile_mm=100`

**Edit:** `--set color=9D3724` on a fresh output. **Expected invariant:** surface placement and relief.

## `steel`

**Type:** surface · **Use:** steel tools and appliance housings. · **Repeat:** 100.0 mm · **Resolution:** 512 px · **Seed:** 42.

`./out/csfiber generate steel out/catalog-steel 512 --set seed=42 --set tile_mm=100`

**Edit:** `--set color=9D3724` on a fresh output. **Expected invariant:** surface placement and relief.

## `aluminium`

**Type:** surface · **Use:** aluminium window frames and laptop housings. · **Repeat:** 100.0 mm · **Resolution:** 512 px · **Seed:** 42.

`./out/csfiber generate aluminium out/catalog-aluminium 512 --set seed=42 --set tile_mm=100`

**Edit:** `--set color=9D3724` on a fresh output. **Expected invariant:** surface placement and relief.

## `copper`

**Type:** surface · **Use:** copper pipes and cookware. · **Repeat:** 100.0 mm · **Resolution:** 512 px · **Seed:** 42.

`./out/csfiber generate copper out/catalog-copper 512 --set seed=42 --set tile_mm=100`

**Edit:** `--set color=9D3724` on a fresh output. **Expected invariant:** surface placement and relief.

## `brass`

**Type:** surface · **Use:** brass door handles and lamp fittings. · **Repeat:** 100.0 mm · **Resolution:** 512 px · **Seed:** 42.

`./out/csfiber generate brass out/catalog-brass 512 --set seed=42 --set tile_mm=100`

**Edit:** `--set color=9D3724` on a fresh output. **Expected invariant:** surface placement and relief.

## `marble`

**Type:** surface · **Use:** marble countertops and floor tiles. · **Repeat:** 100.0 mm · **Resolution:** 512 px · **Seed:** 42.

`./out/csfiber generate marble out/catalog-marble 512 --set seed=42 --set tile_mm=100`

**Edit:** `--set color=9D3724` on a fresh output. **Expected invariant:** surface placement and relief.

## `granite`

**Type:** surface · **Use:** granite countertops and paving slabs. · **Repeat:** 100.0 mm · **Resolution:** 512 px · **Seed:** 42.

`./out/csfiber generate granite out/catalog-granite 512 --set seed=42 --set tile_mm=100`

**Edit:** `--set color=9D3724` on a fresh output. **Expected invariant:** surface placement and relief.

## `travertine`

**Type:** surface · **Use:** travertine wall cladding and floor tiles. · **Repeat:** 100.0 mm · **Resolution:** 512 px · **Seed:** 42.

`./out/csfiber generate travertine out/catalog-travertine 512 --set seed=42 --set tile_mm=100`

**Edit:** `--set color=9D3724` on a fresh output. **Expected invariant:** surface placement and relief.

## `full_grain`

**Type:** surface · **Use:** full-grain leather belts and bags. · **Repeat:** 100.0 mm · **Resolution:** 512 px · **Seed:** 42.

`./out/csfiber generate full_grain out/catalog-full_grain 512 --set seed=42 --set tile_mm=100`

**Edit:** `--set color=9D3724` on a fresh output. **Expected invariant:** surface placement and relief.

## `suede`

**Type:** surface · **Use:** suede shoes and jackets. · **Repeat:** 100.0 mm · **Resolution:** 512 px · **Seed:** 42.

`./out/csfiber generate suede out/catalog-suede 512 --set seed=42 --set tile_mm=100`

**Edit:** `--set color=9D3724` on a fresh output. **Expected invariant:** surface placement and relief.

## `synthetic_leather`

**Type:** surface · **Use:** synthetic leather upholstery and bags. · **Repeat:** 100.0 mm · **Resolution:** 512 px · **Seed:** 42.

`./out/csfiber generate synthetic_leather out/catalog-synthetic_leather 512 --set seed=42 --set tile_mm=100`

**Edit:** `--set color=9D3724` on a fresh output. **Expected invariant:** surface placement and relief.

## `abs`

**Type:** surface · **Use:** ABS plastic appliance housings and keyboard cases. · **Repeat:** 100.0 mm · **Resolution:** 512 px · **Seed:** 42.

`./out/csfiber generate abs out/catalog-abs 512 --set seed=42 --set tile_mm=100`

**Edit:** `--set color=9D3724` on a fresh output. **Expected invariant:** surface placement and relief.

## `acrylic`

**Type:** surface · **Use:** acrylic display covers and signs. · **Repeat:** 100.0 mm · **Resolution:** 512 px · **Seed:** 42.

`./out/csfiber generate acrylic out/catalog-acrylic 512 --set seed=42 --set tile_mm=100`

**Edit:** `--set color=9D3724` on a fresh output. **Expected invariant:** surface placement and relief.

## `polypropylene`

**Type:** surface · **Use:** polypropylene storage tubs and bottle caps. · **Repeat:** 100.0 mm · **Resolution:** 512 px · **Seed:** 42.

`./out/csfiber generate polypropylene out/catalog-polypropylene 512 --set seed=42 --set tile_mm=100`

**Edit:** `--set color=9D3724` on a fresh output. **Expected invariant:** surface placement and relief.

## `rubber`

**Type:** surface · **Use:** rubber grips and shoe soles. · **Repeat:** 100.0 mm · **Resolution:** 512 px · **Seed:** 42.

`./out/csfiber generate rubber out/catalog-rubber 512 --set seed=42 --set tile_mm=100`

**Edit:** `--set color=9D3724` on a fresh output. **Expected invariant:** surface placement and relief.

## `silicone`

**Type:** surface · **Use:** silicone baking molds and kitchen spatulas. · **Repeat:** 100.0 mm · **Resolution:** 512 px · **Seed:** 42.

`./out/csfiber generate silicone out/catalog-silicone 512 --set seed=42 --set tile_mm=100`

**Edit:** `--set color=9D3724` on a fresh output. **Expected invariant:** surface placement and relief.

## `foam`

**Type:** surface · **Use:** foam cushions and protective packaging. · **Repeat:** 100.0 mm · **Resolution:** 512 px · **Seed:** 42.

`./out/csfiber generate foam out/catalog-foam 512 --set seed=42 --set tile_mm=100`

**Edit:** `--set color=9D3724` on a fresh output. **Expected invariant:** surface placement and relief.

## `carbon_fiber`

**Type:** surface · **Use:** carbon fiber bicycle frames and sporting equipment. · **Repeat:** 100.0 mm · **Resolution:** 512 px · **Seed:** 42.

`./out/csfiber generate carbon_fiber out/catalog-carbon_fiber 512 --set seed=42 --set tile_mm=100`

**Edit:** `--set color=9D3724` on a fresh output. **Expected invariant:** surface placement and relief.

## `fiberglass`

**Type:** surface · **Use:** woven fiberglass composite panels. · **Repeat:** 100.0 mm · **Resolution:** 512 px · **Seed:** 42.

`./out/csfiber generate fiberglass out/catalog-fiberglass 512 --set seed=42 --set tile_mm=100`

**Edit:** `--set color=9D3724` on a fresh output. **Expected invariant:** surface placement and relief.

## `brick`

**Type:** surface · **Use:** brick walls and building facades. · **Repeat:** 240.0 mm · **Resolution:** 512 px · **Seed:** 42.

`./out/csfiber generate brick out/catalog-brick 512 --set seed=42 --set tile_mm=240`

**Edit:** `--set color=9D3724` on a fresh output. **Expected invariant:** surface placement and relief.

## `plaster`

**Type:** surface · **Use:** plaster interior walls and ceilings. · **Repeat:** 100.0 mm · **Resolution:** 512 px · **Seed:** 42.

`./out/csfiber generate plaster out/catalog-plaster 512 --set seed=42 --set tile_mm=100`

**Edit:** `--set color=9D3724` on a fresh output. **Expected invariant:** surface placement and relief.

## `asphalt`

**Type:** surface · **Use:** asphalt roads and parking lots. · **Repeat:** 100.0 mm · **Resolution:** 512 px · **Seed:** 42.

`./out/csfiber generate asphalt out/catalog-asphalt 512 --set seed=42 --set tile_mm=100`

**Edit:** `--set color=9D3724` on a fresh output. **Expected invariant:** surface placement and relief.

## `porcelain`

**Type:** surface · **Use:** porcelain cups and bathroom basins. · **Repeat:** 100.0 mm · **Resolution:** 512 px · **Seed:** 42.

`./out/csfiber generate porcelain out/catalog-porcelain 512 --set seed=42 --set tile_mm=100`

**Edit:** `--set color=9D3724` on a fresh output. **Expected invariant:** surface placement and relief.

## `glazed_ceramic`

**Type:** surface · **Use:** glazed ceramic tiles and mugs. · **Repeat:** 100.0 mm · **Resolution:** 512 px · **Seed:** 42.

`./out/csfiber generate glazed_ceramic out/catalog-glazed_ceramic 512 --set seed=42 --set tile_mm=100`

**Edit:** `--set color=9D3724` on a fresh output. **Expected invariant:** surface placement and relief.

## `terracotta`

**Type:** surface · **Use:** terracotta plant pots and roof tiles. · **Repeat:** 100.0 mm · **Resolution:** 512 px · **Seed:** 42.

`./out/csfiber generate terracotta out/catalog-terracotta 512 --set seed=42 --set tile_mm=100`

**Edit:** `--set color=9D3724` on a fresh output. **Expected invariant:** surface placement and relief.

## `glass`

**Type:** surface · **Use:** glass windows and drinking glasses. · **Repeat:** 100.0 mm · **Resolution:** 512 px · **Seed:** 42.

`./out/csfiber generate glass out/catalog-glass 512 --set seed=42 --set tile_mm=100`

**Edit:** `--set color=9D3724` on a fresh output. **Expected invariant:** surface placement and relief.

## `paper`

**Type:** surface · **Use:** paper pages and stationery. · **Repeat:** 100.0 mm · **Resolution:** 512 px · **Seed:** 42.

`./out/csfiber generate paper out/catalog-paper 512 --set seed=42 --set tile_mm=100`

**Edit:** `--set color=9D3724` on a fresh output. **Expected invariant:** surface placement and relief.

## `cardboard`

**Type:** surface · **Use:** cardboard boxes and packaging. · **Repeat:** 100.0 mm · **Resolution:** 512 px · **Seed:** 42.

`./out/csfiber generate cardboard out/catalog-cardboard 512 --set seed=42 --set tile_mm=100`

**Edit:** `--set color=9D3724` on a fresh output. **Expected invariant:** surface placement and relief.

## `kraft`

**Type:** surface · **Use:** kraft paper bags and wrapping paper. · **Repeat:** 100.0 mm · **Resolution:** 512 px · **Seed:** 42.

`./out/csfiber generate kraft out/catalog-kraft 512 --set seed=42 --set tile_mm=100`

**Edit:** `--set color=9D3724` on a fresh output. **Expected invariant:** surface placement and relief.

## `soil`

**Type:** surface · **Use:** garden beds and potted plant soil. · **Repeat:** 100.0 mm · **Resolution:** 512 px · **Seed:** 42.

`./out/csfiber generate soil out/catalog-soil 512 --set seed=42 --set tile_mm=100`

**Edit:** `--set color=9D3724` on a fresh output. **Expected invariant:** surface placement and relief.

## `sand`

**Type:** surface · **Use:** beaches and playground sand. · **Repeat:** 100.0 mm · **Resolution:** 512 px · **Seed:** 42.

`./out/csfiber generate sand out/catalog-sand 512 --set seed=42 --set tile_mm=100`

**Edit:** `--set color=9D3724` on a fresh output. **Expected invariant:** surface placement and relief.

## `rock`

**Type:** surface · **Use:** garden rocks and exposed stone. · **Repeat:** 100.0 mm · **Resolution:** 512 px · **Seed:** 42.

`./out/csfiber generate rock out/catalog-rock 512 --set seed=42 --set tile_mm=100`

**Edit:** `--set color=9D3724` on a fresh output. **Expected invariant:** surface placement and relief.

## `bark`

**Type:** surface · **Use:** continuous bark on tree trunks and branches. · **Repeat:** 100.0 mm · **Resolution:** 512 px · **Seed:** 42.

`./out/csfiber generate bark out/catalog-bark 512 --set seed=42 --set tile_mm=100`

**Edit:** `--set color=9D3724` on a fresh output. **Expected invariant:** surface placement and relief.

## `skin`

**Type:** surface · **Use:** character skin on faces and hands. · **Repeat:** 100.0 mm · **Resolution:** 512 px · **Seed:** 42.

`./out/csfiber generate skin out/catalog-skin 512 --set seed=42 --set tile_mm=100`

**Edit:** `--set color=9D3724` on a fresh output. **Expected invariant:** surface placement and relief.

## `fur`

**Type:** surface · **Use:** surface detail for animal coats and fur trim; not groom geometry. · **Repeat:** 100.0 mm · **Resolution:** 512 px · **Seed:** 42.

`./out/csfiber generate fur out/catalog-fur 512 --set seed=42 --set tile_mm=100`

**Edit:** `--set color=9D3724` on a fresh output. **Expected invariant:** surface placement and relief.

## `bone`

**Type:** surface · **Use:** anatomical bone models and skeleton displays. · **Repeat:** 100.0 mm · **Resolution:** 512 px · **Seed:** 42.

`./out/csfiber generate bone out/catalog-bone 512 --set seed=42 --set tile_mm=100`

**Edit:** `--set color=9D3724` on a fresh output. **Expected invariant:** surface placement and relief.

## `fruit_skin`

**Type:** surface · **Use:** dimpled citrus peel on fruit models. · **Repeat:** 100.0 mm · **Resolution:** 512 px · **Seed:** 42.

`./out/csfiber generate fruit_skin out/catalog-fruit_skin 512 --set seed=42 --set tile_mm=100`

**Edit:** `--set color=9D3724` on a fresh output. **Expected invariant:** surface placement and relief.

## `bread`

**Type:** surface · **Use:** crumb interiors of sliced loaves. · **Repeat:** 100.0 mm · **Resolution:** 512 px · **Seed:** 42.

`./out/csfiber generate bread out/catalog-bread 512 --set seed=42 --set tile_mm=100`

**Edit:** `--set color=9D3724` on a fresh output. **Expected invariant:** surface placement and relief.

## `chocolate`

**Type:** surface · **Use:** chocolate bars and molded chocolates. · **Repeat:** 100.0 mm · **Resolution:** 512 px · **Seed:** 42.

`./out/csfiber generate chocolate out/catalog-chocolate 512 --set seed=42 --set tile_mm=100`

**Edit:** `--set color=9D3724` on a fresh output. **Expected invariant:** surface placement and relief.

## `water`

**Type:** surface · **Use:** water in glasses and shallow pools. · **Repeat:** 100.0 mm · **Resolution:** 512 px · **Seed:** 42.

`./out/csfiber generate water out/catalog-water 512 --set seed=42 --set tile_mm=100`

**Edit:** `--set color=9D3724` on a fresh output. **Expected invariant:** surface placement and relief.

## `ice`

**Type:** surface · **Use:** ice cubes and frozen surfaces. · **Repeat:** 100.0 mm · **Resolution:** 512 px · **Seed:** 42.

`./out/csfiber generate ice out/catalog-ice 512 --set seed=42 --set tile_mm=100`

**Edit:** `--set color=9D3724` on a fresh output. **Expected invariant:** surface placement and relief.

## `wax`

**Type:** surface · **Use:** candle wax and wax crayons. · **Repeat:** 100.0 mm · **Resolution:** 512 px · **Seed:** 42.

`./out/csfiber generate wax out/catalog-wax 512 --set seed=42 --set tile_mm=100`

**Edit:** `--set color=9D3724` on a fresh output. **Expected invariant:** surface placement and relief.

## `emissive`

**Type:** surface · **Use:** illuminated light panels and diffuser covers. · **Repeat:** 100.0 mm · **Resolution:** 512 px · **Seed:** 42.

`./out/csfiber generate emissive out/catalog-emissive 512 --set seed=42 --set tile_mm=100`

**Edit:** `--set color=9D3724` on a fresh output. **Expected invariant:** surface placement and relief.
