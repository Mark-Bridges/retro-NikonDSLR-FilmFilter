# HP5 Plus (and Tri-X 400): film data, grain, and what the D750 can imitate through settings

Research from October 2026 for Thomas's "production" D750 (firmware intact). Extends perspectives-d200-xt4-d750.md §3.2 and §3.3, which is not modified here.

Status conventions:
- **verified**: read in a source cited at the end of the section;
- **hypothesis**: deduction, indirect reading or unconfirmed value;
- **calculation**: figure produced for this report from verified sources and from hypotheses named alongside it; it is a quantified hypothesis, not a measurement.

The calculations were done in the session's throwaway folder (scripts `filtre_bleu.py`, `filtre_pre.py`, `grain_vs_bruit.py`, not kept); the method is described each time so that they can be redone.

## Verdicts by aspect

| Aspect | Reachable through settings, and how | Quantified gap | Out of reach without firmware | Status |
|---|---|---|---|---|
| Spectral sensitivity, "purchased preset" Tri-X target | Monochrome without filter, fixed white balance (WB) 8,000 to 10,000 K (§3.3) | median ΔL\* 1.3 (§3.3) | nothing important | verified (calculation of §3.3) |
| Spectral sensitivity, Kodak Tri-X datasheet target | same setting (WB 10,000 K); an 80A filter with white measured through it (PRE) adds almost nothing | 5.3 (§3.3); 80A + PRE: 4.9 to 5.1 (−1.8 EV) | the rest of the gap | calculation (substitute Nikon sensors) |
| Spectral sensitivity, Ilford HP5 datasheet target | setting alone: WB 10,000 K, 0.13 of blue (§3.3). **New**: blue conversion filter + PRE white measured through it | setting alone: 7.9; 80A + PRE: 7.2 to 7.4 (−1.8 EV); 80A + 80B + PRE: 5.3 to 5.7 (−3.3 EV); filter without PRE: no gain | the datasheet's blue (0.67) | calculation, to be checked on the camera |
| Film curve then print | 20-point custom curve on a Monochrome base, Active D-Lighting off, contrast and brightness at 0 | D40: median ΔE 1.0 to 1.6 with fitted curve; D750: 1.9 with a common curve (§3.2) | local effects of development; 8-bit JPEG | verified (capability); fidelity: hypothesis |
| Grain: amount | high ISO, ISO noise reduction off | at Hi 2 (ISO 51,200), "visible" noise (low frequency) 1.9 to 2.6 times weaker than HP5 pushed to 1,600; parity around ISO 280,000 to 500,000 | the amount, especially at moderate ISO | calculation |
| Grain: distribution by tone | none | at equal grain at mid-grey, noise 3.8 to 6.5 times too strong at −3 EV, 3 to 5 times too weak at +3 and +4 EV | everything | calculation (on published measurements) |
| Grain: texture and distribution | partial: size L, noise reduction off | film clumps 13 to 25 µm, i.e. 2 to 4 D750 pixels; film skewness that changes sign with density, absent from sensor noise | clumps, skewness | verified (measurements); comparison: hypothesis |
| Sharpness, edge effects | sharpening and clarity, to be calibrated on a chart | Tri-X (D-76) MTF 110 to 115% around 5 to 10 cycles/mm | edge effect that follows local density | verified (datasheet); imitation: hypothesis |
| Halation | nothing in the camera | not quantified by the datasheets; HP5 120 and sheet film have an anti-halation backing | everything | verified (absences) |
| Vignetting | Vignette control off: only the lens's remains | to be measured | nothing | verified (manual); equivalence to film: hypothesis |

**Re-read of October 2026 (D750 session)**: sources checked (grainifier repository and profile `hp5-plus-ei1600.json`: σ_D 0.048 at base fog, consistent; DOIs of Zenodo, Zhang 2023, Lesné 2025 and Bartleson 1985: resolved). Two corrections:
- **U1 and U2** (verified by Thomas in October 2026): U2 is Thomas's RAW + JPEG portrait mode (it will receive the Portra), U1 his black and white (it will receive Tri-X v2). The table of §5.6, which put Tri-X in U1 and HP5 in U2, is corrected: HP5 has no U mode, hence no white balance or PRE white of its own, unless it is put in U2 in place of Tri-X.
- **Grain in the shadows (§3.5)**: the calculation takes a constant negative slope. But around −3 EV, the negative is in its toe (D ≈ 0.3), where the slope drops: referred to the scene, the film's grain is stronger there than the "Film" column says. The D750's excess noise at −3 EV (3.8 to 6.5 times) is therefore overestimated; the direction remains (too much in the shadows, not enough in the highlights, where the negative is on its straight part). The cross-check using Tri-X's RMS 17 goes through Selwyn's law down to the 6 µm pixel, smaller than the grain clumps: it overestimates the grain per pixel, hence its "ISO 600,000". The equivalent ISOs are an order of magnitude; the manual's grain series (`tutos/d750-profils-nb.html`, part 6) measures them.

**Thomas's decision (October 2026)**: no filter in front of the lens, no grain through ISO, no ColorChecker. §5.1 (filters), §5.3 (grain) and sessions A (filters), C and F of §5.7 are therefore set aside; the HP5 target becomes his own HP5 scans, retouched in Lightroom.

**What matters most:**
1. **The current Ilford datasheet (November 2018) publishes neither granularity, nor MTF, nor resolving power, nor contrast index, and only one characteristic curve (Ilfotec HC 1+31).** The per-developer curves requested do not exist at Ilford; only development times up to EI 3,200 are published. Verified.
2. **Film grain is not "maximal in the low tones of the negative"**: measured on HP5 pushed to 1,600, the density standard deviation rises from base fog (0.048) to a plateau of 0.09 to 0.10 between D 1.0 and 2.3. Referred to the scene exposure, it is almost constant from one tone to another, whereas photon noise falls as the square root of exposure. This mismatch of shape cannot be corrected by any setting. Verified (grainifier measurements); comparison: calculation.
3. **Even at Hi 2, the D750 has too little "visible" grain**: per pixel it equals scanned HP5@1600, but the film's grain is correlated over 2 to 4 pixels, which doubles its weight at the frequencies the eye sees. Calculation.
4. **A blue filter on the lens is useful only if the white is measured through it (PRE).** With a fixed WB, it adds almost nothing. With a PRE, compared with the best setting without accessories (WB 10,000 K, median ΔL\* 7.9 in §3.3), an 80A (−1.8 EV) gains only about 0.5 point; an 80A + 80B (−3.3 EV) about 2.4 points (5.3 to 5.7). The only new lead towards HP5's blue without firmware, costly in light. Calculation (models slightly different from those of §3.3: order of magnitude), to be checked on the camera.
5. **The shape of the Tri-X MTF (above 100% at low frequency) is a developer edge effect**, partly imitable with a medium-radius sharpening; Nikon's clarity and sharpening have no documented radius, so it must be measured (slanted-edge chart).

## 1. Manufacturer data

### 1.1 HP5 Plus: Ilford datasheet in force

The online datasheet is dated **November 2018** (6 pages, PDF created on 28/11/2018); it is still the one served by the official link (Wayback Machine captures of February and August 2026, read in the August 2026 one). Ilford's site blocks automated downloads, hence reading through the archive. Verified. The project used the April 2010 version (`films_nb.py`): **the spectrogram and the characteristic curve are the same in both versions** (verified by eye, graphs superimposable), so the digitisation in `films_nb.py` remains valid.

| Data | Content of the 2018 datasheet | Status |
|---|---|---|
| Spectral sensitivity | "Wedge spectrogram" under tungsten 2,850 K, without numerical values, without a constant-density curve | verified |
| Characteristic curve | **a single one**: Ilfotec HC 1+31, 6 min 30 at 20 °C, intermittent agitation, said to be representative of 35 mm, 120 and sheet film | verified |
| ID-11, DD-X, Microphen, Perceptol curves | **absent** | verified (absence) |
| Mean slope of this curve | 0.59 between fog + 0.1 and 1.5 log further; 0.64 between fog + 0.2 and 2.0 log further; fog 0.165; no shoulder up to D 2.1, i.e. about 3 log (10 EV) of useful range | calculation (on the `films_nb.py` digitisation) |
| Contrast index, G-bar | not published | verified (absence) |
| Speed | ISO 400/27°; the recommended EI range comes from a "practical evaluation", not from the ISO standard's toe speed point. The 2010 version said on the contrary that the ISO was measured in ID-11 | verified |
| Pushing | good quality claimed up to EI 3,200 in DD-X, Ilfotec HC, Microphen, Ilfotec RT Rapid | verified |
| Reciprocity | no correction from 1/10,000 to ½ s; beyond that, corrected time = measured time to the power 1.31 (10 s → 20 s; 30 s → 86 s; 60 s → 213 s) | verified (formula); examples: calculation |
| Granularity, resolving power, MTF | **absent** from the 2018 datasheet and from the 2010 one | verified (absence) |
| Base | 35 mm: 0.125 mm acetate, the datasheet does not mention anti-halation; 120: 0.110 mm acetate with an anti-halation backing that clears during development; sheet film: 0.180 mm polyester, same | verified |

Development times, spiral tank, 20 °C, in minutes, by EI (verified, 2018 datasheet; extract):

| Developer | Dilution | EI 400 | 800 | 1,600 | 3,200 |
|---|---|---|---|---|---|
| Ilfotec DD-X | 1+4 | 9 | 10 | 13 | 20 |
| ID-11 | stock | 7½ | 10½ | 14 | not given |
| ID-11 | 1+1 | 13 | 16½ | not given | not given |
| Microphen | stock | 6½ | 8 | 11 | 16 |
| Ilfotec HC | 1+31 | 6½ | 9½ | 14 | not given |
| Kodak D-76 | stock | 7½ | 9½ | 12½ | not given |
| Kodak HC-110 | B | 5 | 7½ | 11 | not given |
| Kodak Xtol | stock | 8 | 11 | 14 | 19 |
| Agfa Rodinal | 1+25 | 6 | 8 | not given | not given |
| Perceptol | stock, EI 250 | 13 | | | |

Choices recommended by Ilford (verified): best quality at EI 400 and 800, DD-X or ID-11 stock; at 1,600 and 3,200, DD-X or Microphen stock; finest grain, DD-X or Perceptol; maximum sharpness, Ilfosol 3 (1+9) or ID-11 (1+3).

HP5 granularity: no Ilford value found. The grainifier project's notes cite "HP5+ ≈ 10 to 12" without a primary source; not to be used (unverifiable hypothesis). The only quantified measurement found is grainifier's on HP5 pushed to 1,600 (§3.2).

### 1.2 Tri-X 400: Kodak F-4017 datasheet

Online version: **October 2021** (revision 10-21, Kodak Alaris), on kodakprofessional.com; no more recent version found. Verified. Wikipedia states that Tri-X has been distributed directly by Eastman Kodak since January 2026 (read in a search excerpt): the datasheet might change. Hypothesis.

| Data | Content | Status |
|---|---|---|
| Diffuse RMS granularity | **17** ("fine") for Tri-X 400, 16 for Tri-X 320; HC-110 dilution B, 20 °C; read at a net density of 1.0, 48 µm aperture, ×12 magnification | verified |
| Origin of this 17 | the September 2002 datasheet specifies: measured on the **old** emulsion (Tri-X Pan), HC-110 B 7 min 30 to a contrast index of 0.56, judged valid for the new one; MTF and spectral sensitivity came from the Tri-X Pan 5063 motion-picture film. The 2021 datasheet repeats the figure without this mention | verified (2002); same data in 2021: hypothesis |
| MTF | D-76 large tank, visual diffuse densitometry. Read off the graph (±10%): about 110% at 2.5 c/mm, maximum 113 to 115% around 5 to 10 c/mm, 100% around 25 c/mm, 55% at 50 c/mm, 25% at 70 c/mm (end of the curve) | verified (graph); values: reading |
| Resolving power | only "High resolving power", without a figure (2021 as in 2002) | verified (absence) |
| Characteristic curves | T-MAX developer, small tank, 6, 7, 9 and 11 min, 35 mm and 120; contrast-index curves by developer; the times aim at a contrast index of **0.56** | verified |
| Slope of the digitised 6 min curve | 0.54 to 0.58, consistent with 0.56 | calculation (`films_nb.py`) |
| Spectral sensitivity | log of sensitivity for D = 0.3 and D = 1.0 above fog, 0.5 s exposure (the project uses the D = 1.0 curve) | verified |
| Normal times (EI 400, small tank, 20 °C) | T-MAX 6; T-MAX RS 4½; HC-110 B 3¾; D-76 6¾; D-76 1:1 9¾; Xtol 7; Xtol 1:1 9 | verified |
| Pushing (small tank, 20 °C), EI 1,600 / 3,200 | T-MAX 8¾ / not recommended (8¼ at 24 °C); T-MAX RS 7¾ / 9½; HC-110 B 6 / not given; D-76 9½ / 11; D-76 1:1 13¼ / 16; Xtol 9¾ / 11½; Xtol 1:1 13¼ / 15½ | verified |
| Effect of pushing | 1 EV underexposure possible with normal processing; pushing by 2 to 3 EV: more contrast and grain, less shadow detail (qualitative, without a figure) | verified |
| Reciprocity | 1/100,000 s: +1 EV, development +20%; 1/10,000: +½ EV, +15%; 1/1,000: nothing, +10%; 1/100 to 1/10: nothing; 1 s: +1 EV (or 2 s), −10%; 10 s: +2 EV (50 s), −20%; 100 s: +3 EV (1,200 s), −30% | verified |
| Filter factors (daylight / tungsten) | no. 8 yellow 2 / 1.5; no. 11 yellow-green 4 / 3; no. 15 deep yellow 2.5 / 1.5; no. 25 red 8 / 5; no. 47 blue 6 / 12; no. 58 green 6 / 6; polariser 2.5 | verified |

The filter factors are an indirect measurement of spectral sensitivity, feasible on the D750 with the same filters (protocol §5.7).

### 1.3 Comparison

| | HP5 Plus (Ilford, 2018) | Tri-X 400 (Kodak, 2021) |
|---|---|---|
| Spectral sensitivity | tungsten spectrogram, without figures | quantified curves D = 0.3 and 1.0 |
| Equivalent mix in linear sRGB (daylight) | 0.10 to 0.12 / 0.21 to 0.24 / 0.67 | 0.17 to 0.18 / 0.30 to 0.31 / 0.52 |
| Curve | 1 (Ilfotec HC 1+31), slope ≈ 0.59 to 0.64 | 4 times in T-MAX, target CI 0.56 |
| Granularity | not published | 17 (data from the old emulsion) |
| MTF | not published | published (D-76) |
| Resolving power | not published | not quantified |
| Reciprocity | power 1.31 beyond ½ s | table from 1/100,000 to 100 s |
| Pushing | times up to EI 3,200 | times up to EI 3,200 |

Status of the mixes: calculation (§3.3 of the previous report and recalculation in this session, to within 0.02).

### Sources for section 1
- Ilford, *HP5 PLUS Technical Information*, November 2018. Official link: https://www.ilfordphoto.com/amfile/file/download/file/1903/product/691/ (blocked to robots); read via the Wayback copy of August 2026: https://web.archive.org/web/20260803233234/https://www.ilfordphoto.com/amfile/file/download/file/1903/product/691/?___store=ilford_brochure&___from_store=ilford_uk; consulted in October 2026.
- Ilford, *HP5 Plus Technical Information*, April 2010, copy https://mail.kennethleegallery.com/pdf/HP5Plus.pdf, consulted in October 2026.
- Kodak Alaris, *Kodak Professional Tri-X 320 and 400 Films*, publication F-4017, October 2021, https://kodakprofessional.com/sites/default/files/wysiwyg/film/f4017_trix_320400.pdf, consulted in October 2026.
- Eastman Kodak Company, *Kodak Professional Tri-X 320 and 400 Films*, publication F-4017, September 2002, https://125px.com/docs/unsorted/kodak/f4017.pdf, consulted in October 2026.
- Wikipedia, *Kodak Tri-X*, https://en.wikipedia.org/wiki/Kodak_Tri-X (distribution since January 2026; read in a search excerpt, page not opened).
- Project: `outils/films_nb.py` (digitisation of the HP5 and Tri-X curves, October 2026).

## 2. Chart databases and datasets

Search: OpenAlex, Crossref, GitHub, Zenodo, web search. **No public dataset of charts (ColorChecker, grey step wedge, resolution chart) photographed on HP5 or Tri-X with downloadable linear scans was found.** This is a "not found", not a "does not exist". Verified (for the searches carried out).

| Resource | Content | Licence | Usable? |
|---|---|---|---|
| **grainifier, profiles and dataset** (P. Fyhr, 2026) | grain statistics measured on linear RAW scans (Nikon Coolscan V, 4,000 dpi, 6.35 µm per pixel): HP5 Plus at EI 1,600 (494 frames, 13 films; single-pass reference: 114 frames) and Kodak Double-X; density σ per density bin, 2-D noise spectrum, autocorrelation, skewness. Zenodo dataset: 728 frames, per-tile statistics, no images | software MIT; data CC BY 4.0 | **yes, for the grain of pushed HP5** (not at EI 400, not Tri-X for now). The only quantitative HP5 grain target found. Verified (README, notes, JSON profile) |
| grainifier, software | measures the same statistics on the user's linear RAW scans | MIT | **yes** for profiling a reference film shot by Thomas (§5.7). Verified |
| 35mmc, "rainbow test" (Sroyon, 2023) | colour bands displayed on a screen, photographed on HP5 and other films; on HP5 yellow comes out lightest and blue lighter than green | article; no raw files | qualitative only; easy test to redo on the D750. Verified |
| spektrafilm (formerly agx-emulsion, A. Volpato) | physical negative + print model, digitised datasheet curves; **colour** film profiles only (repository list in July 2026: no B&W) | GPL-3.0 | reference method, no B&W data. Verified |
| camspec (Jiang et al., 2013) | spectral sensitivities of 28 cameras, including Nikon D3X, D3, D700, D300s, D5100, D200, D40, D50, D80, D90; **no D750** | research use | serves here as a D750 substitute (calculations §5.1). Verified (file) |
| FilmGrainStyle740k (InterDigital, Ameur et al., 2023) | grain-free / grained image pairs for training | published for the community (abstract); non-commercial and **synthetic** grain according to grainifier's notes | no (not real film). Verified (abstract); licence and nature: hypothesis |
| Code by Newson et al. | grain rendering by boolean model | GPLv3 (according to grainifier's notes) | model, not data. Hypothesis (licence not re-read) |
| ProMist-5K (2026) | image pairs with and without a Pro-Mist diffusion filter | dataset announced on Kaggle | off-topic for film; useful only for a filter halation effect. Verified (title, subject) |
| Film-GAN (Gong et al., 2023, cited by grainifier) | digital → film style transfer, including HP5 | closed | no. Hypothesis (not found again) |
| Kodak and Ilford datasheets | curves as graphs | manufacturers' rights | already digitised in `films_nb.py`. Verified |
| Pairs from Thomas's purchased preset (project) | D750 RAW + exports of the Tri-X preset | private | usable, but they are **emulations**, not film. Verified (§3.2) |

Academic datasets of digital / film pairs: none found for black and white; those found deal with synthetic grain (InterDigital) or other effects (ProMist-5K). Verified (searches carried out).

### Sources for section 2
- Fyhr P. (2026). *grainifier: real film grain measured from scans, applied to digital images*, v0.1.0. Zenodo, DOI 10.5281/zenodo.22171276 (concept 10.5281/zenodo.22171275). Repository https://github.com/grainifier/grainifier (README.md, docs/research-notes.md of August 2026, profile `grainifier/profiles/hp5-plus-ei1600.json`), consulted in October 2026. Dataset: DOI 10.5281/zenodo.22170495 (according to the README, not downloaded).
- Sroyon (2023). *Spectral Sensitivity of B&W Film: A Deep Dive into Orthochromatic, Panchromatic and All the Rest*. 35mmc, 02/05/2023, https://www.35mmc.com/?p=48886, consulted in October 2026.
- Volpato A. *spektrafilm* (formerly agx-emulsion), https://github.com/andreavolpato/spektrafilm, GPL-3.0, tree read in October 2026.
- Jiang J., Liu D., Gu J., Süsstrunk S. (2013). *What is the space of spectral sensitivity functions for digital color cameras?* IEEE Workshop on Applications of Computer Vision (WACV). Reference taken from `outils/matrices_spectrales.py`; file `camspec.txt` from a previous session.
- Ameur Z., Demarty C.-H., Le Meur O., Ménard D., François E. (2023). Style-based film grain analysis and synthesis. *Proceedings of the 14th ACM Multimedia Systems Conference*, 229-238. DOI 10.1145/3587819.3590992.
- *ProMist-5K: A Comprehensive Dataset for Digital Emulation of Cinematic Pro-Mist Filter Effects* (2026). arXiv 2601.19295; ICASSP 2026, DOI 10.1109/ICASSP55912.2026.11460866.

## 3. Grain

### 3.1 Standards and measurements

| Measurement | What it says | Status |
|---|---|---|
| **ISO 10505:2009**, RMS granularity of films | standard deviation of density due to the developed grains alone; continuous-tone B&W and colour films on transparent base; viewing magnifications 5× to 12×; **excludes estimation of the Wiener spectrum**; confirmed in 2025 | verified (ISO page) |
| Kodak convention | net density 1.0, 48 µm circular aperture, ×12, diffuse densitometry; figure ×1,000 (17 = σ_D of 0.017) | verified (F-4017); factor 1,000: grainifier's notes |
| Selwyn's law (1935) | σ_D × square root of the aperture area ≈ constant, as long as the aperture exceeds the clump size: this is what allows measurements made at different pitches to be compared | verified (Haugh 1963 discusses it; Selwyn's text not re-read) |
| Wiener spectrum (NPS) | distribution of variance by spatial frequency; Tyrrell et al. (1993) derive the negative's granularity from it, then the print's by Doerner's equation | verified (abstract) |
| Granularity → perceived graininess | Jones and Higgins (JOSA series 1947-1951); Bartleson (1985): perceived graininess varies as the square of visual granularity, hence a scale in "bits" (×2 of granularity = 2 units) | verified (abstracts) |
| Print Grain Index (Kodak) | perceptual scale on a print by diffuse enlarger: 25 = visibility threshold, 4 units = smallest difference perceived by 90% of observers, viewing at 14 inches; not comparable to RMS; Kodak uses it for colour, not for Tri-X | verified (E-29 datasheet) |
| Resolving power | ISO 6328:2000, still in force | verified (ISO page) |
| Digital side | ISO 15739:2023: noise as a function of signal and dynamic range of digital cameras, chart from ISO 14524 | verified (ISO page) |

### 3.2 Published data on the grain of HP5 and Tri-X

| Film, processing | Data | Status |
|---|---|---|
| Tri-X 400, HC-110 B, EI 400 | RMS 17 (old emulsion, see §1.2) | verified |
| Tri-X 400 pushed to 1,600 or 3,200 | "more grain", without a figure | verified |
| HP5 Plus, all developers | no Ilford figure; only "finest grain" in DD-X or Perceptol | verified |
| **HP5 Plus at EI 1,600, lab, Coolscan 4,000 dpi scan** (grainifier) | density σ per 6.35 µm pixel: 0.048 at base fog (D 0.05); 0.082 at D 0.55; 0.089 at D 1.05; 0.095 at D 1.55; 0.097 at D 2.05; 0.091 at D 2.25; beyond D 2.4, scanner noise | verified (JSON profile) |
| ditto, skewness | +0.93 at base fog, ≈ 0 around D 1.1, −0.34 around D 2.3: what a boolean model predicts when the coverage rate passes 50%; kurtosis ≈ 2.9 to 3.0 (almost Gaussian) | verified |
| ditto, structure | autocorrelation at lag 1: 0.59 to 0.65 in x, 0.40 to 0.47 in y; ≈ 0 at lag 4; correlation area 3.7 to 4.1 px², i.e. clumps of 13 to 25 µm; anisotropy partly due to the scanner | verified |
| ditto, "Selwyn-style" granularity | σ brought back to the 48 µm aperture: 0.025 to 0.029 for D 1 to 2, i.e. an "RMS" of 25 to 28 (directional-light scanner: may inflate the figure, according to the author) | verified (notes); recalculation in this session: 0.0256 (calculation) |
| ditto, dispersion | from one film to another, σ at D 1.0 ranges from 0.067 to 0.124 (×1.8), partly depending on development, partly on scan sharpness (single pass versus three passes) | verified |
| ditto, on the scanned positive | standard deviation of log10 luminance: 0.137 at L 0.04; 0.080 at 0.10; 0.040 at 0.22; 0.037 at 0.40; 0.026 at 0.60; 0.018 at 0.79 (VueScan / Negative Lab Pro positive) | verified |
| Two 400 B&W films (tabular and conventional) from EI 400 to 3,200 (Jacobson et al., 1989) | granularity, MTF, quantum efficiency, Wiener spectra measured; the subjective ranking follows a signal-to-noise criterion better than granularity | verified (abstract); figures: not accessible |
| Developers with edge effects (Zengerle, 1983) | they also increase granularity; for Tri-X, the sharpness gain is eaten up by grain | verified (abstract) |

In L\* (calculation on the "scanned positive" line above, slope of L\* as a function of log Y): 4.2 at Y 0.04; 3.3 at 0.10; 2.2 at 0.22; 2.4 at 0.40; 1.95 at 0.60; 1.5 at 0.79. The grain of the **scan** is most visible in the shadows.

**Correction of the premise "grain maximal in the mid and low tones of the negative"**:
- in negative density, it is the opposite: low at base fog, plateau from D 1.0 to 2.3 (mid-tones and highlights of the scene). Verified (grainifier). Dehancer describes the same thing for its negatives (strong grain in the highlights, where density is maximal). Verified;
- what the eye sees depends on the passage to the positive. Linear-inversion scan then gamma: maximum in the shadows (line above). Verified. Print on paper: the paper's toe and shoulder squash both ends, so a maximum is expected in the mid-tones. Hypothesis (logic of the paper curve; no published measurement found).

### 3.3 Grain synthesis models

| Model | Principle | Interest here | Status |
|---|---|---|---|
| Newson, Delon, Galerne (2017); Newson et al. (IPOL, 2017) | non-homogeneous boolean model: Poisson discs whose density follows the grey level, filtered then evaluated by Monte Carlo; resolution-independent | physical reference; slow | verified (abstracts) |
| Zhang, Wang, Tian, Pappas (2023) | mean and covariance of the filtered boolean model in closed form, rendering as correlated Gaussian noise a million times faster; **formulas to estimate the parameters on scans** | "individual grains invisible" regime, that of 4,000 dpi scans | verified (abstract) |
| Lesné, Gousseau, Ladjal, Newson (2025) | small network trained on synthetic pairs from Newson's model | imitates the texture | verified (metadata); details: grainifier notes |
| Stephenson and Saunders (2007) | measure the film's noise spectrum at several densities, then filter white noise | simplest data-driven approach | hypothesis (cited by grainifier, not re-read) |
| Norkin and Birkbeck (2018), AV1 | autoregressive model, grain strength a function of intensity, estimated on noisy image minus denoised | reusable estimation | verified (abstract) |
| Ameur et al. (2023, IEEE TIP; 2023, MMSys) | networks to remove, analyse, synthesise grain | synthetic training grain | verified (abstracts) |
| Geigel and Musgrave (1997) | simulation of the B&W print: density response, spectral sensitivity, resolution, granularity, from empirical data | ancestor of the "film then print" chain | verified (abstract) |
| **grainifier (2026)** | grain synthesised **in negative density** with measured σ_D(D), skewness and 2-D spectrum, then brought back to the positive through the slope of the scan curve; closed-loop check: σ to 1%, skewness to 0.01; against a real HP5@1600 scan: 10 to 25% gap at all tones | closest to the HP5 target; software, not a setting | verified (README, notes) |
| Dehancer | "physical" procedural grain, adjustable by zones (shadows, mid-tones, highlights), negative mode (more grain in the highlights) or positive; equations not published | | verified (Dehancer pages) |

### 3.4 Grain size of a 24×36 on the D750 sensor

- D750 pitch: 5.97 µm (6,016 pixels over 35.9 mm, sensor of 35.9 × 24.0 mm according to the manual); Nyquist frequency 84 cycles/mm. Verified (manual); pitch and Nyquist: calculation.
- HP5@1600 grain clumps as seen by the scanner: 13 to 25 µm, i.e. **2.2 to 4.2 D750 pixels**. Calculation on a verified measurement. The D750 therefore samples finely enough to carry a 24×36 grain at 1:1, as grainifier also says ("a 24 Mpx image receives the 35 mm grain"). Verified (README); consequence: calculation.
- The measured autocorrelation (0.6 at lag 1, 0.10 to 0.13 at lag 2) is equivalent to white noise blurred by a Gaussian of standard deviation ≈ 0.7 pixel of 6.35 µm, i.e. ≈ 4.4 µm (scanner blur included). Calculation (the model predicts 0.13 at lag 2, measured 0.10 to 0.17).
- Size of HP5's silver crystals: not published, not found.
- Viewing scale: Kodak's 48 µm aperture equals 8 D750 pixels; at ×12 (print close to A3) it covers 0.58 mm on the print. Calculation. For a 20×25 cm print (×7 to ×8.5) viewed at 30 cm, one arc-minute (≈ 0.09 mm) corresponds to 11 µm on the negative, about 2 pixels. Hypothesis (one-arc-minute acuity, not re-read here). Graininess is therefore seen as a mottle spread over several clumps: it is the **low-frequency level** of the noise spectrum (σ × square root of the area, Selwyn's law) that counts, not the standard deviation per pixel. Hypothesis consistent with the ISO 10505 and Kodak conventions.

### 3.5 Can the D750's high-ISO noise imitate HP5's grain?

Method of the calculation (`grain_vs_bruit.py`): the film grain and the sensor noise are brought to the same quantity, the standard deviation of log10 of the scene exposure. The same tone curve then multiplies both by the same slope, so the ratios below hold whatever the final print.
- Film: grainifier's σ_D(D) (HP5@1600, 6.35 µm pixel) divided by the negative's slope γ; γ between 0.6 and 0.8 (hypothesis; grainifier takes 0.8 by default, the datasheet gives ≈ 0.6 at EI 400); mid-grey at D 0.9 (hypothesis, from grainifier's tone placement: L 0.24 ↔ D 0.99).
- D750: photon noise plus read noise of 3 electrons (hypothesis); capacity of 81,593 electrons at ISO 100 (Astropix table after sensorgen, read in a search excerpt: hypothesis); mid-grey 3 EV below RAW saturation (hypothesis). A 20% error on the capacity changes the equivalent ISOs by only 20%, nothing that would overturn the conclusions.

**Dependence on tone** (standard deviation relative to that of mid-grey, in scene space):

| EV relative to grey | HP5@1600 film | D750 ISO 6,400 | ISO 25,600 | ISO 51,200 (Hi 2) |
|---|---|---|---|---|
| −3 | 0.77 to 0.88 | 3.3 | 4.3 | 5.0 |
| −2 | 0.90 to 0.95 | 2.2 | 2.5 | 2.8 |
| −1 | 0.93 to 0.95 | 1.45 | 1.5 | 1.6 |
| 0 | 1 | 1 | 1 | 1 |
| +1 | 1.04 to 1.05 | 0.70 | 0.67 | 0.65 |
| +2 | 1.06 | 0.49 | 0.46 | 0.44 |
| +3 | 1.07 to 1.10 | 0.35 | 0.32 | 0.30 |
| +4 | 1.09 to 1.10 | 0.24 | 0.23 | 0.21 |

Calculation. The film's grain is almost constant (slightly increasing) with exposure; the sensor's noise decreases as the square root of exposure, even faster in the shadows because of read noise. **At equal grain at mid-grey, the D750 has 3.8 to 6.5 times too much at −3 EV and 3 to 5 times too little at +3 and +4 EV.** A tone curve does not correct this: it changes the noise and the tones together.

**Amount** (mid-grey):

| | σ of log exposure per pixel | Film / D750 ratio at low frequency |
|---|---|---|
| HP5@1600 (6.35 µm pixel) | 0.107 (γ 0.8) to 0.143 (γ 0.6) | |
| D750 ISO 6,400 | 0.035 | 6.5 to 8.6 |
| D750 ISO 12,800 | 0.051 | 4.5 to 5.9 |
| D750 ISO 25,600 | 0.076 | 3.0 to 4.0 |
| D750 ISO 51,200 (Hi 2) | 0.117 | 1.9 to 2.6 |

Calculation. Per pixel, Hi 2 roughly equals the scanned film; but the film's grain is correlated (correlation area ≈ 4 px², hence a factor ≈ 2 more at low frequency), whereas the sensor's noise is assumed white (hypothesis: demosaicing correlates it slightly, noise reduction smooths it; to be measured). **ISO 280,000 to 500,000 would be needed to match HP5@1600 at the frequencies the eye sees**, 2.5 to 3.3 EV beyond Hi 2. Independent cross-check with Tri-X's RMS 17 at EI 400 (slope 0.56 to 0.6, density 1.0 placed ≈ 1.3 EV above grey, hypothesis): same order of magnitude, ≈ ISO 600,000. Calculation.

Reducing the image size (M, S) changes nothing at this low-frequency level: averaging white noise lowers the standard deviation per pixel but leaves σ × square root of the area constant (Selwyn's law). Calculation.

**Spectrum and texture.** Film grain: clumps of 2 to 4 D750 pixels, spectrum falling from a quarter of the scan's Nyquist frequency. Sensor noise: close to white at the pixel pitch, before demosaicing. Viewed at 100%, Hi 2's noise therefore looks finer than the grain of an HP5 scan. Hypothesis for the D750 (not measured); verified for the film.

**Distribution.** The film's grain changes skewness with density (+0.9 near base fog, −0.34 around D 2.3: isolated dark points in the negative's shadows, light holes in the dense areas). Photon noise follows a Poisson law, very close to a Gaussian from a few tens of electrons, without this reversal. Verified (film); sensor: hypothesis (general physics).

**Monochrome and chrominance noise.** The D750's Monochrome computes a weighted grey of the three balanced channels; the coloured mottle disappears, but the independent noise of each channel adds in quadrature, weighted by the square of its weight. A negative weight (the orange filter removes 0.13 from the blue channel, §3.3) therefore adds noise instead of removing it, and the filters that load the red (orange, red) take the channel that receives the least light in daylight. Hypothesis (propagation calculation, not quantified for lack of the exact weights of the "none" filter).

**Noise reduction.** According to the D750 manual, ISO noise reduction set to "Off" still reduces noise "if necessary", never more than at "Low". Verified. The noise one recovers is therefore never raw; its spectrum remains to be measured.

**Proof that a manufacturer manages it, but with dedicated processing.** Fujifilm describes its ACROS simulation as a **different noise-reduction algorithm** that turns the sensor's noise into grain texture, stronger as ISO rises, absent from the highlights and "film-like" in the low lights; it says it depends on its X-Processor Pro. Verified. The D750 does not have this processing; it is exactly the part out of reach without firmware. Hypothesis (nothing of the kind in the manual or in the firmware strings, §3.1 of the previous report).

**Verified curiosity: image overlay.** The D750's Retouch menu combines two NEFs from the same camera, each with a gain of 0.1 to 2.0, from the RAW data (manual p. 403-404). Verified. One could overlay a "grain plate" on it: a 1:1 NEF of a uniform area of a real HP5 negative (the 24×36 grain then falls at 1:1 on the sensor). But the operation is an addition: grain of constant amplitude in linear light, therefore even stronger in the shadows than photon noise, plus a veil to be removed by the curve; photo by photo, after the shot. Hypothesis: interesting for the texture, wrong for the distribution by tone.

### 3.6 Grain verdict
- **Texture at 100%**: close at Hi 1 and Hi 2 in amplitude per pixel, finer than film. Hypothesis (calculation plus measurement to be done).
- **Visible amount at print size**: insufficient at all ISOs for pushed HP5; for HP5 at EI 400, the gap depends on the print, not measured here. Calculation and hypothesis.
- **Distribution by tone**: wrong, and structurally so: too much noise in the shadows, not enough in the light tones. Calculation.
- Conclusion: **the D750's noise gives a "high-sensitivity digital grain", not an HP5 grain.** Real HP5 grain requires per-pixel processing (firmware, §3.4 of the previous report, or software such as grainifier, Dehancer).

### Sources for section 3
- ISO 10505:2009, *Photography: Root mean square granularity of photographic films: Method of measurement*, https://www.iso.org/standard/50747.html, consulted in October 2026.
- ISO 6328:2000, *Photography: Photographic materials: Determination of ISO resolving power*, https://www.iso.org/standard/22022.html, consulted in October 2026.
- ISO 15739:2023, *Photography: Electronic still-picture imaging: Noise measurements*, https://www.iso.org/standard/82233.html, consulted in October 2026.
- Eastman Kodak Company, *Kodak Pro 100T Film*, publication E-29, April 1999 (definition of the Print Grain Index), https://125px.com/docs/unsorted/kodak/e29.pdf, consulted in October 2026.
- Haugh E. F. (1963). A Structural Theory for the Selwyn Granularity Coefficient. *The Journal of Photographic Science* 11, 65-68. DOI 10.1080/00223638.1963.11736901.
- Jones L. A., Higgins G. C. (1947). Photographic Granularity and Graininess III: Some Characteristics of the Visual System of Importance in the Evaluation of Graininess and Granularity. *Journal of the Optical Society of America* 37, 217. DOI 10.1364/JOSA.37.000217.
- Bartleson C. J. (1985). Predicting Graininess from Granularity. *The Journal of Photographic Science* 33, 117-126. DOI 10.1080/00223638.1985.12035784.
- Tyrrell M., Jacobson R., Pointer M., Attridge G. (1993). A Study of Colour-Film Granularity and Print-Image Graininess. *The Journal of Photographic Science* 41, 48-55. DOI 10.1080/00223638.1993.11738479.
- Jacobson R. E., Axford N. R., Jones I., Ford A. M. (1989). Image Quality and Extended Development of Tabular Grain and Conventional Photographic Emulsions. *The Journal of Photographic Science* 38(4-5), 140-143. DOI 10.1080/00223638.1989.11737092.
- Zengerle P. L. (1983). *The Effect of Developer Composition on Adjacency Effects in Black and White Photography: Metol vs Phenidone*. Thesis, Rochester Institute of Technology, https://scholarworks.rit.edu/theses/6659.
- Newson A., Delon J., Galerne B. (2017). A Stochastic Film Grain Model for Resolution-Independent Rendering. *Computer Graphics Forum* 36(8), 684-699. DOI 10.1111/cgf.13159.
- Newson A., Faraj N., Galerne B., Delon J. (2017). Realistic Film Grain Rendering. *Image Processing On Line* 7, 165-183. DOI 10.5201/ipol.2017.192.
- Zhang K., Wang J., Tian D., Pappas T. N. (2023). Film Grain Rendering and Parameter Estimation. *ACM Transactions on Graphics* 42(4), 1-14. DOI 10.1145/3592127.
- Lesné G., Gousseau Y., Ladjal S., Newson A. (2025). Neural Film Grain Rendering. *Computer Graphics Forum* 44(2). DOI 10.1111/cgf.70076.
- Stephenson I., Saunders A. (2007). Simulating Film Grain using the Noise-Power Spectrum. *Theory and Practice of Computer Graphics* (Eurographics UK). Not re-read; link given by grainifier: https://diglib.eg.org/bitstreams/372ec0ad-ff80-497b-81b0-2dd8d7021e48/download.
- Norkin A., Birkbeck N. (2018). Film Grain Synthesis for AV1 Video Codec. *2018 Data Compression Conference*, 3-12. DOI 10.1109/DCC.2018.00008.
- Ameur Z., Hamidouche W., François E., Radosavljević M., Menard D., Demarty C.-H. (2023). Deep-Based Film Grain Removal and Synthesis. *IEEE Transactions on Image Processing* 32, 5046-5059. DOI 10.1109/TIP.2023.3308726.
- Ameur Z. et al. (2023), MMSys, see section 2.
- Geigel J., Musgrave F. K. (1997). A model for simulating the photographic development process on digital images. *SIGGRAPH '97*, 135-142. DOI 10.1145/258734.258813.
- Fyhr P. (2026), grainifier, see section 2 (HP5@1600 profile, notes of 29 and August 2026).
- Dehancer, *Film Grain*, https://dehancer.com/learn/article/grain, consulted in October 2026.
- Fujifilm, *The Newest Film Simulation « ACROS »*, X Stories, https://www.fujifilm-x.com/en-us/stories/the-newest-film-simulation-acros/, consulted in October 2026.
- Nikon, *D750 User's Manual* (6MB24611-01): ISO noise reduction p. 317, vignette control p. 315, image overlay p. 403-404, Hi 2 = ISO 51,200. Text copy from a previous session.
- Astropix, *Camera Technical Specs* (table after sensorgen and Bill Claff: D750, capacity 81,593 e⁻, read noise 3.3 e⁻, quantum efficiency 51%, pitch 5.97 µm), https://astropix.com/html/cameras/camera_technical_specs.html. Read in a search excerpt, page not opened.

## 4. How commercial emulators build their models

Only what is documented; everything comes from the vendors themselves, no independent fidelity measurement found.

| Tool | What is documented | Status |
|---|---|---|
| **Dehancer** | profiles built by **sampling the real medium**: each film exposed at −2 EV, normal and +2 EV; negatives **optically printed** on paper (colour filters at the enlarger), prints checked with a spectrophotometer or densitometer then **scanned**; one profile = three interpolated states; example Portra 800: 26 prints for 3 targets. Chart not named, shooting camera not named, nothing on B&W in the method article. Grain: "physical" procedural model, adjustable by zones, equations not published | verified (Dehancer pages) |
| **FilmConvert** | profiling of each sensor (value recorded for each colour) and of each film, then one table per camera/film pair (19 films, over 1,000 tables in 2013); **grain scanned in 6K on an ArriScan at Weta Digital**; more grain in the dense areas of the negative. Charts not named | verified (interview with N. Stanford, 2013) |
| **the purchased preset** | Lightroom profiles built from "calibrated" **Frontier 35 mm scans**, colour through tables of several thousand points; targets Portra 400, Gold 200, Pro 400H, Tri-X | hypothesis: read only on mirror pages; the official site did not respond (error 429) |
| **RNI** | "real films scanned with the best colour science"; separate camera profiles that contain no creative effect; tests on many cameras and lights. Nothing on charts, scanning or grain | verified (RNI FAQ; vendor's claim) |
| **VSCO** | effects "built from film scans" (PetaPixel, 2021); an independent test (E. Jelley, 2015) finds that a lot of retouching is needed to match one's own scans | hypothesis: read in search excerpts, articles not opened |
| **Fujifilm ACROS** | harder curve from mid-tones to highlights, softer in the shadows, dynamic range unchanged; grain obtained by transforming the sensor's noise through a noise-reduction algorithm specific to ACROS, stronger as ISO rises, absent from the highlights. **No Acros film data published** (neither spectrum nor curve) | verified (Fujifilm X Stories) |

What we take from this for the D750:
- Nobody documents the use of B&W charts photographed on HP5 or Tri-X. Dehancer and FilmConvert measure the real film (prints, scans); the purchased preset and VSCO start from laboratory scans, hence from a scanner rendering (Frontier) as much as from a film. Verified and hypothesis, depending on the lines.
- Thomas's "purchased preset Tri-X" target is therefore a Tri-X **scanned on a Frontier**, not the Kodak datasheet: this explains its mix being close to a luminance (§3.3). Hypothesis.
- The only camera manufacturer that imitates grain does so through dedicated noise processing (Fujifilm). Verified.

### Sources for section 4
- Safarova N., Svinarchuk D., Kosenko P., Novak D. *How we build film profiles*, Dehancer blog (undated), https://blog.dehancer.com/articles/how-we-build-film-profiles/, consulted in October 2026; *The building process for Kodak Portra 160VC film profile*, https://blog.dehancer.com/2019/03/11/189 (read in a search excerpt).
- Dehancer, *Film Grain*, https://dehancer.com/learn/article/grain, consulted in October 2026.
- Karpowicz J. (14/08/2013). *Achieve That « Film Look » with Digital by Using FilmConvert*. ProVideo Coalition, https://www.provideocoalition.com/achieve-that-film-look-with-digital-by-using-filmconvert/, consulted in October 2026.
- Really Nice Images, *FAQ*, https://reallyniceimages.com/faq.html, consulted in October 2026; Coleman A. (18/03/2021). Review of RNI's All Films pack. Fstoppers, https://www.fstoppers.com/reviews/analog-look-lightroom-review-rnis-all-films-pack-554798.
- PetaPixel (19/10/2021). *VSCO Introduces More than 100 New Film-Inspired Photo Effects*, https://petapixel.com/2021/10/19/vsco-introduces-more-than-100-new-film-inspired-photo-effects; Jelley E. (01/09/2015). *Comparing a VSCO Film Emulation to the Actual Film*, https://petapixel.com/2015/09/01/comparing-a-vsco-film-emulation-to-the-actual-film (search excerpts).
- Fujifilm, *The Newest Film Simulation « ACROS »*, see section 3.

## 5. Verdict by aspect for the tuned D750, and measurement protocol

### 5.1 Spectral sensitivity (the blue)

Reminder (§3.3, verified by calculation): the four Monochrome filters remove blue; the best setting (no filter, WB 10,000 K) gives 0.13 of blue against 0.67 for the HP5 datasheet, median ΔL\* 7.9.

**New calculation: a physical blue filter in front of the lens.** Model: ideal conversion filter, defined by its shift in mireds (transmission proportional to the ratio of two black bodies, Wien approximation); 80A ≈ −131 mired (3,200 → 5,500 K), 80B ≈ −112, 80C ≈ −81 (usual values, not re-read here: hypothesis). Response of the "none" Monochrome: either the luminance ȳ (same hypothesis as §3.3), or the best approximation of the luminance by three Nikons from the camspec database (D3X, D700, D5100), for lack of D750 data. 600 natural colours, D65 daylight, equal exposure.

| Configuration | median / 90th pct ΔL\* against HP5 | Linear sRGB mix | Loss |
|---|---|---|---|
| no filter (baseline) | 8.6 to 9.0 / 19.8 to 20.0 | 0.21 / 0.72 / 0.07 | 0 |
| 80A, WB fixed to the light | 7.8 (ȳ); 8.4 to 8.5 (Nikon) / 17.4 to 18.3 | 0.13 / 0.79 / 0.08 (Nikon) | 1.8 EV |
| best filter alone, fixed WB | 6.1 (ȳ, −350 mired, −4.7 EV); 8.0 to 8.2 (Nikon) | | 2.5 to 4.7 EV |
| **80A + PRE white measured through it** | **7.2 to 7.4 / 15.8 to 16.3** | 0.15 / 0.68 to 0.70 / 0.16 to 0.17 | 1.8 EV |
| **80A + 80B (−250 mired) + PRE** | **5.3 to 5.7 / 11.4 to 12.4** | 0.09 / 0.60 to 0.64 / 0.27 to 0.31 | 3.3 to 3.4 EV |
| −350 mired + PRE | 3.2 to 3.9 / 7.7 to 9.4 | 0.05 / 0.50 to 0.56 / 0.40 to 0.45 | 4.6 to 4.7 EV |

Calculation. Against the Kodak Tri-X datasheet: baseline 6.4 to 6.5; 80A + PRE 4.9 to 5.1; −250 mired + PRE 2.8 to 3.3.

Why PRE changes everything (hypothesis consistent with the calculation): with a fixed WB, the filter multiplies the whole grey response by its transmission, but this response is almost zero in the blue (close to luminance); there is nothing to lift. With a white measured through the filter, the camera rebalances the channels, and what remains of the filter is a tilt **within** each channel towards short wavelengths: the grey formula, unchanged, then sees more blue and cyan.

Limits: substitute sensors, "none" grey formula assumed to be a luminance, real filters different from the model (possible leakage in the far red), PRE measurement possibly refused by the camera beyond its range (hypotheses). The 80A alone is within the margin of the reasonable (1.8 EV: in daylight at ISO 400, nothing troublesome). The double filter costs 3.3 EV and remains halfway to HP5.

Comparison with the best setting without accessories (WB 10,000 K: 7.9 against HP5 in §3.3, slightly different model): 80A + PRE gains only about 0.5 point, the double filter about 2.4 points. Order of magnitude (calculation).

Verdict: **HP5 faithful to the datasheet: out of reach. HP5 "halfway": perhaps reachable with an 80A + 80B and a PRE white, at the cost of 3.3 EV**; the 80A alone is no better than WB at 10,000 K. To be checked first (§5.7, session A). Purchased-preset Tri-X: already reached through settings (§3.3), no need for a filter (it would overshoot the target).

### 5.2 Tone curve, film then print

- Reachable: the negative + print chain is a global, monotonic function of exposure; the Picture Control's custom curve (20 points, 257-value table applied after the base curve and the gamma) can carry it, with Active D-Lighting off so that it stays fixed. Verified (capability, §3.2); fidelity: hypothesis, quantified on the D40 (median ΔE 1.0 to 1.6 with fitted curve) and on the D750 (1.9 with a common curve on 4 photos).
- Targets: HP5, Ilfotec HC 1+31, slope ≈ 0.59 to 0.64 and 3 log of straight part without shoulder; Tri-X, T-MAX, contrast index 0.56; grade 2 paper (exposure range 1.10 log, ISO 6846, as in `films_nb.py`). Verified (datasheets) and calculation.
- Out of reach: the neighbourhood effects of development (density that depends on the neighbourhood), the local contrast of a dodged-and-burned print; the dynamic range above grey: a negative absorbs 10 EV of overexposure, the sensor clips sharply. Hence exposing "for the highlights" (negative exposure compensation) and lifting through the curve, which raises the shadow noise (§3.5). Hypothesis.
- Pushing (EI 1,600, 3,200): more contrast and less shadow detail (datasheets, qualitative, verified); with no published curve for pushed HP5, the curve is calibrated on references (Thomas's scans). Hypothesis.

### 5.3 Grain
See §3.6. Least bad setting if one wants grain: ISO Hi 1 to Hi 2 in low light (the grain comes with the sensitivity, as on film), ISO noise reduction off, size L, JPEG Fine optimal quality. What one gets: a noise finer than HP5 grain, too strong in the shadows, too weak in the light tones. Out of reach: the shape of the grain by tone, the clumps, the skewness. Hypothesis (calculation).

### 5.4 Sharpness and developer edge effects
- What the Kodak datasheet shows: MTF above 100% (113 to 115%) between 5 and 10 cycles/mm, returning to 100% around 25 c/mm: this is the signature of an edge effect (accelerated development near contours). Verified (graph), interpretation: hypothesis consistent with Zengerle (1983) and Cline (1982, chemical spread functions).
- Scale on the D750: 5 to 10 c/mm on the negative = periods of 100 to 200 µm, i.e. 17 to 34 pixels; the bump therefore corresponds to a **large-radius** sharpening (about ten pixels), weak (+15%). Calculation. Nikon's "clarity" (local contrast) is the natural candidate; "sharpening" acts over a few pixels. The radii are not documented by Nikon: hypothesis, to be measured.
- Out of reach: the film's edge effect depends on local density and developer exhaustion; the camera's clarity is a fixed filter. Edge-effect developers = more grain (Zengerle): the D750 does not link the two. Hypothesis.
- At 50 c/mm Tri-X film (D-76) is around 55%; the D750 with a good lens at this frequency is unknown here (to be measured). The loss on enlargement or scanning adds to it on the film side. Hypothesis.

### 5.5 Halation and vignetting
- Halation: HP5 120 and sheet film have an anti-halation backing; the 35 mm datasheet says nothing about it; no datasheet quantifies halation. Verified. The D750 has no halation or diffusion function. Verified (manual, firmware strings). A diffusion filter in front of the lens gives a veil around the highlights, but lowers contrast everywhere: a different effect. Hypothesis.
- Vignetting: Vignette control set to Off leaves the lens's natural vignetting (function reserved for G, E and D lenses, more visible wide open). Verified (manual). Equivalent to a film camera with the same lens, except that the sensor's microlenses may darken the edges slightly more at wide apertures. Hypothesis.

### 5.6 Proposed settings (update of the table of §3.3)

| | Tri-X v2 (U1, corrected on re-reading) | HP5 (slot C, no U mode) |
|---|---|---|
| Base, filter | Monochrome, none | Monochrome, none |
| WB | fixed 8,000 K | without accessories: 10,000 K; **variant to test: 80A + 80B on the lens and PRE white measured through them on a grey card** (−3.3 EV; to be validated, §5.7 A) |
| Active D-Lighting | off | off |
| Tone | custom curve calibrated on the preset | softer custom curve (datasheet or Thomas's scans) |
| Clarity, sharpening | +1, 5 pending the SFR measurement | −1, 4 pending the SFR measurement |
| ISO noise reduction | off | off |
| Vignette control | off | off |
| Size, quality | L, Fine optimal quality | L, Fine optimal quality |
| ISO | according to the light; Hi 1 and Hi 2 for the "pushed" look | ditto |

Status: proposal (hypothesis). The WB and the PRE white in the HP5 column hold only if HP5 goes into U1 in place of Tri-X; otherwise they are set by hand. Whether U1 keeps a PRE white (d-1 to d-6) as it keeps a Kelvin WB: hypothesis to be checked on the camera.

### 5.7 Measurement protocol: what to photograph

Everything in NEF + JPEG Fine L, tripod, fixed lens (the usual 50 mm), test Picture Control at contrast 0, brightness 0, clarity 0, sharpening 0, D-Lighting off, unless stated.

**A. Blue (priority session)**: ColorChecker Classic 24 and grey card, full sun then shade, f/8, ISO 400.
1. Monochrome none, yellow, orange, red, green; WB 5,000, 8,000 and 10,000 K.
2. Same with an 80A (then 80A + 80B) in front of the lens: first WB 5,000 K, then PRE white measured through the filter on the grey card.
3. Filter factors: grey card alone, without a filter then through a no. 47 blue filter (or equivalent) and a no. 58 green; note by how many EV the card darkens in the Monochrome JPEG. Kodak gives for Tri-X 6 (≈ 2.6 EV) for blue and 6 for green in daylight (verified); a D750 set up as a luminance should give far more for blue (hypothesis).
4. As a bonus, 35mmc's test: colour bands on the screen; on HP5, blue comes out lighter than green (verified); on the tuned D750, see whether the order is reversed.

Calculation: grey of each patch against the grey expected for HP5 and Tri-X (datasheet sensitivities × ColorChecker reflectances × illumination, as in `films_nb.poids`), after equalising the 6 neutrals; median and maximum ΔL\* over the 18 colour patches. Success: 80A + PRE under 7, double filter under 6 (the calculations predict it).

**B. Curve**: uniform grey card, exposed from −6 to +4 EV in thirds (or a Stouffer-type transmissive 21-step wedge on a light table): gives the camera's real curve for each setting (ISO 14524 method). Compare with the target (the datasheet's negative + grade 2 paper, or Thomas's exports); RMS gap in L\* per step.

**C. Grain**: defocused grey card, framed full-field, from −3 to +3 EV around grey in 1 EV steps, at ISO 1,600, 3,200, 6,400, 12,800, 25,600, Hi 1, Hi 2; noise reduction off then Low; sizes L and S. Measurements by tone: standard deviation in L\* and in log, autocorrelation at lags 1 and 2, radial spectrum, skewness. Compare with grainifier HP5@1600 brought back to the same positive (§3.5). Success: gap in the grain ratio by tone; this figure will decide "digital grain" or not.

**D. Sharpness**: slanted-edge chart (razor blade on a light table, or a printed ISO 12233 chart), at the centre, f/5.6, with sharpening 0, 3, 5, 7 and clarity −2, 0, +2, +5. MTF calculation by slanted edge (for example MTF Mapper, free tool: hypothesis on its suitability); look for the setting that reproduces the 110 to 115% bump between 5 and 10 c/mm of the Tri-X datasheet without extending it beyond 25 c/mm.

**E. Vignetting and halation**: overcast sky through an opal diffuser, at f/1.8, 2.8 and 5.6, Vignette control off then Normal; a bare lamp at night, to see whether there is anything at all around the highlights.

**F. The missing reference: a real film.** A roll of HP5 (and of Tri-X) in a film camera with an F mount with the same lens, same charts (A, B, D) and the grey card from C; known development (ID-11 stock 7 min 30 at 20 °C, or DD-X 9 min, Ilford datasheet); **linear RAW** scan (VueScan RAW DNG on a film scanner, or the D750 itself with a 1:1 macro on a light table, which samples the grain at 5.97 µm, enough for clumps of 2 to 4 pixels). With grainifier, this film gives σ_D(D), the spectrum and the skewness of **HP5 at EI 400 in Thomas's developer**: the grain target that exists nowhere in published data. The ColorChecker patches give at the same time HP5's real spectral response, to compare with the datasheet.

### Sources for section 5
- Report perspectives-d200-xt4-d750.md, §3.2 and §3.3 (measurements of October 2026 on 66 D750 NEFs, filter mixes, proposed settings).
- Kodak Alaris, F-4017 (2021) and Ilford, HP5 Plus (2018), see section 1.
- Nikon, *D750 User's Manual*, see section 3.
- Zengerle P. L. (1983), see section 3; Cline D. S. (1982). *Prediction of Small-Scale Densities Using the Chemical and Optical Spread Functions*. Thesis, Rochester Institute of Technology, https://scholarworks.rit.edu/theses/6469.
- Fyhr P. (2026), grainifier, see section 2.
- Sroyon (2023), 35mmc, see section 2.
- Jiang J. et al. (2013), camspec, see section 2.

## What remains uncertain
- The real grey formula of the D750's "none" Monochrome and "green" filter: none of Thomas's NEFs uses them; all the blue-filter calculations depend on it (session A).
- The real transmission curves of the 80A and 80B filters bought, and whether the D750 accepts a PRE white through them.
- The D750's noise spectrum after demosaicing and "off" reduction: assumed white here.
- The grain of HP5 at EI 400: no published data; only the measurement of HP5 pushed to 1,600 exists, on a scanner, with a 1.8-fold gap from one film to another.
- The provenance of the 2021 Tri-X data (granularity, MTF, spectrum), which come from the old emulsion according to the 2002 datasheet.
- The slope of pushed HP5 (0.6 to 0.8 taken here) and the position of mid-grey on the negative, which fix the equivalent ISOs to about ±0.5 EV.
