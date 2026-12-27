# male-infertility-twas
# Prioritizing Candidate Genes for Male Infertility Using Testis-Specific TWAS and Biological Evidence

This repository contains the analysis scripts, pipelines, and workflows used to prioritize candidate genes for male infertility by integrating genetic associations and multidimensional biological evidence.

---

## 📌 Study Overview
- **GWAS Data:** FinnGen R12 (1,852 cases, 153,573 controls)
- **Transcriptomic Reference:** Testis-specific weights from GTEx v10 (Elastic Net and MASHR)
- **Analytical Pipeline:**
  1. Testis-specific TWAS
  2. Summary-data-based Mendelian Randomization (SMR) and HEIDI test
  3. Bayesian genetic colocalization analysis
  4. scRNA-seq and testicular expression validation (HISTA, Human Protein Atlas)
  5. Functional enrichment and PPI network analyses
  6. Robustness evaluation: bootstrap stability (2,000 iterations), permutation testing (1,000 iterations), and two-axis gene prioritization

---

## 📂 Repository Structure & Workflow

The scripts in this repository reflect the analytical workflow:
```text
├── 01_twas/
│   ├── run_twas_elasticnet.sh       # TWAS using Elastic Net weights
│   └── run_twas_mashr.sh            # TWAS using MASHR weights
│
├── 02_colocalization_smr/
│   ├── run_smr_heidi.sh             # SMR analysis and HEIDI pleiotropy test
│   └── run_coloc.R                  # Bayesian colocalization (coloc)
│
├── 03_single_cell_and_expression/
│   ├── single_cell_expression.R     # Testicular scRNA-seq analysis
│   └── expression_filtering.R       # HPA and tissue specificity filtering
│
├── 04_robustness_and_prioritization/
│   ├── bootstrap_stability.R        # Bootstrap rank stability (2,000 iterations)
│   ├── permutation_testing.R        # Permutation tests (1,000 iterations)
│   └── two_axis_prioritization.R    # Genetic vs. biological evidence integration
│
└── 05_enrichment_ppi/
└── pathway_ppi_analysis.R       # Pathway enrichment and network analysis
