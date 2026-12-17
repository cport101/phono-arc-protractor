# phono-arc-protractor

Generate a **printable, true-scale arc protractor** for aligning a phono cartridge on a pivoted tonearm. Enter your arm's **pivot-to-spindle (P2S) distance**, pick an alignment (**Löfgren A / Baerwald**, **Löfgren C** (including Jovanovic's 2022 exact solution), the classic **"Löfgren B"**, **Stevenson**, **UNI-DIN**, or your own null points), and the script makes a PDF or SVG ready to print at actual size. The sheet includes built-in checks so you can confirm it printed at the correct scale.

![Example protractor sheet](examples/preview.png)

> The example sheet in `examples/` uses a placeholder P2S of 222 mm and is watermarked **DO NOT USE: EXAMPLE ONLY**. Do not align your arm with it. Generate a sheet for your own arm.

---

## Features

- **Alignments**
  - `lofgren-a` (alias `baerwald`): equal peak distortion at the inner groove, the outer groove and between the nulls
  - `lofgren-a-perfect`: the same aim, solved numerically for the exact tracking error and your arm's P2S (see [Exact Löfgren A and Stevenson](#exact-löfgren-a-and-stevenson))
  - `lofgren-c`: lowest **average** distortion across the side, using Jovanovic's 2022 exact formulas, solved for your arm's P2S
  - `lofgren-c-perfect`: the same aim, but the true numerical optimum
  - `lofgren-b` (alias `lofgren-c-approx`): the widely published 70.29 / 116.60 mm null points, which are an *approximate* Löfgren C
  - `stevenson`: inner null at the innermost groove, giving the lowest distortion at the end of the side
  - `stevenson-perfect`: the same aim, solved numerically for the exact tracking error and your arm's P2S (see [Exact Löfgren A and Stevenson](#exact-löfgren-a-and-stevenson))
  - `uni-din`: Dietrich Brakemeier's (Acoustical Systems) null points of 63.3 / 112.5 mm, which favour the inner two-thirds of the side; `uni-din-alt` uses the 63.49 / 109.52 mm values also quoted
  - `custom`: any two null points (`--nulls N1 N2`)
- See [Choosing an alignment](#choosing-an-alignment) to decide which one suits you
- **Groove standards:** IEC (60.325 / 146.05 mm) and DIN (57.5 / 146.05 mm), or your own with `--ri` / `--ro`
- **Exact arm geometry** from P2S and the null points: effective length, overhang, offset angle and tracking error
- **Arc protractor layout:** spindle cut-out with crosshair, direction to the pivot, the stylus arc with inner- and outer-groove marks, and an alignment grid at each null (bold groove-tangent line for the cantilever, plus parallel lines for squaring the cartridge body)
- **Scale verification printed on the sheet:**
  - 100 mm rulers in **both** directions (a printer can scale X and Y differently)
  - an ISO/IEC 7810 ID-1 card outline (85.60 × 53.98 mm) that any bank or credit card should fit exactly
  - caliper distances to measure: spindle → null 1, spindle → null 2, null 1 → null 2, and spindle → overhang line
- **Printer correction:** measure the rulers on a test print and pass `--measured-x` / `--measured-y`; the next print is scaled to cancel the error
- **Quick overhang gauge:** the stylus arc continues (dashed) to the pivot–spindle axis, where it crosses three short lines at the calculated overhang (bold) and ±1 mm, for a fast first setting before the fine alignment at the nulls
- **Cut lines:** two dash-dot **✂ CUT HERE** lines separate the protractor from the printed notes, so it lies flat on the platter. One runs just below the header. The other runs above the tables, then curves up outside the alignment grids to the edge of the page.
- **Identification on the cut-out part:** your `--title` (for example the arm name) and the alignment name are repeated in small print beside the pivot arrow, so the protractor still says what it is once the header is cut off. If the sheet came from a config file, that file's name is printed there too.
- **The maths, printed on the protractor:** a short "How this sheet is computed" block on the cut-out part gives the rule for your alignment's null points and the formulas for effective length, overhang, offset angle, tracking error, the arc and the grids, each with this sheet's numbers. The script places it where it clears every line and label, on Letter and A4 and for both arm hands; `--no-maths` leaves it out. The full derivation is in [The maths](#the-maths).
- **Configuration files:** keep each arm's settings in a `.json` (primary), `.toml` or `.md` file and run `--config my_arm.json`. One file can make several sheets, for example the same arm in three alignments. The script also reads **phono-calibration-library** tonearm records directly. See [Configuration files](#configuration-files).
- Letter or A4 paper, right- or left-hand arms, PDF or SVG output

## Choosing an alignment

Every pivoted tonearm has some tracking error, because the stylus swings in an arc while the record was cut in a straight line. The error is zero at only two radii, the **null points**, and causes mainly second-harmonic distortion everywhere else. An "alignment" is a choice of where to put those two null points. Each alignment shares out the distortion across the record differently.

| Alignment | What it optimises | Best for |
|---|---|---|
| **Löfgren A / Baerwald** | The **worst-case** distortion: the three peaks (start of the side, middle, end) are made equal and as small as possible | A safe all-round choice with no weak spot on the record. The most common alignment. |
| **Löfgren C** | The **average** (mean-square) distortion over the whole side | Lower distortion through most of the record, where most of the music is. You accept more distortion in the first and especially the last ~5 mm of the side. |
| **Stevenson** | Distortion at the **end** of the side (inner null on the innermost groove) | Records with demanding music near the label, such as the end of classical sides |
| **UNI-DIN** | Fixed null points chosen by its designer to favour the **inner two-thirds** of the side and make distortion rise more gently | Lower distortion toward the end of the side than Baerwald, without going as far as Stevenson. You accept more distortion in the first few centimetres of the side. |

For example, for an arm mounted at P2S 222 mm, playing a 33⅓ rpm record with 10 cm/s peak recorded velocity (IEC groove radii), the tracking distortion works out as:

| Alignment | Null points | Worst case on the record | Average (RMS) over the side | Worst case between 70 and 140 mm radius |
|---|---|---|---|---|
| Löfgren A / Baerwald | 66.00 / 120.89 mm | **0.62 %** | 0.41 % | 0.61 % |
| Löfgren C (`lofgren-c`) | 70.05 / 115.82 mm | 0.97 % (at the last groove) | **0.37 %** | 0.56 % |
| Stevenson | 60.33 / 117.42 mm | 0.75 % | 0.50 % | 0.75 % |
| UNI-DIN (`uni-din`) | 63.30 / 112.50 mm | 0.85 % (at the first groove) | 0.43 % | 0.70 % |

Distortion scales with recorded velocity, so loud passages can reach several times these figures.

### What Löfgren C is

In 1938 Erik Löfgren described two ways to judge an alignment. One minimises the largest distortion anywhere on the record. This became **Löfgren A**, and Löfgren gave its offset and overhang in closed form (his Eqs. 39–42). Baerwald (1941), who mentions only the least-squares criterion from Löfgren's paper, set up the same minimax rule as a Tchebychev approximation and wrote out the null-point formula that protractors use. The other minimises the distortion averaged over the whole side (a least-mean-squares fit). When both overhang and offset angle are free to choose, Graeme Dennes named this **Löfgren C**.

Löfgren never solved Löfgren C exactly. The null points of 70.29 / 116.60 mm used by most "Löfgren B" protractors come from an approximation. In 2022, Vladan M. Jovanovic published the closed-form solution in the *Journal of the Audio Engineering Society* ([New Analytical Results for Löfgren C Tonearm Alignment](https://doi.org/10.17743/jaes.2021.0061), vol. 70, no. 3, pp. 199–207). It shows that:

- The true Löfgren C null points are near **70.0 / 116.0 mm**, up to about 0.6 mm away from the approximate 70.29 / 116.60 mm.
- They **shift slightly with arm length**. That's why this script calculates them for your arm's P2S instead of using fixed values.
- The well-known "Löfgren B" null points are really an approximate Löfgren C. (Dennes' true Löfgren B is the best overhang for a fixed, non-adjustable offset angle, from Löfgren's own Eqs. 47–48. This script doesn't implement it, because it needs the arm's offset angle as an input rather than its P2S.)

**Why you might want it:** if you would rather have lower distortion across most of the playing surface than the lowest worst case, choose Löfgren C. Löfgren C is weakest in the last few millimetres of a side, so it suits records whose music ends comfortably outside the inner-groove radius. See [Real records vs the textbook groove range](#real-records-vs-the-textbook-groove-range) before choosing it for long, deep-cut sides. If you already use a "Löfgren B" protractor, `lofgren-c` gives you the more accurate version of the same alignment. The difference is a few tenths of a millimetre at the null points: small, but within what a careful setup can resolve.

The script offers three versions:

| Option | Method | Null points for P2S 222 mm |
|---|---|---|
| `lofgren-c` | Jovanovic's closed-form "Exact" formulas (within about 0.02 mm and 0.02° of the true optimum) | 70.05 / 115.82 mm |
| `lofgren-c-perfect` | The true optimum, found numerically from the exact tracking-error expression (the paper's "Perfect" reference) | 70.01 / 115.97 mm |
| `lofgren-b` / `lofgren-c-approx` | The classic approximate formula (paper's Eq. 26), the same for every arm | 70.29 / 116.60 mm |

How the Löfgren C null points change with P2S (IEC groove radii):

| P2S | `lofgren-c` | `lofgren-c-perfect` |
|---|---|---|
| 200 mm | 70.02 / 115.73 mm | 69.97 / 115.91 mm |
| 222 mm | 70.05 / 115.82 mm | 70.01 / 115.97 mm |
| 250 mm | 70.08 / 115.90 mm | 70.04 / 116.01 mm |
| 300 mm | 70.10 / 115.99 mm | 70.08 / 116.07 mm |

### What UNI-DIN is

UNI-DIN was devised by **Dietrich Brakemeier** of **Acoustical Systems**, maker of the SMARTractor and UNI-Protractor alignment tools. Unlike Löfgren A, Löfgren C and Stevenson, it isn't defined by a published optimisation rule. It's a pair of **fixed null points**, chosen to:

- put the lowest distortion on the **inner grooves**, where the stylus has the hardest job: the groove passes under it most slowly, so recorded wavelengths are shortest and tracing distortion is highest
- make distortion rise **more gently** either side of the null points
- accept more tracking error at the **start of the side**, where the groove moves about 2.4 times faster, so the same angle causes less distortion

Stereophile's Art Dudley quoted Brakemeier's goal as *even lower distortion from an LP's innermost groove*, in exchange for slightly higher deviation at the beginning of the groove, where working conditions for the stylus are best ([Listening #191](https://www.stereophile.com/content/listening-191-smartractor)).

**What it gives you** (P2S 222 mm, 10 cm/s, 33⅓, IEC groove radii):

| | Baerwald | UNI-DIN `uni-din` | UNI-DIN `uni-din-alt` |
|---|---|---|---|
| Null points | 66.00 / 120.89 mm | 63.30 / 112.50 mm | 63.49 / 109.52 mm |
| RMS distortion, inner two-thirds of the side (60.3–117.5 mm) | 0.44 % | **0.37 %** (−16 %) | **0.32 %** (−27 %) |
| Worst case, inner two-thirds | 0.62 % | **0.55 %** | **0.49 %** |
| At the IEC inner groove (60.3 mm) | 0.62 % | **0.28 %** | **0.28 %** |
| At 55 mm (deep-cut side) | 1.57 % | **1.03 %** | **1.00 %** |
| At the outer groove (146 mm) | **0.62 %** | 0.85 % | 0.93 % |
| RMS distortion, whole side | **0.41 %** | 0.43 % | 0.44 % |

Brakemeier has been quoted as claiming 18–45 % less average distortion than Baerwald or Löfgren over the last two-thirds of the groove. The calculation above gives 16 % for `uni-din` and 27 % for `uni-din-alt` at this P2S: the same direction, at the lower end of that range.

**Why you might choose it:**

- You care most about the **end of each side**, often where finales and loud passages sit, and where the inner grooves are hardest to trace anyway.
- Your records are **cut deep** (see [Real records vs the textbook groove range](#real-records-vs-the-textbook-groove-range)). UNI-DIN's inner null at 63.3 mm keeps distortion low well inside the IEC inner-groove radius, without Stevenson's cost across the rest of the side.
- You use an Acoustical Systems SMARTractor or UNI-Protractor and want a printed sheet that matches it.

**Why you might not:**

- Its distortion at the **start of the side** is the highest of the common alignments. If your important music is in the outer grooves, Baerwald or Löfgren C suit you better.
- Over the **whole side** it isn't the lowest on either measure: Baerwald has the lower worst case, and Löfgren C the lower average.
- Listening impressions vary from record to record. In the same Stereophile column, Art Dudley found one track worse with UNI-DIN and another better.

**Two sets of null points.** Brakemeier hasn't published his derivation, and two sets of UNI-DIN null points are in circulation:

- `uni-din`: **63.3 / 112.5 mm**, the values used by most protractor makers.
- `uni-din-alt`: **63.49 / 109.52 mm**, quoted in a forum post attributed to the designer.

Every pair of null points equals Löfgren A for *some* groove range. These two correspond to Löfgren A for groove radii of about 58.0–134.1 mm and 58.4–128.9 mm respectively. So UNI-DIN in effect designs for a groove band that ends about 2 mm deeper than IEC and stops well short of the outer edge. Because the null points are fixed, `--standard` and `--ri` / `--ro` don't change them; they only move the IG/OG marks on the sheet and the rows of the tracking-error table.

### Real records vs the textbook groove range

Every alignment here is "optimal" only for the groove range it's calculated for: the IEC (60.325–146.05 mm) or DIN (57.5–146.05 mm) inner- and outer-groove radii, or your own `--ri` / `--ro`. The outer groove is close to a given. The inner end is not.

- **Deep-cut sides.** Some sides go deeper than the standard: to fit extra running time, especially on long sides, the cutting engineer can let the **modulated** groove (the part carrying music) run inside the nominal IEC or DIN inner-groove radius. The silent lead-out spiral after the music doesn't matter. What matters is where the last music groove sits.
- **Short sides.** Many sides end well outside the inner-groove radius, at 65–70 mm or more, so an alignment designed for 60.3 mm spends its accuracy on grooves that are never played.

Inside the design range, distortion climbs fast. Tracking error is weighted by 1/r, and the inner grooves already have the most tracing distortion (the groove passes under the stylus more slowly there), so the two effects add up, often during a side's loudest passage. For a 222 mm P2S arm at 10 cm/s recorded velocity on 33⅓:

| Alignment (designed for) | at IEC inner groove, 60.3 mm | 57.5 mm | 55 mm | 52.5 mm |
|---|---|---|---|---|
| Löfgren A / Baerwald (IEC) | 0.62 % | 1.06 % | 1.57 % | 2.20 % |
| Löfgren C (IEC) | 0.97 % | 1.45 % | 1.98 % | 2.65 % |
| Stevenson (IEC) | 0.00 % | 0.33 % | 0.72 % | 1.20 % |
| UNI-DIN (fixed null points) | 0.28 % | 0.63 % | 1.03 % | 1.54 % |
| Löfgren A (DIN, 57.5 mm) | 0.29 % | 0.68 % | 1.12 % | 1.68 % |

If the music ends just 5 mm deeper than planned, Baerwald's end-of-side distortion more than doubles. Löfgren C is affected most, because its weakness is already at the end of the side.

**What to do:**

1. **Measure your own records.** On the sides you play most, measure from the spindle centre to the last music groove. The music usually ends where the groove spacing and shine change into the wider lead-out spiral.
2. **Choose the groove range to match:**
   - Deep-cut sides (music inside about 60 mm): use `--standard din`, or `--alignment stevenson`, or give the measured radius with `--ri`, for example `--ri 56`.
   - Sides ending well outside 60 mm: a larger `--ri` (for example `--ri 65`) concentrates accuracy where the music actually is.
3. **Check the sheet.** The tracking-error table (on the sheet and in the terminal) has a row **"IG − 5 mm"**, showing the tracking error 5 mm inside the inner groove you chose. It's the first number to look at if your records are cut deep.

### Exact Löfgren A and Stevenson

Löfgren's minimax rule asks for equal distortion, with alternating sign, at the inner groove, between the nulls and at the outer groove. Baerwald's well-known formula for the null points (66.00 / 120.89 mm for IEC radii) solves that rule for Löfgren's very accurate *approximation* of the distortion, which is why the null points don't depend on arm length. `lofgren-a-perfect` solves the same rule for the exact expression, `tan(error) / r`, at your arm's P2S, the way Dennes computed his "Perfect" reference values. The difference is tiny, as Jovanovic (2022) says it should be:

| P2S | `lofgren-a-perfect` null points | Overhang vs `lofgren-a` | Offset vs `lofgren-a` | Lower worst-case distortion |
|---|---|---|---|---|
| 200 mm | 65.97 / 121.07 mm | +0.020 mm | +0.020° | 0.7 % |
| 222 mm | 65.98 / 121.04 mm | +0.015 mm | +0.015° | 0.6 % |
| 250 mm | 65.98 / 121.01 mm | +0.011 mm | +0.011° | 0.4 % |
| 300 mm | 65.99 / 120.97 mm | +0.006 mm | +0.006° | 0.3 % |

The outer null moves by 0.08–0.16 mm, but overhang and offset change by only hundredths. `lofgren-a` stays the default because its null points are the ones every published Baerwald protractor uses. Choose `lofgren-a-perfect` if you want the strict optimum for your arm.

`stevenson-perfect` does the same for Stevenson's rule, as Dennes' "Perfect Stevenson A" does: the inner null stays on the inner groove, and the outer null is solved so that the exact error at the outer groove is equal and opposite to its peak between the nulls.

| P2S | `stevenson-perfect` null points | Overhang vs `stevenson` | Offset vs `stevenson` | Lower worst-case distortion |
|---|---|---|---|---|
| 200 mm | 60.33 / 117.67 mm | +0.035 mm | +0.032° | 0.9 % |
| 222 mm | 60.33 / 117.62 mm | +0.026 mm | +0.024° | 0.7 % |
| 250 mm | 60.33 / 117.58 mm | +0.018 mm | +0.017° | 0.6 % |
| 300 mm | 60.33 / 117.53 mm | +0.011 mm | +0.010° | 0.4 % |

## Verified null points

The values the script computes match the published figures:

| Alignment | IEC (60.325 / 146.05) | DIN (57.5 / 146.05) |
|---|---|---|
| Löfgren A / Baerwald | 66.00 / 120.89 mm | 63.10 / 119.17 mm |
| "Löfgren B" (approx. Löfgren C) | 70.29 / 116.60 mm | 67.41 / 114.86 mm |
| Stevenson | 60.33 / 117.42 mm | 57.50 / 115.53 mm |

These are the values tabulated by Kearns (2010) and Rampelmann (2015) (see [Sources](#sources)). The Löfgren C solvers reproduce every row of Tables 1 and 3 in Jovanovic's paper (arm lengths 220–300 mm): overhang, offset angle and null points, for both the "Exact" and "Perfect" methods. Given Dennes' mounting distances, the script also gives back every null point in his worked examples for a 250 mm arm (Löfgren A, Löfgren C and Stevenson, each by formula and "Perfect") to within 0.00001 mm. `--self-test` checks all of this.

## Installation

You need **Python 3.8 or newer**, **git**, and the **matplotlib** package (the script installs it for you in step 3 below).

**Quick start.** First install git if you don't have it: download it from [git-scm.com/downloads](https://git-scm.com/downloads) and accept the default options. Then open a terminal (Windows: *Command Prompt* or *PowerShell*; Mac: *Terminal*) and type these lines one at a time:

```bash
git clone https://github.com/cport101/phono-arc-protractor.git
cd phono-arc-protractor
python -m pip install -r requirements.txt
python arc_protractor.py --p2s <your P2S in mm> --alignment lofgren-a
```

1. The first line downloads the project into a new folder called `phono-arc-protractor`.
2. The second line moves into that folder.
3. The third line installs matplotlib, the one package the script needs.
4. The last line makes your protractor. Replace `<your P2S in mm>` with your arm's pivot-to-spindle distance, for example `--p2s 222`. The PDF is saved in the same folder. If you don't know your P2S, see [Finding your P2S](#finding-your-p2s-pivot-to-spindle-distance).

On a Mac, type `python3` instead of `python` if `python` isn't found. To get a newer version later, run `cd phono-arc-protractor` and then `git pull`.

New to Python? There are step-by-step guides below for [Windows 11](#step-by-step-for-first-time-python-users-windows-11) and [macOS](#step-by-step-for-first-time-python-users-macos-macbook-pro).

### Step-by-step for first-time Python users (Windows 11)

Windows 11 has three built-in features that make this easier:

- **Microsoft Store**: installs Python with one click and keeps it up to date.
- **WinGet** (Windows Package Manager): a command-line installer that comes with Windows 11, so you can install software by typing one command.
- **Windows Terminal**: the default command window in Windows 11. In File Explorer you can right-click inside any folder and choose **Open in Terminal**, which opens a command window already in that folder, so you don't have to type the folder path.

#### 1. Install Python

Python's official Windows installer is now the **Python install manager**. It installs Python and keeps it updated. Use **one** of these options:

- **Option A: Microsoft Store (easiest).** Open the **Microsoft Store** app, search for **Python install manager** (published by the *Python Software Foundation*) and click **Install**.
- **Option B: one command with WinGet.** Right-click the Start button and choose **Terminal**, then type:
  ```powershell
  winget install 9NQ7512CXL7T
  ```
- **Option C: download it from the website.** Go to <https://www.python.org/downloads/>, download the Windows **Python install manager**, double-click the downloaded file and choose **Install**.

Then **close and reopen Terminal**, and check that it worked:

```powershell
python --version
```

You should see a version number such as `Python 3.15.0`. The first time you run `python`, the install manager may offer to download the latest Python. If it asks, answer **Y**. `py list` shows which Python versions are installed.

> **Using the older "classic" installer (`python-3.x.x-amd64.exe`) instead?** On its first screen, tick **"Add python.exe to PATH"** before you click Install. Without it, the `python` command won't be found.
>
> **Typing `python` just opens the Microsoft Store?** Windows has a placeholder `python` command that does this until Python is installed. Install Python with one of the options above, then reopen Terminal. If it still happens, go to **Settings → Apps → Advanced app settings → App execution aliases** and turn off the two "App Installer: python.exe / python3.exe" entries.

#### 2. pip (the package installer) is already included

**pip** is Python's tool for installing add-on packages like matplotlib, and it comes with Python, so you don't need to download it separately. Check it:

```powershell
python -m pip --version
```

If Windows says pip is missing (rare), this command reinstalls it:

```powershell
python -m ensurepip --upgrade
```

pip's own documentation is at <https://pip.pypa.io/en/stable/installation/>. Always running pip as `python -m pip` makes sure it installs packages into the same Python you'll use to run the script.

#### 3. Get this project

- **Without Git (simplest):** on this project's GitHub page, click the green **Code** button, choose **Download ZIP**, then right-click the downloaded file and choose **Extract All…**.
- **With Git:** install Git with `winget install --id Git.Git -e`, reopen Terminal, then run
  `git clone https://github.com/cport101/phono-arc-protractor.git`

#### 4. Install matplotlib

In File Explorer, open the `phono-arc-protractor` folder, right-click in an empty part of the window and choose **Open in Terminal**. Then type:

```powershell
python -m pip install -r requirements.txt
```

#### 5. Make your protractor

```powershell
python arc_protractor.py --p2s 222 --alignment lofgren-a
```

Replace `222` with your own arm's pivot-to-spindle distance (P2S = tonearm effective length − overhang; see [Finding your P2S](#finding-your-p2s-pivot-to-spindle-distance)). The PDF appears in the same folder. Open it (Microsoft Edge opens PDFs by default) and print it at **Actual size / 100%** scale. See [Printing accurately](#printing-accurately).

#### Troubleshooting

| Problem | Fix |
|---|---|
| `'python' is not recognized…` | Close and reopen Terminal after installing Python. If you used the classic installer, run it again and tick **Add python.exe to PATH**. |
| `No module named matplotlib` | Run step 4 again from the project folder. |
| pip tries to *build* matplotlib and fails with compiler errors | Your Python version may be too new for matplotlib's ready-made packages. Install the previous version with `py install 3.14`, then use `py -3.14 -m pip install -r requirements.txt` and `py -3.14 arc_protractor.py …` |
| `can't open file 'arc_protractor.py'` | Terminal isn't in the project folder. Use **Open in Terminal** from that folder, or `cd` into it. |

### Step-by-step for first-time Python users (macOS, MacBook Pro)

These steps are written for **macOS 27 Golden Gate**, which runs only on Apple-silicon Macs (M1 and later). They also work on recent earlier macOS versions.

#### 1. Open Terminal

Terminal is the Mac's command window. To open it, use either of these:

- Press **⌘ Command + Space** to open Spotlight, type **Terminal**, and press **Return**.
- Or, in **Finder**, open **Applications → Utilities** and double-click **Terminal**.

To keep it handy, right-click its icon in the Dock and choose **Options → Keep in Dock**.

#### 2. Install or update Python

macOS does not include an up-to-date Python. If you type `python3` before installing one, macOS may offer to install Apple's "command line developer tools". Those tools include an older Python. Instead, install the current version from python.org, using **one** of these options:

- **Option A: python.org (recommended for first-time users).**
  1. Go to <https://www.python.org/downloads/macos/> and download the latest **Python 3** "macOS 64-bit universal2 installer" (`.pkg`).
  2. Double-click the downloaded file and follow the installer.
  3. When it finishes, Finder opens the new **Applications → Python 3.x** folder. Double-click **Install Certificates.command** in that folder. This lets pip download packages securely.
  4. To update Python later, download and run the newer installer the same way.
- **Option B: Homebrew (for people who already use it).** Run `brew install python`, and later `brew upgrade python` to update. Homebrew's Python doesn't allow `pip install` into the system-wide Python, so use a virtual environment for this project. It's shown in step 4 below.

**Close Terminal and open it again**, then check the version:

```bash
python3 --version
```

You should see `Python 3.x.y`. Any version from 3.8 up works. On a Mac, always type **`python3`**, not `python`.

#### 3. pip (the package installer) is already included

pip comes with Python. Check it with:

```bash
python3 -m pip --version
```

If it's missing, run `python3 -m ensurepip --upgrade`. More help: <https://pip.pypa.io/en/stable/installation/>.

#### 4. Get the project and install matplotlib

**Get the project.** Use either option:

- **Download:** on this project's GitHub page, click **Code → Download ZIP**. Safari unzips it into your **Downloads** folder.
- **Git:** run `git clone https://github.com/cport101/phono-arc-protractor.git`. If git isn't installed yet, macOS offers to install it the first time you type `git`.

**Open Terminal in the project folder.** Use either option:

- Type `cd ` (with a space after it), drag the `phono-arc-protractor` folder from Finder into the Terminal window, and press **Return**.
- Or, in Finder, right-click the folder and choose **Services → New Terminal at Folder**. If you don't see it, turn it on in **System Settings → Keyboard → Keyboard Shortcuts → Services → Files and Folders**.

**Install matplotlib.** With the python.org installer:

```bash
python3 -m pip install -r requirements.txt
```

With Homebrew, create a virtual environment first:

```bash
python3 -m venv .venv
source .venv/bin/activate        # repeat this line each time you open a new Terminal
python -m pip install -r requirements.txt
```

#### 5. Make your protractor

```bash
python3 arc_protractor.py --p2s 222 --alignment lofgren-a --title "My arm"
```

Replace `222` with your arm's P2S (see [Finding your P2S](#finding-your-p2s-pivot-to-spindle-distance)). The script prints the file name when it finishes, for example `Wrote arc_protractor_lofgren-a_iec_P2S222mm_letter.pdf`. The file is saved in the folder Terminal is in, which is the project folder.

#### 6. See and examine the output

- **Open the PDF in Preview** straight from Terminal:
  ```bash
  open arc_protractor_lofgren-a_iec_P2S222mm_letter.pdf
  ```
  Type `open arc` and press **Tab**, and Terminal completes the file name for you.
- **Show the folder in Finder:**
  ```bash
  open .
  ```
  In Finder, select the file and press **Space** for a quick look, or double-click it to open it in Preview. Use **⌘ +** to zoom in on the grids.
- **SVG output** (`--format svg`) opens in a browser:
  ```bash
  open -a Safari arc_protractor_lofgren-a_iec_P2S222mm_letter.svg
  ```
- **Printing from Preview:** choose **File → Print**, and under **Scale** choose **100%**, not "Scale to Fit". Then follow [Printing accurately](#printing-accurately).

#### Troubleshooting (macOS)

| Problem | Fix |
|---|---|
| `command not found: python` | Use `python3` instead of `python`. |
| `error: externally-managed-environment` when installing | You're using Homebrew's Python. Use the virtual-environment commands in step 4. |
| `SSL: CERTIFICATE_VERIFY_FAILED` | Run **Install Certificates.command** from **Applications → Python 3.x**. |
| `No module named matplotlib` | Run the install command in step 4 again from the project folder. With Homebrew, run `source .venv/bin/activate` first. |
| `can't open file 'arc_protractor.py'` | Terminal isn't in the project folder. `cd` into it as shown in step 4. |
| pip tries to *build* matplotlib and fails | Your Python may be too new for matplotlib's ready-made packages. Install the previous Python 3 release from python.org and use it instead. |

## Finding your P2S (pivot-to-spindle distance)

The script needs your arm's **P2S**: the distance from the centre of the tonearm pivot to the centre of the platter spindle. If your arm's specification sheet doesn't state it (it may be called *mounting distance*), work it out from two figures that almost every tonearm spec sheet does list:

```
P2S = Tonearm Effective Length − Overhang
```

*Example:* an arm specified with an effective length of 239.3 mm and an overhang of 17.3 mm has a P2S of 239.3 − 17.3 = **222.0 mm**.

Notes:

- Take both figures from the **same** spec sheet, for the alignment the manufacturer designed the arm for.
- Your arm's P2S is fixed by how it is mounted, so it is the one number this script needs from you. For the alignment you choose, the script then calculates its own effective length and overhang, which can differ slightly from the manufacturer's. That is expected: set the cartridge to the overhang shown on the sheet.
- If the arm is already installed, you can also measure P2S directly, centre of pivot to centre of spindle, with a long rule or calipers. Check it against the formula.

## Usage

```bash
# Baerwald / Löfgren A, IEC groove radii, US Letter
python arc_protractor.py --p2s 222 --alignment lofgren-a

# Classic "Löfgren B" null points on A4 paper, with a label for the sheet
python arc_protractor.py --p2s 222 --alignment lofgren-b --paper a4 --title "My arm + cartridge"

# Löfgren C (Jovanovic 2022), solved for your arm
python arc_protractor.py --p2s 222 --alignment lofgren-c

# UNI-DIN
python arc_protractor.py --p2s 215 --alignment uni-din --title "My arm"

# Stevenson with DIN groove radii
python arc_protractor.py --p2s 222 --alignment stevenson --standard din

# Your own null points
python arc_protractor.py --p2s 222 --alignment custom --nulls 66.0 120.9 --label "my nulls"

# Left-hand arm, SVG output
python arc_protractor.py --p2s 222 --left-handed --format svg

# All settings from a config file (see Configuration files)
python arc_protractor.py --config examples/config/my_arm.json
```

The script also prints the geometry to the terminal:

```
Alignment       : Löfgren B (approx. Löfgren C)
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
| `--p2s` | *(required)* | Pivot-to-spindle (mounting) distance, mm. If it isn't listed: P2S = effective length − overhang (see [Finding your P2S](#finding-your-p2s-pivot-to-spindle-distance)) |
| `--alignment` | `lofgren-a` | `lofgren-a`, `baerwald`, `lofgren-a-perfect`, `lofgren-c`, `lofgren-c-perfect`, `lofgren-b`, `lofgren-c-approx`, `stevenson`, `stevenson-perfect`, `uni-din`, `uni-din-alt`, `custom` (see [Choosing an alignment](#choosing-an-alignment)) |
| `--nulls N1 N2` | | Null radii for `custom`, mm |
| `--label` | | Name shown for a custom alignment |
| `--standard` | `iec` | Groove-radius standard: `iec` or `din` |
| `--ri`, `--ro` | | Override inner and outer groove radius, mm (give both) |
| `--paper` | `letter` | `letter` or `a4` |
| `--left-handed` | off | Mirror the layout for a left-hand arm |
| `--measured-x` | `100` | Measured length of the horizontal 100 mm ruler on a test print |
| `--measured-y` | `100` | Measured length of the vertical 100 mm ruler on a test print |
| `--grid-half` | `16` | Half-size of each null-point grid, mm |
| `--title` | | Free text, for example arm and cartridge. Printed in the header, and in small print on the cut-out protractor. |
| `--no-cut-lines` | off | Leave out the two CUT HERE lines |
| `--no-maths` | off | Leave out the "How this sheet is computed" summary printed on the protractor |
| `--watermark` | | Diagonal watermark text, for example `"DO NOT USE: EXAMPLE ONLY"` (used for the demo sheet in `examples/`) |
| `--format` | `pdf` | `pdf` or `svg` |
| `-o`, `--output` | auto | Output file name |
| `--config FILE` | | Read settings from a `.json`, `.toml` or `.md` file. Options typed on the command line override it. See [Configuration files](#configuration-files). |
| `--write-config FILE` | | Save the current settings as a starter config file and exit |
| `--self-test` | | Check the maths against published null points and geometry identities, then exit |
| `--version` | | Show the version number and exit |

## Configuration files

Instead of typing the options each time, you can keep an arm's settings in a file:

```bash
python arc_protractor.py --config my_arm.json
```

This makes every sheet reproducible: the file records exactly what a printed protractor was made from, and the file's name is printed on the cut-out protractor.

### Formats

| Format | Notes |
|---|---|
| **JSON** (`.json`) | The primary format. JSON has no comments, so any key starting with `_` (for example `"_comment"`) is treated as a comment. |
| **TOML** (`.toml`) | The same keys in a hand-editable form with `# comments`. Needs Python 3.11 or newer. |
| **Markdown** (`.md`) | A readable arm data sheet: notes, photos, history, plus one fenced ```` ```json ```` or ```` ```toml ```` code block that holds the settings. If the file has several code blocks, mark the settings block ```` ```json arc_protractor ````; otherwise the first JSON or TOML block is used. |

### Settings

The keys are the command-line option names with `-` written as `_`: `p2s`, `alignment`, `nulls`, `label`, `standard`, `ri`, `ro`, `paper`, `left_handed`, `measured_x`, `measured_y`, `grid_half`, `title`, `no_cut_lines`, `no_maths`, `watermark`, `format`, `output`. See [All options](#all-options).

Two extra keys let you copy figures straight from a spec sheet. If `p2s` isn't given, the script works out `P2S = effective_length − overhang`:

```json
{
  "title": "My arm + cartridge",
  "effective_length": 239.3,
  "overhang": 17.3,
  "alignment": "lofgren-c",
  "measured_x": 99.6
}
```

The script checks every key and value. A misspelt key (`"p2z"`), or a number written as text (`"p2s": "222"`), stops it with a clear error instead of being silently ignored.

### Several sheets from one file

Add a `jobs` list. Each entry is a set of changes that makes one sheet. For example, this compares three alignments for the same arm:

```json
{
  "title": "My arm",
  "p2s": 222,
  "jobs": [
    {"alignment": "lofgren-a"},
    {"alignment": "lofgren-c"},
    {"alignment": "uni-din"}
  ]
}
```

Each sheet gets its own automatic file name. If you set `output` names yourself, they must differ.

### Which setting wins

From lowest to highest priority:

**built-in default → config file → `jobs` entry → option typed on the command line**

So `python arc_protractor.py --config my_arm.json --alignment uni-din --paper a4` uses everything in the file except the alignment and paper size.

### Reading phono-calibration-library records

If the JSON file is a `phono-calibration-library/component-manual` record (recognised by its `"schema"` field), the script reads it directly:

| Setting | Taken from |
|---|---|
| P2S | `specifications.pivot_to_spindle`; if missing, `effective_length − overhang` |
| Title | `component.brand` + `component.model` |
| Alignment, groove standard | `alignment.geometry_family`, for example "Baerwald / Löfgren A (IEC groove limits)" gives `lofgren-a` with IEC radii. If the family isn't recognised, the manual's printed `null_points_mm` are used as a custom alignment. |

**`specifications.mounting_distance` is never used as P2S.** In these records it can mean the armbase-hole position, which is a different distance. For example, the Kuzma Stogi Ref 313VTA manual gives 212 mm for mounting distance but 300 mm pivot to spindle. If a record has only `mounting_distance`, the script stops and asks for `pivot_to_spindle`.

A record can also hold an `"arc_protractor"` object with ordinary settings (and `jobs`), which override the mapped values. Manuals round their figures, so the script also prints a **cross-check** of the manual's values against its own. For the Kuzma record:

```
Manual cross-check (printed vs computed; the sheet uses computed):
  null points       manual 66 / 121 mm      computed 66.00 / 120.89 mm Δ 0.11 mm
  effective length  manual 313 mm           computed 313.02 mm        Δ 0.02 mm
  offset angle      manual 17.5°            computed 17.37°           Δ 0.13°
```

### Making a starter file

`--write-config` saves the current settings, including any from a config file and options typed on the command line, to a new file and exits. The format follows the file extension:

```bash
python arc_protractor.py --p2s 222 --alignment lofgren-c --title "My arm" --write-config my_arm.json
python arc_protractor.py --config kuzma_library_record.json --write-config kuzma.toml
```

Every setting is written, so the file also shows what can be set.

### Examples

`examples/config/` contains `my_arm.json` (three sheets, P2S from effective length and overhang), `my_arm.toml`, `my_arm.md`, and `library_record_example.json` (a trimmed library record).

## Printing accurately

1. Print with **"Actual size" / 100%** scaling. Turn off "Fit to page", "Shrink oversized pages" and similar options.
2. Measure both 100 mm rulers end tick to end tick, and check that a bank card fits the dashed outline.
3. If a ruler is off (for example it measures 99.4 mm), generate the sheet again with `--measured-x 99.4` (and/or `--measured-y`) and print again.
4. As a final check, measure the caliper distances printed on the sheet (spindle centre → null dots). These are the distances that matter for alignment.
5. Use heavy paper or card if you can, and cut the spindle hole cleanly so the sheet sits centred without play.

### Printer resolution: is 600 dpi enough?

**Yes. A 600 × 600 dpi laser printer is enough. 1200 × 1200 dpi isn't necessary.** Print resolution is far from the main limit on accuracy. The printer's overall scale, the paper and your own eye matter much more:

| Source of error | Typical size |
|---|---|
| One dot at 600 dpi | 0.042 mm |
| One dot at 1200 dpi | 0.021 mm |
| Thinnest lines on the sheet (0.25 pt) | 0.09 mm, about 2 dots wide at 600 dpi |
| Printer scale error (paper feed, "shrink to fit", drum or roller wear) | commonly 0.3–1 %, which is 0.4–1.2 mm at null 2 (about 120 mm from the spindle) |
| Paper stretching or shrinking with humidity | about 0.1–0.2 %, so 0.1–0.2 mm over 120 mm |
| Placing a stylus tip on a dot by eye, even with a magnifier | about 0.1–0.2 mm |
| Squaring a cartridge body to the grid by eye | about 0.25–0.5° |

- **Angles:** a 32 mm grid line that's off by one dot is tilted by about 0.08° at 600 dpi, or 0.04° at 1200 dpi. Both are far finer than you can judge by eye.
- **Positions:** the null points come out within a dot or two (0.04–0.08 mm) at 600 dpi. For comparison, Löfgren C's "Exact" and "Perfect" null points differ by about 0.15 mm, and that difference is already treated as negligible.

At 1200 dpi the fine lines look sharper, but the alignment is no more accurate. What actually decides accuracy:

1. **Scale correction** (steps 2–4 above). This matters roughly ten times more than dpi.
2. **Print settings:** best quality, with toner-save or draft mode off, so the thin grid lines print solid.
3. **Paper:** a laser printer on heavier paper or card (160 g/m² or more) is ideal. Inkjet ink can make paper wrinkle and stretch slightly, so let an inkjet print dry flat before measuring.
4. **The spindle hole:** it has to be a snug fit. A hole 0.5 mm oversize lets the whole protractor shift by that much.

**Monochrome laser printers that give good results** (recommended by the project author):

| Printer | Resolution (manufacturer's specification) | Notes |
|---|---|---|
| **HP LaserJet M110w** | up to 600 × 600 dpi (HP FastRes 600) | Small, low-cost current model with Wi-Fi and Apple AirPrint. 2 mm print margins, so the whole sheet prints. |
| **HP LaserJet Pro 400 (M401 series)**, refurbished | up to 1200 × 1200 dpi (HP FastRes 1200 / ProRes 1200) | Discontinued, but widely available refurbished. Sturdy office printer with a straighter paper path for card. |

Whichever printer you use, do the ruler and caliper checks on the first print.

## How to use the protractor

1. **Set P2S first.** The protractor assumes the arm is mounted at the P2S you entered (P2S = tonearm effective length − overhang, from the arm's spec sheet).
2. Cut along both **✂ CUT HERE** lines and cut out the spindle hole. Keep the lower part of the sheet for the scale checks and notes. Put the protractor on the platter over the spindle.
3. **Quick overhang (ballpark):** turn the sheet so the dashed axis line points straight at the arm pivot. Swing the arm in until the stylus is over the axis just beyond the spindle, and slide the cartridge in the headshell slots until the stylus tip sits on the bold **OVERHANG** line. The thin lines on either side are ±1 mm.
4. **Overhang (fine):** lower the stylus onto the arc and swing the arm. Rotate the sheet about the spindle and slide the cartridge in the headshell slots until the stylus follows the arc at both ends (the IG and OG marks).
5. **Offset / zenith:** place the stylus on each null dot. Set the cantilever along the bold tangent line and square the cartridge body to the grid. Repeat at both nulls until both are right without further adjustment.

## The maths

Each sheet carries a short version of this section on the cut-out protractor, under **How this sheet is computed**: the null-point rule for the chosen alignment, then the arm, tracking-error, arc and grid formulas, filled in with that sheet's numbers. The script tries it below and then beside the label by the pivot arrow, at 5.6, 5.2 and 4.8 pt, and keeps the first spot that stays clear of the arc, the grids and all other text. If none is clear, it prints a note and leaves the summary out. In tests it fitted every alignment for P2S 200 to 320 mm, on Letter and A4, for both arm hands.

Null points come from the standard Löfgren / Baerwald / Stevenson analysis. Weighted tracking distortion is proportional to

```
f(r) = 1 − (n1 + n2)/r + n1·n2/r²
```

For every alignment except Löfgren C, the null points depend only on the groove radii and the alignment criterion, not on arm length.

- **Löfgren A:**  `n1,2 = 2·Ri·Ro / ((Ro + Ri) ± (Ro − Ri)/√2)` (Baerwald 1941, Eq. 16e; Jovanovic 2022, Eq. 15; equivalent to Löfgren 1938, Eqs. 40 and 42). The script's arm geometry for these null points equals Löfgren's own offset and overhang formulas (Jovanovic Eqs. 13–14, which are Baerwald's Eqs. 16a and 16b in exact form) exactly.
- **Löfgren A, exact (`lofgren-a-perfect`):**  the same equal-peak rule for the exact weighted error `wte(r) = tan(δ(r)) / r` (Jovanovic Eq. 10), solved by Newton's method from the closed form: `wte(Ri) = −wte(Rm) = wte(Ro)`, where `Rm` is the extreme between the nulls
- **"Löfgren B" (approximate Löfgren C):**  keep `S = n1 + n2` from Löfgren A, then choose `P = n1·n2` to minimise `∫ f(r)² dr` over `[Ri, Ro]`, which gives `P = (S·I₃ − I₂)/I₄`, where `Iₖ = ∫ r⁻ᵏ dr`. This is identical to Jovanovic's Eq. 26.
- **Löfgren C (Jovanovic 2022, Eqs. 27–31, proved by Hickman 2023; Dennes' "Löfgren C"):**  for effective length L, with `Q = R1² + R1R2 + R2²` and `K = 2Q·ln(R2/R1) − 3(R2² − R1²)`:
  ```
  p  = [ (L² + R1R2)(R2 − R1)³ − √( (R2 − R1)⁶(L² + R1R2)² − 4L²R1²R2²K² ) ]
       / [ 4R1R2·Q·ln(R2/R1) − 6R1R2(R2² − R1²) ]
  a² = 3R1R2 [ p(R1 + R2) − R1R2 ] / Q
  nulls = p ∓ √(p² − a²),   offset β = asin(p/L),   overhang = L − √(L² − a²)
  ```
  Because `L² = P2S² + a²` and `a²` depends slightly on `L`, the script repeats the calculation, updating `L` each time, until it stops changing (a few steps).
- **UNI-DIN:**  fixed null points (63.3 / 112.5 mm, or 63.49 / 109.52 mm for `uni-din-alt`), solved exactly like any other pair: `L = √(P2S² + n1·n2)`, overhang `= L − P2S`, offset `β = asin((n1 + n2)/(2L))`. For example, P2S 215 mm gives L 230.97 mm, overhang 15.97 mm and offset 22.37°.
- **Löfgren C "Perfect":**  starting from the closed form, Newton's method minimises `∫ (tan δ(r) / r)² dr` using the exact tracking error δ(r)
- **Stevenson, exact (`stevenson-perfect`):**  `n1 = Ri`, and `n2` is solved by the secant method from the closed form below so that `wte(Ro) = −wte(Rm)` for the exact weighted error (Dennes' "Perfect Stevenson A")
- **Stevenson:**  `n1 = Ri`; `n2` is solved numerically so the distortion at the outer groove equals the peak between the nulls. This is the same as Stevenson's closed form (1966, Eq. 6) `n2 = Ri·Ro / ((2√2 − 2)·Ri + (3 − 2√2)·Ro)`, whose coefficients he printed as 0.8284 and 0.1716. Stevenson's own recommended design (1B) puts the inner zero at 2.375 in (60.33 mm, the RIAA innermost groove) but takes the outer groove at 5.719 in (145.26 mm), which gives 60.33 / 117.00 mm. The 117.42 mm in published Stevenson protractors comes from using 146.05 mm instead. Add `--ro 145.26` to get Stevenson's own values. He also showed that if you give the inner and outer groove limits instead of the inner zero, his method gives exactly Baerwald's Löfgren A null points.

The arm geometry is then solved exactly. With D = P2S:

```
effective length  L      = √(D² + n1·n2)
overhang                 = L − D
offset angle      β      = asin((n1 + n2) / (2L))
tracking error    ε(r)   = asin((r² + n1·n2) / (2rL)) − β
```

These are exact: they follow from the law of cosines in the triangle spindle–pivot–stylus (Jovanovic Eq. 1, with `L − H = D`). Setting ε = 0 at both null points gives `r² − 2rL·sin β + (L² − D²) = 0`, whose two roots are the null points, so `n1 + n2 = 2L·sin β` and `n1·n2 = L² − D²`. Löfgren's distortion shape above follows from his approximation `wte(r) ≈ ((r² + L² − D²)/(2rL) − sin β) / (r·cos β) = f(r) / (2L·cos β)`.

The stylus arc on the sheet is the circle of radius L about the pivot, which is D from the spindle. It crosses the pivot–spindle axis L − D beyond the spindle, on the overhang line. At each null the bold grid line is the groove tangent, because zero tracking error means the cantilever (strictly, the stylus's vertical plane) lies along the tangent (Jovanovic, footnote 1).

The tracking-error table shows `ε / r` in °/cm as its weighted error, as Löfgren's own text does (he takes tan ε ≈ ε). Jovanovic writes it with `tan ε`, as do the "Perfect" solvers here; for the few degrees involved the two differ by less than 0.05 %.

**Groove radii.** The "IEC" pair 60.325 / 146.05 mm, used by Baerwald protractors and by Jovanovic, is the 4¾ in minimum and 11½ in maximum recorded diameter of RIAA Bulletin E4 (1963) and NAB (1964); IEC 98 (1958) had the same outer value. Later editions of IEC 60098 (1964, 1987, and the current 2020 edition 4.0) give a maximum recorded diameter of 292.6 mm (radius 146.3 mm) and no innermost radius. DIN 45547 (1981) gives the 57.5 mm inner radius; the 146.05 mm outer radius in the "DIN" pair is the protractor makers' convention. The script keeps the conventional pairs so that its null points match every published protractor. To design for the IEC 60098 outer radius, add `--ro 146.3`: Löfgren A then moves to 66.01 / 121.04 mm.

## Sources

Every formula in the script was checked against the sources below. "Read" means read in full for this check; the others are cited from the records or summaries named.

**Primary papers**

1. E. Löfgren, "Über die nichtlineare Verzerrung bei der Wiedergabe von Schallplatten infolge Winkelabweichungen des Abtastorgans", *Akustische Zeitschrift*, vol. 3, pp. 350–362 (November 1938). Read in full in the original German, from a scan supplied by cport101. The English translation by K. Rampelmann, "On the Non-Linear Distortion in the Reproduction of Phonograph Records Caused by Angular Deviation of the Pickup Needle" (2008), agrees with it on the criteria. Its equations didn't survive text extraction, so the equations were checked against the original only. Löfgren's Eq. 2 is the script's exact tracking-error relation, and Eq. 33 is the approximate weighted error behind `f(r)` (with Löfgren's `R` = L, `D` = P2S, `g` = overhang and `p` = L·sin β). For least peak distortion, his Eqs. 39–42 give `a² = 8(r1r2)² / (4r1r2 + (r1 + r2)²)` and `p = 4r1r2(r1 + r2) / (4r1r2 + (r1 + r2)²)`. These are exactly the script's Löfgren A null points, since `n1,2 = p ∓ √(p² − a²)`. Löfgren already had them in 1938; Baerwald later wrote the null radii out explicitly. For least RMS distortion, his Eq. 48 gives the best `a²` for a chosen `p` (Dennes' Löfgren B), which is the `a²` formula Jovanovic and the script use for Löfgren C. `--self-test` checks Eqs. 39–42 and 48, his table of P2S and overhang for arm lengths of 20 to 27 cm (groove radii 5.0 and 14.5 cm), and the constants 6.89 and 3.72 cm in his Eq. 49a. One printed value disagrees with his own formula. He gives p = 8.5 cm for those radii, but Eq. 42 gives 8.44 cm, and his a² = 62.8 cm² is 62.74 by Eq. 40. His table agrees with either value, so this looks like rounding. Note that Löfgren's own points A, B and C in his Abb. 4 are not Dennes' names: his A is the least *unweighted* error angle (his section 3), his B is least peak distortion (Dennes' Löfgren A) and his C is least RMS distortion (Dennes' Löfgren C).
2. H. G. Baerwald, "Analytic Treatment of Tracking Error and Notes on Optimal Pick-Up Design", *J. Soc. Motion Picture Eng.*, vol. 37, no. 12, pp. 591–622 (December 1941), [doi:10.5594/J09947](https://doi.org/10.5594/J09947). Read in full, from a scan supplied by cport101. Baerwald weights the tracking error by the inverse of the groove radius (his Eq. 11), uses Löfgren's small-angle approximation (Eq. 10), and chooses Tchebychev's minimax criterion, equal and alternating peaks at the inner groove, between the nulls and at the outer groove, which he prefers to "the minimal mean square suggested by Löfgren". His Eq. 13 is the script's exact tracking-error formula (his `d` is the underhang, so P2S = L + d). His Eq. 16e gives the null radii, 16a the offset and 16b the overhang. The script's formula is 16e rearranged. `--self-test` checks 16e and reproduces his worked examples: for an 8 in arm and grooves from 2 to 6 in (Fig. 9, curve VI), sin(offset) = 3/7, inner-null ratio x0 = 3/8 and peak weighted error 0.0343 rad; for a 12 in arm at 78 rpm (grooves 2 to 8 in, p. 620), offset 19° and overhang 0.532 in. His 33⅓ rpm figure for the same arm (grooves 3.5 to 8 in) prints the overhang as 1.023 in, but Eq. 16b gives 1.122 in (the approximate form gives 1.070 in), and the 26° offset he prints for it is correct. So 1.023 looks like a misprint. It doesn't affect the script, which takes only the null-point formula from him.
3. J. K. Stevenson, "Pickup Arm Design", *Wireless World*, part 1 May 1966, pp. 214–218, and part 2 June 1966, p. 314 onwards ([May issue](https://www.worldradiohistory.com/UK/Wireless-World/60s/Wireless-World-1966-05.pdf), [June issue](https://worldradiohistory.com/UK/Wireless-World/60s/Wireless-World-1966-06.pdf)). Read in full. Stevenson weights the error by 1/x as Löfgren does (citing Baerwald), puts the inner zero at a chosen radius x0 and makes the distortion at the outer groove x2 equal the peak between the zeros. His Eq. 6 gives the outer zero as x0·x2 / (0.8284·x0 + 0.1716·x2). The script reproduces every design in his Table 2.
4. V. M. Jovanovic, "New Analytical Results for Löfgren C Tonearm Alignment", *J. Audio Eng. Soc.*, vol. 70, no. 3, pp. 199–207 (March 2022), [doi:10.17743/jaes.2021.0061](https://doi.org/10.17743/jaes.2021.0061). Read in full. Source of Eqs. 1, 10–15 and 26–31 and of Tables 1–3, all of which `--self-test` checks.

**Analyses and reference values**

5. G. F. Dennes, "An Analysis of Six Major Articles on Tonearm Alignment Optimisation and a Summary of Optimum Design Equations" (revision of 24 June 2026), with his Excel "Tonearm Alignment Workbook", [Vinyl Engine](https://www.vinylengine.com/turntable_forum/viewtopic.php?f=46&t=4854). Read for this check: section S1 (the four strategies, their formulas and worked examples, and how RMS distortion is computed) and the references; the workbook's values were read as data, without running its macros. Origin of the names Löfgren A, B and C and Stevenson A, and of the numerical "Perfect" method used by `lofgren-a-perfect`, `lofgren-c-perfect` and `stevenson-perfect`. His formulas are the ones the script uses: Baerwald's null radii, Jovanovic's linear offset with Löfgren's Eq. 48 for Löfgren C, and Stevenson's Ra² for Stevenson A. His weighted error is `tan(δ)/r` and his RMS distortion is the plain average of its square over the groove radius, as in the script's Löfgren C "Perfect" solver. `--self-test` reproduces his six worked examples for L = 250 mm.
6. A. P. Hickman, "Analysis of Löfgren's Tonearm Optimization", *J. Audio Eng. Soc.*, vol. 71, no. 1/2, pp. 53–61 (January/February 2023), [doi:10.17743/jaes.2022.0062/](https://doi.org/10.17743/jaes.2022.0062/) (the DOI is registered with a trailing slash). Read in full, from a copy supplied by cport101. Hickman derives Löfgren A and C from Löfgren's approximation and proves Jovanovic's Löfgren C formula. His Eqs. 4, 8 and 17–18 are the script's tracking-error, null-radius and arm relations; his Eqs. 25–26 (Löfgren A) and 32 (Baerwald's null radii) give the script's Löfgren A null points; his Eq. 39 is the script's `a²` for Löfgren B and C; and his Eq. 56, a rearrangement of Jovanovic's formula that is more stable for long arms, gives the same offset as the script's to 1e-12 mm. `--self-test` reproduces both columns of his Table 1 (Löfgren C by formula and by numerical optimisation, L = 20 to 100 cm) to the six decimals he prints, which matches the script's `lofgren-c` and `lofgren-c-perfect`. His distortion column (Eq. 64, 1 kHz with RIAA factor) also agrees to within 0.000001 %. He also confirms Dennes' values: at L = 25 cm, his numerical Löfgren C distortion of 0.258393 % is Dennes' figure.
7. B. Kearns, "Equations for Tonearm Alignment (revised)", Vinyl Asylum (25 January 2010), [audioasylum.com](https://www.audioasylum.com/messages/vinyl/883473/equations-for-tonearm-alignment-revised). Null points for Löfgren A, "Löfgren B" and Stevenson on both groove-radius pairs.
8. K. Rampelmann, "Tonarmgeometrie" (Den Haag, May 2015), [PDF](https://aaanalog.de/s/Tonarmgeometrie-5_2015.pdf). IEC radii (citing IEC 98-1958), the DIN 57.5 mm inner radius, and the Löfgren A and B null points.
9. K. Howard, "Arc Angles: Optimizing Tonearm Geometry", *Stereophile* (2010), [stereophile.com](https://www.stereophile.com/reference/arc_angles_optimizing_tonearm_geometry/index.html). The citations for Löfgren, Baerwald and Stevenson, and the IEC 60098 (1987) groove limits.

**Standards** (groove radii)

10. RIAA Bulletin E4, *Dimensional Standards for Disc Phonograph Records* (1963): 4¾ in minimum and 11½ in maximum recorded diameter for 12 in LPs, as reproduced at [aardvarkmastering.com](https://www.aardvarkmastering.com/riaa.htm).
11. IEC 60098:2020 (edition 4.0), *Analogue audio disk records and reproducing equipment*, which replaces the 1987 third edition: clause 6.5, maximum recorded diameter 292.6 mm for types 3033 and 3045 ([preview](https://cdn.standards.iteh.ai/samples/102878/48fd576a16734fb2ab5d1d7b478dee94/IEC-60098-2020.pdf)).
12. DIN 45547 (1981), stereo disc records: inner radius 57.5 mm. A comparison of the RIAA, NAB, IEC, DIN and JIS limits is at [Note on Record Specifications](http://www7a.biglobe.ne.jp/~yosh/recspecs.htm).

**UNI-DIN**

13. D. D. Brakemeier, "UNI-DIN – a new approach", Acoustical Systems (2016), [acoustical-systems.de](https://www.acoustical-systems.de/as-alignment-tools/smartractor/uni-din-a-new-approach/). The designer says the curve was "first designed – then calculated" and gives no formula or null-point values. The values the script uses (63.3 / 112.5 mm, alternative 63.49 / 109.52 mm) are the ones in circulation among protractor makers, so they can't be checked against a primary source.

### What the check found

| Item | Result |
|---|---|
| Tracking error, effective length, overhang, offset (law of cosines) | Matches Jovanovic Eq. 1 exactly |
| Löfgren A null points | Match Löfgren's own Eqs. 40 and 42 (1938), Baerwald's Eq. 16e (1941) and Jovanovic Eq. 15 exactly. Löfgren's P2S and overhang table is reproduced. Baerwald's worked examples are reproduced |
| Baerwald (1941) printed values | One apparent misprint: overhang 1.023 in for his 12 in arm at 33⅓ rpm, where his Eq. 16b gives 1.122 in. Nothing in the script depends on it |
| Löfgren A offset and overhang for a given L | Match Löfgren's formulas (Jovanovic Eqs. 13–14) exactly |
| "Löfgren B" null points | Match Jovanovic Eq. 26 exactly (it is an approximate Löfgren C, as the script already said) |
| Löfgren C, "Exact" and "Perfect" | Match Jovanovic Eqs. 27–31 and Tables 1 and 3, Hickman's Eq. 56 (his proof of Jovanovic's formula) and both columns of Hickman's Table 1 |
| Stevenson | Matches the published IEC and DIN null points and Stevenson's own Table 2. His recommended design used a 145.26 mm outer groove (null points 60.33 / 117.00 mm); published protractors use 146.05 mm (60.33 / 117.42 mm). Now explained in the docs |
| Stylus arc, overhang line, null grids | Follow from the definitions above; no source disagrees |
| Dennes (2026) worked examples and workbook | All six L = 250 mm examples reproduced to 0.00001 mm: Löfgren A, Perfect Löfgren A, Löfgren C, Perfect Löfgren C, Stevenson A and Perfect Stevenson A. The formulas match his |
| Stevenson for the exact error | **New:** `stevenson-perfect` adds Dennes' "Perfect Stevenson A". The outer null moves out by 0.11–0.25 mm; overhang and offset change by 0.01–0.04 |
| Dennes' true Löfgren B (fixed offset) | Not implemented: it takes the offset angle as input, not P2S. The README already said so |
| Löfgren A for the exact error | **New:** Baerwald's formula is an approximation, so `lofgren-a-perfect` adds the exact optimum (differences of 0.006–0.02 mm in overhang) |
| "IEC" groove radii | **Corrected in the docs:** 60.325 / 146.05 mm come from RIAA (1963) and NAB (1964), not the current IEC 60098, which gives an outer radius of 146.3 mm. The values are unchanged |
| Löfgren (1938) title and printed values | **Corrected:** the title ends "Winkelabweichungen des Abtastorgans" (the README had "Winkelabweichung der Abtastnadel"). His p = 8.5 cm is 8.44 by his own Eq. 42, apparently rounded. Nothing in the script depends on it |
| Baerwald's name | **Corrected:** H. G. Baerwald, not "Bernhard" |

## For developers: how the code is organised

`arc_protractor.py` is one self-contained file. Its header contains a **pseudo-code summary of the program flow**, the geometry formulas and the coordinate conventions. Every function and class has a docstring, and the code uses type hints throughout.

| Section | What it does |
|---|---|
| Constants | Groove standards, paper sizes, line weights, layout positions |
| Data structures | `Alignment` (name + null radii), `ArmGeometry` (P2S, L, overhang, offset), `ErrorRow` |
| Null-point solvers | `nulls_lofgren_a`, `nulls_lofgren_a_perfect` (exact minimax), `nulls_lofgren_b`, `nulls_stevenson`, `nulls_stevenson_perfect` (exact Stevenson), `solve_nulls`; UNI-DIN constants `UNI_DIN_NULLS`, `UNI_DIN_ALT_NULLS` |
| Löfgren C | `lofgren_c_exact` (Eqs. 27–28), `lofgren_c_perfect` (numerical), `nulls_from_offset` (Eq. 31), `nulls_lofgren_c` (solves L from P2S) |
| Exact arm geometry | `arm_geometry` / `solve_arm`, `tracking_error_deg`, `stylus_xy`, `tracking_error_table` |
| Drawing surface | `Sheet`: a page with millimetre coordinates and per-axis printer calibration |
| Drawing functions | `draw_spindle`, `draw_overhang_gauge`, `draw_stylus_arc`, `draw_null_grids`, `draw_cut_lines`, `draw_maths` (the printed maths summary; text per alignment in `NULL_RULES`), rulers, card, tables, watermark … |
| Orchestration | `build()`: solve → report → draw → save |
| Self-test | `run_self_test()`: published null points, Jovanovic Eqs. 13–15 and 26 and Tables 1 and 3, the exact Löfgren A optimum, Dennes' six worked examples, the UNI-DIN worked example and its Löfgren A equivalents, zero error at the nulls, arc/overhang consistency, P2S = L − overhang, the printed maths summary fitting on both papers and arm hands, and config files (library mapping, jobs and precedence, Markdown blocks, write-config round trips, rejected bad input) |
| Configuration files | `load_config` (JSON, TOML, Markdown), `settings_from_library` (library records), `resolve_settings` (precedence and jobs), `write_config`, `print_manual_check` |
| Command line | `build_parser`, `parse_args`, `validate_args`, `main` (returns an exit code) |

Before submitting a change, run `python arc_protractor.py --self-test`. All checks should pass.

## Disclaimer

Check your printed protractor before you use it. Accuracy depends on your printer, your paper, how cleanly you cut the spindle hole and how accurately you know your P2S. The software comes with no warranty (see the license).

## Attribution and project history

- **Idea, requirements, direction and testing:** [cport101](https://github.com/cport101). The project grew out of a vinyl playback measurement and setup workbench, where a protractor that prints accurately for any P2S and alignment was needed.
- **Code and documentation (generator / author):** **Claude**, a large language model by [Anthropic](https://www.anthropic.com), via claude.ai. Claude wrote the script, the geometry solvers and this README from cport101's specification and feedback.
- **Alignment theory:** Erik Löfgren (1938), H. G. Baerwald (1941), J. K. Stevenson (1966), Graeme Dennes (alignment naming, the "Perfect" numerical method and the worked examples the self-test reproduces), A. Peet Hickman (2023), and Vladan M. Jovanovic, "New Analytical Results for Löfgren C Tonearm Alignment", *J. Audio Eng. Soc.*, vol. 70, no. 3, pp. 199–207 (2022), [doi:10.17743/jaes.2021.0061](https://doi.org/10.17743/jaes.2021.0061) (Löfgren C formulas), and Dietrich Brakemeier, Acoustical Systems (UNI-DIN).
- **UNI-DIN feature:** requested by cport101, who supplied the formulas and worked example; implemented by Claude.
- **Löfgren C feature:** requested by cport101, implemented by Claude from Jovanovic's paper.

See [CHANGELOG.md](CHANGELOG.md) for the version history.

## License

Copyright © 2026 cport101.

This program is free software: you can redistribute it and/or modify it under the terms of the **GNU General Public License, version 3 or (at your option) any later version**. See [LICENSE](LICENSE) for the full text.

## Get the project from GitHub

### First-time installation

```bash
git clone https://github.com/cport101/phono-arc-protractor.git
cd phono-arc-protractor
python -m pip install -r requirements.txt
python arc_protractor.py --p2s <your P2S in mm> --alignment lofgren-a
```

### Pull the latest version

```bash
cd phono-arc-protractor
git pull
```
