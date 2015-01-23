Goal here: find Fst values per locus, then identify outlier loci (permutation, bootstrapping) and annotate those regions of the genome.

Discuss:

1.  Fst definition, purpose, application, interpretation.  
2.  Model-based or model-free Fst calculation?  Do the two approaches converge?
3.  Population pair comparisons or compare all pops in one go?  You get different results out of those options.  But if your goal is to simply identify outliers by whatever method is possible then maybe just try every method.  

Here, we used:

1.  BayeScan as a model-based approach on all pops at once plus each pop pair,
2.  a homemade weighted sliding window method, also model-free (`vcf2fst_per_locus.pl`) and
3.  vcftools' Weir and Cockerham Fst as a model-free approach


***

### BayeScan

1.  Extract population pairs from all_pops.vcf:
2.  vcf to a bayescan-formatted file

***

### Weighted sliding windows

***

### vcftools

Quick, simple Fst calculation per locus