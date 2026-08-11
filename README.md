# Barrel Instant Can Cooler (V2)

A hand-cranked, 3D-printed rig that chills a drinks can in a couple of minutes. The can sits in an ice-water bath inside a barrel and is spun rapidly by a printed planetary gear train driven from a hand knob on the side.

Spinning the can is the whole trick: it constantly moves warm liquid at the can wall into the bulk of the drink and drags fresh cold water across the outside, so heat leaves far faster than it would if the can just sat in the ice.

> **This repository is a print-file mirror, not an original design.** See [Attribution](#attribution) and [License](#license) before you clone, fork, or redistribute it.

---

## Attribution

| | |
|---|---|
| **Original design** | Barrel Instant can cooler (V2) |
| **Designer** | Studio Caph (Niels) |
| **Source model** | https://makerworld.com/en/models/2510734-barrel-instant-can-cooler-v2 |
| **Designer's site** | https://studiocaph.com/pages/can-cooler-v2 |
| **Predecessor** | [Instant 33CL – 50CL Can cooler](https://makerworld.com/en/models/1522278-instant-33cl-50cl-can-cooler) |

All geometry in this repository originates with Studio Caph. Nothing here has been remodelled — the meshes are unmodified as downloaded. This repo exists to keep one known-good copy of the print files together with build notes.

**The designer's own page is the authoritative source for assembly instructions.** They are not reproduced here (see [Assembly](#assembly)).

---

## How it works

The drive is a planetary (epicyclic) gear set, printed entirely in plastic:

```
        hand knob  ──►  sun gear  ──►  planet gears (×3)  ──►  planet carrier
                       (PT_12)          (PT_9)                   (PT_10)
                                             │
                                    ring wheel / annulus
                                         (PT_4)
                                             │
                                             ▼
                                  can ring + axle  ──►  the can spins
                                   (PT_5 / PT_6)
```

- **Barrel (PT_1)** — the tub. Holds the can, the ice and the water.
- **Arm (PT_2)** with **arm axle (PT_13)** — swings the drive assembly down onto the can and lifts it clear again.
- **Can ring (PT_5)** — grips the rim of the can so it turns with the drive instead of slipping.
- **Rings, large and small (PT_14 / PT_15)** — the two barrel-diameter rings that locate and close the assembly.
- **Spring (PT_11)** — a printed compliant element that keeps the drive engaged against the can.

### Measured gear data

Tooth counts and module were measured directly from the meshes in this repo (angular radius profiling of the tooth flanks, cross-checked against the standard tip/root diameter formulae):

| Member | Part | Teeth | Tip Ø | Check |
|---|---|---|---|---|
| Sun | `PT_12_Zon` | **24** | 39.0 mm | 1.5 × (24 + 2) = 39.0 ✔ |
| Planet | `PT_9_Planeten` | **27** | 43.5 mm | 1.5 × (27 + 2) = 43.5 ✔ |
| Ring (internal) | `PT_4_Ringwiel` | **78** | root r = 60.4 mm | 1.5 × (78 + 2.5) / 2 = 60.375 ✔ |

- **Module: 1.5 mm**, consistent across all three members.
- **Sun–planet centre distance: 38.25 mm**, which matches the planet-post radius implied by the carrier's outline (~38.4 mm).
- The set closes correctly: `N_ring = N_sun + 2 × N_planet` → `78 = 24 + 54`.

**Speed increase: 3.25 : 1** (`78 / 24`) if the carrier is grounded to the arm and the ring wheel is turned by hand — which is the likely arrangement, since the 46 mm knob reads as a crank handle mounted on the face of the 137 mm ring wheel. If instead the ring is the fixed housing and the carrier is driven, the ratio is **4.25 : 1** (`1 + 78/24`). Either way the can turns several times faster than your hand, which is the entire point.

---

## Contents of this repository

Fifteen STL parts plus one Bambu Studio project file. Dimensions are the actual mesh bounding boxes, measured from the files in this repo, in millimetres (X × Y × Z as exported):

| # | File | Part (Dutch → English) | Size (mm) | Triangles |
|---|---|---|---|---|
| 1 | `PT_1_Barrel.STL` | Barrel | 180 × 182 × 204 | 579,938 |
| 2 | `PT_2_Arm.STL` | Arm | 30 × 125 × 13.9 | 731,478 |
| 3 | `PT_3_Bout.STL` | *Bout* → Bolt | 16.1 × 10 × 16.1 | 488,622 |
| 4 | `PT_4_Ringwiel.STL` | *Ringwiel* → Ring wheel (annulus) | 137 × 20.6 × 137 | 459,134 |
| 5 | `PT_5_Blikring.STL` | *Blikring* → Can ring | 47.5 × 11 × 69 | 6,132 |
| 6 | `PT_6_As_Blikring.STL` | *As Blikring* → Can-ring axle | 14.9 × 12.2 × 30.9 | 774,398 |
| 7 | `PT_7_Deksel_Ringwiel.STL` | *Deksel Ringwiel* → Ring-wheel cover | 128 × 1.3 × 128 | 3,456 |
| 8 | `PT_8_Knop.STL` | *Knop* → Knob | 46 × 24 × 46 | 482,504 |
| 9 | `PT_9_Planeten.STL` | *Planeten* → Planet gear — **print ×3** | 43.5 × 12 × 43.5 | 264,302 |
| 10 | `PT_10_Planeten_verbinder.STL` | *Planeten verbinder* → Planet carrier | 86.8 × 13 × 77.9 | 8,730 |
| 11 | `PT_11_Veer.STL` | *Veer* → Spring | 13.6 × 21.6 × 5 | 4,652 |
| 12 | `PT_12_Zon.STL` | *Zon* → Sun gear | 39 × 12 × 39 | 283,368 |
| 13 | `PT_13_As_Arm.STL` | *As Arm* → Arm axle | 27.5 × 14 × 25.2 | 653,756 |
| 14 | `PT_14_Ring_groot.STL` | *Ring groot* → Ring, large | 174.7 × 13.5 × 174.7 | 6,912 |
| 15 | `PT_15_Ring_klein.STL` | *Ring klein* → Ring, small | 157.8 × 14.5 × 157.8 | 7,488 |

`PT_1_Barrel.3mf` — a Bambu Studio project containing only the barrel, pre-placed on the plate.

Total: ~234 MB. The meshes are densely tessellated (up to 774k triangles for a part 31 mm tall), so expect slow imports in most slicers. This is how the files were exported; they have not been decimated.

### Print quantities

**Print one of every part, except `PT_9_Planeten` — print that one three times.**

The planet count is not stated in the files, so it was derived from the gear geometry. Three independent constraints all agree on **exactly 3**:

1. **Meshing condition.** For equally spaced planets, `(N_ring + N_sun) / n` must be a whole number. Here that is `(78 + 24) / n = 102 / n`. This works for n = 2, 3 or 6 — and **rules out 4 outright**, since 102 / 4 = 25.5.
2. **Collision condition.** Six planets on a 38.25 mm carrier radius would sit 38.25 mm apart centre-to-centre, but each planet is 43.5 mm across — they would physically overlap. **6 is impossible.**
3. **Carrier geometry.** Profiling the outline of `PT_10_Planeten_verbinder` gives three distinct lobes, not two.

Two of the three constraints permit only 3, and the carrier confirms it. Print three planets.

The remaining parts are ×1. Worth printing a spare of `PT_11_Veer` — it is a compliant printed spring, which makes it the part most likely to fatigue and snap, and it costs a few grams and minutes to reprint.

---

## Printer requirements

Derived from the bounding boxes above:

- **Minimum build volume: 185 × 185 × 210 mm.** This is set by the barrel (`PT_1`, 180 × 182 × 204 mm). It fits a Bambu Lab P1/X1/P2S class printer (256³) comfortably. **It does not fit an A1 mini, Mini+, or any 180³ machine.**
- The next largest part, `PT_14_Ring_groot` at 174.7 mm across, fits a 180 mm bed only just — with no room for a brim.
- A 0.4 mm nozzle is assumed throughout.

If your printer cannot fit the barrel, you would need to source or cut a container of similar size instead; the barrel is the only part with an unusual footprint.

---

## Print settings

**Important:** the profile baked into `PT_1_Barrel.3mf` is a stock Bambu Studio profile that was used to open the barrel — it is *not* a tuned profile from the designer. Read it as a starting point, not a recommendation.

Settings stored in the included 3mf:

| Setting | Value |
|---|---|
| Printer profile | Bambu Lab P2S, 0.4 mm nozzle |
| Print profile | `0.20mm Standard @BBL P2S` |
| Layer height | 0.20 mm (0.20 mm first layer) |
| Wall loops | 2 |
| Top / bottom shells | 5 / 3 |
| Infill | 15 %, grid |
| Supports | **Off** (tree/auto available if enabled) |
| Brim | Auto, 5 mm |
| Filament | Generic PLA |
| Bed | Textured PEI |

### Recommended changes to that profile

The stock 15 % / 2-wall profile is not appropriate for a torque-carrying geartrain. Use this instead:

| Parts | Infill | Walls | Why |
|---|---|---|---|
| `PT_9` planets, `PT_12` sun, `PT_4` ring wheel, `PT_10` carrier | **100 %** | 4 | Module-1.5 teeth are small. Gear teeth are thin cantilevers loaded in bending at their base; sparse infill leaves them hollow and they shear off under hand torque. |
| `PT_3` bolt, `PT_6` + `PT_13` axles, `PT_2` arm | **40–60 %** | 4 | Structural, loaded in bending and shear, but not tooth-critical. |
| `PT_11` spring | **100 %** | 3 | Must flex repeatedly without delaminating. Print so layer lines run *across* the bending direction, not along it. |
| `PT_1` barrel, `PT_5`/`PT_7`/`PT_14`/`PT_15` rings and covers | 15 % | 3 | Bulk and enclosure only. The barrel is the longest print in the set — there is no reason to make it longer. |

Other adjustments:

- **Material.** PLA is fine for the geartrain. For the **barrel**, prefer **PETG**: it holds ice water for long periods, may sit in sun, and PLA creeps under sustained load and softens in a warm car or a hot wash. PETG also survives salt water better over repeated use.
- **Supports.** Leave them off for the gears, rings and covers — all are flat-bottomed discs. The **arm (`PT_2`)** and the **barrel (`PT_1`)** are the two to check in preview; enable tree supports only if the slicer flags overhangs on those.
- **Tolerances.** The files were re-uploaded on **3 August 2025 with fixed tolerances**, and the copies here were downloaded after that. If gears still bind, it is almost always the first layer, not the model — elephant's foot compensation of 0.1–0.2 mm on the geartrain parts fixes most binding.
- **Print the gears first.** They are small and fast. Test the mesh of sun + 3 planets + ring before committing to the ~10 hour barrel.

---

## Assembly

The designer's step-by-step instructions are at **https://studiocaph.com/pages/can-cooler-v2** and remain authoritative.

Known facts:

- A **5 mm hex key (Inbus)** is used during assembly.
- The design targets **330 ml (33 cl) and 500 ml (50 cl)** cans.
- V2 is a weight reduction over the previous version, quoted at **637 g**.

### Hardware

**This appears to be a fully printed design — no bearings, no metal fasteners.** Every element that would normally be hardware has a printed counterpart in the parts list: the bolt (`PT_3_Bout`), both axles (`PT_6_As_Blikring`, `PT_13_As_Arm`) and the spring (`PT_11_Veer`). The 5 mm hex key is there to drive the printed bolt, which has a hex socket. Buy nothing before you start; if the designer's page contradicts this, follow the designer.

### Build order

Derived from how the parts fit together, not from the designer's instructions — the sequence is sound but the fine detail is theirs:

1. **Geartrain first, as a dry test.** Drop the sun (`PT_12`) and the three planets (`PT_9`) into the ring wheel (`PT_4`) and check every planet turns freely through a full revolution. Fix binding now, not after the barrel has printed.
2. **Fit the planets to the carrier** (`PT_10_Planeten_verbinder`), then close the gearbox with the ring-wheel cover (`PT_7_Deksel_Ringwiel`).
3. **Mount the knob** (`PT_8_Knop`) to the ring wheel, and secure it with the printed bolt (`PT_3_Bout`) using the 5 mm hex key.
4. **Assemble the drive head to the arm** (`PT_2_Arm`) on the arm axle (`PT_13_As_Arm`), and fit the spring (`PT_11_Veer`) so it loads the arm toward the can.
5. **Build the can interface**: can ring (`PT_5_Blikring`) onto its axle (`PT_6_As_Blikring`), coupled to the gearbox output.
6. **Fit to the barrel** (`PT_1`) with the large and small rings (`PT_14`, `PT_15`) locating the assembly on the barrel mouth.
7. **Test dry before adding water.** Turn the knob and confirm the can ring spins freely and the arm lifts and re-seats cleanly.

---

## Using it

1. Fill the barrel with ice and water. Adding a few tablespoons of salt drops the bath below 0 °C and is the single biggest improvement you can make to cooling time.
2. Seat the can in the can ring and swing the arm down until the drive engages.
3. Crank the knob steadily. Spin the can, don't shake it.
4. Give the can a moment to settle before opening — spinning agitates far less than shaking, but carbonated drinks still appreciate the pause.

---

## Cloning

This repository is large (~234 MB) and consists almost entirely of binary meshes. If you only want the files rather than the history:

```bash
git clone --depth 1 https://github.com/builders-mu/diet-coke-cooler.git
```

Or download a single part from the GitHub web UI without cloning at all.

Binary assets are committed directly to Git rather than Git LFS. LFS was considered and rejected: at this size the repository sits well inside GitHub's limits, while LFS on a free plan carries a 1 GB/month bandwidth quota that a handful of clones would exhaust. If future revisions start rewriting these meshes repeatedly, revisit that decision — Git history bloat is the failure mode LFS actually prevents.

`.gitattributes` marks every mesh format as `binary`. This is not cosmetic: `core.autocrlf=true` is a common default on Windows, and without those rules Git can apply line-ending translation to a mesh file and corrupt it silently.

---

## License

The geometry in this repository is **not** original work of this repository's maintainers, and is **not** covered by any license granted here.

Models published on MakerWorld carry a license chosen by the designer — commonly either a Creative Commons variant or MakerWorld's **Standard Digital File License**, the latter of which prohibits redistributing the files. Best available information indicates this model falls under the **Standard Digital File License**, which would not permit redistribution; that could not be verified against the model page directly, so it is stated here as an unconfirmed understanding rather than a fact. **Check the [source model page](https://makerworld.com/en/models/2510734-barrel-instant-can-cooler-v2) yourself before relying on this mirror, and download from the designer if in any doubt.**

If you are Studio Caph and this repository redistributes your files against your terms, please open an issue and it will be taken down.

Any original content added by this repository — this README, the build notes, the measured dimensions — is offered under CC BY 4.0.
