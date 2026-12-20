# 645D: firmware 1.33 reading tools

Read-only, off the camera: nothing is ever sent back to the 645D. Results in [`../recherche/645d-firmware-usb.md`](../recherche/645d-firmware-usb.md).

Everything can be redone from the official file `fwdc207b.bin` (Ricoh Imaging, version 1.33), to be downloaded from Ricoh. The decoded firmware, the Ghidra project and the tool outputs go in a working folder designated by `P645_CHANTIER`: they are derivatives of Ricoh's code.

| File | Role |
|---|---|
| `pfw_deobf.py` | undoes the XOR scrambling of the update file: `python3 -I pfw_deobf.py fwdc207b.bin dec.bin be 0x100 0x1000080`. Python rewrite of the "deobfuscate" step of [pfwtool](https://github.com/twang2218/pentax-firmware-tool): **GPL-2.0** ([`COPYING`](COPYING)) |
| `base.py`, `str_range.py`, `find_ptp.py`, `xref.py`, `xref2.py`, `imm.py`, `callargs.py` | locating: memory base `0x10000000`, text ranges, PTP operation table, cross-references, immediate constants, call arguments |
| `frmini.py`, `proptable.py` | small Fujitsu FR interpreter (subset) and the table of 52 PTP properties it yields (type, access, range) |
| `scan_mono.py`, `scan_triplets.py` | search for Monochrome mixing matrices or weight triplets (none found: the weights were measured on the camera) |
| `P645Listing.java`, `P645Decomp.java`, `liste.sh`, `deco.sh` | command-line Ghidra 12.2, FR60 module, without auto-analysis: listing or decompilation of an address range (`P645_CHANTIER=… ./deco.sh sortie.c 0x10615238`) |

Known trap: Ghidra's FR60 module sign-extends `ADDN2 #i4` badly (the bytes `a1 4c` are −12, not +12); check any negative stack offset by hand.
