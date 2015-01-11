Overview
===

What do you do with sequence data fresh off the machine?  How do you go from raw data to SNP genotypes?

This tutorial assumes that you have a genetic reference for mapping; it doesn't cover __de novo__ mapping and genotyping.  For that, I think Misha Matz has a nice resource: http://sourceforge.net/projects/denovo2brad/

This tutorial also assumes that your individual samples are already separated out from the total sequence run by barcodes.  Directions to do this can be found elsewhere if your sequencing center didn't do it for you.

1.  Trimming raw sequences to remove adaptor seqs and low quality bases.
2.  Selecting a mapping algorithm
2.  Prepare the genomic resource for mapping

***

Trimming raw sequences:
===

Things to consider:
     - To require the restriction site within each read?
     - To remove or retain the first two and last two bases from each read?  We found an overabundance of SNPs in position 2 and 35 when using certain combinations of mappers/genotypers but not with other combinations.  Suspicious!  Check your data to see if you have this issue or not.

The following requires each sequence to have the forward or reverse restriction site within each retained read.  Removes the adaptor sequence 'AGATCGGAAGA' from the seqs plus low-quality bases.  See the fastx_toolkit docs for more information.  **Note**: other people in the field trim differently.  Should you require each read to have the restriction site or not?  Enzymes are generally quite faithful to their restriction site, but well-supported variants can and do occur in the 6-base recognition site for Type II B enzymes.

Requires fastx_toolkit, trim2bRAD.pl

For each sample:
1. `module load fastx_toolkit`
2. `trim2bRAD.pl sample.fastq '.{12}CGA.{6}TGC.{12}|.{12}GCA.{6}TCG.{12}' 'AGATCGGAAGA' 0 | fastq_quality_filter -Q33 -q 20 -p 90 > sample.trim`

- Convert .sam to .bam: `samtools view -bS -q 20 -o sample.bam sample.sam` 
- Sort .bam: ` samtools sort sample.bam sample.sorted`
- Add individual read groups (Picard) (required for GATK): `java -Xmx 8g -jar AddOrReplaceReadGroups.jar INPUT=sample.sorted.bam OUTPUT=sample.rg.bam RGID= RGLB= RGPL= RGPU= RGSM=`
- Index: `samtools index sample.rg.bam`
- Find intervals for local realignment around indels (GATK): java -Xmx8g -jar GenomeAnalysisTK.jar -I sample.rg.bam -R genome.fasta -T RealignerTargetCreator -o sample.intervals`
- Realign individual files around those positions: `java -Xmx8g -jar GenomeAnalysisTK.jar -I sample.rg.bam -R genome.fasta -T IndelRealigner -targetIntervals sample.intervals -o sample.realigned.bam`
- 






Which mapper to use?
===
- Bowtie 0.12.8: 
     - does not support gapped reads.  This could be nice if you want to, you know, ignore real biology and real indels, but could also lead to lots of mis-called SNPs...  (imagine if you have a true indel and ignore it; you'll get a string of "SNPs" immediately downstream, which could be spuriously retained in your analysis.  Also, this problem could be exacerbated in Type IIB RAD because of the short reads and lack of flanking sequences around the cut sites.
     - Possibly forces SNP artifacts by mapping suboptimal reads.  It looks like we get many mis-mapped reads rather than non-mapped reads.
     - GATK doesn't like BT1.  "Bowtie doesn't calculate mapping quality values, so it prints 255 to the MAPQ field of the sam file if the read aligns or 0 otherwise."  GATK requires this information.  See http://seqanswers.com/forums/showthread.php?t=10594 and  http://seqanswers.com/forums/showthread.php?t=3142 .  
- Bowtie2: Pretty solid, all-around mapper that does consider indels.
- BWA: Quite stringent.  In our experience, it maps the fewest number of reads of all the mappers tested.
- Stampy: It would be interesting to see how Stampy handles RAD data.  It's relatively new, good for mapping highly divergent reads to a reference.  In a different project, it mapped 99% of all reads to a ref genome, yet when that assembly was genotyped, called the fewest, most conservative SNPs.  Honestly we avoided Stampy because it's relatively new and relatively untested; we went with the tried-and-true approach, but I'd personally love to see some Stampy/RAD results.
- SHRiMP: Handles indels the best of all mappers; is also fast; is also used by many colleagues and the Type II B RAD paper.  Care to join the bandwagon?



19.  Preparing genomic resource for **mapping** with Bowtie2:
20.  Preparing genomic resource for **genotyping** with GATK:
    1.  Use Picard to make a sequence dictionary: `java -jar CreateSequenceDictionary.jar R=genome.fasta O=genome.dict`
    **2**.  Use samtools to index genome:  `samtools faidx genome.fasta`