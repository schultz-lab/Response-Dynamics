# Data

Measurements behind the figures of:

**Heterogeneity during induction of resistance delays *Pseudomonas aeruginosa* recovery from
antibiotic exposures.** D. Ritz, E. Perera, D. Kook, R. Martin, M. Bush, J. Villagrana, Y. Deng,
D. Schultz. *Molecular Systems Biology* (2026).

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

## Layout of the `.mat` files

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
