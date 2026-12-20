> Report of October 2026. Its useful files are copied into `recherche/ecran-reel/` (tools `coins2.py` and `comparer.py`, `sc-*.txt` scenarios, contact sheets, trial patch `essai-style1.json`); the `…/scratchpad/ecran-reel/` paths below refer to it. The trial firmwares are not copied (to be rebuilt from the patch).

> **Follow-up (October 2026, evening)**: Thomas chose the Graphic style everywhere. Retained: correction B (menus) and correction C (black JPEG background), plus forcing the info screen to Graphic (`0x9B874`). §4.1 is done (the emulator's `--style`). Detail and checks: README, "First flash and resumption in the cloud".

# The D40's real screen against the emulator: why the Pip-Boy menu is blue, white and green on the camera

Investigation of October 2026, firmware flashed `build/v1-sans-bandeau/BD400111.BIN` (sha256 `49b40233…`, rebuilt identically by `patch.py patchs/v1-sans-bandeau.json`). No project file was modified; everything produced is in this folder (`ecran-reel/`). **[V]** = verified (code read, bytes, emulator trace); **[H]** = hypothesis.

## In one sentence

There is no hidden video plane, no transparency, no image under the menus: **the D40's menus have two colour sets, chosen by the "Info screen style" setting** (Classic = set 0, Graphic or Wallpaper = set 1). The emulator starts in Graphic (set 1), Thomas's camera is in Classic (set 0), and the Pip-Boy colour patch only recoloured set 1, plus a range 0x21–0x41 that accidentally catches the background of set 0's lists. Set to Classic (`poke8 0x83CED0FF 0x00`), the emulator reproduces the camera: navy blue background, light column, green rows in the sub-screens, light info screen (sheet `planche-boitier-vs-emulateur.png`).

## 1. How the screen is composed

### Display chain [V, emulator traces and pseudo-C]

1. **Everything is drawn into the interface buffer** (OSD) pointed to by `0x83CE0230` (= `0x83BD6510`): 640×480, Y then Cb (+0x4B000) and Cr (+0x5DC00) in 320×240. The CPU writes there (`rectangle_remplir` `0x7D72A`, texts, icons, `osd_tracerBloc`); the 2D engine `0x40060000` only does the full-screen clear there (`osd_effacer` `0x7D5FA`, command `0x47vv`, vv = Y, Cb or Cr byte of palette `0xD87C3`) and, in Graphic style only, rectangle copies (command `0x4600`, see below).
2. **The resizing engine `0x40020000` copies the OSD into a screen image** (`FUN_00069730` for the LCD, `FUN_00069808` for the video output, called by task 18). Programming in `FUN_00060172`: **source = `0x4002100C`, destination = `0x40021008`** (CARTE §7 says the opposite: to be corrected), destination width/height `0x40020008`/`0x40020006`, source stride `0x40021006`, destination stride `0x40021004`, scale step `0x4002000C`/`0x4002000A` (8.8, computed by `0xBE78C`), fill value `0x4002002E` (0x00 for Y, 0x80 for Cb/Cr), mode from table `0xD0638`.
   - LCD: Y 640×480 → 960×240 into an intermediate buffer `0x83A2E900` (stride 0x3C0) then a second pass (`0x6A6F8`, registers `0x40020038`–`0x4002004C`) to the screen image; Cb and Cr 320×240 → 480×120.
   - Video: 640×480 → 640×432 centred at (32, 24) in a 720×480 image (`+0x43A8`).
3. **Two screen images in alternation**, `0x83A66D10` and `0x83AE6510`, first filled with black by the 2D engine (commands `0x6F00` Y = 0 and `0x6F80` C = 0x80, `FUN_000698d4`, `FUN_000699da`).
4. **The display controller `0x40040000` reads a single image**: Y address `0x40040308`, Cb/Cr offsets `0x4004030C`/`0x40040310` (LCD: 0x38400 and 0x46500), size `0x40040318`/`0x4004031A` (LCD: 960×240; video: 720×480), run `0x40040300` = 0x4002 (LCD) or 0x4000 (video), output `0x40040004` = 0x4000 (`FUN_00069b22`, task 18). YCbCr→RGB matrix at `0x40040044`–`0x4004004C`, copied (`FUN_00069ade`) from a settings block pointed to by `0x83EB3A44` (+0x16A), default values in ROM `0xE252E`: `40 00 5A | 40 EA D3 | 40 71 FF | 00`, i.e. /64: R = Y + 1.406 Cr; G = Y − 0.344 Cb − 0.703 Cr; B = Y + 1.766 Cb. This is the **full-range** JFIF conversion, with no offset of 16 [H strong: role deduced from the values; a real camera may have different calibrated values].

**No plane under the OSD, no colour key, no hardware alpha**: the only plane address register written is `0x40040308`, and the screen image only receives black then the resized OSD [V for the traced screens: boot, info screen, menus; H for playback and the Retouch menu, not traced]. Transparency only exists in software: bit 0 of the `osd_tracerBloc` glyphs not written (CARTE §9), and saving/restoring of rectangles by the 2D engine (Graphic).

### Where the navy blue and the light column come from [V]

They are **CPU fills (and one 2D engine clear) with entries of the palette `0xD87C3`**, chosen from two-column tables (style 0, style 1):

- `style_courant` (`0x4C1C2`) returns 0 or 1: `*(0x83CE987C) != 0` [V, disassembly]; `0x83CE987C` is written by `FUN_0004c1d4` = bits 6-7 of `0x83CED0FF` if `(0x83CE98D9 >> 4) ≤ 3`, otherwise bits 4-5 [V]. These two fields are the two "Info screen style" settings (P, S, A, M and Prog. optimal result: 0 Classic, 1 Graphic, 2 Wallpaper, `desassemblage/menus.txt` screens 77-78) [V for the values 0/1/2, H for the exact assignment of bits 6-7 to modes P, S, A, M]. `0x83CE987C` appears only twice in the binary (`0x4C1C4`, `0x4C1E4`): only `style_courant` reads it [V].
- The emulator starts with `0x83CED0FF = 0x51` (Graphic everywhere) [V, `peek`]. Thomas's camera is in Classic for the mode it was in [V by the reproduction below].

Roles identified (`watchw` traces on points of the screen, callers read):

| Table | Role | Style 0 (camera) | Style 1 (emulator) |
|---|---|---|---|
| `0xD8758` | full-screen clear (`osd_effacer`, command 0x47E3/0x4780/0x477B in style 0) **= background of the tab column** | **0x13** white (237, 249, 245), not recoloured | 0xAD → black |
| `0xD8724` | menu background (`menu_fond`, RP `0x146F0E`) and cell of the active tab | **0x17** navy blue (15, 21, 42), not recoloured | 0xC8 → black |
| `0xD8728` | column rule | 0x19 slate | 0xC9 → rule green |
| `0xD872C`/`0xD8738`, `0xD8730`/`0xD8734` | cells of the inactive tabs (`FUN_00147464`) | 0x50/0x4F, 0x4E/0x4D light greys, not recoloured | 0xCA…0xCD → dark green |
| `0xD873C` | rows of the top screens (`FUN_001483dc`) and indentation band to the left of lists (`FUN_001478ae`, RP `0x1478E4`) | **0x51** slate (44, 47, 67), not recoloured | 0xCE → black |
| `0xD8740` | **list zone of the sub-screens** (`FUN_00148484`, RP `0x1484D6`) | **0x22, recoloured to green** | 0xCF → black |
| `0xD8744` | text | 0x01 → green | 0xD2 → green |
| `0xD8748` | greyed text | 0x0D grey, not recoloured | 0xD1 → soft green |
| `0xD8750` | title | 0x12 → rule green | 0xD0 → green |

Complete table of the 40 tables (`0xD8720`–`0xD87BC`) with original and V1 colours: `tables-roles.txt`.

**Info screen**: `FUN_0009b7ae` computes its own style (`0x83CEE4BF`, same formula on `0x83CED0FF`) [V]:
- Classic (0): everything by the CPU with entries 0x6E (light cyan panel), 0x75, 0x76, 0x49, 0x4A, 0x22, plus 0x17/0x19/0x51; **no JPEG, no 0x46xx copy** (2D engine log) [V]. This is the "light white / sky blue background" of the video: Nikon's Classic screen, which the patch barely touched.
- Graphic (1): `FUN_000a6d70(0x22)` copies into RAM the **JPEG at `0xDFBB2`** (9,730 bytes, 640×480: light grey gradient with a grey disc and a band on the right, extract `jpeg/0dfbb2.jpg`), decodes it with the codec `0x40030000` (`FUN_000690a4`; outputs Y `0x83902900`, Cb `+0x4B000`, Cr `+0x25800`: planar 4:2:2) then places it in the OSD through the resizing engine, entry 0x22 serving as the fill value [V for the code, H for the role of 0x22]. Then the background is saved (`0x4600` OSD → `0x83B65D10`) and restored by rectangles (52 `0x4600` copies at start-up). **On the camera in Graphic, the Pip-Boy info screen will therefore have this light grey background**, not the emulator's black [H for the rendering, V for the loading].
- Wallpaper (2): `FUN_000ab24e` (user background, flash `0x160010`) and a band in 0xB1 [V].

## 2. Why the rows of the sub-screens are green

Drawing order of a sub-screen (Program), identified by `watchw` on points (400, 160) and (120, 160) in style 0 [V]:
1. `menu_fond` fills with 0x17 (Y = 0x23);
2. `FUN_00148484` fills the whole list zone {x 0x2A, y 0x28 or 0x43, w 0x10B, h 0xC4 or 0xA8 units} with `0xD8740[style]` → **0x22, green (Y = 0xA4)**;
3. `FUN_001478ae` repaints the indentation band of each row (0x2C units = 88 points) with `0xD873C[style]` → **0x51 slate (Y = 0x3A)**: this is the navy blue band on the left;
4. the text is drawn in `0xD8744[style]` = 0x01 → green on green, unreadable; the chosen row receives the bar (gradient 0x21–0x41, green) and the black text: the only legible one.

The primitive is `rectangle_remplir` (`0x7D72A`, CPU), not the gradient `0x7E0A0`. **What our patches changed**: `outils/pipboy.py` turns `list(range(0x21, 0x42))` green (roles identified by probe in the emulator, hence in style 1 only, for the bar's gradient); 0x22, 0x32, 0x33, 0x34 are also style 0 colours (list background and other roles), turned green by accident. All the entries specific to style 1 (0xC8–0xDE, 0xAD, 0x93) were recoloured, almost none of style 0 [V, `tables-roles.txt`].

**What the emulator does differently from the hardware for these points: nothing.** The drawing is the same code; only the starting setting differs. With `poke8 0x83CED0FF 0x00`, the emulator shows exactly the camera's image [V: `sorties/comp-00/programme.png`, `preglage.png`].

Detail of the video: at 13.5 s, "Portrait" and "Street" are half visible because the bar changes row during the exposure (LCD persistence) [H].

## 3. Possible corrections

### A. Without flashing: set the camera
CONFIG › Info screen style › both rows on **Graphic**. The menus become those of the emulator (style 1) [V in the emulator, H on the camera]. Price: the Graphic info screen will have Nikon's light grey JPEG background under the green elements.

### B. Firmware, 2 bytes: menus always in style 1 (tried in the emulator)
`0x4C1CE` (file offset `0xC1CE`): `C0 04` (`LDI:8 #0,R4`, delay slot of the `BEQ:D`) → **`C0 14`** (`LDI:8 #1,R4`). `style_courant` then returns 1 on both paths. The changed instruction remains an `LDI:8`, allowed in a delay slot (the emulator's guards pass).
- Trial `essai-style1.json` = `v1-sans-bandeau.json` + this patch (145 patches, no overlap), firmware `fw-essai-style1/BD400111.BIN` (CRC `e8a3`, not to be flashed as it stands) [V].
- In Classic (`0x83CED0FF = 0x00`): SHOOTING, Program, Preset, CUSTOM, help: **0 points different** from the style 1 captures; the info screen stays Classic (0 points different from the Classic screen) [V].
- `secours` scenario played in Classic: flashed firmware 91 checks OK and 20 failures (all colours of OSD points, navigation to Firmware version and "Update?" passes: 60 pointer and mode checks OK); trial firmware 111/111 [V]. The recovery route therefore already works on the camera, only its colours differ.
- The 126 callers of `style_courant` are interface code (122 between `0x120000` and `0x153000`, plus `0x5A76C`, `0x7EDF4` aide_effacer, `0x7F414`); the info screen does not use it [V for the list of callers and the two occurrences of `0x83CE987C`; H: no other reader by computed address, role of `0x5A76C` not read].

Code-free variant: copy into the tables `0xD8720`–`0xD87BF` the style 1 column onto the style 0 column (and the per-style icon block `0xD97C4`, stride 0x30). Longer, and other per-style tables may exist: B is safer.

### C. Black Graphic info screen (data only)
Replace the JPEG `0xDFBB2` (offset `0x9FBB2`, 0x2602 bytes, immediately followed by other data at `0xE21B4`: no extra room) with a dark Pip-Boy background **of the same structure**: baseline JPEG, 640×480, Y 2×1 / Cb 1×1 / Cr 1×1 (4:2:2), one DQT with 2 tables, standard DHT (418 bytes), no APP0 and no restart interval [V for the original structure]. A plain or nearly plain background fits in 2 to 4 KB. The length 0x2602 is encoded twice (`LDI:20` at `0xA6DB4` and `0xA6DE0`): keep the length and pad with zeros after EOI [H: the codec stops at EOI], or change both constants. Not testable in the emulator as long as the codec is not emulated (§4).

### D. Green Classic info screen (optional)
Recolour its entries (0x6E, 0x75, 0x76, 0x49, 0x4A, 0x22, 0x17, 0x19, 0x51…). With B, the menus no longer use style 0 entries, but other screens may share them: probe first, as for V1, with the emulator in Classic [H].

### E. Black
The controller converts at full range [H strong]: the "black" entry 10 80 80 (Y = 16) gives (16, 16, 16) on the LCD, a very dark grey. For a true black, Y = 0 (like entry 0x00 `00 80 80`) [H].

## 4. What to add to the emulator

In order of usefulness:
1. **The info screen style as a parameter** (done without changing any code: `poke8 0x83CED0FF <v>` at 1 M instructions, along with the language). Play each interface scenario in Classic (`0x01`) and in Graphic (`0x51`, the emulator's starting value), even Wallpaper (`0xA1`); by default, the settings of Thomas's camera. My trials used `0x00`, which also changes bit 0 (another setting, unidentified): no effect on the menus (trial B at `0x00` is identical to the point with the captures at `0x51`) [V], effect on the info screen not verified. A colour `expect8` is only valid for one style. This is the only correction needed to recover what Thomas films [V].
2. **JPEG codec `0x40030000`**: at launch (`0x40030F20` ← 0x4001), read the JPEG at `0x40030F28` (length passed to `FUN_000690a4`, 0x2602 here), decode it (ImageIO, then RGB → full-range YCbCr, or a decoder that returns raw YCbCr) and write Y, Cb, Cr in planar 4:2:2 at addresses `0x40030F10`, `0x40030F14`, `0x40030F18`; raise the ready state. Gives the Graphic and Wallpaper backgrounds.
3. **Resizing engine `0x40020000`**: a real change of scale (nearest neighbour suffices) with the registers of §1 (source `0x4002100C`, destination `0x40021008`, strides, sizes, fill `0x4002002E`). Necessary for the decoded JPEG to arrive in the OSD, and for the LCD screen image.
4. **2D engine, command `0x46xx`** (rectangle copy: source `0x40060094` stride `0x4006008C`, destination `0x40060098` stride `0x4006008E`, size `0x40060090`×`0x40060092`; `0x40060084` = 0 and `0x40060088` = 0xFFFFFFFF, probably colour key and mask [H]) and `0x6Fxx` (fill, like `0x47xx`). Today neither acts (only `0x47xx` and bit 0x2000 without 0x4000 are emulated): saving and restoring the Graphic info screen's background, hence the remnants reported in the emulator's README.
5. **Capture "what the LCD shows"**: read the image designated by `0x40040308` (+ `0x4004030C`, `0x40040310`, size `0x40040318`×`0x4004031A`) and convert with the matrix `0x40040044`–`0x4004004C` (full range) instead of the BT.601 conversion with offset 16 of `Ecran.java`. Keep the OSD capture (sharper) for point checks.

## 5. Checking against the camera's images

Tools written for this investigation (folder `recherche/ecran-reel/outils/`, to be taken into the project if useful):
- `coins2.py <photo>`: finds the 4 corners of the screen (blue or green hue mask, or very light and weakly saturated; skin is excluded); to be corrected by hand when a finger bites into a corner (info screen at 8.5 s).
- `comparer.py <photo> <4 corners> <output> <capture>…`: rectifies the screen to 640×480 (the rows, the column and the title fall to the point on the emulator) and classifies a 32×24 grid as green, blue, light, dark, robust to the phone's exposure; score = share of cells of the same class.

Results (rectified images in `frames/redresse-*.png`, sheet `planche-boitier-vs-emulateur.png`) [V]:

| Camera image | Emulator Classic (0x00) | Emulator Graphic (0x51) |
|---|---|---|
| 10.5 s SHOOTING | 72% | 5% |
| 13.5 s Program | 84% | 11% |
| 23.5 s Preset | 76% | 12% |
| 28.5 s CUSTOM | 55% (reflection on the right, different custom settings) | 3% |
| 8.5 s info screen | 61% ("Lens not attached" banner, which the fake A does not send) | 2% |

A possible mechanical check: for each camera reference capture, a threshold (for example 70% in Classic) and a gap of at least 40 points with the other style.

## 6. To correct in the docs (not done, read-only)

- CARTE §9: "style = `FUN_0004c1c2`" → it is the Info screen style setting (0 Classic, 1 Graphic or Wallpaper); the roles identified and the Pip-Boy palette only hold for style 1.
- CARTE (redim_lancer, symbols): source `0x4002100C`, destination `0x40021008`, not the reverse.
- Emulator README, limit 1: the JPEG background only exists in Graphic (and Wallpaper); in Classic the info screen is entirely drawn by the CPU and the emulator renders it faithfully. The resizing engine is not only for the LCD: it also places decoded JPEGs in the OSD.
- README, "What a successful test proves": add that the colours are only valid for the simulated style.

## Files (all in this folder)

- `planche-boitier-vs-emulateur.png`: rectified camera, Classic emulator, Graphic emulator, 5 screens.
- `planche-styles.png`: the 6 screens in both styles.
- `tables-roles.txt`: the 40 colour tables, original and V1 colours.
- `essai-style1.json`, `fw-essai-style1/BD400111.BIN`: trial of correction B (do not flash without going through the project's build).
- `jpeg/`: the embedded JPEGs (`0dfbb2.jpg` Graphic background, `160010.jpg` factory wallpaper, `152940.jpg` PictBridge, `0e8fe4.jpg`).
- `sc-*.txt` scenarios, `log-*.txt` logs, `sorties/` captures.
