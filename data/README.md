# Data

Measurements behind the figures of:

**Heterogeneity during induction of resistance delays *Pseudomonas aeruginosa* recovery from
antibiotic exposures.** D. Ritz, E. Perera, D. Kook, R. Martin, M. Bush, J. Villagrana, Y. Deng,
D. Schultz. *Molecular Systems Biology* (2026).

Every dataset is given twice: as a MATLAB `.mat` file, which is what the analysis scripts in
`code/` load, and as an Excel workbook under `excel/`, which holds the same numbers in a flat
("tidy") table with a README sheet explaining every column. The two are generated from the same
source, so either can be used.

Throughout, OD is absorbance at 595 nm in the plate reader and at 650 nm in the continuous-culture
device, spectinomycin concentrations are in µg/ml, and times are in hours. Where a drug was added
to a growing culture, time is given **relative to that exposure**, so negative times are the
pre-exposure period. Where the drug was present from inoculation (the MIC measurements), time runs
from the start of the run.

## Datasets

| File | Excel | Figures | Contents |
|---|---|---|---|
| `microfluidics.mat` | `excel/microfluidics.xlsx` | Fig 1, Fig 2; Appendix Fig S1, S3, S5, S6 | Mother-machine single-cell traces for WT, ΔmexZ and ΔmexY: cell length, accumulated growth, division events, growth rate, mexXY reporter, constitutive reporter, normalised mexXY. 3 genotypes × 36 mother cells × 213 frames at 5 min. 1000 µg/ml spectinomycin at t = 0. |
| `microfluidics_cell_fates.mat` | (included in the workbook above) | Fig 1E–K | The arrested / moribund / recovered classification of the 36 WT cells, assigned from the number of divisions after the first 90 min. Indexed like the second dimension of the WT slice of `microfluidics.mat`. |
| `continuous_cultures.xlsx` | — | Fig 3; Appendix Fig S7 | Chemostat monocultures and WT vs ΔmexZ competitions at 700 and 1000 µg/ml: OD, mKO fluorescence and time, with a CFU sheet per run. Already an Excel file, so it is not duplicated. |
| `response_dynamics.mat` | `excel/response_dynamics.xlsx` | Fig 4A–F; Appendix Fig S8AB, S9 | Response Dynamics assay on the three lab strains: 3 independent cultures × 10 spectinomycin concentrations × 503 timepoints. |
| `other_drugs.mat` | `excel/other_drugs.xlsx` | Fig 4G–J | Population responses to ampicillin, carbenicillin, ciprofloxacin and gentamicin. For each drug the two curves that appear in the published panel: the no-drug control and the one exposed concentration (ampicillin 3500, carbenicillin 1000, ciprofloxacin 0.15, gentamicin 6.0 µg/ml). |
| `response_dynamics_ipcd.mat` | `excel/response_dynamics_ipcd.xlsx` | Fig 5C–E, Table 1; Appendix Fig S12–S17 | Response Dynamics assay across the 49-strain IPCD panel: 49 strains × 8 concentrations × 348 timepoints. |
| `mic_ipcd.mat` | `excel/mic_ipcd.xlsx` | Table 1; Appendix Fig S19–S25 | IC₅₀ and MIC runs for the 49-strain panel, drug present from inoculation. The concentration gradient is recorded per strain. |
| `mic_labstrains.mat` | `excel/mic_labstrains.xlsx` | Appendix Fig S10 | IC₅₀ and MIC runs for PA14, ΔmexZ and ΔmexY (8 runs × 12 concentrations × 240 timepoints). |

### `sequences/` — the IPCD panel

| File | Figures | Contents |
|---|---|---|
| `mexZ_IPCD_PA2020.fasta` | Fig 5B | *mexZ* nucleotide sequences retrieved from the IPCD genomes |
| `mexZ_variants.xlsx` | Fig 5B, Table 1 | Alignment of each *mexZ* variant against the consensus, with the truncation call |
| `strain_id_map.csv` | Fig 5A, 5B | Mapping between IPCD numbers and the strain names used in the figures |
| `MLST/MLST_<gene>_<locus>.fasta` | Fig 5A | The seven housekeeping genes used for the MLST tree: *acsA* (PA0887), *aroE* (PA0025), *guaA* (PA3769), *mutL* (PA4946), *nuoD* (PA2639), *ppsA* (PA1770), *trpE* (PA0609) |
| `MLST/MLST_tree.tree` | Fig 5A, Appendix Fig S11 | UPGMA tree of the 49 strains, Newick |
| `MLST/MLST_tree_pruned.tree` | Fig 5D, 5E | The same tree pruned to the strains entering the phylogenetic contrasts |

### `derived/` — values computed from the datasets above

| File | Contents |
|---|---|
| `strain_resistances.csv` | Machine-readable Table 1: for each of the 49 strains, the strain name, environment, *mexZ* mutations, truncation call, alignment score, dynamic resistance, steady-state resistance, IC₅₀ and MIC |
| `pic_input_corrected.csv` | The input to the phylogenetic independent contrasts, matching `Fig 5/contrasts/resistances.csv` |
| `pics_binary_corrected.csv` | The 21 retained contrasts of the binary *mexZ* trait against dynamic resistance, steady-state resistance and their ratio, from the corrected input |
| `pics_cont_corrected.csv` | The same for all 48 contrasts of the continuous *mexZ* alignment-score trait |
| `fig5_S18_regression_statistics.csv` | R², Pearson *r* and two-sided *p* for every panel of Fig 5D/5E and Appendix Fig S18, as published and after correction, side by side |
| `mic_input_corrected.csv` | The per-strain table read by `SI/mic/plotpic2.m` for Appendix Fig S25A/B, with the steady-state resistance column rebuilt from the current fits |

> **Note on the superseded steady-state values.** Ten steady-state resistance values in the file
> that fed the phylogenetic analysis had been carried over from an earlier round of fits and
> differed from the current output by 0.7–7.4% (strains IPC80, IPC83, IPC84, IPC1257, IPC1260,
> IPC1262, IPC1274, IPC1439, PAO1 and PA14). This has been corrected: `Fig 5/contrasts/
> resistances.csv`, the `pics_binary.csv` and `pics_cont.csv` that `Fig5DE.m` reads, and
> `SI/mic/resistances.csv` all carry the current values; the superseded versions are not retained.
> Dynamic resistance, IC₅₀ and MIC were never affected, so
> Fig 5D and Appendix Fig S18C are identical either way. Fig 5E moves from R² = 0.142, r = 0.378,
> p = 0.091 to R² = 0.137, r = 0.372, p = 0.097; Appendix Fig S18A from R² = 0.469, r = 0.692,
> p = 5.2 × 10⁻⁴ to R² = 0.474, r = 0.695, p = 4.7 × 10⁻⁴; S18B from R² = 0.261, r = −0.513,
> p = 1.9 × 10⁻⁴ to R² = 0.270, r = −0.521, p = 1.4 × 10⁻⁴; S18D stays non-significant
> (r = −0.067, p = 0.65); and ten of the 49 points of Appendix Fig S25B shift, that panel carrying
> no fitted statistics. Appendix Fig S8 computes the steady-state contrasts but never plots them,
> so it is unaffected. All affected panels redrawn from the corrected values are in
> `../Fig 5/corrected panels/`, and the full comparison is tabulated in `derived/
> fig5_S18_regression_statistics.csv`.

## Variable layout of the `.mat` files

`microfluidics.mat` holds eight arrays indexed `(genotype, cell, frame)`, where genotype 1, 2, 3 are
WT, ΔmexZ and ΔmexY: `x` cell length (µm), `a` accumulated growth (doublings), `d` division events
(1 at a division), `g` growth rate (doublings/h), `r` mCherry from the *mexXY* promoter, `c` sfGFP
from the constitutive *rpoD* promoter, and `m` the normalised ratio `r`/`c`. `t` is `(genotype,
frame)` and is given relative to the exposure.

`response_dynamics.mat` holds `d(timepoint, concentration, series)` with `t` the time vector and
`t_drug` the exposure time; series 1–3 are ΔmexY, 4–6 WT and 7–9 ΔmexZ, each an independent culture.

`other_drugs.mat` holds `data(condition, drug, timepoint)`, where condition 1 is the no-drug
control and condition 2 the exposed culture, with `drug_names`, `drug_class`, `panel`,
`concentration_ug_ml` (a 2 × 4 matrix matching `condition` and `drug`) and `time`, already relative
to the exposure.

`response_dynamics_ipcd.mat`, `mic_ipcd.mat` and `mic_labstrains.mat` each hold a single struct
`data` whose fields are documented in the matching Excel README sheet. IPCD numbers 5000 and 5001
stand for PAO1 and PA14.

## Known gaps

* The plate behind Fig 4G–J held a 12-point gradient for each of the four drugs, but those
  concentrations were not recorded. `other_drugs.mat` therefore contains only the curves whose
  concentration is known: the no-drug control and the one exposed concentration plotted in each
  panel, read from the published figure. The unlabelled remainder of the gradient is not included.
* The RT-qPCR data behind Appendix Fig S4 is held separately in `code/SI/Fig S4/`.
* `Fig 1/data.mat` is a WT-only working copy of `microfluidics.mat`. Its `r`, `c`, `x` and `d` are
  identical to the WT slice; `a` is re-zeroed to a different reference frame and `g` and `m` differ
  by small amounts. `microfluidics.mat` is the authoritative version.
