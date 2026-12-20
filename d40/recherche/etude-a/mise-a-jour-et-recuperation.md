# Updating the D40's A processor: can we go back?

October 2026. [V] verified in the code (B addresses = offset + 0x40000, A = offset + 0xC0000) or in B's emulator, [S] external source, [H] hypothesis.

## Verdict

**No recovery route independent of A.** The code that receives and writes the new firmware is that of the A already in place: its link, its task 2, and a flasher stored in its flash, erased then rewritten at every update. There is neither a protected loader nor a preserved boot zone [V]. B needs a living A to start its interface, for the arrow keys, for the battery, and even to flash B [V]. **An A that does not boot means a camera lost to the card**; only hardware reprogramming would remain [H].

## 1. Update path

**B side** (read, then played in the emulator, §3):
1. `maj_chercherFichiers` (0xAB5CC) takes `BD40????.BIN` if it exists, otherwise `AD40????.BIN`, opened by `majA_ouvrir` (0xABC6E). Size **0x40000 or 0x40002**; 6 header bytes read for display (0x83CEE984). Neither signature nor version comparison [V].
2. Screen 106 only opens if the battery byte **0x83CE950C** has its bits 6-7 at 3 (or at 1 with low bits < 2). Otherwise, message 0x6020 or 0x6021. **This byte comes from A** (command 0x03) [V].
3. Yes: `0x1416DC` launches `maj_executer` (0xAB88E). The file is loaded at 0x81000000. **CRC16 of the whole file = 0, only if the size is 0x40002**; at 0x40000, no check [V].
4. `0xABA80` puts 0x40 in 0x83CE950B, sends **command 0x0D**, then waits for **0x0E** (0x83CE9508), **with no guard timeout**:
   - bit 3: refusal, back to the menu;
   - bit 1: success, settings saved, 5 s, power-off (`0x40064(0xFFEF)`);
   - bit 2: error, **power-off with no retry** [V].
5. During the transfer, the end of 0x0E (0xAA1EC) puts task 14 in transfer mode. A requests each block with **command 0x0F**: n = 2 and number N (states 0xE–0x10, 0xAAC62–0xAAD02). B sends back **128 bytes from 0x81000000 + N×128**, with no bounds check, then a sum [V].

**A side** (v1.11):
1. 0x0D arrives at 0x3D295. `0xCEDF4` answers in 0x3D296: bit 6 agreement, bit 3 refusal (0x3D0A9 bit 7). Then `0xCEE4C` → `0xF8114` launches **task 2** (0xF8136) [V].
2. `0xF8000` stops tasks 1 and 4–11, sets ILM to 0x10, **copies 0xF3000–0xF3AFF into RAM at 0x3D400** and jumps there [V].
3. The flasher requests block 0 and reads the **byte 0x40 of the new file**:
   - at 1 (v1.11 and v1.12): it writes 0xC0000–0xEFFFF, 0xF0000–0xF3FFF and 0xF8000–0xFFFFF, and **keeps 0xF4000–0xF7FFF**;
   - otherwise: it writes everything, that zone included [V].
4. It first erases all these zones (AA/55/80/AA/55/30 at 0xD5557/0xCAAAB, registers 0x7000/0x7004, at most 10 attempts), then programs block by block while watching DQ7 [V].
5. It reports through 0x0E: 0x42 if all is well, otherwise 0x14 (erase), 0x24 (programming) or 0x04 (link). Then it **loops without restarting** while writing 0x11 to 0x57D, probably the watchdog [V].

Written: offsets 0x00000–0x33FFF and 0x38000–0x3FFFF (1,920 blocks), reset and kernel included; the CRC does not go to A [V].

**Zone 0xF4000–0xF7FFF.** 0xFF in the files, device-specific data in the camera: `0xC1E92` reads two keys there (0xF4000, 0xF4028) for NEC CIPHERUNICORN encryption (0xF1B74) [V]. Their use is unknown [H].

## 2. v1.12

Downloaded: `F-D40-V112W.exe` (RAR archive, opened with `unar`) → `AD400112.bin`, 262,146 bytes [S][Nikon](https://downloadcenter.nikonimglib.com/en/download/fw/6.html). Compared with 1.11 [V]:
- header `01 12 01 00 09 01 16 13` (against `01 11 00 00 08 02 14 10`);
- byte 0x40 at 1, CRC16 of the whole file = 0, 0xF4000–0xF7FFF at 0xFF, reset at 0xC0042;
- **flasher and copier identical byte for byte**;
- the rest is recompiled.

Raw image of the 256 KB followed by the CRC; flasher frozen. The displayed version comes from bytes 0–2 of A (`0xD1AD2`) [V]. Nikon requires a B at 1.11 and warns that an interruption may damage the camera [S][guide](https://nikonimglib.com/europe/kdb/en/2009/27321/En/d40d40xa_win_en_ABF.html).

## 3. B needs A: trials in the emulator

Original B firmware, emulator copy, configurable fake A [V]:

| Fake A | Interface | Screen 105 | Screen 106 |
|---|---|---|---|
| normal | yes | yes | refused if 950C = 0; opens at 0xC0 |
| mute | **no** (nothing is drawn, 12 tasks out of 17) | no | no |
| link active, nothing sent | no | no | no |
| without 0x14 or 0x19 | no | no | no |
| without 0x03 | yes | yes | **refused (battery)** |
| update played | — | — | blocks identical to the file; 0x42 → success, 0x24 → error |

- Task 15 waits for 0x14 and 0x19 **with no guard timeout** (`wai_flg` at 0x4D96C) [V].
- **The arrow keys come from A** (command 0x11); only MENU and OK are B's keys [V].
- **B's update also requires A's agreement**: `0xAB9F8` gives up after 500 ticks [V].
- 0x14 and 0x19 alone are not enough (sending time, probably) [H].

## 4. Verdict by type of failure

| Failure of the modified A | Return via the card | Confidence |
|---|---|---|
| **Does not boot** (before the link or the sending of 0x14/0x19) | **Impossible**, for A and for B alike. What remains is the serial programming mode of the Fujitsu flash FRs (MD pins and reset) [S][Fujitsu](https://www.mikrocontroller.net/attachment/529777/FLASHMCUProgrammerforFR.pdf), if the chip is one and if the pins are accessible [H], or the motherboard | high |
| **Crashes later** | Possible if the crash occurs **after** the menu has been opened (with A's arrow keys) and the update launched, the link, task 2, copier and flasher being intact. The flasher runs with interrupts masked [V]. If the crash comes from periodic work (measurement, interrupt 0xC0444), we are back to the previous case [H] | medium |
| **Answers badly** | Wrong battery: update refused. Broken arrow keys: menu inaccessible. 0x0D accepted then silence: B waits endlessly; one can power off without damage if the erase has not started [V] | medium |
| Interruption or error during writing | Camera lost, as with the Nikon update [V] | high |

Precedents [S]:
- No known patch of A for the D40, D40x, D60, D80, D3000 or D5000. Nikon Patch's "block 0" patches (A of the D3100, D3200, D5100: batteries, LCD) target a different chip (`nft/Nikon-Patch/LocalUI/D3100.cs`, `D5100.cs`).
- Simeon Pilgrim lost his D5100 with a test patch: "doesn't boot anymore", JTAG considered, motherboard at 50% of the price of a new one ([blog](https://simeonpilgrim.com/blog/2013/05/23/bricked-my-camera/)). No documented recovery.
- The Nikon Hacker wiki now only exists on archive.org ([announcement](https://simeonpilgrim.com/blog/2023/11/20/nikonhacker.com%20update/)). **The Wayback Machine is unreachable from here** (connection cut): not re-read.

## 5. Conditions for keeping the way back

1. **Never touch**:
   - the reset (0xC0042);
   - the kernel and the vectors (0xFEB00–0xFFFFF);
   - the link on A's side (table near 0xFB52C, 0xCEDF4, 0xCEE4C) and commands 0x02, 0x03, 0x11, 0x14, 0x19;
   - task 2 and the copier (0xF8000–0xF8964);
   - the **flasher 0xF3000–0xF3AFF**;
   - interrupt 0xC0444.
2. **Byte 0x40 at 0x01 and zone 0xF4000–0xF7FFF never used**: it is never written. The "18 KB free" of `programmes-expo-iso-auto.md` include 16 that are unusable. Still free and without references [V]: 0xF2256–0xF2FFF, 0xF3B00–0xF3FFF and 0xFE0DC–0xFEAFF, i.e. 7.2 KB.
3. File of **0x40002 bytes with CRC**, never 0x40000 (accepted without a check). Check that only the intended bytes differ from the original.
4. No code modified at boot or in the link: put it behind a **switch sent by B, not stored, off by default**. That way, a crashed A restarts on the original code. A setting that is stored and sent again at boot (0x05, 0x07) would turn a crash into a crash at boot [H, based on V].
5. On B's side, keep screens 104–106, 0xAB5CC–0xABC6E, task 14 and tables 0xE482C and 0xE4B3C intact.
6. Climb in steps, battery full and without `BD40*.BIN` on the card:
   1. reflash the original A;
   2. flash an A changing only data, with a marker version (header, byte 1) visible on screen 105;
   3. return to the original;
   4. only then, move on to code.

## 6. Unknowns and the least risky means

| Unknown | Means |
|---|---|
| A's chip, serial programming, accessible pins | Markings on photos of the motherboard (iFixit, repair manual) |
| A's flasher facing a modified file | Play 0xCEDF4 → 0xF8000 → 0xF3000 in A's emulator (another investigation), with a fake B and a simulated flash |
| The real B facing a mute A; loop 0xA93B4 (A's line high: task 14 blinks) | Emulator: delayed sends, 0x50000104 forced in `D40Io` |
| Keys at 0xF4000; refusal condition (0x3D0A9 bit 7); watchdog 0x57D | Reading A's code |

Files: `scripts/`, `emu/` (fake A, scenarios), `sorties/*/journal.txt`, `telechargement/extrait/D40Update/AD400112.bin`, next to this report. Repository not modified.
