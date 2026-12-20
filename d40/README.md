# Nikon D40: the V5

A 2006 D40 that outputs five looks straight to JPEG (Hasselblad, Classic Chrome, Positive, Tri-X, HP5), with a Pip-Boy-style menu and real exposure programs. Flashed onto my camera in October 2026, in use since.

| "Préréglage" (Preset) menu entry | Name kept in the EXIF | Look | Measured deviation (median ΔE2000, p90) |
|---|---|---|---|
| Hasselblad | Soft | HNCS rendering of the Hasselblad X2D | 2.7 (3.8), 1 frame |
| Chrome | Vivid | Classic Chrome (JPEG from the Fujifilm X-T4) | 1.4 (2.7), 1 frame |
| Positive | More Vivid | Positive (Ricoh GR III) | 1.6 (2.8), 3 frames |
| Tri-X | Portrait | Tri-X 400, from a preset I bought and liked a lot | 0.5 (2.8), 4 frames |
| HP5 | Black And White | HP5+ (Ilford datasheet, grade 2 print) | 2.7 (4.6), 11 frames |

The menu also keeps Nikon (the original rendering) and Personnalisée (Custom); the photo records the preset in Nikon's "Optimise Image" field, which is recycled for the purpose. Measurements and caveats: [`../d750/recherche/resultats-mesures.md`](../d750/recherche/resultats-mesures.md) (D40 part).

Programs (in P only): Standard (Nikon's line), Sujet rapide (fast subject: wide open, 1/500 minimum), Portrait (wide open, 1/125), Street (f/5.6, 1/250), Profondeur (depth: f/11, 1/focal length), Piqué max (maximum sharpness: wide open + 2 EV, limited to f/5.6–f/8, 1/focal length). A program switches auto ISO on, with the maximum ISO set: the ISO rises to hold the aperture and the shutter speed.

## The Pip-Boy menu

These are **emulator captures**, not photos of the screen: the real V5 firmware runs on the computer ([`emulateur/`](emulateur/README.md)), and each image is its screen exactly as it displays it. The 27 captures and how to redo them: [`captures-emulateur-v5/`](captures-emulateur-v5/LISEZMOI.txt).

| | |
|---|---|
| <img src="captures-emulateur-v5/pipboy-00-infos.png" width="320" alt="shooting info screen, in green"> | <img src="captures-emulateur-v5/pipboy-01-prise-de-vue.png" width="320" alt="SHOOTING tab: Preset, Program, Auto ISO"> |
| Shooting info screen | SHOOTING tab |
| <img src="captures-emulateur-v5/pipboy-03-preglage.png" width="320" alt="Presets: Nikon, Hasselblad, Chrome, Positive, Tri-X, HP5, Custom"> | <img src="captures-emulateur-v5/pipboy-05-programme.png" width="320" alt="Programs: Standard, Fast subject, Portrait, Street, Depth, Maximum sharpness"> |
| The presets, one per look | The exposure programs, in P |
| <img src="captures-emulateur-v5/pipboy-02-aide-preglage.png" width="320" alt="help for the Preset menu"> | <img src="captures-emulateur-v5/pipboy-13-si-trop-sombre.png" width="320" alt="Auto ISO, If too dark: Lower the shutter speed, Raise the ISO, Underexpose"> |
| The "?" help for each entry | Auto ISO: what to do if the scene is too dark |

## How it was done

The detail, day by day and proof by proof: [`NOTES-TECHNIQUES.md`](NOTES-TECHNIQUES.md); the firmware map: [`CARTE.md`](CARTE.md).

1. **The firmware is at Nikon, in the clear.** Two processors: B (4 MB: image, interface, files, USB) and A (256 KB: exposure, flash, dial). Each file ends with a CRC16 XMODEM; the camera also checks the size and a signature. Nothing else: a modified file with the right CRC is accepted.
2. **The map**: disassembly with Ghidra and the ghidra-fr60 extension (Fujitsu FR processor, µITRON kernel), symbols named and checked one by one ([`desassemblage/`](desassemblage/), `regenerer.sh` rebuilds everything from the binary). We found the 28 tone curves (format decoded, re-encoded byte for byte), the colour matrices, a correction stage with 16 hue sectors, the settings of each preset, the texts and the menus.
3. **The probes**: two "data-only" firmwares that change tables in a recognisable way, photographed, to establish what each table does (for example the order and angle of the 16 hue sectors).
4. **The simulator** ([`outils/simulateur.py`](outils/simulateur.py)) recreates the D40's JPEG from a NEF, with the original or patched tables: 0.9 to 2.8 ΔE against the real JPEGs. The looks are computed on it: matrices per white balance, a 12-bit curve with a film shoulder, hue sectors, YCbCr matrix ([`outils/recettes_v1.py`](outils/recettes_v1.py), recipes in [`recettes/v1/`](recettes/v1/), measured renderings in [`recettes/mesures/`](recettes/mesures/)).
5. **The emulator** ([`emulateur/`](emulateur/README.md)) runs the real B firmware on the Mac (boot, kernel, 24 tasks, menus, keys, screen captures), and A's exposure chain. Every patch goes through a battery of scenarios there before any flash.
6. **The patches** ([`outils/pipboy.py`](outils/pipboy.py), [`outils/preglages_v1.py`](outils/preglages_v1.py), [`outils/programmes_a.py`](outils/programmes_a.py)): a 200-byte hook in the loading of the image-processing chip replaces the matrix, sectors and curve when one of the five presets is chosen (in P, S, A, M); the Pip-Boy menu is made of rewritten texts, palettes, glyphs and menu lists; the programs go through a byte that B already sends to A: step 9 diverts the preparation of the copy sent to A (`liaisonA_preparer`, `0xA9516`) to slip the program into it, in P only, and 230 bytes added to A stay dormant until B asks for them.

## Building the V5 from the official firmware

The repository contains no byte of Nikon's firmware: only the replacements, and the sha256 fingerprint of each original zone to check that you are starting from the right file.

1. Download from Nikon (accept their terms):
   - **firmware A 1.12**: <https://downloadcenter.nikonimglib.com/en/download/fw/6.html> (`F-D40-V112W.exe`);
   - **firmware B 1.11**: <https://downloadcenter.nikonimglib.com/en/download/fw/119.html> (`d40v111en.exe`).
   These are self-extracting RAR archives: `brew install unar` (or 7-Zip) opens them without running anything. The script also accepts the already extracted `.bin` files (`AD400112.bin`, `BD400111.bin`).
2. Run:
   ```
   python3 d40/fabriquer_v5.py F-D40-V112W.exe d40v111en.exe
   ```
   It checks the originals (Nikon's sha256), stores them in `d40/firmware/` (outside git), applies [`patchs/a-programmes-112.json`](patchs/a-programmes-112.json) to A and [`patchs/v5-programmes.json`](patchs/v5-programmes.json) to B, and checks the result:

   | File | CRC | sha256 |
   |---|---|---|
   | `d40/build/V5/1-en-premier-processeur-A/AD400112.BIN` | `ee7d` | `45a686a71b65d964390c3d6d1095fd6e9bd5467d87bfa55b34e663b3ac8f9df2` |
   | `d40/build/V5/2-ensuite-processeur-B/BD400111.BIN` | `14b3` | `bfa6eb0b0e528cbc4bed37ff12c884b95029d1e5d85093e0dc43bb58c9efd1ba` |

   Exit code 0 only if both fingerprints are those of the V5 that was flashed and tested. The same files are in the `d40-v5` release, provided for convenience: it is modified Nikon firmware, without warranty, and the rights remain Nikon's.

## Flashing

**Risk**: modified firmware can make the camera unusable. B can be reflashed as long as the camera boots; for A, there is no recovery route via the card (study: [`recherche/etude-a/`](recherche/etude-a/)). The patch for A was replayed in the emulator (12 checks out of 12, including 120 exposure cases) and flashed onto my camera, but the emulator does not prove everything (the two processors never run together in it). Only do this if you accept losing the camera.

1. Check the version: CONFIG › Firmware version must show **A 1.12 and B 1.11** (Nikon's latest; otherwise, do the official update first).
2. EN-EL9 battery fully charged. Card formatted in the camera.
3. **A first**: copy `1-en-premier-processeur-A/AD400112.BIN` alone to the root of the card, CONFIG › Firmware version › Update › Yes. Do not switch off during the update. The camera must then work **exactly as before** (the code added to A does not run with Nikon's B): take a photo in P to check.
4. **Then B**: card reformatted with `2-ensuite-processeur-B/BD400111.BIN` alone, same procedure.
5. Check: the menu is green on black, the SHOOTING tab offers Preset and Program; a photo in P with each preset.

**Going back to Nikon**: first Program › Standard (a V5 B with a Nikon A would read a minimum shutter speed outside the table), then flash the official files, A then B, using the same procedure.

## Known limitations

- The looks only apply in **P, S, A and M**; in Auto mode and in the scene modes, the rendering stays Nikon's. The programs only act in **P**.
- The Pip-Boy menu is written **in French**: in the other languages, the new entries keep Nikon's old labels, and the words in the banner remain in French. The Retouch menu is removed.
- **HP5**: 0.11 EV too bright, because of a gain that Nikon's Black and White mode adds; **Hasselblad**: the target's slightly tinted white is not reproduced, by choice; under mixed light, Nikon's auto white balance may pick a different matrix from the one intended. Fixable in a V6.
- **Profondeur** (Depth) does not reopen to f/8 when the ISO hits its ceiling: the shutter speed then drops below 1/focal length.
- "Si trop sombre" (If too dark) can be set but does not act yet.
- No grain or halation: the D40 has nothing for that.

## The folder

| Path | Contents |
|---|---|
| `patch.py` | apply a patch file to the official firmware (original bytes checked, CRC recalculated); `--self-test` |
| `fabriquer_v5.py` | rebuild the V5 and check it |
| `patchs/` | all the patches of the project: `v5-programmes.json` (B of the V5) and `a-programmes-112.json` (A), then each step on its own (`pipboy-1` to `-9`, `preglages-v1`, `v1`, fallback `v1-sans-bandeau`, probes, Classic Chrome and HNCS trials) |
| `outils/` | decode and re-encode the tables (`courbes.py`, `chaines.py`, `menus.py`, `palette.py`, `icones.py`, `liaison_a.py`), simulate the JPEG (`simulateur.py`, `matrices_spectrales.py`), measure the renderings (`rendus.py`, `films_nb.py`, `fuji_lut.py`), write the recipes and the patches (`recettes_v1.py`, `preglages_v1.py`, `pipboy.py`, `programmes_a.py`, `sonde_secteurs.py`) |
| `emulateur/` | the emulator of both processors and its scenarios (GPL-3.0 licence, see [`../LICENCES-TIERS.md`](../LICENCES-TIERS.md)) |
| `desassemblage/` | symbols, tables of the screens and of the A/B link, Ghidra scripts; the pseudo-C is not published, `regenerer.sh` rebuilds it |
| `recettes/` | measured renderings (`mesures/`) and data for the five looks (`v1/`) |
| `recherche/` | studies: emulation, processor A and recovery, programs, real screen, critical reviews |

Prerequisites besides Python: `unar` or 7-Zip (Nikon packages), `exiftool` (simulator), JDK 17 or later (emulator), Ghidra, JDK 25 and the ghidra-fr60 extension (disassembly). The D40 tools look for the official firmware in `d40/firmware/` (stored there by `fabriquer_v5.py`). Those that build patches (`pipboy.py`, `preglages_v1.py`) write the original bytes in the clear, on your own machine: do not republish their outputs as they are.
