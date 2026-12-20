# D750 without firmware: the levers not yet exploited

Research from October 2026, at Thomas's request ("with the settings we have, we should be able to go further"). The D750 remains a production camera: nothing here touches the firmware. **Framework set by Thomas**: the greatest fidelity to the target straight from the camera's JPEG, to do without Lightroom; everything done after the shot (Retouch menu) is ruled out; reference developer for black and white: DD-X.

Success criterion adopted: **median ΔE2000 under 2 and 90th percentile under 4** against the target. A difference of 1 is visible side by side, 2 to 3 goes unnoticed on an image viewed alone, beyond 5 it jumps out (usual orders of magnitude, to be taken as benchmarks). Extends [kodachrome-fp4-donnees.md](kodachrome-fp4-donnees.md) and perspectives-d200-xt4-d750.md §3.

Status conventions: **verified** (read in a cited source), **hypothesis**, **calculation** (figure produced here from verified sources and named hypotheses).

Main source for the functions: *Nikon D750 User's Manual* (English, 537 pp., copy read: https://manuals.coolblue.de/04/nikon-d750.pdf, SHA-256 661d20c6…5019). The page numbers cited are those of the printed manual.

## In brief

| Lever | What it brings | Status | What remains |
|---|---|---|---|
| **Custom curve calculated on the real Standard base** (§6) | Classic Chrome: from 6.0 (raw Standard) to **2.2** median ΔE with the curve alone; Kodachrome 64: from 15.7 to 6.0 | calculation on a real D750 (Imaging Resource chart) | Test Picture Controls ready: [`recettes/d750-v0/`](../recettes/d750-v0/) |
| **White balance shifted as a colour matrix** | Kodachrome 64: 3 to 5 steps towards B (≈ +15 to +25 mired) bring the difference from 5.3 to **3.1** on the real Standard base (from 4.9 to 3.8 on substitute sensors). Classic Chrome and Classic Neg: small or zero gain on the real base | calculation | judge by eye, then measure |
| **Curve application mode** (luminance only or each R, G, B channel) | decisive depending on the target (Classic Chrome: 2.3 against 4.0 on substitute sensors); on the real Standard base, the "per channel" model fits the JPEG better (2.6 against 2.7 in median, 4.8 against 5.4 at the 90th percentile) | indication (§6), not a proof | confirmed by the v0 tests |
| **Quarter-step settings** | saturation, hue, contrast, etc. adjustable in 0.25 steps with the sub-selector: 4 times finer than whole steps | verified (manual pp. 167, 170) | check that the NP2s written by `picture_control.py` keep the quarters |
| Retouch menu (R, G, B intensifiers, NEF processing, NEF overlay, filters) | exists (verified, pp. 400 to 417) | **ruled out by Thomas**: after the shot, one may as well go through Lightroom | nothing |
| **HDR JPEG (two shots)** | highlight latitude like a negative | function: verified (p. 177); no NEF, still subject | test |
| **Highlight-weighted metering** + curve set accordingly | expose "for the highlights" like a negative, then lift with the curve | verified (p. 139, G, E and D lenses); setting: calculation to be done | an exposure series |
| **Adobe RGB space** | recovers part of the 12% of Kodachrome colours outside sRGB | function: verified (p. 314); gain: hypothesis | colour management to follow at export |
| Optional "D2X Mode" Picture Controls | none | **closed**: reserved for the D3, D3X, D300 and D700 (Picture Control Utility 2 help) | nothing |
| Separate R, G, B curves | none | **closed**: a single curve (PCU2 help, NCP format) | nothing |
| Creative Picture Control (20 renderings) | none | **closed**: D780, D6 and Z cameras only (PCU2 help) | nothing |

Opinion: the most profitable route is now **the v0 test Picture Controls** ([`recettes/d750-v0/`](../recettes/d750-v0/)): they are calculated on the Standard base of a real D750, and the NEF + JPEG pairs Thomas will take with them will settle at once the acceptance of the NCP files, the curve mode and the Kodachrome WB. For Classic Chrome, the target is almost reached in median; the 90th percentile (6.3) remains, due to the blues and cyans that Standard pushes towards violet.

## 1. White balance as a colour matrix

**Principle** (hypothesis consistent with a camera's processing chain): WB is a per-channel gain applied to the sensor signal, *before* the sensor → sRGB matrix. If these gains are deliberately shifted, one does not merely add a cast: the matrix turns this shift into a hue deformation that differs by colour. It is the only "matrix" one can touch without firmware.

**Calculation** ([`outils/d750_leviers.py`](../outils/d750_leviers.py), results in [`donnees-films/d750-leviers-wb.json`](donnees-films/d750-leviers-wb.json)): 600 natural spectra + ColorChecker, daylight; substitute sensors Nikon D3X, D700 and D5100 (camspec basis; no published data for the D750); camera matrix approximated by fitting; target = Kodachrome (spectral model, §2 of *kodachrome-fp4*) or official Fujifilm LUTs. For each target: the target's neutral curve, then global saturation and hue, then the WB shift. Median ΔE2000 difference (90th percentile).

| Target | Curve alone | + saturation, hue | + shifted WB | Optimal WB (D750 steps) | Saturation | Status |
|---|---|---|---|---|---|---|
| Kodachrome 64, luminance curve | 5.3 to 5.5 | 4.9 to 5.0 | **3.8 (7.5 to 7.8)** | **B 4 to 5**, G-M ≈ 0 | ≈ 0.8 | calculation |
| Kodachrome 64, per-channel curve | 6.2 to 6.4 | 4.4 to 4.5 | **3.1 to 3.3 (7.2 to 7.6)** | **B 5 to 6**, G-M ≈ 0 | ≈ 0.7 | calculation |
| Kodachrome 25 | 5.2 to 6.5 | 3.8 to 4.5 | 2.9 to 3.8 | B 2.5 to 3, G ½ | 0.6 to 0.8 | calculation |
| Kodachrome 200 | 5.6 to 6.8 | 4.3 to 4.9 | 3.2 to 3.6 | B 4.5 to 5.5, G ½ | 0.6 to 0.8 | calculation |
| Classic Chrome, luminance curve | 5.3 | 3.9 to 4.0 | 3.8 to 3.9 | A 1 to 1.5 (useless) | ≈ 0.7 | calculation |
| Classic Chrome, per-channel curve | 2.9 to 3.0 | **2.3** | 2.1 to 2.2 | ≈ 0 | ≈ 0.9 | calculation |
| Classic Neg, luminance curve | 7.0 to 7.3 | 6.1 to 6.3 | 5.4 to 5.5 | A 3 to 4, G-M ≈ +½ | ≈ 0.7 | calculation |
| Classic Neg, per-channel curve | 6.4 to 6.6 | 5.1 | 4.7 to 4.9 | A 3, G-M ≈ +½ | ≈ 0.8 | calculation |

Ranges: the three sensors. The Kodachrome result is stable from one sensor to another (B 4 to 6): it is an effect of the target, not of the sensor.

Reading:
- **Kodachrome: the cold WB is the strongest lever found.** It reproduces both the cold cast of the mid-tones predicted by the datasheet and part of the hue drifts (yellows and greens towards cyan). On the camera: daylight WB with fine adjustment **B5**, or WB in Kelvin set towards 4,800 K in full sun. It only travels with U1 or U2; otherwise, it is set by hand. Caveat: the target is a model, and the Kodak Q-60K3 chart shows rather green highlights, not blue ones (*kodachrome-fp4* §2.4). **To be validated by eye before adopting it.**
- **The optimal saturation is below 1 everywhere.** For Kodachrome, that comes from the model (without inter-layer effects, it underestimates saturation: figure not reliable). For the Fujis, it is the LUT itself: Classic Chrome and Classic Neg are really desaturated.
- **Classic Neg wants a warm WB** (A 3) with a hue rotated by +6 to +12° (Nikon "positive" direction: reds towards orange, greens towards blue, blues towards purple; D800 manual, hypothesis for the D750). **Not confirmed on the real Standard base** (§6): the gain there is small and unstable.
- **Classic Chrome does not need the WB**, but depends strongly on the curve mode (§2).
- Optimal hue with WB: between −3 and +3° for Kodachrome, so Hue slider at 0.

## 2. The custom curve's application mode

The Picture Control Utility 2 help says the custom curve is a single input-output curve, "calculated in 16 bits" (255 treated as 65,535). Verified (pages "About Custom Curve" and "About Level Adjustment", nikonimglib.com/npcu/onlinehelp/en/pc010000.html and pc009000.html). Useful consequence: lifting the shadows with the curve does not create steps in the gradients because of the curve itself (reasonable hypothesis; sensor noise remains).

What the help does not say: **does the curve act on luminance alone, or on each R, G, B channel?** An S curve applied channel by channel also increases saturation and shifts some hues; applied on luminance, it leaves the colours almost intact. The calculation in §1 shows that it changes everything for Classic Chrome (2.3 against 4.0 ΔE). It is the first test to make (§5, test 1).

## 3. What the camera offers and we do not use

All verified in the D750 manual; the effects are to be measured.

- **Quarter step** (pp. 167, 170): each Picture Control setting (including the saturation of the monochrome toning) can be adjusted in 0.25 steps with the sub-selector. The NP2 format stores fractional values (`picture_control.py`: value = (v − 0x80) × step / 16).
- **Monochrome toning** (pp. 169 and 170): B&W tint with saturation adjustable to the quarter. A lead for imitating a warm baryta paper under HP5 or Tri-X, at the lowest level. Effect on b\*: to be measured.
- **Retouch menu** (pp. 400 to 417): copies created in the camera from an already-taken photo. **Ruled out by Thomas** (after the shot, one may as well go through Lightroom); kept here for the record.
  - Filter effects: skylight, warm filter, **red, green or blue intensifier**, stars, **soft focus**. The intensifiers are the camera's only per-hue saturation; soft focus, a lead for the highlight halo.
  - Colour balance (green, blue, amber, magenta), with R, G, B histograms.
  - **Overlay** of two NEFs with a gain of 0.1 to 2.0 each: a sharp shot + a defocused shot at low gain = film-type halo (hypothesis, tripod test).
  - **NEF processing**: redo the JPEG of a NEF in the camera with another Picture Control, another WB, another exposure. One thus chooses the film afterwards, without a computer.
  - Monochrome: B&W, sepia or cyanotype copies.
- **Multiple exposure** (pp. 216 to 220): 2 to 10 shots, automatic gain (1/n) or not. The D750 does not have the "lighten" or "darken" modes of recent cameras. Verified.
- **HDR** (p. 177): two shots combined into a JPEG, adjustable strength, no NEF, no flash. A lead for negative latitude in the highlights (Portra portrait, Classic Neg); to be judged on still subjects.
- **Highlight-weighted metering** (p. 139, G, E and D lenses): the exposure protects the highlights; the custom curve then lifts the mid-tones. It is exactly the logic of a negative. The curve will have to be set to the exposure shift this mode produces: to be measured (test 3).
- **Adobe RGB** (p. 314): a wider gamut than sRGB for Kodachrome's saturated colours, provided the display chain handles the profile.

What is closed (verified):
- **D2X Mode** (three optional Nikon colour renderings): usable only on the D3, D3X, D300 and D700 (PCU2 help, "Importing Custom Picture Control").
- **Creative Picture Control**: D780, D6 and Z cameras (PCU2 help, "What You Can Do").
- **Separate R, G, B curves**: do not exist in PCU2 or in the NCP format.

## 4. Tri-X in DD-X (or in Rodinal)

Developers used by the author for Tri-X: Ilfotec DD-X, and Rodinal in the past.

Data: Kodak does not publish a Tri-X curve in DD-X or Rodinal; Ilford does not publish Tri-X in its DD-X datasheet. Verified. Ilford's liquid developers datasheet (June 2010, MACO copy, https://www.macodirect.de/media/pdf/bc/c9/ce/ILC20_datenblatt_e.pdf) states that its times aim at a "normal" contrast, "typically around a G-bar of 0.62". In DD-X 1+4 at 20 °C: HP5 at EI 400 9 min, FP4+ at EI 125 10 min. Verified.

**Thomas's choice: DD-X.** Target proposed for Tri-X in DD-X (and in Rodinal) at their recommended times: the Kodak curve interpolated to the **mean gradient 0.62** (between D-76 8 and 10 min, or between T-MAX 7 and 9 min: both give the same result to within 0.5/255). Hypothesis: at the recommended time, these developers aim at the same contrast. Rodinal additionally gives more pronounced grain and more edge effect, which the curve does not carry. 8-bit output per stop around grey (calculation; [`donnees-films/hp5-trix-cibles.json`](donnees-films/hp5-trix-cibles.json), `trix_g062_d76`):

| | −3 EV | −2 EV | −1 EV | 0 | +1 EV | +2 EV |
|---|---|---|---|---|---|---|
| **Tri-X, DD-X or Rodinal (gradient 0.62)** | 13 | 28 | 59 | 117 | 185 | 228 |
| Tri-X T-MAX 6 min (current project target) | 20 | 36 | 67 | 118 | 178 | 221 |
| HP5, datasheet (Ilfotec HC; DD-X aimed at the same contrast) | 14 | 27 | 57 | 117 | 183 | 226 |

Reading: at "Ilford normal" development, Tri-X is a little more contrasty than the project's current target (T-MAX 6 min, gradient 0.54) and almost identical to HP5. For HP5 in DD-X, the datasheet curve remains the right target (same contrast aimed at).

## 5. Protocol: four tests that unlock everything

All in NEF + JPEG fine, tripod, same colourful scene (ColorChecker if available, otherwise a scene with red, yellow, green, sky, skin, neutrals), active D-Lighting off.

1. **Curve mode** (the most important): Neutral Picture Control, linear custom curve, then the same with a strong S curve (for example 64 → 40, 192 → 216). If the saturated colours gain chroma with the S curve, the curve acts channel by channel; if they keep their chroma at equal luminance, it acts on luminance. Measurement on the JPEGs (ΔC\* per range). This test fixes the calculation method for the nine profiles.
2. **Hue slider and Saturation slider**: Neutral, hue −3, 0, +3 (then ±1), saturation −3, 0, +3. Measurement: rotation in CIELAB degrees per step, uniform or not across hues.
3. **Kodachrome WB**: same scene in daylight, daylight WB with A-B fine adjustment at 0, B3 and B5, with the Kodachrome Picture Control. Judgement by eye first, then measurement of the neutrals. In parallel, highlight-weighted metering against matrix, to learn the exposure shift to build into the curve.
4. **Monochrome toning** (for a warm paper under HP5 or Tri-X): sepia toning at the lowest level, in quarter steps. Measurement of the b\* obtained.

The v0 tests ([`recettes/d750-v0/README.md`](../recettes/d750-v0/README.md)) cover tests 1 and 3 with real profiles.

## 6. The Standard base measured on a real D750

Data: Imaging Resource chart photographed with a D750 on 24/09/2014 (ColorChecker 24 + ColorChecker SG 140 patches + grey scale), in NEF and JPEG, original Standard Picture Control, active D-Lighting off, measured WB, ISO 100 (EXIF read on the Imaging Resource page). Verified. Files: https://old.imaging-resource.com/PRODS/nikon-d750/FULLRES/D750hVFAI00100.JPG and `.NEF` (not copied). Measurements: [`donnees-films/d750-standard-ir.json`](donnees-films/d750-standard-ir.json); tool: [`outils/d750_standard.py`](../outils/d750_standard.py).

**Standard's curve** (grey of the chart): 18% grey → 121/255, chart white (Y 0.91) → 242, Y 0.065 → 56, Y 0.02 → 28. Verified (measurement).

**Standard's rendering against the chart** (same white luminance, hue in CIELAB degrees, calculation):

| Sector | red | orange, skin | yellow | yellow-green | green | cyan-green | cyan | blue | violet | magenta |
|---|---|---|---|---|---|---|---|---|---|---|
| Hue | +5.6° | +0.3° | +3.3° | −0.5° | −4.8° | +14.6° | +24.7° | +12.9° | −1.3° | +2.1° |
| Chroma | ×1.00 | ×1.01 | ×0.90 | ×0.96 | ×0.89 | ×0.69 | ×0.89 | ×1.31 | ×1.22 | ×1.01 |

Standard pushes reds towards orange, cyans towards blue and saturates blues. This agrees with Imaging Resource's description ("reds shifted slightly toward orange, cyan toward blue"). Standard's median difference from the chart: 4.8 ΔE.

**Base curve mode**: a free matrix followed by the same curve on R, G, B reproduces the JPEG to 2.56 median ΔE (4.83 at the 90th percentile, 8.0 max); followed by a curve on luminance alone, to 2.68 (5.41; 9.1). Indication in favour of "per channel", not a proof. Calculation.

**Best Picture Control on the Standard base** (custom curve calculated = target ∘ Standard⁻¹, applied per channel; saturation and hue modelled in CIELAB; WB simulated by the base model):

| Target | Patches | Raw Standard | Curve alone | + saturation, hue | + WB | WB |
|---|---|---|---|---|---|---|
| Classic Chrome | 164 | 6.0 (8.0) | **2.2 (6.3)** | 1.9 (6.5) | 1.6 (6.1) | ≈ 0 |
| Classic Neg | 164 | 5.4 (10.9) | 4.6 (10.9) | 4.2 (10.1) | 4.2 to 4.6 | A 0 to 3, unstable |
| Kodachrome 64 | 24 | 15.7 (21.5) | 6.0 (11.0) | 5.3 (11.4) | **3.1 (6.3)** | B 3 approx. |

Median (90th percentile), ΔE2000; calculation. The black and white targets (Tri-X DD-X, HP5, FP4) have only their curve: the Monochrome base is assumed to have Standard's curve (not measured).

Reading: with the curve alone, Classic Chrome meets the criterion in median but not at the 90th percentile (Standard's blues and cyans remain too violet and too saturated: a negative Hue slider or the Neutral base might help, to be measured). Kodachrome needs the shifted WB to get under 3.5. Classic Neg remains far (4.2): its palette demands per-hue corrections that the Standard base does not give; another base is to be tried.

## What remains uncertain

- The D750's real colour chain (sensitivities, matrix, per-base processing): substitute sensors here. The order of magnitude and direction of the results hold across three sensors; the exact values do not.
- The Kodachrome target is a model without inter-layer effects: the B5 WB and the optimal saturation are to be validated by eye.
- The Hue slider is modelled as a uniform CIELAB rotation: to be verified (test 2).
- The real effect of the toning, undocumented by Nikon: to be measured (test 4).
- The other bases (Neutral, Flat, Portrait, Landscape, Vivid, Monochrome) are not measured: v0 rests only on Standard. A possible shortcut without shooting: open Imaging Resource's NEF in NX Studio, export it with each base and each step, and first check that NX Studio gives back the camera's JPEG in Standard (hypothesis: same processing).
