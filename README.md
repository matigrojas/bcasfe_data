# Cancer Microarray Gene Expression Datasets

This repository provides the cancer microarray gene expression datasets used in the experimental evaluation of **BCASFE**, a memetic feature selection algorithm that combines the Blood Coagulation Algorithm (BCA) with the Simple, Fast, and Efficient (SFE) feature selection strategy.

The datasets are made available to support reproducibility, facilitate comparisons with other feature selection methods, and encourage further research on gene selection for cancer classification.

## Repository contents

The repository contains 15 cancer microarray datasets covering different cancer types and classification scenarios.

| # | Dataset |
|---|---|
| 1 | Adenocarcinoma |
| 2 | ALLAML |
| 3 | ALLAML_3c |
| 4 | Bladder_Cancer |
| 5 | Breast |
| 6 | Colon_Tumor |
| 7 | DLBCL |
| 8 | Leukemia |
| 9 | Prostate |
| 10 | Prostate_Tumor |
| 11 | CNS |
| 12 | Lung |
| 13 | Lung_LOOV|
| 14 | MLL |
| 15 | SRBCT |

## Dataset description

The datasets contain gene expression measurements associated with different cancer types. Each dataset consists of a feature matrix, representing gene expression levels, and a corresponding set of class labels.

These datasets vary in terms of:
- Number of samples.
- Number of genes (features).
- Number of target classes.
- Cancer types and classification tasks.

Such diversity provides a suitable benchmark for evaluating feature selection algorithms under different high-dimensional classification scenarios.

## Data organisation

The repository is organised as follows:

```text
.
├── Adenocarcinoma/
├── ALLAML/
├── ALLAML_3c/
├── bladderGSE89/
├── Breast2/
├── Colon_Tumor/
├── DLBCL/
├── Leukemia/
├── Prostate/
├── Prostate_Tumor/
├── CNS/
├── Lung/
├── MLL/
└── SRBCT/
└── README.md
```

*Note: The directory structure above illustrates the organisation of the repository. Adapt it to the actual file structure if necessary.*

## Usage

The datasets can be used to evaluate gene selection algorithms and machine learning classifiers for cancer classification.

Users should ensure that preprocessing operations, feature selection, and model evaluation are performed appropriately to avoid data leakage. In particular, data-dependent preprocessing steps should be fitted exclusively on the training data within each validation split.

## Reproducibility

These datasets were used in the experimental evaluation reported in the associated BCASFE publication. For details regarding the experimental protocol, preprocessing procedures, classification models, evaluation metrics, and parameter settings, please refer to the corresponding research article.

## Data sources and references

The datasets originate from previously published cancer gene expression studies and publicly available repositories.