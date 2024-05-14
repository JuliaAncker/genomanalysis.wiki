The first step of this project was to make a de novo assembly the genome of the Durian fruit using Pac-bio long reads WGS and Illumina short reads WGS. The reads were from two different samples both taken from the Musang King cultivar and the fruit stalk tissue. The reads are from only one scaffold in the fruit, scaffold 10. The assembly was done in FLYE first and then corrected and polished in multiple steps as well as quality controlled along the way to make sure that the final assembly was good enough to continue with for annotation and further analysis of the expression of the genome. 

## Illumina FastQC Quality Controll

For short reads the quality of the read often decline towards the end of the read. This is mostly due to the illumina primers that are attached during PCR and used as adapters. The illumina short reads had been trimmed before hand and the trimmed version were quality controlled using FastQC version 11.9. The input was an illumina short reads fq file and the output was a html file with the result of the quality controll. 

**Command**

fastqc /home/juliaa/genomanalys/Data/Preprocessed_data/trimmed_data/WGS_samples_trimmed/SRR6058604_scaffold_10.2P.fastq.gz -o /home/juliaa/genomanalys/Data/Preprocessed_data/quality_checked

**Flags**

-o, specifies output directory.

**Result of quality control**

![image](https://github.com/JuliaAncker/genomanalysis/assets/115481324/6bf3dfbb-f95d-4383-a0c4-f4c17e5c6734)

From the image it can be seen that the quality of the illumina short reads were very high. This was to be expected as mentioned earlier these reads were trimmed before the start of this project. 

## Pac-bio Assembly - FLYE 

The first step was make a de novo assembly with the long reads using FLYE. FLYE is a de novo assembler for single molecule reads. The input was the WGS Pac Bio long-reads. Output was a fasta file with the assembled genome. 

**Command**

flye --pacbio-raw /home/juliaa/genomanalys/Data/Raw_data/WGS_pacbio_samples/SRR6037732_scaffold_10.fq.gz --out-dir /home/juliaa/genomanalys/Data/Assembly/genome_assembly/pac_bio_assembly --threads 4

**Flags**

--pacbio-raw, specifies that the input is pac-bio long reads. \
--out-dir, specifies output directory. \
-- threads, specifies that 4 cores are being used. \

Flye outputted many files a few of which were steps of the assembly, as well as the final assembly file and other information files. The file that was used to continue the assembly was the assembly.fasta file which is a fasta file with the final de novo assembly. The assembly_info.txt file contained all the contigs order after length with the longest being 2915242 basepair. This file was used as an indicator to confirm that the assembly had been successful and that the assembly.fasta file could be used for further assembly. 

## Illumina Mapping - BWA

The next step was to map the Illumina short read WGS to the the assembly.fasta file produced by FLYE. This was done with the BWA version 0.7.17.  The illumina short reads were pair ended so both the forward and the reverse read was mapped against the assembly file.
The first step was to index the fasta file, here the input was the assembly file and the output was an indexed assembly file. This command does not produce a new indexed file but alters the input file instead.

**Command**

bwa index /home/juliaa/genomanalys/Data/Assembly/genome_assembly/pac_bio_assembly/assembly.fasta

**Flags**
No additional flags were used

The second step was to map the sequences to the now indexed assembly file. For this step the input was the indexed assembly file as well as the forward and reverse illumina reads. 

**Command**

bwa mem -t 2  /home/juliaa/genomanalys/Data/Assembly/genome_assembly/pac_bio_assembly/assembly.fasta /home/juliaa/genomanalys/Data/Raw_data/WGS_illumina_samples/SRR6058604_scaffold_10.1P.fastq.gz /home/juliaa/genomanalys/Data/Raw_data/WGS_illumina_samples/SRR6058604_scaffold_10.2P.fastq.gz  > /home/juliaa/genomanalys/Data/Assembly/genome_assembly/illumina_mapped/02_illumina_mapped.sam

**Flags**

-t, Specifies that 2 cores were used. 

BWA produces just one mapped sam file for both the forward and reverse input reads. As sam files are very large files that take up a lot of storage the file was then converted to a bam file using samtools. The new bam file was then sorted and indexed also using samtools. 

The sorted and indexed bam file was then used for continuous steps in the genome assembly. 

## Assembly Correction - Pilon

The assembly done with FLYE was done using only long reads, which are easier to assemble without a reference genome as they are longer than short reads and therefor likelier to overlap with big enough regions to piece together. However they often have a lower read accuracy than the short reads. This is why de novo assembly was then corrected with the mapped illumina short reads using Pilon version 1.24. The input for Pilon is the indexed assembly file and the mapped, indexed and sorted bam file produced by BWA.

**Command**

java -Xmx16G -jar "$PILON_HOME/pilon.jar" --genome "$path_genome" --frags "$path_bwa_bam" --output /home/juliaa/genomanalys/Data/Assembly/genome_assembly/pilon_assembly --changes

**Flags**

--genome: Path to the assembly. \ 
--frags: Path to the bam file. \
--outout, specifies output directory. \
--changes: Produces a file with the changes made to the assembly. This could be good to have as a security to look at further down the line in case something goes wrong and debugging needs to be done.

The Pilon command produces two output files pilon.assembly.fasta which is the new corrected assembly that will be used in the next steps and the .changes file that contains the changes made. 

## Assembly Quality Controll - QUAST 

Quality controll is an important step to make sure that everything so far has been done correctly and that the assembly that is going to be used for continuous analysis is good. The assembly quality controll was done using QUAST version 5.0.2. The input file is the pilon assembly file. QUAST can be run with a reference genome to compare against but this was not used here.

**Command**

quast.py $pilon_assembly -o $output_dir

**Flags**

-o, specifies output directory

QUAST produces a report.html file which showed the result of the quality control.

![image](https://github.com/JuliaAncker/genomanalysis/assets/115481324/24c0bfb2-7b11-4185-ae07-302400526fbc)

From this table it can be seen that the assembly is made up of a total number of 485 contigs. In general a mark of a good assembly is a low amount of contigs. In this case it is known that the data from the long and short reads came from only one single chromosome so the ideal assembly would be one long coherent molecule. However a lot of contigs does not necessarily mean a bad assembly as most of the basepairs of the assembly can belong to a few contigs and then the rest can be split up into a lot of small ones which do not really matter. This can be further evalutated with the N50 and the L50. The N50 value is the length of the contig where all contigs larger together make up 50 % of the genome. A large N50 value means that the contigs are generally large. The L50 value is the smallest number of contigs that together make upp 50% of the genome. So a good assembly has a large N50 value and a small L50 value. From the statistics shown here it can be seen that out of the 485 contigs half of the length of the entire assembly is made up of the largest 11 contigs and the smallest contig out of those 11 is 547 508 base pairs long. This means that the pieces of the genome is quite large despite having a lot of contigs. 
 
![image](https://github.com/JuliaAncker/genomanalysis/assets/115481324/f6cb09c0-3ded-4ffc-bc87-163391b36259)

This plot shows the cumulative length of all the contigs starting with the largest contig (contig 1) and adding upp to the smallest contig (contig 485). The plot shows a rapid increase of cumulative length in the beginning and then flattens out, this also suggests that most of the genome can be found in the first few contigs of the genome and most of the contigs are really small and therefor insignificant which strengthens the indication that this is a good assembly. 

## Assembly Finetuning - RepeatMasker

To further polish the genome assembly the repeat regions in the genome can be masked. This was done using RepeatMasker version 4.1.5 and taking the pilon assembly as the the input file. Repeatmasker replaces repeat regions in the genome with 'N'. This is done for the annotation to be able to predict coding regions more accurately as it can focus on more complex and unique regions. 

**Command**

RepeatMasker -pa 4 -dir "$output_dir" "$pilon_assembly"

**Flags**

--pa, specifies the number of cores. \
--dir, specifies the path to the output directory and the input.

Repeat masker produces a fasta file with the assembly where the repeat regions are replaced with 'N'. This file will be used for annotation. 