# D40 firmware — R&D

An R&D project just for fun, opened in October 2026: getting Thomas's Nikon D40 to do things Nikon never planned ("film" looks inside the camera, a Pip-Boy-style interface). Starting point: Latent Studios' firmware for the Canon 5D (https://latentstudios.art/firmware/), which develops photos in-camera with The Ritual's films.

## First flash and picking up again in the cloud (October 2026)

**Flashed**: `build/v1-sans-bandeau/BD400111.BIN` (the fallback). The camera boots and the menus work, but **the screen does not look like the emulator**: navy blue background and a light-coloured column instead of black, sub-screen lines filled with green (text unreadable), info screen on a light background. Video: `doc-youtube/2026-10_131700.mp4` (outside the git repo); one frame per second, straightened: `sondes/v1/ecran-video/s01.jpg` to `s47.jpg` (s14 = Programme sub-screen). **Cause found** ([`recherche/ecran-reel-composition.md`](recherche/ecran-reel-composition.md)): the menus have two colour sets, chosen by SETUP › Info display format (Classic = set 0, Graphic or Wallpaper = set 1, `style_courant` `0x4C1C2`). The Pip-Boy only recoloured set 1, the emulator's (`0x83CED0FF = 0x51`); Thomas's camera is in Classic. On top of that, `pipboy.py` turns `range(0x21, 0x42)` green, which accidentally includes 0x22, the background of the sub-screen lists in Classic: green on green. With `poke8 0x83CED0FF 0x00`, the emulator reproduces the video (`recherche/ecran-reel/planche-boitier-vs-emulateur.png`). Leads: set the camera to Graphic (no flashing, but the Graphic info screen has a light JPEG background, not emulated); force set 1 (2 bytes, `0x4C1CE`: `C0 04` → `C0 14`, tried in the emulator, `recherche/ecran-reel/essai-style1.json`); replace the background JPEG `0xDFBB2`. Nothing to reflash until all scenarios pass in both styles.

**Fixed in October 2026 (cloud session)**, Thomas's choice: everything in Graphic style, the one in the mock-up. Step 6 of `outils/pipboy.py` (`patchs/pipboy-6-style.json`, 3 patches): `style_courant` always returns 1 (`0x4C1CE`, `C0 04` → `C0 14`), the info screen always takes style 1 (`0x9B874`, `EC 02 C0 00` → `9F A0 C0 10`), and the background JPEG `0xDFBB2` becomes a black background (Y 16, Cb Cr 128) with headers byte-for-byte identical to the original (DQT, SOF0 4:2:2, DHT, SOS), 6,591 bytes then zeros up to 0x2602. Entry 0x22 is handed back to Nikon (the menus forced to Graphic do not use it: probe of the 35 screens of the `pipboy` and `secours` scenarios). The emulator takes `--style classique|graphique|fond|tous` (default `classique`, the camera's setting). Result: 30 scenarios out of 30 (8 scenarios × 2 firmwares × 2 styles, minus `pipboy` on the fallback), and the 131 captures are pixel-identical between Classic and Graphic, and to the Graphic captures from before the fix; before / after board: `recherche/ecran-reel/planche-correction-style.png`. **The only part that cannot be verified in the emulator**: the decoding of the new JPEG by the camera's codec. If the codec refuses it, `FUN_000690a4` gives up after 500 ticks (`twai_flg`, `R13 = 0x1F4`) and returns 5: a garbled background is possible, no hang [V for the code]. Leads ruled out: recoloured Classic info screen (palette roles noted: 0x6E panel, 0x71-0x74 digits, 0x22 and 0x76 column, 0x7E Adjust-mode background, 0x86 selected cell; probe scripts not kept).

**Feedback from the camera, October 2026, afternoon** (corrected V1 flashed: "it works, the profiles look nice"):
- **Navigation**: with the tabs laid out horizontally, ▲▼ to change them and ◀ to go back to them could not be guessed. Step 7 of `outils/pipboy.py` (`patchs/pipboy-7-navigation.json`): on the banner, ◀ ▶ change tab (banner order, looping), ▼ or OK enter the list, ▲ does nothing; ▲ on the real first line of a top-level list (visible line `+0xC` and scroll `+0xE` of the menu at 0) goes back up to the banner; ◀ always takes you back there; the sub-screens keep Nikon's navigation (▲ at the top loops to the bottom). Cost: in the top-level lists, ▲ at the top no longer loops to the last line (Firmware version is reached with ▼). Two diverted entries: `0x131F8A` (keys at tab level, only caller `menu_action_131636`) and `0x132286` (list level, filtered on the return address `0x131F78` of the top-level lists); code at `0x40F000`. Key codes noted in the emulator: ▼ `0x1000`, ▲ `0x2000`, ◀ `0x4000`, ▶ `0x8000`, OK `0x20000000`. The `v1-sans-bandeau` fallback has neither step 5 nor step 7; `preglages_v1.py build` now rebuilds it (unchanged byte for byte). Emulator: `onglet <n>` command (▶ or ▼ depending on the firmware) and `navigation` scenario.
- **Info-screen digits** unreadable (photo `sondes/v1/photo-ecran-infos-chiffres.jpg`): Nikon draws each digit in two passes, the "8" ghost (filled with 0xBB, 0x91 for the counter, outlined by a contour structure passed as the last parameter) then the value, **filled with 0, the palette's black** (in P; 0x94 in other modes), outlined with 0x01. Dark on Nikon's light grey JPEG background; on our black background, solid green 8s and black holes [V, `FUN_0009fd66`, `FUN_0009f2d0`, `FUN_000a06f0`]. Step 8 (`patchs/pipboy-8-chiffres.json`): diverted entries of `FUN_0007b59e` (digit string; colour at `@(R15+0x10)`, outline at `+0x18`) and `FUN_0007b9c8` (glyph; `+0x0C`, `+0x14`), called only by the info screen; fill 0 → 0x94 (green), ghosts 0xBB and 0x91 (very dark green) without outline. The 92 call sites rewrite colour and outline before each call (verified on the disassembly): the stack tweak does not spill over. Code at `0x40F100`. Board: `recherche/ecran-reel/planche-chiffres.png`.
- **Adjust mode** (info button) and its choice lists: recoloured by the palette (step 1; entries 0x86-0x88, 0x8C, 0x97-0xA2, 0xAC, 0xB0, absent from the 35 probed menu screens): black backgrounds, green values, selected cell green, bottom-bar text in black. 0x17 (text of the selected cell) is left to Nikon (screens of the fallback route). `ecran-infos` scenario.
- Still seen on the photo: the warning banner ("Subject is too dark") is light grey; the emulator does not show it (alert sent by the A).
- **Flash** raised that does not fire: investigation in the code of both processors, no modification of the B writes the bytes the A uses for the flash (mode by command 0x13, block `0x83CE9816`; built-in flash TTL / Manual `0x83CE9756` and compensation `0x83CE9757` in the block of command 0x05, which our patches only touch at bit 7 of `0x83CE974F`, like Nikon's action `0x136454`); in P, `flash_modesPSAM` has no "off" [V]. Probable causes outside the firmware: CUSTOM › Built-in flash set to Manual at low power, compensation at −3, hot shoe or contacts, failure. Note: in Simple menus, the Built-in flash and Flash compensation custom settings are hidden (SETUP › Menus › Full). Tiebreaker: reflash the original.

**Study of processor A, October 2026** (before any flash of the A; reports in [`recherche/etude-a/`](recherche/etude-a/)):
- **Recovery: no fallback route independent of the A.** The A is updated by the A in place (its link, its task 2, a flasher stored in its own flash and rewritten each time); the B, for its part, does not start its interface without a live A (and has no arrows without it). A modified A that no longer boots = camera lost as far as the card is concerned; what remains is hardware reprogramming (serial mode of the Fujitsu-flash FRs, chip and pins not identified) or the motherboard. An A that crashes later remains recoverable if the update can be launched before the crash.
- **Emulation of the A: the exposure chain runs off the camera.** P function called directly, identical to the factory line (14 checks); a "Fast subject" line added by `patch.py` and played as is; link on the A side (0x05 received, 0x14 sent); boot up to the kernel and 5 tasks. `python3 emulateur/d40emu.py a-verifier`: 8 out of 8 that evening, 12 out of 12 with the programme lines (below).
- Nikon's A 1.12 firmware retrieved (`firmware/AD400112.bin`, sha256 `0cc92921…0394`).
- Rules for a patch of the A, if one is made: never touch reset, kernel, vectors, link, task 2, copier `0xF8000`, flasher `0xF3000`–`0xF3AFF`, interrupt `0xC0444`; code only in the free 7.2 KB; modified code **dormant by default**, activated by the B at run time, never at boot; stages: original A reflashed, A modified in data only with a marker version, return to the original, then the code.

**Real Programme, worked out in the emulator (October 2026, evening; nothing flashed).** Lines validated by Thomas. His camera shows A 1.12 and B 1.11 (SETUP › Firmware version, re-read by Thomas in October in the evening), Nikon's latest version: the V5's A therefore starts from 1.12 (`patchs/a-programmes-112.json`; `patchs/a-programmes.json` remains for an A 1.11). **Thomas's decision, October evening**: we flash V5, A then B; Programme acts only in P. Files, rebuilt by `python3 outils/preglages_v1.py build`, in `build/V5/` (`LISEZMOI.txt`): `1-en-premier-processeur-A/AD400112.BIN` (patched A 1.12, CRC `ee7d`, sha256 `45a686a71b65d964390c3d6d1095fd6e9bd5467d87bfa55b34e663b3ac8f9df2`, differences from Nikon: the two hooks, the code at `0xF2400` and the CRC) and `2-ensuite-processeur-B/BD400111.BIN` (V4 + step 9, CRC `14b3`, sha256 `bfa6eb0b0e528cbc4bed37ff12c884b95029d1e5d85093e0dc43bb58c9efd1ba`).

| Programme (in P) | Target aperture | Minimum shutter speed of auto ISO |
|---|---|---|
| Standard | Nikon's line | user's setting |
| Fast subject | wide open | 1/500 |
| Portrait | wide open | 1/125 |
| Street | f/5.6 | 1/250 |
| Depth | f/11 | 1/focal length (35 mm equivalent) |
| Max sharpness | wide open + 2 EV, bounded to f/5.6–f/8 | 1/focal length |

A Programme switches the A's auto ISO on, with the user's maximum ISO: the ISO rises to hold the aperture and the speed; at the ceiling, the speed drops below the minimum speed, as with Nikon's auto ISO.
- **Transport** (no new exchange between the processors): the auto ISO byte of block 0x05 (B `0x83CE974F`, A `0x3D25B`). Step 9 of the B (`patchs/pipboy-9-programme-a.json`, code at `0x40F200`, 4 diverted entries): in the single copy sent to the A, bit 7 set to 1 and low nibble set to 8 + Programme (9 to 13); the A's 0x06 echo, which Nikon copies back into the B's block, takes the B's byte again; choosing a Programme or Reset sends command 5. The menu's auto ISO setting is never modified.
- **A** (`outils/programmes_a.py`, `patchs/a-programmes.json`): 230 bytes at `0xF2400` (free in 1.11 and in 1.12, far from the flasher and the keys) and two hooks, the constant of the factory-line call in the P function (`0xC60F4`, 4 bytes) and the read of the auto ISO minimum speed (`0xC452A`, 8 bytes). Low nibble 0 to 7 (all the values Nikon's B sends): Nikon's code, unchanged. Nothing at boot, nor in the link, the update or the kernel. In 1.12, same code, hooks shifted by 0xF6 bytes (verified word by word).
- **Checks**: `a-verifier` 12 out of 12, including 120 exposure cases per version (the 20 Standard cases return exactly the values of Nikon's A; played on Nikon's A, the same cases fail: counter-test); the patched As boot in the emulator up to the kernel; of the 14 reads of `0x3D25B` in the A, 13 read bit 7 or the maximum ISO, only one reads the low nibble (the one we divert). B side: `programme-a` (22 checks: what goes on the wire, the echo, Reset) and `programme-a-demarrage`, with the matrix of all scenarios.
- **Restart**: at boot, the B re-reads its custom settings from flash (`0x83CED254`, block 3) and sends them back to the A (`FUN_0004044c`: commands 1, 7 and 5). The emulator did not go through there (pin `0x50000105` bit 1 read as 0): `entree` scenario command to force it, and the fake A fixed (when both processors send a command at the same time, the A's goes through and the B sends its own again: the fake A counted the lost attempt and answered it, hence a loop). With a Programme active before power-off, the user's auto ISO byte comes out of boot intact and the A receives the Programme; on Nikon's B, the same scenario fails.
- **What the emulator does not prove**: the A and the B never run together in it (each faces a fake); no real metering or shutter; the emulated A boots only up to the kernel and 5 tasks. The study's risk remains whole: an A that no longer boots means the camera is lost.
- **In P only** (Thomas's request): the B slips the Programme into the copy sent only if the block's mode (low nibble of `0x83CE974D`) is 0, P. Turning the dial changes that nibble and makes Nikon send command 5 (`FUN_0004c2b0` → `FUN_001342a0` → `FUN_00138546`, verified in the emulator): in S, A, M and in scene modes, the A receives the user's byte as is, Nikon's behaviour. What remains is a short moment, between the dial click and the arrival of command 5, when the A keeps the previous byte. The A did not change for this.
- **Known limits**: Depth does not reopen to f/8 at the ISO ceiling (the speed drops below 1/focal length); never keep the V5 B with a Nikon A (Portrait and Depth would read a minimum speed outside the table, `0x403E`, absurd): go back to Standard before going back to the original A. The patched A with a B without step 9 (Nikon, V1 to V4), for its part, is dormant: those Bs never send 9 to 13.
- **Flash order** (a single camera; battery full; each time a card with only that file at the root, the B going before the A if there are two): first the A, with the current B in place: the new code never runs (a B without step 9 does not send 9 to 13), the camera must work exactly as before, take a photo in P to check; then the B, which turns the Programmes on. The "Nikon's A reflashed first" stage, proposed earlier, is abandoned: it does not remove the risk specific to the modified file.

**Photo test of V1, October 2026** (batch DSC_6258 to 6316: 53 JPEGs, 38 NEFs up to 6301; boards, EXIF and comparison in `sondes/v1/test-10/`). Presets read from the EXIF (recycled Optimise Image field): Soft = Hasselblad, Vivid = Chrome, More Vivid = Positive, Portrait = Tri-X, Black And White = HP5; in Auto mode (programme "Not Defined"), Nikon rendering, our presets applying only in P, S, A and M.
- **Blue cast** (especially 6312, 6313, 6316 in Positive, and already 6280, 6281 in Auto): Nikon's auto white balance in mixed light. It corrects a warm lamp (blue × 2.2 to 2.4) and the areas lit by cool light turn blue. Present in the camera's JPEG in Auto mode (Nikon rendering) and in the simulated Nikon rendering of NEF 6280; Positive does not make it worse (R/B 82/81 against 85/83). Identical coefficients over several consecutive shots are normal (same thing on the October probes, Nikon firmware). Lead: a "warm" auto white balance in the hook, which corrects only part of a tungsten light.
- **Flash**: fired on the 23 shots from 6279 to 6305 (Flash field = 29, "Fired, TTL", in Auto as in P), and the images are properly lit by the flash (6300 to 6305). All the following shots have Flash = 0 (not raised). Nothing in this batch shows a raised flash that does not fire. If the flash has not fired since, it is the hardware or a setting, not the command: tiebreaker, redo the test with the original firmware.
- **Programme**: no effect, as expected since V1 (the exposure calculation is in processor A, never modified). Making it real requires patching the A: see `recherche/programmes-expo-iso-auto.md` (route 2, generic line); the safety of flashing the A has not yet been studied.

**To run everything**:
- Python 3 with `pillow numpy scipy rawpy colour-science`;
- the emulator: a JDK 17 or later and `git`, then `python3 emulateur/d40emu.py --cloner verifier` (clones `nikon-firmware-tools` and compiles in `~/Library/Caches/d40-emulateur`, or `--travail <dossier>`);
- the Ghidra pseudo-C of the two processors is not published (decompiled Nikon code): `desassemblage/regenerer.sh` writes `d40-tout.c` (B) and `a-tout.c` (A), each function preceded by `//@@ adresse nom appelants:`; it requires Ghidra;

## Versions (numbering fixed in October 2026)

Each flashed file gets a number. The folders `build/v1/` and `build/v1-sans-bandeau/` keep their historical name (renaming planned with the repo reorganisation): they always contain the **latest** version.

| Version | Content | File, CRC, sha256 | Flashed |
|---|---|---|---|
| V1 | Pip-Boy menu, 6 presets, Programme and If too dark stored (no effect) | fallback without banner, `e950`, `49b40233…` | October morning: navy-blue menus and green on green (camera in Classic) |
| V2 | V1 + menus and info screen forced to Graphic, black JPEG background | with banner, `d0c2`, `7b9ee70f…` | October: "it works" |
| V3 | V2 + banner navigation (◀ ▶ between tabs, ▲ at the top of a list) | with banner, `eecb`, `8e6d2604…` | October: navigation validated; info-screen digits unreadable; test batch DSC_6258-6316 |
| V4 | V3 + readable info-screen digits, Adjust mode recoloured | `build/v1/`, `2a61`, `4adb3b3e…`; fallback `b0eb`, `78a8b5d1…` | no |
| V5 | V4 + real Programme, in P: patched A 1.12 then B with step 9 | `build/V5/`: A `ee7d`, `45a686a7…`; B `14b3`, `bfa6eb0b…` | October evening, A then B: "everything seems OK"; real-conditions test in October |

## History: V4 (October 2026)

**The file** (rebuilt in October 2026 after the first flash): `build/v1/BD400111.BIN`, CRC `2a61`, sha256 `4adb3b3e28660c251ffa5c57321cca229ce2635fc99823a3cf035cb7dda61cf8`, 171 patches (banner navigation, info-screen digits and Adjust mode included; versions flashed in October: `7b9ee70f…` CRC `d0c2`, then `8e6d2604…` CRC `eecb`). Away from the Mac, the DIN Condensed font is missing: `pipboy.py` then takes steps 2 to 5 from `patchs/` (same bytes) and only recomputes steps 1 and 6. It is rebuilt identically (same sha256) by `python3 outils/preglages_v1.py build`. **The instructions**: `tutos/flash-v1.html`, with the flash, the checklist at first boot, the photo test protocol (scenes A to D, filing in `sondes/v1/`) and the return to the original.

**Fallback**: `build/v1-sans-bandeau/BD400111.BIN` (CRC `b0eb`, sha256 `78a8b5d1b1c244a0c8341ebc90b1e94ea84a5b7046d24f0420324e1536c7f008`, 150 patches: V1 without steps 5 and 7, digits included; the one flashed on the October morning was `49b40233…`, CRC `e950`). It is the same V1 without the menu's step 5 (`patchs/v1-sans-bandeau.json` = `patchs/v1.json` minus `patchs/pipboy-5-onglets.json`, no overlap). To be flashed only if the tab banner, the most recent menu code, causes trouble on the camera.

**Content**:
- Pip-Boy menu, with the tabs as words in a banner;
- menus and info screen always in Graphic style, on a black background, whatever SETUP › Info display format says;
- navigation that follows the banner: ◀ ▶ between tabs, ▼ or OK to enter, ▲ at the top of a list to go back up to the banner;
- readable info screen: solid green values on very dark "8" ghosts, Adjust mode on a black background;
- 7 presets; the 5 measured looks have the 16-sector stage, a film shoulder, moderately high sharpening and neutralised Nikon settings;
- the white balance is read from each photo's metadata;
- Programme and If too dark are stored and reset to zero by Reset, without yet acting on exposure;
- the fallback route (Firmware version, update) is left to Nikon's code.

**Checks replayed on this exact file**: see "V1: final build checks" below. **Critique**: [`recherche/passe-critique-v1.md`](recherche/passe-critique-v1.md) (what I missed and corrected) and [`recherche/revue-critique-v1-firmware.md`](recherche/revue-critique-v1-firmware.md) (risks specific to the camera, independent review). None of this V1 had yet run on a real camera.

History of the flashes: the two hue-sector probes (October 2026, data only), the camera booted and shot normally ("Probe 1: result", "Probe 2: result").

**Emulator** (October 2026): [`emulateur/`](emulateur/README.md), the real B firmware runs on the Mac (boot, menus as PNG, keys, test of a code hook). `python3 emulateur/d40emu.py --cloner verifier` (first time), then `verifier`: 4 checks OK, code 0. No emulated shooting.

**The complete firmware map is in [`CARTE.md`](CARTE.md)** (October 2026): file layout, boot, kernel and tasks, update, texts, menus, USB, image processing (curves, matrices, colour modes, presets and scene modes), wallpaper, palette and icons, A firmware (exposure, flash, dial), link between the two processors. Each fact there carries its confidence level. This README keeps the history and the recipes; where they differ, the map is authoritative.

Tools (all with `--self-test`):
- `patch.py`: patch A or B, CRC recomputed;
- `outils/chaines.py`: the texts in the 15 languages;
- `outils/menus.py`: the menu tree and the screen functions;
- `outils/liaison_a.py`: the 48 commands of the link with processor A;
- `outils/courbes.py`: the 28 tone curves, and the encoding of a film curve;
- `outils/palette.py`: the interface palette;
- `outils/simulateur.py`: the D40's JPEG rendering simulated from a NEF, original or patched firmware;
- `outils/matrices_spectrales.py`: the D40's colour matrices computed from its spectral sensitivities;
- `outils/rendus.py`: looks of other cameras (HNCS, Positive Film, Classic Chrome…) measured on RAW+JPEG pairs and brought back to the D40;
- `outils/films_nb.py`: Tri-X and HP5 (Kodak and Ilford data sheets, grade 2 print; Tri-X preset read and checked on Thomas's exports);
- `outils/recettes_v1.py`: writes `recettes/v1/<nom>.json` (6 presets) and the comparison board;
- `outils/figures_v1.py`: the V1 figures of the looks (1920 × 1080, for the video);
- `outils/pipboy.py`: builds the patches of the Pip-Boy menu (colours, texts, tabs, menus and code) and `patchs/menu-pipboy.json`;
- `outils/preglages_v1.py`: the V1 presets (two hooks in the shooting path: look, then sharpening, saturation and tones; 5 looks) and `build/v1/`;
- `desassemblage/regenerer.sh`: Ghidra end to end.

**D750** tools (Picture Control over USB, firmware; detail and evidence: [`recherche/d750-picture-control-usb.md`](../d750/recherche/d750-picture-control-usb.md)):
- `outils/references.sh`: installs everything, once (Mac or cloud): Nikon SDK docs in `references/` (outside git, index `references/README.md`), third-party repos and Capstone in `~/Library/Caches/retro-ingenierie-boitiers/`, D750 firmware extracted if placed in `…/retro-boitiers/firmware/`;
- `outils/d750_ptp.swift`: reads the camera's Picture Controls over USB (read-only), results in `sondes/d750/usb/`;
- `outils/d750_ecrire.swift`: writes or erases a custom Picture Control (C-1 to C-9), curve included; simulation by default, `--ecrire` to write;
- `outils/d750_seance.py` + `outils/d750_seance.swift`: calibration session over USB; the plan makes one shot per test Picture Control (`--lot portrait` for the short batch on a face, `--lot complement`, `--lot v1` for checking the v1 recipes, `--lot v2-<K>` for control batch no. 2), the session writes it into C-9, fires the shutter, brings back NEF + JPEG, then puts C-9 and the active Picture Control back as before; `ranger` sorts the files according to the Picture Control name noted in them;
- `outils/d750_blocs.py`, `outils/d750_modele.py`, `outils/d750_analyse.py`, `outils/d750_cibles.py`, `outils/d750_figures.py`: analysis of the sessions (each JPEG against its NEF, uniform blocks), model of the camera's processing, choice of bases, recipes [`recettes/d750-v1/`](../d750/recettes/d750-v1/); report [`recherche/d750-analyse-seances.md`](../d750/recherche/d750-analyse-seances.md);
- `outils/mesures_reelles.py`: real deviations of the looks (camera JPEG against the target) on the D750 v1 test and the D40 test of October 2026, Tri-X v2 ([`recettes/d750-v2/`](../d750/recettes/d750-v2/)), before / after boards for the video; report [`recherche/resultats-mesures.md`](../d750/recherche/resultats-mesures.md);
- `outils/d750_lot_v2.sh`: control batch no. 2 (19 shots, six colour temperatures in a row; `--bibliotheque`: 10 shots on the library for the blog page), first re-reads C-1 to C-9 and stops if the camera differs from the history, then loads Tri-X v2 into C-7; protocol [`recettes/d750-v2/`](../d750/recettes/d750-v2/README.md);
- `outils/d750_historique.py`: rebuilds [`recettes/d750/HISTORIQUE.md`](../d750/recettes/d750/HISTORIQUE.md) (contents of C-1 to C-9, all writes, previous block to go back) from the logs of `d750_ecrire.swift`; `--comparer` compares a reading of the camera with the history;
- `outils/figures_page_blog.py`: images for the blog page (library only): starting point, targets, then camera JPEGs from batch no. 2; instructions `recherche/figures/page-blog/LISEZMOI.md`;
- `outils/picture_control.py`: NCP / NP2 files, and the D750's USB block (`ptp` to decode a reading, `bloc` to build a write from a `recettes/d750/*.json` recipe);
- `outils/d750_firmware.py`: opens the official firmware (`.dmg`, decryption, CRC), PTP table, disassembly.

## What we know (verified in October 2026)

**No existing project for the D40.** Nikon Patch (Simeon Pilgrim) covers the D3100 and later models, plus the D300 and D300s, but not the D40.

**The firmware is hosted by Nikon and is not encrypted.**
- Source: https://downloadcenter.nikonimglib.com/en/download/fw/119.html (package `d40v111en.exe`, self-extracting RAR archive, opened with `unar`).
- `firmware/AD400111.bin`, firmware A v1.11, 256 KB, sha256 `ff96a874d3a22f9c18c610bd5bf55f4e6a53603c865fdb8e913a1d53591db5c9`. Readable header "D40 Firmware A Copyright Nikon Corp.".
- `firmware/BD400111.bin`, firmware B v1.11, 4 MB, sha256 `b9df48d461e875dce4ba84da88164af170dfc48ad9f7674859623bad0401032e`. This is the main program: 19,332 plain-text strings, menus in about ten languages.
- Fujitsu FR processor, Softune REALOS/FR (µITRON) real-time system, judging from the strings. It is the same family as the one disassembled by Simeon Pilgrim (`nikon-firmware-tools` on GitHub).
- Update v1.12, the only one still at the top of the page at Nikon, contains only the A firmware.
- List of strings: `strings -n 3 firmware/BD400111.bin`.

**The D40 officially accepts a custom tone curve, sent over USB.**
- Firmware help text: "Custom: Apply a user-defined tone curve that can be created using Camera Control Pro software."
- The B firmware contains the table of USB (PTP) commands with their functions. `0x90C5` (CurveDownload, read the curve) and `0x90C6` (CurveUpload, send it) are listed there, at offset `0x99f1c`: the command code on 2 bytes, 2 zero bytes, then the function address on 4 bytes. For `0x90C6`, this address is `0x0008510E`.
- libgphoto2 knows both commands and the curve format (`camlibs/ptp2/ptp.h`, `PTPNIKONCurveData`): 6-byte preamble, start and end of the X and Y axes, midpoint (integer and decimal parts), then up to 19 points (X, Y) from 0 to 255. Reading works (special file `curve.ntc`), but sending is not written (`nikon_curve_put`: `/* not yet */`). It is the only piece left to write.
- Camera side: Setup › USB › MTP/PTP, then Optimise Image › Custom › Tone comp. › Custom.

**A modified firmware can be made valid.**
- The A and B files end with a CRC16 XMODEM (polynomial 0x1021, initial value 0) computed over the whole rest of the file, written big-endian. Verified on both original files.
- The camera looks for `AD40????.BIN` and `BD40????.BIN` at the root of the card (`A:\`).
- The firmware update messages contain none of the "same or older version" kind. There are, however: low battery, "CANNOT UPDATE FIRMWARE USING THIS TYPE OF BATTERY" and "Update failed. Contact Nikon-authorized service representative." What the camera checks before writing has now been read in the code (October): exact size, signature "Q330FirmwareSignature", CRC. The detail is in CARTE.md §3, with the zones the update never writes.
- The menu texts are laid end to end, with no terminator character: string `n` stops where `n+1` begins (pointer table per language, CARTE.md §5). A replacement of equal length (padded with spaces) therefore shifts nothing. Accents are encoded on 2 bytes (`0x81 0x21` = é, `0x81 0x0F` = É).
- The code is loaded at address `0x40000` (file offset + `0x40000`). Confirmed by the vector table and the pointers (CARTE.md §1).

**The info-screen wallpaper is an official setting.** Info display format: Classic, Graphic or Wallpaper, then "Select wallpaper" (a photo from the card). Useful for the Pip-Boy interface.

### What Custom mode allows (menus read in the firmware)

| Setting | Values |
|---|---|
| Sharpening (Image sharpening) | Auto, Normal, Low, Medium low, Medium high, High, None |
| Tone compensation | Auto, Normal, Less contrast, Medium low, Medium high, More contrast, **Custom** (the curve) |
| Colour mode | Ia (sRGB), II (AdobeRGB), IIIa (sRGB) |
| Saturation | Auto, Normal, Moderate, Enhanced |
| Hue (Hue adjustment) | 7 steps, −3 to +3 (probably ±9° in 3° steps) |

Limits:
- **Black and white cannot be adjusted** in the menus: "Black-and-white" is a fixed optimisation mode (value 6), with no sub-setting. In the firmware, it has its own set of 7 curves and its own custom curve buffer (CARTE.md §7, verified). Custom is colour only. For B&W with a curve, two steps are needed: shoot in Custom with the curve, then Retouch › Monochrome › Black-and-white, which creates a copy.
- No grain or halation: the D40 has no setting of that kind.
- Only JPEGs are affected. The NEF keeps the curve as metadata, Capture NX reads it back.

## Recipes: from Fuji presets to the D40

The starting recipes are those in `../presets-fuji/` (161 `.FP1` for X Raw Studio). What each Fuji recipe sets and what the D40 can take from it:

| Fuji (`.FP1`) | D40 |
|---|---|
| FilmSimulation | Colour mode and saturation for colour; for B&W, the Monochrome copy |
| HighlightTone, ShadowTone, DynamicRange | **the custom curve**, which carries most of the character |
| Color | Saturation (only 3 steps) |
| Sharpness | Sharpening |
| WhiteBalance, WBShiftR/B | D40 white balance (fineness to be checked on the camera) |
| ExposureBias | Exposure compensation |
| GrainEffect, ChromeEffect, Clarity | nothing |

### The first three (v0, curves to be calibrated)

The curves below are derived from the recipes' Highlight/Shadow values, not from a measurement. Points (input → output, 0-255).

**Tri-X 400**, from `RR Tri-X Push Process` (Acros, H+3, S+4, sharpness −1, NR −4, +1/3 EV)
- Curve: 0→0, 24→10, 48→30, 80→66, 112→108, 144→152, 176→194, 208→228, 240→250, 255→255
- Sharpening Medium low, saturation Normal, exposure +0.3, then Retouch › Monochrome › Black-and-white copy.

**HP5 Plus**, from `RR Ilford HP-5+` (Acros, H+4, S+2, strong grain)
- Curve: 0→0, 24→14, 48→38, 80→74, 112→112, 144→154, 176→198, 208→232, 240→252, 255→255
- Sharpening Normal, saturation Normal, then Monochrome copy.

**Kodachrome 64**, from `RR Kodachrome 64` (Classic Chrome, DR400, H+1, S+2, daylight WB R+2 B−5, sharpness +2, Chrome weak, +1/3 EV)
- Curve: 0→0, 24→14, 48→36, 80→70, 112→108, 144→146, 176→182, 208→214, 224→232, 255→255 (dense shadows, soft shoulder to imitate DR400)
- Colour mode Ia, saturation Normal, hue 0, sharpening Medium high, white balance Direct sunlight with a warm shift, exposure +0.3.

Variants already in the presets: `NZD Tri-X`, `NZD Ilford HP-5`, `RR Ilford HP-5+ Push Process`, `RR Kodachrome II`, `RR Kodachrome Vintage`, `RR Kodachrome Monochrome`, and also Portra, Ektar, Gold, CineStill 800T, Superia.

## Pip-Boy interface: three levels

1. **Info-screen wallpaper** (no risk): a phosphor-green Pip-Boy-style image, chosen with "Select wallpaper". The shooting information is displayed on top of it, in the camera's colours. To be tested: which images the D40 accepts as a background (size, file name, image taken by it or not).
2. **Companion application** (no risk): a Pip-Boy interface on the Mac or the phone, connected over USB, to choose a recipe, send the curve and read the camera's settings.
3. **Rebuild the camera's menus** (risky): palette, fonts and icons are in the B firmware. It would have to be modified and then flashed, with the risk of bricking the D40 and no known recovery procedure. To be done only on a second-hand D40 one is willing to lose.

## Flashing a modified firmware

Thomas accepts the risk of bricking the camera (October 2026).

`patch.py` starts from `firmware/BD400111.bin` (sha256 verified), applies the patches of a JSON file from `patchs/`, recomputes the CRC and writes `build/BD400111.BIN`. It checks the original bytes before each replacement and refuses a text longer than the original. Self-test: `python3 patch.py --self-test`.

```
python3 patch.py patchs/pipboy-menus.json
```

**First test: `patchs/pipboy-menus.json`.** It renames the French menu titles like the Pip-Boy tabs: MENU PRISE DE VUE (shooting menu) → STAT, MENU VISUALISATION (playback menu) → DATA, MENU RÉGLAGES PERSO. (custom settings menu) → INV, MENU RETOUCHE (retouch menu) → MAP, MENU CONFIGURATION (setup menu) → PIP-BOY 3000. Only data is touched, not code: 81 bytes changed, CRC included, file sha256 `f08d2292…c6d8`. This test checks the whole chain (modify, recompute the CRC, flash, the camera accepts), and it shows whether the titles really come from these texts or from images.

Procedure (Nikon's):
1. Check the current version: Setup › Firmware version. This patch starts from B 1.11 (with an A 1.11 or 1.12).
2. Format the card in the camera, copy `build/BD400111.BIN` to the root, with no folder.
3. EN-EL9 battery full.
4. Setup › Firmware version › Update › Yes. Do not switch off while the message is displayed, then switch off.
5. Going back: same procedure with the original `firmware/BD400111.bin`, as long as the camera boots and the menu opens.

## Disassembly

- **Dfr** (FR disassembler from Simeon Pilgrim's tools, `github.com/simeonpilgrim/nikon-firmware-tools`, folder `Java/Emulator`). Compiled with Homebrew's JDK 17 (`/opt/homebrew/opt/openjdk@17`), in a throwaway folder. Ant is not installed: `ApplicationInfo.java` must first be generated from `src/template`, then `javac` run on `src/main` with `lib/*` in the classpath.
- Config: `desassemblage/bd400111.dfr.txt`. Load address `0x40000` (file offset + `0x40000`). Interrupt table at `0xEFC00`, as on the D80; reset at `0xC0F90`. Code from `0x40000` to `0xC165B`, then the Softune data.
- First pass in October 2026, with `-wstructure -wparameters -wint40 -wmemory -waddress -whexcode -wregister -wfuncreferences`: 218,417 instructions, 2,724 functions, 11 MB of assembler.
- The D80 config (`conf/BD800111.dfr.txt` in the repo) names the µITRON system calls, the PTP functions, `crc16` and `call_FlashWrite`. The D40's code is close to it: same interrupt table, and the `0x90C6` entry of the PTP table is at `0xD9F1C` on the D40 (the D80's 90xx table starts at `0xDB124`).
- **Ghidra** (installed in October 2026, at Thomas's request): `brew install ghidra` (12.2, Homebrew JDK 27), plus the FR60/FR81 module `github.com/desrdev/ghidra-fr60`, built with the Gradle supplied by Ghidra and installed in `~/Library/ghidra/ghidra_12.2_PUBLIC/Extensions/ghidra-fr60`. It decompiles to pseudo-C. It is driven headless, from the command line, with our scripts `desassemblage/ghidra_scripts/`: `D40Setup.java` (vectors, reset, PTP table) and `D40Decompile.java` (pseudo-C of the requested functions). The idea comes from `github.com/xxxizum1kxxx/rev_k52s` (Pentax K-5 IIs, same chip family), which goes through GhidraMCP. We do without it: CLI rather than MCP.

```
G=$(brew --prefix ghidra)/libexec; export JAVA_HOME=/opt/homebrew/opt/openjdk/libexec/openjdk.jdk/Contents/Home
"$G/support/analyzeHeadless" <dossier projet jetable> D40 -import firmware/BD400111.bin -overwrite \
  -processor "fr60:BE:16:default" -loader BinaryLoader -loader-baseAddr 0x40000 \
  -scriptPath desassemblage/ghidra_scripts -preScript D40Setup.java \
  -postScript D40Decompile.java <sortie.c> 0x8510E
```
To decompile without re-analysing: `-process BD400111.bin -noanalysis` in place of `-import … -preScript …`. First pass: 2,968 functions. The FR60 language stumbles on a few areas ("Nested delay slotted instruction", around `0x310000`), to be investigated.

**Since October 2026, everything goes through `desassemblage/regenerer.sh <dossier hors du dépôt>`** (`--sans-analyse` to reuse a project that has already been analysed). It chains:
- the import of the B with `D40Setup.java` (vectors, reset, and all the symbols of `desassemblage/symboles.tsv`);
- `ResolveUTronSyscallsScript.java`, a copy of the ghidra-fr60 script corrected for Ghidra 12, which resolves the kernel calls;
- `D40Noyau.java`, which names the kernel functions `krn_*` and the 24 tasks `tskNN_prioPP`;
- `D40Menus.java`, which creates and names the 167 menu-screen functions (`ecranNNN_entree`, `ecranNNN_action`), titles taken from `desassemblage/ecrans.tsv` (regenerated by `outils/menus.py ecrans` at the start of the script); the B thus goes to 3,188 functions (from scratch, verified in October);
- `D40Syscalls.java` (list of kernel calls) and the C export;
- the same processing for the A firmware (`D40ASetup.java`, `symboles-A.tsv`).

`D40Listing.java <sortie> <début>-<fin>` gives the assembler listing of a range. The symbols are enriched by editing the two `.tsv` files (address, name, type, confidence, evidence), then re-running `--sans-analyse`.

**First result, the curve upload (`ptpFunction90C6`, `0x8510E`).** The function expects **0x1044 bytes** (4,164) in a RAM buffer at `0x83E89310`, then answers OK (`0x2001`), busy (`0x2019`) or incomplete transfer (`0x2007`). That is far more than the structure read by libgphoto2 (preamble, axes and 19 points). 4,164 = 68 + 4,096: there is probably a full table of 4,096 entries (12-bit input) after the points. If the camera applies this table as is, the curve sent can have any shape, not just 19 points. To be checked on a curve read back from the camera.

## Colour in the firmware (October 2026)

To search the whole code: `D40ExportC.java <sortie.c>` decompiles the 2,968 functions into a single C file (5.5 MB, 185,000 lines, to be done with `-process BD400111.bin -noanalysis`). Each function there is preceded by a line `//@@ adresse nom appelants:`.

**Table 1, camera → RGB matrices, at `0x332888`** (offset `0x2F2888`): 18 3x3 matrices of 9 signed 16-bit big-endian integers, scale 512 (each row sums to 512, white stays white), i.e. 18 bytes per matrix. No. 1 (`0x33289A`) matches to within 0.11 the camera → sRGB matrix deduced from the D40's Adobe profile (`[1.598 −0.570 −0.027 | −0.123 1.373 −0.250 | −0.006 −0.129 1.135]`). There are three groups of 6: no. 0 to 5 (diagonal 1.3 to 1.46), no. 6 to 11 (close to identity, probably towards AdobeRGB, mode II), no. 12 to 17. They are loaded by `FUN_00320cd8`: `0x332888 + (9 × index + i) × 2`, the index (`_DAT_83eb3ab4`) depending on the colour mode (`_DAT_83eb3cd0`, read from a small table at `0x356441`) and on a value bounded by `0x33` and `0x9D` (`_DAT_83eb3eb8`, probably tied to white balance). This is where the blues can be pulled towards cyan.

**Table 2, RGB → YCbCr with saturation built in, at `0x33270E`**: 21 matrices, same format. The Y row is always 0.297 / 0.590 / 0.115 (BT.601 luminance, scale 256). The Cb and Cr rows, whose sum is zero, change from one matrix to another: that is the chroma gain, hence the saturation. There are 3 groups of 7. The index is `_DAT_83eb3cc0 = 7 × _DAT_83eb3cd4 + _DAT_83eb3cc4` (`FUN_0031f7b6`). `_DAT_83eb3cc4` comes out of a large parameter table (`FUN_0031f42e` and the function just before), indexed by six settings: `_DAT_83eb3cd4` (3 values), `_DAT_83eb3cd8` (4), `_DAT_83eb3ce4` (7, a user setting forced by the mode `_DAT_83eb3d50`), `_DAT_83eb3ce0` (7, a scene brightness class, from `_DAT_83eb5868`), `_DAT_83eb3cdc` (5, a class derived from `_DAT_83eb5858`, probably the ISO sensitivity) and `_DAT_83eb5854` (2). Each cell contains three fields of 5, 5 and 3 bits. The camera would thus lower the chroma by itself according to ISO and light; to be confirmed.

**Table 3 at `0x331B98`**: 12 matrices used in another context (`_DAT_83eb3d1c` non-zero). The last 5 have a negative diagonal: probably not image colour. To be investigated.

**Scene modes (`FUN_0031ed1a`).** The camera reads the shooting settings from a structure pointed to by `_DAT_83eb5864`. The high nibble of byte `+0x5A` encodes the mode (4 to 11 for scene modes, 0 to 3 for P, S, A, M). In P, S, A and M, the image processing takes the user's settings from the same structure:
- `_DAT_83eb3d50`, the tone compensation: `(+0x2C & 0x1F) >> 2`;
- `_DAT_83eb3d48`, the colour mode: `+0x2D >> 6`;
- `_DAT_83eb3d44`, the saturation: `+0x2C & 3`;
- `_DAT_83eb3d34`, the hue: `+0x2E + 3`;
- `_DAT_83eb3d20`, the sharpening: `+0x2C >> 5`;
- the optimisation mode itself: `(+0x2D & 0x3F) >> 2`.

In scene mode, one `if` branch per mode overwrites these values with constants. For example, mode 7 gives `d20=1, d48=3, d44=3, d34=4` and mode 5 `d50=1`. These variables then drive the large parameter table and the choice of matrices. To make a "Street" mode, the constants of one branch have to be changed (small code patch, `LDI` to be located in the disassembly). The identity of each mode, its presets, its AF area, its flash and its minimum flash shutter speed are now decoded: tables in CARTE.md §7 and §10.

**For a "Classic Chrome" in the camera**: patch the camera matrix (the shift of the blues), the YCbCr matrix (chroma ×0.8), and load the Classic Chrome curve. Only data is touched, with `patch.py`. Group 0 = Ia, 1 = II, 2 = IIIa (verified, CARTE.md §7): one can modify only one colour mode and compare it with another left original, at the same time.

## Adobe profiles for the D40: what a "Vivid" mode is made of

`outils/dcp.py` reads a `.dcp` profile (read-only). Adobe's "Camera Matching" profiles for the D40 (`/Library/Application Support/Adobe/CameraRaw/CameraProfiles/Camera/Nikon D40/`: Standard, Vivid, Neutral, Portrait, Landscape, D2X Mode 1 to 3) all have **the same colour matrices**. They differ only in a **tone curve** (124 points) and a **3D hue, saturation, value table** (36 × 16 × 16). Example, input → output: Standard 34→99, 54→138, 97→203; Vivid 34→104, 54→149, 97→212; Neutral 34→95, 54→136, 97→202. This is Adobe's reading of the Nikon look, not the firmware.

## Classic Chrome dissected (official Fujifilm LUTs)

At Adobe, the Fuji simulations are not files: they are hard-coded in Camera Raw (see `../2-fuji-raw/`). But **Fujifilm publishes its own**: 3D LUTs that go from F-Log2 to each simulation (Provia, Velvia, Astia, Classic Chrome, Classic Neg, Pro Neg Std, Reala Ace, Eterna, Eterna BB, Acros), plus a neutral output (WDR-709). They are in the GFX ETERNA 55 pack (`https://dl.fujifilm-x.com/support/lut/gfx-eterna-55-3d-lut-v110.zip`, v1.10 of April 2026, 45 MB). The 33-point versions for F-Log2 and the PDF data sheet are in `fuji-lut/`. The input is a scene in linear light, F-Gamut gamut (= BT.2020), encoded in F-Log2; the output is BT.709 for display. This is Fuji's definition, independent of the camera.

`outils/fuji_lut.py <SIMULATION>` runs a grey ramp, a wheel of 36 hues and the ColorChecker chart through it, then compares the simulation with Fuji's neutral and with Provia. Results: `recettes/mesures/classic-chrome.json`, and the grey curve in `recettes/mesures/classic-chrome-gris.svg`.

**What Classic Chrome does, compared with Provia, on the same scene:**
- **Denser shadows**: at −3 EV, 12 instead of 20 (out of 255); at −2 EV, 30 instead of 39. Mid-grey and highlights almost identical (118 against 117 at 0 EV).
- **Desaturated colours, about ×0.8**: magentas and purples ×0.66 to 0.72, greens ×0.73 to 0.75, reds, oranges, yellows and deep blue ×0.79 to 0.82; cyans and sky blue less affected (×0.89 to 0.96, hues 180 to 245°).
- **Blues pulled towards cyan**: −14 to −17° of hue (Lab) around 245 to 265°, the "Classic Chrome" sky. Purples −7°, yellows −4.5°, greens −3°; reds slightly towards orange (+3.6°).
- Brightness of the colours unchanged (±1.6 L).

**Translation for the D40.** The custom curve carries the shadows. The "Moderate" saturation carries the overall desaturation. Shifting the blues alone is impossible with the hue setting (global); the firmware matrix would be needed. Three possible curves, depending on what the custom curve replaces in the camera (to be checked by reading back a curve):
- on a neutral rendering: `courbe_d40_19pts` of the JSON (0→0, 28→14, 57→47, 85→90, 113→130, 142→168, 170→201, 198→221, 227→236, 255→255);
- if the 4,096-entry table starts from linear, the absolute grey curve of Classic Chrome (the "simulation" column of the ramp), 18 % grey → 118.
- On the chart, the mean deviation from Classic Chrome goes from 9.5 (neutral) to 7.1 with the curve alone, and to 5.2 with a 3x3 matrix as well (ΔE).

To measure **Thomas's recipe** (Classic Chrome, H+1, S+1, colour +2, DR100), the catalogue contains 873 RAF + JPG pairs from the X-T4, 101 of them with no grain or Chrome effect. `outils/raw_lineaire.swift` develops a RAW to linear with macOS's decoder (nothing to install); it remains to compare with the camera's JPG. Not done.

## Simulator, spectral matrices, HNCS (October 2026)

**Simulator** (`outils/simulateur.py`). NEF → linear camera RGB (LibRaw, camera white balance) → firmware matrix → 4,096-entry curve → saturation → JPEG. Validated on the full-size JPEGs that the D40 stores in each NEF (`-JpgFromRaw`, 3,008 × 2,000, its own settings): on 12 NEFs in IIIa, "High" tones, "Low" saturation, median ΔE2000 0.9 to 2.8 on uniform blocks (`simulateur.py valider`). What that establishes:
- **the input of the curves is the linear 12-bit signal**, full scale = sensor saturation (gain 1 found, no adjustment);
- "More contrast" in IIIa = **curve 20**; the curve stored in the NEF (`ContrastCurve`, 0x40 header bytes then 4,096 u16) is no. 17 to within 1/4095 (factory default of the custom curve);
- "Low" saturation ≈ factor 0.85 on the deviation from luminance (approximation, the exact YCbCr stage is not simulated);
- in IIIa, matrices 13 and 15 are the closest depending on the photo: the choice depends on white balance (unresolved);
- **black and white** (5 NEFs in "B & W", Normal tones): the JPEG is exactly grey (R = G = B), and it matches to within 1.5/255 (median) **curve 0x32** (Normal step of the B&W set) applied to 0.40 R + 0.61 G + 0.07 B of the balanced camera RGB (sum 1.09). No matrix of 0x332888 or of `tblMatrices3` gives exactly this Rec. 601 luminance mix: where the mix is made remains to be found in the code (what `d1c = 1` changes).

**Spectral matrices** (`outils/matrices_spectrales.py <camspec.txt>`). camspec database (Jiang et al. 2013, EPFL, Zenodo 3245883, CC BY-NC-SA, not copied here): the D40 is in it. With the ColorChecker reflectances (colour-science), the chart is simulated without buying it: the exact camera → sRGB matrix gives ΔE2000 0.76 in D65 (`872 −381 21 | −48 756 −196 | −8 −133 653`, ×512). The factory matrices 0–5 give 1.5 to 5: they carry a "look". The best factory one changes with the illuminant (no. 2 in D65, no. 1/5 in A): confirms that a group of 6 is indexed by white balance.

**HNCS** (`outils/rendus.py`, formerly `hncs.py`, measurement `recettes/mesures/hncs.json`, patch `patchs/hncs-groupe0.json`). 132 images from Thomas's X2D II 100C (33 RAW+JPEG pairs from his working folder and 99 RAWs taken from across the whole archive, their embedded preview serving as JPEG), about 122,000 uniform blocks. "3x3 matrix + shared curve + per-photo gain" model: median ΔE2000 1.97, 90th percentile 3.89 (1.81 on the first 33 alone: more scenes, more honest measurement). HNCS also adjusts brightness photo by photo (−0.6 to +1.6 EV), irrelevant for the D40. Transfer to the D40 through its spectral matrix: ΔE2000 0.68 on average on the ColorChecker. Patch: colour mode **Ia** (matrices 0–5, curves 0–6; IIIa is left to Nikon, it is the one of the Normal preset; the "Tone compensation" steps keep their original spacing), a grey rendered 118/255 by curve 3 keeps this rendering. Limits:
- the HNCS white tint (blue −6 %, warmer) is not carried over: the matrix rows sum to 512; adjustable through the camera's white balance shift;
- below about −4 EV, the curve is not measured (no blocks): straight line down to black;
- the Ia presets (Softer, Portrait) add their own settings. For the test: Custom, Ia, Normal saturation.

The patched firmware builds. Comparison on 4 NEFs: `recettes/mesures/comparaison-hncs.jpg`. HNCS opens up the shadows and softens the contrast. Not flashed.

### Target: a "Colour preset" menu (Thomas's request, October 2026)

Replace Optimise Image with a list of measured looks: Normal (Nikon, intact), Hasselblad, Classic Chrome, Tri-X, HP5, etc. You choose, the JPEG comes out right, the NEF stays raw. Firmware resources, data only:
- 3 sets of matrices (one per colour mode), of which IIIa is to be kept for Normal, and II marked AdobeRGB in the EXIF: that leaves 1 free sRGB set (Ia), 2 if an AdobeRGB output is accepted;
- 7 curves per colour mode, and 7 B&W curves with a single channel mix (`tblMatrices3`);
- each menu entry = a branch of `modesScene_reglages` (colour mode, curve step, saturation, hue, sharpening, B&W path): constants to be rewritten;
- labels: texts of table D (`chaines.py`).

Research (October 2026): [`recherche/reecriture-firmware-materiel.md`](recherche/reecriture-firmware-materiel.md) (image chip, adding code, flash safety) and [`recherche/programmes-expo-iso-auto.md`](recherche/programmes-expo-iso-auto.md) (programme lines, sharpness per lens, auto ISO, menus). What changes: the chip loads **3 curves, one per channel** (Nikon puts the same one three times) and a **16-hue-sector stage** (`0x4001E400`, data `0x331E0E`, neutral from the factory; meaning to be confirmed); the image goes through the RAM in YCbCr 4:2:2 before the encoder (CPU processing possible, 1 to 36 s per photo depending on ambition: last resort only). **16-sector stage, evidence from the D80** (official firmware `F-D80-V111W.exe`, downloaded in October, outside the project): same 18 sets of 128 bytes (64 signed values) at `0x2EF18E`, one per camera matrix as on the D40, but **Nikon filled them in** in 6 sets out of 18 (no. 0, 1, 2, 5, 12, 13, 17). Only sectors 5–7 and 9–11 are touched, and the 4 tables move together per sector: the reading "2×2 matrix per sector on the chroma, [t1 t2 ; t3 t4] / 256" is strengthened (rotation and gain, not just a gain). Example, set 1, sector 6: [219 −68 ; −11 249]. Still unknown: the order of the sectors (which sector = which hue), the axis of each table (Cb or Cr) and the interpolation: to be measured by a probe photo: `patchs/sonde-secteurs-ia.json` → `build/sonde-secteurs/BD400111.BIN` (data only, 98 bytes, sets 0–5 of mode Ia, odd sectors at zero gain). Display `recettes/mesures/roue-teintes.png` full screen, photograph it in Custom + Ia, then in IIIa (control), in RAW+JPEG fine: the odd sectors come out grey in Ia.

**Probe 1: result** (October 2026, 26 NEFs in `sondes/sonde-1/` (one folder per mode: 15 in Ia, 7 in IIIa, 4 in II)). Measurement: `python3 -P outils/sonde_secteurs.py sondes/sonde-1/*/*.NEF --figure recettes/mesures/sonde-secteurs-resultat.png`. The camera's JPEG is compared with the expected rendering of the original firmware (simulator), block by block, and the simulator's bias is removed thanks to the IIIa photos (unpatched). What we now know:
- **The stage exists and acts**: in Ia, the chroma falls to 0.1 at the centre of the cut sectors; in IIIa, nothing moves. The camera took the flash without a problem.
- **16 nodes with linear interpolation**: the chroma goes from 1 to 0 in a straight line from one node to the next, with no plateau. Each value of the tables is therefore a setting *at the centre* of a hue, and the stage blends between two neighbours (no colour break possible).
- **Angle**: the nodes are not spread at regular 22.5° in the standard Cb/Cr plane. A model angle = atan2(k·Cr′, Cb′) after a rotation, k ≈ 0.75, fits to within 0.06 (median). Measured nodes (Cb/Cr angle, BT.601): 9, 29, 47, 64, 83, 106, 134, 163, 189, 209, 227, 244, 263, 286, 314, 343°. Red is around 106°, yellow around 163°, green around 227°, blue around 343°. The model deviates by about 5° around 20° and 200°: to be refined with probe 2.
- **No hue rotation** (+2° median, within noise): normal, tables 2 and 3 were at 0.
- Remaining unknowns: which node carries no. 0 (probe 1 only distinguishes even from odd) and the axis of each table. **Probe 2** (`patchs/sonde-secteurs-2.json` → `build/sonde-secteurs-2/BD400111.BIN`, CRC c859, sha256 8e58b8b0…, tested in the emulator): in Ia, table 4 as a ramp (sector j = 256·j/15); in II, table 2 = 128 everywhere; IIIa intact. Tutorial: `tutos/test-sonde-secteurs-2.html`.

**Probe 2: result** (October 2026, `sondes/sonde-2/`: 5 NEFs in Ia, 4 in II, 6 in IIIa; screen without night mode, unlike probe 1, with no effect on the measurement, which compares each JPEG with its own RAW). Comparison by hue angle of the complex ratio (Cb + i·Cr) JPEG / expected, divided by the control (IIIa for Ia, the unpatched mode II of probe 1 for II):
- **The tables act on (Cb, Cr) as a matrix [t1 t2 ; t3 t4] / 256**, in the standard Cb/Cr axes. Mode II (t2 = 128): shear Cb′ = Cb + 0.47·Cr, axes at −4° from the standard axes, gain 0.98, residual 0.001. **t2 = share of Cr added to Cb.** Mode Ia (t4 as a ramp): t4 multiplies Cr (axes at +3°). By elimination, t1 = gain of Cb, t3 = share of Cb added to Cr.
- ⚠️ **Corrected in October 2026 (section "V1: looks")**: the numbering below is shifted by one node, sector 0 is at 184°; the angles are refined.
- **Numbering**: sector 0 is the node at 163° (yellow), and the numbers go up in the direction of increasing angles: 0 yellow (163°), 1 (189°), 2 (209°), 3 green (227°), 4 (244°), 5 (263°), 6 (286°), 7 (314°), 8 blue (343°), 9 (9°), 10 (29°), 11 (47°), 12 (64°), 13 (83°), 14 red (106°), 15 (134°). Residual 0.026, the best of the 32 possible placements.
- Cross-check with the D80: Nikon sets sectors 5–7 (cyan blues, 263–314°) and 9–11 (violet to magenta blues, 9–47°) there, the zone of the blues that turn violet, a known defect of sensors. Consistent.
- The stage is thus fully described: each look can write into it, per hue, a chroma gain and rotation.

Architecture: a hook after `0x4B41C` that loads the data sheet of the chosen preset (matrix, 3 curves, YCbCr, 16 sectors); Normal does not go through it.

Looks measured on Thomas's RAW+JPEG pairs (`outils/rendus.py`, matrix + shared curve, ΔE2000 of the fit / ColorChecker transfer to the D40): HNCS 1.97 / 0.68 (132 X2D II images: 33 RAW+JPEG pairs and 99 RAWs whose embedded preview is the camera's rendering, preview/JPEG gap ≈ 1); Positive Film 0.97 / 0.66 (40 GR III pairs, DR Off); Classic Chrome 0.82 / 0.64 (13 X-T4 pairs from a single session: to be confirmed with the official LUTs in `fuji-lut/`).

Work: for each target look, search in the simulator for the settings that give the smallest ΔE2000, shared matrices included, then write the branches and the labels.

## New "Presets" menu (mock-up, October 2026)

`patchs/menu-preglages.json` (data only, camera in French, 13 patches): "Optimisation images" (Image optimisation) becomes **Préréglages** (Presets), its entries **Nikon, Hasselblad, Chrome, Positive, Tri-X, HP5, Personnalisée** (Custom), with redrawn pictograms (**N, HB, CC, PF, TX, H5**) and a rewritten help text (? button). Seen in the emulator: `python3 emulateur/d40emu.py patch patchs/menu-preglages.json preglages-fr`; before/after board `design/menu-preglages.png`. Firmware: `build/menu-preglages/BD400111.BIN`.
- The text identifiers changed (0x22, 0x28 to 0x2C, 0x13C, help 0x4049) are only used in this menu (verified by `menus.py tsv`).
- Pictograms: `outils/icones.py`. An icon = list of tiles (sheet, glyph, colour); those of the presets = a brush + a block of letters of 40 × 40 dots, 1 bit, sheet 0x10 (glyphs 5, 7, 9, 0xB, 0xD, 0x11). Redrawn in DIN Condensed Bold at the height of the original letters. The same pictograms are used on the info screen.
- **It is only a mock-up**: behind each entry, the settings remain Nikon's (Hasselblad = Less sharp, Chrome = Saturated…). For each entry to produce its look: look data sheets + hook at `0x4B41C`, or at least the constants of the branches of `modesScene_reglages` and the colour-mode tables. Only one entry is already right in data: Hasselblad, if `patchs/hncs-groupe0.json` is flashed at the same time (Less sharp is in mode Ia).

## Pip-Boy mock-up of the full menu (October 2026)

Design target, drawn outside the firmware at the screen size (640 × 480): `design/maquette_pipboy.py` → `design/pipboy/*.png`, board `design/pipboy-planche.png`. Black, phosphor green, scan lines, selection = solid green bar, black text. Four tabs named after the Nikon menus, shortened (French labels on the camera): SHOOTING (PRISE DE VUE), PLAYBACK (VISU), CUSTOM (PERSO), SETUP (CONFIG) (Thomas: no STAT, DATA, INV, the labels stay self-explanatory); **the Retouch menu disappears**. STAT: Preset, Programme, Auto ISO, Quality, White balance, Size, Noise reduction. Programme: Standard, Fast subject (1/500 and faster), Portrait (wide open, 1/125 and faster), Street (f/5.6, 1/250 and faster), Depth (f/11), Max sharpness (f/5.6 to f/8 depending on the lens). Auto ISO: on, minimum ISO, maximum ISO, minimum speed (including 1/focal length × 2), what to sacrifice when it is too dark.

What can be set in the firmware, from probes in the emulator:
- **menu text and selection bar**: 3-byte palette `0xD87C3` (entries 0 to 15 for the text, 32 to 63 for the bar gradient, 29 for the rule under the title);
- **pictograms and tabs**: palette `0x1B0000`;
- **grey background of the lines and black column of the tabs**: neither of the two; source to be found (background image or 2D engine command);
- tab titles as text (STAT, DATA…) instead of pictograms, removal of the Retouch tab, Programme and Auto ISO screens: code, to be done and tested in the emulator.


Tests ready to flash (made by `patch.py`, none has yet touched the camera), from least risky to most interesting:
- `patchs/pipboy-menus.json`: menu titles in French;
- `patchs/pipboy-palette.json`: interface palette tinted green (the palette is confirmed by the code; the test shows which zones change);
- `patchs/classic-chrome-groupe0.json`: the 7 curves of colour mode Ia replaced by Classic Chrome. Compare Custom in Ia (or Softer, Portrait) with Normal, which remains original.

This is data only: the boot loader is never rewritten (CARTE.md §3), and the original firmware is reflashed in the same way.

1. Flash `pipboy-menus.json` and look at the menus.
2. Read the camera's current curve with gphoto2 (`brew install gphoto2`, to be asked before installing), connected in MTP/PTP: this validates the link without writing anything.
3. Write the curve upload (`0x90C6`, 0x1044 bytes, see Disassembly) in a small Python script, or a libgphoto2 patch.
4. Calibrate: photograph the same scene with the X-T4 using the Fuji recipe and with the D40, then adjust the curve so that the two JPEGs get closer.
5. Pip-Boy: wallpaper (level 1), companion application (level 2).
6. In Ghidra (done in October, see CARTE.md): colour modes, presets, scene modes, menus, palette, link with the A are decoded. What remains is the units of the A's exposure programme and the content of a few link commands (CARTE.md §11). A "Street" mode = patch the mode's branch in `modesScene_reglages` (B) and its programme line and minimum speed (A).
7. Modernise, leads spotted in the firmware: original JPEG compression tables (luminance at `0xA23C4`, chrominance at `0xA2404`, standard 1992 tables) to be replaced by recent tables, of the jpegli or mozjpeg type; Fuji-style auto ISO, with several presets (maximum ISO and minimum speed, including "auto" tied to the focal length; the D40 has only a fixed list from 1/125 s to 1 s, which is in the A firmware, at `0xFA876`: recipe in CARTE §10); bracketing and intervalometer ruled out (Thomas does not use them); development of NEFs in the camera with a recipe (the camera already knows how to develop NEFs for Image Overlay); lossless NEF (the D40 only has lossy compressed NEF, and on other Nikons, lossless consists in skipping the encoding table).

## Pip-Boy menu in the firmware (October 2026)

> ⚠️ **Menu demonstration firmware, not to be flashed for real use** as long as the looks and the programmes are not wired up: Programme and If too dark can be set without changing anything in the exposure, and Chrome, Positive, Tri-X, HP5 still give the Nikon renderings (Vivid, More vivid, Portrait, Black-and-white). Thomas's choice: keep the complete menu, wire up the effects afterwards. **Since V1** (next section): the looks are wired up and Programme / If too dark are kept across power-off in `build/v1/`; Programme and If too dark still do not act on the exposure.

`patchs/menu-pipboy.json` (152 patches, `menu-preglages.json` included, camera in French), built by `python3 outils/pipboy.py construire` in five steps that can be tested alone (`patchs/pipboy-1-couleurs.json`, `-2-textes`, `-3-onglets`, `-4-menus`, `-5-onglets`: tabs as a banner, October 2026, see below). Firmware: `build/menu-pipboy/BD400111.BIN` (CRC 52a3, sha256 5624b065…, never flashed, **without** step 5: to be redone). Seen in the emulator: scenarios `pipboy` (all screens, 6 stored values checked by `expect8`) and `pipboy-batterie`. Mock-up / rendering board: `design/menu-pipboy-emulateur.png` (before the critical pass: `design/menu-pipboy-emulateur-v1.png`).

**Done, verified in the emulator**:
- **Colours**: black, phosphor green (26, 255, 128), solid bar, black text on it. 3-byte palette `0xD87C3` (roles measured by a luminance probe: entry i at Y = 16 + i; background 0xC8, lines 0xCF, text 0xD2, bar 0x3F with a gradient interpolated from 0x21 to 0x41, text on bar 0x00…) and pictogram palette `0x1B0000`. To read a probe back, exactly invert the conversion of `Ecran.java` (it truncates): rounding shifts the index by one entry beyond ~0x80.
- **Battery**: pictograms of sheet 0x4C (0x8194…0x81F9); their white layer 0x67 goes to black, the others to the green entry 0x13. The level comes from command 0x2D of the A (byte 19 → `0x83CEE4D4`, pictogram chosen by `0xA1302`).
- **Texts**: the French table C+D is rebuilt at `0x3EA000` (pointer C at `0x15C7D4`, pointer D = code constant `0x9B176` in `langue_choisir`); the **help** table (B) too, at `0x3ED000` (pointer B at `0x15C7D8`), with 4 new help texts (ids 0x408D to 0x4090). In a help text, "Term:" at the start of a line is displayed highlighted.
- **Tabs**: the Retouch menu disappears (navigation `0x13208E`, `0x13218A`; column drawing `0x146CC6`, `0x146DE0`: 5 → 4 tabs).
- **SHOOTING**: Preset, Programme, Auto ISO, Quality, White balance, Size, Noise reduction (new list in the freed zone `0x15B920`, code `pdv_entree` at `0x3E8000`). `FUN_0014385c` recounted 6 entries at each display: the 7th (Noise reduction) was drawn but unreachable, fixed (`0x143888`, `0x143898`: 6 → 7).
- **Programme** (screen 70), **Auto ISO** (screen 71), **Auto ISO › On** (screen 73, OFF / ON), **If too dark** (screen 72), **Minimum ISO** (Nikon's ISO sensitivity screen, list reduced to 200…1600), **Maximum ISO**, **Minimum speed**: one enters, chooses, goes back. Stored choices: Programme `0x83CE75CC`, If too dark `0x83CE75CD`, auto ISO `0x83CE974F` (bit 7 on, bits 4-6 maximum ISO, bits 0-3 minimum speed, sent to the A by command 5), minimum ISO `0x83CE957D`.
- **Written values**: STD, RAP, PORT, STR, PROF, PIQ (Programme), VIT, ISO, SOUS (If too dark), L, M, S (size), BLOQ (No card), at the size of OFF and RAW. Sheet 4 (80 × 40 glyphs of OFF, ON, AUTO) is copied to `0x400000` and completed with 13 glyphs; its descriptor (`0x1B01D0`) points to the copy. Recycled pictograms: the 6 of the Retouch tab, HI 0.3 / 0.5 / 0.7 (unused by the D40, which only has HI 1), size and LOCK redrawn.
- The added code passes the emulator's guards (no exception, no forbidden delay slot); the English `menu` scenario passes too.

**UX critical pass (October 2026)**, detail and correction-by-correction table at the head of `design/critique-ux.md`. What changed:
- Auto ISO readable at a glance: "ISO auto ON", "ISO mini 400", "ISO maxi 800", "Vitesse mini 1/60", "Si trop sombre SOUS", values on the right (header attribute 0x0002, pictogram placed by `iso_entree`); switching on goes through an OFF / ON sub-screen, like the other settings.
- "ISO auto" breadcrumb + subtitle in all its sub-screens; minimum ISO without Automatic or HI 1; first line right under the title (or under the subtitle), no empty line between the choices.
- Help (? button) on Preset (rewritten), Programme and its choices, Auto ISO, Minimum ISO, If too dark.
- Labels: Preset (singular), Custom, Menus, Date and time, Screen brightness, Language, Info display format, Auto info, No card (Locked / Allowed), OFF / ON instead of Disabled / Enabled (Auto ISO, Noise reduction).
- "Menus" now has only one option, Full: Simple and My Menu are removed (`0x15B850`: list starting from Full, 1 entry, highlight forced by `csm_entree`). If the camera was already in Simple or My Menu, the displayed value stays the old one until Full is chosen.
- PLAYBACK in green (rule 0x1C, frame 0x68); info screen in green: dark dial with green graduations, pictograms and values in green or soft green, green marker. The bottom banner becomes a **green bar with black text** rather than a black background: its white is the same palette entry (0x8B) as the RAW, AUTO, S values, which are meant to be green.

**Tabs as a banner (step 5, October 2026)**: `patchs/pipboy-5-onglets.json` (18 patches), "tabs as a banner" section of `outils/pipboy.py`. Mock-up / rendering board: `design/menu-pipboy-emulateur-v2.png`; captures: `design/v1-onglets/`.
- **Like the mock-up**: SHOOTING, PLAYBACK, CUSTOM, SETUP in words in a banner at the top (DIN Condensed Bold, 24-point capitals, drawn in advance), the chosen tab in bright green in an open frame set on the base rule, the others in soft green. No more column: the lines start from the left edge (bar from x = 20) and run to the values. Under the banner, the sub-screen title in capitals (PRESET, AUTO ISO…), drawn letter by letter in a small DIN font (59 glyphs, accents included) from the language's text table. The "?" help moves to the top right.
- **Cursor on the tabs** (◀ key): the chosen tab becomes a solid cell, word in black. ▲▼ follow the banner order: SHOOTING → PLAYBACK → CUSTOM → SETUP → SHOOTING (5 constants of `FUN_00131f8a`, in addition to the 2 of step 3).
- **How**: 11 functions diverted at the entry (8 bytes: `LDI:32 #enveloppe,R12 ; JMP @R12`; a springboard replays the original bytes then jumps to the rest). The drawing primitives (`rectangle_remplir` `0x7D72A`, gradient `0x7E0A0`, texts `0x7CDE2`, `0x7D00E`, `0x7F5E4`, `icone_dessiner` `0x7C904`): as long as a tabbed screen is displayed (mode 5 at `0x83CED23A`, tab ≤ 3 at `0x83CE3FE8`, screen attribute 0x8000), what is drawn between x = 0x28 and 0xF0 units slides 0x20 units to the left; what is further right (values, scroll bar) does not move, a cell that overflows on the right widens; the background starts at x = 0, the column's vertical rule disappears. The title (`0x146F44`), the column (`0x146C48`, replayed without drawing anything to keep its computations) and the active tab (`0x14777C`) draw the banner. The messages (`0x149220`, `0x14947C`, "This option is not available…") stay centred, without shift. Code `0x40C000` (3,042 bytes), data `0x40D000` (5,192 bytes), flags `0x83CE75CE`–`0x83CE75D1` ("values" cell of step 4, at zero, no longer read since V1).
- **Fallback route** (SETUP › Firmware version › Version/Update, screens 105, 106 and 104: what is needed to reflash the original): each wrapper begins with an airlock that, on these screens, immediately hands control back to Nikon's original code (read of the menu pointer; only R0, R1, R12, R13 and the flags are used, free at a function's entry; nothing on the stack), with a lock that holds until return to the head screen of a tab. The flasher, for its part, runs in RAM and calls nothing in ROM (CARTE §3). Screens 105 and 106 are Nikon's, column included, pixel-identical to the firmware without banner, except a strip on the left (x 20 to 75, y 300 to 471) that Nikon never repaints: bits of the SETUP list remain there.
- **Verified**: `pipboy` scenario (6 `expect8` in the screen buffer: word SHOOTING, word SETUP, rule, bar at x = 24, sub-screen title, solid cursor cell; on the firmware without step 5, these 6 expectations fail), `pipboy-batterie`, `secours` (SETUP › Firmware version › "Update?" from each of the 4 tabs, without answering; code 0 on `build/menu-pipboy`, on the V1 without tabs and with; control without airlock: code 1), `preglages-v1` and `reinitialiser` on the V1 with tabs. Help screens and info screen pixel-identical.

**Approached, impossible or left, and why**:
- Banner: the words are drawings in French, whatever the camera's language (the sub-screen title, for its part, follows the language). No summary line or help at the bottom of the screen as in the mock-up: 7 lines of 56 points fill the screen to the bottom, the line height would have to be reduced throughout the menu; Nikon's "?" help remains. At the head of a tab, the selection bar stops before the values, as at Nikon (the value pictograms have a fixed colour, invisible on the green bar).
- Mock-up values (200-1600, 1/500+, 1/focal length × 2…): replaced by the values the camera knows how to display; no help line at the bottom of the screen (the D40 has the ? button).
- Programme and If too dark were in RAM, lost again at power-off: kept since V1 (next section); still without effect on the exposure (the behaviour is in the A firmware). "Minimum speed 1/focal length × 2" impossible without the A: the list remains the D40's (1/125 to 1 s).
- **Programme on the info screen (C18), not done**: this screen goes through a queue of drawing commands (`0x7C904` is only called by the dispatcher `0x7CCBC`), the preset pictogram does not come from any table there; the info-screen function would have to be found and wrapped, without the complete decompilation at hand, on a screen that the emulator renders only in part (JPEG background).
- **Black pad behind the pictogram of the highlighted Preset line (C19), left**: it is what keeps the pictogram legible, whose colour (entry 0x4B, that of all the values) is fixed per tile; without it, green on the green bar.
- In the other languages, the new entries show the old recycled labels.
- CUSTOM › 10 Auto ISO (Nikon's original screen) still exists; its sub-screens Maximum ISO and Minimum speed come back in the new Auto ISO.

**Remaining**: make Programme and If too dark act (A), programme on the info screen, Retouch mode still reachable from playback. On the camera, set Video mode to PAL (NTSC in the emulator).

## V1: looks (October 2026)

The colour data of the 6 presets, in the format read by `outils/preglages_v1.py`: **`recettes/v1/<nom>.json`** for `nikon`, `hasselblad`, `chrome`, `positive`, `tri-x`, `hp5` (keys `matrices` 6 × 9, `courbe` 4,096 values 0..4095 like the decoded factory curves, `secteurs` 6 × 64, `delta_e`, `sources`, `notes`). To rebuild: `python3 -P outils/recettes_v1.py ecrire --cc … --pf … --hncs … --trix … --camspec … --look …` (inputs: outputs of `rendus.py etage` and `films_nb.py paires`), check `recettes_v1.py --self-test` (matrix rows = 512, increasing curves, B&W with three equal rows and stage at zero, shoulder: white at full scale only, curve unchanged below −1.5 EV). The 5 presets also have `courbe_sans_epaule` (the measurement alone), `epaule` and `seuil_blanc_250_il`. Boards: `recettes_v1.py planche <nef>…`, `planche-hautes <nef>…`, `sous-exposition <nef>…`; white measurement: `recettes_v1.py hautes <nef>…`.

**The 16-sector stage in the simulator** (`simulateur.etage`, `rendre(…, jeu)`, `simulateur.py rendu --recette`, `valider-etage`). Encoded sRGB → full-range BT.601 YCbCr → angle atan2(Cr, Cb) → t1..t4 interpolated linearly between the two neighbouring nodes → [Cb′ ; Cr′] = [t1 t2 ; t3 t4]/256 · [Cb ; Cr] → sRGB. Validated on the probes' NEFs (flashed camera's JPEG against simulator, median ΔE2000 of uniform blocks, median over the NEFs):

| Probe (NEFs) | neutral stage | stage, earlier nodes | stage, adjusted nodes |
|---|---|---|---|
| probe 1, Ia (15): every other sector cut | 2.65 (90th percentile ≈ 20) | 2.12, and worse on 6 NEFs | **1.33** (90th percentile ≈ 3.9) |
| probe 2, Ia (5): t4 as a ramp | 2.22 | 1.65 | **1.57** |
| probe 2, II (4): t2 = 128 | 4.00 | 3.09 | 3.09 |

**Correction of the numbering.** With the nodes of the "Probe 2" section, probe 1 was predicted the wrong way round: cut where the camera keeps the colour, and vice versa. Probe 1 fixes the parity without ambiguity (odd indices cut: chroma 0.00 to 0.04 at the centre of the cut sectors, 0.8 to 1.0 elsewhere), probe 2 the direction and the starting point. Fit of the 16 angles on the blocks of both probes (simulator bias removed by the IIIa and II controls, complex gain per case): **sector 0 = 184°**, then 198, 223, 246, 265, 284, 313, 346, 2, 17, 44, 66, 86, 104, 134, 166° (`simulateur.NOEUDS`; the old reading remains in `NOEUDS_V0`). Red ≈ sector 13, yellow ≈ 15, green ≈ 2-3, blue ≈ 7, magenta ≈ 10. The axes remain those of standard Cb/Cr (no useful global rotation). The sectors that Nikon sets on the D80 (5-7 and 9-11) therefore fall on 284-346° (cyan to blue) and 17-66° (blue-violet to magenta). Fit scripts: session scratchpad (`v1-rendus/noeuds.py`, `fitn.py`), data `sonde/s2.npy`. Figures: `recettes/v1/etage-validation.png`, `recettes/v1/etage-sonde-avant-apres.jpg`, `recettes/v1/roue-secteurs.png`.

**Colour looks with the stage** (`rendus.py etage <échantillons> <camspec> [--borne-matrice 995]`). Model: output = stage(T(K · XYZ · g_image)), 9 + 24 + 64 parameters + one gain per image; 1st pass without gain, then with (like `ajuster`), then the stage by weighted least squares (robust weights from the previous pass) so that the smoothing stays quadratic. Smoothing: gap between neighbouring sectors (t/256) and pull towards neutral, scaled to the number of samples; bounds t1, t4 ∈ [0.6; 1.6], t2, t3 ∈ [−0.4; 0.4]. Maximum gap between neighbours: 21/256 (HNCS), 12 (Chrome), 11 (Positive): no "Christmas tree". One image in 4 is held out (only its exposure gain is fitted there). Median ΔE2000:

| Look | training: before → after | held out: before → after | ColorChecker transfer to the D40 (mean, max) |
|---|---|---|---|
| Hasselblad (132 X2D images) | 1.97 → 1.92 | 1.97 → 1.90 | 0.69; 1.88 |
| Classic Chrome (13 X-T4 pairs), bounded matrix | 0.96 → 0.73 | 0.76 → 0.67 | 0.65; 1.62 |
| Positive Film (40 GR III pairs), bounded matrix | 1.00 → 0.96 | 1.00 → 0.97 | 0.66; 1.92 |

**Chip register bounds (October 2026).** The camera matrix (`0x40010022`) encodes each coefficient as a 10-bit magnitude plus a sign (bit 0x400): |coef| ≤ 1,023 at scale 512; the sectors and the YCbCr as 9 bits plus sign (bit 0x200): ≤ 511 (`preglages_v1.signe_grandeur`, which refuses anything beyond). Nikon's factory values cap at 969. Without a constraint, the derived Chrome matrices went up to 1,176 (5 coefficients beyond 1,023) and those of Positive to 1,236 (9). Fit redone with a penalty on the 6 derived matrices (|coef| ≤ 995 in the fit, 995 at most once rounded, margin under 1,023): the saturation that the matrix no longer carries passes to the curve and to the stage (Chrome: t4, the gain on Cr, rises to 1.15-1.23 over all hues; Positive: t1 and t4 towards 1.05). Median ΔE2000 with the stage, without → with the bound: Chrome 0.72 → 0.73 (held out 0.67 → 0.67), Positive 0.90 → 0.96 (held out 0.94 → 0.97); matrix + curve alone: Chrome 0.90 → 0.96 (0.77 → 0.76), Positive 0.95 → 1.00 (1.01 → 1.00). Sectors: 314 at most (Chrome), under 511. Deviation of the looks on the boards, before → after the bound: median ΔE 0.8 to 1.3 per photo, 95th percentile 2 to 3.6 (Chrome and Positive only), barely visible side by side. `recettes_v1.verifier` refuses a recipe in which a matrix coefficient exceeds 1,000 (register: 1,023) or a sector value 511 (self-test: 4 cases refused, 1 accepted at the bounds); the simulator clips at the register bounds (`simulateur.BORNE_MATRICE`, `BORNE_SECTEURS`), as the chip cannot receive anything beyond.

The stage gains mainly on Chrome (the shift of the blues towards cyan, the chroma per hue, and since the bound a share of the saturation); on HNCS and Positive, the matrix already did almost everything, and the remaining error comes from elsewhere (local retouching, per-photo settings of the cameras). Figures: `recettes/v1/ecarts-rendus.png`, `recettes/v1/secteurs-rendus.png`.

**Six matrices per preset.** The factory tables change with the white-balance slot; these differences are kept: M_n = M_look · F₁₃⁻¹ · F_n (F = factory IIIa matrices 12 to 17, F₁₃ = the one the simulator takes for daylight). In daylight, the exact matrix of the look; under other lighting, Nikon's correction. The 6 sets of sectors are identical (the stage acts after the curve, on the rendering, not on the lighting). Curve: that of the look, stretched at the input so that a grey rendered 118/255 by the IIIa Normal curve (no. 17) keeps this rendering (same exposure as the D40). Nikon: factory IIIa tables (matrices 12-17, curve 17, neutral sectors).

**Tri-X 400: target of the purchased preset** (Look profile of a purchased Tri-X preset, which the author liked a lot; its rendering is imitated for a very particular use; read read-only in the author's Lightroom settings, none of its raw content is copied). The profile is a 32³ RGB table (`dng_big_table` format of the DNG SDK: house base 85, zlib, deviations from identity in uint16), sRGB, grey output. Mix drawn from the table: linear sRGB 0.28 R + 0.52 G + 0.19 B (more blue and red than luminance), i.e. **0.43 R + 0.51 G + 0.06 B** of the D40's balanced camera RGB. Check on Thomas's exports: 194 photos developed with this profile in the catalogue, 61 JPEG exports found through their XMP (`crs:LookName`, `crs:RawFileName`), 51 pairs, 16 registered (the others are cropped), 12 with enough blocks (645D, D750, X2D, GR III). Curve delivered: above 0.25 of the signal, the profile's diagonal applied to the D40's IIIa curve; below 0.12, curve read from the exports' histograms; grey at 118/255. Median ΔE2000 on the pairs (gain per image): **1.03** (IIIa curve alone: 1.59). Shadows: the diagonal ∘ IIIa composition alone clogged too much (4.7 % of pixels under 2 % against 1.5 % in the exports); corrected, 1.2 % (and 8.2 % under 10 %, against 8.3 %). On the 5 NEFs of the board, Tri-X keeps a blacker black than Nikon (1.6 to 13.5 % of pixels under 2 %, against 0 to 1.3): this is the profile's character (hard toe of the curve), measured on the exports. Check against the Kodak F-4017 data sheet (spectral sensitivity D = 1.0, T-MAX characteristic curve 6 min, CI ≈ 0.56): the sheet gives a film clearly more sensitive to blue (0.27 R + 0.16 G + 0.57 B); the preset interprets Tri-X closer to luminance.

**HP5 Plus: Ilford data sheets** (no HP5 preset in Thomas's settings). Mix: spectrogram under 2,850 K tungsten from the Ilford sheet, height taken as a linear response then divided by the black body, reconstructed by the D40's camspec sensitivities on the ColorChecker and 600 smooth spectra (weights ≥ 0, sum 1): **0.15 R + 0.07 G + 0.78 B**, median relative error 3.6 %. The method, applied to CIE luminance, gives back 0.39 R + 0.61 G, the mix of Nikon's factory B&W measured above (0.40/0.61/0.07): it is right; it is the reading of the spectrogram that remains uncertain (a logarithmic reading gives almost the same blue/red ratio). Curve: characteristic curve of the sheet (Ilfotec HC 1+31, 6 min 30), grey placed 1.0 log above the ISO speed point, print on grade 2 paper (ISO 6846, R 1.10, Dmin 0.05, Dmax 2.10, logistic), paper black and white brought back to 0 and 255, grey at 118/255. The top of the model (logistic of the paper, which never reaches its Dmin) capped at 3,940/4,095 (245/255): that was a flaw of the model, the shoulder replaces it (white at full scale). Shadows more open than Tri-X (no pixel under 2 % on the board, floor at 7/255); greens and skin darker than Nikon (very blue mix). Figure: `recettes/v1/noir-et-blanc.png`.

**Shoulder and highlights (October 2026).** The 5 presets (not Nikon) reach white (4,095) only at the sensor's full scale, with a soft compression from −1.5 EV below full scale: S = y0 + (4,095 − y0) · (1 − e^(−kt)) / (1 − e^(−k)), t from 0 to 1 in EV between −1.5 and 0, value and slope joined to the measured curve at −1.5 EV; below, the measured curve as is (`recettes_v1.epaule`). A measured curve that already has its shoulder (250/255 reached at most 0.1 EV before S) is kept, and only its last sixth of an EV rises up to white: this is the case of Chrome, Positive and Tri-X, whose targets stop below 255 or already roll off. No automatic underexposure: the curves stay set for a normal exposure (grey 118/255). Input from which the curve renders ≥ 250/255, in EV below full scale, without → with shoulder: Hasselblad −0.39 → −0.22, Chrome −0.07 → −0.09, Positive −0.18 → −0.18, Tri-X −0.05 → −0.10, HP5 never (245 at most) → −0.21; Nikon IIIa −0.29.

Median ΔE2000 without → with shoulder (curve in D40 format; "highlights" = signal above −1.5 EV): Hasselblad 1.92 → 1.93 (held out 1.90 → 1.91; highlights 1.98 → 2.02, outside the highlights unchanged); Chrome 0.76 → 0.77 (held out 0.93 → 0.93; highlights 0.65 → 0.67); Positive 0.96 → 0.96 (held out 0.97 → 0.97); Tri-X 1.03 → 1.24 on the 12 pairs of the purchased preset (outside the highlights 1.32 → 1.32, highlights 0.61 → 0.90: the preset stops at 250/255, the recipe goes up to 255, the whole gap comes from there).

Share of pixels ≥ 250 on all three channels (NEFs at half size):

| NEF | saturated photosite in the RAW | camera's JPEG | simulated Nikon | Hasselblad | Chrome | Positive | Tri-X | HP5 |
|---|---|---|---|---|---|---|---|---|
| DSC_6104 | 8.8 % | 12.8 % | 9.4 % | 10.2 → 7.8 | 6.1 → 6.3 | 7.2 → 7.2 | 8.7 → 9.8 | 0 → 9.0 |
| DSC_6178 | 14.2 % | 14.8 % | 14.4 % | 14.4 → 14.1 | 13.8 → 13.8 | 14.0 → 14.0 | 14.3 → 14.6 | 0 → 14.3 |
| DSC_6216 | 0.6 % | 1.5 % | 1.0 % | 1.2 → 0.8 | 0.6 → 0.6 | 0.7 → 0.7 | 0.6 → 0.7 | 0 → 0.9 |
| DSC_6208, 6093 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |

What stays white with the shoulder comes from the sensor: 97 to 100 % of the remaining whites of 6178, 80 to 97 % of those of 6104 have a saturated photosite in the RAW (one of the four of the 2 × 2 square at ≥ 98 % of the white level). Clipping by the balance alone (one channel at 1 after the balance, no saturated photosite) explains only 0 to 2 % of it in colour, 7 % at most in Tri-X. No curve renders detail that the sensor did not record: the shoulder only gains where the measured curve burned out before the sensor (Hasselblad: 10.2 → 7.8 % on 6104), and for Chrome, Tri-X and HP5 it adds a few tenths of white since it takes full scale to 255 instead of 245-252.

At −2/3 EV (gain 2^(−2/3) on the RAW of 6104 and 6178, shoulder, without lifting the mid-tones): no pixel ≥ 250 any more, but the saturated areas of the RAW become a flat light grey (229 to 242/255): the simulation cannot invent the detail that a real shot at −2/3 EV would have kept. The mid-tones drop markedly: grey 118 goes to 88 (Nikon, Hasselblad), 83 (Positive), 78 (Chrome), 75 (HP5), 62 (Tri-X); median of the Hasselblad image 138 → 106 (6104) and 131 → 100 (6178), Tri-X 162 → 100 and 147 → 85. Underexposing saves the whites but darkens the JPEG considerably, Tri-X above all (steep curve).

Figures: `recettes/v1/hautes-lumieres-DSC_6104.jpg`, `hautes-lumieres-DSC_6178.jpg` (most burned-out zone: Nikon, Hasselblad without and with shoulder, sensor saturation in red, Tri-X without and with), `recettes/v1/sous-exposition-2-3-IL.jpg`, `recettes/v1/noir-et-blanc.png` (curves up to full scale).

**Board**: `recettes/v1/comparaison.jpg` (5 NEFs × 6 presets, daylight balance slot) and a 1080p board per NEF (`comparaison-DSC_6208.jpg` …). Only 2 D40 NEFs are marked as kept in the Lightroom catalogue (DSC_6208, 6209), none rated or published: DSC_6208, plus 4 NEFs of the simulator's validation set (6093, 6178, 6216, 6104).

**Limits.** Classic Chrome rests on 13 pairs from a single session (3 held out). The white tint of the looks is not carried over (rows = 512). The correspondence between balance slot and lighting is not resolved: the derivation assumes slot 13 is the daylight one. Nothing is flashed: these tables are only verified in the simulator.

## V1: preset code (October 2026)

Each entry of the Preset menu produces its own JPEG look, with Medium high sharpening, Normal saturation and Normal tones, and Programme / If too dark are kept across power-off ("Reset" puts them back to Standard and 0). `python3 outils/preglages_v1.py build` → `patchs/preglages-v1.json` (10 patches), `patchs/v1.json` (Pip-Boy menu + V1) and **`build/v1/BD400111.BIN`** (never flashed; the October one, CRC 95c6, predates the second hook: to be redone). `build --sortie DIR` writes the JSON files and the firmware into DIR without touching `patchs/` or `build/` (trials); `--recettes DIR` reads another recipes folder (empty folder = test data). The real recipes arrive in `recettes/v1/<nom>.json`: re-running the same command is enough.

**Where the firmware chooses, and why not with data alone.** Chain read in the code and played in the emulator: `fiche_copierReglages` (`0x4793A`, task 5) copies `0x83CED225` into the shooting data sheet (+0x2D: bits 6-7 colour mode, **bits 2-5 optimisation mode**); `image_parametres` (`0x31A0F8`) calls `modesScene_reglages` (constants per preset: `d48` → 3 groups Ia, II, IIIa), `couleur_chargerMatrice` (index `_DAT_83eb3ab4` = 6 × group + balance, which chooses **both** the matrix of `0x332888` and the set of sectors of `0x331E0E`), `tonalite_choisirNumero` (curve 7 × group + step, and the sheet: matrix +0x3A4, YCbCr +0x3B6, sectors +0x3DC, in **sign + magnitude** format: bit 0x400 for the camera matrix, 0x200 for YCbCr and sectors); then `isp_chargerPuce` (`0x4B41C`) copies the sheet into the chip and calls `tonalite_construire`. The indices come from only 3 shared groups: Chrome (ex-Vivid) and Positive (ex-More vivid) are in IIIa like Nikon, Hasselblad, Tri-X and HP5 in Ia like Custom. Repointing tables therefore cannot separate 5 looks without touching Nikon: a hook is needed.

**The hook** (`preglage_crochet`, `0x3F3000`, 200 bytes): in `isp_chargerPuce`, `LDI:32 #0x323C22,R12 ; CALL:D @R12 ; MOV R10,R4` (`0x4B5B2`); only the constant changes (4 bytes → `0x3F3000`), the instruction and its delay slot remain Nikon's. The hook calls `tonalite_construire(fiche)`, then, if the preset is one of the 5 looks, in P/S/A/M (`+0x5A >> 4` < 4) and outside the hard-coded-matrices path (`_DAT_83eb3d3c` = 0), it rewrites into the chip, already loaded by Nikon:
- the camera matrix (`0x40010022`) of the slot, no. = Nikon matrix of the photo modulo 6 (same balance rule as Nikon), read from **its sheet**, +0x4FE (see below);
- the YCbCr matrix (`0x40010034`): neutral BT.601 (Nikon's Y row, chroma at saturation 1, the simulator's), or the recipe's `ycc` key;
- the 4 × 16 sectors (`0x4001E400`–`0x4001E47F`), set of the same number;
and it returns the address of the slot's curve: Nikon's code itself copies it into the three tables (`0x40018400`, `0x4001A400`, `0x4001C400`). This hook writes nothing into the sheet or into `0x83EB586C`: the NEF's data stay Nikon's (only sharpening, saturation and tones, set by the second hook below, pass into its metadata). Code without delayed branch or multi-word instruction in a slot, R8 and RP saved on the stack and returned, R0-R7, R12, R13 free (Fujitsu convention, already overwritten by `tonalite_construire`).

**Balance read from the photo's sheet** (critical review of October, risk 4b). The hook read the matrix index from the global `_DAT_83eb3ab4`. But `FUN_0004b168` skips `image_parametres` when the sheet already has its parameters (+0x73C = 2, or +0x1D bit 0x40: burst, task 16 paths, retouching): the global may then be that of another photo, hence another balance. Nikon itself stores this index in the sheet: just after `FUN_0031b362` (`couleur_chargerMatrice`…), `image_parametres` copies a series of globals into the sheet block +0x498, which it points to through `_DAT_83eb3a48`; `_DAT_83eb3ab4` goes there at +0x66, i.e. **sheet +0x4FE** (`0x31A688`, verified in the emulator for matrices 1, 13 and 16). The hook therefore reads this byte (`LDI:20 #0x4FE,R13 ; LDUB @(R13,R8),R1`): no third hook to add. The sheet travels as a block: the sheet copies read (`0x5BC50` before setting the flag, and about twenty other loops of 0x734 or 0x738 bytes) carry +0x3A4 and +0x4FE together. What remains as a global is the hard-coded-matrices path, `_DAT_83eb3d3c`: Nikon does not store it in the sheet (compared byte by byte between the two paths: no trace outside the effects of the second hook). It follows bit 2 of `0x83CE974C`, of unestablished origin. It would only matter if this bit changed between the computation of a photo and the loading of its chip: Nikon rendering instead of the V1 look, or the V1 look with the stale index that this path leaves in the sheet.

**Sharpening, saturation, tones** (24 October 2026, Thomas: Medium high sharpening everywhere, "so that it bites without artefacts"; then nothing left of the recycled Nikon preset). Sharpening and saturation are not in the sheet that the hook reads: `modesScene_reglages` (`0x31ED1A`) sets them in RAM from the recycled Nikon preset, `_DAT_83eb3d20` (0 Auto, 1 Normal, 2 Low, 3 Medium low, 4 Medium high, 5 High, 6 None) and `_DAT_83eb3d44` (0 Auto, 1 Normal, 2 Moderate, 3 Enhanced), with `LDI:8` constants shared between settings: no data-only solution. Second hook, same technique: in `FUN_0031b22e`, `LDI:32 #0x31ED1A,R12 ; CALL @R12` (`0x31B230`, call without a delay slot); only the constant changes (→ `preglage_reglages`, `0x3F30C6`). `preglage_reglages` calls `modesScene_reglages`, then, for the 5 looks and under the same conditions as the hook (P/S/A/M, `_DAT_83eb3d3c` = 0), writes into these words the slot's sharpening and saturation, and the tone compensation `_DAT_83eb3d50` = Normal (table `0x3F3248`, 4 bytes per slot: sharpening, saturation, tones, 0; keys `nettete` and `saturation` of the recipe, default 4 and 1). Nikon's computation does the rest:
- sharpening → `FUN_003229ca` → `_DAT_83eb78ae` → sheet +0x3D8 → register **`0x40010054`** (16 bits, also depends on the colour group and the ISO). Measured: Medium high = `0x012C` in Ia, `0x0156` in IIIa, `0x010E` in the B&W set (Normal B&W: `0x00B1`);
- saturation: it **also acts outside the YCbCr matrix**, through `FUN_003232d8`, which chooses the 1,024-value table loaded into the chip at **`0x4001EC00`** (gain per level, probably the chroma according to luminance): measured, Enhanced and Moderate change this table, Auto follows the scene's brightness (equal to Normal in the emulator's scene), B&W takes a table of its own without reading the saturation. Before this hook, Chrome and Positive (ex-Vivid, More vivid) kept Enhanced, Hasselblad and Tri-X (ex-Softer, Portrait) Auto; all go to Normal, which corresponds to the simulator's saturation 1. Sharpening replaced: Hasselblad Low, Positive High, Tri-X Medium low, HP5 Normal (Chrome was already Medium high);
- tones: the curve and the YCbCr they choose are replaced by the hook; they only still set the half-word **`0x40010056`** (`FUN_00322504`, CARTE §7), which now takes the value Nikon puts there for "Normal", with the same computations (ISO included): `0x0087` in Ia, `0x006F` in IIIa in the emulator's scene. Before: Hasselblad Less contrast (`0x0057`), Positive More contrast (`0x004B`), Tri-X Auto, Chrome and HP5 already Normal;
- hue (`_DAT_83eb3d34`, ±9°): **verified, it only acts on the YCbCr matrix**, which the hook rewrites. On a Custom in Ia, the 12 I/O pages touched since boot (`0x40000000` to `0x400E0000`, 64 KB each) were compared between 0° and +9°: only bytes `0x4001003B`–`0x40010045` change (same result at −9° on page `0x40010000`). It is incidentally 0° in the 5 recycled presets: nothing to force.
The sheet follows as for a setting made by hand (+0x2C bits 5-7, 2-4 and 0-1 and +0x48B, rewritten from these words at `0x3239A0`, read in the code; +0x46D; measured for saturation): the NEF's raw data do not change, its metadata state the sharpening, saturation and tones applied. Nikon (Auto, Auto, Auto) and Custom (user's settings) do not go through there. `preglage_reglages` only uses R0-R2, R12, R13 (free, Fujitsu convention) and saves RP.

**Data** (free space `0x3F3000`–`0x3FFFFF`, after the menu-pipboy help table that ends at `0x3F2905`; zone written by the flasher, CARTE §3): code of the three hooks at `0x3F3000` (338 bytes), tables at `0x3F3200` ("PREGLAGES-V1", mode → slot, matrix → balance, addresses, sharpening, saturation and tones), 5 slots of `0x2380` bytes at `0x3F3400` (Hasselblad, Chrome, Positive, Tri-X, HP5; up to `0x3FE580`): 6 matrices, 6 sets of sectors, YCbCr, uncompressed 4,096-value curve. Custom (5) and Nikon (0) have no slot: factory rendering.

**Recipe format** (`recettes/v1/<nom>.json`, accepted names: `hasselblad`/`hncs`, `chrome`/`classic-chrome`, `positive`/`positive-film`, `tri-x`/`trix`, `hp5`/`hp5-plus`): `matrices` 6 × 9 integers (scale 512, ROM order, no. 0 to 5 in Nikon's order, CARTE §7: 0 if `eb8` ≥ 0x9D, 1 and 2 according to `eb8` for light types 1 and 4, 3 for type 2, 4 for the others, 5 if `_DAT_83eb5854` ≠ 0), `courbe` 4,096 integers 0-4095 (12-bit linear input), `secteurs` 6 × 64 integers (tables 1 to 4 of 16 sectors, neutral 256, 0, 0, 256; |value| < 512), optional `ycc` (9 integers, scale 256), optional `nettete` (0-6, default 4 Medium high) and `saturation` (0-3, default 1 Normal). The matrices must fit in 10 bits + sign (|value| ≤ 1,023, i.e. 2.0 at scale 512, format of register `0x40010022`): beyond that, the tool stops. **While a recipe is missing, clearly visible test data**: Hasselblad = Ia matrices, lightened curve 17; Chrome = inverted sectors (complementary colours); Positive = red and blue swapped; Tri-X = B&W through the matrix, curve 20; HP5 = B&W through the matrix, curve 0x32. This is the case of the current build.

**Nikon's B&W** (B&W preset, value 6, taken over by HP5) goes through another path: `d1c = 1` → camera matrix from `tblMatrices3` (`0x331B98`, index `_DAT_83eb3ab8`), 9-byte YCbCr matrix at `0x3471F3` (`4D 96 1D` then zeros: luminance only, zero chroma), curves 0x2F-0x35, custom curve buffer apart. The sector index remains `_DAT_83eb3ab4`. The hook rewrites matrix, YCbCr and curve afterwards: HP5 therefore follows the same rule as the others, its B&W comes from the matrix with three identical rows (R = G = B, zero chroma with the BT.601 YCbCr), like Tri-X, which, for its part, goes through the colour path (ex-Portrait). HP5's NEF stays marked "Black-and-white" by Nikon.

**Persistence of Programme and If too dark.** The B keeps 12 RAM blocks in flash (`tblBlocsReglages`, `0xD5364`, journal at `0x180000` / `0x190000`, zone never touched by the update): written by `reglages_sauver` (`0x6B708`, called by task 4 via `0x403FA`, which only rewrites the changed blocks) and re-read at boot, byte by byte, by `reglages_lire` (`0x6B44C`) if the block length is right. The colour mode (block 2, `0x83CED21A`) and the language (block 1) are there. Programme and If too dark move from `0x83CE75CC/CD` (data reset at each boot) to **`0x83CED24E` and `0x83CED24F`**, two bytes of block 10 (`0x83CED248`, 12 bytes) that no Nikon code reads or writes (Ghidra C and binary constants). Block length unchanged, hence compatible with a journal written by the original firmware. `outils/pipboy.py` bounds the value read back (Programme > 5 or If too dark > 2 → 0, in case an old firmware had written there). **"Reset"** (CUSTOM › Reset › Yes, `FUN_00135570`, which also resets bits of block 10) did not touch these two bytes: `preglage_reinit` (`0x3F3136`, third hook, same technique: constant of the second `LDI:32 #0x138546,R12 ; CALL @R12`, at `0x135678`, without a slot) does the original send to the A, then puts Programme back to Standard (0) and If too dark to 0 (lower the speed), the values of the first boot. R0 and R12 only, RP saved. Block 10 being changed, `reglages_sauver` rewrites it as for the rest of the reset. The other reset cited by the review, `FUN_001437ea` (called from `0x4D698`, shooting settings of `0x83CE957B` and bits of block 10), is not the action of screen 37; its trigger is not established: not touched, Programme and If too dark do not return to zero there.

**Verified in the emulator** (commands added to `Boot.java`: `appel` runs a firmware function from the scenario, `expectegal` compares two memory zones, `copier` keeps a reference, `remplir`, `expect16`, `poke32`):
- `python3 emulateur/d40emu.py scenario preglages-v1 --firmware <build>/BD400111.BIN` → code 0, 151 checks OK (trial build of October with `--sortie`, the real recipes and the Pip-Boy menu with tabs as a banner: 162 patches, CRC 4dd3). **Two photos, two balances**: sheet A (Auto balance, matrix 13, k = 1) then sheet B at `0x83F01000` (Incandescent, +0x37 = 2, matrix 16, k = 4) go through `image_parametres`, then the chip is loaded for A then for B: each receives the matrix of its balance, whereas the global holds B's; an index ≥ 18 in the sheet gives the Nikon rendering. Reset: constant patched and `preglage_reinit` called; the passage through the menu is in `scenario reinitialiser` (code 0; control without the hook: code 1, Programme and If too dark stay at Street and ISO). For each preset, chosen **by the keys** in the menu: `0x83CED225` and `0x83CE957F` take the right value; the real chain `fiche_copierReglages` → `image_parametres` → `isp_chargerPuce` is played on a sheet in free RAM (`0x83F00000`), chip registers scrambled before each pass; matrix, YCbCr, sectors and the three curves of the chip are byte-for-byte identical to the expected slot (balance k = 1, and k = 4 by forcing Nikon matrix 16). Nikon, Custom (validated by "Done"), HP5 forced into scene mode and the hard-coded-matrices path: the chip receives exactly the sheet and the tone table computed by Nikon. Matrix index ≥ 18: Nikon rendering. **Sharpening, saturation, tones, hue**: references taken on a Custom set by hand (Sharpening Medium high, Tones Normal, Saturation Normal, in Ia then in IIIa); for each of the 5 looks, `_DAT_83eb3d20` = 4, `_DAT_83eb3d44` = 1, `_DAT_83eb3d50` = 1, hue 0°, the registers `0x40010054`–`0x40010057` (sharpening and tones half-word) and the table `0x4001EC00` (2,048 bytes) are those of the reference of the same colour mode (HP5: `0x010E`, B&W set); hue at +9° then −9° leaves the whole page `0x40010000` identical outside YCbCr; Nikon keeps Auto everywhere, Custom the user's settings (Low, Less contrast, Enhanced, +9°, set in `0x83CED224` and `0x83CED226`), the Portrait scene and the hard-coded-matrices path keep Nikon's. Programme and If too dark re-read (Street, ISO) and out-of-bounds values (STD, VIT) displayed without crashing. Captures: `design/v1/`.
- Balance control: the same V1 with the old reading of the global (real recipes) → code 1; the matrix of sheet A fails (k = 4 instead of 1) and the out-of-table index of the sheet (V1 look instead of Nikon), plus the Reset checks, shifted by 2 bytes in this control.
- Control: the same scenario on the Pip-Boy menu alone (`patch patchs/menu-pipboy.json preglages-v1`) → code 1, 36 failures, all on the V1 expectations: the test does discriminate. Second control, the V1 without the second hook → code 1, 17 failures, all on sharpening, saturation and tones (Hasselblad Low, Auto, Less contrast; Chrome Enhanced and its table; Positive High, Enhanced, More contrast; Tri-X Medium low, tones Auto; HP5 Normal). Third control, the second hook without the tones (previous trial build, CRC c247) → code 1, 5 failures, all on the tones (Hasselblad and Positive: tones and `0x40010056`; Tri-X: tones Auto).
- `scenario pipboy` and `pipboy-batterie` on `build/v1`, then on the trial build of October → code 0 (Programme and If too dark stored at `0x83CED24E/F`); `verifier` → code 0; `preglages_v1.py`, `pipboy.py`, `patch.py --self-test` → OK; file of 0x3D0000 bytes, CRC of the whole file zero.

**Not verifiable in the emulator**: the image itself (the `0x4001xxxx` engine there is plain memory: what is written to its registers is checked, not what it does with it); the real order of the calls during a shot (read in the code: `FUN_0004b168` → `image_parametres`, then `isp_lancer` → `isp_chargerPuce`, same task; we called them ourselves); the flash write at power-off and the re-read at boot (flash not emulated: re-read simulated by `poke8`); the camera's reading of the zone `0x3F3000`, like that of `0x3E8000` of menu-pipboy (never flashed). Of the recycled Nikon preset, nothing remains that reaches the chip: sharpening, saturation and tones are imposed, hue only acts on the replaced YCbCr (comparison made on a Custom in Ia) and is 0° in the 5 looks (checked). Role of `0x40010056`: not established (CARTE §7).

## Menus: what we keep, what we recycle (October 2026)

Full tree: `desassemblage/menus.txt`. Thomas does not use the Retouch menu.
- **To reassign**: Optimise Image (7 presets → 7 film looks, each = constants of `modesScene_reglages` + a group of curves); Auto ISO (Fuji-style speeds); Fn button (add "look"); Retouch › Monochrome and Filters (B&W and film looks applied afterwards); Overlay (the camera knows how to develop a NEF there); scene modes of the dial (Street…).
- **Free slots**: D-Lighting, red-eye, crop, small picture, slide show, DPOF, PictBridge, video output, dust off ref photo, beep, "no memory card?". Reusing an entry = changing label, icon, submenu and screen functions (CARTE.md §5 bis).
- Limit: the pipeline only has 3 groups of 7 colour curves + 7 B&W curves; several colour film looks must share or replace a group.

## V1: final build checks (October 2026)

Replayed on the two exact files, after the last build, then a second time in October 2026, sha256 fingerprints re-read beforehand (those at the head of the README). **Replayed in October 2026 in the evening on the corrected files (step 6), each in `--style classique` and in `--style graphique`: same codes and same numbers of checks in both styles** (`pipboy`: 16, with the info-screen style; in Classic, the file flashed in the morning failed `pipboy` and `secours`). **Replayed in October 2026 in the evening after step 8**: 36 combinations out of 36 at 0 (10 scenarios, 2 files, 2 styles), `ecran-infos` 9 (new), `pipboy` 32; on the file flashed in the afternoon, the 5 digit checks fail as on the photo. **After step 7**, same conditions (both styles): everything at 0; `pipboy` 27 checks (11 of navigation added), `navigation` 15 (new, V1 only), `secours` 103 on both files (8 checks of the line / scroll pair removed: it depends on the direction of travel, the screen 105 reached remains checked), the rest unchanged; `verifier` at 0. Command: `python3 emulateur/d40emu.py scenario <nom> --firmware <fichier> --sortie <dossier>`. Code 0 = all the scenario's checks pass; in brackets, the number of checks ("OK:" lines of the log).

| Scenario | What it proves | V1 (`build/v1/`) | Fallback (`build/v1-sans-bandeau/`) |
|---|---|---|---|
| `preglages-v1` | the camera's real chain played function by function on a shooting data sheet: matrix, curve, sectors, sharpening, saturation, tones, balance read from the sheet (2 crossed sheets) | 0 (151 checks) | 0 (151) |
| `reinitialiser` | Reset puts Programme and If too dark back to their starting value | 0 (5) | 0 (5) |
| `secours` | from each of the 4 remembered tabs, Firmware version then "Update?" | 0 (103) | 0 (103) |
| `pipboy` | Pip-Boy menu: entries, pixels of the tab banner, banner navigation (◀ ▶, ▼, ▲ at the top of a list), info screen in Graphic, lit digits and ghosts | 0 (32) | not played: expects the banner |
| `navigation` | scrolling list (▲ scrolls back up before leaving), sub-screen (▲ at the top loops to the bottom, as at Nikon) | 0 (15) | not played: expects the banner |
| `ecran-infos` | info-screen digits, Adjust mode and choice list on a black background, selected cell green | 0 (9) | 0 (9) |
| `pipboy-batterie` | info-screen battery indicator, at several levels sent by the fake processor A | 0 (4) | 0 (4) |
| `demarrage` | the firmware boots up to the shooting info screen | 0 (1) | 0 (1) |
| `menu` | original menu and keys: MENU, Optimise Image, choose, confirm | 0 (2) | 0 (2) |
| `mon-menu` | boot with the camera in "My Menu": the 4 tabs are displayed, then SETUP › Menus › Full (played in October 2026) | 0 (15) | 0 (15) |

Other checks:
- `python3 emulateur/d40emu.py verifier`: code 0 (including the deliberately faulty control, which must fail with code 2, and does);
- `--self-test` at 0 for `patch.py`, `outils/pipboy.py`, `outils/preglages_v1.py`, `outils/simulateur.py`, `outils/rendus.py`, `outils/recettes_v1.py`;
- CRC of the whole file = 0 on both builds (the condition that the camera's update checks);
- no JVM or emulator left running.

What these checks do not cover: the real image produced by the chip, the flash write at power-off, a real shot (detail in [`recherche/passe-critique-v1.md`](recherche/passe-critique-v1.md), "What nobody has verified yet").
