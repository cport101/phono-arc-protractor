# Changelog

## [1.10.3] - 2026-12-17

### Added
- 2 self-test checks against Löfgren's 1938 original in German, supplied by cport101: his Eqs. 39–42 give the script's Löfgren A null points, and his table of P2S and overhang for arm lengths 20–27 cm comes back; his Eq. 48 is the `a²` the script uses for Löfgren C, and the constants of his Eq. 49a come back. 60 checks in total.

### Changed
- README Sources: Löfgren is now cited from the German original, read in full, with the English translation noted as agreeing on the criteria. The README now says that Löfgren gave Löfgren A in closed form in 1938, and explains that his own labels A, B and C in Abb. 4 differ from Dennes' names.

### Fixed
- Löfgren's title in the README: "… infolge Winkelabweichungen des Abtastorgans", not "… Winkelabweichung der Abtastnadel".

## [1.10.2] - 2026-12-17

### Added
- 3 self-test checks against Hickman, "Analysis of Löfgren's Tonearm Optimization" (*J. Audio Eng. Soc.*, 2023), supplied by cport101: his Eqs. 25–26 give the script's Löfgren A null points; his Eqs. 45 and 56 give the same Löfgren C offset as the script's Jovanovic formula; and both columns of his Table 1 (Löfgren C by formula and by numerical optimisation, arm lengths 20 to 100 cm) come back to the six decimals he prints. 58 checks in total.

### Changed
- README Sources: Hickman is now cited from the paper itself, read in full, instead of through Dennes. No differences were found between his formulas or numbers and the script's.

## [1.10.1] - 2026-12-17

### Added
- 2 self-test checks against Baerwald's original 1941 paper, supplied by cport101: his Eq. 16e equals the script's Löfgren A null points, and his worked examples come back (8 in arm, Fig. 9 curve VI: sin(offset) = 3/7, x0 = 3/8, peak weighted error 0.0343 rad; 12 in arm at 78 rpm: offset 19°, overhang 0.532 in). 55 checks in total.

### Changed
- README Sources: Baerwald (1941) is now cited from the paper itself, read in full, instead of through Jovanovic. No differences were found between his formulas and the script's. The README notes one apparent misprint in his paper (overhang 1.023 in for the 33⅓ rpm design, where his Eq. 16b gives 1.122 in), which the script doesn't use.

## [1.10.0] - 2026-12-17

### Added
- `--alignment stevenson-perfect`: Stevenson's rule solved numerically for the exact weighted tracking error at your P2S (Dennes' "Perfect Stevenson A"). The inner null stays on the inner groove; the outer null moves out by 0.11–0.25 mm, and overhang and offset change by 0.01–0.04 mm and 0.01–0.03°. `stevenson` is unchanged.
- 6 self-test checks reproducing Dennes' worked examples for a 250 mm arm (Löfgren A, Perfect Löfgren A, Löfgren C, Perfect Löfgren C, Stevenson A, Perfect Stevenson A) to within 0.00001 mm (53 checks in total).
- README: Hickman (2023, *J. Audio Eng. Soc.*) added to Sources, and the "Exact Löfgren A" subsection now also covers Stevenson.

### Changed
- README Sources: Dennes is now cited from his paper itself (revision of 24 June 2026) and his workbook, supplied by cport101, instead of through Jovanovic. The check found no differences between his formulas and the script's.

### Fixed
- The self-test line "lofgren-a-perfect: equal ripple, lower peak …" reported the result of the Stevenson Table 2 check instead of its own. Both now report separately, and both pass.

## [1.9.1] - 2026-12-17

### Changed
- README: the Installation section now opens with a quick start covering installing git, `git clone`, `cd`, `pip install -r requirements.txt` and a first run, with a line explaining each step, so readers who stop at Installation can get going. Requested by cport101.

## [1.9.0] - 2026-12-17

### Added
- README section **Sources**: full citations for every formula and constant (Löfgren 1938, Baerwald 1941, Stevenson 1966, Jovanovic 2022, Dennes, Kearns, Rampelmann, Howard, RIAA Bulletin E4, IEC 60098:2020, DIN 45547, Acoustical Systems), with what each was used for and whether it was read in full, plus a table of what the check found. Requested by cport101.
- `--alignment lofgren-a-perfect`: Löfgren's minimax rule solved numerically for the exact weighted tracking error at your P2S (Dennes' "Perfect" method). Null points move by 0.08–0.16 mm at most, and overhang and offset by 0.006–0.02 mm and 0.006–0.02°. `lofgren-a` stays the default.
- README subsection "Exact Löfgren A", and a derivation of the arm formulas, the arc and the grids in "The maths".
- 6 self-test checks against the sources: Jovanovic Eq. 15 (Baerwald), Eqs. 13–14 (Löfgren's offset and overhang), Eq. 26 ("Löfgren B"), Stevenson's own Table 2 (1966), the exact Löfgren A optimum, and the DIN Stevenson null points (47 checks in total).
- README: Stevenson's closed form, and the note that his own recommended design used a 145.26 mm outer groove (60.33 / 117.00 mm) where published protractors use 146.05 mm (60.33 / 117.42 mm).

### Fixed
- Baerwald's initials: H. G. Baerwald (the README said "Bernhard").
- Documentation of the groove radii. The pair called "IEC" (60.325 / 146.05 mm) comes from RIAA Bulletin E4 (1963) and NAB (1964); the current IEC 60098 gives an outer radius of 146.3 mm and no inner radius. The values themselves are unchanged, so sheets still match published protractors.

## [1.8.0] - 2026-12-16

### Added
- **"How this sheet is computed"**: a short summary of the maths printed on the cut-out protractor. It gives the rule behind the chosen alignment's null points (Löfgren A, Löfgren B, Löfgren C, Löfgren C numerical, Stevenson, UNI-DIN or custom) and the formulas for effective length, overhang, offset angle, tracking error, the stylus arc and the null grids, each filled in with the sheet's own numbers. Suggested by cport101.
- The script places the summary automatically, below or beside the label by the pivot arrow, at the largest font size (5.6, 5.2 or 4.8 pt) that keeps it clear of the arc, the grids and all other text. It mirrors for left-hand arms. If no spot is clear, it prints a note and leaves the summary out. Tested for every alignment, P2S 200 to 320 mm, Letter and A4, and both arm hands.
- `--no-maths` (config key `no_maths`) leaves the summary out.
- 5 self-test checks: the summary fits on Letter and A4 for both arm hands, and every alignment has a printed null-point rule (41 checks in total).

### Changed
- The example sheet and README preview image in `examples/` were regenerated to show the summary.

## [1.7.0] - 2026-12-14

### Added
- `--config FILE`: read settings from a `.json` (primary), `.toml` (Python 3.11+) or `.md` file (fenced `json`/`toml` block; a block marked `arc_protractor` wins).
- `jobs` list in a config file: several sheets from one file, for example one arm in several alignments.
- Precedence: built-in default < config file < job entry < option typed on the command line.
- `effective_length` + `overhang` keys: the script derives P2S = effective length − overhang when `p2s` isn't given.
- Direct reading of `phono-calibration-library/component-manual` tonearm records: P2S from `pivot_to_spindle` (never `mounting_distance`), title from brand and model, alignment and groove standard from `geometry_family`, an optional `arc_protractor` override section, and a cross-check of the manual's printed null points, effective length and offset angle.
- `--write-config FILE`: save the current settings as a starter `.json`, `.toml` or `.md` file.
- Strict checking of config keys and values, with clear error messages.
- The config file's name is printed in the identification block on the cut-out protractor.
- Example configs in `examples/config/`, a README section "Configuration files", and 5 config self-tests (36 checks in total).

### Changed
- Command-line parsing restructured (`build_parser`, `resolve_settings`) so that config files can sit between the defaults and typed options. Sheets made from command-line options alone are unchanged.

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
