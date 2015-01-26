Goals here: 

1.  Find Fst values per locus, then identify outlier loci (permutation, bootstrapping) and annotate those regions of the genome.
2.  Make a figure with Fst values (smoothed + permuted background levels) against contigs lined up in the correct order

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

- Not necessary to smooth/permute/etc these results.  False discovery rates (FDR) can be calculated with packaged scripts (plot_R.r)

1.  Extract population pairs from all_pops.vcf: 
      1.  `extract_two_pops_from_vcf.pl`
      2.  `remove_monomorphs_from_vcf.pl`  (**why is this important?**  i.e., including many data points of Fst = 0 will for sure bias the averages lower.  see email correspondence.)
2.  Convert vcf to a bayescan-formatted file (Note: be careful if you go from vcf straight to bayescan!  You might lose your population distinctions and they may be combined into one giant pop with really weird Fst results!)
      1.  Convert vcf to genepop to retain pop tags: `vcf2genepop.pl vcf='KxM.var.vcf' pops=K,M > KxM.var.genepop`
      2.  Convert genepop to bayescan: `java -jar PGDSpider2-cli.jar -inputfile KxM.vcf -inputformat GENEPOP -outputfile KxM.bayescan -outputformat GESTE_BAYE_SCAN -spid genepop2bayescan.spid`
3.  Run bayescan: `bayescan_2.1 KxM.bayescan -threads 12`
4.  While BayeScan is running, translate the locus numbers to the locus names, which are inherently more useful for downstream applications.  Luckily this is pretty easy -- just transpose the locus line in the genepop file into a column and split up chrom/pos.  Do this for EACH pop pair -- the contig name/positions ARE different among files due to the `remove_monomorphs_from_vcf.pl` step.)  Here is a stupid script to just do this for you without any knowledge of awk, etc.: 
     1.  Make key: `match_genepop_locus_names_to_bayescan_index.pl in.genepop out.key`
5.  Identify outliers in [R] using scripts packaged with BayeScan:
      1.  run full `plot_R.r` to source it
      2.  `kxm <- plot_bayescan('KxM.baye_fst.txt',0,FDR=0.05)`
      3.  `write(kxm$outliers,file="KxN.outliers",ncolumns=1)`
      4.  Match outliers to key: `bayescan_key_lookup.pl KxM.key KxM.outliers`
6.  There you go!  Outliers.  

***

### Weighted sliding windows

Fst = (p1 – p2)^2 / (4 pBar qBar)

1.  Extract population pairs from all_pops.vcf: 
      1.  `extract_two_pops_from_vcf.pl`
      2.  `remove_monomorphs_from_vcf.pl`
1.  Calculate Fst per locus: `vcf2fst_per_locus.pl`
2.  Smooth those initial values (this file will be your data) (window = 100000, step = 100000, 6sigma = 77 SNPs): `fst2gauss_v2.pl`
3.  Permute the **raw** values however many times (10,000x) (this file will be your background): `permute_fst.pl`
4.  Smooth each permutation: `smooth_permuted_fsts.pl`
5.  Read output of that file into [R] and check the resolution of the distribution. (1000x isn't as resolved as would be nice; try 10,000x)
6.  Calculate p-values for each permutation: `fst_pvalues.pl`
7.  Adjust p-vals for FDR rate (Benjamini-Hochberg) in [R]: `p.adj <-p.adjust(pvals$V3,"BH",length(pvals$V3))`
8.  Extract contigs that remain significant after correction in perl: `fst_sig_pvals.pl`

***

### vcftools

Quick, simple Fst calculation per locus