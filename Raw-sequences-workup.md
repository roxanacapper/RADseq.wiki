Overview
## 

What do you do with sequence data fresh off the machine?  How do you go from raw data to SNP genotypes?

This tutorial assumes that you have a genetic reference for mapping; it doesn't cover __de novo__ mapping and genotyping.  For that, I think Misha Matz has a nice resource: http://sourceforge.net/projects/denovo2brad/

This tutorial also assumes that your individual samples are already separated out from the total sequence run by barcodes.  Directions to do this can be found elsewhere if your sequencing center didn't do it for you.

1.  Trimming raw sequences to remove adaptor seqs and low quality bases.
2.  Selecting a mapping algorithm
2.  Prepare the genomic resource for mapping

***

Trimming raw sequences:
##

Requires each sequence to have the forward or reverse restriction site within each retained read.  Removes the adaptor sequence 'AGATCGGAAGA' from the seqs plus low-quality bases.  See the fastx_toolkit docs for more information.  **Note**: other people in the field trim differently.  Should you require each read to have the restriction site or not?  Enzymes are generally quite faithful to their restriction site, but well-supported variants can and do occur in the 6-base recognition site for Type II B enzymes.

Requires fastx_toolkit, trim2bRAD.pl

For each sample:
1. `module load fastx_toolkit`
2. `trim2bRAD.pl sample.fastq '.{12}CGA.{6}TGC.{12}|.{12}GCA.{6}TCG.{12}' 'AGATCGGAAGA' 0 | fastq_quality_filter -Q33 -q 20 -p 90 > sample.trim`





19.  Preparing genomic resource for **mapping** with Bowtie2:
20.  Preparing genomic resource for **genotyping** with GATK:
    1.  Use Picard to make a sequence dictionary: `java -jar CreateSequenceDictionary.jar R=genome.fasta O=genome.dict`
    **2**.  Use samtools to index genome:  `samtools faidx genome.fasta`
