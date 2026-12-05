# phono-arc-protractor

Generate a **printable, true-scale arc protractor** for aligning a phono cartridge on a pivoted tonearm. Enter your arm's **pivot-to-spindle (P2S) distance**, pick an alignment (**Löfgren A / Baerwald**, **Löfgren B**, **Stevenson**, or your own null points), and the script makes a PDF or SVG ready to print at actual size. The sheet includes built-in checks so you can confirm it printed at the correct scale.

![Example protractor sheet](examples/preview.png)

> The example sheet in `examples/` uses a placeholder P2S of 222 mm. **Do not align your arm with it.** Generate a sheet for your own arm.

---

## Features

- **Alignments**
  - `lofgren-a` (alias `baerwald`): equal peak distortion at the inner groove, the outer groove and between the nulls
  - `lofgren-b`: lowest RMS (average) distortion across the side, using Löfgren's original method (linear offset kept at the Löfgren A value)
  - `stevenson`: inner null at the innermost groove, giving the lowest distortion at the end of the side
  - `custom`: any two null points (`--nulls N1 N2`)
- **Groove standards:** IEC (60.325 / 146.05 mm) and DIN (57.5 / 146.05 mm), or your own with `--ri` / `--ro`
- **Exact arm geometry** from P2S and the null points: effective length, overhang, offset angle and tracking error
- **Arc protractor layout:** spindle cut-out with crosshair, direction to the pivot, the stylus arc with inner- and outer-groove marks, and an alignment grid at each null (bold groove-tangent line for the cantilever, plus parallel lines for squaring the cartridge body)
- **Scale verification printed on the sheet:**
  - 100 mm rulers in **both** directions (a printer can scale X and Y differently)
  - an ISO/IEC 7810 ID-1 card outline (85.60 × 53.98 mm) that any bank or credit card should fit exactly
  - caliper distances to measure: spindle → null 1, spindle → null 2, and null 1 → null 2
- **Printer correction:** measure the rulers on a test print and pass `--measured-x` / `--measured-y`; the next print is scaled to cancel the error
- Letter or A4 paper, right- or left-hand arms, PDF or SVG output

## Verified null points

The values the script computes match the published figures:

| Alignment | IEC (60.325 / 146.05) | DIN (57.5 / 146.05) |
|---|---|---|
| Löfgren A / Baerwald | 66.00 / 120.89 mm | 63.10 / 119.17 mm |
| Löfgren B | 70.29 / 116.60 mm | 67.41 / 114.86 mm |
| Stevenson | 60.33 / 117.42 mm | 57.50 / 115.53 mm |

## Installation

Requires Python 3.8+ and matplotlib.

```bash
git clone https://github.com/cport101/phono-arc-protractor.git
cd phono-arc-protractor
pip install -r requirements.txt
```

## Usage

```bash
# Baerwald / Löfgren A, IEC groove radii, US Letter
python arc_protractor.py --p2s 222 --alignment lofgren-a

# Löfgren B on A4 paper, with a label for the sheet
python arc_protractor.py --p2s 222 --alignment lofgren-b --paper a4 --title "My arm + cartridge"

# Stevenson with DIN groove radii
python arc_protractor.py --p2s 222 --alignment stevenson --standard din

# Your own null points
python arc_protractor.py --p2s 222 --alignment custom --nulls 66.0 120.9 --label "my nulls"

# Left-hand arm, SVG output
python arc_protractor.py --p2s 222 --left-handed --format svg
```

The script also prints the geometry to the terminal:

```
Alignment       : Löfgren B
Null points     : 70.29 mm, 116.60 mm
Effective length: 239.75 mm
Overhang        : 17.75 mm
Offset angle    : 22.940 deg
Tracking error  :
  Inner groove   r=  60.33 mm  +1.211 deg  (+0.201 deg/cm)
  ...
```

### All options

| Option | Default | Meaning |
|---|---|---|
| `--p2s` | *(required)* | Pivot-to-spindle (mounting) distance, mm |
| `--alignment` | `lofgren-a` | `lofgren-a`, `baerwald`, `lofgren-b`, `stevenson`, `custom` |
| `--nulls N1 N2` | | Null radii for `custom`, mm |
| `--label` | | Name shown for a custom alignment |
| `--standard` | `iec` | Groove-radius standard: `iec` or `din` |
| `--ri`, `--ro` | | Override inner and outer groove radius, mm (give both) |
| `--paper` | `letter` | `letter` or `a4` |
| `--left-handed` | off | Mirror the layout for a left-hand arm |
| `--measured-x` | `100` | Measured length of the horizontal 100 mm ruler on a test print |
| `--measured-y` | `100` | Measured length of the vertical 100 mm ruler on a test print |
| `--grid-half` | `16` | Half-size of each null-point grid, mm |
| `--title` | | Free text printed on the sheet (for example arm and cartridge) |
| `--format` | `pdf` | `pdf` or `svg` |
| `-o`, `--output` | auto | Output file name |

## Printing accurately

1. Print with **"Actual size" / 100%** scaling. Turn off "Fit to page", "Shrink oversized pages" and similar options.
2. Measure both 100 mm rulers end tick to end tick, and check that a bank card fits the dashed outline.
3. If a ruler is off (for example it measures 99.4 mm), generate the sheet again with `--measured-x 99.4` (and/or `--measured-y`) and print again.
4. As a final check, measure the caliper distances printed on the sheet (spindle centre → null dots). These are the distances that matter for alignment.
5. Use heavy paper or card if you can, and cut the spindle hole cleanly so the sheet sits centred without play.

## How to use the protractor

1. **Set P2S first.** The protractor assumes the arm is mounted at the P2S you entered.
2. Put the sheet on the platter over the spindle.
3. **Overhang:** lower the stylus onto the arc and swing the arm. Rotate the sheet about the spindle and slide the cartridge in the headshell slots until the stylus follows the arc at both ends (the IG and OG marks).
4. **Offset / zenith:** place the stylus on each null dot. Set the cantilever along the bold tangent line and square the cartridge body to the grid. Repeat at both nulls until both are right without further adjustment.

## The maths

Null points come from the standard Löfgren / Baerwald / Stevenson analysis. Weighted tracking distortion is proportional to

```
f(r) = 1 − (n1 + n2)/r + n1·n2/r²
```

so the null points depend only on the groove radii and the alignment criterion, not on arm length.

- **Löfgren A:**  `n1,2 = 2·Ri·Ro / ((Ro + Ri) ± (Ro − Ri)/√2)`
- **Löfgren B:**  keep `S = n1 + n2` from Löfgren A, then choose `P = n1·n2` to minimise `∫ f(r)² dr` over `[Ri, Ro]`, which gives `P = (S·I₃ − I₂)/I₄`, where `Iₖ = ∫ r⁻ᵏ dr`
- **Stevenson:**  `n1 = Ri`; `n2` is solved numerically so the distortion at the outer groove equals the peak between the nulls

The arm geometry is then solved exactly. With D = P2S:

```
effective length  L      = √(D² + n1·n2)
overhang                 = L − D
offset angle      β      = asin((n1 + n2) / (2L))
tracking error    ε(r)   = asin((r² + n1·n2) / (2rL)) − β
```

## Disclaimer

Check your printed protractor before you use it. Accuracy depends on your printer, your paper, how cleanly you cut the spindle hole and how accurately you know your P2S. The software comes with no warranty (see the license).

## Attribution and project history

- **Idea, requirements, direction and testing:** [cport101](https://github.com/cport101). The project grew out of a vinyl playback measurement and setup workbench, where a protractor that prints accurately for any P2S and alignment was needed.
- **Code and documentation (generator / author):** **Claude**, a large language model by [Anthropic](https://www.anthropic.com), via claude.ai. Claude wrote the script, the geometry solvers and this README from cport101's specification and feedback.
- **Alignment theory:** Erik Löfgren (Löfgren A and B, 1938), Bernhard Baerwald (1941) and Stevenson (1966).

See [CHANGELOG.md](CHANGELOG.md) for the version history.

## License

Copyright © 2026 cport101.

This program is free software: you can redistribute it and/or modify it under the terms of the **GNU General Public License, version 3 or (at your option) any later version**. See [LICENSE](LICENSE) for the full text.

## Get the project from GitHub

### First-time installation

```bash
git clone https://github.com/cport101/phono-arc-protractor.git
cd phono-arc-protractor
pip install -r requirements.txt
python arc_protractor.py --p2s <your P2S in mm> --alignment lofgren-a
```

### Pull the latest version

```bash
cd phono-arc-protractor
git pull
```
