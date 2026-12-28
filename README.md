# Comparative cluster analysis

Jessala A. Grijalva

This code compares five clustering algorithms using the 2006 Latino National Survey. It covers sample preparation, imputation, model fitting and in-sample diagnostics for the cluster methods project. The [APSA working paper](https://doi.org/10.33774/apsa-2026-3lm69-v2) is an earlier release. Its archived respondent assignments, bootstrap and cross-validation analyses are outside the scope of this workflow. The [acculturation measurement study](https://github.com/jagrijalva/acculturation-pgi) is a separate analysis.

## Run the analysis

1. Obtain the R distribution of [ICPSR Study 20862](https://www.icpsr.umich.edu/web/ICPSR/studies/20862), dataset 3. Create the folder `data/raw` under the project root and place `20862-0003-Data.rda` there. Keep the distributed object name `da20862.0003` and its original factor labels. Survey data and respondent-level outputs are excluded from this repository.
2. Open `acculturation-cluster.Rproj` or work from the repository root. Install R, Quarto and XeLaTeX. Install the R dependencies once.

```r
install.packages(c("pacman", "here", "dplyr", "tidyr", "mice", "stringr",
                   "tibble", "knitr", "ggplot2", "mclust", "cluster",
                   "e1071", "dbscan", "fpc", "scales", "rmarkdown"))
```

3. Render the analysis.

```sh
quarto render cluster-analysis.qmd --to pdf
```

The report is `cluster-analysis.pdf`. The preparation step passes `lns_clean` directly to the estimation step in memory. No precomputed data files or other repositories are needed.

## Sample and checks

The starting file has 8,634 respondents. The birthplace and naturalization filter retains 4,792. Seven lack a generation classification under the coding rule, leaving 4,785. The filter does not test whether a respondent cast a ballot. Each retained respondent has equal weight.

American identity, cultural identity, Spanish retention, distinct culture and English learning enter the cluster models. Cultural identity averages the available regional and Latino identity responses. Predictive mean matching uses five completions and 20 iterations with seed 500. The analysis uses the first completed dataset. The five indicators are standardized across retained respondents.

The report compares k-means, Gaussian mixtures with EEV covariance, fuzzy c-means and Ward hierarchical clustering for two through five clusters. DBSCAN uses five minimum points and five neighborhood radii. Randomized fits use seed 2500. Cluster numbers have no fixed substantive meaning across algorithms.

The reference run used R 4.5.3 and Quarto 1.10.19. It yielded 4,785 distinct case identifiers, five complete indicators and 323 distinct response profiles before standardization. The report lists R package versions. Imputations and cluster assignments may vary across software versions.

## Which results to expect

This workflow re-estimates the models from the original survey file. The four-component Gaussian mixture produced group sizes of 136, 3,441, 418 and 790 in the reference run. A legacy comparison in the project listed 433, 705, 378 and 3,269. These partitions differ even after reordering the labels. Use the fitted sizes in this report only for this workflow. Reproduction of the earlier working paper’s exact assignments requires separate verification of its archived input and specification.
