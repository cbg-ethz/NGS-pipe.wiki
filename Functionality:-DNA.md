Here we describe the functionality included in NGS-pipe to analyse DNA experiments. The figure depicted below provides an schematic overview of the general categories we used to cluster the rules provided in NGS-pipe.

[[images/pipe_step_by_step_overview.png]]

# Adapter removal and quality trimming
Sometimes the raw sequences contain adapters which need to be removed in order to avoid false positive calls in the analysis. Further, often it is desirable to remove bad quality bases from the raw sequencing files. In order to do so there are two rules available:
* **rule trimmomatic_paired**: Trimmomatic (Bolger 2014)
* **rule seqpurge_paired**: SeqPurge (Sturm 2016)

# Alignment
The raw sequencing files need to be mapped to a reference sequence in order to determine their point of origin.
* **rule bwa_single, bwa_paired**: BWA (Li, 2009_a, 2013) (_bwa mem_ and _bwa aln_ are available) 
* **rule bowtie2_single, bowtie2_paired**: Bowtie2 (Langmead and Salzberg, 2014)
* **rule yara_single, yara_end**: Yara (Siragusa, 2015)
* **rule soap_paired, soap2sam**: Soap (Li, 2008)

# Sam/Bam file processing
After the sequencing reads are aligned against the corresponding reference sequence many different post processing utilities working on the SAM/BAM files are available. Here we introduce the once integrated into NGS-pipe (in the order they would be applied).
* **rule samtools_create_index**: This rule creates in index of a BAM file using SAMtools (Li, 2009_b)
* **rule picards_fix_mate_pair_and_sort**: This rule sorts a BAM file according to coordinate and fixes wrong mate pair information using Picard tools (http://broadinstitute.github.io/picard).
* **rule picard_merge_bams**: There are often multiple sequencing files for a single sample which mapped independently and need to be merged. NGS-pipe offers this functionality using Picard tools (http://broadinstitute.github.io/picard).
* **rule samtools_remove_secondary_alignments**: Some read mappers and custom script do not handle secondary read alignments properly, therefore, the user can delete them from the BAM file. This rule uses SAMtools (Li, 2009_b) view command to achieve this goal.
* **rule picards_mark_PCR_duplicates**: This rule uses Picard tools (http://broadinstitute.github.io/picard) to find end mark likely PCR duplicates. PCR duplicates are reads that originate from the same biological sequence template and can bias the analysis.
* **rule samtools_remove_PCR_duplicates**: If a BAM file contains marked PCR duplicates this rule can be used to delete them. In order to do so the SAMtools (Li, 2009_b) view command is used.
* **rule gatk_reassign_one_mapping_quality_filter**: This rule manipulates the mapping qualities of a BAM file using GATK (McKenna, 2010) functionality. This can be necessary, for example, to override the mapping quality of 256 used by Bowtie2 (Langmead and Salzberg, 2014) as the best mapping quality. The official SAM/BAM specification reserve a mapping quality of 256 to indicate that there is no mapping quality for the read.
* **rule gatk_realign_target_creation, gatk_realign_indels**: Because the read mappers make use of heuristics their alignments are often not optimal. This is especially true for sites harbouring indels. Therefore, it can be very useful to perform a realignment around this sites. In NGS-pipe this is achieved using GATK (McKenna, 2010) functionality.
* **rule gatk_first_pass_create_recalibration_table, gatk_base_recalibration**: Since the sequencer exhibit systematic biases in many cases, the user can use GATK (McKenna, 2010) functionality to re-assign the base qualities of the reads using a machine learning approach.

# Single nucleotide variant calling
This section describes the rule that can be used to call single nucleotide variants (SNV) and single nucleotide polymorphisms. For the SNV calling most of the approaches process make use of statistical models that are used to test whether the frequency of a variant in a tumor and a control sample are significantly different. 
## SNV callers
* **rule gatk_mutect_2**: MuTect2 (published 2016 as part of GATK (McKenna, 2010))
* **rule mutect_1**: MuTect (Cibulskis, 2013)
* **rule varscan_somatic**: VarScan2 (Koboldt, 2012)
* **rule strelka**: (Saunders, 2012)

# References
Bolger, A. M., Lohse, M., & Usadel, B. (2014). Trimmomatic: a flexible trimmer
for Illumina sequence data. Bioinformatics, 30(4), 2114-2120.

Cibulskis, K., Lawrence, M. S., Carter, S. L., Sivachenko, A., Jaffe, D., Sougnez, C., ... & Getz, G. (2013). Sensitive detection of somatic point mutations in impure and heterogeneous cancer samples. Nature biotechnology, 31(3), 213-219.

Koboldt, D. C., Zhang, Q., Larson, D. E., Shen, D., McLellan, M. D., Lin, L., ... & Wilson, R. K. (2012). VarScan 2: somatic mutation and copy number alteration discovery in cancer by exome sequencing. Genome research, 22(3), 568-576.

Langmead, B., & Salzberg, S. L. (2012). Fast gapped-read alignment with Bowtie 2. Nature methods, 9(4), 357-359.

Li, H. (2013). Aligning sequence reads, clone sequences and assembly contigs with BWA-MEM. arXiv preprint arXiv:1303.3997.

Li H. and Durbin R. (2009_a). Fast and accurate short read alignment with
Burrows-Wheeler Transform. Bioinformatics, 25(14), 1754-1760.

Li, H., Handsaker, B., Wysoker, A., Fennell, T., Ruan, J., Homer, N., ... & Durbin, R. (2009_b). The sequence alignment/map format and SAMtools. Bioinformatics, 25(16), 2078-2079.

Li, R., Li, Y., Kristiansen, K., & Wang, J. (2008). SOAP: short oligonucleotide alignment program. Bioinformatics, 24(5), 713-714.

McKenna, A., Hanna, M., Banks, E., Sivachenko, A., Cibulskis, K., Kernytsky,
A., ... & DePristo, M. A. (2010). The Genome Analysis Toolkit: a MapReduce
framework for analyzing next-generation DNA sequencing data. Genome research,
20(9), 1297-1303.

Saunders, C. T., Wong, W. S., Swamy, S., Becq, J., Murray, L. J., & Cheetham,
R. K. (2012). Strelka: accurate somatic small-variant calling from sequenced
tumor–normal sample pairs. Bioinformatics, 28(14), 1811-1817.

Siragusa E. (2015): Approximate string matching for high-throughput sequencing, http://www.diss.fu-berlin.de/diss/receive/FUDISS_thesis_000000099827

Sturm, M., Schroeder, C., & Bauer, P. (2016). SeqPurge: highly-sensitive adapter trimming for paired-end NGS data. BMC bioinformatics, 17(1), 208.



