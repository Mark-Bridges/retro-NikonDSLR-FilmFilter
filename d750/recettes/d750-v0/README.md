# D750: trial Picture Controls v0 (camera JPEG)

Aim: the greatest possible fidelity to the target **straight from the camera JPEG**, without Lightroom. These six files are a first calculated version, not yet validated on the camera: they serve first to check that the D750 accepts our NCPs and that the curve acts as expected.

Calculation: [`outils/d750_standard.py`](../../outils/d750_standard.py), on the Standard base of a real D750 measured on the Imaging Resource chart (NEF + JPEG, ColorChecker 24 + SG 140 patches; data in [`recherche/donnees-films/d750-standard-ir.json`](../../recherche/donnees-films/d750-standard-ir.json)). Explanations: [`recherche/d750-leviers-reglages.md`](../../recherche/d750-leviers-reglages.md) §6.

| File | Name in the camera | Base | Target | Predicted gap (median ΔE2000 on the chart) | Additional setting to make |
|---|---|---|---|---|---|
| PICCON41.NCP | CHROME V0 | Standard | Fujifilm Classic Chrome (official LUT) | 2.2 (raw Standard: 6.0) | nothing |
| PICCON42.NCP | CLASSIC NEG V0 | Standard | Fujifilm Classic Neg. (official LUT) | 4.6 (raw Standard: 5.4) | nothing |
| PICCON43.NCP | KODACHROME V0 | Standard | Kodachrome 64 (spectral model from the Kodak data sheet) | 6.0; **3.1 with the WB** | **daylight WB, fine adjustment B3 to B5** (by hand, or in U1/U2) |
| PICCON44.NCP | TRI-X DDX V0 | Monochrome, filter none | Tri-X, DD-X at normal contrast (slope 0.62), grade 2 print | curve only | fixed WB around 8,000 K (*perspectives* report §3.3) |
| PICCON45.NCP | HP5 DDX V0 | Monochrome, filter none | HP5, Ilford curve (same contrast as DD-X) | curve only | fixed WB 10,000 K |
| PICCON46.NCP | FP4 DDX V0 | Monochrome, filter none | FP4+, Ilford curve (Ilfotec HC) | curve only | fixed WB 10,000 K |

All: contrast and brightness "handled by the curve", saturation and hue at 0, sharpening 3. The exposure calibration is that of the light meter (Kodachrome therefore comes out dense, like a slide: mid-grey around 90/255).

## Loading the files

### Over USB (intended method)

Tool: [`outils/d750_ecrire.swift`](../../outils/d750_ecrire.swift), full instructions and safeguards in [`recherche/d750-picture-control-usb.md`](../../recherche/d750-picture-control-usb.md) §6. One recipe per profile in [`usb/`](usb/): it takes the curve of the `.NCP` to the byte, with the same settings.

1. Camera in P, S, A or M, not in U1 / U2, cable plugged in, Photos and Image Capture closed.
2. Build the block: `python3 outils/picture_control.py bloc recettes/d750-v0/usb/tri-x.json /tmp/tri-x.bin`
3. Simulation (writes nothing): `swift outils/d750_ecrire.swift ecrire /tmp/tri-x.bin C-4`
4. Write: the same command with `--ecrire`. The tool refuses a slot that is already occupied (add `--remplacer` only if intended) and saves the old content before writing.

Start with **a single** profile: writing over USB has never yet been run on the camera (§6 of the USB report, point not verified on the data phase). If the read-back is identical and the photo consistent, go on with the others.

### From the card (fallback)

1. Copy the `.NCP` files into the `NIKON/CUSTOMPC/` folder of the card in **slot 1**.
2. Shooting menu › Manage Picture Control › Load/save › Copy to camera, then choose a free slot C-1 to C-9 (D750 manual, p. 171 to 174).

If the camera refuses a file, it is the NCP format written by `picture_control.py` that is at fault: copy to the card a Picture Control made in the camera (same menu, Copy to card), so that we can compare the bytes.

### In both cases

Active D-Lighting: off. Colour space: sRGB. Vignette control: off.

## What to report back

For each profile, **NEF + JPEG** of the same shot:
- a colourful scene in full daylight, with neutrals (white or grey wall, black shadow), sky, skin, red, yellow and green;
- for Kodachrome, the same shot with the fine adjustment at 0, B3 and B5.

Each JPEG is compared with its own NEF: the light may change from one shot to the next. These pairs are enough to check the curve, measure the application mode (luminance or channels) and correct v1.

## Hypotheses of v0

Confronted with the October 2026 sessions in [`recherche/d750-analyse-seances.md`](../../recherche/d750-analyse-seances.md) §2.6: the custom curve is indeed applied after the base, but **on the luma**, not on each channel. The v0s are replaced by [`recettes/d750-v1/`](../d750-v1/).

- The custom curve is applied after the base, on each channel (favourable indication on the chart: 2.6 against 2.7 median ΔE, 4.8 against 5.4 at the 90th percentile).
- Above the chart's white, the Standard curve rises up to 255 at sensor clipping.
- The Monochrome base has the same curve as Standard (not measured).
- The camera uses the table of 257 values (and not just the 20 anchor points).
