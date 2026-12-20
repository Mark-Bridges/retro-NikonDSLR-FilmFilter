# Critical pass on V1 (October 2026)

Thomas, in October 2026: "Do a critical pass on your own work. The highlights thing was obvious (why throw away information?) and you should have been proactive."

This document lists what I missed, why, and what is fixed in the V1 delivered. It also lists what remains uncertain before the first trial on the camera. The review of the risks specific to the firmware (memory zones, hooks, recovery route) is in [`revue-critique-v1-firmware.md`](revue-critique-v1-firmware.md).

## What I should have seen earlier

| # | Miss | Why I missed it | State in V1 |
|---|---|---|---|
| 1 | **Highlights thrown away.** Nikon's curve reaches 98% of white as early as −0.28 EV below sensor saturation (input 3368 out of 4095). The JPEG blows out 2 to 4 times more area than the sensor. | The curves were read in October (`recettes/mesures/courbes-d40.svg`). I sought to copy the rendering of other cameras, without asking what the D40 was throwing away. The curves measured on the X2D, the GR or the X-T4 reproduce their own white handling, not the D40 sensor's headroom. | Fixed: film shoulder on the 5 renderings, white is only reached at full scale. Measured afterwards: 80 to 100% of the remaining white comes from an already saturated sensor. The real lever is therefore exposure, with the −2/3 EV correction that Thomas sets himself. |
| 2 | **Hardware constraints checked too late.** The Chrome and Positive matrices exceeded the range of the chip's register (10 bits + sign, ±1023 at scale 512). | The fitting of the renderings and the firmware code were carried out in parallel, without the register's bound entering the fit. The build check stopped it, and that is a good thing, but too late. | Fixed: constrained fit, bound added to the recipes' format check, simulator clipped to the same bound. |
| 3 | **The recycled Nikon preset was leaking.** Sharpness, saturation (a table of 1,024 values outside the YCbCr matrix), a half-word of unknown role set by the tone correction, the hue. | The choice to "recycle" 5 Nikon slots was right for the menu, but I did not take stock of everything a slot sets in the chip. | Fixed by a second hook: medium-high sharpness, normal saturation, neutral tone and hue settings. Control without the hook: fails. |
| 4 | **The approved mock-up was not respected.** The tabs had stayed as pictograms in Nikon's vertical column. | The README noted it as a "separate workstream", but I did not say so clearly to Thomas when showing him the rendering. | Fixed: the tabs are in words in a banner at the top (step 5, `patchs/pipboy-5-onglets.json`), and the rows are full width. Not done: the summary line at the bottom of the mock-up's screen, for lack of room under the 7 rows. |
| 5 | **Non-clickable links** in my replies. | Paths written from the shell's folder, not from the root. | Automatic check (`.claude/hooks/liens-cliquables.cjs`), which blocks the reply as long as a link is broken. |
| 6 | **The emulator's screen presented as the camera's screen** (seen at the first flash, in October 2026, video `doc-youtube/2026-10_131700.mp4`). On the camera: navy blue background and light column instead of black, sub-screens with rows filled in green (text unreadable), info screen on a light background. | I knew that the emulator only draws the drawing layer and not the info screen's background (`emulateur/README.md`). I never compared an emulator capture with a photo of the real screen, and the tutorial announced "black background, green text". The probes flashed earlier only changed data, never the interface: no ground truth existed. | In progress: how the camera composes the screen (background, transparency), then an emulator calibrated on the video before any correction. |

## Independent review of the firmware, and what was done about it
An agent that had not worked on the code re-read the build, byte by byte and in the disassembly. Its full report is [`revue-critique-v1-firmware.md`](revue-critique-v1-firmware.md). It finds no blocking point. It classes 4 points as "risk" and 5 as "low risk". The 4 risks are dealt with before the final build, the first one in part (see the last sentence of this section):

| Risk raised | What is done | Proof |
|---|---|---|
| The hook read the white balance from a global variable. In burst mode, a photo could pick up the previous one's balance. | The balance is read from the photo's record (+0x4FE), where Nikon already stores it. | The `preglages-v1` scenario crosses two records with different balances. A control built with the old reading fails. |
| The recovery route (Firmware version then update) had never been tested. | New `secours` scenario, from each of the 4 remembered tabs, up to the "Update?" question. | Code 0 on V1, on the fallback and on the old menu. |
| The tab banner diverted two functions called by the update screens. | An airlock hands control back to Nikon's original code on screens 104 to 106. | `secours` passes; a control without the airlock fails. |
| Several outdated firmwares were circulating. | A single final build, with the sha256 noted in the README, with all the scenarios replayed on that exact file, plus a fallback without the banner. | See README, "V1 to flash". |

**Low risks, and what is done about them:**
- "Reset" did not set Program or If too dark back to zero: fixed (see below).
- The matrices go up to 995, against 969 at most for Nikon. The register's bound is 1023.
- A retouch (D-Lighting) might apply the preset a second time. This is a hypothesis; an optional trial is planned in the tutorial.
- The recycled labels are only translated into French.
- Boot on a camera set to Simple menus or My Menu (test 8.4 of the review): played. Simple is the emulator's starting state, from which the `secours` scenario starts. My Menu has its scenario, `mon-menu`: the four tabs are displayed, SHOOTING keeps Nikon's filtered list (without Program or auto ISO, as the code intends), and CONFIG › Menus › Full brings back the full menu. Code 0 on V1 and on the fallback. The tutorial still asks to switch to Full before flashing, the most played case.
- The "?" help of the new entries is in French, displayed in the emulator (`pipboy` scenario: Preset, Program, Auto ISO). Only a camera set to another language is not played: these entries and their help only exist in French (test 8.3).
- Retouches (test 8.6) and extreme matrix values (test 8.7) have not been played in the emulator. The retouches are left to the tutorial's D-Lighting trial. The recipes do not exceed 995, under the bound of 1023.
- Nikon's black and white gives way to HP5.

Also fixed: "Reset" now sets Program and If too dark back to their starting value (`reinitialiser` scenario). One global remains in the hook, the hard-coded matrix path flag. Nikon does not store it anywhere in the record. It only matters if it changes between the computation of a photo and the loading of the chip.

## What remains different from Nikon's behaviour (intended or accepted)
- **Adaptive contrast.** Nikon lowers the contrast by one notch in the brightest scenes, and tightens it at the highest ISOs (`CARTE.md`, "scene class", "ISO class"). The 5 renderings have a single curve, whatever the scene and the ISO. The film shoulder partly compensates for bright scenes. To be examined on the scene D test photos (ISO 1600).
- **Metadata.** The NEF and the JPEG carry the settings actually applied (sharpness, saturation), but the Picture Control name remains that of the recycled Nikon slot. Lightroom does not take it into account by default.
- **Program, If too dark, Auto ISO**: settable and stored, with no effect on exposure as long as processor A is not modified. The tutorial says so plainly.

## What nobody has yet verified (the first trial will tell)
- The real image: the emulator does not render an image. The simulator reproduces the camera's JPEG to about 1.3 ΔE in Ia, but the V1 renderings have never been produced by the chip.
- Writing to flash at power-off and reading it back at boot (persistence of Program).
- Behaviour during a real shot: the hook's functions were called by hand in the emulator, in the order read in the code.
- The real camera's reading of the zones added at the end of the firmware.

## Fragilities of the renderings
- Chrome rests on 13 RAW + JPEG pairs from a single X-T4 session.
- HP5 has no measured target: it comes from the Ilford datasheets, and the reading of the spectrogram is uncertain.
- Tri-X is measured against the Tri-X preset on Thomas's exports (ΔE 1.03), crushed blacks included: that is the profile's character.
- Only 2 D40 NEFs are marked as kept in Lightroom; the contact sheets also use the simulator's validation set.

## Open questions (no effect expected on the first trial)
- **The role of the half-word `0x40010056`**: Nikon sets it from the tone correction. The second hook writes it with the value of the Normal setting, that of an original D40. We still do not know what it controls.
- **The flag `0x83EB3D3C`** (hard-coded matrix path): it is the only global that the hook still reads. `modesScene_reglages` derives it, at every photo, from bit 2 of `0x83CE974C`, a camera setting and not a photo setting. Nikon does not copy it into the record: `FUN_0004793a` copies this block starting from `0x83CE974D`. It can therefore only be wrong if this setting changes in the menus between the shooting and the development of one and the same photo. The risk is negligible, and a fix would touch the code that loads the chip: we leave it as is.
- **`FUN_001437ea`**: another reset by Nikon, whose trigger is not established. It does not set Program and If too dark back to zero. If one day they return to zero without Reset having been chosen, look there.
- **The summary line at the bottom of the screen**, planned by the mock-up, is not done.
