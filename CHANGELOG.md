# Changelog

## [1.6.0] - 2026-12-08

### Added
- UNI-DIN alignment (`--alignment uni-din`), Dietrich Brakemeier / Acoustical Systems, with fixed null points 63.3 / 112.5 mm.
- `--alignment uni-din-alt` for the 63.49 / 109.52 mm values also quoted for UNI-DIN.
- README section "What UNI-DIN is": its design goals, a comparison with Baerwald, why you might or might not choose it, and the two sets of null points with their Löfgren A equivalents. UNI-DIN rows added to the alignment and deep-cut comparison tables.
- Script header section on UNI-DIN.
- Self-test checks for the P2S 215 mm worked example (L 230.97, overhang 15.97, offset 22.37°) and for both null-point sets' Löfgren A equivalents (31 checks in total).

## [1.5.0] - 2026-12-07

### Added
- New row in the tracking-error table (on the sheet and in the terminal report), "IG − 5 mm": the tracking error 5 mm inside the chosen inner-groove radius, to show the risk on deep-cut sides.
- README section "Real records vs the textbook groove range": alignments are only optimal for the groove range they assume. It covers deep-cut and short sides, gives a distortion table inside the inner groove, and explains how to measure your records and use `--standard din`, `--alignment stevenson` or `--ri`. Suggested by cport101.
- The same note in the script header's geometry section.

### Changed
- The Löfgren C advice in the README no longer assumes that records have no music in the last few millimetres.
- On-sheet instructions moved down slightly to make room for the new table row.

## [1.4.1] - 2026-12-07

### Added
- README section "Printer resolution: is 600 dpi enough?": an error budget showing 600 dpi is sufficient, what matters more, and two suitable monochrome laser printers (HP LaserJet M110w, 600 × 600 dpi; HP LaserJet Pro 400 M401, 1200 × 1200 dpi, refurbished).
- README step-by-step guide for macOS (MacBook Pro, macOS 27 Golden Gate): opening Terminal, installing and updating Python (python.org or Homebrew), pip, running the script, and opening the PDF/SVG output in Preview, Finder Quick Look or Safari.

## [1.4.0] - 2026-12-07

### Added
- Two dash-dot "✂ CUT HERE" lines: one below the header, and one above the tables that curves up outside the alignment grids to the edge of the page. The curve's clearance is calculated from the grids' actual corners, which are turned by the offset angle. If an oversized `--grid-half` would push the line into the tables, the script prints a warning.
- `--title` text and the alignment name are repeated in small print beside the pivot arrow, inside the cut-out protractor.
- `--no-cut-lines` option.

### Changed
- The on-sheet instructions and README usage steps now include cutting along the CUT HERE lines.

## [1.3.0] - 2026-12-06

### Added
- Löfgren C alignment (`--alignment lofgren-c`) using V. M. Jovanovic's closed-form "Exact" solution (JAES vol. 70 no. 3, 2022, Eqs. 27–31). The null points are solved for the arm's P2S.
- `--alignment lofgren-c-perfect`: the true least-mean-squares optimum, found numerically from the exact tracking-error expression.
- `lofgren-c-approx` alias for the classic 70.29 / 116.60 mm null points.
- Self-test checks against every row of Jovanovic's Tables 1 and 3 (28 checks in total).
- Explanations of what Löfgren C is, and why you might choose it, in the script header, the code and a new README section "Choosing an alignment", with a distortion comparison.

### Changed
- `lofgren-b` sheets and reports are now titled "Löfgren B (approx. Löfgren C)", following Jovanovic (2022), which shows these widely used null points are an approximate Löfgren C. The null points themselves are unchanged.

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
