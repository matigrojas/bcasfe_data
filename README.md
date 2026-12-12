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

## Data Sources and References

The datasets included in this repository were originally introduced or used in the following publications. These references provide the original scientific context for the cancer microarray datasets and should be acknowledged when using the corresponding data.

1. Golub, T. R., et al. (1999). Molecular classification of cancer: class discovery and class prediction by gene expression monitoring. *Science*, 286(5439), 531–537.

2. Armstrong, S. A., et al. (2002). MLL translocations specify a distinct gene expression profile that distinguishes a unique leukemia. *Nature Genetics*, 30(1), 41–47.

3. Díaz-Uriarte, R., and Alvarez de Andrés, S. (2006). Gene selection and classification of microarray data using random forest. *BMC Bioinformatics*, 7, 3. https://doi.org/10.1186/1471-2105-7-3

4. Dyrskjot, L., et al. (2003). Identifying distinct classes of bladder carcinoma using microarrays. *Nature Genetics*, 33(1), 90–96. https://doi.org/10.1038/ng1061

5. Shipp, M. A., et al. (2002). Diffuse large B-cell lymphoma outcome prediction by gene-expression profiling and supervised machine learning. *Nature Medicine*, 8(1), 68–74.

6. Alon, U., et al. (1999). Broad patterns of gene expression revealed by clustering analysis of tumor and normal colon tissues probed by oligonucleotide arrays. *Proceedings of the National Academy of Sciences*, 96(12), 6745–6750. https://doi.org/10.1073/pnas.96.12.6745

7. Zhu, Z., Ong, Y.-S., and Dash, M. (2007). Markov blanket-embedded genetic algorithm for gene selection. *Pattern Recognition*, 40(11), 3236–3248. https://doi.org/10.1016/j.patcog.2007.02.007

8. Fathi, H., et al. (2021). An efficient cancer classification model using microarray and high-dimensional data. *Computational Intelligence and Neuroscience*, 2021, 7231126. https://doi.org/10.1155/2021/7231126

9. Singh, D., et al. (2002). Gene expression correlates of clinical prostate cancer behavior. *Cancer Cell*, 1(2), 203–209.

10. Khan, J., et al. (2001). Classification and diagnostic prediction of cancers using gene expression profiling and artificial neural networks. *Nature Medicine*, 7(6), 673–679. https://doi.org/10.1038/89044

Please cite the original publications when using the corresponding datasets.