The genome of the Durian fruit was assembled using Pac-bio long reads WGS and Illumina short reads WGS.

## Illumina FastQC Quality Controll

The illumina short reads had been trimmed before hand and the trimmed version were quality controlled using FastQC version 11.9. The input was an illumina short reads fq file and the output was a html file with the result of the quality controll. 

fastqc /home/juliaa/genomanalys/Data/Preprocessed_data/trimmed_data/WGS_samples_trimmed/SRR6058604_scaffold_10.2P.fastq.gz -o /home/juliaa/genomanalys/Data/Preprocessed_data/quality_checked

No additional flags were added. 

Result of quality controll.

As can be seen from the image the quality of the illumina short reads were very high. For short reads the quality of the read often drops of towards the end as .... As mentioned earlier these reads were trimmed before the start of this project and the quality was therefor very high. 

## Pac-bio Assembly - FLYE 

FLYE is a de novo assembler for single molecule reads. Pac-bio assembly job was run with the FLYE software. The input was the WGS Pac Bio long-reads. Output was a fasta file with the assembled genome. 

**Command**

flye --pacbio-raw /home/juliaa/genomanalys/Data/Raw_data/WGS_pacbio_samples/SRR6037732_scaffold_10.fq.gz --out-dir /home/juliaa/genomanalys/Data/Assembly/genome_assembly/pac_bio_assembly --threads 4

**Flags**

-- threads 4 : specifies that 4 cores are being used

Flye outputted 37 files a few of which were steps of the assembly, as well as the final assembly file and other information files. The file that was used to continue the assembly was the assembly.fasta file which is a fasta filet with the final de novo assembly. The assembly_info.txt file contained all the contigs order after length with the longest being 2915242 basepair. This file was as an indicator to confirm that the assembly had been successful and that the assembly.fasta file could be used for further assembly. 

## Illumina Mapping - BWA

The next step was to map the Illumina short read WGS to the the assembly.fasta file produced by FLYE. This was done with the BWA version 0.7.17.  The illumina short reads were pair ended so both the forward and the reverse read was mapped agains the assembly.fasta file.
The first step was to index the fasta file, here the input was the assembly.fasta file and the output was an indexed assembly file. This command does not produce a new indexed file but alters the input file instead.

**Command**

bwa index /home/juliaa/genomanalys/Data/Assembly/genome_assembly/pac_bio_assembly/assembly.fasta

**Flags**
No additional flags were used

The second step was to map the sequences to the now indexed assembly.fasta file. For this step the input was the indexed assembly file as well as the forward and reverse illumina reads. 

**Command**

bwa mem -t 2  /home/juliaa/genomanalys/Data/Assembly/genome_assembly/pac_bio_assembly/assembly.fasta /home/juliaa/genomanalys/Data/Raw_data/WGS_illumina_samples/SRR6058604_scaffold_10.1P.fastq.gz /home/juliaa/genomanalys/Data/Raw_data/WGS_illumina_samples/SRR6058604_scaffold_10.2P.fastq.gz  > /home/juliaa/genomanalys/Data/Assembly/genome_assembly/illumina_mapped/02_illumina_mapped.sam

**Flags**

-t 2 : Specifies that 2 cores were used. 

BWA produces just one mapped sam file for both the forward and reverse input files. As sam files are very large files that take up a lot of storage it was then converted to a bam file using samtools. The bam file was then sorted and indexed also using samtools. 

The sorted and indexed bam file was the file that was then used for continuous steps in the genome assembly. 

## Assembly Correction - Pilon

The de novo assembly done with FLYE was then corrected with the mapped illumina reads using Pilon version 


## Assembly Quality Controll - QUAST 

## Assembly Finetuning - RepeatMasker

