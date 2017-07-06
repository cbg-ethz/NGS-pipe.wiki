Here we describe the functionality included in NGS-pipe to analyse RNASeq experiments. The figure depicted below provides an schematic overview of the general categories we used to cluster the rules provided in NGS-pipe.

[[images/pipe_step_by_step_overview.png]]

# Adapter removal and quality trimming
The quality of raw sequencing data is usually biased by two main factors. First, the quality drops towards the end of sequences and second, since the fragments are usually short, it may happen that parts of the adapter sequences are in the reads. We remove adapter sequences and remove low quality bases from our data with Trimmomatic using the following rules:

* **rule trimmomatic_paired**: Trimmomatic (Bolger 2014)
* **rule trimmomatic_single**: Trimmomatic (Bolger 2014)

# Alignment

In the next step, sequences that pass quality filtering are aligned against a reference database using the STAR aligner:
* **rule alignPairedFileStar**:
* **rule alignSingleFileStar**:


# Gene Counting

# References
Bolger, A. M., Lohse, M., & Usadel, B. (2014). Trimmomatic: a flexible trimmer
for Illumina sequence data. Bioinformatics, 30(4), 2114-2120.

