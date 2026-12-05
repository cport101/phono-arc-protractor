# Changelog

## [1.2.0] - 2026-12-05

### Added
- Pseudo-code summary of the program flow, the coordinate conventions and the geometry in the script header.
- `--self-test`: checks the solvers against published null points and the geometry against its own identities.
- `--version`.
- Input checking with clear error messages: P2S range, `--nulls` only with `custom`, `--ri` < `--ro`, calibration range, impossible geometry.
- README section "For developers: how the code is organised".

### Changed
- Code restructured into small, documented functions with type hints, data classes and named constants. The printed sheet and the terminal report are unchanged (checked pixel for pixel against v1.1.2).
- `main()` now returns an exit code.

## [1.1.2] - 2026-12-05

### Added
- README section "Finding your P2S": P2S = Tonearm Effective Length − Overhang, with a worked example and notes.
- The same formula in the `--p2s` help text, the options table, the Windows quick-start and the usage steps.

## [1.1.1] - 2026-12-05

### Added
- `--watermark` option: prints large diagonal watermark text across the sheet.

### Changed
- The example sheet and README preview image in `examples/` are now watermarked "DO NOT USE: EXAMPLE ONLY".

## [1.1.0] - 2026-12-05

### Added
- The stylus arc now continues (dashed) from the inner groove to the pivot–spindle axis, where it crosses exactly at the calculated overhang beyond the spindle centre.
- Quick overhang gauge next to the spindle: three lines across the axis at the calculated overhang (bold) and ±1 mm, for a fast first setting.
- Pivot–spindle axis drawn past the spindle; new caliper check "spindle centre → bold OVERHANG line".
- README: step-by-step Windows 11 guide for first-time Python users (Python install manager via Microsoft Store, WinGet or python.org; pip; Open in Terminal; troubleshooting).

### Changed
- Spindle label moved beside the spindle hole to make room for the overhang gauge.
- On-sheet instructions and README usage steps now include the quick overhang step.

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
