# Instructions for an AI: reproduce this on your camera

You are working for someone who wants **their** camera to output, as straight-from-camera JPEGs, a look they like (a film stock, a simulation of another camera, their own scans). This repository contains four cases taken all the way through (a Nikon D40 and a Nikon D200 with modified firmware, a Nikon D750 and a Pentax 645D with settings loaded over USB) and the general method: [`METHODE.md`](METHODE.md). Read it in full before proposing anything.

## Where to start

1. **Ask**: which camera (exact model, firmware version read from its menu), which operating system, which looks, and which target sources they own (RAW + JPEG pairs from another camera, Lightroom profiles or presets, scans of their films, nothing).
2. **If it is a D40, D200, D750 or 645D**, everything is ready: follow [`d40/README.md`](d40/README.md), [`d200/README.md`](d200/README.md), [`d750/README.md`](d750/README.md) or [`645d/README.md`](645d/README.md). For a D750, the nine recipes load as they are; to aim at other targets or other tastes, redo the sessions and the analysis.
3. **Otherwise**, take the inventory in §0 of the method for their camera: what can be set in the menus, over USB (the manufacturer's PTP command table, libgphoto2, SDK documents), by file on the card, and whether the firmware is accessible (downloadable, encrypted or not, checksum). Write this inventory to a file with, for each fact, its source and level of evidence (verified, probable, hypothesis). Then propose the least risky route that suffices, and wait for their agreement.
4. **Work through the method**: targets (§1), scene measurement (§2), camera model from a test session (§4), recipe calculation (§5), loop on the camera (§6), table of measured deviations (§8). Reuse the repository's tools rather than rewriting everything: they were written for the D40 and the D750 and adapt more or less well. `d750_blocs.py` (JPEG / RAW registration, uniform blocks), `kodachrome.py`, `films_nb.py`, `fuji_lut.py` and `rendus.py` (targets) work for any camera that shoots RAW; `d750_modele.py` and `d750_analyse.py` assume a Picture Control and the author's five batches (named `lot1` to `lot5`, vignetting groups for their lenses: `d750_analyse.py`, at the top); `mesures_reelles.py` and `d750_standard.py` are wired to the author's folders and chart, and need rewriting. There is no generic tool for another camera's sensor → XYZ matrix: fit it on a chart (as `d750_standard.py` does) or compute it from camspec (`matrices_spectrales.py`).

## Rules (non-negotiable)

- **Nothing is written to a camera without the person's explicit "yes", for that specific write.** The write tools simulate by default: always run the simulation first and show what would be written.
- **Before any write: save the state** (slot contents, active setting); **after: read back** and compare with what was sent. Keep a history that lets you return to every state.
- **Firmware**: never flash a file that has not first run in an emulator or that is not byte-identical to a file already tested. Study recovery beforehand (what happens if the camera no longer boots?) and state the risk plainly. Never touch the boot code, the flasher or the kernel. If a patch has to go through the inter-processor link (V5 does: step 9, `d40/patchs/pipboy-9-programme-a.json`), it only modifies what goes over the wire in one specific case, it is replayed in the emulator on both sides, and the code added to the other processor stays dormant until it is called.
- **Put nothing proprietary in a repository**: no manufacturer firmware, no decompiled pseudo-code, no third-party LUT, profile or table. Publish fingerprints, measurements, computed settings, and the link to the official source. The tools that build patches (`d40/outils/pipboy.py`, `preglages_v1.py`, `programmes_a.py`) write the original bytes in clear into `d40/patchs/`: never commit their output as is (the repository keeps only the fingerprint). A modified binary is distributed only if the person decides so, stating that the manufacturer's rights remain theirs.
- **The person's photos stay with them**: do not put them in any repository or upload them anywhere. Raw camera readouts are shared only with the serial number erased (it is in the USB DeviceInfo).
- **State what is measured**: always separate "predicted" (calculated) from "measured" (JPEG output by the camera), with the median, the p90, the number of frames and the target. A deviation that will not come down is information: explain the format's limit rather than forcing it.
- Work in a folder outside the repository for images and heavy files (`--travail`, `<chantier>` in the commands).

## Repository map

| Path | What you will find |
|---|---|
| [`METHODE.md`](METHODE.md) | the general method, to be followed |
| [`d40/README.md`](d40/README.md) | D40: how it was done, building V5 from the official firmware, flashing, limits |
| [`d40/CARTE.md`](d40/CARTE.md), [`d40/NOTES-TECHNIQUES.md`](d40/NOTES-TECHNIQUES.md) | firmware map (each fact with its confidence level); full technical log of the project |
| `d40/patch.py`, `d40/patchs/`, `d40/fabriquer_v5.py` | patch the official firmware (original bytes verified by fingerprint), rebuild V5 |
| `d40/outils/`, `d40/emulateur/`, `d40/desassemblage/` | decode the tables, simulate the JPEG, build the patches, emulate the firmware, regenerate the Ghidra analysis |
| [`d750/README.md`](d750/README.md) | D750: loading the recipes, test sessions, white balance, measurement |
| `d750/outils/` | USB (Swift, macOS), analysis and measurement (Python) |
| `d750/recettes/` | recipes (`.json`) and loaded blocks (`.bin`), history of the author's camera |
| `d750/recherche/` | USB format of the Picture Control, session analysis, measured results |
| [`d200/README.md`](d200/README.md) | D200: firmware modified through data (V2 flashed), patches to apply to the official firmware with `d40/patch.py`, decoded 16-sector colour stage, image-engine emulator |
| [`645d/README.md`](645d/README.md) | 645D: Custom Image over USB (Pentax manufacturer mode), recipes, filter and curve measurement, firmware readout |

The research notes cite the author's `images/` folders (photos): the same commands apply to yours. The author's USB readouts of the D750 (settings, Picture Control before and after each write, logs) are in `d750/sondes/d750/usb/`, serial number erased: a starting point for understanding another camera. The same goes for the 645D in `645d/sondes/usb/`.

## Environment

- Python 3.10 or later: `pip install -r requirements.txt`.
- D750: macOS (ImageCaptureCore) and Swift (`xcode-select --install`). On Linux, libgphoto2 gives the same PTP commands, but the tools need rewriting.
- D40: `python3 d40/fabriquer_v5.py` stores the official firmware in `d40/firmware/` (outside git), where all the D40 tools look for it. Emulator: JDK 17 or later and `git` (`python3 d40/emulateur/d40emu.py --cloner verifier`). Disassembly: Ghidra and the ghidra-fr60 extension.
- Third-party sources (Fujifilm LUTs, agx-emulsion Status A, spektrafilm, Nikon SDK docs): fetch them yourself, see [`LICENCES-TIERS.md`](LICENCES-TIERS.md); the tools expect them as an argument or in an environment variable (`D750_SPEKTRAFILM`, `D750_LOOKS`).
- Quick self-tests: `python3 d750/outils/picture_control.py --self-test` (nothing else needed); `python3 d40/patch.py --self-test` and `python3 d40/outils/courbes.py --self-test` need the official firmware in `d40/firmware/`.
- System tools: `exiftool` (sorting sessions, D40 simulator), `unar` or `7z` (Nikon packages), Ghidra, JDK 25 and the ghidra-fr60 extension to regenerate the disassembly (`d40/desassemblage/regenerer.sh`).
