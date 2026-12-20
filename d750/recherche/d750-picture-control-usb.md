# D750 Picture Control over USB: exact format, custom curve, read and write sequences

Research from October 2026. Static analysis only: no command was sent to a camera, no firmware was modified or flashed. The official firmware was opened in the cloud sandbox, read-only.

Legend: **verified** = read in the disassembled code (address given), in a cited document or in the bytes read from Thomas's D750; **hypothesis** = deduction, to be confirmed before acting.

The addresses are those of the processor for part B of firmware **C 1.15** (that of Thomas's camera), loaded at `0x90020000`. 1.10 has the same logic, shifted (§7).

---

## 1. In brief

| Question | Answer | Status |
|---|---|---|
| Where is the custom curve? | **In the 0x90CC / 0x90CD block itself.** Without a curve, the block is 32 bytes and byte 31 is 0; with a curve, byte 31 is 1 and 578 bytes follow: **610 bytes**. There is no other command, which explains the absence of CurveDownload / CurveUpload (0x90C5 / 0x90C6 do not exist in the D750's PTP table) | verified (firmware, Nikon doc) |
| The 578 bytes? | 64 header bytes then 257 16-bit values, **big-endian**. It is **byte for byte** the content of the type 2 record of a `.NCP` file | verified (firmware: same byte swap in the NCP loader and in PTP) |
| Role of the second parameter? | Read (0x90CC): **DefaultFlag**, 0 = current setting, 1 = default setting (that of the registration). Write (0x90CD): **ModifiedFlag**, 0 = new registration (current and default), 1 = touch-up of the current only. No other value is accepted, and exactly two parameters are required | verified (firmware, Nikon doc) |
| Why did p2 change only Monochrome, Kodachrome and TRI-X? | These are the three Picture Controls modified after the fact: their current setting differs from the registered one (for example TRI-X registered with a red filter, used with orange) | verified (bytes read); history of the modifications: deduced |
| The "unknown" byte 23 of the colour ones? | **QuickAdjustFlag** (quick sharpening active); byte 24 is its value. The camera refuses quick sharpening on a custom Picture Control | verified |
| Can C-7 be written with a curve? | Yes, in one command: 0x90CD (207, 0) with a 610-byte block. Tool in §6 (`d750_ecrire.swift`), verified on the camera in §9 | verified (code path); real effect on the camera: to be confirmed |
| Before any USB write | A check without USB writing is possible: load a `.NCP` with a curve through the card (camera menu), then read it back with 0x90CC (§5) | proposal |

Correction of an earlier error: `conf/b750103a.dfr.txt` of nikon-firmware-tools, cited as "D750 firmware B 1.03", actually describes the **D7000** (first line of the file: "describes the D7000 "B" firmware, ver 1.03"). Its addresses 0x00132648 and 0x0013294A do not apply to the D750. Verified.

---

## 2. Sources and method

| Source | What it brings | Where |
|---|---|---|
| Nikon SDK USB doc for the **D5000** (`D5000UsbMtpE_01.doc`, §5.2.30 to 5.2.33, §6.4, §9.1) | Block format of the Picture Control generation 1 (31 bytes + 578 of curve), MonochromeFlag, CustomFlag, CustomCurveFlag, curve format, DefaultFlag and ModifiedFlag, response codes | public repository [RITMechArch/MechArch](https://github.com/RITMechArch/MechArch), `lib/D5000 SDK/Command/English/` |
| Nikon SDK USB doc for the **Z 50** (`Z 50UsbMtpE_04.pdf`, §6.2.2.39 to 6.2.2.42, §9.8, §9.9) | Same family of commands, recent version: 578-byte curve, optional parameter "photo menu / video menu" | public repository [cuzelac/nikon-z50-prusa](https://github.com/cuzelac/nikon-z50-prusa), `docs/sdk/Command/English/` |
| SDK sample (`Function.c`, D5000) | Numbering 1 to 6, 101 to 104, 201 to 209; maximum block size: 609 bytes | same MechArch repository, `Type0003CtrlSample(Win)/Function.c`, `MAX_PIC_CTRL_DATA_SIZE` |
| MAID doc of the Z 50 SDK (`MAID3Type0025(E).pdf`, §3.39) | `NkMAIDPicCtrlData`: `ulPicCtrlItem`, `ulSize` (614 at most on Z 50), `bModifiedFlag` (false = registration, true = touch-up), `pData` = the same block | repository nikon-z50-prusa, `docs/sdk/Module/Documents/English/` |
| Firmware **C 1.15** | Ground truth for the D750 | `F-D750-V115M.dmg` supplied by Thomas; `D750_0115.bin` sha256 `6c1dfadc…44859` (identical to that of the previous session); part B `b1010_115a.bin` sha256 `791b371a…1c98e` |
| Firmware **C 1.10** | Check: public IDA scripts written for this version | `F-D750-V110W.exe`, repository [ternera/nikon-firmware-and-software](https://github.com/ternera/nikon-firmware-and-software) |
| nikon-firmware-tools | XOR tables (`firmware decode/Firmware.cs`), memory map and PTP tables of the D750 1.10 (`IDA_files/D750/D750_Setup_RAM_1.10.idc`, `D750_PTP_1.10.idc`) | [simeonpilgrim/nikon-firmware-tools](https://github.com/simeonpilgrim/nikon-firmware-tools) |
| libgphoto2 | Names of the codes, "2 params, data in / out" (`camlibs/ptp2/ptp.h`, l. 586 to 596); no implementation of 0x90CC / 0x90CD | [gphoto/libgphoto2](https://github.com/gphoto/libgphoto2) |
| October 2026 probe | 32 blocks of 32 bytes read from Thomas's D750 | `sondes/d750/usb/2026-10.5/` |

The Nikon documents bear the notice "Confidential" and "Do Not Copy": they are cited by section, their tables are not copied here. No public source found uses 0x90CC or 0x90CD (GitHub code search: libgphoto2, DslrDashboard, airnef, remoteyourcam only name the codes). No USB doc for the D750 itself found online.

**Method** (reproducible with [`outils/d750_firmware.py`](../outils/d750_firmware.py)): extraction of the `.bin` from the `.dmg` (UDIF zlib, HFS+), three-table XOR decryption (0x20-byte header in clear, index counted from the start of the file), split into three modules (`a1010_011100.bin`, `_wma_ver01.00.00`, `b1010_115a.bin`), **CRC16 of the three modules correct**, which validates the decryption; Thumb-2 disassembly with Capstone 5.0.7; search for calls by decoding BL / BLX. Nikon's website and the Wayback Machine are blocked by this session's network: 1.15 comes from Thomas's `.dmg`.

---

## 3. The D750's Picture Control commands

PTP table of part B (0x1C-byte entries: code, data direction, then pointers to receive, check, execute, end; same structure as `ptp_entry_A` of `D750_PTP_1.10.idc`). Verified.

| Code | Entry | Parameters (exactly) | Data | Check / execution |
|---|---|---|---|---|
| 0x90CC GetPicCtrlData | `0x9120AFE8` | 2: no., DefaultFlag (0 or 1) | camera → host, 32 or 610 bytes | `0x9026A516` / `0x9026AC38` → `0x9026AA10` |
| 0x90CD SetPicCtrlData | `0x9120B004` | 2: no., ModifiedFlag (0 or 1) | host → camera | receive `0x900E2D32`, check `0x9026A8AC` (including block validation `0x9026A6BC`), execution `0x9026AFF2` → `0x9026AD9E` |
| 0x90CE DelCstPicCtrl | `0x9120B020` | 1: no. (custom only) | none | `0x9026A516` / `0x9026B002` |
| 0x90CF GetPicCtrlCapability | `0x9120B03C` | 1: no. | camera → host, 39 bytes | `0x9026A516` / `0x9026B03C` |
| 0x940D | `0x9120B26C` | 3: no., DefaultFlag, mode (0 or 1) | camera → host | same functions as 0x90CC |
| 0x940E | `0x9120B288` | 4: no., ModifiedFlag, format (0 or 1), mode (0 or 1) | host → camera | same functions as 0x90CD |
| 0x940F | `0x9120B2A4` | 1: no., mode forced to 1 | none | `0x9026A5F6` then as 0x90CE |
| 0x9410 | `0x9120B2C0` | 1: no., mode forced to 1 | 39 bytes | `0x9026A5F6` then as 0x90CF |

- **0x940D to 0x9410** are announced by the D750 (DeviceInfo of the probe) but named nowhere (absent from libgphoto2 and the Nikon docs found). They reuse the handlers of 0x90CC to 0x90CF with an extra "mode". Mode 1 = second set of indices (50 to 69 instead of 0 to 19, table `0x9123E0E0 + 0x50`). **Hypothesis**: mode 1 = video-menu Picture Controls, like the optional "ShootingMode" parameter of the Z 50 (§6.2.2.39) and the `MoviePictureControlData` capabilities of the D750's SDK module ([published list](https://github.com/number1nippon/SKD750Control/blob/main/docs/D750Capabilities.txt)). The "format" parameter of 0x940E chooses the value conversion (§4.3).
- **Numbers accepted** (table `0x9123E0E0`, verified): 1 to 7 (factory: Standard, Neutral, Vivid, Monochrome, Portrait, Landscape, Flat), 101 to 104 ("optional" Picture Controls, reserved slots), 201 to 209 (C-1 to C-9). Types (same table + 0x3C): 0 factory colour, 1 Monochrome, 2 optional, 3 custom.
- **Response codes** read in the checks (verified): 0x2001 OK; 0x2006 wrong number of parameters; 0x201D invalid parameter (unknown no., p2 > 1, ModifiedFlag rules, block refused); 0x2019 camera busy (`0x90131EA4`, hypothesis: shooting in progress); 0x200F access denied (`0x90131EEC`, hypothesis: setting locked, for example Picture Control used by U1 or U2, as the Z 50 doc says for deletion); 0x2002 error reading the stored curve (`0x9026AC0E`); 0x2007 incomplete transfer.

---

## 4. The data block

### 4.1 Layout (identical on read and write)

Little-endian for the fields (none exceeds one byte except the name and the curve). "In points" values coded in **signed quarter points**, −128 (0x80) = Auto. Verified by the constructor of 0x90CC (`0x9026AA10` to `0x9026ABFC`), the reader of 0x90CD (`0x9026AD9E`, `0x9026ACD2` colour, `0x9026AD64` monochrome, `0x9026AC42` common end), and cross-checked with the 32 blocks read and the metadata of Thomas's NEFs.

| Byte | Colour | Monochrome | Range accepted on write (C 1.15, `0x9026A6BC`) |
|---|---|---|---|
| 0 | base: 1 Standard, 2 Neutral, 3 Vivid, 4 Monochrome, 5 Portrait, 6 Landscape, 7 Flat (101-104 optional); 0 = empty slot | same | must exist; 0 has a particular meaning in touch-up (§4.4) |
| 1 | MonochromeFlag = 0 | = 1 | must match the base (`0x9026A72A`) |
| 2 | CustomFlag: 0 factory, 1 custom, 2 empty (read) | same | 0 or 1; **1 mandatory** for C-1 to C-9 (`0x9026A752`) |
| 3 to 22 | name, 20 ASCII bytes, zero-terminated (19 useful characters) | same | characters 0x20 to 0x7E (`0x9026A768`) |
| 23 | QuickAdjustFlag (0 / 1) | filter: 0 none, 1 yellow, 2 orange, 3 red, 4 green | colour: 0 or 1, **0 mandatory for custom** (`0x9026A7DA`); filter 0 to 4 |
| 24 | quick sharpening, −2 to +2 (integer) | toning: 0 B&W, 1 sepia, 2 cyanotype, 3 red, 4 yellow, 5 green, 6 blue-green, 7 blue, 8 purple-blue, 9 red-purple | −2 to +2 if the flag is set; toning 0 to 9 |
| 25 | saturation | toning strength | saturation −3 to +3 or Auto; strength 1 to 7, read only if toning ≠ 0 |
| 26 | hue | reserved (0) | hue −3 to +3, no Auto |
| 27 | sharpening | same | 0 to 9 or Auto |
| 28 | contrast | same | −3 to +3 or Auto |
| 29 | brightness | same | −1.5 to +1.5, no Auto |
| 30 | clarity | same | −5 to +5 or Auto (read only in format 1, §4.3) |
| 31 | **CustomCurveFlag**: 0 / 1 | same | see §4.2 |
| 32 to 609 | **CustomCurveData**, present only if byte 31 is 1 | same | see §4.2 |

All the ranges are expressed in points; in the block, multiply by 4 (sharpening 5 → 0x14, contrast +3 → 0x0C, brightness +1.5 → 0x06). When quick sharpening is active, the camera ignores bytes 25 to 30 and takes the values of its preset (`0x9026AC42`, branch `r6 ≠ 0`), as the D5000 doc describes (§5.2.31).

Differences from the D5000 (doc §6.4): the D750 adds **clarity** at byte 30 (hence 32 bytes instead of 31, and 610 instead of 609) and moves to quarter points. Bytes 0 to 29 have the same place.

Cross-check with the NEFs (record in perspectives-d200-xt4-d750.md §3.2): "TRI-X" (C-2) = orange filter, sharpening 5, contrast +3, brightness 0, clarity +1; "HP5+" (C-6) = yellow, 4, +1, 0, −1; "Kodachrome" (C-1) = sharpening 4, contrast +1, clarity +1 (plus saturation +2 and hue +1). The three agree with the NEFs. Verified (`python3 outils/picture_control.py ptp sondes/d750/usb/2026-10.5/pictctrl_202_0.bin`).

### 4.2 The custom curve

Read (`0x9026AB8E` to `0x9026AC08`, verified): the camera sets byte 31 to 1 only for a **custom** Picture Control whose internal contrast is "managed by the curve" (internal value 0x01, the same convention as in an NCP); it then reads the stored curve (`0x90129EE8`), reverses the byte order of the 257 values (`rev16` loop at `0x9026ABE8`) and appends the 578 bytes. The 32 blocks read from Thomas's D750 all have byte 31 at 0: none of his Picture Controls has a curve, which the NEFs already said (empty `ContrastCurve` field).

Write (`0x9026AEBA` to `0x9026AEE8` for a new registration, `0x9026AF74` to `0x9026AFB4` for a touch-up, verified):
- byte 31 = 1: the internal contrast and brightness switch to "managed by the curve" (`0x9026AEC0`, `0x9026AEC4`), whatever bytes 28 and 29 say; the 578 bytes are copied, the 257 values put back in internal order (`rev16`), then stored by `0x90129D96` (settings memory: identifier 0xF314 and slot number for C-1 to C-9 of the photo menu);
- byte 31 = 0 on a new registration: the stored curve is erased (578 zeros, `0x9026AE9C`);
- byte 31 = 0 on a touch-up: the curve in place is not touched;
- on a factory Picture Control, the curve is never read nor stored (only the type 3 path handles it), which the D5000 doc also says.

Format of the 578 bytes (D5000 doc §9.1, Z 50 §9.8.17.1; verified for the size and byte order):

| Bytes | Content |
|---|---|
| 0 to 63 | header reserved for the host. That of Nikon software: `0x49 0x30` ("I0"), input black point, input maximum, output minimum and maximum, gamma (integer part, hundredths), number of points (2 to 20), then up to 20 (x, y) pairs on 8 bits, the rest zero. Nikon specifies that the camera does not interpret these bytes but that two of them serve it to know whether the header is present |
| 64 to 577 | 257 16-bit values, **big-endian**, 15 useful bits (0 to 32767) |

**Proof of the byte order**: the loader of `.NCP` from the card (`0x90129FE0`: check of the "NCP" signature at `0x9012C870`, reading of the type and length records in big-endian with `rev`, requirement of a length 0x242 for type 2 at `0x9012A0AA`) reads the 578 bytes, applies **the same** reversal of the 257 values (`0x9012C836`) then stores them with the same function `0x90129D96` (call at `0x9012A090`). PTP applies this reversal in both directions. So the PTP block carries the curve in the order of the NCP file, big-endian, whereas the Nikon doc announces little-endian fields by default. Practical consequence: the 578 bytes of an NCP made by Picture Control Utility (or by `picture_control.ecrire_ncp`) are copied as they are into the block. Verified (code); check on the camera: §5.

What was not found: the check of the "two bytes" of the header announced by Nikon appears in none of the paths read (PTP, NCP loader, registration). It is probably elsewhere (image processing, or curve display in the menu). Keeping the Nikon header, as `picture_control.py` does, avoids the question. Hypothesis.

### 4.3 Value conversion (verified)

- Internal = value + 0x80, as in an NCP; 0x00 = Auto; 0x01 = managed by the curve; 0xFF = not applicable.
- Read (`0x9026B1F6`): 0x00 → −128 (Auto), 0x01 and 0xFF → 0, otherwise value − 0x80. A "curve" contrast is therefore read as 0.
- Write by 0x90CD (`0x9026A69C`): −128 → Auto, otherwise value + 0x80 (quarter points).
- Write by 0x940E in format 0 (`0x9026A6AA`): value × 4 + 0x80, that is whole points, and byte 30 (clarity) is not read (`0x9026A88C`). **Hypothesis**: compatibility with the old 31-byte block of the D5000.

### 4.4 Write rules of 0x90CD (verified, `0x9026A938` to `0x9026A99C` and `0x9026AD9E`)

- **Factory (1 to 7)**: ModifiedFlag must be 1 (otherwise 0x201D). Only the current setting changes; the camera then compares current and default (10 bytes, `0x9026AF5E`) and sets a "modified" flag (hypothesis: the menu's asterisk).
- **Custom (201 to 209), ModifiedFlag 0**: accepted whether the slot is empty **or already occupied** (no existence check): a new registration **replaces** the old one. The camera writes base, flags, name, settings, curve, then copies the current into the default (`0x9026AEB4`). Consistent with the MAID doc ("initial registration" updates current and default).
- **Custom, ModifiedFlag 1**: the slot must exist (otherwise 0x201D). The base sent must be that of the registration (Z 50 doc: otherwise access denied).
- **Base 0 with ModifiedFlag 1**: direct call of `0x90129D40` on the name (`0x9026AE26`). **Hypothesis**: simple renaming.
- The size of the data phase is checked nowhere in these functions: the camera reads 32 bytes, then 578 more if byte 31 is 1. Exactly 32 or 610 bytes consistent with byte 31 must therefore be sent.

### 4.5 GetPicCtrlCapability (0x90CF)

39 bytes (`0x9026B03C`, verified for the size and filling order): a validity flag (0 and everything zero if the base is Monochrome, `0x9026B060`), 7 capability bytes (selectable 0x80, Auto 0x01), the default position of quick sharpening, then 5 groups of 6 values (one per quick sharpening step, −2 to +2). Exact name of each byte: hypothesis, by analogy with the D5000 doc (§5.2.33) and Z 50 (§9.9). Useless for the curve, useful for knowing the ranges per base.

---

## 5. One more read-only run, for Thomas to launch

### 5.1 The updated script

`swift outils/d750_ptp.swift` (same usage as before; not compiled in this session, for lack of Swift on Linux). It only sends reads:

| Command | Why | Files |
|---|---|---|
| 0x1001 GetDeviceInfo | as before | `deviceinfo.bin` |
| 0x90CA GetVendorPropCodes | the Nikon settings (0xD200 active Picture Control, 0xD201, active D-Lighting, etc.) do not appear in DeviceInfo, hence their absence from the October probe | `vendorprops.bin` |
| 0x1014 GetDevicePropDesc | the settings of the list, standard and Nikon | `prop_xxxx.bin` |
| 0x90CC (n, 0 and 1) | as before, with the decoding (length, custom or empty, name, curve) | `pictctrl_n_p.bin` |
| 0x90CF (n) | capabilities per base | `picctrlcap_n.bin` |
| 0x940D (n, 0, mode 0 and 1) | check that mode 0 gives back 0x90CC and see what mode 1 gives (video?) | `pictctrl940d_n_mode.bin` |

Decoding a file: `python3 outils/picture_control.py ptp <fichier.bin>`.

Expected (prediction drawn from the firmware, to be confirmed): blocks of 32 bytes identical to the October probe; 39 bytes for 0x90CF, zero for the Monochrome bases; 0x940D in mode 0 identical to 0x90CC.

### 5.2 The decisive test, without any USB write (at Thomas's choice)

Aim: verify the curve format on the camera before writing anything over the cable.

1. Make a Monochrome `.NCP` with a distinct curve (for example with `picture_control.ecrire_ncp`, or Picture Control Utility 2), copy it into `NIKON/CUSTOMPC/` on the card in slot 1.
2. On the camera: Manage Picture Control, Load/save, Copy to camera, slot **C-7** (empty). This is the normal menu function, the same as for a purchased profile; it goes through the NCP loader and the registration function described in §4.2.
3. Run `swift outils/d750_ptp.swift` again.
4. Expected result: `pictctrl_207_0.bin` is **610 bytes**, its byte 31 is 1, and its bytes 32 to 609 are equal to the 578 bytes of the NCP's type 2 record:

```
python3 -c "
import sys; sys.path.insert(0, 'outils'); import picture_control as pc
b = open(sys.argv[1], 'rb').read(); n = pc.lire_ncp(open(sys.argv[2], 'rb').read())
print(len(b), b[31], pc.lire_bloc_ptp(b)['lut'] == n['courbe']['lut'])" pictctrl_207_0.bin MONFICHIER.NCP
```

If so, the format is confirmed on the camera itself (and the NCP written by `picture_control.py` is validated along the way). The C-7 Picture Control is then erased from the same menu.

---

## 6. Writing a Picture Control: the `d750_ecrire.swift` tool

Tool written in October 2026, before any test on the camera; it has since been run on it (§9). Verified under Linux against a fake in-memory D750 (same commands, same response codes): simulation without writing, refusal of an occupied slot, write then identical read-back, erasure, activation.

**What it touches**: a custom Picture Control slot, in the settings memory, by the command provided by Nikon (that of Camera Control Pro). The firmware does not change by a byte: it is a setting in the project's sense. Realistic worst case: a failed Picture Control in a slot, to be erased from the menu or by the tool.

**Instructions** (to follow after §5.2):

1. **Preconditions**: camera in P, S, A or M, not shooting, not in U1 / U2 (avoids 0x2019 and 0x200F), USB cable plugged in, Photos and Image Capture closed.
2. **Recipe**: a small JSON file, for example [`recettes/d750/exemple-tri-x-courbe.json`](../recettes/d750/exemple-tri-x-courbe.json) (format only, not a tuned recipe):
   ```
   {"nom": "TRI-X COURBE", "base": "Monochrome",
    "reglages": {"filtre": "aucun", "accentuation": 5, "clarte": 1},
    "courbe": {"points": [[0, 0], [64, 52], [192, 200], [255, 255]]}}
   ```
   Settings in points (0.25 steps); curve by choice through `points` (x, y from 0 to 255, monotone interpolation), `lut` (257 values from 0 to 32767) or `ncp` (a `.NCP` made by Picture Control Utility, whose curve is taken over to the byte). Without `courbe`, no custom curve.
3. **Block**: `python3 outils/picture_control.py bloc recettes/d750/exemple-tri-x-courbe.json /tmp/c7.bin` (shows the decoded content; refuses any value outside the ranges of §4.1).
4. **Simulation** (default, writes nothing): `swift outils/d750_ecrire.swift ecrire /tmp/c7.bin C-7`. The tool checks that it is a D750, reads C-7 (current and default, saved), checks the shape of the block and says what it would send.
5. **Write**: the same command with `--ecrire`. 0x90CD (207, 0) with the block, then read-back of C-7 (current and default) compared with what was sent, byte by byte, ignoring bytes 28 and 29 if the curve is present (contrast and brightness read back at 0). `--activer` then selects this Picture Control (SetDevicePropValue 0xD200 = 207).
6. **Visual check**: a photo, and compare the JPEG with the NEF.
7. **Rollback**: `swift outils/d750_ecrire.swift effacer C-7 --ecrire` (0x90CE), or the camera menu; a replaced slot is restored with its `avant_20n_0.bin`: `swift outils/d750_ecrire.swift ecrire <dossier>/avant_207_0.bin C-7 --ecrire --remplacer`.

**Tool safeguards**: C-1 to C-9 only (never a factory Picture Control); occupied slot refused without `--remplacer` (ModifiedFlag 0 would overwrite it without warning, §4.4); refusal if the camera is not a D750 or does not announce the commands; block refused before any sending if its shape is wrong (length, base, flags, name, quick sharpening, consistency of byte 31, "I0" header of the curve). Each run leaves a folder `sondes/d750/usb/ecriture-<date>/`: `journal.txt`, content before, block, content after.

**Unverified point**: the outgoing data phase is passed to ImageCaptureCore without a PTP header (usage of public projects, for example [Obscura](https://github.com/jordanlucero/Obscura)). If macOS framed it differently, the byte 0 received would not be a valid base and the camera would refuse the block (0x201D, §4.1) without writing anything; the read-back would show it.

For the automatic calibration envisaged in the previous report: each trial is a rewrite of C-7 by 0x90CD (207, 0), followed by a read-back, without touching C-1 to C-6.

---

## 7. What remains uncertain

| Point | Status | How to settle it |
|---|---|---|
| Format confirmed on the camera (610 bytes, big-endian curve) | code read, not observed | §5.2 |
| Check of the two header bytes of the curve | not found in the paths read | keep the Nikon header (`picture_control.py` does) |
| Mode 1 of 0x940D to 0x9410 = video | hypothesis | §5.1 (compare with the camera's video menu) |
| Exact meaning of conditions 0x2019 and 0x200F | hypothesis | unimportant if the preconditions of §6 are respected |
| Maximum size accepted by the USB reception | not seen (shared buffer `0x901AA072`) | 610 bytes is under the Z 50's 614; no risk expected |
| 1.10 versus 1.15 | same table, same checks: handlers shifted by −0x48C in 1.10 (`0x9026A08A` for the check, `0x9026A7AC` for 0x90CC), 3,216 identical bytes out of 3,360 in the area, differences in calls and literals, not examined one by one | irrelevant for Thomas (1.15) |

---

## 8. Tools and references

Installation on the Mac or in a cloud session, once (and to update): `bash outils/references.sh`. It stores the Nikon SDK docs and their text version in `references/` (outside git, index in `references/README.md`), clones the third-party repositories and installs Capstone in `~/Library/Caches/retro-ingenierie-boitiers/`, and extracts the D750 firmware placed in `~/Library/Caches/retro-ingenierie-boitiers/firmware/`.

- [`outils/d750_ptp.swift`](../outils/d750_ptp.swift): the probe, read-only (§5.1).
- [`outils/d750_ecrire.swift`](../outils/d750_ecrire.swift): write or erase a custom Picture Control (§6), simulation by default.
- [`outils/picture_control.py`](../outils/picture_control.py): `ptp` (decode a block read), `bloc` (make a block from a recipe), NCP; self-test that rebuilds to the byte the "TRI-X" block read from the D750 and verifies that the block's curve is that of the NCP. Talks to no camera.
- [`outils/d750_firmware.py`](../outils/d750_firmware.py): extraction of the `.dmg`, decryption with CRC checks, PTP table, disassembly, call search. Example: `~/Library/Caches/retro-ingenierie-boitiers/venv/bin/python3 outils/d750_firmware.py dis ~/Library/Caches/retro-ingenierie-boitiers/firmware/d750-115/b1010_115a.bin 9026aa10 150`.

---

## 9. Verified on the camera: October 2026 session

First real write, on Thomas's D750 (C 1.15), by [`outils/d750_seance.swift`](../outils/d750_seance.swift) and the plan of [`outils/d750_seance.py`](../outils/d750_seance.py): 47 Picture Controls written one after the other into C-9 (SetPicCtrlData 0x90CD (209, 0)), each activated (0xD200 = 209), photographed (InitiateCaptureRecInMedia 0x9207 (0xFFFFFFFF, 0), onto the card) and brought back (NEF + JPEG, GetObject 0x1009).

| Point of §7 | Result |
|---|---|
| Format confirmed on the camera | **Verified**: 35 blocks of 32 bytes and 12 of 610 bytes (curve) accepted (0x2001), each read back identical to what was sent (bytes 28 and 29 excepted when the curve is present, as expected) |
| Outgoing data phase without PTP header (ImageCaptureCore) | **Verified**: this is the right framing |
| ModifiedFlag 0 on an occupied slot | **Verified**: replaces the old Picture Control without error |
| Effect of the curve | **Verified** on the NEFs ([d750-analyse-seances.md](d750-analyse-seances.md) §2.4): an identity curve gives back exactly the base; the custom curve applies after the base, on the JPEG's luma Y', Cb and Cr unchanged. The day's observation ("warmer and more contrasty") came from a change of light between the two shots of batch 1 |
| Restoring the state | **Verified**: C-9 erased (0x90CE), active Picture Control put back to 203 (Portra), C-1 to C-6 never touched |

To know for the next session: a shot's JPEG and NEF do not arrive at the same time (the NEF follows a few seconds later); the first version of the tool therefore sorted each shot with a delay. Fixed in the tool (waiting for both files, no file taken twice); for this session, `d750_seance.py ranger` re-sorted the files according to the Picture Control name noted in each (47 complete shots out of 47). Auto ISO had stayed active (1,250 to 2,000): each JPEG is compared with its own NEF.

Batch 2, same day: 24 shots of a face (`d750_seance.py plan <dossier> --lot portrait`: bases, saturation and hue on Standard, Neutral, Portrait, identity curve on Portrait, three colour v0s, and his "Portra 400" from C-3 copied as is under the name PORTRA ACTUEL), fixed ISO 200, 5,600 K. 24 complete shots out of 24 with the corrected tool, same GitHub release.

Batches 3 and 4, same day, full plan (47 shots each) on colourful scenes (guitar pedalboard, book spines), 1/10 s, ISO 200, 5,600 K, then a supplement of 14 shots (`--lot complement`: Monochrome filters, ±1 steps, curves on Portrait). 155 shots in all, all complete. The one-shot delay sometimes reappears at the end of a session: the last shot then stays on the card, `--rapatrier 4` recovers it (separate log, `journal-rapatriement.txt`), and `ranger` puts everything back in order.

## 10. Manual white balance presets d-1 to d-6 (October 2026 probe)

Read-only of 0xD010 to 0xD03F (`sondes/d750/usb/2026-10-sonde-balance/`):

- 0xD01F: preset chosen (UINT8, 1 to 6), modifiable;
- 0xD021 to 0xD024, then 0xD038 and 0xD039: comments of d-1 to d-6 (36-character string, padded with spaces), **modifiable**;
- 0xD026 to 0xD029, then 0xD03E and 0xD03F: values of the presets (UINT32, two 16-bit gains), **read-only**; all six were 0x01F30157 (never measured);
- 0x90C9 SetPreWBData is announced, but its format is not documented: not tried.

Written over USB (0x1016) and read back: d-1 "KODACHROME 6250K", d-2 "TRI-X 10000K", d-3 "PORTRA 400 5600K" (`ecriture-2026-10.20/`, with the script). The value is loaded through the menu: photo taken at the right temperature, then Preset manual › Select photo.

**November 2026**: Thomas did not find these captions on the camera (the October write had probably not taken despite the read-back); he entered them by hand (d-1 Kodachrome 6,250 K, d-2 Tri-X 10,000 K, d-3 Portra 400 5,600 K). At the next connection: read 0xD021 to 0xD023 to learn what the camera really contains, and understand the failure before rewriting anything.
