### How are the populations connected? 

1. STRUCTURE for a visualization of connectivity
     * Consideration: to filter SNPs by minor allele frequency or not?
     * To use all (mostly neutral) SNPs or to use only previously-identified outlier SNPs?
     * Use a subset of SNPs for computational efficiency
2. Global Fst vs. distance (Isolation by Distance) graphing and significance

***

### STRUCTURE

Filler

***

### Isolation By Distance (Fst vs. distance)

##### Things you need:

1.  Global Fst between each population pair
2.  Distances between each population pair

There are many different ways to calculate Fst, but two common methods that I've played with are **BayeScan** (model-based Fst calculation) and **vcftools** (model-free calculation).  If you don't like those, there are other options up to and including writing your own script using your favorite formula, using sliding/weighted windows or not.  For my data, the BayeScan's averaged (global) Fst per population pair is mostly the same as vcftool's weighted Weir and Cockerham Fst, so maybe this choice isn't a big deal.

Things to consider: (**discuss**)

1.  **Model-free vs model-based choice**
2.  To **include outliers or not** when calculating global Fst?  On one hand those loci definitely drive Fst.  On the other hand, they by definition don't behave neutrally, so maybe they don't belong.

#### How to calculate global Fst:

BayeScan approach:

1.  Run BayeScan -- **details elsewhere**
2.  Identify outliers, if you're doing that: [R] scripts packaged with BayeScan
2.  Exclude outliers, if you're doing that: `extract_vcf_entries.pl YES/NO` -> `outliers_only.vcf, neutral_only.vcf`
3.  Average Fst over all (remaining) loci: `calc_global_bayescan_fst.pl`

Vcftools:

1.  Identify and 
2.  exclude outlier loci, if you're doing that
3.  Run vcftools directly on the vcf file: `vcftools --vcf KxM.var.vcf --weir-fst-pop K.pop --weir-fst-pop M.pop`
4.  Record weighted Weir and Cockerham Fst values.

##### Now that you have a single Fst value for each population pair:

Determine significance via a Mantel test - basically, this test permutes a supplied matrix of distances/Fst values to find if Fst is indeed correlated with distance; compares to the null expectation.  I found the [R] **ecodist::mantel** package to be useful for this.  

**Details**

##### Interpretation:

The Mantel test **r**=X value explains X% of the variation across your populations.
The **pval** is significance.  Lower is better, obvs.