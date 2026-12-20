# Camera image processing since 2006: what is transposable to the D40

Literature research of October 2026. Context and constraints: [`CARTE.md`](../CARTE.md) §7. We change only **data** (18 camera→RGB matrices, 4,096-point 12-bit curves, 21 RGB→YCbCr matrices, an 8-bit correction table, JPEG quantisation tables, scene-mode constants). No 3D LUT, no new code.

Key: **[established]** = cited source or read in the code; **[measured here]** = experiment done during this research; **[probable]** / **[speculative]** = deduction, to be verified on the camera.

Guiding principle (owner's requirement): no arbitrary "pretty colour". Every avenue must rest on a recognised principle (CIE colorimetry, chromatic adaptation, linear working space, appearance model, signal theory) **and** be measurable (ΔE2000, SSIM/butteraugli/SSIMULACRA2, OECF). "Christmas tree effects" (pushed saturation, hues shifted to look "cinematic", strongly contrasted per-channel curves) are explicitly ruled out: see §9.

---

## 0. Three corrections to the starting assumptions

1. **The sensor may not be an ICX493.** The literature found gives the ICX493AQA as an APS-C CCD of 4,610 × 3,080 pixels at 5.12 µm (≈ 14 MP, QHY10 astro camera, [rk.edu.pl](https://rk.edu.pl/astro/kamery-ccd/matryca/icx493aqa/)), which does not match the D40's 3,008 × 2,000. The D70/D50 family is based on the ICX413AQ (6.15 MP, 7.8 µm cell, interline, mechanical shutter required, [DPReview 2002](https://www.dpreview.com/articles/9510183425/sonyicx413), sheet marked "unconfirmed"). No source found names the D40's chip; the pitch of 23.7 mm / 3,008 ≈ 7.9 µm is compatible with the ICX413 family. **To be verified (teardown, or a reference in the firmware strings) before writing "ICX493" in the docs.**
2. **The D40 has no uncompressed NEF**: "Compressed only" (Bill Claff, [photonstophotos](https://www.photonstophotos.net/NikonInfo/NEF_Compression.htm)). The compression is **lossy** (§6).
3. **The "jpegli −35%" gains do not come from the tables** (§1, experiment).

---

## 1. JPEG quantisation tables

### What it is
A baseline JPEG stores two 8×8 tables (luminance, chrominance); the decoder reads the tables from the file. The D40 uses the Annex K example tables (1992), scaled (probably) according to Fine/Normal/Basic (sizes measured on samples: 6 MP Fine 2.43 MB, Normal 1.47 MB, Basic 0.75 MB, [Photography Blog](https://www.photographyblog.com/pages/reviews/reviews_nikon_d40_2.php); the scaling mode in the firmware is **to be read**, CARTE only has the base tables `0xA23C4`/`0xA2404`).

### What has progressed since
- **mozjpeg** offers 6 predefined tables: 0 = Annex K, 1 = flat, 2 = tuned for MS-SSIM (Kodak), 3 = Robidoux/ImageMagick (mozjpeg's default), 4 = tuned for PSNR-HVS-M, 5 = Klein/Silverstein/Carney 1992 ([mozjpeg README](https://source-hub.etos-pro.ru/mozilla/mozjpeg/raw/branch/master/README-mozilla.txt), [libvips](https://www.libvips.org/API/8.17/method.Image.jpegsave.html)). Most of mozjpeg's gain comes from **trellis quantisation** (up to ≈ 15% according to the [libjpeg-turbo](https://libjpeg-turbo.org/About/Mozjpeg) notes) and optimised Huffman: **unusable on the hardware encoder** (fixed block coder, standard Huffman probable).
- **jpegli** (Google, [blog](https://opensource.googleblog.com/2024/04/introducing-jpegli-new-jpeg-coding-library.html)) claims "+35% compression ratio at high quality": human preference study (Cloudinary CID22), compared with libjpeg-turbo and MozJPEG, **bitrate at equal quality not quantified setting by setting**. The ingredients: (a) matrices chosen by optimisation on a mix of psychovisual metrics, (b) per-block **adaptive quantisation** (JPEG XL heuristics), (c) **dead zone / zero-bias** adjusted according to frequency and distance, (d) internal computation at >8 bits. (b), (c) and (d) are **encoder code**; only (a) is data.

### Read in the code (`google/jpegli`, `lib/jpegli/quant.cc`) [established]
- `kBaseQuantMatrixYCbCr` (3 × 64 floats) × `kGlobalScaleYCbCr = 1.7397` × `distance` gives the final table: `q[k] = round(distance × base[k] × 1.7397)`, clamped to 1..255 in baseline.
- The zero-bias values (`kZeroBiasMulYCbCrLQ/HQ`, `kZeroBiasOffsetYCbCrAC`) and `DistanceToScale` (non-linearity beyond distance 1.5) are encoder tuning, not table.
- At distance 1.0 jpegli's Y table is **almost flat** (2 to 11) whereas Annex K at Q90 rises to 24 at high frequencies: jpegli compensates with the dead zone and AQ, not with the table. Its Cb table contains non-monotonic values (up to 195, an isolated 179), designed to work with its thresholds: not to be copied as is.

### Experiment [measured here]
Pillow/libjpeg encoding, 4:2:0, standard Huffman (so exactly what a fixed-table encoder can do), 3 photos halved and cropped to 2,000 × 1,500, Annex K tables (Q 50 to 98) against jpegli tables (distance 3.0 to 0.2), SSIM computed with a 7×7 window, interpolated at equal bitrate (1.0 / 1.9 / 3.2 bpp, roughly Basic / Normal / Fine of the D40):

| Bitrate | Annex K luma SSIM (3 images) | jpegli tables luma SSIM | Annex K chroma SSIM | jpegli chroma SSIM |
|---|---|---|---|---|
| 1.0 bpp | .9748 / .9874 / .9878 | .9761 / .9886 / .9889 | .9714 / .9950 / .9724 | .9668 / .9951 / .9699 |
| 1.9 bpp | .9827 / .9904 / .9912 | .9864 / .9916 / .9916 | .9772 / .9949 / .9796 | .9738 / .9955 / .9771 |
| 3.2 bpp | .9898 / .9909 / .9925 | .9921 / .9938 / .9934 | .9825 / .9950 / .9835 | .9788 / .9953 / .9813 |

Reading: at equal bitrate, jpegli's Y table gains **+0.001 to +0.004 luma SSIM** (small but constant), the chrominance table is **slightly worse** (−0.000 to −0.004). Equivalent in bitrate: of the order of **a few % only**, very far from 35%. Limits of the experiment: 3 images, sources already JPEG (bias), SSIM only (no butteraugli/SSIMULACRA2, not installed), no D40 photos. **Conclusion established by measurement: changing the tables alone, without AQ or dead zone, does not reproduce jpegli.** A more serious test bench is easy: [libjxl/jpegli](https://github.com/google/jpegli) provides `cjpegli` and butteraugli/ssimulacra2 in libjxl.

### Expected gain / what to modify / risk
- **Gain**: luma +0.2 to 0.4% SSIM at equal bitrate, or, at equal quality, a few % of file size. Invisible to the eye in most cases. A **visible** gain exists only by accepting more bytes (a table finer at high frequencies at constant card bitrate).
- **Table**: `0xA23C4` (Y) and `0xA2404` (C). We must first read how Fine/Normal/Basic modify these tables (scale factor? size-based rate control?): if the firmware adjusts the tables to reach a target size, changing the base shifts everything.
- **Risk**: low for compatibility (tables written in the file), but the gain is low: **"maybe"**, after reading the scaling logic. Chrominance subsampling (4:2:0 or 4:2:2): not verified on the D40; if it is 4:2:0, the chroma is already heavily sacrificed and the C table matters less.

---

## 2. Tone curves and "film rendering": what has changed since 2006

### What has progressed [established]
- **Separate scene and display**: processing in "scene-referred" linear RGB, then shaping towards the display by a sigmoid function; S-curve with a **soft shoulder** (roll-off) rather than a hard knee.
- **Filmic** (Blender, 2018), **filmic RGB** of darktable/Ansel (A. Pierre), **sigmoid** (darktable 4.8), **AgX** (T. Sobotka, Blender 4); **ACES RRT/ODT** (cinema, 2014+).
- **Problem of per-channel curves**: applying the same curve to R, G, B twists hues ("notorious six") and saturates near white; ACES is judged "surprisingly bad" on this by a Blender developer (forum), AgX deliberately desaturates towards white ([Blender discussion](https://devtalk.blender.org/t/blender-support-for-aces-academy-color-encoding-system/13972/209), [CG Cookie](https://cgcookie.com/comments/388687/replies/new), second-hand sources). Camera JPEGs are reputed to do **per-channel** processing (hue twist, [pixls.us](https://discuss.pixls.us/t/exposure-tone-curves-profiles-per-brand-or-camera/23367/40)); the same discussion notes that matching Fuji rendering goes through colour LUTs, not through the curve alone.

### What the D40 allows exactly
The D40's tone table is a **1D function applied per channel** (4,096 12-bit entries, linear input probable). It is therefore **exactly** the "per-channel" case: anything that is a scalar function of the linear intensity is reproducible identically, without sampling error (one entry per 12-bit level). What depends on the three channels simultaneously is not.

### Expected gain
- Soft shoulder: **recovery of detail and transition in the top 1.5 to 2 EV** instead of a hard clipping or a brutal knee. Measurable: OECF slope above 80% of white, number of distinct 8-bit codes in the highlights, absence of a plateau before clipping.
- The D40 has ≈ 11 EV of sensor range ([apotelyt/DxO](https://apotelyt.com/camera-specs/nikon-d40-sensor-dr), secondary): the current rendering places middle grey (≈ 3 to 3.5 EV of headroom according to CARTE) low; there is room for a longer shoulder without crushing the midtones.
- Reference mathematical checks: C1 continuity (slope and value) at the latitude/shoulder junction; positive derivative everywhere; slope at middle grey fixed (reference contrast).

### Modification
Replace the curves of a group (already planned, `courbes.py patch`). No new capability. **Risk: low** (the patch is a data replacement + the encoding decoder is verified to the byte).

### Pitfalls (rigour)
- **Hues**: if the curve is steeper in the shadows/midtones than at white, the apparent saturation (ratio of max/min channels) changes in both shadows and highlights; with a per-channel curve an orange tone can turn towards yellow approaching white (hue skew). Mitigation: **not very steep** soft shoulder, saturation compensated by the YCbCr matrix (see §3).
- **Surround**: a colorimetric "1:1" rendering looks flat in screen/paper viewing; the eye compensates poorly for a bright surface relative to a dark environment (Hunt and Bartleson-Breneman effects, [Colorfront glossary](https://engine.colorfront.cloud/glossary-of-terms), [Broadcast Bridge](https://thebroadcastbridge.com/content/entry/15535/is-gamma-still-needed-part-3)). The gain of a "good" rendering is therefore not "less contrast" but a **chosen** contrast (system γ ≈ 1.1 to 1.3 for a screen): to be justified by measurement, not by taste.
- **Measuring the gain**: OECF (ISO 14524) with a photographed step wedge; 24-patch Lab; L* curve against exposure; comparison with a target (for example a parametrised filmic curve) by the L2 error on L*, and residual ΔE2000 on saturated patches to show the absence of hue drift.

---

## 3. Colour matrices and saturation

### What has progressed [established]
- **Dual-illuminant DNG/DCP profile**: two matrices (one for StdA ≈ 2856 K, one for D65), interpolated according to the estimated colour temperature ([pixls.us discussion](https://discuss.pixls.us/t/are-custom-color-matrices-still-relevant/35071); Adobe DNG spec). The D40 already does a **discrete** version: 18 matrices chosen by colour mode and by light type.
- **Measurement on a 24-patch ColorChecker** and optimisation: a matrix-only profile in practice reaches a mean ΔE2000 around 3 on the chart ([pixls.us](https://discuss.pixls.us/t/how-do-i-use-dcamprof-to-color-match-to-the-color-target-values/42788/8)); a LUT does better on the chart but not "exact", and the best is to use the sensor's **spectral sensitivities** rather than a chart ([DCamProf](https://rawtherapee.com/mirror/dcamprof/dcamprof-old-news.html)).
- **Chromatic adaptation**: Bradford (ICC) or CAT16 (CIECAM16) to bring the shooting illuminant back to the D65 (sRGB) or D50 (Adobe RGB/ICC) white point. darktable uses CAT16 by default ([channelmixerrgb.c](https://github.com/darktable-org/darktable/blob/master/src/iop/channelmixerrgb.c)).
- **Advanced regression**: polynomial corrections (Cheung 2004), **root-polynomial** (Finlayson 2015, exposure-invariant) in `colour.matrix_colour_correction` ([colour-science](https://colour.readthedocs.io/en/latest/generated/colour.characterisation.matrix_colour_correction_Finlayson2015.html)). These higher orders are **non-linear** so not applicable to the D40 (3×3 matrix only).

### Existing reference matrix [established for the value, probable for the reading]
LibRaw, `src/tables/colordata.cpp`: **Nikon D40** `{ 6992,-1668,-806,-8138,15748,2543,-874,850,7897 }` (÷10,000, XYZ→camera matrix of DNG type for a probable D65 illuminant, from Adobe's DNG Converter via dcraw). Converted to camera→sRGB (D65, white → (1,1,1)): rows (1.6347 −0.5944 −0.0404 / −0.0097 1.3014 −0.2917 / 0.0076 −0.2194 1.2118), sum of rows = 1. **Control values**: compare with the firmware's "daylight" matrix (mode IIIa `g+4` or `g+0`, §7 CARTE) to find out whether the Nikon matrices are already colorimetric or stylised. Not verified here (the WB/matrix order in the D40 is not established).

### What does not work
- **Saturation depending on luminance, hue or saturation** (DCamProf's 2.5D LUT, DCP's HueSatMap): non-linear → **impossible** without code. The 21 RGB→YCbCr matrices offer only a global saturation per contrast level.
- Appearance models (CIECAM02/16): non-linear.

### What we can do
1. **Re-fit the matrices**: for each useful illuminant (daylight ≈ D55 to D65, shade, cloudy, tungsten, fluorescent), photograph a ColorChecker chart + a neutral; read the linear RAW values (`dcraw -D -4 -T`, NEF → linear, excluding the curve); solve the 3×3 matrix that minimises **ΔE2000** (not RGB least squares) with the constraint "rows summing to 1" (neutral preservation, hence no white-balance drift); add the CAT towards D65. Check that negative/out-of-gamut values stay bounded.
2. **Exact colorimetric** matrix (sRGB) = basis of comparison (see §4).
3. Saturation: use the 21 YCbCr matrices only for a **uniform and justified** factor (for example compensation of the shoulder's desaturation, or +/− Chroma through the C* ΔE measurement).

### Expected gain / risk
- Gain: a mean ΔE2000 on ColorChecker close to 2–3 against an unknown value for the Nikon matrices (which are deliberately stylised: to be measured first; **if they are already close, the gain is nil** and the owner is right not to break everything).
- Risk: medium (skin colour). Safeguard: keep a maximum ΔE2000 on skin (patches 1–2) ≤ that of the original.

---

## 4. "Linear profile" option (point 3 of the request)

### Real interest
A "neutral" JPEG (exact colorimetry, standard OETF, no added saturation or contrast, minimal sharpening and noise reduction) serves as a **retouching base** and a **measurement bench**: we isolate what each setting does. It is also the only state where ΔE2000 against the chart has an unambiguous meaning. For a photographer who develops the NEF, the interest is limited (the NEF remains the real base); for direct JPEG, the result is **deliberately dull** (see "surround", §2), so it is not a mode to keep for everyday shooting.

### Pitfalls [established, computed here]
An 8-bit JPEG **must not be linear**. Number of codes available per 1 EV band below white (exact computation):

| Band | 8-bit sRGB codes | 8-bit linear codes |
|---|---|---|
| 0 to −1 EV | 68 | 128 |
| −1 to −2 | 51 | 64 |
| −2 to −3 | 37 | 32 |
| −3 to −4 | 29 | 16 |
| −4 to −5 | 21 | 8 |
| −5 to −6 | 16 | 4 |
| −6 to −7 | 12 | 2 |
| −7 to −8 | 9 | 1 |
| −8 to −9 | 6 | 0 |

In 8-bit linear, code 1 is worth −8 EV, and the lightness step is **3.5 ΔL\*** at Y = 0.002 (visible, blatant posterisation) against 0.27 ΔL\* in sRGB. Hence: **no 8-bit linear**. The correct "neutral" is the **sRGB transfer curve** (IEC 61966-2-1: linear segment of slope 12.92 up to 0.0031308, then 1.055·x^(1/2.4)−0.055); it gives ≈ 12 EV of range over 8 bits with a step ≤ 0.5 ΔL\* down to −7 EV.

A **log** encoding gives a constant number of codes per EV (≈ 25 if 10 EV are coded over 255): good for pushing the shadows in retouching, but (a) any ordinary decoder displays it very flat, (b) 25 codes/EV in the midtones is **fewer** than sRGB (≈ 50 to 70), hence more posterisation in sky gradients. For an 8-bit JPEG, **exact sRGB is the best compromise**; a log is useful only with a 16-bit retouching pipeline that knows how to decode it, which is not the case for an ordinary JPEG.

### How to obtain it in the D40's tables [probable, to be verified]
1. **Curve**: fill the 4,096-entry tone table with `y = 4095·OETF_sRGB(x/4095)`, assuming (a) linear input (CARTE, probable) and (b) no later gamma. **To be absolutely verified**: the role of the hardware square-root/square tables (`0xC860C`/`0xC660C`) is a hypothesis; if a square root follows the curve, the output will be too bright. Test: photograph a step wedge, read the OECF.
   - Reference from CARTE: Normal gives 124/255 at 1/8 of the scale, whereas the sRGB OETF gives 98/255 (0.3849). The factory curve is therefore **brighter by ≈ 26 codes in the mid-low tones** (exposure gain and/or S). Does "white" (value 4095) correspond to sensor saturation or to a headroom gain (WB)? To be measured before setting the neutral curve.
2. **Camera→RGB matrix**: colorimetric, §3, with CAT towards D65, one per light type, rows summing to 1.
3. **RGB→YCbCr**: choose (or add) the matrix whose coefficients equal exact JFIF/BT.601 (0.299 / 0.587 / 0.114; Cb, Cr = 0.564·(B−Y), 0.713·(R−Y)). Check by reading the 21 matrices which are standard (the "Normal" matrix for level 3 of the group is the candidate).
4. **8-bit correction table** (`0x33692E`, column `+0x6AE`): must be **zero** (or neutral) for the column used. Role still hypothetical (D-Lighting? ISO?).
5. **Sharpening, noise reduction, aberration correction**: not controllable by data; use "Custom" with sharpening 0; long-exposure/high-ISO noise reduction remains active.
6. **Colour mode**: sRGB (Ia or IIIa); do not use II (AdobeRGB) for a "neutral" profile unless the output is tagged as Adobe RGB.

### Measurement
ΔE2000 per ColorChecker patch, OECF curve against sRGB (maximum deviation in codes), relative C* saturation of the saturated patches against the target, grey uniformity (a\*, b\* of the 6 neutral patches < 1).

---

## 4 bis. Noise, sharpening: what is feasible without code

[Speculative on the firmware, established on the physics.]
- **No sharpening or noise-reduction table is known** in CARTE: only **constants** per scene mode (sharpening "Auto/Low/Normal/Medium high/High", contrast, saturation, hue). We can change **which** of the steps is chosen per mode, not the filtering kernel.
- A tone curve that is steeper in the shadows **amplifies noise** as much as signal (ratio unchanged) but makes it more visible; a curve that is flatter in the shadows hides noise **while losing** detail. It is a trade-off readable on the OECF and on the measured SNR (ISO 15739), not a gain.
- Read noise: the D40X was estimated at 18 e⁻ read noise at ISO 100 and 9 e⁻ at ISO 800 (forum post, unverified, [dpreview](https://www.dpreview.com/forums/post/25893129)); for the D50, 13.4 e⁻ at ISO 200 and ≈ 30,500 e⁻ saturation ([Clarkvision](https://clarkvision.com/articles/evaluation-nikon-d50)): the closest data to the D40, not to be attributed to the D40 without measurement.
- **Conclusion**: promising "less noise" or "more sharpness" through the tables would be a false promise. A single real lever: choose a lower sharpening step by default (fewer halos) and leave the NEF for fine work.

---

## 5. CCD sensor rendering and the "CCD look"

- **Established (general physics)**: blooming is a charge overflow towards neighbouring pixels; interline CCDs have vertical overflow drains that trade sensitivity for immunity ([patents, e.g. US7808538](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/7808538)). The ICX413AQ is an interline "frame readout" requiring a mechanical shutter ([DPReview](https://www.dpreview.com/articles/9510183425/sonyicx413)). Smear (vertical streak below a point source) is typical of interline CCDs; its importance on the D40 is **not measured here**.
- **Established (measurements)**: the D40 is quoted at ≈ 11.0 EV (DxO via apotelyt, secondary); base ISO 200; read-noise values for the D40 itself were not found (see §4 bis).
- **The "CCD look" is mostly a processing look**: discussions converge on colour profile, white balance and camera processing more than on the sensor ([MPB](https://www.mpb.com/en-ie/content/kit-guides/learn-differences-between-ccd-and-cmos-sensors), [dpreview](https://www.dpreview.com/forums/post/53985689), [Photrio](https://www.photrio.com/forum/threads/ccd-vs-cmos.202674/page-2): opinions, not measurements). The 2006 CCD's colour filters (narrower, more saturated spectral responses) are the only credible **physical** difference on colour, but undocumented for this sensor.
- **Practical consequence**: to recover this rendering, measure the effective spectral response (camera→XYZ matrix) and the factory curve, **do not invent** a "warm" hue drift. The 18 original Nikon matrices **are** the rendering. Replacing them with neutral matrices will remove what users call the "look". A matter of taste: to be tested side by side beforehand.

---

## 6. NEF: lossy compression and lossless NEF

### Established
- D40/D40X/D70: **compressed-only** NEF, encoding table of **683 values**, first missing value 216 (Bill Claff, [photonstophotos](https://www.photonstophotos.net/NikonInfo/NEF_Compression.htm)). The first step is **lossy**, the second (Huffman on the differences) lossless; the table follows "CIE Lightness" (less precision in the highlights). The table is **stored in the file** (MakerNote tags `0x8c` and `0x96`, [libopenraw](https://libopenraw.pages.freedesktop.org/formats/nef)). dcraw decodes it (`nikon_compressed_load_raw`); Majid speaks of "12 bits reduced to ≈ 9.4 bits of resolution" ([blog.majid.info](https://blog.majid.info/is-the-nikon-d70-nef-raw-format-truly-lossless/)).
- Visual tests: no visible difference on screen or at 100% crop, size ≈ half (16 → 8 MB on the D200, [regex.info](https://regex.info/blog/photo-tech/nef-compression)); the effect appears only with a strong highlight lift (possible posterisation, Claff).
- More recent cameras (Z50, etc.) offer "Lossless", which skips the table step (Claff).

### Estimate (speculative, order of magnitude)
Between 216 and 4,095 there remain 467 steps for 3,879 levels: mean step ≈ 8 DN, surely higher at the highest levels. Photon noise at 3,000 DN with 7.45 e⁻/DN (D50, [Clarkvision](https://clarkvision.com/articles/evaluation-nikon-d50)): σ ≈ √(3000 × 7.45)/7.45 ≈ 20 DN, quantisation noise ≈ step/√12 ≈ 2 to 4 DN. **Quantisation ≪ noise**: that is why it is "visually lossless". The D40 is no more sensitive to the highlights than that.

### Lossless NEF: feasible?
- **Finer table**: the 683-value table is firmware-side data (position unknown, to be found: write/read tag `0x8c`). Lengthening it requires the Huffman coder to accept larger differences; the dcraw decoder chooses the Huffman tree according to version bytes and decodes with the file's table. Feasible **only if** the coder reads the table from RAM without a fixed width. **Speculative, not to be promised.**
- **Uncompressed NEF**: a new write path (code), hence outside the "data" scope.
- **Real interest**: low (quantisation ≪ noise except in the extreme case of highlight lifting), **unless** the owner systematically does large shadow/highlight lifts (rare at 12 bits, ISO ≥ 200).

---

## 7. Digging through the Ansel and darktable code (point 2 of the request)

Repositories cloned (October 2026): `darktable-org/darktable` (ff93cf6) and `aurelienpierreeng/ansel` (2fadf8a), plus `LibRaw/LibRaw`, `google/jpegli`, `libjxl/libjxl`. RawTherapee (`rtengine/dcp.cc`), DCamProf (Lumariver), OpenCV `ccm` (opencv_contrib `mcc`) and colour-science: documentation consulted, **code not read** here.

### Map of modules and reduction verdict
Criterion: "reducible" = equivalent to (3×3 camera→RGB matrix) → (per-channel 1D curve) → (3×3 RGB→YCbCr matrix), with the D40 constraint that the curve is **linear on input, encoded on output**, and that the second matrix acts **after** the curve.

| Module / file | Key functions | Reducible? | Why |
|---|---|---|---|
| `src/iop/colorin.c` (darktable and Ansel) | `_process_cmatrix_bm`, `_cmatrix_fastpath_simple` | **Yes** | "Matrix" input profile = 3×3 camera→XYZ→working space, precomputable (`cmatrix`/`nmatrix`/`lmatrix`). |
| `src/iop/channelmixerrgb.c` ("color calibration") | `make_RGB_to_CAT16_LMS`, `CAT16_adapt_D50`, `DT_ADAPTATION_CAT16/BRADFORD`, `illuminant_to_XYZ` | **Yes** (in matrix mode) | The CAT is linear in LMS: CAT + camera matrix = 1 3×3 matrix per illuminant. The "detected illuminant", "spectral", "continuous CCT" modes only hold through discretisation (the D40's 18 slots). The module's gamut/chroma controls are non-linear. |
| `src/iop/filmicrgb.c` (darktable and Ansel) | `log_tonemapping_v2`, `filmic_spline` (poly/rational, toe/latitude/shoulder), `filmic_split_v4` (**per channel**), `RGB_tone_mapping_v4` | **Yes, "RGB, none" mode** | `log_tonemapping_v2` + `filmic_spline` + `output_power` = a scalar function of x: can be tabulated in 4,096 12-bit entries without loss. |
| same | `norm_tone_mapping_v4`, `filmic_chroma_v4/v5`, `get_pixel_norm`, RGB ratios | **No** | The curve is applied to a **norm** (max RGB, power, luminance), then the RGB ratios are multiplied back: depends on the 3 channels. |
| same | `RGB_to_Ych`, `filmic_desaturate_v4`, `gamut_check_RGB`, `gamut_mapping` (Kirk/Filmlight Yrg space, LMS 2006) | **No** | Non-linear desaturation and gamut correction, per pixel. |
| same | `reconstruct_highlights`, `wavelets_reconstruct_ratios` | **No** | Spatial wavelet filtering. |
| `src/iop/sigmoid.c` (darktable) | `_generalized_loglogistic_sigmoid`, `_compute_curve`, `process_loglogistic_per_channel` | **Yes if `preserve hue` = 0 and insets/rotations = 0** | Closed form with 6 parameters (contrast, skew, target black/white…): 1D. The **attenuation/rotation of the primaries** (`_calculate_adjusted_primaries`) gives a matrix **before** the curve: foldable into the camera matrix. The "purity recovery" is a matrix **after** the curve **in display-linear**: not exactly foldable into the YCbCr matrix, which acts after an encoding (approximation to be controlled). |
| same | `_preserve_hue_and_energy`, `_pixel_channel_order`, `RGB ratio` mode | **No** | Per-pixel sorting of min/mid/max channels: multichannel non-linear. |
| `src/iop/agx.c` (darktable only; **absent from Ansel**) | `_apply_log_encoding`, `_apply_curve` (toe/shoulder, `_scaled_sigmoid`), `_agx_tone_mapping`, `_agx_look`, `_calculate_auto_gamma` | **Partly** | Log + sigmoid + per-channel `pow(gamma)` = 1D tabulable; `inset` (3 coefficients default 0.2946 / 0.2586 / 0.1464) = matrix before curve, foldable. `_agx_look` (slope/lift/power + `luma + sat·(c − luma)`): saturation is **a 3×3 in the encoded domain**, hence **equivalent to the D40's 21 YCbCr matrices** (up to the choice of luminance weights). `outset` (`rendering_to_pipe`) is applied **after** linearisation (`powf(.., gamma)`): not exactly foldable. `restore_hue` (HSV): no. |
| `src/iop/basecurve.c` | Nikon/Canon curve tables **taken from camera JPEGs**, "preserve colors" mode | **Yes** (per channel) | Same idea as the factory curve. To be used as a **control** (measured factory curves of cameras). |
| `src/iop/colorbalancergb.c`, `toneequal.c`, `exposure.c` | saturation/chroma in Ych, guided mask, exposure | **No** (colorbalance), **Yes** (exposure = gain, absorbed by the curve) | `toneequal` is spatial. |

### What Ansel brings in addition
Ansel (fork) contains neither sigmoid nor AgX (verified by grep); its `filmicrgb.c` (5,860 lines) contains the same functions `filmic_desaturate_v1/v2`, `filmic_split`, `filmic_chroma` (filmic version not verified). No code gain over darktable for our use; A. Pierre's documentation (scene-referred) is the conceptual reference (working in linear, contrast applied in log space, anchoring on 18.45% grey).

### Conclusion of the dig
Everything that is "per-channel curve + precomputed matrices" is transposable. Everything that **evaluates a norm, sorts channels, goes through Ych/HSV, filters spatially or corrects the gamut** is not. The transposable subset corresponds to: **filmic RGB "RGB" mode**, **per-channel sigmoid without hue preservation**, **AgX without outset or hue restoration**, **colour calibration as matrix**, **colorin matrix**.

---

## 8. Other useful GitHub projects

- **LibRaw** (`src/tables/colordata.cpp`): D40 matrix above; no dual-illuminant profile for the D40.
- **google/jpegli** (`lib/jpegli/quant.cc`): tables and factors read (§1).
- **libjxl**: butteraugli, SSIMULACRA2 for perceptual measurement (to be built to measure the gain of the tables).
- **RawTherapee / DCamProf** ([doc](https://rawtherapee.com/mirror/dcamprof/dcamprof-old-news.html)): making DCPs from a chart, "neutral" tone-reproduction operator, gamut compression before LUT (`-k`). The D40 cannot follow the LUT, but **the matrix part** of a DCamProf profile can serve as a D40 matrix.
- **colour-science**: regressions (Cheung 2004, Finlayson 2015), ΔE2000, CAT16/Bradford, OETF curves: computation and measurement tool.
- **OpenCV `ccm`** (`cv::ccm::ColorCorrectionModel`, contrib `mcc`): automatic ColorChecker chart detection and matrix fitting in linear spaces: useful to automate the measurement step (not tested here).

---

## 9. Myths and false good ideas

1. **"The D40 would produce better colours with a film 3D LUT"**: the pipeline has no 3D LUT; imitating a LUT with a per-channel curve + matrices creates **hue drifts** (hue skew), the opposite of a rigorous rendering.
2. **"Christmas tree effect"**: stronger global saturation, blues/greens shifted "to make it pop": no colorimetric principle, rejected. Any saturation change must be justified by a measured target (ΔE2000, C\*).
3. **"jpegli = −35% file size with our tables"**: false without AQ and dead zone (§1: measurement).
4. **"A lossless NEF will change the image"**: at 12 bits with photon noise, the quantisation of the 683 table is ≪ noise (§6).
5. **"The CCD look comes from the sensor"**: mostly from processing; opinions (forums) diverge, no study found.
6. **"Linear JPEG = neutral = better to retouch"**: in 8 bits, shadow posterisation (3.5 ΔL\* per code at Y = 0.002). Use sRGB (§4).
7. **"ACES/AgX would improve the JPEG"**: the gain is in holding coloured highlights (scene-referred HDR 16–20 EV). The D40 has ≈ 11 EV and an 8-bit JPEG: the soft shoulder is enough, a full AgX (inset/outset) is not reducible.
8. **"Changing sharpening/noise through the tables"**: no known data (§4 bis).
9. **"Expose to the right"**: unrelated to the firmware; do not confuse it with a rendering.
10. **"Measuring on a single grey patch"**: insufficient; we need the 24-patch chart and a wedge.

---

## 10. Final ranking

### To do
1. **Measurement bench (ISO 14524 wedge + ColorChecker + linear RAW reading)**: everything else depends on it; tell the truth about the curve's input, the role of the square-root/square tables and the real matrix. No risk for the camera.
2. **"Exact sRGB" neutral profile** (OETF curve + colorimetric CAT-D65 matrices + JFIF YCbCr): measurement reference and retouching base, done without code, verifiable (ΔE2000, OECF).
3. **Soft shoulder with a reasonable slope in the curves** (data replacement, per-channel sigmoid/filmic shape, C1 continuity): visible gain on the highlights, low risk, verified to the byte.
4. **ΔE2000 re-fit of the matrices** for the 2 or 3 most used illuminants, with rows summing to 1: clear colorimetric principle; only after measuring the existing ones (if Nikon is already close, do not touch).

### Maybe
1. **Y quantisation table inspired by jpegli** (keep the Annex K chroma): +0.001 to 0.004 luma SSIM at equal bitrate, measured on 3 images; worth a test on real D40 images with butteraugli, after reading the Fine/Normal/Basic logic.
2. **AgX "inset" pre-matrix folded into the camera matrix**: slightly desaturates out-of-gamut colours before the curve; uncertain benefit on an 8-bit JPEG, to be compared by ΔE on saturated patches.
3. **YCbCr matrices for a justified saturation factor** (shoulder compensation): measurable, but to be used sparingly.
4. **Finer NEF table (683 → more)**: only if we find the table in the firmware and the coder follows; invisible gain otherwise.

### To avoid
1. **"Film rendering" by imitating a 3D LUT** (Fuji, Kodak): impossible to do properly, hue drift guaranteed.
2. **Linear or log 8-bit JPEG as an output mode**: shadow posterisation (computation §4) or flat, unreadable rendering outside a dedicated pipeline.
3. **Changing sharpening/noise "by guesswork"**: no known data, false promise.
4. **Claiming the gain of jpegli, full AgX, ACES or 10 bits**: encoder code or non-linear, out of scope.
5. **Touching the 18 matrices without prior measurement**, or fixing the "CCD look" by intuition.

---

## Main sources

- jpegli: [Google blog](https://opensource.googleblog.com/2024/04/introducing-jpegli-new-jpeg-coding-library.html), [`google/jpegli` quant.cc](https://github.com/google/jpegli/blob/main/lib/jpegli/quant.cc)
- mozjpeg: [README](https://source-hub.etos-pro.ru/mozilla/mozjpeg/raw/branch/master/README-mozilla.txt), [libjpeg-turbo / mozjpeg](https://libjpeg-turbo.org/About/Mozjpeg), [libvips](https://www.libvips.org/API/8.17/method.Image.jpegsave.html)
- NEF: [Claff](https://www.photonstophotos.net/NikonInfo/NEF_Compression.htm), [Majid](https://blog.majid.info/is-the-nikon-d70-nef-raw-format-truly-lossless/), [regex.info](https://regex.info/blog/photo-tech/nef-compression), [libopenraw](https://libopenraw.pages.freedesktop.org/formats/nef)
- Sensor: [DPReview ICX413](https://www.dpreview.com/articles/9510183425/sonyicx413), [ICX493 (rk.edu.pl)](https://rk.edu.pl/astro/kamery-ccd/matryca/icx493aqa/), [Clarkvision D50](https://clarkvision.com/articles/evaluation-nikon-d50), [apotelyt D40](https://apotelyt.com/camera-specs/nikon-d40-sensor-dr)
- CCD rendering: [DPReview CCD vs CMOS](https://www.dpreview.com/forums/post/53985689), [Photrio](https://www.photrio.com/forum/threads/ccd-vs-cmos.202674/page-2), [MPB](https://www.mpb.com/en-ie/content/kit-guides/learn-differences-between-ccd-and-cmos-sensors)
- Tone: [Blender ACES/AgX discussion](https://devtalk.blender.org/t/blender-support-for-aces-academy-color-encoding-system/13972/209), [pixls.us tone curves](https://discuss.pixls.us/t/exposure-tone-curves-profiles-per-brand-or-camera/23367/40), [Broadcast Bridge, surround](https://thebroadcastbridge.com/content/entry/15535/is-gamma-still-needed-part-3), [Colorfront glossary](https://engine.colorfront.cloud/glossary-of-terms)
- Colour: [pixls.us matrices](https://discuss.pixls.us/t/are-custom-color-matrices-still-relevant/35071), [DCamProf](https://rawtherapee.com/mirror/dcamprof/dcamprof-old-news.html), [colour-science](https://colour.readthedocs.io/en/latest/generated/colour.characterisation.matrix_colour_correction_Finlayson2015.html), [LibRaw colordata](https://github.com/LibRaw/LibRaw/blob/master/src/tables/colordata.cpp)
- Code: [darktable](https://github.com/darktable-org/darktable) (`src/iop/{filmicrgb,sigmoid,agx,channelmixerrgb,colorin,basecurve}.c`), [Ansel](https://github.com/aurelienpierreeng/ansel)

**Not verified in this research**: exact identity of the D40's CCD; position of the firmware's NEF/1D tables; scaling of the quantisation tables by Fine/Normal/Basic; the D40's chroma subsampling; exact WB → matrix order; role of the square-root/square tables; code of RawTherapee, OpenCV ccm, colour-science (docs read only).
