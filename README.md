# Integrative Transcriptomic and Explainable AI Analysis Reveals Novel Peripheral Biomarkers of Parkinson's Disease

![Study Workflow](11_Figures/simple_workflow.png)

---

![Python](https://img.shields.io/badge/Python-3.10+-blue)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-LASSO%20%7C%20RF%20%7C%20XGBoost-orange)
![Explainable AI](https://img.shields.io/badge/XAI-SHAP-green)
![Validation](https://img.shields.io/badge/Validation-Multi--Cohort-success)
![Status](https://img.shields.io/badge/Status-Manuscript%20Submitted-brightgreen)

---

# 📖 Published Article

**Sanskar Badgujar**

**Integrative Transcriptomic and Explainable AI Analysis Reveals Novel
Peripheral Biomarkers of Parkinson's Disease**

**Journal of Bioinformatics and Systems Biology**

-   Year: 2026
-   Volume: 9
-   Issue: 3
-   Pages: 96--107
-   DOI: 10.26502/jbsb.5107114 (activation may lag temporarily)

Published PDF:
https://cdn.fortunejournals.com/articles/integrative-transcriptomic-and-explainable-ai-analysis-reveals-novel-peripheral-bioma-10012.pdf

---

## Overview

Parkinson's disease (PD) is a progressive neurodegenerative disorder characterized by the degeneration of dopaminergic neurons and the accumulation of α-synuclein pathology. Early diagnosis remains challenging, highlighting the need for reliable blood-based biomarkers.

The project is an end-to-end transcriptomic biomarker discovery framework integrating differential expression analysis, systems biology, machine learning, explainable artificial intelligence, independent external validation, and meta-analysis to identify reproducible peripheral biomarkers associated with Parkinson's disease.

Using publicly available GEO transcriptomic datasets, this study identified a machine learning-derived biomarker signature and validated candidate biomarkers across independent cohorts.

---

# Key Findings

Three biomarkers demonstrated the strongest reproducibility across independent cohorts and retained significant pooled effect sizes during meta-analysis:

| Gene | Combined Cohen's d | 95% Confidence Interval |
|--------|--------:|--------:|
| **VMO1** | 0.388 | 0.205 – 0.572 |
| **GYS2** | -0.333 | -0.516 – -0.149 |
| **CACNA1D** | 0.324 | 0.141 – 0.507 |

### Meta-analysis Summary

![Meta Analysis](13_Result/Figure_MetaAnalysis_ForestPlot.png)

---

# Discovery Cohort

| Dataset | PD | Control | Total |
|----------|----------:|----------:|----------:|
| GSE6613 | 205 | 233 | 438 |

Platform: GPL96

---

# External Validation Cohorts

| Dataset | PD | Control |
|----------|----------:|----------:|
| GSE22491 | 10 | 8 |
| GSE54536 | 5 | 5 |
| GSE72267 | Independent Validation Cohort |

---

# Analytical Workflow

### Data Processing
- Probe annotation
- Gene mapping
- Expression matrix generation
- Quality control

### Differential Expression Analysis
- Welch's t-test
- Benjamini-Hochberg FDR correction
- Significant DEG identification

### Functional Enrichment
- Gene Ontology (GO)
- KEGG Pathway Analysis
- Reactome Analysis
- Gene Set Enrichment Analysis (GSEA)

### Network Biology
- STRING
- Cytoscape
- cytoHubba MCC
- MCODE clustering

### Machine Learning
- LASSO Logistic Regression
- Random Forest
- XGBoost
- Recursive Feature Elimination
- Nested Cross Validation
- Bootstrap Stability Analysis

### Explainable AI
- SHAP feature attribution
- Feature importance ranking
- Model interpretability

### Validation
- Independent external cohorts
- Effect size replication
- Fixed-effect meta-analysis

---

# Machine Learning Performance

The optimized LASSO classifier demonstrated the strongest overall performance.

| Metric | Value |
|----------|----------:|
| ROC-AUC | 0.773 |
| Accuracy | 70.5% |
| Precision | 0.710 |
| Recall | 0.648 |
| F1 Score | 0.678 |

### ROC Curve Comparison

![ROC Comparison](06_Machine_Learning/Model_Comparison/Figure_ROC_Comparison.png)

---

# Explainable AI Analysis

SHAP was used to interpret model predictions and identify the most influential biomarkers contributing to classification performance.

![SHAP Summary](06_Machine_Learning/SHAP/SHAP_Summary.png)

---

# Differential Expression Analysis

Significant transcriptional alterations were identified between Parkinson's disease and control samples.

![Volcano Plot](11_Figures/Figure1_VolcanoPlot.png)

---

# Functional Enrichment Analysis

### Gene Ontology Biological Processes

![GO Biological Process](11_Figures/GO_BP_Barplot.png)

### KEGG Pathway Analysis

![KEGG Pathway Analysis](11_Figures/KEGG_Barplot.png)

---

# Final 16-Gene Signature

- MYO7B
- LINC00263
- BLACAT1
- LOC644656
- COL6A2
- EPHX4
- CACNA1D
- VMO1
- GYS2
- CCDC50
- INSC
- KIAA0020
- PCAT19
- TGIF2LY
- MGC40069
- USB1

---

# Repository Structure

```text
ParkinsonXAI
│
├── 01_Data
│   └── DATASET_LINK.md
│
├── 02_Preprocessing
│   └── gene_expression_matrix.csv
│
├── 03_DEG
│   ├── DEG_Gene_List.txt
│   ├── deg_results.csv
│   ├── significant_DEGs.csv
│   └── strict_DEGs.csv
│
├── 04_Enrichment
│   ├── GO_BP_results.csv
│   ├── KEGG_results.csv
│   ├── GSEA/
│   └── Metascape/
│
├── 05_PPI
│   ├── STRING/
│   ├── Cytoscape/
│   ├── cytoHubba/
│   └── MCODE/
│
├── 06_Machine_Learning
│   ├── Bootstrap/
│   ├── LASSO/
│   ├── Model_Comparison/
│   ├── NestedCV/
│   ├── RandomForest/
│   ├── SHAP/
│   └── XGBoost/
│
├── 07_Final_Biomarkers
│
├── 08_Figures
│
├── 09_Saved_Objects
│
├── 09_Validation
│
├── 10_MetaAnalysis
│
├── 11_Figures
│
├── 11_Manuscript
│
├── 12_Exploration_Tools
│
├── 13_Result
│
├── requirements.txt
└── README.md
```

---

# Reproducibility

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Required Software

- Python ≥ 3.10
- Jupyter Notebook or Google Colab
- Cytoscape
- STRING Database

---

# Data Availability

All datasets used in this study are publicly available from the NCBI Gene Expression Omnibus (GEO).

- GSE6613
- GSE22491
- GSE54536
- GSE72267

Dataset links are provided in:

```text
01_Data/DATASET_LINK.md
```

---

# Manuscript

Manuscript location:

```text
11_Manuscript/Manuscript.docx
```

Title:

**Integrative Transcriptomic and Explainable AI Analysis Reveals Novel Peripheral Biomarkers of Parkinson's Disease**

---

# Results Directory

Final validated outputs are available in:

```text
13_Result/
```

Key files:

- Validated_Biomarkers_Final.csv
- Replicated_Biomarkers.csv
- Table1_Validated_Biomarkers.csv
- Table2_ExternalValidation.csv
- Figure_MetaAnalysis_ForestPlot.png

---

# Disclaimer

The biomarkers reported in this repository are candidate biomarkers identified through computational analyses and require further experimental and clinical validation before clinical implementation.

This repository is intended for research and educational purposes.

---

# Author

**Sanskar Badgujar**

Independent Researcher

Mumbai, Maharashtra, India

Email: originalyouva@gmail.com

---

# Citation

```bibtex
@article{Badgujar2026,
  author={Sanskar Badgujar},
  title={Integrative Transcriptomic and Explainable AI Analysis Reveals Novel Peripheral Biomarkers of Parkinson's Disease},
  journal={Journal of Bioinformatics and Systems Biology},
  year={2026},
  volume={9},
  number={3},
  pages={96--107},
  doi={10.26502/jbsb.5107114}
}
```"# ParkinsonXAI-Blood-Biomarker-Discovery-Using-Explainable-AI" 
