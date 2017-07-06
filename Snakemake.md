# The backbone: Snakemake

NGS-Pipe uses [Snakemake](https://snakemake.readthedocs.io/en/stable/) (Koster, 2012), a workflow management system written in
Python (https://www.python.org/). In combination with a modular backbone, where
the execution of each analysis step is controlled via a so called *rule*,
NGS-Pipe is a flexible, easily extendible, and highly configurable NGS analysis
platform. Via a configuration file the users can easily adjust the parameters
used by the different rules and do not have to change the actual implementation
of the rule. Following the same logic, users can easily include or exclude
complete analysis steps in order to adapt the pre-configured default settings to the
specific needs of their own experiment.

In the following we will provide a very basic introduction towards the usage of Snakemake in the context of NGS-pipe. There is a basic example at the end of this section which can be adapted to generate custom workflows. For a deeper dive into Snakemake we refer to the [snakemake documentation](http://snakemake.readthedocs.io/en/stable/).

## Rules
Each step of the pipeline is executed via a rule that requires a specified
input and output. Snakemake combines the rules such that a specified output can
be generated. For example, given the rules below, if the user requests the file
*/path/to/pileup.mpileup*, the rules bwa, sort and mpileup are combined, since
the output of one rule matches the input of another rule, and the desired result
can be achieved.

```python
rule bwa:
    input:
        fq1 = '/path/to/fastq_R1.fq.gz',
        fq2 = '/path/to/fastq_R2.fq.gz',
        ref = 'resources/ref.fa'
    output:
        bam = '/path/to/bam.bam'
    shell:
        'bwa mem {input.fq1} {input.fq2} | samtools view -bh - > {output.bam}'

rule sort:
    input:
        bam = '/path/to/bam.bam'
    output:
        bam = '/path/to/bam_sorted.bam'
    shell:
        'samtools sort {input.bam} > {output.bam}'

rule mpileup:
    input:
        bam = '/path/to/bam_sorted.bam'
    output:
        pileup = '/path/to/pileup.mpileup'
    shell:
        'samtools mpileup {input.bam} > {output.pileup}'
```

In the examples above the files are hardcoded. In order to keep the
pipeline as generic as possible, Snakemakes wildcards as well as well defined
in- and output directories or file extensions are used for the rules.

```python
BWAIN = FASTQDIR
BWAOUT = '/path/to/bam.bam'
rule bwa:
    input:
        fq1 = BWAIN + '{sample}_R1.fq.gz',
        fq2 = BWAIN + '{sample}_R2.fq.gz',
        ref = 'resources/ref.fa'
    output:
        bam = BWAOUT + '{sample}.bam'
    shell:
        'bwa mem {input.fq1} {input.fq2} | samtools view -bh - > {output.bam}'

rule sort:
    input:
        bam = '{sample}.bam'
    output:
        bam = '{sample}_sorted.bam'
    shell:
        'samtools sort {input.bam} > {output.bam}'

MPILEUPIN = BWAOUT
MPILEUPOUT = '/path/to/pileup'
rule mpileup:
    input:
        bam = MPILEUPIN + '{sample}_sorted.bam'
    output:
        pileup = MPILEUPOUT + '{sample}.mpileup'
    shell:
        'samtools mpileup {input.bam} > {output.pileup}'
```
The only information the user has to provide is where the fastq files are stored
and which result should be generated.

For a typical analysis the user has to specify the desired output in the very
first rule (Snakemake will define the first rule of the Snakefile as the
target, if not stated otherwise), as well as *FASTQDIR*, *OUTDIR* and
*TMPDIR*. An example is provided in the *example/wes/* directory:

```python
import os, glob, sys
from snakemake.utils import R

FASTQDIR = 'sra/'
OUTDIR   = 'out/'
TMPDIR   = 'tmp/'

CLIPTRIMOUT = FASTQDIR
REMOVEPCRDUPLICATESOUT = OUTDIR + 'removed_pcr_dub/'
MPILEUPIN = REMOVEPCRDUPLICATESOUT

include: '../../snake/wes/wes_snake.py'

rule SRA051153:
    input:
        VARSCANSOMATICOUT + 'PCL-016_vs_PCL-016_CTRL.snp.vcf',
        VARSCANSOMATICOUT + 'PCL-016_vs_PCL-016_CTRL.indel.vcf',
        VARSCANSOMATICOUT + 'PCL-019_vs_PCL-019_CTRL.snp.vcf',
        VARSCANSOMATICOUT + 'PCL-019_vs_PCL-019_CTRL.indel.vcf',
        VARSCANSOMATICOUT + 'PCL-026_vs_PCL-026_CTRL.snp.vcf',
        VARSCANSOMATICOUT + 'PCL-026_vs_PCL-026_CTRL.indel.vcf'
```
Here, some files from the Sequence Read Archive are analysed using VarScan2.
Note that by including the predefined exome workflow, Snakemake first maps the
reads, then sorts them, merges them, removes secondary alignments, marks
duplicates and lastly removes them before creating the mpileup file before
invoking VarScan2.

# References
Koster, J. and Rahmann, S. (2012). Snakemake–a scalable bioinformatics workflow
engine. Bioinformatics, 28(19), 2520–2522.
