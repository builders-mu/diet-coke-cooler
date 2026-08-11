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

Because the ratio steps up from the knob to the can, a comfortable cranking speed at the hand produces a much higher rotation speed at the can.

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
| 9 | `PT_9_Planeten.STL` | *Planeten* → Planet gear | 43.5 × 12 × 43.5 | 264,302 |
| 10 | `PT_10_Planeten_verbinder.STL` | *Planeten verbinder* → Planet carrier | 86.8 × 13 × 77.9 | 8,730 |
| 11 | `PT_11_Veer.STL` | *Veer* → Spring | 13.6 × 21.6 × 5 | 4,652 |
| 12 | `PT_12_Zon.STL` | *Zon* → Sun gear | 39 × 12 × 39 | 283,368 |
| 13 | `PT_13_As_Arm.STL` | *As Arm* → Arm axle | 27.5 × 14 × 25.2 | 653,756 |
| 14 | `PT_14_Ring_groot.STL` | *Ring groot* → Ring, large | 174.7 × 13.5 × 174.7 | 6,912 |
| 15 | `PT_15_Ring_klein.STL` | *Ring klein* → Ring, small | 157.8 × 14.5 × 157.8 | 7,488 |

`PT_1_Barrel.3mf` — a Bambu Studio project containing only the barrel, pre-placed on the plate.

Total: ~234 MB. The meshes are densely tessellated (up to 774k triangles for a part 31 mm tall), so expect slow imports in most slicers. This is how the files were exported; they have not been decimated.

### Print quantities

Most parts are ×1. The exceptions are noted below, and **you should confirm these against the designer's page before starting a long print run** — quantities are not stated in the STL files themselves:

- `PT_9_Planeten` — the mesh is a single gear with a square 43.5 × 43.5 mm footprint, so it needs to be printed multiple times. The carrier (`PT_10`) has a 86.8 × 77.9 mm bounding box: asymmetric, which is the signature of 3-fold rather than 4-fold symmetry. **This points to ×3, but treat it as inferred, not confirmed.**
- `PT_11_Veer` — a small spring; likely more than one.
- `PT_3_Bout` — a bolt; quantity depends on the joint count.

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

Things worth adjusting before you commit to a print:

- **Infill on the gears.** The designer is reported to call for **100 % infill on some parts**. 15 % is almost certainly too low for the sun, planets, carrier and ring wheel, which carry the drive torque. Confirm which parts on the designer's page, and raise infill and wall count on the geartrain regardless.
- **Material.** PLA is fine for the mechanism but the barrel holds ice water for extended periods and may sit in the sun; PETG is the safer choice for anything that will be left outdoors or washed warm.
- **Tolerances.** MakerWorld notes the files were re-uploaded on **3 August 2025 with fixed tolerances**. The copies in this repo were downloaded after that date, so they should be the corrected set — but if gears bind, that is where to look first.
- **Supports.** Off by default, which is unlikely to be right for every part. Check the arm and the barrel in preview.

---

## Assembly

**Not reproduced here.** Follow the designer's instructions at **https://studiocaph.com/pages/can-cooler-v2** (linked from the MakerWorld page).

What is known:

- A **5 mm hex key (Inbus)** is used during assembly.
- The design targets **330 ml (33 cl) and 500 ml (50 cl)** cans.
- V2 is a weight reduction over the previous version, quoted at **637 g**.

Non-printed hardware — bolts, bearings, fasteners, if any beyond the printed `PT_3_Bout` — is **not documented in this repository**. Check the designer's page before you start.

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

Models published on MakerWorld carry a license chosen by the designer — commonly either a Creative Commons variant or MakerWorld's **Standard Digital File License**, the latter of which prohibits redistributing the files. **Verify the license shown on the [source model page](https://makerworld.com/en/models/2510734-barrel-instant-can-cooler-v2) and confirm it permits redistribution before relying on this mirror.**

If you are Studio Caph and this repository redistributes your files against your terms, please open an issue and it will be taken down.

Any original content added by this repository — this README, the build notes, the measured dimensions — is offered under CC BY 4.0.
