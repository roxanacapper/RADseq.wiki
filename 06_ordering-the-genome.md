Have: 12,559 contigs in the genome and 430 F, R + P matched primers from the HRM linkage map.  The idea would be to put the genome in order along the linkage groups, then concatenate each LG to make a figure with Fst plotted across appropriately-ordered contigs, but at best you'd only order 430 genomic contigs.  So, not super helpful.

1.  module load blast/2.2.29
2.  format blast db: `makeblastdb -in amil_genome.fasta -input_type fasta -dbtype 'nucl' -title amil_genome`
3.  blastn: `blastn -query lg1_primers.fasta -task blastn-short -db amil_genome.fasta -out lg1.br`
4.  parse blast report: 