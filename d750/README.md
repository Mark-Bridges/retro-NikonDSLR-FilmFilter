# Nikon D750: nine Picture Controls calculated and loaded over USB

The firmware is not touched. The D750 accepts, through the USB command that Nikon provides for Camera Control Pro (PTP `0x90CD` SetPicCtrlData), a complete Picture Control in its slots C-1 to C-9: a base, steps, a name, and a custom curve of 257 points. This folder contains the tools that drive it from a Mac, the analysis that measured what each setting does, and the nine recipes that come out of it.

| C- | Name in the camera | Base | Saturation, hue / filter | White balance | Recipe |
|---|---|---|---|---|---|
| 1 | KODACHROME | Standard | −1, −3 | **6,250 K**, to be set by hand (preset d-1) | [`kodachrome-v2.json`](recettes/d750-v1/usb/kodachrome-v2.json) |
| 2 | CLASSIC CHROME | Standard | −1.25, −3 | 5,600 K | [`classic-chrome-v3.json`](recettes/d750-v3/usb/classic-chrome-v3.json) (v3; v1: [`classic-chrome-v1.json`](recettes/d750-v1/usb/classic-chrome-v1.json)) |
| 3 | CLASSIC NEG | Standard | −1, −0.75 | 5,600 K | [`classic-neg-v3.json`](recettes/d750-v3/usb/classic-neg-v3.json) (v3; v1: [`classic-neg-v1.json`](recettes/d750-v1/usb/classic-neg-v1.json)) |
| 4 | POSITIVE | Standard | +1.75, −3 | 5,600 K | [`positive-v3.json`](recettes/d750-v3/usb/positive-v3.json) (v3; v1: [`positive-v1.json`](recettes/d750-v1/usb/positive-v1.json)) |
| 5 | PORTRA 400 | Standard | +2.75, +0.25 | **5,600 K**, in U2 | [`portra-400-v3.json`](recettes/d750-v3/usb/portra-400-v3.json) (v3; v2: [`portra-400-v2.json`](recettes/d750-v1/usb/portra-400-v2.json)) |
| 6 | HASSELBLAD | Standard | +1, −3 | 5,600 K | [`hasselblad-v1.json`](recettes/d750-v1/usb/hasselblad-v1.json) |
| 7 | TRI-X | Monochrome | filter none | **10,000 K**, in U1 | [`tri-x.json`](recettes/d750-v2/usb/tri-x.json) (Tri-X v2, [`recettes/d750-v2/`](recettes/d750-v2/README.md); v1: [`tri-x-v1.json`](recettes/d750-v1/usb/tri-x-v1.json)) |
| 8 | HP5+ | Monochrome | filter none | 5,600 K | [`hp5-v1.json`](recettes/d750-v1/usb/hp5-v1.json) |
| 9 | FP4+ | Monochrome | filter none | 5,600 K | [`fp4-v1.json`](recettes/d750-v1/usb/fp4-v1.json) |

All of them: contrast and brightness handled by the curve, Active D-Lighting off, sRGB colour space. The exact blocks as read back from the camera after writing are in [`recettes/d750-v1/blocs/`](recettes/d750-v1/blocs/) and, for Tri-X v2, [`recettes/d750-v2/blocs/`](recettes/d750-v2/blocs/), and for the four v3 recipes, [`recettes/d750-v3/blocs/`](recettes/d750-v3/blocs/) (byte-for-byte identical to what `picture_control.py bloc` builds from the `.json` files). Predicted gaps and details: [`recettes/d750-v1/README.md`](recettes/d750-v1/README.md); measured gaps (control batch of October 2026): [`recherche/resultats-mesures.md`](recherche/resultats-mesures.md).

> **White balance is part of the recipe: always in Kelvin, never Auto.** Kodachrome **6,250 K**, Tri-X **10,000 K**, all the others **5,600 K**. A Picture Control does not store the white balance, and each recipe was calculated for a given temperature: in Auto, the camera shifts the colours with every shot and the look no longer resembles its target (through the window, handheld in Auto, the Kodachrome was at a ΔE of 10; on a tripod at 6,250 K, at 4.1: images in [`../README.md`](../README.md), "What it does").

Tri-X and Portra keep their white balance in the user modes U1 and U2; for Kodachrome, you have to set it (preset d-1).

## Prerequisites

- A Mac, Swift (`xcode-select --install`); the tools talk to the camera through ImageCaptureCore, with nothing else to install.
- Python 3.10 or later, `pip install -r ../requirements.txt` (to build the blocks: nothing beyond the standard library); `exiftool` to sort the sessions (`brew install exiftool`).
- D750 on firmware C 1.15 (the one that was read; 1.10 has the same logic, [`recherche/d750-picture-control-usb.md`](recherche/d750-picture-control-usb.md) §7).
- Camera switched on, USB cable, mode P, S, A or M, **not shooting and not in U1 / U2** (otherwise refusal `0x2019` or `0x200F`), Photos and Image Capture closed.

## The simplest way: via the memory card, without a computer

The nine recipes also exist as files `PICCON01.NP2` to `PICCON09.NP2`, taken from the blocks read back from the camera, at the same precision as over USB (quarter steps, clarity, curve to the exact byte): copy them to `NIKON/CUSTOMPC/` on the card in slot 1, then Manage Picture Control › Load/save › Copy to camera. Files, white balance of each look and state of the tests: [`recettes/carte/README.md`](recettes/carte/README.md).

## Loading the nine recipes over USB

From the root of the repository (zsh or bash):

```
while read n nom; do
  python3 d750/outils/picture_control.py bloc d750/recettes/$nom.json /tmp/d750-C$n.bin
  swift d750/outils/d750_ecrire.swift ecrire /tmp/d750-C$n.bin C-$n            # simulation: nothing is written
done <<FIN
1 d750-v1/usb/kodachrome-v2
2 d750-v3/usb/classic-chrome-v3
3 d750-v3/usb/classic-neg-v3
4 d750-v3/usb/positive-v3
5 d750-v3/usb/portra-400-v3
6 d750-v1/usb/hasselblad-v1
7 d750-v2/usb/tri-x
8 d750-v1/usb/hp5-v1
9 d750-v1/usb/fp4-v1
FIN
```

If the nine simulations are clean, run the loop again adding `--ecrire` to the `swift` line (and `--remplacer` for a slot that is already occupied: the simulation flags it; the old content is saved first). The tool reads each slot back after writing and compares it with what was sent. Each run leaves a log in `d750/sondes/d750/usb/ecriture-<date>/` (outside git): the content from before, the block sent, the content read back. To go back: `swift d750/outils/d750_ecrire.swift ecrire <folder>/avant_20n_0.bin C-n --ecrire --remplacer`, or to erase: `… effacer C-n --ecrire`, or use the camera menu.

Then, in the camera:
- **U1**: C-7 TRI-X, white balance 10,000 K; **U2**: C-5 PORTRA 400, white balance 5,600 K (Setup menu › Save user settings);
- check: Shooting menu › Set Picture Control: C-1 to C-9 carry the names in the table.

## White balance: presets d-1 to d-6

The D750 has six manual white balance presets (d-1 to d-6). Over USB, their **comments** can be written (properties `0xD021` to `0xD024`, `0xD038`, `0xD039`), but their **values** cannot (read-only; `0x90C9` SetPreWBData is not documented). On my camera: d-1 "KODACHROME 6250K", d-2 "TRI-X 10000K", d-3 "PORTRA 400 5600K". The value is loaded through the menu: take a photo at the right temperature (K mode), then White balance › Manual preset › choose the preset › Use photo. Details: [`recherche/d750-picture-control-usb.md`](recherche/d750-picture-control-usb.md) §10.

## Redoing the recipes for yourself (test sessions)

This is the loop of [`../METHODE.md`](../METHODE.md), automated:

1. **Prepare**: tripod, fixed scene (varied colours; one session on a face for skin), mode M, fixed ISO, manual focus, white balance in K mode, Active D-Lighting off, NEF + JPEG fine, neither U1 nor U2.
2. **Plan**: `python3 d750/outils/d750_seance.py plan <chantier>/lot1` writes `plan.json` and one block per shot (the seven bases, the steps of saturation, hue and contrast, test curves; `--lot portrait`, `--lot complement`, `--lot v1`, `--lot v2-<K>` for the other batches).
3. **Session**: `swift d750/outils/d750_seance.swift <chantier>/lot1 --simulation`, then without `--simulation`. For each shot: block written to C-9, activated, shutter fired, NEF and JPEG transferred; at the end, C-9 and the active Picture Control are put back as they were. `--kelvin N` sets the temperature for the session; `--depuis N` resumes after an interruption. If C-9 already contains a Picture Control that is not a session shot (which is the case as soon as the nine recipes are loaded), the tool stops: add `--remplacer`, and it saves it in `avant_c9.bin` and restores it at the end. On resumption (`--depuis N`), the tool reads the original content back from `avant_c9.bin` instead of rewriting it: C-9 does get back its starting state.
4. **Sort**: `python3 d750/outils/d750_seance.py ranger <chantier>/lot1` files each file according to the name of the Picture Control noted inside it (the NEF arrives a few seconds after the JPEG).
5. **Analyse**: extraction of the uniform blocks, camera model, best bases, black and white, balance, validation, recipes: commands in [`recherche/d750-analyse-seances.md`](recherche/d750-analyse-seances.md) §8 (`d750_blocs.py`, `d750_analyse.py`), to be run from `d750/` and written outside the repository (`blocs/`, `res/`). They assume the author's five batches (`lot1` to `lot5`, lenses and vignetting: at the top of `d750_analyse.py`): for other scenes or other lenses, adapt these constants. The results of my sessions (`modele.json`, `bases.json`, `nb.json`, `balance.json`, `validation.json`) are in [`recherche/donnees-films/d750-seances/`](recherche/donnees-films/d750-seances/): the recipes can be redone without the images.
6. **Check**: load, photograph the loaded recipes, measure (`mesures_reelles.py`, written for the author's test batches: `images/…` paths and v1 recipes at the top of the file, to be adapted). The control batch [`outils/d750_lot_v2.sh`](outils/d750_lot_v2.sh) chains everything: reads C-1 to C-9 back and stops if the camera differs from the history, loads Tri-X v2, then six passes at six temperatures (19 shots). Protocol: [`recettes/d750-v2/README.md`](recettes/d750-v2/README.md).

Keep a history of your camera: `python3 d750/outils/d750_historique.py` rebuilds `recettes/d750/HISTORIQUE.md` from the write logs (the one in the repository is that of my camera); `--comparer <lecture>` compares a reading of the camera (`swift d750/outils/d750_ptp.swift <folder>`, read-only) with the history.

Targets that are not in the repository (see [`../LICENCES-TIERS.md`](../LICENCES-TIERS.md)): Fujifilm F-Log2 LUTs (`fuji-lut/` folder at the root of `d750/`), Status A responses from agx-emulsion (header of [`outils/kodachrome.py`](outils/kodachrome.py)), spektrafilm Kodachrome table (variable `D750_SPEKTRAFILM`, [`outils/d750_spektrafilm.py`](outils/d750_spektrafilm.py)), Lightroom profiles for Tri-X and Portra (variable `D750_LOOKS`).

## Readjusting the recipes to Nikon's rendering (NX Studio), November 2026

NX Studio, Nikon's free software, contains the engine that makes the camera's JPEGs. Its `SaveProcess` program runs without an interface: it develops a NEF in 2 to 3 s (`outils/nx_rendu.py`, method taken from [gerard662/nikon-picture-control-matcher](https://github.com/gerard662/nikon-picture-control-matcher), MIT). So a Picture Control can be tried on NEFs that have already been shot, without the camera.

- **It reproduces the D750's JPEG**: from 0.35 to 1.07 median ΔE2000 depending on the scene, over 7 sessions (the in-house camera model, `d750_modele.py`, is at 0.7 to 1.3). The only difference: it does not apply the camera's vignetting control; the measurement removes it (radial gain), or `rendre(..., vignetage=N)` sets it. Details: [`recherche/rd-nikon-2026-11-formats-nx.md`](recherche/rd-nikon-2026-11-formats-nx.md).
- **The Picture Control being tried goes into NP2** (`picture_control.py`, `ecrire_np2`), in the sidecar file that NX Studio reads (`.nksc`, setting `SavedPicConProcess=1`): the rendering is then identical to that of the same setting read back from the NEF (0.0 code difference). The NCP, for its part, deviates by a little over one code. The NP2 written here has only been validated by NX Studio.
- **The recipes**: `outils/d750_ajuster_nx.py` adjusts saturation, hue (to the quarter step) and curve on real NX renderings; `outils/d750_valider_nx.py` redoes it by cross-validation on 7 scenes already photographed (each scene held out in turn) and only keeps a new recipe if it does better on the held-out scenes. Four pass: Classic Chrome (2.35 → 1.93), Classic Neg (4.95 → 4.73), Positive (3.38 → 2.54), Portra 400 (3.78 → 2.85), median ΔE2000 against the target in NX. Hasselblad, HP5+ and FP4+ do not gain enough and stay on v1. Written to C-2 to C-5 on 19 November 2026: [`recettes/d750-v3/`](recettes/d750-v3/README.md), [`recherche/rd-nikon-2026-11-passe3.md`](recherche/rd-nikon-2026-11-passe3.md).

Prerequisites: NX Studio (`brew install --cask nx-studio` on Mac) and the dependencies in [`../requirements.txt`](../requirements.txt). `SaveProcess` on the command line is not an official Nikon feature: an NX Studio update may break it.

## The tools

| Tool | Role | Writes to the camera? |
|---|---|---|
| `picture_control.py` | NCP / NP2 files; `ptp` decodes a block that was read; `bloc` builds a block from a `.json` recipe (refuses any value outside the camera's ranges); `--self-test` | no |
| `d750_ptp.swift` | read-only probe: DeviceInfo, properties, C-1 to C-9, capabilities | no |
| `d750_ecrire.swift` | write, erase, activate a custom Picture Control; simulation by default, `--ecrire` to write | yes, C-1 to C-9 only |
| `d750_seance.py` + `d750_seance.swift` | driven test sessions (plan, shooting, transfer, sorting) | C-9, put back as before |
| `d750_lot_v2.sh` | control batch no. 2 | C-7 (Tri-X v2) and C-9 |
| `d750_historique.py` | history of C-1 to C-9 and comparison with a reading | no |
| `d750_carte.py` | the nine Picture Controls as `.NP2` for the memory card, from the blocks read back from the camera, read back and compared; `--self-test` | no |
| `d750_blocs.py`, `d750_modele.py`, `d750_analyse.py`, `d750_cibles.py`, `d750_figures.py`, `d750_comparer.py`, `d750_leviers.py`, `d750_standard.py` | session analysis, camera model, targets, recipes | no |
| `mesures_reelles.py` | real gaps: the camera's JPEG against the target | no |
| `kodachrome.py`, `d750_spektrafilm.py`, `films_nb.py`, `fiches_vectorielles.py`, `fuji_lut.py`, `dcp.py`, `matrices_spectrales.py` | targets: Kodak and Ilford data sheets, spektrafilm, Fujifilm LUTs, DNG profiles | no |
| `d750_firmware.py`, `references.sh` | open the official firmware (decryption, CRC, PTP table, disassembly) and fetch the third-party references, for study only | no |
| `raw_lineaire.swift` | develop a RAW (NEF, RAF…) to linear sRGB with the macOS decoder, as a "scene" reference | no |

The exact format of the block (byte by byte, accepted ranges, writing rules, response codes) and the proof for each point: [`recherche/d750-picture-control-usb.md`](recherche/d750-picture-control-usb.md).
