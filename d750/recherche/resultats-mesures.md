# Real differences of the looks: what the D750 and D40 actually output

Measurements from October 2026 (D40, D750 v1 test) and from October 2026 (D750, check batch no. 2 and its retake, recipes actually loaded), workstream B of `PLAN-PUBLICATION.md`. Tool: [`outils/mesures_reelles.py`](../outils/mesures_reelles.py); full figures: [`donnees-films/mesures-reelles/`](donnees-films/mesures-reelles/).

**The D750 figures are those of the batch no. 2 retake**: the nine Picture Controls as they are in the camera ([`recettes/d750/HISTORIQUE.md`](../recettes/d750/HISTORIQUE.md)), Tri-X v2 included, photographed on the library under a single light (daylight and LED at 5,600 K). The morning's batch no. 2, under mixed light (daylight and warm lamp), is detailed further down. The October v1 test (recipes from before delivery) stays further down, for the record.

Legend: **measured** = JPEG output by the camera against the look's target, the scene being read in the NEF of the same photo; **predicted** = rendering calculated by the camera's model against the target.

## The table

ΔE2000 between the JPEG and the target, on the uniform areas of the image (24 × 24 px blocks on the D750, 12 × 12 px on the D40). Median, and 90th percentile (p90: 90% of the areas do better).

| Look | Camera | Median | p90 | Source |
|---|---|---|---|---|
| Kodachrome | D750 | 3.4 | 6.2 | retake, WB 6,250 K; target: spektrafilm Kodachrome 64, chroma × 1.2 |
| Classic Chrome | D750 | 1.8 | 3.0 | retake; target: official Fujifilm LUT |
| Classic Chrome | D40 | 1.4 | 2.7 | DSC_6262, 1 shot; target: X-T4 Classic Chrome JPEG (3.6 against the LUT, see below) |
| Classic Neg | D750 | 5.1 | 6.9 | retake; target: official Fujifilm LUT |
| Positive | D750 | 2.9 | 4.8 | retake; target: GR III Positive Film JPEG |
| Positive | D40 | 1.6 | 2.8 | 3 shots (1.5 to 1.9) |
| Portra 400 | D750 | 4.6 | 6.3 | retake; target: "Portra spirit" (the tuned Portra preset) |
| Hasselblad | D750 | 2.5 | 4.0 | retake; target: X2D JPEG |
| Hasselblad | D40 | 2.7 | 3.8 | DSC_6261, 1 shot |
| Tri-X | D750 | 1.2 | 1.7 | retake, Tri-X v2, WB 10,000 K; target: the Tri-X preset |
| Tri-X | D40 | 0.5 | 2.8 | 4 shots (0.4 to 0.5, and 2.5 on one) |
| HP5+ | D750 | 3.2 | 6.7 | retake; target: Ilford datasheet, tonality of Thomas's scans |
| HP5+ | D40 | 2.7 | 4.6 | 11 shots (1.1 to 3.7); target: Ilford datasheet, grade 2 print |
| FP4+ | D750 | 2.6 | 7.4 | retake; target: Ilford datasheet |

The D40 has no Kodachrome, no Classic Neg, no Portra, no FP4. D750: the library under a single light (4,675 blocks from the centre, the same for all looks); D40: 1 to 11 photos per look.

**14 looks measured** (9 on the D750, 5 on the D40): **10 have a median under 3** (the 5 on the D40; on the D750, Tri-X, Classic Chrome, Hasselblad, FP4 and Positive), none exceeds 5.1. Above: Classic Neg (5.1), Portra (4.6), Kodachrome (3.4) and HP5 (3.2) on the D750. The camera does what the model predicts (model against JPEG: 0.9 to 1.9, Portra 2.5): the differences come from the recipes, not from unexpected camera behaviour.

## ΔE, for someone who has never heard of it

ΔE (delta E) measures the difference between two colours as the eye perceives it: 0 is the same colour. The 2000 version (ΔE2000) corrects the defects of the older formulae, which exaggerated differences in vivid colours and underestimated them in greys and blues. Benchmarks:
- **under 1**: invisible, even to a practised eye;
- **1 to 2**: visible only to a trained eye, the two images side by side;
- **2 to 3**: visible side by side, not when looking at an image alone;
- **3 to 5**: visible side by side to everyone, the "family" of rendering stays the same;
- **beyond 5**: jumps out, it is no longer quite the same rendering.

The whole image is compared, area by area. The **median** is the difference of the typical area; the **p90**, that of the hardest areas (often the most vivid colours).


## D750: the batch no. 2 retake (October 2026, single light)

**The photos.** `images/d750/2026-10-test-v2-bibliotheque/`: the library, chair removed, full framing, room lamp off, daylight and LED at 5,600 K. 28 mm, f/5.6, 1/20 s, ISO 200, mode M, D-Lighting off, NEF + JPEG fine. Short series: BASE STANDARD and the nine loaded Picture Controls (Tri-X v2 in C-7), each at its own WB. Camera read back beforehand, consistent with the history; nothing written outside C-9, restored at the end. Same method as batch no. 2 (4,675 blocks from the centre).

| Look (loaded) | Measured | Predicted at delivery | Predicted on this scene | Model against JPEG | Batch no. 2 (mixed light) |
|---|---|---|---|---|---|
| Kodachrome (6,250 K) | 3.44 (6.15) | 2.8 | 2.84 | 0.97 | 3.52 |
| Classic Chrome | 1.75 (3.02) | 1.4 | 1.37 | 1.14 | 2.36 |
| Classic Neg | 5.08 (6.89) | 4.4 | 5.55 | 1.17 | 3.80 |
| Positive | 2.89 (4.77) | 2.4 | 2.14 | 1.91 | 3.51 |
| Portra 400 | 4.59 (6.29) | 2.8 | 4.20 | 2.46 | 4.07 |
| Hasselblad | 2.45 (3.96) | 2.2 | 2.68 | 1.49 | 3.23 |
| Tri-X v2 (10,000 K) | 1.17 (1.72) | 0.33 | 0.43 | 1.01 | 1.96 |
| HP5+ | 3.21 (6.73) | 2.2 | 2.52 | 1.10 | 5.15 |
| FP4+ | 2.55 (7.36) | 2.1 | 2.30 | 0.94 | 5.41 |

Median ΔE2000 (p90). What we draw from it:
- **A single light, and most of it falls within the predictions**: six looks out of nine are within 0.7 of the delivery prediction. Tri-X v2 at 1.2; HP5 and FP4 come back from 5.2-5.4 to 3.2 and 2.6, which confirms that the morning's mixed light was at fault (Monochrome sees warm and cold lights differently from these films).
- **HP5+ and FP4+: no v2** (Thomas's decision, October 2026). A curve redone with the retake in the calculation would gain on the scenes (predicted HP5 2.2 → 1.5, FP4 2.1 → 1.5) but would lose on skin (0.9 → 1.4 and 0.6 → 1.0): small overall gain, a matter of taste.
- **Classic Neg (5.1) and Portra (4.6) rise**: on this scene, the recipe itself predicts them at 5.6 and 4.2, and the camera follows the model (1.2 and 2.5). These two looks depend heavily on the scene's content: they change hue and saturation depending on the colour, which a Picture Control cannot do (see "What does not go down").

## D750: outdoor shots (October 2026, handheld)

**The photos.** `images/d750/2026-10-exterieur/`: nine shots by Thomas, one per loaded Picture Control, handheld, automatic exposure, WB Auto (≈ 5,800 K, not the planned WB of Tri-X or Kodachrome), 28 mm, ISO 200. Each JPEG against its NEF; data: [`exterieur.json`](donnees-films/mesures-reelles/exterieur.json).

| Shot | Measured (scene at 5,600 K) | Measured (camera WB) | Model against JPEG |
|---|---|---|---|
| FP4+ | 0.92 | 0.94 | 0.85 |
| Tri-X v2 | 1.05 | 1.00 | 0.98 |
| HP5+ | 1.44 | 1.65 | 0.88 |
| Portra 400 | 3.07 | 2.23 | 2.45 |
| Classic Chrome | 3.27 | 2.35 | 4.60 |
| Positive | 4.64 | 3.22 | 2.43 |
| Hasselblad | 4.38 | 4.14 | 2.95 |
| Classic Neg | 6.89 | 4.85 | 3.77 |
| Kodachrome | 10.14 | 9.15 | 2.71 |

**To be read with caution: this test mainly measures the sky.** Only uniform areas count; outdoors, these are almost all sky (50 to 75% of the blocks, L\* 74 to 90 in the JPEG), at scene luminances 2 to 3 times higher than anything used for the calculation (median Y 0.6 to 1.1, against 0.2 in the calibration batches). Neither the model (up to 4.6) nor the recipes were calibrated in these highlights: this is where the sky may come out "odd" (differences mostly in the cyans, 5 to 12). Black and white holds (0.9 to 1.4). To conclude on the sky, a tripod series followed (next section): it does not confirm this drop-off.

## D750: the sky through the window (October 2026, tripod, measured)

**The photos.** `images/d750/2026-10-fenetre/`: short series from `d750_lot_v2.sh --bibliotheque` driven over USB, 50 mm on a tripod aimed at the window, f/5.6, 1/1,000 s, ISO 200, mode M, exposure set for the outside (interior blocked up). Ten shots: BASE STANDARD and the nine loaded Picture Controls, each at its own WB (Kodachrome 6,250 K, Tri-X v2 10,000 K, the others 5,600 K). Thomas's settings restored at the end. Only the blocks of the open casement, without glass, count (x 0.06 to 0.64, y 0.34 to 0.84 of the JPEG, option `--zone`): 6,235 blocks, of which 5,748 are sky (scene Y > 0.5). Data: [`fenetre.json`](donnees-films/mesures-reelles/fenetre.json).

| Look | Measured, median (p90) | Model against JPEG | Retake (interior) |
|---|---|---|---|
| HP5+ | 1.0 (2.2) | 1.0 | 3.2 |
| Tri-X v2 | 1.1 (1.8) | 1.0 | 1.2 |
| FP4+ | 1.2 (3.3) | 1.0 | 2.6 |
| Positive | 2.1 (3.6) | 0.8 | 2.9 |
| Portra 400 | 3.0 (4.5) | 1.2 | 4.6 |
| Hasselblad | 3.1 (3.9) | 0.7 | 2.5 |
| Classic Chrome | 3.4 (4.8) | 1.3 | 1.8 |
| Kodachrome | 4.1 (4.7) | 0.5 | 3.4 |
| Classic Neg | 6.3 (7.3) | 0.8 | 5.1 |

**What it says.** The sky does not drop off: on a tripod, exposed for it and at the right WB, Kodachrome is at 4.1 (not 10), and the sky alone (Y > 0.5) gives the same differences as the rest of the area. Above all, the model reproduces the camera's JPEG to 0.4 to 1.4 even in these highlights: curves and matrices hold, **no recalibration to do**. The remaining differences are those of the recipes themselves (the calculation's "predicted", 0.4 to 5.7, follows the measured), the same as indoors to within ±1. The large differences of the handheld shots therefore came from their conditions (WB Auto, automatic exposure), not from the sky. Black and white is better here than indoors: a sky has almost only one colour, the colour mixing of the Monochrome mode does not weigh on it. Calculation: Tri-X WB at 10,000 K, NEF gains R 1.31 / B 0.80 against 1.18 / 0.76 calculated (already-known difference, no effect on B&W).

## D750: check batch no. 2 (October 2026, mixed light, recipes loaded)

**The photos.** `images/d750/2026-10-test-v2/`: library by day (room lamps on), 28 mm, f/5.6, 1/15 s, ISO 200, mode M, D-Lighting off, NEF + JPEG fine. Before shooting: camera read back, consistent with the history, then Tri-X v2 written into C-7. Each shot: the block sent into C-9 (bytes of the loaded Picture Controls, or the step to test), WB set over USB. 19 shots in six passes. A chair occupies the left quarter (different framing from session 4).

**Method.** That of the v1 test, with two differences due to the 28 mm: blocks from the centre only (radius < 0.7; the camera corrects the distortion in the JPEG, the registration is only reliable at the centre), model f/5.6 vignetting applied to the scene. The same 3,847 blocks for all looks. Recipe of each shot = the block actually sent.

| Look (loaded) | Measured | Predicted at delivery (scenes of batches 1, 3, 4) | Predicted on this scene | Model against JPEG |
|---|---|---|---|---|
| Kodachrome (6,250 K) | 3.52 (5.32) | 2.8 | 2.95 | 0.97 |
| Classic Chrome | 2.36 (4.04) | 1.4 | 1.67 | 0.81 |
| Classic Neg | 3.80 (5.45) | 4.4 | 3.95 | 0.88 |
| Positive | 3.51 (6.20) | 2.4 | 2.81 | 1.43 |
| Portra 400 | 4.07 (6.03) | 2.8 | 3.30 | 2.07 |
| Hasselblad | 3.23 (4.64) | 2.2 | 2.90 | 1.13 |
| Tri-X v2 (10,000 K) | 1.96 (3.79) | 0.33 | 1.21 | 1.19 |
| *old Tri-X (10,000 K)* | *2.70 (4.37)* | *0.4* | *1.70* | *1.19* |
| HP5+ | 5.15 (9.46) | 2.2 | 4.87 | 1.10 |
| FP4+ | 5.41 (11.79) | 2.1 | 5.35 | 1.06 |

Median ΔE2000 (p90). What we draw from it:
- **The camera follows the model** (last column, 0.8 to 1.4; Portra 2.1). The measured is the predicted on this scene plus the model's error (−0.2 to +0.8).
- **This scene is harder than those of the calculation**: the predicted there is higher than the delivery prediction for almost all looks. Mixed light (daylight and warm lamps), many whites and book spines.
- **Tri-X v2 confirmed**: 1.96 against 2.70 for the old one, on the same blocks (−0.7, as predicted: 1.21 against 1.70). It stays in C-7.
- **HP5+ and FP4+: the colour mixing, not the curve.** The difference is all in lightness (in black and white, there is only that), and the recipe predicts the same defect (4.9 and 5.4). At equal grey in the scene, the orange areas (lit by the lamps) come out lighter than the target (+3 to +4 L\*), the others darker (−7 L\*): the D750's Monochrome sees more red and less blue than these films, and a single curve cannot correct both directions at once. Verified: a curve redone with this batch in the calculation (`mesures_reelles.py nb_v2`, five filters tried) gains nothing (HP5 score 4.68 → 4.72, FP4 4.53 → 4.51; the "none" filter remains the best). On the Standard shot of session 4 (same room, evening lighting), the same HP5 recipe is predicted at 2.8: the difference depends mostly on the mix of lights.

**Real WB gains** (referred to 5,600 K, read in the NEFs; R / B, G = 1):

| WB set | Measured | Calculated | Difference |
|---|---|---|---|
| 4,000 K | 0.785 / 1.233 | 0.834 / 1.305 | −6% / −6% |
| 5,000 K | 0.944 / 1.089 | 0.949 / 1.084 | −0.5% / +0.5% |
| 6,250 K | 1.052 / 0.939 | 1.045 / 0.933 | +0.7% / +0.6% |
| 8,000 K | 1.184 / 0.868 | 1.128 / 0.823 | +5% / +5% |
| 10,000 K | 1.308 / 0.804 | 1.184 / 0.757 | +10% / +6% |

The calculation holds between 5,000 and 6,250 K; beyond, the camera goes further than the daylight formula. Kodachrome (6,250 K) is not affected; future recipes will take these measured gains.

**Standard steps** (CbCr gain for saturation, rotation for hue; never photographed before):

| Step | Measured | Model (interpolated) |
|---|---|---|
| saturation +2 | gain 1.282 | 1.258 |
| saturation +2.5 | gain 1.353 | 1.322 |
| hue −2 | −4.7° | −4.2° |
| hue −2.5 | −5.7° | −5.1° |
| hue +2 | +3.4° | +3.8° |

The half-steps work: the camera applies them, halfway between the whole steps. The model's interpolation is right to within 2.5% for the gain and 0.6° for the rotation.

## D750: the check test of the v1 recipes (October 2026, history: recipes from before delivery)

**The photos.** `images/d750/2026-10-test-v1/`: pedalboard, same framing and settings as batch 3 (135 mm without lens correction, f/4, ISO 200, D-Lighting off), but **in the evening, in artificial light**. Each recipe written into C-9 over USB, photographed, then erased. WB 5,600 K, except Kodachrome (5,000 K) and Tri-X (10,000 K). One extra shot: Kodachrome v1 taken by mistake at 5,600 K. Verified: the 11 blocks sent to the camera are identical to the recipes (`bloc_envoye_identique`).

**Method.** That of [`d750-analyse-seances.md`](d750-analyse-seances.md): uniform blocks, each JPEG against its NEF (registration 0.3 px), root-polynomial colorimetry of §7.2, targets from `d750_cibles.py`. The same 5,212 blocks for all shots. The scene is brought back to the 5,600 K balance read in the NEF, as for the calculation of the recipes (the set WB changes the JPEG, not the scene).

| Look | Measured | Predicted in §5.1 (daylight, scenes of batches 1, 3, 4) | Predicted on the test scene | Model against JPEG |
|---|---|---|---|---|
| Kodachrome (5,000 K) | 2.82 (4.83) | 2.57 (4.07) | 2.10 | 1.24 |
| Classic Chrome | 1.56 (3.79) | 1.29 (2.56) | 1.27 | 1.08 |
| Classic Neg | 3.67 (10.05) | 4.16 (6.04) | 3.96 | 1.18 |
| Positive | 3.21 (5.53) | 2.62 (4.31) | 2.87 | 1.26 |
| Portra 400 | 2.78 (12.35) | 3.16 (8.24) | 2.55 | 1.18 |
| Hasselblad | 2.60 (4.75) | 2.30 (3.82) | 1.77 | 1.13 |
| Tri-X (10,000 K) | 1.49 (3.90) | 0.46 (1.89) | 1.29 | 0.86 |
| HP5+ | 2.75 (11.19) | 2.42 (8.26) | 2.94 | 0.74 |
| FP4+ | 2.46 (15.61) | 2.18 (5.59) | 2.65 | 0.36 |
| *Kodachrome, 5,600 K variant* | *4.72 (5.82)* | *4.4* | *3.95* | *1.24* |
| *Kodachrome v1 taken at 5,600 K* | *5.70 (6.89)* | | *5.03* | *1.54* |

Median ΔE2000 (p90). The §5.1 predictions are redone here identically for skin and the chart, to within 0.35 for the scenes (blocks re-extracted).

What the test establishes:
- **Eight recipes out of nine follow their prediction** to within 0.6 (criterion of §6: 0.5; Positive at +0.59). The measured differences therefore also hold for these eight recipes, scene aside.
- **Tri-X does not follow it**, and the cause is found: at 10,000 K, the camera applies R / B gains of 1.308 / 0.804 (read in the NEF) instead of the 1.184 / 0.757 calculated. The mix is warmer than predicted, the curve no longer suits it: 1.19 on the scenes and 2.85 on skin instead of 0.44 and 0.45 (model from before the correction of the 28 mm corners). **v2 proposed** ([`recettes/d750-v2/`](../recettes/d750-v2/README.md)): curve redone for the real gains, filter none, calculated with the delivery model (28 mm corners corrected): 0.33 (scenes), 0.64 (skin), 0.77 (chart). With this model, the Tri-X loaded in C-7 makes 0.74 and 1.24 with the real gains (0.44 and 0.62 predicted). At 5,000 K, calculated and real gains agree (0.949 / 1.084 against 0.944 / 1.089).
- **Saturation and hue combined with a curve** (hypothesis of §2.4): the model gives back these JPEGs to 1.1-1.3 (1.5 for the Kodachrome taken at 5,600 K; 0.4-0.9 in black and white), at the level of its floor on the 28 mm batches. Verified.
- **Neutral's saturation step −2** (Kodachrome), interpolated in the model, is more saturated than predicted: gain measured 0.80 to 0.81 (two shots) instead of 0.72. Corrected predicted difference for Kodachrome: 2.84 on the scenes, 1.41 on skin (instead of 2.52 and 0.85). Lead, not written: the wanted gain (0.68) falls between −3 and −2; a half-step (−2.5, accepted by the USB block, effect not measured) would give it. The whole step −3 does worse (skin 2.43).
- **Under this light, the model rotates the hues by 2 to 3° too much** in colour at 5,600 K (JPEG − model: −1.9 to −2.9°), not at 5,000 K (+0.1°). This is what takes Hasselblad and Kodachrome from 1.8-2.1 predicted to 2.6-2.8 measured. The model was fitted in daylight: a difference tied to the light (hypothesis), not to the recipes, so nothing to correct in them without a daytime test.
- **The bright green pedal in black and white**: the camera renders it 10 to 15 L* lighter than the model and the target (11% of the blocks). This is all of HP5's and FP4's p90. Cause not found; hypothesis: the grey is calculated after a clipping of very saturated colours.

## D40: the five looks of V5

**The photos.** `images/d40/2026-10-test-v1/`, taken with V3 (EXIF sheet in `sondes/v1/test-10/exif.tsv`); we keep the 20 NEFs taken in P, S, A or M with a preset (in Auto mode, Nikon rendering). Auto balance, mixed light (lamps, end of day, flash on 6 shots). V5 has the same rendering tables, verified to the byte (`patchs/preglages-v1.json` in `build/V5/`); only 8 bytes of the presets' code are taken up there by step 9 (Program).

**Method.** The scene comes from the NEF: D40 RGB (camera balance) → XYZ by the camspec sensitivities matrix (`recettes/mesures/*.json`), exposure scale set on the D40 (a grey rendered 118/255 by the IIIa Normal curve is worth 18%). Targets: the same as on the D750 (Hasselblad and Positive: models measured on RAW + JPEG pairs from the X2D and the GR III; Tri-X: the Tri-X preset), except HP5 (Ilford datasheet and grade 2 print, the D40 V1's target) and Classic Chrome (see below). "Predicted" = D40 simulator with the V1 tables.

| Look (preset) | Shots | Measured | Simulator against JPEG | Predicted |
|---|---|---|---|---|
| Hasselblad (Soft) | 1 | 2.71 (3.81) | 1.26 | 2.85 |
| Classic Chrome (Vivid), X-T4 JPEG target | 1 | 1.42 (2.74) | 1.44 | 1.13 |
| Classic Chrome (Vivid), Fujifilm LUT target | 1 | 3.59 (4.52) | 1.44 | 4.48 |
| Positive (More Vivid) | 3 | 1.64 (2.83) | 1.07 to 1.61 | 0.86 |
| Tri-X (Portrait) | 4 | 0.53 (2.84) | 0.38 to 2.49 | 0.01 |
| HP5+ (Black And White) | 11 | 2.65 (4.59) | 1.20 to 3.59 | 0.16 |

What the test establishes:
- **HP5 comes out 0.11 EV too light, and it is Nikon's B&W mode.** In Black And White, the camera records its balance gains with a green at 1.082 instead of 1; LibRaw, and therefore the simulator, brings the green back to 1, which amounts to removing a gain of 1.082 over the whole image. With this gain, the simulator gives back the JPEG to 0.2-1.2 instead of 1.2-3.6 (JPEG lighter by 2 to 4 L*). Almost all of HP5's difference comes from there: a V6 could compensate its curve (input divided by 1.082). Tri-X, stored in a colour preset (Portrait), does not have this gain.
- **Tri-X: 0.4 to 0.5 on three shots, 2.5 on the fourth** (DSC_6258, other light: auto balance R 2.43 / B 1.18 against 2.34 / 1.35 on the other three): JPEG darker by 3 L* than the simulator. Hypothesis: auto balance chose another matrix slot there (the derived matrix no. 16 gives back the JPEG better than the simulator's no. 13, 1.7 against 2.5).
- **Hasselblad: the difference is the white.** The HNCS target has a tinted white (a* −3, b* +4.5 on the neutrals) that V1 does not carry, by choice ("lignes = 512", project README): 3.1 on the neutrals, 1 to 3.4 on common colours.
- **Classic Chrome: two targets that do not agree.** The D40 was set on X-T4 JPEGs, the D750 on Fujifilm's official video LUT. On the same scene, these two "Classic Chromes" are 3.9 apart (4.2 on the D750 pedalboard). Each camera holds its own target (1.4 and 1.6); the D40 is 3.6 from the LUT, the D750 4.4 from the X-T4 JPEG.
- **Simulator against camera**: 1.1 to 1.6 in colour, like its October validation (0.9 to 2.8 in IIIa). The simulator assumes the daylight balance slot; auto balance chooses others under lamps.

## What does not go down, and why

**On the D750, the limit is the Picture Control.** It offers only global settings: a base (a Nikon matrix and curve), a colour gain and rotation applied to all hues at once, a curve on lightness alone. No free matrix, no per-hue correction, no per-channel curve.
- **Classic Neg (5.1 at the retake, 3.8 under mixed light)**: the film changes hue and saturation differently depending on the colour and the lightness (at the v1 test: greens at 10.9 ΔE, reds at 5.1; at batch no. 2, yellows at 7.7). A single rotation cannot do that.
- **Positive (2.9) and Hasselblad (2.5)**: same limit on greens and cyans, and the hue rotation wanted for Hasselblad is at its limit (−3). At batch no. 2 (mixed light), most of Hasselblad's difference is on whites and greys (3.6): the target keeps the X2D's slightly tinted white, which the camera does not do (a\* +2.4, b\* −1.8).
- **Portra (4.6 at the retake, p90 6.3)**: at batch no. 2, the orange tones (5.1, hue shifted by 9°); at the v1 test, the Portra preset renders greens darker and bluer than anything the camera can do (13.9 on the greens), and turns the shadows cold and the highlights warm; the Picture Control has only one hue for the whole image.
- **HP5 and FP4 (3.2 and 2.6 at the retake; 5.2 and 5.4 under mixed light)**: these films see a lot of blue and little red; Nikon Monochrome's filters never add blue (at best 36%, the HP5 datasheet wants 67%). Under mixed light (daylight and warm lamps), the difference shows in lightness, in one direction or the other depending on the colour of the light: no curve makes it up (verified).
- **Green, everywhere**: the D750 renders greens more yellow and more saturated than all the targets, and nothing allows them to be retaken without touching skin.

**On the D40, the limit is not the format** (matrix, curve and per-hue-sector correction are in the firmware tables): these are tuning details, correctable in a V6 (gain of the B&W mode for HP5, tinted white of Hasselblad, balance slot).

## Limits of these measurements

- **One scene on the D750**, the library, under two lightings: a single light at 5,600 K (retake, figures kept) and mixed light (batch no. 2). The scene's content matters mostly for Classic Neg and Portra; the lighting, mostly for HP5 and FP4.
- **A single shot** for Hasselblad and Classic Chrome on the D40.
- The "scene" is calculated from the NEF (sensor matrix fitted on a chart: 1.2 ΔE in cross-validation on the D750, camspec sensitivities on the D40). An error in this conversion changes the target, not the JPEG.
- Only uniform areas count: textures, sharpness and grain are not measured.


## Redoing it

```
python3 outils/mesures_reelles.py d750 <travail/> <status_A/>      # blocks, measurements, predictions redone, Tri-X v2 (≈ 5 min)
python3 outils/mesures_reelles.py d40 <travail/>
python3 outils/mesures_reelles.py planches <travail/> <status_A/>
python3 outils/mesures_reelles.py publier <travail/>               # → donnees-films/mesures-reelles/
python3 outils/mesures_reelles.py lot2 <travail/> <status_A/> [images/d750/2026-10-test-v2-bibliotheque]   # batch no. 2 or its retake (D750_SPEKTRAFILM)
```

`prevision.json` keeps the Tri-X v2 ranking of the model from before the 28 mm corner correction (green filter first); the v2 retained in `recettes/d750-v2/` was recalculated with the current `modele.json` (filter none).

`<travail/>` outside the repository; `status_A/`: agx-emulsion Status A responses (header of `kodachrome.py`); target of the Portra preset: variable `D750_LOOKS`. Without scikit-image, the common points are found with OpenCV.
