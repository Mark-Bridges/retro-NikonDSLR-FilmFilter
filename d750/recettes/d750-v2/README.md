# D750: Tri-X v2 proposed, and check batch no. 2

Calculated in October 2026. **Tri-X v2 written to C-7 in October 2026**, at the start of batch no. 2 (taken the same day: `images/d750/2026-10-test-v2/`). What the camera contains, and how to go back to any state: [`recettes/d750/HISTORIQUE.md`](../d750/HISTORIQUE.md). Measurements: [`recherche/resultats-mesures.md`](../../recherche/resultats-mesures.md).

## Tri-X v2

Tri-X was calculated with **calculated** white-balance gains for 10,000 K; the NEF of the v1 test gives the **real** gains, which are warmer:

| Gains at 10,000 K, relative to 5,600 K | R | B |
|---|---|---|
| calculated | 1.184 | 0.757 |
| read from the NEF of the v1 test (`WB_RBLevels`) | **1.308** | **0.804** |

Calculation made with the model of the delivery loaded in the camera (`recherche/donnees-films/d750-seances/modele.json`, 28 mm corners corrected):

| | Scenes | Skin | Chart |
|---|---|---|---|
| TRI-X loaded in C-7, calculated gains (what was predicted) | 0.44 | 0.62 | 0.88 |
| TRI-X loaded in C-7, real gains (what it does) | 0.74 | 1.24 | 0.86 |
| **Tri-X v2**: filter none, curve redone for the real gains | **0.33** | **0.64** | **0.77** |

Predicted median ΔE2000 ([`resume.json`](resume.json)). Files: [`usb/tri-x.json`](usb/tri-x.json) and the block [`usb/tri-x.bin`](usb/tri-x.bin) (610 bytes, name "TRI-X" without version, Monochrome, sharpness 5, clarity +1; WB 10,000 K in U1, unchanged). A first version (green filter), calculated with the model from before the corner correction, is replaced by this one.

**Loaded into C-7 at the start of batch no. 2** (Thomas's decision, October 2026: load everything at once): `d750_lot_v2.sh` writes it with `d750_ecrire.swift --ecrire --remplacer`, which saves the old TRI-X (`avant_207_0.bin`), then rebuilds the history. To go back: the history gives the previous block.

## Check batch no. 2

Why: the October v1 test was taken in the evening, under artificial light, with the v1 recipes from before the delivery; since the delivery the camera contains (Kodachrome and Portra in v2, curves of the other seven recalculated). This batch measures **what is really in the camera**, in daylight, plus what the recipes use without it having been measured.

| WB | Shots |
|---|---|
| 5,600 K | the 7 Picture Controls loaded in C-2 to C-6, C-8, C-9 (bytes identical to the camera); BASE STANDARD; Standard saturation +2, hue −2, hue +2 (steps used by Positive, Classic Chrome, Portra, never photographed); two half steps, saturation +2.5 and hue −2.5 (the block accepts quarter points, effect never measured) |
| 6,250 K | KODACHROME loaded (C-1); the shot also tells whether the camera really sets 6,250 K |
| 10,000 K | the old TRI-X (October bytes, sent into C-9) and TRI-X V2 |
| 4,000, 5,000, 8,000 K | one Standard shot each: real WB gains, so as not to calculate them any more |

19 shots in six passes run on their own: each shot goes through C-9 (restored as before at the end), the WB is set over USB then restored. Before anything, the tool reads C-1 to C-9 back and **stops if the camera differs from the history**, then loads Tri-X v2 into C-7.

**The v2 batch taken on the bookcase already contains all the shots of the page** (BASE STANDARD, the nine loaded, TRI-X V2). The short series below is only useful if the main batch is taken elsewhere. **Bookcase series**: the examples on the blog page show only the bookcase, never the face or the pedal board. BASE STANDARD (the starting image) then the nine Picture Controls as loaded, Tri-X v2 included, each at its WB: 10 shots, three passes (5,600, 6,250, 10,000 K). **These shots are still to be taken**: no camera JPEG exists of the bookcase with the recipes loaded.

**Preparation**: in daylight, **the bookcase** (28 mm at f/5.6, framing of session 4: vignetting measured, and comparison possible with batch 4; the blog page shows only this scene), tripod, mode M, ISO 200 fixed, exposure set on the scene, manual focus, WB in K mode, active D-Lighting off, NEF + JPEG fine, neither U1 nor U2, Photos and Image Capture closed, D750 plugged in over USB.

**Settings made over USB** (October 2026, `outils/d750_preparer.swift`): white balance in K mode, ISO 200 without auto ISO, active D-Lighting off, NEF + JPEG fine, f/5.6, shutter speed of your choice (`--vitesse 1/15`); starting state saved in `avant-reglages.json`, restored by `--remettre`; `--essai` takes a Standard shot at 5,600 K to check framing and exposure. Still physical: tripod, framing, dial on M (read, not required).

**Launch** (working folder outside the repository):

```
mkdir -p "<chantier>"
sh outils/d750_lot_v2.sh "<chantier>/lot" --simulation
sh outils/d750_lot_v2.sh "<chantier>/lot"
sh outils/d750_lot_v2.sh "<chantier>/lot" --bibliotheque
```

Images for the blog page, after the bookcase series: `python3 outils/figures_page_blog.py <Status A> --seance "<chantier>/lot/bibliotheque"` (start, targets and camera JPEG, same framing; see `recherche/figures/page-blog/LISEZMOI.md`).

Resuming after an interruption: rerun the same command, the passes already filed are skipped. The images then go to `images/d750/AAAA-MM-JJ-test-v2/`; analysis with `outils/mesures_reelles.py`, to be adapted to batch no. 2.

**Optional, same session**: rerun the batch on a face (skin); and the D40 on the same scene, NEF + JPEG fine, mode P, WB "Sunny", two shots in each of the five presets (Hasselblad and Classic Chrome had only one shot in the October test).

**Ready for analysis (October 2026)**: the delivery's files (recipes, targets, corrected `modele.json`) are in the folder; spektrafilm 0.3.4 is installed outside the repository (`<dossier de travail>`, Python 3.13), Kodachrome 64 table in `…/tables/`: `export D750_SPEKTRAFILM="<dossier de travail>"`. Check: 18 % grey at L* 49.3, b* +2.0, as in report §3.5 bis.

Lead not written up, for the old Kodachrome v1 (Neutral): the −2 saturation step is in reality worth a gain of 0.80 (0.72 interpolated); the −2.5 half step would give the wanted gain (0.68). Batch no. 2 measures the half steps on Standard.
