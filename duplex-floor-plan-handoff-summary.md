# Project Handoff Summary — East-Facing G+2 Duplex (28'6" x 47'0")

Use this document alongside **`index.html`** (exported from `duplex_2d_cad_planner.html`) as the complete context prompt for continuing work in **Google Antigravity**.

---

## 1. Site, Orientation & Locked Structural Grid

* **Plot Dimensions:** `28'6"` wide (South to North, X-axis) x `47'0"` deep (West to East, Y-axis).
* **Orientation:** **East-facing**, `30'0"` road on the East (front) side.
* **Setbacks:**
  * West (Rear): `2'0"`
  * South (Left): `2'0"`
  * North (Right): `2'6"`
  * East (Front built cantilever edge): `46'6"` (`0'6"` inside front plot boundary)
* **Built Width:** `24'0"` (`X = 2.0'` to `26.0'`). Outer walls: `9"`; internal partitions: `6"` (or \~`5.4"` in light partitions).
* **Locked 12-Pillar Grid (`A1` to `C4`, NO Row 5):**
  * **Column X Centerlines:** `A = 2'4.5"` (`2.375'`), `B = 14'0"` (`14.0'`), `C = 25'7.5"` (`25.625'`).
  * **CAD Pillar Footprint:** `0.85'` (X) x `1.25'` / `15"` (Y). Final column sizes/reinforcement to be verified by a local structural engineer.
  * **Row Y Centerlines (Current Locked Defaults):**
    * `Row 1`: `2'4.5"` (`2.375'`)
    * `Row 2`: `16'0"` (`16.0'`) — Bay 1-2 = `13'7.5"` (rounded `13'8"` in UI)
    * `Row 3`: `29'6"` (`29.5'`) — Bay 2-3 = `13'6"`
    * `Row 4`: `40'0"` (`40.0'`) — Bay 3-4 = `10'6"`
    * **Front Cantilever (Row 4 to `46'6"`):** `6'6"` (no Row 5 pillars; keeps Ground Floor parking and First Floor balcony column-free).
* **Key Pillar Alignments:**
  * `A1`: SW corner (heavy Master/Bedroom zone, Vastu Nairuti).
  * `B1`: West spine at Master Bedroom / WNW Common Bath wall junction.
  * `C1`: NW corner (stairwell anchor; 2F clean study/foyer).
  * `B2`: Stair Lobby anchor.
  * `C2`: North stair anchor (`6"` 1F stair hiding wall is pushed flush to `C2`'s East/Hall-side face at `16'7.5"`).
  * `B3`: Flush inside 1F Kitchen/Pooja and 2F Bedroom 2 spine walls (zero orphan columns).
  * `A4`, `B4`, `C4`: Support the `6'6"` front cantilever beams for external stair & front balcony.

---

## 2. Locked Floor-to-Floor Heights (Including RCC Slab)

Earlier drafts evaluated `12'6"` / `11'6"` and `12'0"` / `10'6"`. The final locked heights in the CAD viewer are:

| Floor | Floor-to-Floor Height | Notes |
| :--- | :--- | :--- |
| **Ground Floor (Level 00)** | `10'0"` | Parking + 1BHK rental/parent unit |
| **First Floor (Level 01 — Duplex Lower)** | **`11'6"`** (`138"`) | Tall & airy Living/Dining; fits asymmetric `19R (11+8)` U-stair cleanly at `Row 2 = 16'0"` |
| **Second Floor (Level 02 — Duplex Upper)** | **`10'6"`** | Better AC cooling efficiency under hot terrace roof slab; leaves `~9'6"` to `10'0"` after false ceiling |
| **Total Slab-to-Slab** | **`32'0"`** (`9.75 m`) | Cleanly below typical `10 m` G+2 residential height benchmarks |

*(Note: If the user ever decides to return to `12'0"` F2F on 1F, the two alternatives analyzed were: (a) `19R x 7.58"` split `11+8` yielding `~6'5"` clear headroom at `Row 2 = 16'0"` with steeper risers, or (b) `21R x 6.86"` split `12+9` yielding `~6'4"` clear headroom, which requires moving `Row 2` to `17'0"` to `18'0"`.)*

---

## 3. Chronology of Key Design Decisions

1. **Moved 1F Attached Washroom into WNW Pocket (Beside Internal U-Stair):**
   * Frees up depth below the Master Bedroom to expand 1F open Dining.
   * Stacks cleanly over GF Open Back Utility (drain/soil pipe drops outside living areas).
   * Protects the SW Master corner per Vastu.
2. **Swapped the Two 1F Washroom Roles for Total Hall Privacy:**
   * **Problem to solve:** Prevent any Common Washroom door from being visible from the Main Door or Living Hall.
   * **Rejected idea:** Moving the Common Bath to the **NW corner** (`C1-C2` side) by flipping stair and bath left-to-right — **rejected by user because NW corner should not have bathrooms per Vastu**.
   * **Rejected earlier door spot:** A door on the Stair Lobby wall (bottom of WNW Bath) remained partially slanted from Dining past `B2`, and an earlier equal-split stair (`10+1+10`) only gave `5'9"` landing top (`~5'3"` clear underneath).
   * **Approved solution (from user's hand-drawn notebook sketch):** Use an **asymmetric (unequal-flight) clockwise dog-legged U-staircase** (only **2 flights and 1 U-turn** per floor). Push Step 0 further front/East so **Flight 1 is longer (11 risers)** and **Flight 2 is shorter (8 risers)**. Walk **underneath Flight 2** (curly path) from the Stair Lobby straight into a **`2'2" x 6'0"` door underneath the elevated `"turn here"` landing**.
   * **Swap applied:**
     * **WNW Bath** = **Common Washroom** (accessed only via under-landing door; zero doors into Master Bedroom or Stair Lobby).
     * **South Bath (`7'0" x 4'6"`)** = **Master Bedroom Attached Bath** (Dining-side `X = 9.5'` wall is 100% closed and houses a **guest handwash vanity basin**; door opens directly inside the Master Bedroom along Row 2).
3. **Headroom Rule Confirmed:**
   * User confirmed **`~6'0"`+ clear headroom** under the landing is sufficient (practical for average Indian height).
   * Crucial distinction: **landing top height** must be `6'8"` so that minus a `6"` RCC slab/finish, **actual clear headroom is `~6'2"`**.
4. **Row 2 Kept at `16'0"` Using the Flush `C2` Wall Trick:**
   * Aligning the `6"` stair hiding wall **flush with Pillar `C2`'s East (Hall-side) face (`16'7.5"`)** instead of centering it on `16'0"` frees up `~4.5"` extra stairwell length (`13'4.5"` clear total) with zero pillar movement.
5. **Earlier 3D Cutaway Images — Superseded:**
   * Several AI-generated 3D cutaway images from earlier turns mistakenly showed extra flights (3 zones) or placed Step 0 incorrectly. **Ignore those 3D images**; treat the **2D CAD floor plans + live Section A-A cutaway** in `index.html` as the single source of truth.

---

## 4. Exact 1F -> 2F Asymmetric U-Stair Engineering (`Row 2 = 16'0"`)

* **Configuration:** Clockwise, 2 flights, 1 flat U-turn landing (only 1 turn per floor).
* **Floor-to-Floor:** `11'6"` (`138"`).
* **Risers:** **`19` total** (Vastu odd count), split **`11` (Flight 1, South/Left) + `8` (Flight 2, North/Right)**.
* **Riser Height:**

  $$
  \frac{138\text{ in}}{19} \approx 7.26\text{ in}
  $$
* **Treads:** `9.5"` tread depth (`10` treads on Flight 1, `7` treads on Flight 2).
  * *Site Tip:* Add **`1"` granite nosing** for an effective `10.5"` step going up.
* **Horizontal Length Budget (`13'4.5"` / `160.5"` clear from West inner wall `2'9"` to hiding wall inner face `16'1.5"`):**
  * Rear `"turn here"` flat landing: **`2'8"`** (`Y = 2.75'` to `5.42'`)
  * Flight 1 run (`10 x 9.5"`): **`7'11"`** (`Y = 5.42'` to `13.33'`, Step 0)
  * Front walkable turning lobby (behind hiding wall): **`2'9.5"`** (`Y = 13.33'` to `16.125'`)
  * Verification: $2\text{'}8\text{"} + 7\text{'}11\text{"} + 2\text{'}9.5\text{"} = 13\text{'}4.5\text{"}$ (exact fit at `Row 2 = 16'0"`).
* **Stairwell Width:** `5'11"` clear-to-wall center (`X = 19.35'` to `25.25'`).
* **Clear Vertical Headroom Along Under-Flight-2 Path:**
  * Behind hiding wall (Entry Lobby): **`~11'0"`** clear
  * Midpoint under Flight 2: **`~8'6"`** clear
  * Directly beneath flat `"turn here"` landing (Bath Door):

    $$
    \text{Landing Top} = 11 \times 7.26\text{"} \approx 79.9\text{"} \; (6\text{'}8\text{"}) \implies \text{Clear (minus } 6\text{" slab)} \approx 6\text{'}2\text{"}
    $$
* **2nd Floor Arrival Bonus:** Shorter Flight 2 (`7` treads) ends at `Y = 10.96'`, leaving a spacious **`~5'2"`** open arrival landing before `Row 2` upstairs.

---

## 5. Current Room Schedule Across All 3 Floors (at Default Grid)

### Ground Floor (`10'0"`, Level 00)

* **GF Bedroom (SW):** `11'0" x 13'3"`
* **Open Back Utility (WNW/NW):** `11'0" x 13'3"` (washing machine, sink, receives 1F WNW Common Bath drain drop)
* **GF Toilet (South):** `7'0" x 4'6"` (stacked beneath 1F/2F South baths; door opens East into Living)
* **GF Living:** `11'0" x 9'0"`
* **Open Kitchen (SE):** `7'10" x 10'6"` + **Pooja:** `3'0" x 5'0"` tucked at `B3`
* **Open Parking (Column-Free):** `11'6"` wide x `30'6"` total open bay from Utility wall (`16'0"`) to Gate (`46'6"`); front `17'0"` completely open past Row 3
* **External Dog-Leg Staircase:** Front-South cantilever bay (`X = 2.75'` to `13.75'`, `Y = 40.35'` to `46.15'`)

### First Floor (`11'6"`, Level 01 — Duplex Lower)

* **Master Bedroom (SW):** `11'0" x 13'3"` (only bedroom on 1F)
* **Master Attached Bath (South):** `7'0" x 4'6"` (door inside Master Bed; Dining wall `X = 9.5'` **closed** with guest **handwash vanity basin**)
* **WNW Common Bath:** `~4'10" x 8'2"` (CAD shows `4'11" x 8'2"` due to rounding; **only accessed via `2'2" x 6'0"` under-landing door** at `Y = 2.95'` to `5.15'`; dry basin near door, North-facing WC, shower pushed to far East end; West exterior ventilator)
* **Stair Lobby:** `4'10" x 5'2"` (between Common Bath south wall and hiding wall)
* **Living Hall:** `11'0" x 23'5"` (column-free; sofa backs flush `C2` hiding wall; TV on North wall)
* **Open Dining:** `11'0" x 9'0"`
* **Enlarged Kitchen (SE Agni):** `11'0" x 10'6"`
* **Pooja Room:** `3'0" x 5'2"` (tucked cleanly against `B3`)
* **Front Balcony:** `11'6" x 6'6"` (Main Door on Row 4, `X = 20.6'` to `24.0'`)

### Second Floor (`10'6"`, Level 02 — Duplex Upper)

* **Bedroom 1 (SW):** `11'0" x 13'3"` (AC ready)
* **NW Study / Upper Foyer:** `4'10" x 8'2"` (**clean — NO NW toilet** per Vastu)
* **Stacked South Baths:** Attached Bath 1 (`7'0" x 4'6"`, door inside Bed 1) + Common Bath (`7'0" x 4'0"`, door opens East)
* **Bedroom 2 (SE):** `11'0" x 15'6"` (`B3` flush in East spine wall; balcony access)
* **Family Lounge:** `11'0" x 18'4"` (ends at `Y = 34.3'`)
* **Front Terrace (Open Sky Sit-Out):** `11'6" x 12'2"` (`Y = 34.3'` to `46.5'`)
* **South Balcony:** `11'0" x 6'6"`

---

## 6. Critical Construction & Vastu Rules

1. **NO dropped/hanging beam at the front edge of the `"turn here"` landing (`Y = 5.42'`)** — use a flush/concealed slab reinforcement band only, or you lose `6"` to `9"` of the `6'2"` door height.
2. **Custom Door Size:** `2'2" x 6'0"` UPVC/WPC inward-swinging door for WNW Common Bath (hinged on partition wall at `Y = 2.95'`).
3. **WNW Fixture Layout:** Dry basin near door (West end), WC facing North/South, wet shower zone pushed to far East end.
4. **Under-Stair Tunnel Path:** Add dedicated LED wall light and anti-skid tiles along the Flight 2 under-stair approach.
5. **1F Hiding Wall:** Solid `6"` wall running `X = 17.5'` to `25.625'` aligned flush with `C2`'s East face (`16'7.5"`). Blocks all Main Door and Living Hall sightlines to the staircase and bath path.
6. **Vastu Checklist Maintained:**
   * East-facing main entry & North/East open space.
   * SE Agni kitchens & SW heavy Master/Bedrooms.
   * Clockwise odd-riser (`19R`) internal staircase.
   * Common Bath in WNW zone; **zero toilets in NW (`C1`) corner** on any floor.
7. **Structural Engineer Sign-off Required:** Verify exact RCC beam depths/steel for the `6'6"` Row 4 cantilever (supporting external stair without Row 5), Bay 1-2 (`13'8"`), Bay 2-3 (`13'6"`), and the flush landing band.

---

## 7. Current CAD Viewer Artifact (`duplex_2d_cad_planner.html`)

* **Format:** Single self-contained HTML file using Tailwind CSS CDN, inline JS, and dynamic SVG rendering (rename to `index.html` for GitHub Pages / Netlify / Cloudflare Pages hosting).
* **Features Included:**
  * Views: `All 3 Floors`, `Ground`, `1st (Duplex)`, `2nd (Upper)`, and **`Stair Section A-A`**.
  * Themes: Light CAD Paper and Blueprint Mode.
  * Live Sliders: `Row 2` (`15.5'` to `18.0'`), `Row 3` (`27.5'` to `31.5'`), `Row 4` (`38.5'` to `41.5'`), with dynamic span warnings and `Reset`.
  * Layer Toggles: 12-Pillar Grid, Cantilever & Beams, Dimensions, Furniture, Plumbing Sync, 1F Privacy Sightline, 1F Under-Stair Path (orange curly path), Vastu Zones.
  * Interactive Pillar Inspector (hover/click any `A1`-`C4` pillar to sync-highlight across all 3 floors).
  * Live true-to-scale **`Section A-A`** vertical cutaway showing a `5'10"` figure walking under Flight 2 to the `2'2" x 6'0"` door under the `6'8"` top / `~6'2"` clear landing.
  * Runtime error banner, SVG export (single view or side-by-side 3-floor sheet), and Print/PDF styles.

---

## 8. Suggested Next Steps in Antigravity

1. **Git + Auto-Deploy Setup:** Initialize a Git repo with `index.html`, push to GitHub, and link to Netlify / GitHub Pages / Cloudflare Pages for one permanent updatable URL.
2. **Automated Browser Audit:** Open `index.html` in Antigravity's browser to check for console errors and inspect label overlaps across all 3 floors and `Section A-A` (light & blueprint themes, plus slider extremes).
3. **Minor Polish Ideas:**
   * Add a header revision/version badge (e.g., `v1.0 — Row 2: 16'0"`).
   * Replace hardcoded room dimension strings (`NW STUDY / FOYER`, `STAIR LOBBY`, `4'10"`) with dynamic computed values where sliders affect them.
   * Verify visual clearance between the 1F WNW Common Bath label, door arc, basin, WC, and shower.
   * Expand `Section A-A` or add optional checks for: 2F-to-terrace stair access, overhead water tank, NE underground sump, NW/WNW septic tank, electrical/HVAC layout, and door/window schedule.