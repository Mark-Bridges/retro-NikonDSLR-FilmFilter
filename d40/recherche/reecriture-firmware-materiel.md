# Rewriting the D40 firmware: what the hardware really allows

Research of October 2026, for the "Colour preset" menu (Nikon Normal, Hasselblad, Classic Chrome, Positive Film, HP5, Tri-X…). Nothing was flashed, nothing was installed, no other project file was modified.

Key: **[read]** = read in the code or data of firmware B v1.11 (processor addresses, functions of `d40-tout.c`, regenerable with `desassemblage/regenerer.sh`); **[source]** = cited external source; **[deduced]** = reasoning from facts read; **[estimated]** = figure computed on explicit assumptions, to be measured.

Local sources: `CARTE.md`, `README.md`, `recherche/emulation-faisabilite.md`, `recherche/traitement-image-depuis-2006.md`; clone of nikon-firmware-tools in `<working folder>/nft/` (written `nft/`); pages of the nikonhacker.com wiki retrieved from the Wayback Machine (the site has returned 404 since 2025).

---

## Summary

1. **The D40's imaging chip is much richer than what Nikon uses of it.** The processing engine (block `0x40010000`) has, in addition to what was known: **three independent 4,096-entry tone tables, one per R, G, B channel** (Nikon copies the same curve into them three times), and **a 16-sector chroma stage** (4 tables of 16 values, loaded at every photo, **all neutral in the 18 factory sets**). The latter has the form of a saturation and hue correction per hue sector. [read; exact meaning of the 16-sector stage: deduced, to be confirmed by a test]
2. **The complete image goes through memory in planar YCbCr 4:2:2** (Y 3,008 × 2,000, Cb and Cr 1,504 × 2,000, 12.2 MB) between processing (task 8) and the hardware JPEG encoder (task 9), which rereads it from memory. A software step can therefore be inserted, and the hook point is a table of pointers (`0xC6220`). [read]
3. **Per-pixel software processing on the CPU is possible but slow**: 1.5 to 3.5 s per photo for a 2D table on the chroma, 15 to 30 s for a true full-resolution 3D LUT. [estimated] It is only for the residual, if the 16-sector stage is not enough.
4. **No project has touched the colour processing of a Nikon**: Nikon Hacker modified video bitrates, NEF/JPEG compression, the "star eater", the battery. But they **injected code into the free space** (lossless NEF, "True Dark Current" with a reassigned menu entry on the D5100): that is exactly the technique we need. [source]
5. **Two of the team's bodies were bricked** (D5100, D3100) by code patches under test; the D5100 was never recovered. Known cause: a forbidden instruction in the delay slot of an FR branch. [source]
6. **Recommended architecture**: a single hook in the shooting path (after the engine tables are loaded, `0x4B41C`), which rewrites the engine registers from the chosen preset's record; "Normal" does not go through the hook. Nothing at start-up, nothing in the update.

---

## 1. The D40 hardware

### 1.1 The two processors and the imaging chip

| Item | What we know | Status |
|---|---|---|
| Processor B | Fujitsu FR core integrated into the Nikon imaging chip (not a separate chip); REALOS/FR "COPYRIGHT(C) FUJITSU 1994-1999" in the firmware | [read] firmware string |
| Imaging chip | **Nikon EI-137**, "based on the old Milbeaut M-3 in 180 nm", **FR-71** core, "no DSP, slower memory, reduced functions", common to the D40, D40x, D80, D60, D3000 | [source] [Wikipedia, Expeed](https://en.wikipedia.org/wiki/Expeed) (cites a Photo.net review of the D80); secondary source |
| Cousins | Same family of blocks as the Expeed 2 of the D5100: `0x4001xxxx` demosaicing engine, `0x40020000` resolution converter, `0x40030000` JPEG, `0x40060000` image coprocessor hub, `0x40090000` Huffman | [source] nikonhacker wiki "Understanding Firmware" (Wayback, 23/03/2023); [read] the D40 writes to the same addresses |
| FR-V DSP | The D5100 has two DSP cores (registers `0x401C0000`, `0x401D0000`). **The D40 code never accesses them** (no `0x401C…`/`0x401D…` address among ~1,800 hardware accesses found). Consistent with "no DSP" | [read] |
| Processor A | Second FR, exposure, dial, flash (CARTE §10) | [read] |
| CPU frequency | Not found. The kernel tick is timer 0, reloaded at 33,000 with the peripheral clock / 2 (`0xC1314`, just before `set_tim`): **if** the tick is 1 ms (usual value, not verified), the peripheral clock is **66 MHz**. The 2006 Milbeaut M-4 (90 nm) runs at 108–132 MHz for the CPU and 54–66 MHz for image processing ([Fujitsu, 12/07/2006](https://info.archives.global.fujitsu/global/about/resources/news/press-releases/2006/0712-01.html)); the M-3 is older. **Range retained: 66 to 133 MHz.** | [estimated] |
| Cache | Instruction cache enabled at reset (`0x3E7 = 3`, `0x3E0 = 0xC7000002` in `reset`, `0xC0F90`). Data cache: unknown | [read] / open point |
| Floating-point computation | No floating-point unit: the hue setting goes through software floating-point routines (`0xBE352`, `0xBE968`, `0xBEB22`… called by `0x322606`) | [read] functions, [deduced] no FPU |
| RAM | SDRAM at `0x80000000`; the code uses addresses up to `0x83ED5B08` (task stacks). **64 MB** probable. Internal memory `0x68000000`: ~3.5 KB used (kernel variables), size unknown (128 KB on the D5100) | [read] addresses; [deduced] size |
| Image buffer | One L image in planar YCbCr 4:2:2: Y at `base + 0x2F90`, Cb at `+ 0x5CF590`, Cr at `+ 0x8B5890`; Y 6,080,000 bytes (line pitch 3,040), Cb and Cr 3,040,000 (pitch 1,520); size table `0xC62D0` (width, height, pitch): L 3008×2000 (chroma 1504×2000), M 2256×1496 (chroma 1128×1496), preview 570×375 | [read] `0x4B260`, `0x4883A`, table `0xC62D0` |
| Flash | 4 MB firmware B loaded at `0x40000`–`0x40FFFF`; free and written by the update: **164 KB** at `0x3E7000`, 16 KB at `0xEB000`, 8 KB at `0x15E000` (CARTE §3). Recoverable: the 13 unused languages (~36 KB each, CARTE §5), i.e. ~470 KB | [read] |
| Boot loader | `0x0F0000`–`0x11FFFF` never written by the update, power-up vectors at `0xFFC00` (CARTE §3). On the D5100, `0xE0000`–`0xFFFFF` is an **internal boot ROM** "with a recovery function if the update fails", which the flasher skips | [read] D40; [source] "Understanding Firmware" wiki for the D5100; [deduced] same scheme on the D40 |

### 1.2 The image-processing engine: the stages actually wired

Everything goes through a function launched **at every photo**: `0x4B260` gives the engine the address of the RAW (`0x4001FF08`) and of the three output planes (`0x4001FF0C/10/14` = the Y, Cb, Cr planes above), then calls `0x4B41C`, which loads the tables, then starts the engine (`0x4001FF00 = 0x4000`). [read]

What `0x4B41C` writes (fields of the shooting record pointed to by `_DAT_83eb5864`, filled by `tonalite_choisirNumero` `0x3234BE` and `couleur_chargerMatrice` `0x320CD8`):

| Engine register | Size | Content loaded by Nikon | Use for us | Status |
|---|---|---|---|---|
| `0x40012400`, `0x40014400`, `0x40016400` (+ `0x40010400`, `0x40010200`) | 3 × 4,096 (+ 4,096, 256) | Fixed tables loaded at start-up by `isp_chargerTablesFixes` (`0x4BE82`): square, square root, straight line | Input linearisation, to be left alone | [read] values; role [deduced] |
| `0x40010006`–`0x40010020` | 14 values | Fields `+0x388`–`+0x3A2` (white balance, levels?) | To be left alone | [read]; role unknown |
| **`0x40010022`** | 9 | **Camera → RGB matrix** (`+0x3A4`, from `tblMatricesCamRgb` `0x332888`, or `tblMatrices3` in B&W) | Preset matrix | [read] |
| **`0x40018400`, `0x4001A400`, `0x4001C400`** | **3 × 4,096** | **The same tone curve copied three times** (`tonalite_construire` → `0x83EB586C`) | **One curve per channel**: shadow toning, per-layer "film" curves, toned B&W | [read] the triple copy; [deduced] one table per channel |
| **`0x40010034`** | 9 | **RGB → YCbCr matrix with saturation** (`+0x3B6`, `0x33270E`); the Hue setting rotates it (cos/sin of `0x331AF0`, `0x322606`) | Global saturation, global hue | [read] |
| **`0x4001E400`, `0x4001E420`, `0x4001E440`, `0x4001E460`** | **4 × 16** | Fields `+0x3DC`, `+0x3FC`, `+0x41C`, `+0x43C`, from `0x331E0E` (18 sets of 64 values, one per camera matrix 0–17). **The 18 sets are all equal: table 1 = 256 everywhere, tables 2 and 3 = 0, table 4 = 256.** Outside the normal path, `couleur_chargerMatrice` writes the same values hard-coded | **Correction per hue sector**: 16 sectors × a 2×2 matrix on (Cb, Cr) (reading "[256 0 ; 0 256] = identity"), or 16 sectors × (gain, offset) on two axes. In both readings: saturation and hue adjustable sector by sector | [read] structure and values; [deduced] the meaning, **to be confirmed** |
| `0x4001E600` | 256 | Table chosen by the ISO class (`+0x467`, `0x3209DE`) | Noise reduction (probable), to be left alone | [read]; role [deduced] |
| `0x4001E800`, `0x4001EA00`, `0x4001FC00` | 3 × 256 | Chosen by ISO × sharpening (`0x3229CA`) | Sharpening (probable), adjustable per preset | [read]; role [deduced] |
| `0x4001EC00` | 1,024 | `+0x46C`, 48 compressed tables at `0x34052B` (and another family in B&W) | Unknown (luminance table?) | [read]; role unknown |

What there **is not**: no 3D LUT, no table indexed by hue **and** lightness, no stage whose response depends on saturation in a non-linear way. [read: no other table loaded by `0x4B41C`]

### 1.3 The other useful engines

- **Resolution converter `0x40020000`** (memory → memory): 3×4 matrix (with offset) and **three tables of 256 values**, one per channel (`0x40020400`, `0x40020500`, `0x40020600`). Retouch › Monochrome uses it: `menu_action_12DFD4` (Black and white, Sepia, Cyanotype) → `0x65E0C`, matrices `0xD06E0` (Y kept, chroma × 25/256), `0xD06C8`, `0xD06B0`, tables `0xD3E95`…; and the display uses it to go from YCbCr to RGB (`0xD06F8` = BT.601, `redim_chargerCourbes8bits` `0x66510`). [read] Use for us: a second 8-bit hardware pass (per-channel curves + matrix) on an already developed image, free in CPU time, without hue selectivity.
- **JPEG encoder `0x40030000`**: reads Y, Cb, Cr from memory (`0x49A7C`, parameters 4 to 6), with a size regulation loop (`0x4A164`: target = size / 16, / 8 or / 4 depending on quality). [read]
- **Histogram `0x40060000`** (`histogramme_lire` `0x12337E`). [read, CARTE §2]

### 1.4 What this changes

We thought we had only a matrix + one curve + global saturation and hue. We also have **three curves per channel** and **a per-hue-sector stage**, both 12-bit in the hardware, at full speed. The shift of Classic Chrome's blues towards cyan (−14 to −17° around 245–265°, README) and its desaturations by hue family (magentas × 0.66–0.72, greens × 0.73–0.75, cyans × 0.89–0.96) are precisely what a 16-sector stage can do. Gain in ΔE2000: **not quantified** as long as the meaning of the stage (sector boundaries, interpolation between sectors) has not been measured (§7).

---

## 2. What the community has done

### 2.1 Nikon Hacker and Nikon Patch (Simeon Pilgrim, coldtobi, Vicne…)

- **Models covered**: D3100 and later (D5100, D7000, D3200, D5200, D7100, D3300, D5300, D5500, D600–D810, D4, D5, D500, D750…), plus D300 and D300s (only the "star eater"). **Nothing for the D40, D40x, D60, D80, D3000.** [read] `nft/Nikon-Patch/LocalUI/*.cs`; `nft/wiki/cameras/camera_matrix.csv:13` (D40 line: no chip filled in, only "wiring diagram" and the AF module CAM530).
- **Patch catalogue** (47 titles, counted in the `.cs` files): video bitrates and durations, clean HDMI, live-view standby, non-Nikon battery, "Disable Nikon Star Eater", "True Dark Current", **"NEF Compression Off / Lossless"**, **"Jpeg Compression - Quality (vs. Space)"** (a single instruction, `D5100.cs:107`), languages. **No patch touches the matrices, curves or colour rendering.** [read]
- **Code added**: yes, in the free space (`0xFF`) of the firmware.
  - Lossless NEF on the D5100: `ldi:32 #0x37AF1E, r12 ; jmp @r12` in place of two instructions, then a piece of code in the free space that redoes the overwritten work and returns (`D5100.cs:43-63`). Later withdrawn for the D5100 because it did not work properly (version 1.8, according to [Simeon Pilgrim's blog](https://simeonpilgrim.com/blog/2012/11/22/nikon-patch-1-7/), read via a search summary).
  - "True Dark Current - Menu based": **reassigns the Colour space menu entry** (labels "Sensor RAW Enable!" in place of "Adobe RGB") and adds 44 bytes of code in a `0xFF` area (`0x20C450`) (`D5100.cs:226-251`). This is the model for what we want to do with "Optimise Image".
- **Tools**: Dfr disassembler, Java emulator (complete FR core, wired for D5100/D7000), GNU binutils and gcc 3.4.5 patches for FR80 (`nft/GNU Patches/`), the method "write in assembler, assemble, reinsert, redisassemble, compare" ([Firmware Development wiki](https://nikonhacker.com/wiki/Firmware_Development), Wayback 09/03/2022).
- **Pixels processed on the CPU**: no example found. The only CPU-side image computation seen in the D40 is the software floating point of the matrices (once per photo, not per pixel). [read / source: nothing found]
- **Why nobody has done the D40**: the FAQ says they stay on the model they know best, and that "injecting new code is not easy" ([Patching FAQ](https://nikonhacker.com/wiki/Patching_FAQ), Wayback 23/03/2023).

### 2.2 Magic Lantern (Canon DIGIC) and CHDK

According to Michael Zöller's presentation at 30C3 (28/12/2013, [PDF](https://fahrplan.events.ccc.de/congress/2013/Fahrplan/system/attachments/2246/original/Magic_Lantern_30C3.pdf)):
- ML "runs in RAM only, no need to flash anything"; it hooks into the Canon firmware's start-up, reduces its memory reserves, inserts itself into its tasks, launches its own and draws its own menu (slide 8.1).
- Two ways to run it: a fake `.fir` update file whose loader is replaced by ML, or a "BOOTDISK" flag in flash that makes the boot loader load `AUTOEXEC.BIN`, **without verification** (slides 8.2 and 8.3). The flag is the only write to flash ([ML wiki](https://wiki.magiclantern.fm/my_own_sandbox)).
- DIGIC 4/5 hardware: ARM946E at 200 MHz, 8 KB of cache, dedicated engines (JPEG/H.264, EDMAC) (slide 7.1). RAW video is the combination "RAW histograms + DMA + card writing", not per-pixel computation on the CPU; all the development is then done on a computer (slide 6.3).
- CHDK (Canon compacts) inspired ML's boot method (slide 4.2).

Lessons for a 2006 Nikon:
1. **The D40 has no known boot flag or loading from the card.** Its update loads the file at `0x81000000`, checks size, signature and CRC, then calls the flasher **of the firmware in place**: the file executes nothing (CARTE §3). No ".fir" method is possible with the original firmware. Nikon: "unlike Canons, modifications cannot be launched from the SD card" ([Thom Hogan, dslrbodies](https://dslrbodies.com/cameras/nikon-and-dslr-camera-faq/has-the-nikon-firmware-been.html)). [read + source]
2. **But we can build the equivalent**: a small loader, flashed once, that reads a file from the card into RAM and executes it, **triggered by a menu action, never at start-up**. The firmware already knows how to read a file at `0x81000000` (`0x6C2E2`, called by the update). We then iterate on the code without reflashing. [deduced]
3. **Use the engines, not the CPU**: ML, with a 200 MHz ARM and cache, does no per-pixel colour rendering; the D40 has a slower CPU, with no DSP. [source + deduced]

---

## 3. Software processing on the CPU after the chip

### 3.1 Is it possible?

Yes [read]:
- task 8: the engine writes the image in planar YCbCr 4:2:2 to memory (`0x4B260`);
- task 9 (`tsk09_prio07`, `0x47D10`): calls the encoding step through a **table of pointers** `0xC6220` (8 entries: `0x48B3E`, `0x48CAC`×3, `0x4883A`, `0x48CAC`×3), index = byte `+0x41 & 7` of the shooting record;
- step `0x4883A` encodes the full image (same `base + 0x2F90 / 0x5CF590 / 0x8B5890`), then the 576×376 preview and the 160×120 thumbnail from another buffer.

Replacing a pointer of `0xC6220` with a function that processes the planes then jumps to the original function is a **data patch** (4 bytes) plus code in the free space. Note: the preview and the thumbnail come from another buffer, so they would need processing too (small: 0.2 MP).

### 3.2 How long? [estimated]

Assumptions: CPU between 66 and 133 MHz (§1.1); one simple instruction per cycle; `MUL` 5 cycles, `MULH` 3 cycles (`nft/Java/Emulator/src/main/com/nikonhacker/disassembly/fr/FrInstructionSet.java:1582` and `:1714`); no data cache (unknown, worst case); integer computation only.

| Processing | Units to process | Cycles per unit | Total | Duration per L photo |
|---|---|---|---|---|
| 2D table (Cb, Cr) 33×33, bilinear, table in internal memory (2.2 KB) | 3.0 M Cb/Cr pairs | 50–80 | 150–240 M | **1.1 to 3.6 s** |
| 3D table (Ȳ, Cb, Cr) 9×17×17, tetrahedral, at chroma resolution | 3.0 M pairs | 120–180 | 360–540 M | **2.7 to 8 s** |
| True RGB 3D LUT 17³ or 33³, tetrahedral, full resolution (YCbCr → RGB → LUT → YCbCr) | 6.0 M pixels | 250–400 | 1.5–2.4 G | **11 to 36 s** |

Reading: a chroma table (hue and saturation correction, like the 16-sector stage but finer) fits in a few seconds; a complete 3D LUT turns every photo into a wait of about half a minute. The JPEG goes to the card after this delay; the burst (2.5 fps) and the buffer flush lengthen accordingly. To be measured on the body (time between two card writes), or by counting cycles in the nikon-firmware-tools Java emulator, which already counts them (`FrEmulator.java:70-104`).

### 3.3 Should we do it?

Not first. The hardware covers matrix, per-channel curves, global saturation and hue, and per-sector saturation-hue, in 12 bits and without lost time. The CPU pass is only justified if, once the 16-sector stage has been measured, the remaining ΔE2000 of a preset (for example its dependence on lightness) is worth a few seconds per photo. A variant with no wait at release: a "Develop in <preset>" command in the Retouch menu, applied after the fact.

---

## 4. Adding tables and code

### 4.1 Where to put the data

- 164 KB at `0x3E7000`, 16 KB at `0xEB000`, 8 KB at `0x15E000` (CARTE §3); ~470 KB more by removing 13 languages out of 15.
- Size of a preset [estimated]: 6 camera matrices (one per light type, like Nikon) 108 B; 3 curves in Nikon's compressed format (`courbe_decoder`, 2,047 B each) 6 KB; YCbCr matrix 18 B; sectors 128 B; sharpening and miscellaneous < 100 B. **~6.5 KB per preset**, i.e. more than 20 presets in the 164 KB.
- RAM buffers to decode the curves: the curve is already decoded in `0x83EB586C` (8 KB); two more are needed (16 KB of free SDRAM, to be found, §8).

### 4.2 How to make each preset point to its tables

Three routes, from least to most intrusive:

1. **Data only, in Nikon's tables** (already done for HNCS and Classic Chrome, `patchs/`): replace matrices 0–5 and curves 0–6 of mode Ia, plus, new, the 6 corresponding sector sets (`0x331E0E + 128 × 0…5`). Limit: only one colour preset per colour mode (Ia free, II if we accept AdobeRGB), only one curve per contrast step, no per-channel curves.
2. **A single hook in `0x4B41C`** (recommended, §5): at the end of table loading, if the chosen preset is not "Normal", rewrite the registers `0x40010022`, `0x40010034`, `0x40018400`/`0x4001A400`/`0x4001C400`, `0x4001E400`–`0x4001E47F` (and possibly `0x4001E800`…) from the preset's record. Nikon Hacker technique: replace two instructions with `ldi:32 #hook, r12 ; jmp @r12` (`D5100.cs:43-63`), the hook redoes what was overwritten.
3. **Rewrite the choice functions** (`couleur_chargerMatrice`, `tonalite_construire`, `modesScene_reglages`) to read a table of presets: more code modified, no advantage over route 2.

### 4.3 The menu

- "Optimise Image" stores its value in the high nibble of `0x83CE957F` (0 to 6, CARTE §5 bis): **4 bits, so 16 possible values**. Values 7 to 15 are free if neither B nor A rejects them (the block goes to the A via command 0x07, which probably keeps it in EEPROM). Hypothesis to be tested.
- Labels: D tables of each language (`chaines.py`), by rebuilding one language's table in the free space for longer texts (CARTE §5).
- New entries: reuse existing entries ("True Dark Current" model) or copy the menu into RAM (code patch, CARTE §5 bis).

---

## 5. Recommended architecture

```
NEF (unchanged) ─┐
                 │ task 8, at every photo
RAW ──► engine 0x4001xxxx: linearisation ─► camera matrix (9) ─► 3 curves R,G,B (3×4096)
                 ─► YCbCr matrix + saturation (9) ─► 16 sectors (4×16) ─► sharpening / noise
                 ─► Y, Cb, Cr in SDRAM (12.2 MB)
                          │ task 9
                          └─► [option: CPU pass, hook on table 0xC6220] ─► JPEG encoder 0x40030000 ─► card
```

- **Preset = a record in the free space**: label identifier, B&W flag, 6 camera matrices (or 1), 3 compressed curves, 1 YCbCr matrix, 64 sector values, sharpening settings. The curves, matrices and sectors are **computed off the camera** by the simulator, by minimising ΔE2000 against the target (HNCS, Fujifilm LUT, measurements).
- **Hook H1 (single, mandatory)** in `0x4B41C`, shooting path only. "Normal" does not take it: Nikon rendering intact, and a permanent control.
- **B&W (HP5, Tri-X)**: Nikon's B&W path (`d1c = 1`), matrix `tblMatrices3` replaced by a channel mix derived from the D40's spectral sensitivities (`matrices_spectrales.py`) and from the film's, film curve; a light toning is possible with the 3 per-channel curves.
- **Menu value**: 0 = Nikon Normal, 1 to 6 and possibly 7 to 15 = presets.
- **Hook H2 (optional)** in the `0xC6220` table for a CPU chroma pass, only if §3 justifies it.
- **Loader H0 (optional, later)**: loads `D40EXT.BIN` from the card on a menu action, to develop the code without reflashing.
- **Untouchable**: reset and all of start-up, the update (`maj_*`, flasher `0x15CBE2`), the menu path up to "Firmware version", task 4 which writes the settings to flash, the A firmware.

What comes out of it: the JPEG and the preview embedded in the NEF (same engine) take the rendering; the NEF's RAW data does not change. The NEF's "Optimise Image" metadata carries the menu value; Capture NX will not know the presets (irrelevant for Lightroom).

---

## 6. Flash safety

### 6.1 What can happen

- **Botched data patch** (curve, matrix, text): wrong rendering, the camera starts, we reflash the original through the menu (README, "Flasher"). Low risk. [deduced]
- **Code patch that crashes at start-up**: dead camera. This is what happened to Simeon Pilgrim's D5100: "no longer starts, the LED does not even blink any more", cause "an incorrect sequence of assembler instructions" (type B instruction before a type C one in a delay slot), Nikon repair = motherboard at 50% of the price of the camera, JTAG recovery considered and never reported; and one of the team's D3100s ([Bricked My Camera](https://simeonpilgrim.com/blog/2013/05/23/bricked-my-camera/); [Patching FAQ](https://nikonhacker.com/wiki/Patching_FAQ): "The original camera is being used to learn how to recover dead gear, but presently is still dead"). [source]
- **Power cut during flashing**: the FAQ forbids non-Nikon batteries and mains power during an update. [source]
- **Nikon does not unbrick a body whose firmware it sees as modified.** [source] [dslrbodies](https://dslrbodies.com/cameras/nikon-and-dslr-camera-faq/has-the-nikon-firmware-been.html)
- **D40 recovery mode**: nothing documented. On the D5100, the internal boot ROM has a recovery function in case of a failed update [source, wiki]; it did not save Simeon's D5100, whose firmware was valid but crashed [deduced: it must react only to an invalid firmware]. A "Menu held at power-on, no card" circulates for the D3000 ([iFixit](https://ru.ifixit.com/Answers/View/873412/I+accidentally+flashed+a+Nikon+D300+firmware+to+an+D3000+Camera)), with no confirmation whatsoever: do not count on it.

### 6.2 Rules that follow

1. **No code at start-up.** Every hook is in a user-triggered path (shooting, menu action). If it crashes, the camera still starts, the menus work, we reflash the original.
2. **Never touch** start-up, the update, the update's menu path, task 4, the A firmware.
3. **Hook tested off the camera**: assembled with the FR binutils (patches in `nft/GNU Patches/`), re-read in Ghidra and Dfr, **executed in the Java emulator's FR core** on a fabricated shooting record (the core checks delay slots and counts cycles; step 3 of `emulation-faisabilite.md`).
4. **Delay-slot check**: `patch.py` must refuse a forbidden instruction in the slot of a `jmp:d`/`call:d`/`ret:d` (the cause of the dead D5100). To be added before any code patch.
5. Full Nikon EN-EL9 battery, never mains power; the original firmware ready on a second card.
6. Code patch: on a second-hand D40 we accept losing (price not verified here).

---

## 7. Order of steps, from least risky to most risky

| # | Step | Flash? | Risk | Goal |
|---|---|---|---|---|
| 0 | Extend the simulator: 3 curves per channel, 16-sector stage (two possible readings), then optimise HNCS, Classic Chrome, Positive Film with these stages | no | none | Quantify the ΔE2000 gain of each stage before flashing |
| 1 | Flash `pipboy-menus.json` (text only), return to the original | yes | low | Validate the flash chain and the return |
| 2 | **Sector probe** (data only): in the 6 sets of mode Ia (`0x331E0E`), every other sector at zero gain; photograph a hue wheel in Ia and in IIIa (control) | yes | low | Confirm the stage, measure the boundaries of the 16 sectors, the interpolation, the order of the 4 tables |
| 3 | First preset in data only: matrices + curves + sectors of Classic Chrome in mode Ia | yes | low | Measure the real ΔE2000 against the simulator |
| 4 | Hook H1 in `0x4B41C` (code, shooting path), first with a single visible effect (different blue curve); tested in the emulator | yes | medium | Per-channel curves, then preset records |
| 5 | Menu: labels, values 0–6, then test 7–15 | yes | medium | The "Colour preset" menu |
| 6 | CPU pass H2 (chroma table) if step 0/3 shows a residual worth it; measure time per photo | yes | medium | Residual ΔE |
| 7 | Loader H0 (code from the card on menu action) | yes | medium to high | Iterate without reflashing |

---

## 8. Open points

1. **Exact meaning of the 16-sector stage**: 2×2 matrix or gain + offset, how the sector is computed (angle of Cb/Cr?), interpolation between sectors, before or after the YCbCr matrix. Step 2. Risk-free shortcut: **compare with the D80 firmware** (same EI-137 chip according to Wikipedia), where Nikon may have filled in these tables. Download from Nikon ([D80 v1.11 page](https://downloadcenter.nikonimglib.com/en/download/fw/8.html), `F-D80-V111W.exe`, ~1.13 MB) **not done: to be requested from Thomas**.
2. **Are the three 4,096 tables really R, G, B**, in that order, and is the curve before the YCbCr matrix? Step 4.
3. **CPU frequency** and presence of a data cache: to be measured (timed loop in the hook, or kernel tick duration).
4. **Free SDRAM** for two 8 KB tables and, later, the code loaded from the card: map the occupancy of `0x80000000`–`0x83FFFFFF` (is the update's `0x81000000` buffer also used for images?).
5. **Values 7 to 15 of "Optimise Image"** accepted by the A and by the B?
6. Role of the 1,024-value table (`0x4001EC00`) and of the registers `0x40010006`–`0x40010020` and `0x40010046`–`0x40010056`.
7. **The D40's boot ROM**: does it exist at `0xF0000`–`0xFFFFF`, does it have a recovery mode, how to trigger it? No source.
8. JTAG or the FR debugger mode (Fujitsu DSU) as a recovery safety net: no published success on a Nikon.
9. The toolchain: version of FR binutils to build (patches for 2.22 and 2.24.51 in `nft/GNU Patches/`); a recent C compiler for FR is not verified here.
10. The sensor (ICX413?) and the exact chip: no photo of the D40 motherboard found; the repair manual exists ("wiring diagram" in `camera_matrix.csv:13`) but has not been read.

---

## Sources

- D40 firmware B v1.11, decompiled (`d40-tout.c`, regenerable): functions `0x4B260`, `0x4B41C`, `0x4BE82`, `0x320CD8`, `0x3234BE`, `0x322606`, `0x3209DE`, `0x3229CA`, `0x324020`–`0x324124`, `0x47D10`, `0x4883A`, `0x49A7C`, `0x4A164`, `0x65E0C`, `0x66510`, `0xC0F90`, `0xC1314`; data `0x331E0E`, `0x332888`, `0x33270E`, `0x331AF0`, `0xC6220`, `0xC62D0`, `0xD056C`, `0xD06F8`.
- `CARTE.md` §2, §3, §5, §5 bis, §7, §10; `README.md` (Classic Chrome dissected, HNCS); `recherche/emulation-faisabilite.md`.
- nikon-firmware-tools: `Nikon-Patch/LocalUI/D5100.cs:43-63, 107, 226-251, 271, 277`, `D300.cs`, `D3100.cs`; `wiki/cameras/camera_matrix.csv:13`; `Java/Emulator/.../disassembly/fr/FrInstructionSet.java:23-30, 1582, 1714`; `Java/Emulator/.../emu/FrEmulator.java:70-104`; `GNU Patches/`.
- nikonhacker.com wiki (Wayback Machine): [Understanding Firmware](https://nikonhacker.com/wiki/Understanding_Firmware) (23/03/2023), [Patching FAQ](https://nikonhacker.com/wiki/Patching_FAQ) (23/03/2023), [Firmware Development](https://nikonhacker.com/wiki/Firmware_Development) (09/03/2022), [Patch limitations](https://nikonhacker.com/wiki/Patch_limitations) (23/03/2023). The wiki's "D40" page is empty.
- [Simeon Pilgrim, Bricked My Camera](https://simeonpilgrim.com/blog/2013/05/23/bricked-my-camera/) (23/05/2013).
- [Wikipedia, Expeed](https://en.wikipedia.org/wiki/Expeed); [Wikipedia, Milbeaut](https://en.wikipedia.org/wiki/Milbeaut); [Fujitsu, Milbeaut M-4, 12/07/2006](https://info.archives.global.fujitsu/global/about/resources/news/press-releases/2006/0712-01.html).
- [Magic Lantern, 30C3, 28/12/2013](https://fahrplan.events.ccc.de/congress/2013/Fahrplan/system/attachments/2246/original/Magic_Lantern_30C3.pdf); [Magic Lantern wiki](https://wiki.magiclantern.fm/my_own_sandbox).
- [Thom Hogan, Has the Nikon firmware been hacked yet?](https://dslrbodies.com/cameras/nikon-and-dslr-camera-faq/has-the-nikon-firmware-been.html).
- [iFixit, D300 firmware flashed onto a D3000](https://ru.ifixit.com/Answers/View/873412/I+accidentally+flashed+a+Nikon+D300+firmware+to+an+D3000+Camera).
