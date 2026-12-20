# D200 V1: adversarial review before flashing

Independent review of October 2026 (timestamp read from `date`), done before any flash. File reviewed: `build/d200/v1/B2000201.BIN`, sha256 `402f00f5b0e3efb88af912548bec92b0b996e919a07f09d700ea0fdefdde92c9`. Nothing was flashed, nothing in the project was modified (working files kept outside the repository, in the session's temporary folder). *Verified* = read in the bytes or the disassembly, or replayed, with the proof cited; *hypothesis* = deduced, not proved by the binary.

Tools: Python, `openssl`, `unar`; Ghidra 12.2 with the FR60 module (`fr60:BE:16:default`, base `0x50000`), run from the command line with a linear-disassembly script written for this review; the nikon-firmware-tools disassembler (`d200emu.py desassembler`), independent of Ghidra; the project's emulator. Nothing was installed.

## Verdict: GO, with a condition

> **Update after the October delta**: condition 1 is met. Final verdict: **GO** on `build/d200/v1/B2000201.BIN`, sha256 `bb052a60…151d53`, following the procedure of `d200-firmware-image.md` §10 exactly as written (proof: the "October delta" section, at the end of the document). What follows is the review of the `402f…` file.

The file is clean: every changed byte is explained by the recipe, the update chain is intact to the byte, the camera will accept it, and the added code is correct (registers, stack, delay slots, return). **Only one brick risk is specific to this patch** (finding 1). It is not proved, but it can be removed at low cost.

Conditions, in order:

1. **Move the presets block** (code, tables, 4 slots: 18,642 bytes, currently at `0x3FA000-0x3FE9FF`) into the `0x170000-0x17FFFF` sector, for example at `0x177000-0x17B9FF`. Then: redo the JSON and the build, rerun `d200emu.py verifier`, and check that **every touched sector already contains Nikon bytes** (check from finding 1). If Thomas prefers to flash the current file, he knowingly takes the risk of finding 1, covered only by the D40 precedent.
2. Flash **that file** (sha256 `402f…`, or the one that comes out of condition 1), **never** the cached file that `d200-preglages.md` §9 points to (finding 2).
3. Before the flash, read on the camera, under Setup › Firmware version, **A 2.01 and B 2.01**. Today, the only source is Thomas's word (October).
4. EN-EL3e battery fully charged or mains adapter, card formatted in the D200, `B2000201.BIN` the only `B200….BIN` file at the root. Have a second card ready with the original (`build/d200/origine/B2000201.BIN`, sha256 `b7ce…07d1`).

## Findings, from most to least serious

### 1. The presets block is written into three sectors that Nikon has never programmed on the D200 (hypothesis; severity: brick if it comes true)

**What is verified.** V1 touches 10 flash sectors. Seven already contain Nikon bytes and are therefore programmed at every official update: `0x050000`, `0x0C0000`, `0x0D0000`, `0x170000`, `0x240000`, `0x250000`, `0x3B0000`. Three contain **no** Nikon byte in 2.01: the 8 KB sectors `0x3FA000`, `0x3FC000` and `0x3FE000`. Nikon's update erases them, then never writes them: the flasher skips `0xFFFF` words (`FUN_0015c9c4`: `CMP R0=0xFFFF` then exit, `0x15C9D0-0x15C9DA`). No runtime flash writer goes there either. I listed every call to the primitives `0x72BD4` (erase) and `0x72BE6` (write): 6 functions, which target `0x1D0000`, `0x1E0000`, `0x1F0000`, `0x410000`, `0x420000`, `0x430000` and `0x440000`.

**What makes a protection worrying (hypothesis).** The geometry read in the code matches a 4 MB chip with boot sectors at the top:
- 8 sectors of 8 KB at `0x3F0000-0x3FFFFF` (RAM table `0x97984150`, copied from `0x1538CC`: starts `0x3F0000` to `0x3FE000`, sizes `0x2000`);
- flash commands sent to `0x400AAA` and `0x400554`;
- test `(address & 0x3F0000) == 0x3F0000` in `FUN_0015c844`, which also holds for `0x7F0000`;
- logs and factory settings at `0x410000-0x44FFFF`, just below the start of the firmware seen as a mirror.

On this type of chip (AMD and Fujitsu families), the WP# pin held low protects the **two extreme sectors**: here `0x3FC000-0x3FFFFF`, where the end of Positive, FP4 and HP5 sit. If that is the case on the D200 board:
- erasing those sectors "succeeds" without doing anything (they are already blank, the blank check `FUN_0015c936` passes);
- programming, however, fails (`FUN_0015ca28` returns 0 at the first word whose bit 7 is 0), as does the read-back;
- the flasher retries three times (`0x15C756-0x15C802`), then gives up.

Yet, on each attempt, it first erases `0x0E0000` (vectors), `0x050000-0x0DFFFF`, `0x120000-0x1CFFFF` and `0x200000-0x40FFFF`, and it writes `0x050000-0x0EFFFF` **only last**. A failure at `0x3FC000` would therefore leave the camera with no vectors and no main code. Only the loader would remain, and it is not in the file and has never been read.

A Nikon update cannot reveal this protection: it never writes anything in those sectors. The D200 firmware contains no code that would drive WP#.

**For.** The D40's B V5 (`build/d40/V5/2-ensuite-processeur-B/BD400111.BIN`, sha256 `bfa6eb0b…`, flashed in October in the evening, "everything seems OK") contains data in the 8 sectors of 8 KB, including `0x3FC000` (8,182 bytes) and `0x3FE000` (1,404 bytes). Its flasher has the same commands (`0x400AAA`, `0x400554`) and the same split at `0x3F0000`, and the D40's original also leaves this area blank. On the D40, these sectors can be programmed.

**Against.** It is another board, from another year, perhaps another chip. Nothing in the D200 binary proves that these two sectors can be programmed.

**Remedy.** The space `0x1765EA-0x17FFFF` is 39,446 bytes. It is entirely `0xFF`, and no `LDI:32` constant in the firmware points beyond `0x176590` in this sector. It lies in the `0x170000` sector, where Nikon has 24,444 bytes and where V1's "Positive" text is already placed (`0x176600`). In `outils/d200_preglages.py`, it is enough to change `CODE`, `TABLES` and `EMPLACEMENTS`, for example `0x177000`, `0x177200` and `0x177400`, which gives an end at `0x17BA00`. The area stays within the ranges rewritten by the update (`0x120000-0x1CFFFF`) and outside the forbidden zones. Less good fallback: `0x3F72A8-0x3FBFFF` (19,800 bytes), outside the two extreme sectors but never programmed by Nikon either.

### 2. Two "combined" files are circulating, and the presets doc points to the wrong one for the flash (verified; severity: procedure)

- `recherche/d200-preglages.md` §2 announces a combined file "22,847 bytes, CRC `0835`, sha256 `389a955b…`". Its §9, step 2, says to flash `~/Library/Caches/d40-emulateur/d200/firmwares/d200-preglages-combine/B2000201.BIN`. That file exists, with sha256 `389a955b…`. It **is not** `build/d200/v1/B2000201.BIN` (`402f…`, CRC `6a7d`, 22,592 bytes).
- Differences (`cmp` then sweep): data only, namely the Tri-X curve `0x3B27D4-0x3B32DC` and the slots `0x3FA401-0x3FE9FF` (curves without the shoulder added later), plus the CRC. The code `0x3FA000-0x3FA16B` is identical.
- That file was neither reviewed here, nor played by `d200emu.py verifier` (which builds `d200-combine`, sha256 `402f…`). §2 and §9 of `d200-preglages.md` must be corrected, or the file removed from the cache.

### 3. The hooks do not run at start-up (strong hypothesis, supported)

- Only three code blocks are modified: `isp_chargerPuce` (`0x5DA2B-0x5DA2D`), `FUN_000cd9a2` (`0xCDFB1-0xCDFB3`) and `FUN_000d57e6` (`0xD7842-0xD789D`, B&W patch). All three belong to the image chain. Verified (each byte attributed to its function from the Ghidra pseudo-C headers).
- Only callers: `0x5D500` (`FUN_0005d444` → `isp_chargerPuce`) and `0x5D6B4` (`FUN_0005d616` → `FUN_000cd9a2`), from a byte sweep (relative `LDI:32` and `CALL`). These two functions come from `FUN_0005cc64` and from functions at `0x6Axxx-0x6Cxxx`. Verified.
- `FUN_0005cc64` is a task (data word at `0xE3060`, in the task table). It loops on `FUN_00051992`, which waits for flags and pulls a job from a shooting queue, before calling `FUN_0005d616`. At start-up, the queue is empty. Verified (code reading); the absence of work at start-up is deduced.
- Closure of direct calls: from `reset` (27 functions) and from `reglages_lire`, no modified function is reached. Verified; indirect calls (tasks, tables) are not covered, hence "hypothesis".
- Even if they did run, the hooks are bounded and cannot loop (finding 6).

### 4. The camera will accept the file, and the update chain is intact (verified)

Checks read in the code (pseudo-C and disassembly), then replayed in Python on the patched file:

| Check | Code | Patched file |
|---|---|---|
| Exact size | `FUN_0009acac`: `+0x214 == 0x3C0000` | 3,932,160 = `0x3C0000` |
| Signature | `FUN_0009ae2c`: pointer read at offset `0x9FBF4`, 32 bytes at (pointer − `0x50000`) compared up to the NUL with the running firmware's signature | pointer `0x16CAB0`, `Q220FirmwareSignature\0`: identical |
| Version | pointer at `0x9FBF0`, 9 bytes read for display only (no comparison, neither in `FUN_0009ae2c` nor in the screen `FUN_0013a2b2`) | `Ver.2.01 ` (unchanged) |
| CRC | `FUN_0009a9fc`: `FUN_00054552(0x3C0000, 0x90000000) == 0`, table `0x15D284` | camera table = XMODEM `0x1021`; CRC of the whole file = `0x0000` (ends `6a7d`) |
| A link | command `0x27`, reply expected within 500 ticks (`FUN_0009ab86`) | unchanged |

Zones identical to the byte between the original and V1:
- `0xEFBF0-0xEFFFF` (pointers, vectors); `0x9A680-0x9B14A` (update chain); `0x54552-0x54751`;
- `0x15D284-0x15D483` (CRC table); `0x15C72C-0x15CA63` (flasher); **the whole `.data` section `0x15387C-0x15C72B`** (including the flasher's tables);
- `0x15E008-0x15E107`; `0x16C760-0x16C85F`; `0x16CB18-0x16CC17`; `0x16CAB0-0x16CAFF` (signature and version);
- `0xDF48A-0xDFAAF` (reset); `0x72BC0-0x72C0F` (relay to the flasher in RAM); `0xF0000-0x11FFFF`; `0x1D0000-0x1FFFFF`.

Reset only does two copies from ROM to RAM: `.data`, from `0x15387C` (`0x8EB0` bytes) to `0x97984100`, and the flasher, from `0x15C72C` (`0x338` bytes) to `0x9798CFB0` (`0xDF808-0xDF842`). Neither `0x176600` nor `0x3FA000` is in them.

The CRC16 is called only by the update (`0x9AA58` for B, `0x9AAA0` for A); its table is read only by it (`0x5455E`). No other ROM checksum was found.

**Comparison with the D40 V5.** Same family: signature "Q330…" versus "Q220…", whole-file XMODEM CRC16 equal to 0, fixed size, version displayed only. Same checks by `patch.py`. But the D40 emulator **boots** the firmware, draws the menus and plays the fallback path on the exact file. The D200's boots nothing: it calls isolated functions. D200 validation is therefore weaker on the start-up and menu side. That weakness is offset by the fact that no menu, start-up or update function is modified here (only text data).

### 5. Complete differences: everything is explained by the recipe (verified)

- 293 contiguous ranges, **22,592 bytes** different: 22,590 come from the 37 patches, and the 2 bytes at `0x40FFFE-0x40FFFF` are the CRC. "Original + 37 patches + recomputed CRC" gives back the file to the byte. **No unexplained byte.**
- Breakdown: 9 B&W code patches (`0xD7840-0xD789D`), 1 Tri-X curve (`0x3B22DD-0x3B32DC`), 18 French texts (`0x257B50-0x2595A7`), 1 pointer (`0x2469F0`), 1 text in free space (`0x176600-0x176611`), 2 hook constants (`0xCDFB0`, `0x5DA2A`), 1 code block (`0x3FA000-0x3FA16B`), 1 tables block (`0x3FA200-0x3FA365`) and 4 slots (`0x3FA400-0x3FE9FF`).
- All are within the rewritten ranges (`0x050000-0x0EFFFF`, `0x120000-0x1CFFFF`, `0x200000-0x40FFFF`) and outside the forbidden zones of §6.
- Nothing touches the USB/PTP handlers: the PTP table is at `0x8D164-0x8D3E2`, and the only modified functions are those of finding 3.

### 6. The added code is correct (verified)

Two independent disassemblers, Ghidra FR60 and nikon-firmware-tools, give **the same 127 instructions** for `0x3FA000-0x3FA16A`.

- **Hook sites.** Only the constant of an `LDI:32 #…,R12` is changed: at `0xCDFAE` (followed by `CALL @R12`, `971C`, call without slot; the previous instruction is `CALL 0xCE4FA`, `D2A6`, without slot) and at `0x5DA28` (followed by `971C`; the previous instruction, `_ADD R8,R5`, is the slot of the `CALL:D` at `0x5DA24`, but the `LDI:32` comes after). The instruction shapes are unchanged.
- **`preglage_reglages`** (`0x3FA000-0x3FA05F`).
  - Registers: R0, R1, R2, R13 and R12 only. No stack. R4 to R7 are intact, so the arguments arrive unchanged at `FUN_000cf86a`.
  - Exit: `LDI:32 #0xCF86A,R12 ; JMP @R12` (`970C`, no slot). The RP of the original `CALL @R12` is kept, and `FUN_000cf86a` (prologue `STM1 (R8,R9)`) hands back to `0xCDFB6`, where the caller only reads the stack.
  - Record pointer: `_DAT_97be3e4c`, written by `FUN_000cd9a2` on entry (`_DAT_97be3e4c = param_1`), so always that of the current record.
  - The three variables written (`0x97BE3DD4`, `0x97BE3DF8`, `0x97BE3E08`) belong to none of the 12 blocks saved in flash (`tblBlocsReglages`, `0x16C768`).
- **`preglage_puce`** (`0x3FA060-0x3FA16B`).
  - Stack: `ST RP`, `ST R8`, `CALL FUN_000dcff8`, then `ST R4`; three pops; `RET` (`9720`, no slot). The stack is returned balanced.
  - `FUN_000dcff8` boils down to `LDI:32 #0x97BE7F18,R4 ; RET`: no argument on the stack, so the 8-byte offset has no effect.
  - The record is re-read by `LD @(FP,0x18),R1`, with `isp_chargerPuce`'s FP. Its prologue (`ST R4,@-SP ; STM1 (R8-R11) ; ST RP ; ENTER #0x10`, `0x5D716`) places the argument at FP+0x18. No `ST …,@(R14,…)` instruction exists in `0x5D716-0x5DA45`, and Nikon itself re-reads `@(FP,0x18)` at `0x5D8D0`.
  - On return, R4 holds Nikon's table and R8 is restored: `isp_chargerPuce` uses it right after (`0x5DA30-0x5DA3A`: copy from `R4` to `R8+0xEC00`).
  - R9 to R11 and R14 are never written. `FUN_0005debe` uses only R0 and R4 to R6.
- **Delay slots.** No `:D` form (`JMP:D`, `CALL:D`, `RET:D`, `Bcc:D`) in the added code. Branches: `BGE`, `BNE`, `BNC` (prefix `E`). The emulator also stops any `LDI:32` placed in a slot (guard played, code 2 expected, obtained).
- **Bounded loops**: 9, 9 and 64 iterations (`ADD2 #-1` then `BNE`), and three calls to `FUN_0005debe` with R6 = `0x1000`. No loop possible.
- **Bounded indices**:
  - mode: `(byte & 0x1F) >> 1` ≤ 15, over a 16-byte table;
  - set: `< 294`, unsigned test `BNC`;
  - matrix no.: `< 12`;
  - slot: 0 to 3.
- **Width of the record fields**: Nikon writes `+0x424` as a byte (`STB` at `0xD93C6`) and `+0x422` as a half-word (`STH` at `0xD93D0`); the hook reads them with `LDUB` and `LDUH`.
- **Tables**: mode → slot `ff 00 01 02 03 ff…`; settings `04 01 01 00` × 4; bases `0x3FA400`, `0x3FB580`, `0x3FC700`, `0x3FD880`; set table conforming to F, 6 + F or `0xFF` for the 294 entries.
- **Data**: coefficients ≤ 1,000 in absolute value, with no bit beyond 11; sum rows 512; YCbCr BT.601; neutral sectors; curves rising from 0 (or 5, 7) to 255. The area is `0xFF` around them (`0x3FA16C-0x3FA1FF`, `0x3FA366-0x3FA3FF`, `0x3FEA00-0x40FFFD`).
- **B&W patch** (Ghidra, original versus patched, `0xD7830-0xD78B0`): only immediate values change, and three `EXTSB` become `NOP` (`9FA0`). Lengths kept, no slotted branch around them.
- **Execution at `0x3FA000`.** The area is written by the flasher and read by Nikon (texts, tables at `0x2xxxxx-0x3Bxxxx`), and the FR has no execution protection. But **no Nikon code on the D200 lies beyond `0x15CA56`** (2,697 functions). On the D200, executing code at this address would be a first: strong hypothesis, backed by the D40, which executes added code at `0x3E8000` and `0x40F000`. Condition 1 brings the code closer to Nikon's area.

### 7. Menu texts: within bounds (verified)

Check on the French table (`0x246600 + 4 × id`): a string's slot runs from its pointer to that of string id − 1.

| Id | Before → after | Slot (bytes) | Characters before / after | Width px before / after |
|---|---|---|---|---|
| 251 | Moins nette → Chrome | 24 | 11 / 6 | 113 / 71 |
| 252 | Saturée → Positive (repointed to `0x176600`) | 16 → 18 in free space | 7 / 8 | 71 / 74 |
| 253 | Plus saturée → FP4 | 26 | 12 / 3 | 112 / 32 |
| 217 | Portrait → HP5 | 18 | 8 / 3 | 71 / 36 |
| 254 | Noir et blanc → Tri-X | 28 | 13 / 5 | 118 / 48 |
| 508-520 | 13 help lines | 36 to 50 | ≤ slot | maximum 244 (508) |

- Each new string ends with `0xFFFF` in its slot, and the rest of the slot is `0xFFFF`.
- The next pointer (id − 1) is unchanged. In the French table, **only pointer 252 changes**. The 7 other Latin tables are intact.
- `0x176600`: `0250 026F 0273 0269 0274 0269 0276 0265 FFFF`, even address, followed by `0xFF`.
- Widths (font `0x2AE398`, colon of the fixed font = 11 px): all under the factory maximums, which are 164 px for the 7 labels ("Benutzerdefiniert") and 265 px for the help lines (English, id 519). My widths exceed the doc's by 1 px; this is of no consequence.
- Ids 221 and 236 (Personnalisée), and the texts of the update screen (ids 1753, 1754 and 2342, read by `FUN_0013a2b2`), are unchanged.
- Hypothesis: nothing has ever drawn a string located outside its language's block. The renderer reads up to `0xFFFF`, and the doc states that no code computes a length by pointer difference; I did not prove it. If the renderer could not draw it, the effect would stay cosmetic and limited to the Optimiser l'image submenu in French.

### 8. Reproducibility and emulator (verified)

- Original: `build/d200/origine/B2000201.BIN` is identical to the byte to the `B2000201.bin` that I re-extracted from the `F-D200-V201W.exe` package (RAR, `D200Update/`, files dated 02/09/2008), sha256 `b7cee24d…407d1`. The package's Authenticode signature is **valid**: the PE's SHA1 hash recomputed (`de62ead4…5ee6`) equals the signed one, `openssl smime -verify -noverify` answers "Verification successful", and the signer is "NIKON CORPORATION" (VeriSign Class 3 Code Signing 2004). The certificate chain is not verified (expired certificates).
- `python3 -B patch.py patchs/d200-v1.json --sortie <temporaire>`: 37 patches, 22,592 bytes, CRC `6a7d`, sha256 **`402f00f5…de92c9`**, identical to `build/d200/v1`. `patch.py --self-test`: OK.
- `python3 -B emulateur/d200/d200emu.py --travail <temporaire> verifier`: **exit code 0**, 11 conforming runs. The combined firmware it plays has sha256 `402f…`, so it is indeed the file reviewed.
  - a: 403 checks. b and b″: 1,738. c and c′: 157. d: 1,781, 0 failures.
  - Counter-tests b′: 421 failures; d′ and d″: 668 failures each (the doc announces 1,218: doc discrepancy, no effect).
  - Guards: code 2.
  - `isp_chargerPuce` stack: 52 bytes instead of 40.

### 9. Rollback (point 6 of the request)

**What is proved.**
- The way back is Nikon's code, intact: finding 4 covers the update chain, the flasher and its copy at reset, `.data`, the signature, the version and the CRC table.
- From the update screens and the chain `FUN_0009a680`, `FUN_0009a9fc`, `FUN_0013a2b2`, `FUN_00139ee0` and `FUN_000503ca`, the closure of direct calls covers 223 functions, without reaching any modified function or any function of the image chain.
- The hooks run only for a processed image, in the image task.
- The version is not compared, so the original 2.01 is accepted over V1 2.01.
- Difference from the D40 trap ("these screens call two of the diverted functions"): here, no menu function is diverted.

**What remains a hypothesis.**
- Indirect calls not covered.
- Actual behaviour of the image chip with our values. An error would freeze shooting, not the menu.
- Boot loader not read.

**If a rendering crashes.**
1. Remove the battery and power back on: at start-up, nothing calls the hooks.
2. Do not trigger the shutter. If needed, set Optimiser l'image to Normal; in mode 0, the hooks let things through, which is verified in the emulator (registers identical to Nikon's).
3. If the Optimiser l'image submenu misbehaves in French, switch the language to English through the Setup menu: the English table is intact.
4. Insert the card that contains only the original (sha256 `b7ce…`), then Setup › Firmware version › update.

**What cannot be recovered.** A flash that fails mid-write: power cut, or the risk of finding 1. This is the only brick path identified.

### 10. Minor points

- Time cost: +86,600 instructions per chip load when a rendering is active, according to the emulator. Not measured on the camera, and not a brick path.
- Stack: +12 bytes in `preglage_puce`, on an 8 KB task (`0x2000` step between two consecutive entries of the task table, reading hypothesis).
- The camera's language is assumed to be French (selector 3, deduced): in another language, the names do not change.
- Ids 217 and 251 to 254: I did not look into whether they are used anywhere other than Optimiser l'image. Cosmetic effect only.

## What I could not verify

- **The WP# wiring and the identity of the D200's flash chip** (finding 1). Only a photo of the board or an ID read (command `0x90`, absent from the firmware) would tell.
- The loader `0x0F0000-0x11FFFF`: it is absent from the file (all `0xFF`), and it is not known whether it checks anything or whether it can recover after a failed flash. No image checksum exists in the header (`0xEFBF0-0xEFBFF`: two pointers then `0xFF`). The D40 booted with 8,719 bytes modified in its code zone `0x40000-0xEFFFF`.
- The D200's full start-up and menu drawing by its own code: the D200 emulator does not boot the firmware.
- Indirect calls (task tables, function pointers) beyond the references that Ghidra resolved.
- The A and B version actually installed on the camera, and its language.
- The image chip's behaviour (sign bit, processing time) and the on-screen rendering of the new names.

## October delta: presets block moved to `0x177000`

Reviewed in October 2026, from (time read by `date`). File: `build/d200/v1/B2000201.BIN` (dated 12:36:29), sha256 `bb052a6017e3ac922164f55e0c36e03bc647d8f2eb5d5df06ffa5f7b3b151d53`, CRC `47a1`, compared with `402f…` and with the original. As before, nothing was flashed or modified in the project, apart from this report.

### Verdict after the delta: GO

Condition 1 is lifted: no V1 byte is written any more into a sector that Nikon has never programmed. Conditions 2 to 4 are now part of the procedure (`d200-firmware-image.md` §10, steps 1 to 4): read A 2.01 / B 2.01, fully charged battery, return card ready, sha256 checked on the card. It is enough to follow it as it stands.

### D1. The diff between `402f…` and `bb05…` concerns only the move (verified)

- Reference `402f…`: the original recipe no longer exists (`patchs/d200-preglages.json` was rewritten). I therefore reused the copy that I had built with `patch.py` during the first review, in my temporary folder; its sha256 was rechecked (`402f…`).
- Old against new: 23 ranges, 36,768 bytes, all in four groups:
  - the old zone `0x3FA000-0x3FE9FF`, back **identical to the original** (the whole space `0x3F72A8-0x40FFFD` is `0xFF` again);
  - the new zone `0x177000-0x17B9C4`;
  - 4 hook bytes (`0x5DA2B-0x5DA2C`, `0xCDFB1-0xCDFB2`);
  - the final CRC (`6a7d` becomes `47a1`).
- List of bytes changed outside these groups: empty. Original against new: still 293 ranges and 22,592 bytes.
- **The new block is the old one, byte for byte**, apart from 9 32-bit words, which are relocated addresses (old − `0x3FA000` + `0x177000`):
  - 5 `LDI:32` immediates in the code (`+0x14`, `+0x30`, `+0x7C`, `+0xB0`, `+0xC2`: tables `…210`, `…220`, `…210`, `…240`, `…230`);
  - the 4 pointers of the slot table (`+0x230-+0x23F`: `0x177400`, `0x178580`, `0x179700`, `0x17A880`).
  - Slots, tables (mode, settings, sets) and signature `PREGLAGES-D200`: identical.

### D2. All references point to the new zone (verified)

- Hooks (Ghidra): `0xCDFAE` `LDI:32 #0x177000,R12` then `CALL @R12` (`971C`); `0x5DA28` `LDI:32 #0x177060,R12` then `971C`. Neighbouring instructions unchanged.
- Moved code, with two disassemblers (Ghidra FR60 and nikon-firmware-tools): 127 instructions, same boundaries, no `:D` form. Compared with the old one, only 5 instructions differ, and they are the 5 table `LDI:32`s; the branches are identical in relative terms.
- `LDI:32` of the new code: `0x177210`, `0x177220`, `0x177230`, `0x177240`, plus Nikon's constants (`0xCF86A`, `0xDCFF8`, `0x5DEBE`, RAM `0x97BE…`, chip `0x5001…`). None at `0x3FAxxx` any more.
- Sweep of the whole file, over every 32-bit word aligned on 2 (immediates and pointers):
  - towards `0x3FA000-0x3FFFFF`: 1,424 in the original, 1,424 in the new one, **none added**. These are Nikon's: the flasher's sector table at `0x1538E0`, plus coincidences in the data. The old V1 had 1,435, 11 of which were ours.
  - towards `0x177000-0x17B9FF`: 17 in the original, 28 in the new one, and the 11 added are exactly the 2 hooks, the 5 `LDI:32`s and the 4 pointers. The 17 in the original are not references: 11 are in code and read as instruction pairs (`c38d` `LDI:8 #0x38,AC`, then `LD @(AC,R1),R7` and `EXTSH R5` or `MOV MDL,R0`), disassembled by Ghidra from the start at `0x1291A4`, `0x144320`, `0x144AE0` and `0x1462F4`. The other 6 are in the data: 3 misaligned (`0x166BEA`, `0x1720D6`, `0x3C2E9E`), hence unreadable as a word by the FR, and 3 in the middle of data that is nothing like a pointer table (`0x3C88C8`, `0x3F1F70`, `0x3F4DD8`: no neighbour looks like an address).

### D3. The new zone was free, and it is a sector that Nikon programs (verified, unless stated)

- Original: `0x177000-0x17B9FF` all `0xFF`, like the whole space `0x1765EA-0x1CFFFF`. Margins of the new file: `0x176612-0x176FFF` and `0x17BA00-0x1CFFFF` at `0xFF`. No overlap: the "Positive" text occupies `0x176600-0x176611`, the block starts at `0x177000`, and Nikon's data ends at `0x1765E9`.
- The sector `0x170000-0x17FFFF` contains 24,444 bytes of Nikon and lies in the range `0x120000-0x1CFFFF`, which the flasher erases and writes at every update.
- Sectors touched by V1: `0x050000`, `0x0C0000`, `0x0D0000`, `0x170000`, `0x240000`, `0x250000`, `0x3B0000`, plus `0x400000` (the CRC, where Nikon writes its own). **None is blank in the original.**
- `patch.py` now refuses a patch in a blank sector. I re-read this check in `controler_d200`: each sector is rounded down to its start, 8 KB at `0x3F0000-0x3FFFFF`, 64 KB elsewhere. Test: a patch at `0x3FC000` is refused (code 1, "secteur 0x3fc000 sans aucun octet de Nikon").
- Start-up: reset copies only `.data` (`0x15387C-0x15C72B`) and the flasher (`0x15C72C-0x15CA63`), and that code is identical to the original. The new zone is neither copied nor read at start-up. Nikon's nearest table, at `0x176590`, is that of powers of ten in double precision (at most 9 entries, bounded by the exponent; loop read in the pseudo-C, reference at `0xCCE84`), followed by powers of two up to `0x1765E9`. Strong hypothesis: no Nikon read reaches `0x177000`, but not all accesses through computed base and offset were followed.
- Execution: the code is now in the same sector as Nikon data, but still beyond Nikon's last function (`0x15CA56`). This point remains a strong hypothesis (§6), unchanged. The emulator executes it.

### D4. Acceptance, reproducibility, emulator (verified)

- Size `0x3C0000`; signature `Q220FirmwareSignature\0` (pointer `0x16CAB0`); version `Ver.2.01 `; CRC of the whole file computed with the camera's table = `0x0000` (ends `47a1`). All the sensitive zones listed in finding 4 are identical to the original.
- `python3 -B patch.py patchs/d200-v1.json --sortie <temporaire>`: 37 patches, 22,592 bytes, CRC `47a1`, sha256 `bb052a60…151d53`, **identical to `build/d200/v1`**. `patch.py --self-test`: OK.
- `patchs/d200-preglages.json` (12:39:19) and `patch.py` (12:39:07) are newer than the build (12:36:29). This has no effect: `d200-v1.json` remains exactly `d200-nb-trix.json` + `d200-noms.json` + `d200-preglages.json` (37 patches, same offsets, before and after), and rebuilding gives `bb05…` again.
- `python3 -B emulateur/d200/d200emu.py --travail <temporaire> verifier`: **exit code 0**, 11 conforming runs. The combined file played has sha256 `bb05…`. Results: d, 1,781 checks and 0 failures; counter-tests d′ and d″, 668 failures each; guards, code 2; `isp_chargerPuce` stack 52 bytes.

### D5. The doc points to this file and this sha256, and only to them (verified)

- `d200-firmware-image.md` §10: `build/d200/v1/B2000201.BIN`, CRC `47a1`, sha256 `bb052a60…`, "Only file to flash". `402f…` and `389a…` are marked obsolete there. The procedure includes A 2.01 / B 2.01, the battery, the return card (sha256 `b7ce…`) and the sha256 check on the card.
- `d200-preglages.md`: §2 and §9, `bb05…` and no other; the cached combined file is marked "Never to be flashed" there. That cache file was also rebuilt (12:39) and is now `bb05…`: there is no obsolete file left to confuse.
- Search for `402f00f5`, `389a955b` and `d200-preglages-combine` in the doc and the tools: they appear there only marked obsolete, or as a test folder.
- The "8 sectors touched" of §10 correspond to my 7 sectors plus the CRC one.

### What remains a hypothesis after the delta

Unchanged and unrelated to the move: execution of the added code by the camera (beyond `0x15CA56`), the boot loader, a power cut during writing, the image chip's behaviour, and indirect calls. The only brick risk specific to the patch (finding 1) has disappeared.

## October probe: sector stage of the Saturé entry

Review done in October 2026 around 15:45. The paths in this section follow the October filing, starting from `Photographie/logiciels/retro-ingenierie-boitiers/`. The previous sections keep the old paths; the mapping table is `correspondance-2026-10.tsv`.

- File reviewed: `d200/build/sonde-secteurs/B2000201.BIN`, sha256 `3a959841159907c58530fd9b7a54ebff17507d9d7a55d99be6fdef3da58c6832`, CRC `c953`.
- Recipe: `d200/patchs/d200-sonde-secteurs.json`.
- Base: V1 `d200/build/v1/B2000201.BIN`, sha256 `bb052a60…151d53`.

### Verdict on the probe: GO

It is V1, modified on 15 data bytes in the sector table of the Positive (Saturé) slot, plus the CRC. No code byte, no pointer.

These values are read only by a copy loop, then written into 10 registers of the image chip. No calculation uses them.

The camera will accept the file. The recipe rebuilds it identically.

### S1. Diff against V1: 15 bytes in the Saturé table, plus the CRC (verified)

The byte-by-byte comparison of the two files (same size, `0x3C0000`) finds 17 differences:
- 15 between `0x17866A` and `0x1786E3`;
- 2 at `0x40FFFE-0x40FFFF`, the CRC, which goes from `47a1` to `c953`.

The zone `0x17866A-0x1786E9` corresponds to slot 1 (`0x178580`), offset `+0xEA`: these are its 64 sector half-words. The diff touches 10 of these half-words, decoded as sign and magnitude (bit `0x200`):

| Sector | Block 1 | Block 2 | Block 3 | Block 4 | Announced effect |
|---|---|---|---|---|---|
| 0 | `0x17866A`: 256 → 0 | 0 | 0 | `0x1786CA`: 256 → 0 | grey |
| 4 | `0x178672`: 256 → 128 | 0 | 0 | `0x1786D2`: 256 → 128 | saturation × 0.5 |
| 8 | `0x17867A`: 256 → 181 | `0x17869A`: 0 → −181 (`0x02B5`) | `0x1786BA`: 0 → 181 | `0x1786DA`: 256 → 181 | 45° rotation (181 / 256 = cos 45°, determinant 0.9998) |
| 12 | `0x178682`: 256 → 384 (`0x0180`) | 0 | 0 | `0x1786E2`: 256 → 384 | saturation × 1.5 |

The other 12 sectors remain neutral (256, 0, 0, 256).

**What has not changed**, read byte by byte:
- the rest of slot 1: matrices, YCbCr, curve;
- slots 0, 2 and 3, whose sectors are neutral;
- the code `0x177000-0x17716B`;
- the tables `0x177200`;
- the two hooks;
- the signature and version pointers.

**Link between the Saturé entry and this slot.** The table `0x177210` gives `ff 00 01 02 03`, so mode 2 (Saturé) points to slot 1. Its address, read at `0x177234`, is `0x00178580`.

**The recipe.** It has 37 patches, like `d200-v1.json`. Only one differs: no. 34 (offset `0x128580`, slot 1), and only by its `apres` field, over these 15 bytes. The `avant` and `offset` fields are identical.

### S2. These values cannot cause anything serious (verified on the code side; strong hypothesis on the chip side)

**The format.** No half-word of the four slots has a bit above `0x3FF`. The magnitudes are 0, 128, 181 and 384, all at most 511.

**A single read.** In `preglage_puce`, the loop `0x177102-0x17711A` does `LDUH @R3,R0` then `STH R0,@R5` 64 times. It reads at the slot + `0xEA` (`R3`) and writes from `0x5001E400` (`R5`), with `R6` = `0x40` as the counter. This code is identical to V1's (disassembled in the probe file).
- The value is neither added, multiplied, nor divided.
- It is not used as an index and decides no jump. A zero or 384 therefore cannot cause a division by zero, a CPU register overflow, or an out-of-table access.
- It passes neither through the shooting record nor through RAM: neither the EXIF nor any other Nikon code sees it.

**Nobody reads these registers back.** Nikon writes the same registers in the same way, in `isp_chargerPuce` (`0x5D85C-0x5D8CE`): four `LDUH`/`STH` loops of 16 half-words, base `0x50010000` + `0xE400`, `E420`, `E440`, `E460`. I swept the whole file for constants that target `0x5001E000-0x5001E4FF`:
- as `LDI:32`: only ours, at `0x17710A`;
- as `LDI:20`, offsets `0xE400-0xE47F`: only those four.

No Nikon code therefore reads these registers back through a constant. Computed addresses were not followed.

**On the chip side, what has already been used:**
- **0 on the diagonal**: this is D40 probe 1 (t1 = t4 = 0), flashed in October. The camera booted and took 26 photos (`d40/JOURNAL.md`).
- **128**: this is D40 probe 2 (table 2 = 128 throughout), also flashed in October. Nikon's diagonals on the D200 go down to 170.
- **−181 as a cross term**: Nikon already writes negative cross terms with the `0x200` bit, down to −96 (`d200-choix-des-tables.md` §3.4). 181 falls outside this range but stays below 256.
- **384 (× 1.5) has no precedent.** Nikon never exceeds 256 across its 294 sets, and neither do the D40 probes. The field has at least 9 bits of magnitude, since the neutral 256 (`0x100`) needs them, and `0x180` fits.

If the chip read this value differently (clipping, wrap-around), the effect would stay within sector 12's pixels: a wrong or saturated colour on Saturé photos.

Strong hypothesis: a coefficient of a fixed calculation stage can neither lock up the chip nor reach the flash or the code. Moreover, these registers are rewritten at every frame.

**Scope.** Only the Saturé entry is touched. The other entries behave like V1, and nothing runs at start-up (finding 3 unchanged).

### S3. Acceptance, reproducibility, emulator (verified)

**Acceptance.**
- Size `0x3C0000`.
- Signature `Q220FirmwareSignature\0`, via the pointer `0x16CAB0` read at `0x9FBF4`.
- Version `Ver.2.01 `.
- Whole-file XMODEM CRC16 = `0x0000` (ends `c953`).
- Apart from the 15 bytes and the CRC, everything is identical to V1, so all the sensitive zones of finding 4 are too.

**Reproducibility.**
- `python3 -B d40/patch.py d200/patchs/d200-sonde-secteurs.json --sortie <temporaire>` gives 37 patches, 22,592 bytes changed, CRC `c953` and sha256 `3a959841…6832`. `cmp` finds it **identical to the file in `d200/build/sonde-secteurs/`**.
- `controler_d200` passes: no blank sector. The diff touches two sectors: `0x170000`, which holds 24,444 bytes of Nikon, and `0x400000`, the CRC one, where Nikon writes its own.
- `patch.py --self-test`: code 0.

**Emulator.**
- `python3 -B d200/emulateur/d200emu.py --travail <temporaire> verifier` exits with **code 0**, 11 conforming runs. Note: it plays the combined file rebuilt from V1's recipes (sha256 `bb05…`), not the probe.
- On the probe itself, `scenario preglages --firmware <sonde>` runs everything with no guard stop: 1,781 checks and **40 discrepancies, all expected**. These are the 10 registers `5001E400`, `E408`, `E410`, `E418`, `E430`, `E450`, `E460`, `E468`, `E470` and `E478`, in the 4 Positive cases: sunny, incandescent and fluorescent in sRGB, incandescent in Adobe RGB. Each discrepancy carries the probe's value, for example `E430` = `0x02B5` and `E418` = `0x0180`.
- Chrome, FP4, HP5 and the cases rendered by Nikon are conforming.

**Rollback.** The update chain is identical, byte for byte, to V1's. To go back, flash `d200/build/v1/B2000201.BIN` (`bb05…`) or the original (`b7ce…`) from the same menu.

### Minor points (no effect on the bytes)

- In the probe's recipe, the `texte` of patch no. 34 still says "secteurs neutres", copied from V1. The recipe's `description`, for its part, does announce the probe.
- The doc does not say the same thing about V1's flash: `d200/recherche/d200-firmware-image.md` still gives it as "ready, never flashed" (l. 11 and 351), whereas `d200-preglages.md` (l. 162) describes measurements "after the flash". I corrected nothing.
- What `d200-preglages.md` (l. 162) says about the probe is accurate: 15 bytes, values (181, −181, 181, 181), CRC `c953`, sha256, 40 discrepancies in the emulator.

### What remains a hypothesis for the probe

- How the chip interprets 384: at worst, the image is affected; the camera is not.
- Register accesses through a computed address.
- The rest is unchanged since the delta: execution of the added code beyond `0x15CA56`, boot loader, power cut during writing.

## October probe 2: gain ramp on the Saturé sectors

Review done in October 2026 around 16:35.

- File reviewed: `d200/build/sonde-secteurs-2/B2000201.BIN` (16:15:30), sha256 `91bbd9e36819b198a7e3083703df28ef79ff71d295c5171be24c69d19a8cb6e8`, CRC `e07e`.
- Recipe: `d200/patchs/d200-sonde-secteurs-2.json` (16:15:30).
- Compared with V1 (`bb05…`) and with probe 1 (`3a95…`).

### Verdict on probe 2: GO

Compared with V1, only the 64 bytes of the Positive (Saturé) slot's sectors and the CRC change.

All values are positive, below the neutral 256, with no cross term. They remain within what the D40 probes have already got through, and are less risky than probe 1: neither 384 nor a negative value.

Acceptance, rebuild and emulator are conforming.

### T1. Diff: the Saturé sector table and the CRC, nothing else (verified)

**Against V1**: 66 bytes, from `0x17866A` to `0x1786E9` then `0x40FFFE-0x40FFFF`. No byte outside this table and the CRC.

**Against probe 1**: 63 bytes, all in the same table and the CRC (`c953` → `e07e`).

As for probe 1, nothing else moves:
- the code `0x177000-0x17716B` and the tables `0x177200` are identical. The mode → slot table is still `ff 00 01 02 03`, and the address of slot 1, at `0x177234`, is still `0x00178580`;
- the hooks, the signature and version pointers, slots 0, 2 and 3 (neutral sectors), as well as the matrices, the YCbCr and the curve of slot 1, are identical.

**The recipe.** It has 37 patches, like `d200-v1.json`. Only no. 34 (offset `0x128580`, slot 1) differs: by its `apres` field, over 64 bytes between `0x17866A` and `0x1786E9`, and by its `texte`, which now announces the ramp.

### T2. Values: ramp from 64 to 244, without sign or cross term (verified on the code side; strong hypothesis on the chip side)

Decoding the 64 half-words as sign and magnitude (bit `0x200`):
- **blocks 1 and 4** (diagonal): sector s = 64 + 12 s, i.e. 64, 76, 88, … 232, 244 (`0x0040` to `0x00F4`). The chroma gain therefore goes from 0.25 to 0.95;
- **blocks 2 and 3**: 0 throughout.

No bit above `0xFF`: no sign bit, no `0x100` bit, nothing beyond `0x3FF`.

**Code side.** The path is that of probe 1 (S2): the only read is the `LDUH`/`STH` loop at `0x177102-0x17711A`, towards `0x5001E400-0x5001E47F`. There is no calculation on the value, and no Nikon code reads these registers back through a constant.

**On the chip side, what has already been used:**
- the whole range 0 to 256 on a table: D40 probe 2, ramp 256 · j / 15, flashed in October; the camera booted and took its photos (`d40/JOURNAL.md`);
- gain 0: D40 probe 1;
- 128: D40 probe 2, as a cross term;
- at Nikon on the D200: diagonals from 170 to 256.

Probe 2's values, from 64 to 244, are all within this envelope. At worst, a colour different from the expected one on Saturé photos. Nothing reaches the code or the flash.

### T3. Acceptance, reproducibility, emulator (verified)

**Acceptance.**
- Size `0x3C0000`.
- Signature `Q220FirmwareSignature\0`, via the pointer `0x16CAB0`.
- Version `Ver.2.01 `.
- Whole-file XMODEM CRC16 = `0x0000` (ends `e07e`).
- Apart from the table and the CRC, everything is identical to V1, including the sensitive zones of finding 4.

**Reproducibility.** The recipe exists in `d200/patchs/`.
- `python3 -B d40/patch.py d200/patchs/d200-sonde-secteurs-2.json --sortie <temporaire>` gives 37 patches, CRC `e07e` and sha256 `91bbd9e3…a8cb6e8`. `cmp` finds it **identical to the file in `d200/build/sonde-secteurs-2/`**.
- `controler_d200` passes.
- Probe 1's recipe, touched up (the `texte` of patch no. 34, my minor point), still gives `3a95…`.

**Emulator.** `d200emu.py --firmware <sonde 2> scenario preglages` runs with no guard stop: 1,781 checks and **128 discrepancies, all expected**.
- These are the 32 diagonal registers, `5001E400-5001E41E` and `5001E460-5001E47E`, in the 4 Positive cases: sunny, incandescent and fluorescent in sRGB, incandescent in Adobe RGB.
- Each carries the ramp's value, from `0x0040` to `0x00F4`.
- The cross terms (`E420-E45E`) stay at 0 and are conforming, like Chrome, FP4, HP5 and the cases rendered by Nikon.

**Rollback.** Unchanged: same update chain, then V1 (`bb05…`) or the original (`b7ce…`) from the same menu.

### What remains a hypothesis for probe 2

The same points as for probe 1: register accesses through a computed address, execution of the added code beyond `0x15CA56`, the boot loader, a power cut during writing.

Reading a value beyond 256 no longer arises here: none exceeds it.

## October probe 3: sector number coded in binary, Chrome and Positive

Review done in October 2026 around 16:50.

- File reviewed: `d200/build/sonde-secteurs-3/B2000201.BIN` (16:45:43), sha256 `7b40a5d7a83cb85e9d967be1fdfe76a516118b927d52aa57c4a525daa549b155`, CRC `2921`.
- Recipe: `d200/patchs/d200-sonde-secteurs-3.json` (16:45:43).
- Compared with V1 (`bb05…`), probe 1 (`3a95…`) and probe 2 (`91bb…`).
- The author's note (`d200-sondes-secteurs.md`, section "Sonde n° 3") served as the starting point. Each claim below is redone on the bytes.

### Verdict on probe 3: GO

Only the 128 sector bytes of the Chrome and Positive slots, and the CRC, change.

The negative values are coded as Nikon itself writes them into the chip: sign and magnitude, bit `0x200`.

The magnitudes, at most 241, remain within the envelope of probes 1 and 2, which were flashed and then produced photos.

Acceptance, rebuild and emulator are conforming.

### U1. Diff: two sector tables and the CRC, nothing else (verified)

Permitted zones: `0x1774EA-0x177569` (Chrome, `0x177400` + `0xEA`), `0x17866A-0x1786E9` (Positive, `0x178580` + `0xEA`) and the CRC.

| Against | Bytes different | Chrome | Positive | CRC | Outside these zones |
|---|---|---|---|---|---|
| V1 `bb05…` | 226 | 112 | 112 | 2 | none |
| probe 1 `3a95…` | 221 | 112 | 107 | 2 | none |
| probe 2 `91bb…` | 194 | 112 | 80 | 2 | none |

The 224 bytes announced, plus the CRC (`47a1` → `2921` from V1), are exact.

**What has not changed**:
- the code;
- the mode → slot table (`ff 00 01 02 03`);
- the slot addresses at `0x177230` (`0x177400`, `0x178580`, `0x179700`, `0x17A880`);
- the hooks;
- the matrices, the YCbCr and the curves of all the slots;
- the FP4 and HP5 sectors, which remain neutral.

**The recipe.** It has 37 patches, like `d200-v1.json`. Only these differ:
- no. 33 (`0x127400`, Chrome): `apres` over 112 bytes between `0x1774EA` and `0x177569`, and `texte`;
- no. 34 (`0x128580`, Positive): `apres` over 112 bytes between `0x17866A` and `0x1786E9`, and `texte`.

### U2. Values, negatives and cross terms (verified on the code and format side; chip: real precedents)

**Decoding.** The 128 modified half-words take only four magnitudes: 241, 108, 88 and 39.
- 241 = 256 · cos 20°, 88 = 256 · sin 20°, and 108 and 39 are 0.45 times these two values.
- Each sector is therefore either a ±20° rotation of gain 1.00, or the same rotation of gain 0.45.
- Positive: bit 0 of the sector number sets the gain, bit 1 the rotation.
- Chrome: bit 2 sets the gain, bit 3 the rotation.

**Coding of the negatives.** The negatives are `0x0258` (−88) and `0x0227` (−39): sign bit `0x200` plus the magnitude, without two's complement. No half-word has a bit above `0x3FF`, and no "negative zero" `0x0200` appears.

**The same coding as Nikon.** The emulator picks up the values that the original firmware itself writes into the cross-term registers (counter-test d′ of `verifier`, firmware `b7ce…`):
- block 2 (`E420-E43E`): from −94 to +3;
- block 3 (`E440-E45E`): from −96 to +1;
- all in sign and magnitude: `0x025E`, `0x0260`, and **`0x0258`, exactly our −88**;
- diagonals from 170 to 256.

Our table is copied from the flash to the registers without conversion, by the `LDUH`/`STH` loop at `0x177102-0x17711A`. It must therefore already be in the registers' format, and it is. No code does any calculation on these values (S2).

**Precedents in the D200's chip.**
- Probe 1 contained 0, 128, 181, −181 as a cross term and 384. According to `d200/images/2026-10-sonde-secteurs/LISEZMOI.txt`, it was flashed. A Saturé photo appears there: full-size JPEG 3872 × 2592, `ImageOptimization` = Vivid, taken in October:58 (exiftool).
- Probe 2 (ramp from 64 to 244) likewise gave a Vivid JPEG, taken:26.

Probe 3 stays within this envelope: |v| ≤ 241 on the diagonal and 88 as a cross term, against 384 and 181 for probe 1. The only novelty: Chrome's non-neutral sectors, whose registers are the same as Positive's.

**Expected effect.** Wrong colours in Moins net and Saturé for as long as probe 3 is in place. The other entries are unchanged.

### U3. Acceptance, reproducibility, emulator (verified)

**Acceptance.**
- Size `0x3C0000`.
- Signature `Q220FirmwareSignature\0`, via the pointer `0x16CAB0`.
- Version `Ver.2.01 `.
- Whole-file XMODEM CRC16 = `0x0000` (ends `2921`).
- Apart from the two tables and the CRC, everything is identical to V1.

**Reproducibility.** `python3 -B d40/patch.py d200/patchs/d200-sonde-secteurs-3.json --sortie <temporaire>` gives 37 patches, CRC `2921` and sha256 `7b40a5d7…549b155`. `cmp` finds it **identical to the file in `d200/build/sonde-secteurs-3/`**. `controler_d200` passes.

**Emulator.** `d200emu.py --firmware <sonde 3> scenario preglages` runs with no guard stop: 1,781 checks and **704 discrepancies**, all in `5001E400-5001E47F`.
- There are 64 discrepancies per load, over 11 loads:
  - 5 Chrome cases: sunny, incandescent and shade in sRGB, sunny in Adobe RGB, auto white balance;
  - 4 Positive cases;
  - the 2 Chrome loads of the "two photos" case.
- Each discrepancy carries exactly the value of the probe's table for its slot.
- FP4, HP5 and Nikon's renderings: no discrepancy.

**Rollback.** Unchanged: V1 (`bb05…`) or the original (`b7ce…`), from the same menu.

### What remains a hypothesis for probe 3

- Register accesses through a computed address.
- Execution of the added code beyond `0x15CA56` (already done by the camera with probes 1 and 2, according to their photos).
- The boot loader.
- A power cut during writing.
