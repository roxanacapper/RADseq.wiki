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
      1.  `extract_two_pops_from_vcf.pl`
      2.  `remove_monomorphs_from_vcf.pl`  (**why is this important?  see email correspondence**)
2.  Convert vcf to a bayescan-formatted file:
      1.  `java -jar PGDSpider2-cli.jar -inputfile variants.vcf -inputformat VCF -outputfile variants.bayescan -outputformat GESTE_BAYE_SCAN -spid vcf2bayescan.spid`
3.  Run bayescan: `bayescan_2.1 KxM.bayescan -threads 12`
4.  While BayeScan is running, translate the locus numbers to the locus names, which are inherently more useful for downstream applications.  Luckily this is pretty easy -- just extract the chrom and pos columns from EACH vcf file for EACH pop pair (contig name and positions might be [are] different among files due to the `remove_monomorphs_from_vcf.pl` step.)  Here is a stupid script to just do this for you without any knowledge of awk, etc.: `vcf_extract_chrom_pos.pl`
5.  (waiting while running)

***

### Weighted sliding windows

1.  Calculate Fst per locus with Kirkpatrick's equation: Fst = (p1 – p2)^2 / (4 pBar qBar).  Nothing fancy, just a straight-up Fst calculation per line of the vcf file.  You get to add weighted sliding windows later, then permute etc. to find significance after that. `vcf2fst_per_locus.pl`

***

### vcftools

Quick, simple Fst calculation per locus