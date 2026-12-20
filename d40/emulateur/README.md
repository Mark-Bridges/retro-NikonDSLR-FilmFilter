# Emulator of the D40's B processor

Made in October 2026. It runs the real code of `firmware/BD400111.bin` (or of a patched firmware): boot, REALOS kernel, 24 tasks, info screen, menus, keys. You see on screen what the camera would draw, and a code hook can be tried out before flashing.

## Milestones reached

| Milestone | State | Proof |
|---|---|---|
| 1. Boot up to the kernel and the tasks | **reached** | 16 tasks started (`sta_tsk`) between 1.16 and 1.8 M instructions, including the interface (16); more than 1,500 kernel calls in 60 M instructions, without exception |
| 2. The interface draws itself, PNG capture | **reached** | shooting info screen drawn by task 16 around 63 M instructions; menus captured (`scenarios/menu.txt`) |
| 3. Simulated keys, navigation | **reached** | MENU, up, down, left, right, OK: we enter "Optimize image", choose "Softer", OK: byte `0x83CE957F` becomes `0x10` and the menu comes back with "SO"; then back to "Normal" |
| 4. A code hook runs without crashing | **reached in the emulator** | `tests/crochet-menu.json` (`ldi:32 #0x3E7000, r12 ; jmp @r12` in `ecran014_entree`) runs 3 times, the menu carries on; `tests/crochet-delai-interdit.json` (the Nikon Hacker case, `ldi:32` in a delay slot) is refused |

```
$ python3 emulateur/d40emu.py verifier
…
===== bilan
OK    démarrage, firmware d'origine (code 0, attendu 0)
OK    menus et touches, firmware d'origine (code 0, attendu 0)
OK    crochet valide (tests/crochet-menu.json) (code 0, attendu 0)
OK    crochet fautif, ldi:32 dans un créneau de délai (doit être refusé) (code 2, attendu 2)
```
Exit code 0 if the four results are the expected ones. 21 s for the four on the Mac Studio (37 to 45 million FR instructions per second).

## Running

Prerequisites: JDK 17 or later (Homebrew's is found automatically), `git`, Python 3. The emulator writes its PNGs itself.

```
python3 emulateur/d40emu.py --cloner verifier            # 1re fois : clone nikon-firmware-tools et compile
python3 emulateur/d40emu.py scenario menu                # captures dans ~/Library/Caches/d40-emulateur/sorties/menu/
python3 emulateur/d40emu.py scenario menu-fr --firmware build/BD400111.BIN
python3 emulateur/d40emu.py patch patchs/pipboy-palette.json menu-fr   # patch.py dans le cache, puis le scénario
python3 emulateur/d40emu.py desassembler 0x143B46 20
```

- `--style classique|graphique|fond|tous` (October 2026): simulated CONFIG › Info screen style setting, written to `0x83CED0FF` at 1 M instructions (`0x01`, `0x51`, `0xA1`; bit 0 left at its starting value). Default `classique`, the setting of Thomas's camera. `tous` plays the scenario in Classic then in Graphic, captures in `<output>/<style>/`, exit code the worse of the two. `verifier` plays in the first style requested.
- Everything that is compiled, cloned or captured goes into `--travail` (default `~/Library/Caches/d40-emulateur`, outside the repository); `--sortie` chooses the PNG folder. `--verbeux` prints every exchange with the fake A and every command of the 2D engine.
- The build takes only the necessary classes from nikon-firmware-tools (`javac -sourcepath`); Ant is not needed. It is redone when a `.java` in `java/` changes.
- `patch` goes through `patch.py` (original bytes checked, CRC recalculated); the firmware produced stays in the cache, nothing is written to `build/`.
- The JVM is launched and awaited by the script: no process is left behind.

### Scenarios (`scenarios/*.txt`)

One command per line, `#` comments. Durations in instructions (`K`, `M`).

| Command | Effect |
|---|---|
| `run 70M` | run |
| `press <key> [press] [wait]` | press (4M by default), release, wait (4M) |
| `down` / `up <key>` | hold down / release |
| `png <file>` | capture of the interface buffer (YCbCr 4:2:0 640×480, pointer `0x83CE0230`) |
| `a <cmd> [bytes]` | the fake A sends a command, with its data |
| `peek`, `poke8`, `expect8`, `expect32min` | read, write, check the RAM (a failed `expect` gives code 1) |
| `watch <adr>…` | log every pass of the PC (with RP and R4) |
| `watchw <adr> <long hex> [max]` | log the writes in a memory range (`java/Surveillance.java`) |
| `sys on` | trace the kernel calls |
| `poke32`, `expect16`, `remplir <adr> <n> <octet>` | write a word, check a half-word, fill an area |
| `expectegal <a> <b> <n>` | check that n bytes at a and at b are identical (chip registers against a ROM table) |
| `copier <src> <dst> <n>` | copy n bytes (decimal, or 0x…): keep what the chip received in a reference case, for an `expectegal` later on (October 2026) |
| `appel <adr> [r4 r5 r6 r7]` | run a firmware function until it returns, like a CALL: interrupts masked, separate stack (`0x83FF0000`), registers, PS and PC returned; guard if the stack is not returned (V1, October 2026) |
| `jusqua8 <adr> <octet> <touche> <max>` | press the key (4M, then 16M of waiting) until the byte has the value, at most `max` times; failure (code 1) if it is not reached. Used to go to a tab or to the top of a list whatever the starting point (October 2026) |
| `ybrut <fichier>` | raw Y plane of the interface buffer (640 × 480 bytes); with a probe palette (entry i in grey of known luminance), says which entry of `0xD87C3` paints each point (October 2026) |
| `onglet <n>` | go to tab n (`0x83CE3FE8`: 0 PLAYBACK, 1 SHOOTING, 2 CUSTOM, 3 CONFIG) from the row of tabs, with ▶ if the firmware has the banner navigation (entry `0x131F8A` diverted), ▼ otherwise: the same scenario serves both navigations. To enter the list, `press ok` (both) (October 2026) |
| `retour <adr> <valeur>` | the function at `adr` immediately returns `valeur` in R4, on every call (e.g. `retour 0xAB5CC 1`: `maj_chercherFichiers` "finds" an update file without a card) |
| `expecta <cmd> <i> <octet>` | byte i of the last frame of the command received from B by the fake A, on the wire (October 2026) |
| `raza`, `expectcomptea <cmd> <min> <max>` | reset to zero, then check the number of sends of a command by B (attempts lost in a collision not counted) |
| `etata <cmd> <octets…>` | block that the fake A has already received (kept from before the power-off): it echoes it back (0x06 for 0x05) as long as B has sent nothing else |
| `entree <adr> <ou> [<et>]` | input pins of a port: value read = (memory & and) \| or. `entree 0x50000105 0x02` makes the boot take the branch of `FUN_0004044c` where B re-reads its custom settings from flash (`0x83CED254` → `0x83CE974D`) and sends them to A (commands 1, 7 and 5); without it, the emulator takes the other branch and B sends nothing to A at boot. The camera's own is probably the first (hypothesis) |

Keys (`java/Touches.java`): `menu`, `ok`, `play`, `up`, `down`, `left`, `right` are checked on screen; `b08` = "?" help held down (verified, `scenarios/preglages-fr.txt`); `info`, `b01`, `a0_01` (leaves the menu for the info screen, half-press trigger?), `a0_02`, `a0_04`, `a1_01`, `a1_02`, `a1_10`, `a2_80` remain to be named. A key must be held for at least two scans of task 15 (one every 1.3 M instructions): hence the 4M.

V1 presets scenario: `preglages-v1.txt` (README, "V1: preset code"): each preset chosen in the menu, then the shooting chain played by `appel` (`0x4793A`, `0x31A0F8`, `0x4B41C`) and the chip registers compared to the tables by `expectegal`; sharpness, saturation and tones of each rendering (variables, registers `0x40010054`–`57`, table `0x4001EC00`) compared to a Custom set by hand, kept by `copier`; hue ±9°: page `0x40010000` identical apart from YCbCr; Program and If too dark read back. Two different white balance sheets (A then B computed, chip loaded for A then for B): each keeps its own balance. To be played with `--firmware <build V1>/BD400111.BIN` (151 checks, code 0). Scenario `reinitialiser.txt`: CUSTOM › Reset › Yes sets Program and If too dark back to 0 (the CUSTOM menu is set up from the column of tabs, right after boot, so as not to depend on their order).

Pip-Boy menu scenarios: `pipboy.txt` (all the screens and helps, 6 stored values checked by `expect8`: Program, on/off, minimum ISO, maximum ISO, minimum shutter speed, If too dark) and `pipboy-batterie.txt` (battery levels sent by `a 2d`, byte 19). To be played with `patch patchs/menu-pipboy.json`.

Scenario `ecran-infos.txt` (October 2026, step 8): digits of the info screen (green value, dark ghost), Set mode (`info` key) and choice list on a black background, chosen cell green. Both firmwares.

Scenario `navigation.txt` (October 2026, step 7): in CONFIG, ▲ scrolls back up before leaving the list (visible row `+0xC` and scroll `+0xE` of the menu), only the true first row returns to the banner; in the Program sub-screen, ▲ at the top wraps to the bottom as on Nikon. Firmware with the banner only.

Recovery route scenario: `secours.txt` (October 2026): from each of the 4 remembered tabs, CONFIG › Firmware version (screen 105) then "Update?" (screen 106, cursor on No), without answering, and back. Menus switched to Full first (boot is in Simple, without Firmware version), `retour 0xAB5CC 1` (no card), battery set to `0xC0` at `0x83CE950C`. At each step: menu pointer `0x83CEE49C`, mode `0x83CED23A` = 5, and 3 or 4 points of the screen (Nikon column present, title, bar). Captures `secours-<tab>-105.png` and `-106.png`. Must return 0 on any firmware, with or without banner; a banner without an airlock makes it fail. Scenario `pipboy.txt` also checks the step 5 banner (6 `expect8` in the screen buffer, plus 3 on its pointer, which is `0x83BD6510` in the emulator).

Scenarios for the Program sent to A (October 2026, step 9; `--firmware build/V5/2-ensuite-processeur-B/BD400111.BIN`): `programme-a.txt` (22 checks: command 5 goes out when a Program is chosen, the copy sent carries bits 7 and 8 + Program, B's auto ISO byte is not touched, the 0x06 echo is restored, Standard returns the user's byte, Reset too) and `programme-a-demarrage.txt` (real boot through `entree`, the fake A having kept a block with Program: the user's auto ISO byte, re-read from flash, comes out intact and A receives the Program; then the dial through `a 14`: in A, M and scene A receives the user's byte, in P the Program; **must fail** on Nikon's B, and on a B that would send the Program in all modes). A side: `a-programmes.txt` and `a-programmes-112.txt` (120 cases each, written by `outils/programmes_a.py scenario`), played by `a-verifier`.

Language: `poke8 0x83CED0FC 0x18` before 1.8 M instructions puts the interface in French (`menu-fr.txt`). Codes seen on screen: 0 German, 1 English (default), 2 Spanish, 3 French, 4 Italian.

## Processor A (study of October 2026)

Report: [`recherche/etude-a/emulation.md`](../recherche/etude-a/emulation.md). Classes `AEmu.java` (A's memory, loaded at `0xC0000`, guards), `AIo.java` (peripherals: clock wait, bit search `0x3F4`, 1 ms time base, A/D, serial EEPROM simulated at function level, block DMA), `ABoot.java` (launcher and A scenarios), `FakeB.java` (fake B for the link).

```
python3 emulateur/d40emu.py a-verifier              # 12 essais du A, code 0 si tous ont le résultat attendu
python3 emulateur/d40emu.py a-scenario a-ligne-p    # la fonction de P appelée directement, sur 7 cas
python3 emulateur/d40emu.py a-demarrer 40M          # le A seul depuis son reset
python3 emulateur/d40emu.py a-desassembler 0xC60E2 30
```

What works: the exposure chain called directly (`appel`), conforming to the factory line (14 checks); a line patch built by `patch.py` then played as is; the link on A's side with the fake B (command 0x05 received, 0x14 sent); boot up to the kernel and 5 tasks. What is missing: the end of boot (PPG timer, mechanics, fake lens), hence task 4 (commands from B, call of `expo_programme`) which only runs once, and connecting the real A to the real B. `tests/a-sujet-rapide.json` is a trial, **not a patch to flash**: it places code at `0xF3910`, in A's flasher zone (`0xF3000`–`0xF3AFF`), which must never be touched (see `recherche/etude-a/mise-a-jour-et-recuperation.md`).

**Configurable fake A** (environment variables, default unchanged): `D40_FAUXA=muet|silencieux`, `D40_FAUXA_SANS=03,14,19`, `D40_FAUXA_SEUL=14,19`, `D40_FAUXA_MAJ=1` (the fake A plays A's side of the A update: 0x0D, 128-byte blocks via 0x0F, report 0x0E; `D40_FAUXA_FICHIER`, `D40_FAUXA_STATUT`, `D40_FAUXA_BLOCS`). Scenarios `fauxa-*.txt`: `fauxa-maj-a` (A update played, blocks identical to the file, code 0), `fauxa-muet-105` (with `D40_FAUXA=muet`, **must fail**: without A, B does not reach the menus), `fauxa-batterie-106`, `fauxa-ligne-haute`. Scenario command `charger <fichier> <adr>`.

## How it is made

Choice: the Java FR core of nikon-firmware-tools (complete instruction set with delay slots, interrupts, tested by its authors) rather than a Python emulator, too slow for a boot of several tens of millions of instructions. From that repository we only take `FrEmulator`, `FrCPUState`, `DebuggableMemory`, `FrInterruptController` and the disassembler; the D5100 platform (`EmulationFramework`, peripherals, Swing interface) is not used. The rest is written for the D40, in `java/` (package `com.nikonhacker.emu` to access the emulator's context):

| File | Role |
|---|---|
| `D40Emu.java` | memory (firmware at `0x40000`, RAM allocated on demand), reset `0xC0F90` (the code itself sets TBR = `0xEFC00` and the stack), run loop, tracing of kernel calls (`INT #0x40`), **guards**, disassembler |
| `D40Io.java` | peripherals (below) |
| `FakeA.java` | fake processor A |
| `Touches.java`, `Ecran.java` | keys; conversion of the buffer to PNG (BT.601) |
| `Boot.java` | launcher and scenario language |

### Peripherals: what is emulated, simulated, stubbed

| Block | Handling | Confidence |
|---|---|---|
| RAM `0x68000000`, `0x81000000`, `0x83xxxxxx` | plain memory, zeroed | — |
| Reload timers `0x48`/`0x50`/`0x58` (TMRLR, TMR, TMCSR) | emulated (divider, reload, UF, interrupts 0x18-0x1A). Timer 0 is the kernel tick, 1 the key scan, 2 the link guard for A | verified by operation |
| DICR `0x44` (kernel's delayed interrupt 0x3F) | emulated | verified |
| ICR `0x440`-`0x47F` | read from memory by the interrupt controller | verified |
| Serial link 0 (`0x60` SSR0, `0x61` data, `0x62` SCR0, `0x63` SMR0), handshake `0x50000106` bit 4, interrupt 0x1B | emulated byte by byte: each handshake produces, 400 instructions later, the fake A's byte | verified (protocol read in `0xAA8CC`-`0xAAD8C`) |
| External interrupts `0x38` EIRR, `0x39` ENIR, `0x3A` ELVR (vectors 0x1E-0x25) | channel 0 = frame sync, raised every 1 M instructions; channel 1 = A's request line | probable (role of channel 0 deduced from task 18) |
| Port `0x50000102` bit 3 | frame parity, toggled at each sync | probable |
| Port `0x5000010C` | B's keys, active at 0 | verified |
| 2D engine `0x40060000` (command `0x80`, step `0x8C`/`0x8E`, size `0x90`/`0x92`, source `0x94`, destination `0x98`, state `0x32`, interrupt 0x24) | `0x47xx` fill emulated; copy (bit `0x2000`) emulated by hypothesis; other commands (`0x46xx`, `0x6Fxx`): immediate completion with no effect | fill verified by the image |
| Resizer `0x40020000` (start bit 3 of `0x40020000`, state `0x40021FFE`, interrupt 0x28) | **stubbed**: immediate completion, nothing is computed. It is only used to copy the interface to the LCD; the capture reads the interface buffer directly | verified for the mechanism |
| JPEG codec `0x40030000` | **stubbed**: `0x400` answers ready (`0xC000`); no decompression | — |
| Everything else (`0x40010000`, `0x40040000`, `0x40070000`, `0x400E0000`, `0x5C00xxxx`, `0x64000000`) | like RAM | — |

### The fake A

B talks to A through task 14 (CARTE §10 bis). The protocol, read in the receive handlers (`tblLiaisonA_etatsRx` `0xE4B3C`), is reproduced by reading the state of B's automaton (`0x83CEE964`) when the byte arrives:
- B sends its command number; A answers **at the same time** with its own request (0 = nothing);
- command from B (B→A direction): length, data, complement of the sum; A answers n = 0 then a check byte such that the sum of everything it has sent makes `0xFF`;
- command from A (A→B): n (length from `tblCommandesA`), n bytes, check;
- A signals a request by a rising edge on its line (channel 1 of `0x38`).

What the fake A sends (hypotheses made necessary by the code, unless stated otherwise):
- at boot, the state blocks 0x11, 0x08, 0x03, 0x02, 0x04, 0x06, 0x0A, 0x0C, 0x0E, 0x15, 0x16, 0x1A, 0x1C, 0x23-0x29, 0x14, 0x19, all zero except `0x83CE9831` bit 3 (task 21 expects it); **0x14 and 0x19 are indispensable**: their end functions set bits 0x80000 and 0x100 of flag 3 that task 15 (keys) waits for;
- when both send a command at the same byte (collision), A's goes through and B sends its own again later: seen at real boot (B 0x01 against A's state blocks, B 0x05 against 0x08). The fake A does not count the lost attempt and does not answer it; before, in October 2026, it answered 0x06 to every lost 0x05, hence an endless loop (3,339 sends in 70 M instructions);
- the echo (0x06 for 0x05, 0x08 for 0x07, 0x0A for 0x09) repeats the frame received on the wire, like the real A, and not B's memory: the difference matters as soon as B touches up the copy sent (step 9);
- 0x2D after 0x2C (the interface expects it before drawing); 0x08 after 0x07, with the settings that B has just sent (the menu waits for flag 9 bit 0x400000 set by the end of 0x08: without this echo, the interface stays frozen after OK); 0x06 after 0x05 and 0x0A after 0x09 by symmetry, not verified;
- A's keys go through command 0x11.

Visible consequence: settings at zero, hence the "888" on the info screen (shutter speed, aperture, remaining frames unknown).

### Guards (the test that matters for flashing)

Before each instruction, `D40Emu.verifier()` stops the emulation (code 2) if:
- the instruction is undefined, or is `0xFFFF` (empty flash: that is a `BHI:D` on itself, the camera would spin in circles);
- a jump, call, return, interrupt or multi-word instruction (`LDI:32`, `LDI:20`, …) is in a delay slot;
- the PC leaves the ROM `0x40000`-`0x40FFFF` and the RAM, or enters `0x0F0000`-`0x11FFFF` or `0x170000`-`0x1AFFFF` (never written by the update: their real content is unknown).

The original firmware passes all the guards on the scenarios provided.

## What a successful test proves, and what it does not

- It proves that the added code chains correctly (encoding, return, registers returned, delay slots) and that the interface keeps living afterwards, **in the paths that the scenario walks**.
- It proves nothing about the hardware: image engine, JPEG, card, flash, real timing (the FR's frequency is not measured: "1 M instructions" is not a known duration). Shooting is not emulated: a hook in its path (`0x4B41C`) is only reached by calling the functions yourself through `appel` (scenario `preglages-v1`), and since the image engine is only memory, we check what is written to its registers, not the image.
- **The colours are only valid for the simulated style** (October 2026): the menus have two colour sets and the info screen two drawings, chosen by CONFIG › Info screen style (`0x83CED0FF`). The emulator starts in Graphic (`0x51`); the first camera flashed was in Classic, and all the scenarios passed while the real screen was navy blue and green on green. Hence the `--style` option (default `classique`, the setting of Thomas's camera) and `--style tous`: a colour `expect8` is only worth something if played in the styles the camera can have.
- **The emulated boot is not the camera's** (October 2026): pin `0x50000105` bit 1 is read as 0, and `FUN_0004044c` then takes the branch where B does not re-read its custom settings from flash and sends neither 1, nor 7, nor 5 to A. The camera very probably takes the other one (hypothesis: otherwise A would never receive the settings kept by B). `entree 0x50000105 0x02` forces it; not all the scenarios have been replayed that way, only `programme-a-demarrage`.
- **A and B never run together**: on B's side, a fake A; on A's side, the real A facing a fake B. An error common to both fakes (order of commands at boot, content of the state blocks) would go unnoticed.
- The address of the test hook's counter (`0x83D80000`) is never touched in the emulator, which does not prove that it is free in the camera. The two patches in `tests/` are not made to be flashed.

## Findings useful to the rest of the project

- `patchs/pipboy-palette.json` (palette `0x1B0000`) only changes **the icons** (tabs in green); the background, text and highlight of the menus do not depend on it. They probably come from the 3-byte palette `0xD87C3` (CARTE §9), to be tried.
- The firmware `build/BD400111.BIN` (Pip-Boy titles) boots and shows STAT, DATA, PIP-BOY 3000 in French (`scenario menu-fr --firmware build/BD400111.BIN`).
- Symbols added to `desassemblage/symboles.tsv` in October 2026: keys, A link (handlers and state tables), 2D engine, resizer, `ui_demarrer`, `langue_appliquer`.

## Limits and next steps

1. **Info screen background**: in Graphic (and Wallpaper) only, it is a JPEG image (`0xDFBB2`) decoded by the codec `0x40030000`, not emulated, then placed in the interface buffer by the resizing engine `0x40020000`, not emulated either (so it is not only for the LCD); the info screen keeps remnants of the previous screen. In Classic, the info screen is entirely drawn by the processor and the emulator renders it faithfully. What would need to be emulated, register by register: `recherche/ecran-reel-composition.md` §4. Since step 6 of the Pip-Boy, this JPEG is a plain black background: the emulator therefore shows what the camera should display, unless the camera's decoder rejects the new file.
2. **More realistic A data** (commands 0x08, 0x14, 0x1C, 0x24) for a plausible info screen and to test the menus that depend on the mode (dial in scene mode, etc.).
3. **Playback** (`play` key): requires a memory card (controller `0x5C00xxxx` or `0x6400xxxx`) and the JPEG.
4. **Timing**: measure the FR's frequency (kernel tick: `TMRLR0 = 0x80E8` at φ/2) to convert instructions into time.
5. A snapshot of the state after boot (70 M instructions, 2 s) would speed up the scenarios; not necessary for now.
