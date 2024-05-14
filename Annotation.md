In the previous part of this project the raw data from long and short reads of the durian fruit genome was assembled into a complete genome. In this part an annotation will be done to find the coding sequences of the genome and then also a functional annotation to find the function of those genes. For this part the masked genome assembly will be used as well as the RNA seq reads that have been collected from 8 different samples from two cultivars (Musang King and Monthong) and 4 different tissues (aril, root, leaf and stem). See the Meta data to see which samples are from which cultivar and which tissue. The dna read samples for the assembly were taken from the cultivar Musang King and the tissues were fruit stalk. 

## RNA trimming - trimmomatic 

The RNA seq samples produced by illumina had already been trimmed prior to this project and for the RNA mapping the trimmed sequences were used. To understand the process one untrimmed sample was trimmed and quality controlled before and after. Trimming of short reads from illumina is important as they often decline in quality towards the end of the read. This is mostly due to the illumina primers that are attached during PCA and used as adapters. By trimming the ends of the reads the quality and accuracy will increase. This was done using trimmomatic version 0.39 and with one untrimmed RNA seq sample as input, forward and reverse read. The untrimmed sample was quality controlled before and after trimming using FastQC. 

**Command**

trimmomatic PE \
    $input_forward $input_reverse\
    ${output}/02_forward_paired_output.fastq.gz ${output}/02_forward_unpaired_output.fastq.gz \
    ${output}/02_reverse_paired_output.fastq.gz ${output}/02_reverse_unpaired_output.fastq.gz \
    ILLUMINACLIP:adapters/TruSeq2-PE.fa:2:30:10 \
    LEADING:3 TRAILING:3 \
    SLIDINGWINDOW:4:15 MINLEN:36

**Flags**

-ILLUMINACLIP, specifies the path to the illumina adapter fasta sequences, which are already in trimmomatic. \
-LEADING, specifies quality threshold value for the start of the read. \
-TRAILING, specifies quality threshold value for the end of the read. \
-SLIDINGWINDOW, specifies to preform sliding window trimming approach.It starts scanning at the 5‟ end and clips the read once the average quality within the window falls below a threshold. \
-MINLEN, specifies a minimum length for the read, all reads below are dropped. \

Trimmomatic produced a trimmed version of the RNA seq sample that was used for quality controll. 

## RNA ses quality controll - FastQC

FastQC is used to quality controll a fasta file with a sequence read. FastQC was performed twice, first on a untrimmed RNA seq sample and then again on the same sample after it had been trimmed with trimmomatic. 

**Command**

fastqc $input -o $output

**Flags**


**### Result of Quality Controll before trimmomatic**

![image](https://github.com/JuliaAncker/genomanalysis/assets/115481324/32145463-2b56-40a0-ba54-e9cf579942af)

**Result of Quality Controll after trimmomatic**

![image](https://github.com/JuliaAncker/genomanalysis/assets/115481324/3d9bdb0b-9baf-495a-a251-d43783ba416b)

From these two quality controls it can be seen that the quality of the read increased when after trimming but not drastically. Almost all bases even the ones on the end of the read were on the green level even before the trimming. What is shown in the plot is a box plot of the quality values for the base in a specific position across all reads. So after the trimming  the majority of the quality values were the same for the reads, but the reads with the worst quality towards the ends had been trimmed and all values were on the green. This could of course be improved more by raising the leading and trailing threshold values of trimmomatic if the results were not good enough.  

The images show some improvement to the quality of the reads after trimming.
## RNA STAR mapping

The first step of the annotation process was to map the all of the rna seq reads from every sample individually to the genome assembly. This was done with STAR version 2.7.11. 

### STAR index

Before the RNA seq data could be mapped to the genome assembly a STAR index for the assembly needed to be created. The input for this was the masked genome assembly and the output was a STAR index file.

**Command**

star --runThreadN 8 --runMode genomeGenerate --genomeDir $output_index --genomeFastaFiles $path_rp

**Flags**

--runThreadN, specifies the number of cores. \
--runMode, specifies that a genome index is created.  \
--genomeDir, specifies output directory. \
--genomeFastaFiles, specifies path to input assembly file. \

### STAR Mapping

For the mapping of the RNA seq data the STAR index file was used as well as all reads both the forward and reverse of each sample. The command was ran 8 times in a for loop one time with each sample and produces a sam file of the sample mapped to the genome. The files were mapped individually to be able to use the mappings for the differential expression in which the expression of genes in the individual samples will be compared to each other. For the annotation all mappings will be used and for that the 8 files will be combined. 
**Command**

star --runThreadN 8 --genomeDir $path_index --readFilesCommand zcat --readFilesIn "$forward_file" "$reverse_file"  --outFileNamePrefix $output_dir/$file_name

**Flags**

--runThreadN, specifies number of threads 
--genomeDir, specifies path to genome index
--readFilesCommand, specifies that the files were needs to be unzipped before using
--readFilesIn, specifies forward and reverse read files
--outFileNamePrefix, specifies output directory and prefix of output file. 

The output from this command was a sam file for each sample mapped to the genome. As sam files take up a lot of storage the sam file was then compressed into bamfiles using samtools. 

## Annotation BRAKER

The de novo genome assembly was annotated to find the coding sequences using Braker version 2.1.1. It was run using the masked genome assembly as well as all the mapped RNA seq samples from STAR. STAR was ran individually for each sample to create individual bamfiles, all bam files were combined into a comma separated list to use as input for braker.  Braker is a annotation pipeline that combins GeneMark_ET and AUGUST to annotate novel genomes. 

**Command** 

braker.pl \
   --genome=${GENOME} \
   --bam=${bam_list} \
   --species=your_species \
   --softmasking \
   --useexisting \
   --cores=8\
   --workingdir=${OUT_DIR}

**Flags**

   --genome, specifies the path to the genome. \
   --bam, specifies the path to all mapped rna seqs. \
   --species, sets the species name for the gene prediction. \
   --softmasking, specifies that the genome is masked. \
   --useexisting, specifies to use already existing Genemark-ET/Augustus files if they are already in the working directory. \
   --cores, specifies number of cores. \ 
   --workingdir, path to output directory. \

The annotation with braker found 3949 genes in the assembly. From braker a genemark.gtf file was produced that was used for functional annotation and differential expression analysis. 

## Functional Annotation Eggnogmapper

Eggnogmapper is used to perform a functional annotation on the genome. The annotation from braker produces coding regions in the genome and then the functional annotation from eggnogmapper provides the function, pathways and organell of the genes. The input for eggnog mapper is the masked genome assembly as well as the gene mark file produced by braker that contains all the genes. The genemarkfile is in gtf format and needed to be converted into a .faa file this was done using gffread. 

**Command**
gffread $genemark -g $ref_genome -y ${output_dir}/predicted_proteins.faa

**Flags
-g, path to reference genome (repeat masked assembly). \
-y, path to output directory. \

**Command**
emapper.py -i ${output_dir}/predicted_proteins.faa -o ${output_dir}/emapper1 

**Flags**
-I, path to input.\
-o, path to output directory.

Eggnogmapper produces a file with a list of all genes and their K0 ids, GO ids, COG ids as well as the eggnog mapper ids. To find the function the eggnog mapper ids were used to search the eggnog mappers own database: http://eggnog5.embl.de/#/app/home
In the database information about the genes function orthodoxy and pathways could be found. The searches in the eggnog mapper database were only performed for the genes that were deemed most significant from the differential expression. For results from the functional annotation see Results and biological interpretation. 
