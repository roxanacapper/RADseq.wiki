GATK Overview
===
1.  Local realignment around indels
2.  First-pass UnifiedGenotyper on individuals
3.  Base quality score recalibration (BQSR)
4.  Second-pass multi-sample UnifiedGenotyper
5.  Variant quality score recalibration (VQSR) (optional)
6.  Final vcf filtering - Include all genotyped bases or variants only?

Local realignment around indels:
===
1.  Find intervals for local realignment around indels (GATK): `java -Xmx8g -jar GenomeAnalysisTK.jar -I sample.rg.bam -R genome.fasta -T RealignerTargetCreator -o sample.intervals`
2. Realign individual files around those positions: `java -Xmx8g -jar GenomeAnalysisTK.jar -I sample.rg.bam -R genome.fasta -T IndelRealigner -targetIntervals sample.intervals -o sample.realigned.bam`

First-pass UnifiedGenotyper on individuals
===
1. Do a first-pass UnifiedGenotyper run on each INDIVIDUAL sample: `java -Xmx8g -jar GenomeAnalysisTK.jar -nct 4 -nt 4 -R genome.fasta -T UnifiedGenotyper -I sample.realigned.bam -o sample.UG_first-pass.vcf`

BQSR
===
1.  Extract the 90th percentile and above of those identified SNPs (must be in top 90 percentile for both QUAL and QC scores): `find_top_percentile.pl sample.UG_first-pass.vcf 90 90 sample.top_snps.vcf`
2.  Reorder this new top_snps.vcf file to match the order of the genome (GATK is picky): `reorder_vcf_to_match_genome.pl genome.fasta sample.top_snps.vcf sample.top_snps.reordered.vcf`
3. Use the top_snps.vcf to make a bqsr.grp file: `java -Xmx8g -jar GenomeAnalysisTK.jar -T BaseRecalibrator -I sample.realigned.bam -R genome.fasta -knownSites sample.GATK.top_snps_reordered.vcf -o sample.recalib_data.grp`
4. Use the bqsr.grp file to reprint a recalibrated bam file: `java -Xmx8g -jar GenomeAnalysisTK.jar -T PrintReads -R genome.fasta -I sample.realigned.bam -BQSR sample.recalib_data.grp -o sample.bqsr_recalib.bam`

Second-pass multi-sample UnifiedGenotyper
===
Calling variants across all samples.  **Discuss the benefits to using all samples to inform genotypes for each individual**

1.  Do a second-pass, multi-sample UnifiedGenotyper run for all individuals: `java -Xmx24g -jar ../GenomeAnalysisTK.jar -nct 4 -nt 4 -R genome.fasta -T UnifiedGenotyper -I sample.bqsr_recalib.bam -I sample2.bqsr_recalib.bam -o GATK.raw_snps.vcf`

VQSR
===
**Note**: -- optional; **discuss benefits and disadvantages of using VQSR at all**.

1.  Extract the 90th percentile of SNPs from this population-wide vcf for VQSR training: `find_top_percentile.pl GATK.raw_snps.vcf 90 90 GATK.raw.top_90_snps.vcf`
2.  Reorder SNPs in the top_vcf file to match the order in the genome file: `reorder_vcf_to_match_genome.pl genome.fasta GATK.raw.top_90_snps.vcf GATK.raw.reordered_top_90_snps.vcf`
3.  VQSR VariantRecalibrator - use these "true SNPs" to train VQSR: `java -Xmx20g -jar GenomeAnalysisTK.jar -T VariantRecalibrator -nt 4 -R genome.fasta -input GATK.four_pops.raw_snps.vcf -resource:top90p_snps,known=true,training=true,truth=true,prior=10.0 GATK.raw.reordered_top_90_snps.vcf -recalFile vqsr.output.recal --tranches_file vqsr.output.tranches -mode SNP -rscriptFile vqsr.output.plots.R -an QD -an HaplotypeScore -an MQRankSum -an ReadPosRankSum`   
4.  VQSR ApplyRecalibration for SNPs only, not INDELS: `java -Xmx20g -jar GenomeAnalysisTK.jar -T ApplyRecalibration -nt 4 -R genome.fasta -input GATK.raw_snps.vcf --ts_filter_level 99.0 -tranchesFile vqsr.output.tranches  -recalFile vqsr.output.recal -mode SNP -o UnifedGenotyper.post-vqsr_snps.vcf`
5.  Sanity check: visualize a few of these SNPs in [IGV](http://www.broadinstitute.org/igv/) 
6.  Determine what cut-off values to use for filtering SNPs based on VQSR results

Final vcf filtering
===
This is indeed subjective.  **discuss**

Note: for some downstream applications it's really important to have GATK print ("emit") all confidently genotyped bases, not just a list of all SNPs.  You can always extract variants_only for other applications and have two files to work with (see scripts `vcf_extract_polymorphic_sites.pl` and `remove_monomorphs_from_vcf.pl`) but if you try to calculate Tajima's D or pi or a few other things using SNPs only you'll regret it.

### Extracting variant-only sites from an all_genotyped.vcf file:

1.  `vcf_extract_polymorphic_sites.pl` extracts all loci that have an alternate allele (any alternate allele); i.e., anything other than '.' in the ALT column of the vcf.
2.  `remove_monomorphs_from_vcf.pl` goes into the vcf with alternate alleles only and removes loci that are monomorphic for that alternate allele.  