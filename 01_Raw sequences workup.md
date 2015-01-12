Overview
===

What do you do with sequence data fresh off the machine?  How do you go from raw data to SNP genotypes?

This tutorial assumes that you have a genetic reference for mapping; it doesn't cover _de novo_ mapping and genotyping.  For that, I think Misha Matz has a nice resource: http://sourceforge.net/projects/denovo2brad/

This tutorial also assumes that your individual samples are already separated out from the total sequence run by barcodes.  Directions to do this can be found elsewhere if your sequencing center didn't do it for you.

1.  Trimming raw sequences to remove adaptor seqs and low quality bases.
2.  Selecting a mapping algorithm
3.  Prepare the genomic resource for mapping
4.  Map the reads (-> .sam file)
5.  Convert and sort the .sam files (-> .sorted.bam).
6.  Add read groups to each individual (required for GATK later on)

***

Trimming raw sequences:
===

Things to consider:

1. To require the restriction site within each read?
2. To remove or retain the first two and last two bases from each read?  We found an overabundance of SNPs in position 2 and 35 when using certain combinations of mappers/genotypers but not with other combinations.  Suspicious!  Check your data to see if you have this issue or not.

The following requires each sequence to have the forward or reverse restriction site within each retained read.  Removes the adaptor sequence 'AGATCGGAAGA' from the seqs plus low-quality bases.  See the fastx_toolkit docs for more information.  **Note**: other people in the field trim differently.  Should you require each read to have the restriction site or not?  Enzymes are generally quite faithful to their restriction site, but well-supported variants can and do occur in the 6-base recognition site for Type II B enzymes.

Requires fastx_toolkit, trim2bRAD.pl

1. `module load fastx_toolkit`
2. `trim2bRAD.pl sample.fastq '.{12}CGA.{6}TGC.{12}|.{12}GCA.{6}TCG.{12}' 'AGATCGGAAGA' 0 | fastq_quality_filter -Q33 -q 20 -p 90 > sample.trim`

Which mapper to use?
===

- Bowtie 0.12.8: 
     - does not support gapped reads.  This could be nice if you want to, you know, ignore real biology and real indels, but could also lead to lots of mis-called SNPs...  (imagine if you have a true indel and ignore it; you'll get a string of "SNPs" immediately downstream, which could be spuriously retained in your analysis.  Also, this problem could be exacerbated in Type IIB RAD because of the short reads and lack of flanking sequences around the cut sites.
     - Possibly forces SNP artifacts by mapping suboptimal reads.  It looks like we get many mis-mapped reads rather than non-mapped reads.
     - GATK doesn't like BT1.  "Bowtie doesn't calculate mapping quality values, so it prints 255 to the MAPQ field of the sam file if the read aligns or 0 otherwise."  GATK requires this information.  See http://seqanswers.com/forums/showthread.php?t=10594 and  http://seqanswers.com/forums/showthread.php?t=3142 .  
- [Bowtie2](http://bowtie-bio.sourceforge.net): Pretty solid, all-around mapper that does consider indels.
- BWA: Quite stringent.  In our experience, it maps the fewest number of reads of all the mappers tested.
- Stampy: It would be interesting to see how Stampy handles RAD data.  It's relatively new, good for mapping highly divergent reads to a reference.  In a different project, it mapped 99% of all reads to a ref genome, yet when that assembly was genotyped, called the fewest, most conservative SNPs.  Honestly we avoided Stampy because it's relatively new and relatively untested; we went with the tried-and-true approach, but I'd personally love to see some Stampy/RAD results.
- SHRiMP: Handles indels the best of all mappers; is also fast; is also used by many colleagues and the Type II B RAD paper.  Care to join the bandwagon?

Prepare the reference genome for mapping (Bowtie2):
===
[BT2 Getting Started}(http://bowtie-bio.sourceforge.net/bowtie2/manual.shtml#getting-started-with-bowtie-2-lambda-phage-example):

`bowtie2-build genome.fasta genome`

That's it!  Now you're ready to map the reads.

Mapping (BT2)
===

See the [manual](http://bowtie-bio.sourceforge.net/bowtie2/manual.shtml) for any additional parameters you might like to use.

`bowtie2 -x genome -U sample.fastq -S sample.sam`

Converting .sam to something more useful:
===

.sam files are good for reading by humans (well, [sort of](http://samtools.sourceforge.net/samtools.shtml#5); still involves a bit of parsing.), but bam files are more efficient for computational analysis.  Same information, different format.  Here, I use samtools to reformat, but Picard does the same thing if you prefer to use that instead.

1.  Convert .sam to .bam: `samtools view -bS -q 20 -o sample.bam sample.sam` 
2.  Sort .bam: `samtools sort sample.bam sample.sorted`

Adding Read Groups:
===

Read groups associate lots of important information to each sample.  GATK requires this information to develop group-specific error models.  You'll want to use Picard for this step.  This [Galaxy Repository](https://toolshed.g2.bx.psu.edu/repository/display_tool?repository_id=c45d6c51a4fcfc6c&tool_config=database%2Fcommunity_files%2F000%2Frepo_259%2Fpicard_AddOrReplaceReadGroups.xml&changeset_revision=bf1c3f9f8282) has a nice explanation of RGs.

* RGID = Read Group ID; unique name for each sequenced unit (for example, if you sequenced individual1 across two lanes, you'll have two sets of this: ind1_lane1 and ind1_lane2)
* RGSM = RG Sample Name; "ind1" regardless of lane.  GATK considers all identical SM units to be part of the same sample.
* RGLB = RG Library; important for marking molecular duplicates; for example, sequencing the same library over multiple lanes.
* RGPL = Platform (e.g., illumina)
* RGPU = Platform Unit (run barcode) (not required)

`java -Xmx 8g -jar AddOrReplaceReadGroups.jar INPUT=sample.sorted.bam OUTPUT=sample.rg.bam RGID="job_lane" RGLB="Q1" RGPL="illumina" RGPU="barcode.lane" RGSM="ind1"`

Index prepared files:
===

`samtools index sample.rg.bam`

Prepare genome reference for GATK:
===
Make a reference dictionary for your genome resource (Picard):

`java -Xmx1G -jar CreateSequenceDictionary.jar REFERENCE=genome.fasta OUTPUT=genome.dict`

And make a fasta index file (samtools):

`samtools faidx genome.fasta`