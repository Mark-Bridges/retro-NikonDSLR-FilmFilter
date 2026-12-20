# Nikon D200: modified firmware, five looks as straight-out-of-camera JPEG

Same approach as for the D40: the B 2.01 firmware is mapped, emulated, then modified **by data only** (rendering tables, curves, menu texts), starting from Nikon's official file. **V2 flashed and validated by the author on their camera (October 2026).**

## Download or rebuild

- **Ready to flash** (modified Nikon firmware, supplied for convenience, without warranty; Nikon's rights reserved): [`d200-v2.zip`](https://github.com/ThomasHMD/retro-ingenierie-boitiers/releases/download/d200-v2/d200-v2.zip), with its `LISEZMOI.txt`.
- **Rebuild it** from the official firmware: download Nikon's 2.01 update for the D200 (`F-D200-V201W.exe`), open it with `unar`, put `B2000201.bin` in `~/Library/Caches/retro-ingenierie-boitiers/firmware/d200-201/` (or in the folder given by the `D200_FIRMWARE` variable), then, from the root of the repository:

```bash
python3 d40/patch.py d200/patchs/d200-v2.json --sortie <dossier>
```

`patch.py` checks the sha256 of the official firmware and every original byte (by its fingerprint), refuses any patch outside the ranges that the update rewrites or inside the flasher, recalculates the CRC and writes `B2000201.BIN`, with sha256 `428473ff8f915932327add759fd68dcec6c4c5ae2e0ce7b0c6530403e4aedbce`.

## Flashing

1. Setup › Firmware version: read **A 2.01 and B 2.01**. Any other version: do not flash.
2. EN-EL3e battery fully charged, or mains adapter: a power cut during the write is the only real risk of bricking.
3. First prepare a **return card**: a card formatted in the D200, with only Nikon's official `B2000201.bin` (sha256 `b7cee24dd2034645337cca500109d2ce987bee4ba8bfb521c3285c623f3407d1`) at the root.
4. Flash card formatted in the D200, with only the modified `B2000201.BIN` at the root; check its sha256.
5. Setup › Firmware version › update › Yes; touch nothing until the end message; switch off, switch back on.
6. Check: Optimise Image shows Normal, Chrome, Positive, FP4, HP5, Custom, Tri-X.

Return to Nikon: same procedure with the return card. The looks only run at shooting time and the texts are only used by the menus: the Setup menu stays reachable for reflashing. Flashing modified firmware is done at your own risk (see the main README, "Legal framework").

## What V2 does

| Nikon entry | Becomes | Target |
|---|---|---|
| Normal, Custom | unchanged | |
| Softer | **Chrome** | Classic Chrome as measured (RAW + JPEG pairs) |
| Vivid | **Positive** | Positive Film as measured (Ricoh GR III) |
| More vivid | **FP4** | Ilford data sheet |
| Portrait | **HP5** | Ilford data sheet |
| Black and white | **Tri-X** | based on a purchased preset that I liked a lot, checked against the Kodak data sheet |

V2 changes only data (the four look slots and the Tri-X curve) and the CRC, no code; all the emulator checks pass; an independent review validated it before the flash: [`recherche/d200-v2-relecture.md`](recherche/d200-v2-relecture.md).

- **V1**: flashed and checked shot by shot, but the looks were too similar: Chrome and Positive at a median ΔE2000 of 1.0 to 1.3 from each other, the three black and white looks 5 to 10 levels out of 255 from one another.
- **Colour, V2**: for Chrome and Positive, the matrix and the 16-sector stage are fitted together on the RAW + JPEG pairs from the original cameras. The largest errors go down (Chrome, 90th percentile: 1.9 → 1.6 on held-out images). Then a deliberate styling: saturation × 0.8 for Chrome, × 1.2 for Positive, which doubles the gap between the two (from 2.4 to 5.4 and from 1.4 to 3.2 depending on the shot).
- **Black and white, V2**: each film has its own printing paper, with the scene's grey kept at 118.

  | Film | Print | Levels from −2 to +2 EV |
  |---|---|---|
  | Tri-X | hard paper, deep blacks, crisp whites | 17 / 47 / 118 / 200 / 241 |
  | HP5 | soft paper, matt blacks | 55 / 78 / 118 / 162 / 203 |
  | FP4 | medium contrast, long highlights | 34 / 64 / 118 / 180 / 224 |

The looks in pictures (simulations, which fall back on the camera's JPEG to within the measurement floor): [`../README.md`](../README.md#the-nikon-d200-in-simulation).

### Menu language

The renamed entries (Chrome, Positive, FP4, HP5, Tri-X) and their help lines are written into the **French** text table only (`d200/patchs/d200-noms-entree.json`), so they show up by name only on a camera set to French. The film looks themselves live in the image-processing data and apply whatever the menu language. On an English camera, use the stock English names:

| Menu entry (English) | French entry | Look |
|---|---|---|
| Normal | Normale | Original Nikon (unchanged) |
| Softer | Moins nette | Chrome |
| Vivid | Saturée | Positive |
| More vivid | Plus saturée | FP4 |
| Portrait | Portrait | HP5 |
| Custom | Personnalisée | Original Nikon (unchanged) |
| Black-and-white | Noir et blanc | Tri-X |

[`d200/patchs/d200-noms-entree-en.json`](patchs/d200-noms-entree-en.json) is an optional draft that would rename the **English** table too. It is a source file only: not yet built, replayed in the emulator or flashed (the build tool rejects any name that does not fit). The official firmware is never modified: patches are applied to a copy to build a separate file.

## What we learned

- **The 16-sector colour stage is decoded.** A wheel of 48 hues photographed over USB, then three flashed probes (each changes only data, reviewed before the flash: `patchs/d200-sonde-secteurs*.json`): 16 nodes every 22.5° of hue in the (Cb, Cr) plane, each carrying a 2×2 matrix, with linear interpolation between two neighbouring nodes. The gap between the simulator and the camera's JPEG, measured in (Cb, Cr), goes from 5.5-7.1 to 1.1-1.4, which is the measurement floor (1.3 on a neutral control); on Nikon's own settings, which were not used to build the model, it drops by 19 to 38%. Code: [`outils/d200_etage.py`](outils/d200_etage.py); detail: [`recherche/d200-preglages.md`](recherche/d200-preglages.md) §7.
- The firmware, its image tables, its texts and the areas never to touch: [`recherche/d200-firmware-image.md`](recherche/d200-firmware-image.md); which table for which look: [`recherche/d200-choix-des-tables.md`](recherche/d200-choix-des-tables.md); what USB allows: [`recherche/d200-ptp-usb.md`](recherche/d200-ptp-usb.md).

## Folders

| Folder | Contents |
|---|---|
| [`outils/`](outils/) | JPEG simulator based on the firmware tables, 16-sector stage, colour and black and white looks, presets (combined patch), menu texts, USB control (probes, sessions) |
| [`patchs/`](patchs/) | `d200-v2.json` (the complete V2), its pieces, V1 and the measurement probes; Nikon's bytes given by their fingerprint |
| [`recettes/`](recettes/) | `etage-v2.json` (fitted matrices and 16 sectors), `matrices.json` |
| [`emulateur/`](emulateur/README.md) | runs the firmware's image-engine functions in the FR core of the D40 emulator, to check a patch before flashing |
| [`desassemblage/`](desassemblage/) | symbols and Ghidra scripts to redo the analysis from the official firmware |
| [`recherche/`](recherche/) | the reports |
| [`sondes/usb/`](sondes/usb/) | raw USB reads from the camera (settings, banks, curves), serial number erased |

The D200 tools reuse those of the D40 (`d40/outils/`, `d40/patch.py`, the emulator) and its measured looks (`d40/recettes/mesures/`).
