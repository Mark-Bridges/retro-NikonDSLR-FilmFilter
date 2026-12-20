# Critical review of the V1 firmware (processor B)

Independent, read-only review, before the first flash on the camera (October 2026, according to `date`). The aim is to look for what can go wrong on the real D40, not to confirm that everything is fine.

**Files reviewed**
- Original: `firmware/BD400111.bin` (3,997,696 bytes, loaded at 0x40000: offset = address − 0x40000).
- Two-hook build: `scratchpad/v1-code/build-nettete/BD400111.BIN`, sha256 `81b4b4fe…3f7687`. Reviewed in full: byte-by-byte diff against the original and disassembly of all the added code.
- Build with the real recipes, with the tones: `scratchpad/verif-v1/vraies/BD400111.BIN`, sha256 `d3b85f5d8b15f4cb5a7408d0d4b42402a8a5643d158b11026040242719cac539`, file CRC = 0. Reviewed by difference with the previous build. The differences are limited to four zones:
  - the end of hook 2 (0x3F30E3–0x3F3138);
  - `tbl_reglages`, now 4 bytes per slot (0x3F324A);
  - the data of the 5 slots (0x3F3400–0x3FE578);
  - the CRC.
- **Not reviewed**: step 5 "tabs in a banner" (`outils/pipboy.py`, modified). `patchs/pipboy-5-onglets.json` does not exist yet. Only its architecture was read (§6.3).

**Key**: **[V]** = verified in the disassembly or the bytes; **[H]** = hypothesis (strong when indicated as such).

## Summary

| # | Point | Verdict | Short proof | Proposed fix |
|---|---|---|---|---|
| 1 | Zones written | **OK** | Code and tables added in originally free space (0xFF), with no Nikon reference. In-place modifications on data that Nikon already reads. Everything is within the ranges programmed by the flasher. [V] | Nothing. |
| 2 | Flash written at run time | **OK** | The camera only writes 0x160000, 0x180000/0x190000, 0x1A0000, 0x410000/0x420000 and 0x430000. Our zones 0x3E8000–0x40FFFF are never erased. [V] | Nothing. |
| 3 | Persistence of block 10 (0x83CED24E/F) | **Low risk** | No checksum, length 0xC unchanged, bytes never touched by Nikon. [V] Program and If too dark survive "Reset". [H strong] | Say in the tutorial that "Reset" does not set Program or If too dark back to zero, or add them to it. |
| 4a | Hooks: stack, registers, slots, width | **OK** | RP and R8 saved and restored. No delay slot in the added code. 16-bit STH writes as in Nikon's code. Hook 2 with the tones: 32-bit ST on variables that Nikon reads as 32 bits. [V] | Nothing. |
| 4b | Hook 1: state read from globals | **Risk** | The matrix index `0x83EB3AB4` and the special path `0x83EB3D3C` are read when the chip is loaded, not from the photo's record. If development is deferred (burst, retouch), they may come from another photo. [V] for the code, [H] for the visible effect. | Take the index from the record, or store it in the record at the time of `image_parametres`. Add the emulator test §8.1. |
| 4c | Matrix bounds | **Low risk** | The maximum is 995 (real recipes), against 969 for Nikon. The register's bound is 1023. No bit outside the 0x7FF mask. [V] No known internal saturation between 969 and 1023. [H] | Keep the fit bound at ±1000 and check the first photo of each rendering. |
| 5 | Forgotten paths | **Low risk** | Scenes, Auto, Nikon and Custom: factory rendering. [V] Retouches (D-Lighting, Trim, Overlay): the V1 rendering is applied again following the record's mode, which makes a double application possible. [H] | Camera test: D-Lighting on a V1 JPEG (§5). If the colours change, exclude the retouches from the hook. |
| 6a | Recovery route | **Risk** | The update code, flasher, CRC, signature and screens 105 and 106 are unchanged. [V] But screen 105 is never reached in a scenario. If a Pip-Boy screen crashes on entry, the remembered tab may make CONFIG unreachable. [H] | Emulator scenario up to CONFIG › Firmware version › Yes. Leave the menu on this screen before flashing. Keep a card with the original. |
| 6b | Step 5 on the recovery route | **Risk (not reviewed)** | `ecran105_action` and `ecran106_action` call `FUN_00149220`. `ecran106_action` also calls `FUN_0007d72a`. These are two of the 11 functions that step 5 diverts. [V] | Do not flash step 5 before a scenario that passes 105 and 106 up to the confirmation. Better: hand control back to Nikon's original code on screens 105 and 106. |
| 7a | CRC, size, signature | **OK** | CRC16 XMODEM of the file = 0. Size 0x3D0000. "Q330FirmwareSignature" unchanged. [V] | Nothing. |
| 7b | Other languages, Simple and My Menu modes | **Low risk** | Outside French, the labels are recycled. Helps 141–144 point to well-formed texts. [V] My Menu mode: the entry is removed from the list. [V] Effect at boot not tested. | Scenario in English and in My Menu mode (§8.3, §8.4). |
| 7c | Build procedure | **Risk** | `build/v1` (CRC 95c6) is outdated: 115 bytes of difference, no hook 2. `patchs/preglages-v1.json` has no hook 2. The tones and step 5 are in progress. Several BINs are circulating in the scratchpad. [V] | A single final build. Note its sha256. Replay all the scenarios on that exact file. Flash in steps (§6.4). |

No blocking point found in what was reviewed.

## 1. Zones written

**Diff of the two-hook build against the original**: 56 ranges [V].

**Free space**. These ranges were all 0xFF in the original [V]:
- 0x3E8000–0x3E82B1: Pip-Boy menu code;
- 0x3EA000–0x3EC4D9 and 0x3ED000–0x3F2904: relocated French texts, glyphs;
- 0x3F3000–0x3F312B: the two hooks;
- 0x3F3200–0x3F3251: tables;
- 0x3F3400–0x3FE57E: 5 slots of 0x2380 bytes;
- 0x400000–0x40351F: value glyphs.

The original data end at 0x3E66EB, on the end of a JPEG (`ff d9`) [V]. The original code contains no LDI:32 towards 0x3E7000–0x40FFFF, with three exceptions, which are not accesses to this zone [V]:
- the masks and flags 0x3FF000 and 0x400000;
- the flash command addresses.

**In-place modifications**. Nikon already reads all this data, which is intended [V].

Code and constants:
- 0x4B5B5–7: hook 1 constant;
- 0x31B233–5: hook 2 constant;
- 0x9B177–9: French pointer D, 0x2B124C → 0x3EA07C;
- 0x132090 and 0x13218C: tab navigation;
- 0x143889 and 0x143899: LDI #6 → #7;
- 0x146CC7 and 0x146DE1: CMP #5 → #4.

Data:
- palettes 0xD87C3 and 0x1B0006–0x1B019F;
- `TBL_N` 0x155BDD–0x155CB3;
- `tblEcrans` (0x1566F1, 0x1567C9, 0x156979, 0x15698C–0x1569BB);
- menus 0x1598DB–0x15BB3B;
- language table 0x15C7D9–0x15C7DF (French pointers B and C);
- sheet descriptor 0x1B01D9 and tile lists 0x1B0697–0x1B1745;
- glyphs 0x20FF8C–0x2107FB.

The old French texts 0x2B1D33–0x2B6496 are rewritten, but nothing reads them any more once the pointer 0x9B177 is moved [V].

**Recycled menu zone 0x15B920–0x15BC3F**. This is an initialised-data zone: it is copied into RAM at boot, at +0x83B8BAEC. Its readers [V]:
- `ecran072/073/074_entree`: recycled or inaccessible screens;
- `FUN_00146f44`: address comparisons for the pencil;
- `FUN_00134788` and `ecran057_entree`: they write at positions 0x15BC02 and 0x15BC30 of this zone, outside the Pip-Boy data.

**Ranges programmed by the flasher** (CARTE §3): 0x40000–0xEFFFF, 0x120000–0x15FFFF, 0x1B0000–0x40FFFF, and 0x160000 conditionally. All our zones are within them [V]. No patch falls in 0xF0000–0x11FFFF or in 0x160000–0x1AFFFF [V]. Step 5 (code 0x40C000, data 0x40D000–0x40FFFD) stays within 0x1B0000–0x40FFFF, just before the CRC at 0x40FFFE [V, from the constants of `pipboy.py`].

`patch.py` pads with spaces an "after" shorter than the "before". The 143 patches of `v1.json` have equal lengths, so nothing is padded by mistake [V].

## 2. Flash written at run time

**Flash commands**. AMD-type sequences (0x400AAA/0x400554 and 0x4AAAA/0x45554) exist only in the flasher block 0x15C000–0x15DFFF. They are copied and executed in RAM [V]. The RAM trampolines are only called by the two original sites [V].

**Writes at run time** [V]:
- 0x160000: wallpaper;
- 0x180000 and 0x190000: settings log;
- 0x1A0000: 0x2468 bytes, sites 0x8F67C and 0xA91FC;
- 0x410000 and 0x420000: second log (data 0x8385D900, table 0xD5588);
- 0x430000: 0x64 bytes, site 0x9322C.

**Sectors**. They are 64 KB, except for (adr & 0x3F0000) == 0x3F0000: 8 sectors of 8 KB (table 0x83CE0154/0x83CE0174) [V]. No erase targets 0x3E0000–0x40FFFF [V]. The hooks and the slots (0x3F3000–0x3FE57E) are in the 8 KB sectors, which are never erased outside an update [V]. Step 5 is in the sector 0x400000–0x40FFFF. The nearest sector written at run time is 0x410000, which is distinct [V].

**Concurrency**. The writes are done under `loc_cpu`. No task runs during that time, so the hooks cannot read the flash while it is being programmed [V].

**Update**. The flasher erases everything, then programs. It finishes with 0x40000–0xEFFFF, the code [V]. An interruption during an update does the same damage as with Nikon firmware: V1 changes nothing there.

## 3. Persistence of Program and If too dark (block 10)

**Log format** [V]:
- records `{id u16, length u16, data}`, validated by 0xAA55 with a generation counter;
- **no checksum of the data**;
- a record is only read back if its length equals that of `tblBlocsReglages`. That of block 10 is 0xC, unchanged;
- a modified block is detected by byte-by-byte comparison between RAM and flash. Changing 0x24E or 0x24F therefore does trigger a rewrite.

**Bytes unused by Nikon** [V]. No access to 0x83CED24E or 0x83CED24F, according to three searches:
- grep of the pseudo-C;
- tracking of registers loaded with a base between 0x83CE9000 and 0x83CED253, over 600 instructions. Positive control: 18 accesses found on known neighbouring bytes;
- calls that pass a pointer in 0x83CED000–0x83CED24F: they are only copies of 5-byte names.

**"Reset"**. Nikon's resets (`FUN_001437ea`, `FUN_00143478`) do not touch these two bytes. Program and If too dark therefore keep their value [H strong: read in the code, not executed]. It is an interface discrepancy, not a danger.

**First boot** [V]: the zone is in the BSS (0x83CE9018–0x83D02147), zeroed at boot. The menu code bounds the value read. With the old firmware's log, these bytes were 0, since Nikon never writes them: the first boot after the flash therefore gives 0/0 [H strong].

## 4. The two hooks

### 4.1 Hook 1: `preglage_crochet` (0x3F3000)

**Call site 0x4B5B2**, in `isp_chargerPuce` [V]:
- the sequence is LDI:32, CALL:D @R12, then MOV R10,R4 in the delay slot. Only the constant changes, the slot remains Nikon's;
- on return, MOV R4,R10, and the curve copies that follow use R10;
- R8 (0x40010000) and R9 (record + 0x26C) are preserved.

**Body** [V]:
1. ST RP, ST R8, MOV R4,R8, call of the original function 0x323C22.
2. Tests:
   - PSAM mode (+0x5A>>4 < 4);
   - `_DAT_83eb3d3c` == 0;
   - optimisation mode → slot (table 0x3F3210);
   - index `_DAT_83eb3ab4` < 18, by BNC (unsigned);
   - `k` = table 0x3F3220, base = table 0x3F3234.
3. 16-bit STH copies:
   - 9 values to 0x40010022 (camera matrix, sign + magnitude bit 0x400);
   - 64 to 0x4001E400 (sectors, bit 0x200);
   - 9 to 0x40010034 (YCbCr, bit 0x200).
4. R4 = base + 0x380 (curve), then LD @R15+,R8; LD @R15+,RP; RET.

No delay slot, no multi-word instruction in a forbidden position [V]. The writes have the same width as Nikon's on these registers [V].

**Values** [V]:
- real recipes: matrix maximum 995 (slots 1 and 2), 979 (slot 0), 309 and 415 (the two B&W);
- no bit outside the 0x7FF mask;
- sectors ≤ 0x21E;
- BT.601 YCbCr identical for the 5.

Nikon goes up to 969 at most. The register's bound (1023) is respected, and the generator ensures it (`signe_grandeur` with assert). Nothing says that an internal stage of the chip saturates between 969 and 1023 [H]: low risk.

**Context** [V]: the hook is called from the development task (task 8) and from the paths `FUN_0004ae0e`, `FUN_0004ae5e` and `FUN_0004aeae` (retouches). Never in an interrupt. The hook writes no static variable, only chip registers. A re-entry would therefore not leave an inconsistent state.

**Risk (4b)** [V for the code]:
- the matrix index `_DAT_83eb3ab4` (0 to 17) and `_DAT_83eb3d3c` are **globals**;
- `image_parametres` sets them for the current photo;
- `FUN_0004b168` skips `image_parametres` if the record already has its parameters (+0x1D & 0x40). This is the case for paths coming from task 16 and from burst;
- `isp_chargerPuce` may then run with another photo's globals.

The record keeps the white balance information at +0x3A4 [H strong], but the hook does not read it. Possible effect [H]: in burst with auto white balance, a photo's matrix may come from the previous photo's balance. This would be a hue drift, not a crash.

Fix: take `k` from the record (+0x3A4, or a free byte of the record filled by a third hook after `couleur_chargerMatrice`, `FUN_0031b362`). Test: §8.1.

### 4.2 Hook 2: `preglage_reglages` (0x3F30C8)

**Site 0x31B22E**, in `FUN_0031b22e` [V]: ST RP; LDI:32; CALL @R12, no slot; LD RP; LDI #1,R4; RET. Only caller: `image_parametres` (0x31A64E).

**Body**, disassembled in the build with the real recipes [V]:
1. ST RP, call of `modesScene_reglages` (0x31ED1A).
2. R1 = *(0x83EB5864), then the same tests as hook 1. `_DAT_83eb3d3c` is read **after** `modesScene_reglages`, which sets it: here, the order is right.
3. Slot < 5 (CMP #5 + BGE: signed, but R0 comes from an LDUB, so it is between 0 and 255).
4. `tbl_reglages` (0x3F3248, 4 bytes per slot): 32-bit ST of the sharpness into 0x83EB3D20, of the saturation into 0x83EB3D44 and of the tones into 0x83EB3D50.
5. LD @R15+,RP; RET.

Registers touched: R0–R2, R12, R13, all free in the Softune convention [V].

**Width** [V]: in the pseudo-C, Nikon only accesses these three variables as 32 bits (`_DAT_83eb3d20`, `_DAT_83eb3d44`, `_DAT_83eb3d50`). No access to an inner byte or half-word (0x…51 to 0x…53, 0x…21 to 0x…23, 0x…45 to 0x…47). Nikon copies the tones into the record +0x2C, bits 2 to 4 (`(tons & 7) << 2`). The metadata will therefore say "Normal".

**Tables** [V]: `04 01 01 00` × 5, that is sharpness Medium-high, saturation Normal, tones Normal. The Nikon slots not recycled are 0xFF in the slot table, so the hook does not apply.

**Emulator**. The `preglages-v1` scenario replayed on the two-hook build gives 136 checks passed and 5 failures. The 5 failures concern the tones byte 0x83EB3D53 and byte +3 of the sharpness 0x40010054. They are expected: the scenario was updated for the tones after this build. It is not a defect [V]. The scenario was not replayed on the build with the real recipes in this review.

## 5. Forgotten paths

- **Auto and scenes** (+0x5A>>4 ≥ 4): both hooks exit immediately. Nikon rendering [V].
- **Nikon and Custom**: slot 0xFF, factory rendering [V]. Colour mode II and colour mode can only be set in Custom, so no conflict with V1 [V].
- **Factory B&W**: its slot (mode 6) is recycled as HP5. No more original Nikon B&W [V]. This is intended, but the tutorial must say so.
- **D-Lighting, Trim, Overlay, wallpaper** (screens 110, 116, 142, 158, 160, 166): `isp_lancer` always redevelops from the RAW (tables 0xC656C–0xC65FC, sensor sizes 0xBE0×0x7D0…), through `FUN_0004ae0e`, `FUN_0004ae5e` and `FUN_0004aeae` [V]. Hook 1 therefore plays there, according to the record's mode, subject to caveat 4b. This is the intended behaviour, since the retouched JPEG keeps the V1 rendering [H strong].
- **Monochrome, Filters**: they probably go through the resizing engine 0x40020000, without the matrix [H].
- **Double application** [H]: test on the camera. Apply D-Lighting to a JPEG taken in Chrome. If the colours shift relative to the original, the rendering was applied twice. The retouch paths will then have to be excluded from hook 1.
- **NEF alone and NEF+JPEG**: the RAW data are not touched. The preview embedded in the NEF comes out in V1 rendering [H strong]. The metadata keep the Picture Control name of the recycled Nikon slot, with the sharpness and saturation actually applied (`passe-critique-v1.md`).
- **Preview and thumbnails**: they are produced by the same development, so in V1 rendering [H strong].

## 6. Recovery route (Firmware version, update)

### 6.1 What has not changed [V]

- The update code, the flasher, the CRC and signature check, the expected file names.
- The menu headers 0x15AEC0, 0x15B040 and 0x15B080.
- Entries 105 ("Firmware version", 0x140FE4/0x141014) and 106 ("Version up", 0x141376/0x141398) of `tblEcrans`.
- Message table A.
- The relocated French labels are identical: "Version du firmware", "Version/MAJ", Oui, Non.

Two probe flashes succeeded on the camera: a same-version update from a modified firmware is accepted. The hooks only play when an image is developed, not on these screens [V].

### 6.2 What is not proven

- The `pipboy` scenario reaches the CONFIG tab, but **no scenario opens screen 105**, still less the confirmation of 106 [V].
- If a Pip-Boy screen crashes on entry and MENU reopens the last remembered tab, the user can no longer reach CONFIG [H]. The menu is then useless, and the recovery route with it.

### 6.3 Step 5 (not reviewed): it puts modified code on the recovery route

Step 5 diverts 11 drawing functions through springboards:
- `FUN_0007d72a` (rect, 424 calls in the pseudo-C);
- `FUN_0007e0a0` (gradient);
- `FUN_0007cde2` and `FUN_0007d00e`;
- `FUN_0007c904` (icon);
- `FUN_0007f5e4`;
- `FUN_00146f44` (title);
- `FUN_00146c48` and `FUN_0014777c` (tabs);
- `FUN_00149220` and `FUN_0014947c` (messages).

Now [V]:
- `ecran105_action` calls `FUN_00149220`;
- `ecran106_action` calls `FUN_00149220` and `FUN_0007d72a`;
- `FUN_0007d72a` has 117 callers, which makes it a primitive shared by almost every screen.

With step 5, a defect in this code would therefore prevent the update confirmation from being displayed. Step 5's variables (`VARS` = 0x83CE75CC) are the RAM copy of 0x15BAE0, a cell of step 4 that V1 no longer reads, according to the comment in `pipboy.py` [not verified].

Fix:
- in each step 5 springboard, hand control back to Nikon's original function when the current screen is 105 or 106;
- failing that, an emulator scenario that goes as far as "Oui" of 106 with step 5;
- do not flash step 5 before.

### 6.4 Recourse if the menu crashes

**Before flashing** [H, precautions]:
- leave the menu open on CONFIG › Firmware version: it is the screen reopened by MENU at boot;
- prepare a second SD card with the original `BD400111.bin` and `AD400111.bin`;
- flash in steps: Pip-Boy menu alone, back to the original, then V1. Each step proves that the recovery route works from the modified firmware.

No other recourse known apart from the menu: neither a key combination at boot, nor an automatic update from the card [H: not searched in detail in this review]. Otherwise, what remains is Nikon service or hardware reprogramming of the NOR. A flash-dump firmware, flashed once, would give a reference image of the real camera [suggestion].

## 7. Other risks

- **CRC and checks** [V]:
  - CRC16 XMODEM of the whole file = 0 (bytes 0x40FFFE–0x40FFFF), for the two-hook build as for the build with the real recipes;
  - size 0x3D0000;
  - signature "Q330FirmwareSignature" in place, through pointers 0xEFBF0/0xEFBF4;
  - no other integrity check seen in the code or the data [H: no exhaustive search].
- **Other languages** [V]:
  - the recycled entries display Nikon labels from other menus;
  - helps 141–144 = B[141..144] = C[0..3]: these are the help titles of the scene modes, well-formed strings, with no pointer outside the table;
  - no crash expected, but an inconsistent interface outside French.
- **My Menu mode**: Nikon's list is filtered from 0x83CE53EC and the My Menu entry is removed from it [V]. A camera set to My Menu before the flash boots into a mode whose entry no longer exists [H: low risk, to be tested §8.4]. Simple mode was not tested.
- **First boot with the old firmware's settings**: the log lengths are unchanged, so all the blocks are read back [V]. Program and If too dark are 0 (§3). A camera set to factory B&W switches to HP5 [V].
- **Procedure** [V]:
  - `build/BD400111.BIN` is dated October;
  - `build/v1` (CRC 95c6) has no hook 2 and differs by 115 bytes from the reviewed build;
  - `patchs/preglages-v1.json` has no hook 2;
  - at least six different BINs exist in the scratchpad (`build-nettete`, `build-tons`, `build-temoin-reglages`, `verif-v1/vraies`, `bandeau/fw/menu4`, `menu5`).

  The risk is flashing a file that is not the one that was tested. Fix:
  - regenerate a single final build in `build/v1` from an up-to-date `patchs/v1.json`;
  - note its sha256 in the README;
  - replay all the scenarios on that exact file;
  - copy this file onto the card, and check its sha256 on the card.

## 8. Tests to add to the emulator

1. **Stale global (4b)**. Record A with matrix index k = 1, `image_parametres` on a record B with k = 4, then `isp_chargerPuce` on A. Expected result: A's matrix (k = 1) in 0x40010022. The test must fail with the current hook, otherwise the hypothesis is wrong.
2. **Recovery route**. Navigation MENU → CONFIG → Firmware version (105) → Version/MAJ (106) → confirmation screen, without confirming. To be done on the V1 build, then on the build with step 5.
3. **English language**. All the Pip-Boy entries, with the ? (help) key on each new entry.
4. **Boot in My Menu mode and in Simple mode**, with the RAM pre-filled as by the old firmware.
5. **Re-reading of block 10** from a log written by the original (bytes 0x24E and 0x24F at 0), then at 3 and 1, then "Reset": observe that the values remain.
6. **Retouches**. D-Lighting, Trim and wallpaper through `appel` on a V1 record: read the chip registers and count the passes through hook 1.
7. **Extreme values**. A synthetic recipe at ±1023 and one at 0: the hook writes exactly these values.
8. **Replay everything** (`pipboy`, `preglages-v1` and the navigation scenarios) on the final build, identified by its sha256.
