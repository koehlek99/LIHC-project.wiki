edgeR moderates the dispersion estimate for each gene toward a common estimate across all genes, or toward a local estimate from genes with similar expression strength, using a weighted conditional likelihood. BBSeq models the dispersion on the mean, with the mean absolute deviation of dispersion estimates used to reduce the influence of outliers. DSS uses a Bayesian approach to provide an estimate for the dispersion for individual genes that accounts for the heterogeneity of dispersion values for different genes. baySeq and ShrinkBayes estimate priors for a Bayesian model over all genes, and then provide posterior probabilities or false discovery rates (FDRs) for differential expression.
DESeq2 integrates methodological advances with several novel features to facilitate a more quantitative analysis of comparative RNA-seq data using shrinkage estimators for dispersion and fold change. DESeq2 effectively controlled type-I errors, maintaining a median false positive rate just below the chosen critical value in a mock comparison of groups of samples randomly chosen from a larger pool.
 
## Preprocessing

1. Quality assess and clean raw sequencing data
2. Align reads to a reference
3. Count the number of reads assigned to each contig/gene
4. Extract counts and store in a matrix
5. Create column metadata table 

### Steps in DESeq2

* Choose the design formula to run on raw counts (manual, rest is automated) [our presentation on linear models!].
* **Estimate size factors**: if you use _estimateSizeFactors()_, the it uses median of ratios method.
* **Estimate gene-wise dispersions**: DESeq2 dispersion estimates are inversely related to the mean and directly related to variance. Based on this relationship, the dispersion is higher for small mean counts and lower for large mean counts. The dispersion estimates for genes with the same mean will differ only based on their variance. Therefore, the dispersion estimates reflect the variance in gene expression for a given mean value. However, for low mean counts, the variance estimates have a much larger spread; therefore, the dispersion estimates will differ much more between genes with small means.
* Fit Curve to gene-wise dispersion estimates.
* Shrink gene-wise dispersion estimates toward the values predicted by the curve
* GLM fit for each gene.
 
## References 

* Love, M.I., Huber, W. & Anders, S. Moderated estimation of fold change and dispersion for RNA-seq data with DESeq2. Genome Biol 15, 550 (2014). https://doi.org/10.1186/s13059-014-0550-8 
* http://bioconductor.org/packages/devel/bioc/vignettes/DESeq2/inst/doc/DESeq2.html
* https://bioc.ism.ac.jp/packages/2.14/bioc/vignettes/DESeq2/inst/doc/beginner.pdf
* https://lashlock.github.io/compbio/R_presentation.html
* https://genviz.org/module-04-expression/0004/02/01/DifferentialExpression/
* https://hbctraining.github.io/DGE_workshop/lessons/04_DGE_DESeq2_analysis.html
* https://github.com/hamidghaedi/RNA-seq-differential-expression
* https://github.com/BarryDigby/TCGA_Biolinks/blob/master/TCGA_Biolinks.Rmd 