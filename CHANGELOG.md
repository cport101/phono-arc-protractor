# Changelog

## [1.0.0] - 2026-12-05

### Added
- First release of `arc_protractor.py`.
- Alignments: Löfgren A (Baerwald), Löfgren B (Löfgren's original method, with the linear offset kept at the Löfgren A value), Stevenson, and custom null points.
- IEC and DIN groove-radius standards, plus custom inner and outer radii.
- Exact arm geometry from P2S: effective length, overhang, offset angle and a tracking-error table.
- Arc protractor sheet: spindle cut-out, direction to the pivot, stylus arc with inner- and outer-groove marks, and alignment grids at both nulls.
- Scale verification on the sheet: horizontal and vertical 100 mm rulers, an ID-1 card outline and caliper distances.
- Printer scale correction (`--measured-x`, `--measured-y`).
- Letter and A4 paper, left-hand arm option, PDF and SVG output.
