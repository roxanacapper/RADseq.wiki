Goal here: find Fst values per locus, then identify outlier loci (permutation, bootstrapping) and annotate those regions of the genome.

Discuss:

1.  Fst definition, purpose, application.  
2.  Model-based or model-free Fst calculation?  Do the two approaches converge?
3.  Population pair comparisons or compare all pops in one go?  You get different results out of those options.  But if your goal is to simply identify outliers by whatever method is possible then maybe just try every method.

Here, we used:

1.  BayeScan as a model-based approach,
2.  vcftools' Weir and Cockerham Fst as a model-free approach and
3.  a homemade sliding window method, also model-free (`vcf2fst_per_locus.pl`)

### BayeScan

1.  vcf to a bayescan-formatted file