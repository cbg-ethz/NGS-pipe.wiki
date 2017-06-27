Here we describe the functionality included in NGS-pipe to analyse DNA experiments.

[[images/pipe_step_by_step_overview.png]]

# Adapter removal and quality trimming
Sometimes the raw sequences contain adapters which need to be removed in order to avoid false positive calls in the analysis. Further, often it is desirable to remove bad quality bases from the raw sequencing files. In order to do so there are two rules available:
* rule trimmomatic: Trimmomatic (Bolger 2014)
* rule SeqPurge: SeqPurge (Sturm 2016)

# Alignment
The raw sequencing files need to be mapped to a reference sequence in order to determine their point of origin.
* rule bwa_single, bwa_paired: BWA (Li, 2009, 2013) (_bwa mem_ and _bwa aln_ are available) 
* rule bowtie2_single, bowtie2_paired: Bowtie2 (Langmead and Salzberg, 2014)
* rule yara_single, yara_end: Yara (Siragusa, 2015)
* rule soap_paired: Soap (Li, 2008)

# References
Bolger, A. M., Lohse, M., & Usadel, B. (2014). Trimmomatic: a flexible trimmer
for Illumina sequence data. Bioinformatics, 30(4), 2114-2120.

Langmead, B., & Salzberg, S. L. (2012). Fast gapped-read alignment with Bowtie 2. Nature methods, 9(4), 357-359.

Li, H. (2013). Aligning sequence reads, clone sequences and assembly contigs with BWA-MEM. arXiv preprint arXiv:1303.3997.

Li H. and Durbin R. (2009). Fast and accurate short read alignment with
Burrows-Wheeler Transform. Bioinformatics, 25(14), 1754-1760.

Li, R., Li, Y., Kristiansen, K., & Wang, J. (2008). SOAP: short oligonucleotide alignment program. Bioinformatics, 24(5), 713-714.

Siragusa e. (2015): Approximate string matching for high-throughput sequencing, http://www.diss.fu-berlin.de/diss/receive/FUDISS_thesis_000000099827

Sturm, M., Schroeder, C., & Bauer, P. (2016). SeqPurge: highly-sensitive adapter trimming for paired-end NGS data. BMC bioinformatics, 17(1), 208.



