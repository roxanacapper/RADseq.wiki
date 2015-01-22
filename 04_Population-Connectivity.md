### How are the populations connected? 

1. Global Fst vs. distance (Isolation by Distance) graphing and significance
2. [fastSTRUCTURE](http://rajanil.github.io/fastStructure/) for a visualization of connectivity using large SNP data sets (v. 1.0, Dec 2014)
     1. What data to use?  
          1. Neutral, outliers, both?
          2. Amount of data that fastSTRUCTURE can handle; how much improvement over regular STRUCTURE? 
          3. Filter SNPs by minor allele frequency?
     2. Directions for usage 
     3. Interpreting results 
3. ~~STRUCTURE~~ NOTE: this was the workaround before the development of fastSTRUCTURE.  For regular STRUCTURE, I was limited to about 1/18th of the total SNPs I had in hand, computationally.  However; I honestly didn't see any significant differences between using 3,000 SNPs (classic STRUCTURE) vs. 50,000 SNPs (fastStr)...  But, my populations are also pretty similar across the board, so maybe you'd get a huge increase in resolution for more complex situations.  More data is rarely a bad thing.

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

***

### fastSTRUCTURE

- What data to use?  
    - outliers vs neutral vs both
    - amount of data it can handle
    - MAF discussion
- Directions for use
- Interpretation of results

How-to:

1.  Note re: input file: fastStructure can't handle any header lines for the file, so remove that row of loci names!  
2.  fastStructure can only handle biallelic variants; check and remove any loci that have additional variants.  `vcf_remove_triallelics.pl`
3.  Convert vcf to genepop: `vcf2genepop.pl vcf=variants.vcf pops=K,M,Ni,O,S > variants.genepop`
4.  Convert genepop to structure format (generate .spid beforehand): `java -jar PGDSpider2-cli.jar -inputfile subset.genepop -inputformat GENEPOP -outputfile subset.structure -outputformat STRUCTURE -spid genepop2structure.spid`
3.  Run fastStructure on the file (all 50k SNPs), k=1..7, x5 each k: `python $WORK/RoxyTools/fastStructure/structure.py --input=variants.structure --format=str --output=var.k1_r1.out`
4.  Select the "best" k value according to the file root name: `python chooseK.py --input=var.out`
5.  Make some distruct plots (can supply labels via --popfile).  I have to do this locally.  `python /Applications/fastStructure/distruct.py -K 8 --input=var.out --output=K8 --popfile=labels.tab --title=K8`

***

### STRUCTURE
### NOTE: I **don't recommend** this approach for large SNP data sets.  See fastSTRUCTURE above for a better alternative.

STRUCTURE is a program that is good for visualizing population structure within a metapopulation.  **discuss** pros, cons, controversial usage, that some people really don't like this, etc.

Things to think about: 

1.  How many loci to include?  This is likely limited by the computational power available.  I had problems running STRUCTURE with more than 3,000 SNPs at a time, so the following includes directions for extracting a subset of SNPs from your main file.  It's not a bad idea to run STRUCTURE on a few different subsets to check for convergence as well.
2.  SNPs to include: 
     1.  _a mixture of outliers and neutral loci_: but STRUCTURE assumes neutrality, so maybe it's a bad idea to include outliers? 
     2.  _neutral loci only_
     3.  _outlier loci only_: Can you see gene trees or gene clusters/linked loci (yes, even in STRUCTURE which assumes zero linked loci), to reveal pop history, unusual patterns, anything else?  It's pretty likely that you'll see very strong structure because by definition these loci have different frequencies in each population... But, on the other hand, maybe something cool will fall out.  Not a bad idea to check this out at the very least; also, it runs pretty quickly because you probably have far fewer outliers than neutral loci.

Note:  For sure this is an inefficient approach, but it's a homemade approach that worked for me.  As always, feel free to optimize it for your own data and usages.

1.  Convert your vcf file into genepop format: `vcf2genepop.pl vcf=variants.vcf pops=K,M,N,O,S > variants.genepop`
2.  Split that genepop into pieces.  `genepop_split.pl variants.genepop 18 r`  (18 = number of pieces to subset into, 'r' = select loci randomly)
3.  Convert subset.genepop file into structure format with PGCSpider (remember, make your .spid file during an initial run of PGDSpider with the GUI): `java -jar PGDSpider2-cli.jar -inputfile subset.genepop -inputformat GENEPOP -outputfile subset.structure -outputformat STRUCTURE -spid genepop2structure.spid`
4.  Run STRUCTURE on the command line.  Depending on what you're doing, you'll likely run multiple values of K for multiple replicates. `structure -K 2 -i subset.structure -o subset_k2_r1.out`
5.  Run **CLUMPP**; see http://bodegaphylo.wikispot.org/Structure for a great resource
6.  Run **DISTRUCT**; see http://bodegaphylo.wikispot.org/Structure for a great resource

***