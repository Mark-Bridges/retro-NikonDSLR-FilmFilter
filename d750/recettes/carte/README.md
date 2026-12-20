# D750: the nine Picture Controls on the memory card

To load the nine recipes into a D750 **without a computer or USB**, through the camera's menu. These are exactly the settings loaded into C-1 to C-9 on the author's camera (base, quarter-step adjustments, clarity, name, custom curve to the byte): same precision as over USB.

## Loading

1. Copy the `NIKON` folder of this folder to the root of the card in **slot 1** (the files go in `NIKON/CUSTOMPC/`).
2. Shooting menu › Manage Picture Control › Load/save › **Copy to camera**, choose a file, then a slot C-1 to C-9 (D750 manual, p. 171 to 174).
3. Set the white balance of each rendering (it is not in the Picture Control): the recipe was calculated for it.

| File | Author's slot | Name | Base | White balance |
|---|---|---|---|---|
| `PICCON01.NP2` | C-1 | KODACHROME | Standard | 6,250 K |
| `PICCON02.NP2` | C-2 | CLASSIC CHROME | Standard | 5,600 K |
| `PICCON03.NP2` | C-3 | CLASSIC NEG | Standard | 5,600 K |
| `PICCON04.NP2` | C-4 | POSITIVE | Standard | 5,600 K |
| `PICCON05.NP2` | C-5 | PORTRA 400 | Standard | 5,600 K |
| `PICCON06.NP2` | C-6 | HASSELBLAD | Standard | 5,600 K |
| `PICCON07.NP2` | C-7 | TRI-X | Monochrome | 10,000 K |
| `PICCON08.NP2` | C-8 | HP5+ | Monochrome | 10,000 K |
| `PICCON09.NP2` | C-9 | FP4+ | Monochrome | 10,000 K |

Yes, 10,000 K for black and white too: the balance changes the way colours mix into grey.

## How they are made

[`../../outils/d750_carte.py`](../../outils/d750_carte.py) starts from the blocks read back over USB right after each write into the camera (`sondes/d750/usb/`, list in [`../d750/HISTORIQUE.md`](../d750/HISTORIQUE.md)), writes each file with `picture_control.ecrire_np2(…, courbe=…)` (the camera's curve copied as is), then reads it back and compares it with the block: name, base, settings, 257 curve values. `python3 outils/d750_carte.py --self-test` redoes everything in a temporary folder.

**NP2** format and not NCP: it is the format the D750 looks for on the card (strings `B:\NIKON\CUSTOMPC\`, `PICCON`, `NP2` in its firmware), and NCP keeps neither the quarter steps nor the clarity that these recipes use. The firmware's card loader expects the same 578-byte curve as USB (see [`../../recherche/d750-picture-control-usb.md`](../../recherche/d750-picture-control-usb.md)).

Status: files read back and verified against the camera's blocks; an NP2 written by `picture_control.py` is rendered by NX Studio exactly like the NEF carrying the same settings. Loading an NP2 written here from the card has not yet been tried on a D750: if the camera refuses one, open an issue.

## Other cameras

Nikon cameras that read NP2 (list in the Picture Control Utility 2 help) should accept these files, but the recipes are calculated on the D750's Standard rendering: on another sensor, the colours will no longer be as accurate. Not tried.
