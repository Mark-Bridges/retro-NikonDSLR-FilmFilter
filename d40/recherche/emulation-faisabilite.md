# Running the D40's B firmware locally: feasibility study

Study of October 2026. Nothing was installed or modified outside this file. Key: **[lu]** (read) = read in the code or data on this machine, **[web]** = verified on GitHub today, **[supposé]** (assumed) = untested reasoning. No durations in hours: costs are in "tiers" (S, M, L, XL) and in number of files or lines to write.

Local sources: `CARTE.md` and `README.md` of this folder; clone of nikon-firmware-tools in `<working folder>/nft/` (referred to as `nft/` below), folder `nft/Java/Emulator/src/main/com/nikonhacker/` (referred to as `nh/`).

## Summary in ten lines

1. The nikon-firmware-tools emulator contains a **real, complete FR core** (instruction set, branch delays, interrupts, timers, serial link, ports). Its default reset address is **0x40000, the same as the D40's** [lu: `nh/disassembly/fr/FrCPUState.java:14`].
2. But the "camera" assembly is **hard-wired for the D5100/D7000**: an FR (Expeed 2) linked to a Toshiba TX19A (TMP19A), IMX071 sensor, ST95040, D5100 front panel [lu: `nh/emu/EmulationFramework.java`]. No config file, no code for the D40 (nor for the D80/D90, despite `conf/BD800111.dfr.txt` which only serves the disassembler).
3. The D40 has **two FRs** (B and A), not FR + TX. The emulator only knows how to link FR + TX; the D40's A is an FR: either a scripted "fake A" or a second FR core is needed (structural modification).
4. **Full boot of B (up to the menu screen): feasible but long and uncertain** (tier XL). The main risk: the wait loops on hardware registers that nobody has documented for the D40.
5. **The most profitable option: run only the drawing functions** (text, icons, blocks) in the Java emulator's FR core, giving it the RAM initialised by hand, to produce a menu PNG (tier M). The drawing functions are pure routines on memory, with no kernel call.
6. An even cheaper variant, and the most robust for **your real needs** (palette, fonts, texts, icons): reimplement the rendering in Python from the data (tier S to M). It is the best cost/reliability ratio, and it also serves as a cross-check of option 5.
7. Unicorn, QEMU, MAME: **none supports the FR** [web]. Ghidra (EmulatorHelper) can run isolated functions with the fr60 module, but with fewer guarantees than the Java emulator's core.
8. For the **image rendering**, a Python simulator of the pipeline (matrices, curves, YCbCr, JPEG) applied to a NEF is **more relevant than emulation**: everything it needs is already extracted (decoded curves, matrices, tables). Emulating the hardware image engine is out of reach.
9. To install, if the recommendation is followed: `rawpy` (via pip) to read NEFs, possibly nothing else (Pillow and numpy are already there; `outils/raw_lineaire.swift` already reads RAWs with CoreImage, without installation).
10. Recommended order: (1) Python rendering of the menus, (2) image rendering simulator validated on NEF+JPEG pairs, (3) execution of the drawing functions in the FR core, (4) only if these three are not enough, full boot.

## 1. The nikon-firmware-tools emulator

### What it is

- Folder `nft/Java/Emulator/`: Swing application (396 Java files), built by Ant (`build.xml`), "Java 1.7" according to `Readme.txt`, libraries in `lib/` (xstream 1.4.2, jgraphx, miglayout, rsyntaxtextarea…) [lu]. Launched by `batch/startEmulator.sh`. It should compile the way Dfr was (JDK 17 + direct `javac`), but this is not tested [supposé].
- The `Readme.txt` points to `nikonhacker.com/wiki/NikonEmulator` for the user guide. **The page cannot be found today** (404 from `WebFetch`): I therefore could not read the documentation or the forum. Everything that follows comes from the code. The repository's root `README.md` only says "tools used for the reverse engineering of the Nikon D5100, D7000" [lu].
- The folder `nft/wiki/cameras/camera_matrix.csv` gives the known processors: D90 = MB91F637 (FR), D7000 and D5100 = TMP19A44 (TX) + "EL-154" ASIC; **the D40's cell is empty** (D40: 2006, CCD 3008×2000, no processor data) [lu].

### Which cameras

- Supported end to end: **D5100 and D7000**, two chips: `Constants.CHIP_FR = 0` (Expeed, the B) and `CHIP_TX = 1` (the TMP19A that handles keys, mechanics, viewfinder) [lu: `nh/Constants.java`, `EmulationFramework.java`]. `Constants` also mentions `CHIP_ARM = 2` (disassembly only).
- Proof of the D5100 wiring in `EmulationFramework.java`:
  - FR: `Imx071` (sensor) linked to the CSIO1 link, `Ei155` (sensor bridge) to CSIO0;
  - TX: `St95040` EEPROM, viewfinder LCD driver, `Nhhs2` flash charger, F mount, `D5100FrontPanel` (keys wired to pins PG0-PG4, PA0-PA3…, with the D5100 camera's ball references in comments), mirror;
  - `data/D5100-eeprom.bin` and `D3100-eeprom.bin` are EEPROM dumps provided.
- The code itself says "this is D5100 specific. Make it generic" (TODO, line 527) [lu].

### How far: screen, menus, buttons

- **Screen**: `FrLcd` converts a YCbCr buffer of the FR's memory to RGB, with **D5100 addresses hard-coded**: Y at `0xCE57DC60`, Cb at +0x64000, Cr at +2×0x64000, 640×480, 4:2:2 format [lu: `nh/emu/peripherials/lcd/fr/FrLcd.java`]. The `ScreenEmulatorFrame` window nevertheless receives the Y/Cb/Cr addresses, the width and the height as parameters and shows them in editable fields [lu]. For the D40 it is therefore enough to point at the buffer (read at `0x83CE0230`, CARTE §9), **but** the conversion assumes 4:2:2: the D40 is 4:2:0 (chroma 320×240 at +0x4B000 and +0x5DC00). Fix: about ten lines in `updateImage` (repeat each chroma row for two luminance rows).
- **Buttons**: only `D5100FrontPanel` exists (TX side). For the D40, the keys are read by A or B (not established; B has ports `0x50000104`…): a D40 panel would be needed (one class, but first we need to know which pins) [supposé].
- **Menus**: nothing indicates that the team ran a complete menu; the project mainly serves to trace execution, inspect the ITRON tasks (`nh/itron/fr/`) and the peripherals. I found no capture or documentation asserting the opposite [not verified, for lack of the wiki].

### Processor A and serial link

- For both chips: `interconnectChipSerialPorts` links the FR's serial ports to those of the TX, `interconnectChipIoPorts` links ports, `connectLcdScreenRelatedPins` and `connectFrontPanelPins` pins [lu: `EmulationFramework.java` ~l. 450-470]. This "other processor" is an **emulated TX19A** (`TxEmulator`).
- On the D40, the B↔A link is the FR's serial port 0 in synchronous mode, with a handshake on `0x50000104` bit 6 and `0x50000106` (CARTE §10 bis); the other end is an **FR** (A firmware, loaded at `0xC0000`). The emulator hard-codes `platform[CHIP_FR]` and `platform[CHIP_TX]`: making it accept two FRs is a rework of the platform array (`emulator[chip]`, `isImageLoaded[chip]`, per-chip preferences), not a setting.
- Realistic option: **do not emulate A**, plug in place of the TX a Java `SerialDevice` (model: `DummySerialDevice`, `SpiSlaveDevice`, `Ei155`) that answers the 48 commands of `tblCommandesA` (0xE482C) with plausible settings (dial mode via command 0x14, settings via 0x08…) [supposé]. The exact byte format on the wire is not yet decoded (CARTE §10 bis says "to be read in assembly"): this is a prerequisite.

### Peripherals already modelled, usable or not for the D40

Address blocks listened to by the FR emulator [lu: `nh/emu/memory/listener/fr/`] and their correspondence with what CARTE.md saw in the D40's B:

| Emulator (D5100) | Content | Seen in the D40's B (CARTE §2) |
|---|---|---|
| `0x4002xxxx`, `0x400Fxxxx` (Expeed4002) | resolution converter | `0x40020000`: resizing engine (3×4 matrix, 8-bit tables) |
| `0x4003xxxx` (40X3) | JPEG codec | `0x40030000` (role not established); hardware JPEG called by `0x49A7C` |
| `0x4006xxxx` (Expeed4006) | to be checked | `0x40060000`: 256-bin histogram |
| `0x4018xxxx` | to be checked | not seen |
| `0x5000xxxx` | I/O ports | `0x50000000`: ports |
| `0x6300xxxx`/`0x6400xxxx` | SD controllers | not seen |
| `0x6B00xxxx` | shared interrupt circuit | not seen |
| `0x0000_00xx` (ExpeedIoListener) | 16/32-bit timers, serial ports 0x60…, ICR 0x440 | timer 2 and SMR0 at FR addresses (`TMRLR2`, `SMR0`): same family |

The register family is therefore **close** (same 0x4002 / 0x4003 / 0x4006 / 0x5000 split), but not identical: the D40 also uses `0x40010000` (conversion tables), `0x40040000`, `0x40070000` (memory controller), `0x400E0000`, which the emulator does not know. Consequence [supposé]: an unknown register behaves like plain RAM. This is enough for writes, but **any loop that waits for a hardware status bit spins forever**.

### What a D40 would require (work, by tier)

1. A "D40-B" platform in `EmulationFramework` (or a neighbouring class): FR alone, RAM at addresses `0x68000000` (internal), `0x83000000`… (external, ≥ 0x3E0000 bytes), `0x81000000` (buffer); image loaded at `0x40000` (already the default); tier M.
2. Reset vector at `0xEFC00` (table of 256 vectors, vector 0 → `0xC0F90`): the emulator uses `RESET_ADDRESS = 0x40000` as initial PC and not the vector; the PC and the table base register (TBR) must be set so that interrupts find `0xEFC00` again [supposé, to be read in `FrCPUState`/`FrInterruptController`]; tier S.
3. Memory controller `0x40070000`, timers, serial 0: basic models exist; we will have to **run the reset up to `0xC1610` and note each hardware wait** by reading the register logs (the emulator can record them); tier L, number of loops unknown.
4. Fake A (see above); tier L.
5. LCD: adapt `updateImage` to 4:2:0 and addresses by pointer; tier S.
6. All of the above before having the **interface**: task 16 (interface, 0x14D804) depends on the REALOS kernel which is ordinary FR code (INT #0x40, handler `0xC1586`): the emulator runs it as is if it implements `INT`; no emulation of high-level syscalls (the emulator reads the ITRON structures but runs the real kernel) [lu: `nh/itron/*` are views, not replacements].
7. Image engine (resize, JPEG, histogram, tables 0x40010000): `FrJpegCodec` (580 lines) and `FrResolutionConverter` (323 lines) were written for the D5100; their compatibility with the D40 is **unknown**. For reading a photo (playback screen), it matters; for the menus, no.

Overall estimate of a boot up to a displayed menu: **tier XL** (dozens of "launch, find the blocked loop, model the register" iterations). No guarantee of getting there, because the D40's registers are not documented anywhere but in your own map. [supposé]

### Maintenance trap

The repository is alive at the top (last local commit: a dependency update of the JS patcher, July 2026 [lu]) but the Java emulator dates from before about 2015 (xstream 1.4.2, Java 1.7) [supposé from the libraries]. It will compile, but without a maintainer.

## 2. Other options

| Tool | FR supported? | Verdict |
|---|---|---|
| **Unicorn** | No. Architectures: ARM, ARM64, M68K, MIPS, PowerPC, RISC-V, SPARC, S390X, TriCore, x86 [web: README and `qemu/target` of the unicorn-engine repository, 2026-10: `arm i386 m68k mips ppc riscv s390x sparc tricore`] | Unusable without writing an FR core in QEMU/TCG (tier XL) |
| **QEMU** | No. `target/`: `alpha arm avr hexagon hppa i386 loongarch m68k microblaze mips or1k ppc riscv rx s390x sh4 sparc tricore xtensa` [web] | Same |
| **MAME** | A folder `src/devices/cpu/fr` exists (Fujitsu FR, by AJR) but the file says "Currently this device is just a stub with no actual execution core": **disassembler only** [web: `fr.cpp`, `frdasm.cpp`] | No execution |
| **GDB sim / binutils** | The `fr30` port exists in binutils for the FR30 (assembler/disassembler; Ghidra names it "fr30" as an external name); the `sim/fr30` folder returns 404 on GitHub [web] | No usable simulator |
| **Ghidra EmulatorHelper** | Yes, via the `ghidra-fr60` module already installed (`~/Library/ghidra/ghidra_12.2_PUBLIC/Extensions/ghidra-fr60`, FR60 instruction set in SLEIGH, 1,348 lines in `fr60.sinc`, `delayslot(1)` present for branches) [lu] | Usable for isolated functions (see below) |
| **FR core of the Java emulator** | Yes, complete, with tests (`nh/../test/.../FrEmulatorTest.java`) [lu] | Best execution engine available |

### Ghidra EmulatorHelper in detail

- **For**: already installed (Ghidra 12.2, `brew`), D40 project already analysed (`regen-complet/ghidra-proj`), symbols already set; one writes a script (Java via `analyzeHeadless`, or Python via PyGhidra) that creates the `EmulatorHelper`, writes registers and memory, sets the PC, runs until return, then reads memory [supposé, standard Ghidra API].
- **Against**:
  - the regeneration log (`regen-complet/regenerer.log`) already shows p-code errors in the kernel (`Unable to resolve constructor at 000c1d3e`, `Program does not contain referenced instruction: 000c262e`): the FR60 module is not perfect, rare instructions or overlapping instructions ("overlaps instruction" warnings in the pseudo-C) may make it fail [lu];
  - the coprocessor is "completely neutralised" according to the module's readme [lu];
  - `INT #0x40` has no useful semantics: every kernel call must be intercepted;
  - slowness: p-code interpreted instruction by instruction; sufficient for a few thousand drawing functions, not for a boot.
- **Verdict**: good for testing **one** function (e.g. `texte_afficherLignes`) as an intermediate step, less reliable than the Java core for a call chain. Tier M.

## 3. The "partial" approach: drawing a menu without booting the camera

### What the functions draw (read in `d40-tout.c`)

- `osd_tracerBloc` (`0x7BD56`): computes the destination address in the buffer `*(0x83CE0230)` (row of `0x280` bytes for luminance, chrominance at `+0x4B000` with `(x>>1) + (y>>1)*0x140`), copies a 1-bit-per-pixel bitmap block into a working area in internal RAM (`0x68000A55`) through `FUN_0004532a` (plain memory copy), then `FUN_0007be46` writes Y, Cb, Cr pixel by pixel where the bit is 1 (values passed as parameters 6, 7, 8). No kernel call. **Entirely deterministic.**
- `icone_dessiner` (`0x7C904`): walks the icon's tile list (`tblIcones`, 4 bytes per tile), looks for the sheet in the descriptors at `0x83CE3FDC` (12 bytes, width/height/bits per pixel/data), takes the colour from the palette `0x83CE3FD8` (= `0x1B0000`) then calls `osd_tracerBloc` (or `FUN_0007C044` for the ×2 enlargement). No kernel call.
- `texte_parIdentifiant` (`0x7C1A0`): chooses the table (bits 13-15 of the identifier → D, C, B or A according to `0x83CE3FEC/3FF0/3FF4/3FF8`), then `texte_afficherLignes`. No kernel call in what was read (the rest of the body was not read in full: **to be checked**).

### Option 3a: run these functions in the FR core

Principle [supposé]:
1. Memory: load `BD400111.bin` at `0x40000`; copy by hand `0x1544C4–0x15D528` to `0x83CDFFB0` (constant offset `0x83B8BAEC`, CARTE §2); zero the BSS (`0x83CE9018`–`0x83D02147`); allocate `0x68000000` (internal RAM, drawing variables) and a screen buffer of 640×480 + 2×320×240 bytes whose address is written to `0x83CE0230`.
2. Call the desired routine (PC, registers R4-R7 for the parameters, return in RP) and run until return. The Java core exposes a `main` that loads a binary and sets the PC (`FrEmulator.main`, which is however incomplete: it creates the emulator without launching the loop; a small test program like `FrEmulatorTest` is needed).
3. Convert the buffer to PNG (Y/Cb/Cr → RGB, like `FrLcd.updateImage`).

What makes it reliable: we run **exactly** the camera's code on its real data (so any palette, icon, text table or font change made by `patch.py` is taken into account, including if the patch changes the code).

What makes it costly: to draw a **whole menu screen**, we must either call the function that composes the screen (`ecranNNN_entree`, the menu engine, which reads the settings and may call the kernel), or reproduce by hand the "title, rows, icons, cursor" sequence from `ecrans.tsv`/`menus.txt`. The first route leads back to kernel calls (semaphores, flags) to simulate; the second amounts to rewriting the layout, so doing 3b with an execution engine on top. [supposé]

Tier: M for one function (text or icon); L for a complete screen driven by the real menu logic.

### Option 3b: Python reimplementation

What is **already established** (CARTE §9, §5, §5 bis) and suffices for a first rendering:
- palette 104 × `00 Y Cb Cr` (`outils/palette.py` already knows how to read and convert it);
- output buffer 640×480, 4:2:0;
- glyphs: descriptor sheets at `0x1B01A0`, character widths at `0x1B064C` (1 byte) and `0x1B05E4` (2 bytes, `0x81 xx`);
- icons: `tblIcones` `0x157904` (4-byte tiles: position in nibbles, colour index, sheet, glyph);
- texts: `outils/chaines.py` already gives the strings by language and by identifier;
- menu tree: `outils/menus.py` + `desassemblage/ecrans.tsv`, `menus.txt` (on-screen positions in the menu header `+0x18`).

What is **missing** (to be decoded once, by reading `texte_afficherLignes`, `0x7C440` and the screen functions):
- the exact format of a glyph sheet (bit organisation, height, line spacing);
- the layout: alignments, line breaks, colour of the cursor and highlight, shading;
- the dressing of each screen (titles, bars, dial pictograms) when they are drawn by code and not by a table.

Reliability: very good **on what is in the data** (palette, text, icons), medium on the **layout** (until compared with a real photo of the D40's screen). A rendered menu screen must be compared with a real capture of the camera (photo of the screen): it is the only real test, to be planned before relying on it.

Tier: S for "palette + one icon + one string"; M for a complete menu list screen; L for all the screens, but the screens most useful for your modifications (Optimise Image, the 7 renderings, the list of modes) are simple lists.

### Which to choose

| Criterion | 3a (run the functions) | 3b (reimplement in Python) |
|---|---|---|
| Fidelity to code modifications | exact | none (follows the data only) |
| Fidelity to the layout | exact for the primitives; to be rebuilt for the screen | to be deduced |
| Technical risk | p-code gap (Ghidra) or compilation of an old Java emulator | low |
| Reuse | a sandbox for what follows (other functions, boot) | simple Python scripts, re-runnable at each patch |
| Dependencies | JDK 17 (already there), compilation of the clone | Pillow, numpy (already there) |
| Cost | M to L | S to M |

**Recommendation: start with 3b, then 3a on the primitives only**, to use it as a **calibration test**: the Python rendering must give the same pixels as the execution of the real functions (`osd_tracerBloc`, `icone_dessiner`). If the two agree on 20 or 30 cases, 3b is validated without a photo of the screen. [supposé]

## 4. Image rendering: Python simulator rather than emulation

### Why it is more relevant

What you want to preview (tone curve, colour mode, saturation, hue, sharpness) depends on a pipeline already described in CARTE §7:
- camera → RGB matrices: `0x332888`, `0x33270E`, `0x331B98`, 18 matrices chosen by colour mode and light;
- 4,096-entry tone table over 12 bits, built by `tonalite_construire` (`0x323C22`) from 21 curves + 7 curves + the custom curve, fine correction `0x33692E`, already decoded by `outils/courbes.py` (which re-encodes byte for byte);
- 21 YCbCr matrices (contrast and saturation linked);
- standard JPEG quantisation tables (`0xA23C4`, `0xA2404`).

Emulating this pipeline would amount to emulating in addition **the hardware** (`0x40010000`, `0x40020000`, `0x40060000`, the JPEG codec), whose registers are documented nowhere; the Java emulator's peripherals, written for the D5100, do not match [supposé]. The Python simulator only needs the **tables**, which are read and verified.

### What is still missing for an exact simulator [supposé]

- the moment at which white balance and gain apply (before or after the matrix?);
- sharpening (`sharpening`, setting 0-6) and noise reduction: hardware algorithms, **not read**; to be approximated then calibrated on pairs;
- demosaicing (hardware): LibRaw gives an equivalent, not an identical one;
- the curve's input: CARTE says "very probably linear 12 bits" (probable, not proven);
- the 21 YCbCr matrices and the exact order of operations (matrix, curve, YCbCr).

### Decoding the NEF

- **What is already there without installing anything**: `outils/raw_lineaire.swift` (CoreImage `CIRAWFilter`, 16-bit linear sRGB TIFF output, reduction). Limit: the macOS decoder applies **its own** white balance and **its own** matrix; the output is not "raw sensor" but "linear scene", which disturbs fine calibration [supposé].
- **To install, recommended**: `rawpy` (`python3 -m pip install --break-system-packages rawpy`, wheel package that embeds LibRaw; rule from your memory: `--break-system-packages`). It lets you retrieve **the raw 12-bit Bayer array**, the blacks, the NEF's white balance coefficients, and a linear output without a curve (`gamma=(1,1)`, `no_auto_bright=True`, `output_color=raw`, explicit `user_wb`). LibRaw handles the D40's NEFs (12-bit, compressed) [supposé, LibRaw's support for the D40 is old and standard; to be confirmed with the first file]. Why: it is the only way to apply **your own matrix** (the firmware's) instead of macOS's.
- `dcraw` is not needed (not installed; rawpy does better). `exiftool` is already there (`/opt/homebrew/bin/exiftool`) to read the settings of a shot (WB, Optimise Image, colour mode, compressed NEF).
- Pillow and numpy are already present. No need for scipy for a first version.

### Validation

1. Corpus: **NEF + fine JPEG pairs** recorded as RAW+JPEG at the same instant on your D40 (the JPEG is the camera's rendering). Mostly needed for: Optimise Image Normal / Softer / Vivid / More Vivid / Portrait / Black and White, colour mode Ia / II / IIIa, with a scene of neutral greys (grey card or ColorChecker) to separate the curve from the colour.
2. Measurement: on patches of the chart, compare the camera's JPEG value with the simulator's, in Lab space: ΔE2000 per patch and on the reduced image (for example 1/8) to be free of sharpening. Target threshold to be set before measuring (for example mean < 2, maximum < 5); it is debatable, it is not a standard.
3. Separate the errors: (a) curve alone on the greys (ΔL), (b) matrix on the colours, (c) saturation and hue, (d) sharpening last, on a slanted edge.
4. Independence check: **validate on shots that were not used for calibration** (one half to calibrate, one half to test).
5. Internal check already available: the cross-check of the curves (decoded curve 17 coincides with the factory custom curve, CARTE §7) shows that the "curve" part is exact; any remaining discrepancy comes from the matrix, the white, the sharpening or the demosaicing.

Tier: M for a first simulator without sharpening (camera matrix + curve + YCbCr + JPEG), L with calibration of sharpening and noise reduction.

The same simulator serves as a **preview of the recipes** (`patchs/classic-chrome-groupe0.json`, curves output by `courbes.py patch`) before flashing: this is the main gain for your original goal.

## 5. Quantified conclusion

Profitability notes: value = usefulness for previewing your modifications (1 to 5), cost in tiers, risk of failure.

| Rank | Step | Value | Cost | Risk | What we get |
|---|---|---|---|---|---|
| 1 | **Image rendering simulator** in Python (rawpy + firmware tables), validated on 5 to 10 NEF+JPEG pairs | 5 | M (L with sharpening) | Low to medium: sharpening, demosaicing and order of operations not read | Reliable preview of a film rendering before flashing, numerical comparison with the camera |
| 2 | **Python rendering of the menus**: palette, fonts, texts, icons, menu lists | 4 | S for one screen, M for the lists | Low on the data; medium on the layout (to be compared with a photo of the screen) | PNG of the menu screen for palette, labels, icons, string lengths (whether they overflow or not) |
| 3 | **Calibration by execution** of the primitives (`osd_tracerBloc`, `icone_dessiner`, `texte_parIdentifiant`) in the Java FR core (or Ghidra EmulatorHelper as a fallback) | 3 | M | Medium: RAM initialisation by hand, calls hidden in the body of `texte_afficherLignes` | Proof that step 2 draws the same pixels as the real code; also useful if code is modified |
| 4 | **Execution of the complete screen** (menu engine driven by the real logic) | 3 | L | High: kernel calls, dependencies on state (settings received from A) | Rendering of a screen without rewriting its layout |
| 5 | **Full boot** of B in the Java emulator (D40 platform, fake A, hardware loops) | 5 in principle, 2 in practice | XL | Very high: undocumented D40 registers, wait loops, A to simulate, no readable wiki | Virtual camera with keys; the only way to test code (not data) |
| 6 | Unicorn / QEMU / MAME with a new FR core | 1 | XL | Very high | Nothing that step 5 does not already bring |

Decisions to take in order:
- Do 1 then 2 without waiting: together they cover what your current patches modify (curves, matrices, palette, texts, icons).
- Do 3 **only** if, in 2, a screen rendering does not look like the photo of the real screen: it is the way to know whether the error comes from the layout or the data.
- Launch 5 only if you move on to **code patches** (new menu entry, Street mode, auto ISO), where the only alternative is to flash blind. For data patches, 1 and 2 suffice, and the route stays low-risk (the boot loader is never overwritten, CARTE §3).

## 6. Risks and uncertainties

- **nikonhacker.com wiki and forum**: `NikonEmulator` page 404; no reading of the forum. The conclusions on the emulator therefore come from the code, not from usage reports. An archived version (Wayback Machine, "dead link = Wayback" rule from your memory) could confirm how far the authors went (screen, menus); to be tried before launching step 5.
- **Compatibility of the D40's Expeed with the D5100's**: same family of blocks (0x4002, 0x4003, 0x4006, 0x5000), but two generations apart (the D40 dates from 2006); hypothesis, not verified register by register.
- **B↔A link**: format on the wire not decoded; without it, no reliable fake A.
- **Body of `texte_afficherLignes`** and layout functions `0x7C440`: not read in this study; they may hide a kernel call or a dependency on state.
- **LibRaw support for the D40**: presumed, to be confirmed on a real NEF before any calibration.
- **Nothing installed**: `rawpy` alone is recommended; Java (JDK 17 and 25), Ghidra 12.2 with the fr60 module, Pillow, numpy and exiftool are already present.
