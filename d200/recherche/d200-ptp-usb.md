# D200 over USB (PTP): what can be set without touching the firmware

Research from October 2026, on Thomas's D200 (firmware A and B 2.01), connected to the Mac Studio over USB, PTP mode. **Read-only**: no write command was sent (neither SetDevicePropValue `0x1016`, nor CurveUpload `0x90C6`, nor SetPreWBData `0x90C9`). No firmware modified or flashed. Firmware 2.01 was downloaded again from Nikon (with Thomas's agreement) and opened read-only in Ghidra, outside the repository.

Legend: **verified** = read on the camera (probe file cited), in the disassembled code (address given) or in the manual; **hypothesis** = deduction, to be confirmed before acting.

Addresses: processor, part B loaded at `0x50000` (file offset = address − `0x50000`).

---

## 1. In brief

| Question | Answer | Status |
|---|---|---|
| What is settable over USB | 151 Nikon settings and 17 standard ones announced, almost all writable: Optimise Image and its 5 custom settings, white balance (mode, temperature, fine-tuning, names d-0 to d-4), banks A to D (choice and names), custom settings a1 to f6, flash. Plus the **custom curve** (`0x90C6`) and the **values** of the white-balance presets (`0x90C9`) | verified (probe, code) |
| Custom curve: per bank or single? | **Single**: one buffer of `0x844` bytes, one entry in the settings save table, and `0x90C5` / `0x90C6` refuse any parameter. What is per bank is the choice "Tone compensation: Custom" | verified (code, probe) |
| Curve format | **0x844 bytes = 68 of header + 2,048 8-bit values**. The camera uses it only if bytes 0 and 1 of the header are non-zero; otherwise it takes its factory curve | verified (code) |
| Camera's current curve | **None**: header at zero, table filled with residues never written (pattern `0x5A`, then `0x00`, then `0xFF`). "Custom" is therefore currently equal to the factory curve | verified (probe, code) |
| Cost of the `0x90C6` upload tool | Small: the current probe plus one outgoing command with no parameter, 2,116 bytes, no validation on the camera side (§6) | verified (code); tool: to be written |
| A wider range than the menus? | **None** in the announced settings, and **no hidden setting** among the 856 unannounced codes swept. Two real margins: the custom curve (free form) and `0x90C9` (free white-balance gains up to ×8) | verified (probe, code); effect of `0x90C9`: to be seen |
| B&W | Still without settings: the B&W rendering takes its own tables and **ignores the custom curve** (§5.4) | verified (code) |

---

## 2. Method and files

| Item | Where |
|---|---|
| Probe, read-only (GetDeviceInfo, GetVendorPropCodes, GetDevicePropDesc on each setting, CurveDownload); filter on the name "D200" and refusal of any write code | [`d200/outils/d200_ptp.swift`](../outils/d200_ptp.swift) (`--balayage`: unannounced codes too) |
| Decoding (TSV listing, curve) | [`d200/outils/d200_ptp.py`](../outils/d200_ptp.py) `<dossier> [ptp.h]` |
| Probe 1 | [`d200/sondes/usb/2026-10.21/`](../sondes/usb/2026-10.21/resume.txt): `deviceinfo.bin`, `vendorprops.bin`, 168 `prop_xxxx.bin`, `courbe_90c5_sans.bin`, [`releve.tsv`](../sondes/usb/2026-10.21/releve.tsv) |
| Probe 2 (same thing + sweep of `0x5000`-`0x50FF` and `0xD000`-`0xD2FF`) | [`d200/sondes/usb/2026-10.22/`](../sondes/usb/2026-10.22/resume.txt), `journal-balayage.txt`; curve identical byte for byte, settings identical (except the time and the cell) |
| Firmware 2.01 | `~/Library/Caches/retro-ingenierie-boitiers/firmware/d200-201/` (outside the repository); sha256 identical to perspectives §1.1 |
| Pseudo-C of the functions read | `d200/desassemblage/`, script [`D200Fonctions.java`](../desassemblage/ghidra_scripts/D200Fonctions.java) (import without analysis, base `0x50000`, processor `fr60:BE:16:default`) |
| Names of the codes | libgphoto2 `camlibs/ptp2/ptp.h` and `config.c` (GitHub version of October 2026); D200 manual (p. 39, 45-48, 61, 107, 125) |

---

## 3. What the camera announces

- **Identity**: "Nikon Corporation", D200, "V2.01", Nikon extension `0xA`. Verified.
- **30 commands**: the 19 standard ones of the table (including InitiateCapture `0x100E`, GetDevicePropDesc `0x1014`, SetDevicePropValue `0x1016`), and the 11 Nikon ones `0x90C0` to `0x90CA` (Capture in SDRAM, AfDrive, SetControlMode, DelImageSDRAM, GetLargeThumb, CurveDownload, CurveUpload, GetEvent `0x90C7`, DeviceReady, SetPreWBData, GetVendorPropCodes). **No Picture Control command** (`0x90CC` and following): normal, the D200 predates Picture Controls. Verified.
- **11 events**, **17 standard settings**, **151 Nikon settings** (`0x90CA`). Verified.
- **Sweep**: GetDevicePropDesc on the 856 unannounced codes of `0x5000`-`0x50FF` and `0xD000`-`0xD2FF`: all refused (`0x2006`). The camera has no hidden setting reachable by this route. Verified.

---

## 4. The settings that matter for the look

Order of the values: the firmware names nothing, and libgphoto2's tables are those of other cameras (D70: 8 choices for Optimise, 7 for tone compensation, whereas the D200 has 7 and 5). The order adopted is that of the manual's menus, **anchored by the factory value** that each descriptor returns (Auto or Normal by default, according to the manual). Status of the correspondence: strong hypothesis, to be confirmed with a glance at the menu.

| Code | Setting | Range announced | Current value (bank A) | Menu (manual) |
|---|---|---|---|---|
| `0xD140` | Optimise Image | 0 to 6 | **5 = Custom** | Normal, Softer, Vivid, More vivid, Portrait, Custom, B&W (p. 45) |
| `0xD02A` | Sharpening | 0 to 6 | 4 = Medium high | Auto, Normal, Low, Medium low, Medium high, High, None (p. 46) |
| `0xD02B` | Tone compensation | 0 to 4 | 3 = More contrast | Auto, Normal, Less contrast, More contrast, Custom (p. 47) |
| `0xD02C` | Colour mode | 0 to 2 | 0 = I | I, II (Adobe RGB), III (p. 47); II refused while the colour space is sRGB (response `0x200F`, October 2026): set the colour space first |
| `0xD142` | Saturation | 0 to 3 | 0 = Auto | Auto, Normal (factory = 1), Moderate, Enhanced (p. 48) |
| `0xD02D` | Hue | −9 to +9, steps of 3 | 0 | ±9° in steps of 3° (p. 48) |
| `0xD032` | Colour space | 0 to 1 | 0 = sRGB | sRGB, Adobe RGB |

All these ranges are exactly those of the menus. Verified (probe, manual).

### 4.1 White balance

| Code | Setting | Range | Current |
|---|---|---|---|
| `0x5005` | mode | Auto, Sunny, Fluorescent, Incandescent, Flash, Cloudy (`0x8010`), Shade (`0x8011`), Temperature (`0x8012`), Preset (`0x8013`) | Auto |
| `0xD017` to `0xD01D` | fine-tuning per mode | −3 to +3 | 0 everywhere |
| `0xD01E` | temperature, as an index | 0 to 30 (the 31 temperatures of the menu) | 20 |
| `0xD01F` | preset chosen | 0 to 4 = d-0 to d-4 | d-0 |
| `0xD020` to `0xD024` | **comments** of d-0 to d-4 | string of 36 characters, writable | d-1 = "STUDIO_100", the others empty |
| `0xD025` to `0xD029` | **values** of d-0 to d-4 | UINT32 **read-only**: two 16-bit gains, 256 = ×1 (factory `0x01000100`) | d-0 1.69 / 1.52; d-1 1.77 / 1.57; d-2 1.61 / 2.13; d-3 1.17 / 1.42; d-4 1.80 / 1.40 |

Verified (probe). The five presets were measured at some point (none is at the factory value). Which gain is red and which is blue: hypothesis (red on top, as expected of a d-2 measured in warm light, with stronger blue). Manual p. 39: the presets are **shared by the four banks**.

The values are not written by `0x1016`, but by **SetPreWBData `0x90C9`** (§7).

### 4.2 Banks

| Code | Setting | Current |
|---|---|---|
| `0xD010` | Shooting menu bank (0 to 3 = A to D) | A |
| `0xD011` to `0xD014` | names A to D (20 characters) | A = "/..", B = "STUDIO1" (erased in October, §4.2 ter), C and D empty |
| `0xD040` | custom settings bank (0 to 3) | A |
| `0xD041` to `0xD044` | names | A = "Standard", B = "Nuit", C and D empty |
| `0xD015`, `0xD045` | reset of the current bank | (command, not a state) |

Verified (probe). The Optimise Image settings in §4 are those of the **active** shooting bank: reading another bank would require changing it (writing `0xD010`, or a gesture at the menu). Manual p. 125: each bank keeps all the Shooting menu settings.

### 4.2 bis Custom settings bank B "Nuit" (read in October 2026)

Read by [`d200/outils/d200_banque.swift`](../outils/d200_banque.swift) `reglages-perso B`: switch to B, read of the 168 settings, return to A verified ([`d200/sondes/usb/banque-reglages-perso-B-2026-10.23/`](../sondes/usb/banque-reglages-perso-B-2026-10.23/journal.txt)). Order of the values: that of the manual's menus (p. 148-172), strong hypothesis.

| Custom setting | "Standard" (A) | "Nuit" (B) |
|---|---|---|
| a1 AF-C priority | Release | Release + focus |
| a8 AF point selection | Wrap | No wrap |
| b1 Auto ISO | Yes, ceiling 400 | No (factory ceiling 1,600) |
| b5 Easy exposure compensation | Yes (dial alone) | No |
| c4 Self-timer | 10 s | 2 s |
| d1 Beep | Off | High |
| d5 Mirror lock-up delay | No | **Yes** |
| f4 FUNC button | Matrix metering | Flash off |

Everything else (including Optimise Image, which depends on the Shooting banks) is identical. Reading: B is a long-exposure-on-tripod bank (short self-timer, mirror up before opening, fixed ISO, no flash).

**Side effect observed**: the round trip reset the exposure compensation from +5.0 EV to 0. With b5 on Yes in "Standard", the compensation is set with the dial alone; that is probably how the +5 got there (hypothesis). The tool now compares all the settings before and after the round trip and reports what changed.

### 4.2 ter Shooting banks B, C and D (read in October 2026, name of B erased)

Read by `d200_banque.swift prise-de-vue B`, return to A verified, no setting changed by the round trip ([`journal`](../sondes/usb/banque-prise-de-vue-B-2026-10.24/journal.txt)). **Only the name is set**: everything else is at the factory value.

| Setting | "/.." (A) | "STUDIO1" (B) |
|---|---|---|
| Image quality | 6 (NEF + JPEG fine, hypothesis) | 1 = factory (JPEG Normal, hypothesis) |
| Optimise Image | Custom | Normal |
| Sharpening | Medium high | Auto |
| Tone compensation | More contrast | Auto |
| Saturation | Auto | Normal |
| JPEG compression | Optimal quality | Size priority (factory) |
| Long exposure noise reduction | Yes | No |
| Burst shots before buffer full | 10 (follows quality) | 25 |

White balance, ISO, colour space: identical in both. The white preset d-1 "STUDIO_100" (§4.1) is shared by the banks: it does not belong to B.

C and D, read in the same way ([C](../sondes/usb/banque-prise-de-vue-C-2026-10.25/journal.txt), [D](../sondes/usb/banque-prise-de-vue-D-2026-10.26/journal.txt)): **identical to B**, factory settings, no name. B therefore served no purpose: at Thomas's request, its name was erased (`d200_banque.swift nommer prise-de-vue B ""`, read back, [journal](../sondes/usb/banque-nom-prise-de-vue-B-2026-10.27/journal.txt)). The three banks B, C, D are now blank; A remains the everyday bank.

### 4.3 To flag

- **Exposure compensation `0x5010` = +5.0 EV** (5000, range ±5 EV in thirds), in mode A (`0x500E` = 3). Read as is; to be checked on the control panel, it would be a forgotten setting. Verified (read); cause: unknown.
- The custom settings a1 to f6 (AF, metering, exposure fine-tuning b7 from −6 to +6 sixths, bracketing, commander flash) and quality, ISO, auto ISO, noise reduction: all in the listing, ranges equal to the menus.

---

## 5. The custom curve

### 5.1 The two commands (verified, `ptp-courbe.c`)

| Code | Handler | Behaviour |
|---|---|---|
| `0x90C5` CurveDownload | `0x8D164` | requires a command container of 12 bytes, hence **no parameter** (otherwise `0x2006`, seen on the probe with a parameter); returns the `0x844` bytes of the RAM buffer `0x97BD0B14`, **as is**, with no check or replacement curve (the D40, for its part, returns a factory curve if its buffer is empty) |
| `0x90C6` CurveUpload | `0x8D1C0` | no parameter; if the camera is busy (`0x3000000C` bit 0 or `0x9799156C` bit 4), it empties the data phase and responds `0x2019`; otherwise it receives **up to `0x844` bytes** directly into the same buffer and responds `0x2001` (or `0x2007` if the transfer fails). **No validation of the contents** |
| `0x90C7` | `0x8D268` | this is GetEvent (event queue), as libgphoto2 says, not a curve command |

### 5.2 Format (verified, unless stated)

| Bytes | Contents |
|---|---|
| 0 to 5 | preamble; **bytes 0 and 1 must be non-zero** for the curve to be used (`0x5DEDE`, `0x5DF30`). Values written by Nikon Capture: unknown (hypothesis: no effect beyond this test) |
| 6 to 67 | the libgphoto2 `PTPNIKONCurveData` structure after its preamble: start and end of the X and Y axes, gamma (integer part, hundredths), number of points, points (x, y on 8 bits). The camera only uses it to copy it into each NEF: `0x7E3D4` writes "I", `0x10`, then bytes 6 to 67, then the expanded table (`0x1040` bytes in all, hypothesis: the ContrastCurve tag of Nikon's notes) |
| 68 to 2,115 | **2,048 8-bit output values** (0 to 255) |

At rendering, the table is expanded into 4,096 16-bit entries (each value, then the average with the next, `0x5DF30`): 12-bit input, 8-bit output. The shape is therefore **free point by point**, not limited to the 19 or 20 points of Nikon Capture.

**Factory curve** (`0x17329C`, 2,048 bytes, empty header in front): 0, 63, 105, 136, 157, 173… 255 at entries 0, 128, 256… It is a complete transfer curve, gamma included (a quarter of the output from 6% of the input): **the table's input is linear**. Strong hypothesis (shape of the curve). According to the manual (p. 47, "without a custom curve, Custom equals Normal"), it was the Normal curve: **disproved in October 2026**, sent as is it renders darker than the built-in Normal curve (shadows and mid-tones; [`d200-firmware-image.md`](d200-firmware-image.md) §3). The linear input is confirmed ("linear" view reproduced at ΔE2000 1.5 to 1.6).

Practical consequence: a "Lightroom-style" curve, designed in gamma space, must be **composed** with the factory curve: table[i] = f(factory[i]). The identity curve then gives back exactly the current rendering.

### 5.3 Where it lives (verified)

- A single RAM buffer, `0x97BD0B14`, of `0x844` bytes.
- It appears in the table of saved settings zones (`0x16C768`, 12 entries (address, size); the curve is the 7th: `97 BD 0B 14 08 44`). At start-up, `0x72C06` copies each zone back from the more recent of two copies; if neither copy exists for the curve's zone (flag `0x9798E90A`), it **resets its 68 header bytes to zero** (and not the table). This is exactly the state read on the camera: null header, table of residues.
- So a curve sent **survives power-off** (strong hypothesis: the zone is in the save table; exact moment of the write to memory not read). Switch off normally with the switch, without removing the battery, after an upload.

### 5.4 When it applies (verified, `appelant.c`, `0x5D716`)

The function that loads the image engine before each photo fills **three tables** (`0x50018400`, `0x5001A400`, `0x5001C400`, one per channel R, G, B):

1. if the image mode is 6 (hypothesis: B&W), three tables specific to B&W, chosen by a 2-bit index (`0x162978`), **never the custom curve**;
2. otherwise, if the curve number is below `0x17`: one of the built-in curves (Auto, Normal, Less, More contrast);
3. otherwise (number `0x17`, like the D40's custom curve): **the custom curve, the same on the three channels**;
4. last case, a table copied from the shot's settings (role not read).

The custom curve therefore acts on R, G and B separately but identically: it changes contrast and brightness and, because it is applied per channel, saturation a little. It cannot tint (no per-channel curve), and it never touches B&W.

Lead for later (firmware): the B&W 2-bit index gives four sets of three tables, which fits the group "Monochrome: Black and white, Sepia, Cyanotype" in the firmware texts (perspectives §1.1). Hypothesis.

---

## 6. What the `0x90C6` upload tool would cost

| Piece | Work | Status |
|---|---|---|
| Build the block | Python: header (bytes 0 and 1 non-zero, axes 0-255, gamma 1.00, the curve's points for the archive in the NEF), then 2,048 values = f(factory curve), f given by points or by a LUT | small, reuses `courbes.py` / `picture_control.py` |
| Send | Swift: `d200_ptp.swift` + one outgoing command with no parameter (as `d750_ecrire.swift` does for `0x90CD`), then read back with `0x90C5` and byte-by-byte comparison | small; ImageCaptureCore's outgoing framing is already validated on the D750 |
| Safeguards | "D200" filter, size exactly 2,116, bytes 0 and 1 non-zero, backup of the curve in place before any upload, simulation by default | like `d750_ecrire.swift` |
| Rollback | send back `courbe_90c5_sans.bin` (null header): the camera returns to the factory curve | verified (code: null header = curve ignored) |

Risk: a bad block can only give a bad curve in Custom (nothing is checked by the camera, but nothing else is touched: the buffer is isolated, the size bounded to `0x844` by the handler). The firmware does not change by a single byte: it is a setting in the project's sense.

The same tool serves the D40 by changing the size (`0x1044`, 2,048 16-bit values, 12-bit output, [CARTE §7](../../d40/CARTE.md)).

---

## 7. White-balance values via `0x90C9` (verified, `prewb.c`, `0x8D3E2`)

SetPreWBData, 3 parameters:

| Parameter | Role | Check |
|---|---|---|
| p1 | preset no., 0 to 4 (d-0 to d-4) | `< 5`, otherwise `0x2006` |
| p2 | two 16-bit gains (high half, low half), 256 = ×1; green is fixed at 256 | each `< 0x800` (×8), otherwise `0x2006` |
| p3 | size of an optional data phase (at most `0x3600` = 13,824 bytes, hypothesis: the thumbnail of the reference photo shown in the menu) | 0 = no data |

This is what Nikon Capture did to "copy a balance to the camera" (manual p. 39). Interest: **an exact, reproducible balance**, without a grey card, and gains outside what the menus give (temperatures 2,500 to 10,000 K, fine-tuning ±3): a strong warm or cool cast, or neither (gains at ×1, green rendering of the raw sensor). Real effect on JPEGs: to be seen.

---

## 8. The looks reachable without firmware

| Look | How | Limit |
|---|---|---|
| Curve of a colour film (soft shoulder, lifted blacks, "Classic Chrome" contrast, "Portra") | custom curve composed with the factory curve, in Custom, Tone compensation Custom | same curve on R, G, B: no shadow tint, no cast by tonal zone |
| Softer or stronger colour | colour mode I or III, saturation Moderate or Enhanced, hue ±9° | nothing between the notches |
| Wanted colour cast | white-balance preset with chosen gains (`0x90C9`), named by its comment | a global cast, not by tonal zone |
| One recipe per bank | banks A to D: each its own Optimise Image and its own white-balance choice | **a single custom curve for the four banks**; presets d-0 to d-4 are shared |
| B&W | "Black and white" of Optimise Image, as is | no filter, no tint, no curve: Tri-X or HP5 remain out of reach without firmware |

---

## 9. Possible writes (to be done only on Thomas's go-ahead)

1. **Test curve**: save the current curve (already done, `courbe_90c5_sans.bin`), send a clean, legible curve (for example blacks lifted to 20 / 255), read back with `0x90C5`, take a photo in Custom › Tone compensation › Custom, compare the JPEG with the NEF, then **send back the original curve** and read back. Prerequisite: write the tool of §6.
2. **White-balance preset**: write into **d-4** (the least used? to be asked) known gains via `0x90C9`, photo, then restore its read gains (1.80 / 1.40, see `prop_d029.bin`). Prerequisite: know which gain is red (the test says), and choose a preset that Thomas agrees to lose or restore.
3. **Complete recipes per bank** (after the two tests): C and D are empty, two named recipes are stored there (Optimise Image, balance, bank name via `0xD013`, `0xD014`).
4. Check without writing anything over USB: switch by hand to bank B in the menu, rerun the probe, return to A. The curve read back must be identical (proof on the camera of its uniqueness) and the settings in §4 give those of bank B.

---

## 10. What remains uncertain

| Point | Status | How to settle |
|---|---|---|
| Order of the values of Optimise, Sharpening, Tone compensation, Saturation | strong hypothesis (anchored on factory values) | a glance at bank A's menu (Custom, Medium high, More contrast, Auto?) |
| Linear table input, factory curve = Normal | linear input: verified (October session); factory curve = Normal: **false** | test 1 of §9 (composed identity curve = identical rendering) |
| Persistence of the curve at power-off | strong hypothesis | test 1, switching the camera off before the read-back |
| Red / blue in the white-balance gains | hypothesis | test 2 |
| Exposure compensation at +5 EV | read, cause unknown | control panel |
| Image mode 6 = B&W, 2-bit index = hidden Monochrome | hypothesis | firmware, later |
