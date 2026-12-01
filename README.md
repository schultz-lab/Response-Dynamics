# Response-Dynamics

Data and analysis code for:

**Heterogeneity during induction of resistance delays *Pseudomonas aeruginosa* recovery from
antibiotic exposures.**
D. Ritz, E. Perera, D. Kook, R. Martin, M. Bush, J. Villagrana, Y. Deng, D. Schultz.
*Molecular Systems Biology* (2026).

This repository contains everything needed to reproduce every panel of the paper from the raw
measurements: the single-cell microfluidic traces, the continuous-culture (chemostat) runs, the
96-well Response Dynamics and MIC/IC50 growth curves for the 49-strain panel, the *mexZ* sequence
analysis, and the phylogenetic comparative analysis.

## Requirements

- MATLAB for all figure scripts, curve fitting, statistics
- R for phylogenetic independent contrasts

Each script is self-contained and reads the data files sitting in its own folder.

## How to run

Each figure has its own folder, and each panel has its own script, named after the
panel it produces. To reproduce a panel, run the script with no arguments. The data each script 
needs is in the same folder.

### Folder map

data  | the raw datasets behind the paper and `readme.rtf` describing the variables
Fig 1 | single-cell microfluidic analysis of the WT response (`Fig1D`–`Fig1N`)
Fig 2 | WT vs ΔmexZ vs ΔmexY single-cell comparison (`Fig2B`–`Fig2G`)
Fig 3 | chemostat monocultures and competitions (`Fig3B`–`Fig3G`)
Fig 4 | Response Dynamics assay on the three lab strains
Fig 5 | the 49-strain panel
SI    | Appendix figures; MIC analysis of the panel; responses to other drugs.

### Helper functions

* `growthanddelay.m` — takes a plate-reader dataset and returns, for every well, the delay in
  reaching one doubling after the exposure and the steady-state growth rate of the recovered
  population.
* `resistances.m` — fit delay and growth rate as functions of drug concentration and return the 
  concentrations at which the delay reaches one pre-drug doubling time (dynamic resistance) and the 
  growth rate falls to half of the pre-drug rate (steady-state resistance).
* `ritzStar*.m` — add significance annotations to a finished plot.
* `infogain.m` — information gain of splitting the single-cell population on an attribute, used for
  the predictive-power curves.

### Phylogenetic analysis (run in this order)

1. `Fig5C.m` — computes dynamic and steady-state resistance for all 49 strains and
   writes `resistances.csv`.
2. Assemble `contrasts/resistances.csv`, which is the input to the contrasts: one row
   per strain, with the binary *mexZ* truncation call, the alignment score, dynamic and steady-state
   resistance and their ratio. The resistance columns are taken from step 1.
3. `contrasts/PICs.R` — computes orthonormal phylogenetic independent contrasts on the pruned MLST 
   tree `PA_tree_pruned.tree`, drops the contrasts that are zero by construction (those computed 
   within clades invariant for the binary trait), and writes `pics_binary.csv` (21 retained contrasts) 
   and `pics_cont.csv` (all 48 contrasts).
4. `Fig5DE.m` — regresses the contrasts through the origin and produces 'Fig 5D', 'Fig 5E'
   and the panels of Appendix 'Figure S18'.

## Citation

If you use this code or these data, please cite the paper above.
