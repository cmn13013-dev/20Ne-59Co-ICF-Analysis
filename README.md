# 20Ne-59Co-ICF-Analysis
# PACE4-Based Complete Fusion Exclusion Analysis

## 20Ne + 59Co System

**Manuscript:** PACE4-Based Channel-by-Channel Exclusion Analysis of Fusion Mechanisms in the 20Ne + 59Co System at 62.9–150.2 MeV

**Authors:** Ntumba Lobo, Ashok Kumar Chaubey, Edmond Phuku Phuati, Jérémie Muswema, Patrick Dedetemo Kimilita

**Journal:** Nuclear Physics A

---

## Overview

This repository contains supplementary materials for the manuscript on complete fusion (CF) and incomplete fusion (ICF) analysis in the 20Ne + 59Co system.

## Data Source

All experimental cross-section data are from the EXFOR database:
- **Reference:** D. Singh et al., Phys. Rev. C 83, 054604 (2011)
- **EXFOR entries:** D6185002–D6185004, D6185009–D6185010, D6185016, D6185019
- **Access:** https://www-nds.iaea.org/exfor

## Computational Codes

1. **PACE4** (Complete Fusion)
   - A. Gavron, Phys. Rev. C 21, 230 (1980)
   - Bass model with a = A/10

2. **COMPLET** (Pre-equilibrium)
   - J. Ernst, Institute for Solid State and Nuclear Physics, Germany, 1997
   - Parameters: K = 16, n₀ = 20, MFP = 1

## Reproducibility

All results reported in the manuscript are reproducible using:
- Experimental data from EXFOR (publicly available)
- PACE4 and COMPLET with parameters documented in input files
- Standard nuclear physics methodology

## Contents

- `PACE4_inputs/` - Example PACE4 input files
- `COMPLET_inputs/` - Example COMPLET input files
- `EXFOR_data.txt` - EXFOR database reference information

## Key Results

- **61Cu:** σ_CF/σ_exp = 0.7–19.4% (VERY STRONG ICF)
- **72As:** σ_CF/σ_exp = 14.6–19.0% (STRONG ICF, threshold-sensitive)
- **CF channels:** R = 0.71–0.94 (CONFIRMED)

## Contact

For questions about methodology or data: ntumbalobo1988@gmail.com

## License

Creative Commons Attribution 4.0 (CC-BY-4.0)
