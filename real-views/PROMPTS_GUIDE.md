# Photorealistic Architectural Render Prompts & Workflow (`v9`)

Plot: **28'8" × 47'0" East-Facing G+1 Duplex (3BHK Duplex + 1BHK) + Roof Utility**

## 1. Golden Workflow (Keep 100% Exact Geometry)
Never send an unrelated house photo as the primary image input — the generator will copy that house's layout. Instead:
1. Export exact orthographic or perspective base renders from `house_v8_5.blend` in Blender (mirrored X so **East road = bottom / front**, **North = Main Entrance / `1F` Balcony on RIGHT**, **South = External `A4–B4` Stair / Kitchen on LEFT**).
2. Pass **your own Blender render** as the `EXACT GEOMETRY BASE`.
3. Specify the **material palette** in text only.

## 2. Shared Design Palette (Exterior & Interior)
- **Exterior concrete:** Matte medium-grey textured concrete portal frame, parapet coping walls, and structural columns; subtle muted slate-blue / teal horizontal floor-slab fascia bands.
- **Wood cladding:** Warm light-oak chevron / herringbone wood cladding panels on selected accent walls (`GF` sit-out & `1F` balcony back wall).
- **Lighting:** Crisp recessed warm-white linear LED strip accents under the balcony soffit, entrance ceiling, and vertical concrete frame edge.
- **Metal & Glass:** Matte-black perforated steel sliding gate; frameless frosted glass `1F` balcony railing with slim dark handrail and neat green planter box; charcoal-grey aluminium window frames with slim dark chajja sunshades (solid plaster wall both above and below windows).
- **Interior:** Creamy beige glossy Italian marble flooring, recessed white cove false ceiling with warm circular LED spotlights, dark-wood 3-blade ceiling fan, vertical 3-inch walnut wood slat partition screen, sleek L-shaped floating walnut TV unit (`65"` TV), charcoal-grey sofa, dark granite kitchen counters.
- **Environment:** Manicured green lawn, lush tropical palms, dark grey paver road, soft late-afternoon partly cloudy blue sky.

## 3. Prompts Used Per View

### `01_top_ground_floor.jpg` (Top View — Ground Floor)
> Restyle this EXACT pure top-down orthographic Ground Floor plan image into a photorealistic V-Ray/Corona architectural floor-plan graphic (luxury real estate brochure style) — STRICTLY preserve EVERY wall, room, door, window, staircase, and furniture position. Orientation: East road at BOTTOM, Entrance/Living on RIGHT, External Stair/Kitchen/Parents' Bed on LEFT. Apply glossy creamy beige Italian marble floors, crisp warm-white cut wall caps, dark granite U-shaped kitchen counter, glowing warm-wood Pooja room, charcoal sofa & walnut louver screen + L-shaped TV unit, compact L-desk, parents' king bed (white & slate-blue bedding), light blue-grey tiled bathrooms, internal U-turn staircase with inverter cabinet under landing, lush lawn/palm shadows, and dark grey paved road. No text, no labels, no watermarks.

### `02_top_first_floor.jpg` (Top View — First Floor)
> Restyle this EXACT pure top-down orthographic First Floor plan image into a photorealistic V-Ray/Corona architectural floor-plan graphic — STRICTLY preserve EVERY wall, room, door, window, staircase, and furniture position. Orientation: East road at BOTTOM, `1F` Balcony & Duplex Bed 2 on RIGHT, External Stair & `1BHK` Kitchen/Bed on LEFT. Apply glossy creamy beige Italian marble flooring, crisp warm-white cut walls, walnut/oak woodwork, light blue-grey tiled bathrooms, dark granite kitchen counter, charcoal sofa, frameless glass balcony railing with planter box, manicured lawn, tree canopy shadows, and dark grey paved road. No text, no watermarks.
> *(Teal dashed boundary added on `02_top_first_floor.jpg` to highlight the `1BHK` L-shaped rental unit.)*

### `03_top_roof.jpg` (Top View — Roof / Level 02, `v9`)
> Restyle this EXACT pure top-down orthographic `v9` Roof Plan image into a brand-new photorealistic V-Ray/Corona architectural roof plan graphic — STRICTLY preserve every structure, shadow direction, pergola position, solar panel, open stair cutout, water tank, store roof, and mumty position. Front-RIGHT (`NE` bay, centered in `B3–C3–C4–B4`): dark timber slatted pergola casting unified natural diagonal shadows over the cement L-shaped sit-out bench. Front-LEFT (`SE`): open stairwell cutout revealing oak/concrete external dog-leg staircase with slim dark steel guardrails. Center-LEFT: 6 deep-navy-blue 550W monocrystalline solar panels in silver aluminum frames raised `6'` high on galvanized racks. Rear-LEFT: 2 royal-blue 1,000 L water tanks with pipes on raised concrete stand. Rear-RIGHT: matte-grey `6'×9'` stair mumty beside grey corrugated fibre-cement sloped sheet-roof `9'×9'` store room. Pure 90-degree orthographic top view, single unified sunlight direction, no text or watermarks.

### `04_front_elevation_east.jpg` (Front Elevation — East)
> Restyle this EXACT straight-on orthographic front elevation image into a photorealistic V-Ray/Corona architectural graphic — preserve every pillar, floor height, stair, balcony, gate, chajja, tank, store, and mumty position. Matte medium-grey concrete portals, slate-blue balcony fascia band, light-oak chevron cladding, recessed warm-white linear LEDs, matte-black perforated steel sliding gate (RIGHT), frosted glass balcony railing, open external dog-leg stair (LEFT), flanking tropical palms, dark grey paver road, late-afternoon partly cloudy blue sky. No text or watermarks.

### `05_elevation_north.jpg` (North Side Elevation)
> Restyle this EXACT straight-on orthographic North side elevation into a photorealistic V-Ray/Corona graphic. Matte grey/warm-white plaster walls, slate-blue horizontal fascia bands, chevron oak entrance accent, charcoal aluminium windows with solid wall BOTH above and below (plus `3'×3'` high `GF` stair window near `NW` landing), frosted glass balcony on far left, rooftop pergola & `NW` mumty, green lawn, tropical trees, soft blue sky. No text or watermarks.

### `06_elevation_south.jpg` (South Side Elevation)
> Restyle this EXACT straight-on orthographic South side elevation into a photorealistic V-Ray/Corona graphic. Matte grey/warm-white plaster walls, slate-blue fascia bands, charcoal aluminium windows with slim chajjas, warm wooden `GF` utility door, rooftop royal-blue `OHT` tank (left) and pergola (right), tropical trees, manicured lawn, partly cloudy sky. No text or watermarks.

### `07_terrace_ne_corner.jpg` (Whole-House + Terrace `NE` 3/4 View, `v9`)
> Restyle this EXACT zoomed-out `NE` 3/4 house + terrace image into a photorealistic V-Ray/Corona architectural photograph — preserve exact geometry, `6'`-high `3.3 kW` solar array, foreground `NE` `8'×8'` cement L-sit-out & timber pergola, open `SE` external stair arrival, `2×1,000 L` blue `OHT` tanks, corrugated sheet-roof `9'×9'` store, `6'×9'` mumty, `1F` frosted-glass balcony & planter, perforated black sliding gate, North windows (incl. `GF` `3'×3'` high stair window), palms, lawn, paver road, and late-afternoon sky. No text or watermarks.
