In the previous part of this project the raw data from long and short reads of the durian fruit genome was assembled into a complete genome. In this part an annotation will be performed to find the coding sequences of the genome and then also a functional annotation to find the function of those genes. For this part the genome assembly will be used as well as the RNA seq reads that have been collected in 8 different samples from two cultivars (Musang King and Monthong) and 4 different tissues (aril, root, leaf and stem). See the Meta data to see which samples are from which cultivar and which tissue. The dna read samples for the assembly were taken from the cultivar Musang King and the tissues were fruit stalk. 

## RNA STAR mapping

The first step of the annotation process was to map the all of the rna seq reads from every sample individually to the genome assembly. This was done with STAR version 2.7.11. 

### STAR index

Before the RNA seq data could be mapped to the genome assembly a STAR index for the assembly needed to be created. The input for this was the masked genome assembly produced by python and the output was a STAR index file.

**Command**

star --runThreadN 8 --runMode genomeGenerate --genomeDir $output_index --genomeFastaFiles $path_rp

**Flags**

--runThreadN Specifies the number of cores
--runMode 
--genomeDir specifies output directory
--genomeFastaFiles specifies path to input assembly file

### STAR Mapping

For the mapping of the RNA seq data the STAR index file was used as well as all both the forward and reverse reads of each sample. The command was run 8 times in a for loop one time with each sample and produces a sam file of the sample mapped to the genome. 

**Command**

star --runThreadN 8 --genomeDir $path_index --readFilesCommand zcat --readFilesIn "$forward_file" "$reverse_file" --outSAMstrandField intronMotif --outFileNamePrefix $output_dir/$file_name

**Flags**

--runThreadN 
--genomeDir
--readFilesCommand specifies that the files were needs to be unzipped before using
--readFilesIn specifies forward and reverse read files
--outSAMstandField
--intronMotif
--outFileNamePrefix specifies output directory and prefix of output file. 

The output from this command was a sam file for each sample mapped to the genome. As sam files take up a lot of storage the sam file ws then compressed into bamfiles using samtools. 

## Annotation BRAKER

The genome was annotated to find the coding sequences using Braker version 2.1.1. It was run using the masked genome assembly as well as all the mapped samples from STAR. 

**Command** 

braker.pl \
   --genome=${GENOME} \
   --bam=${bam_list} \
   --species=your_species \
   --softmasking \
   --useexisting \
   --cores=8	\
   --workingdir=${OUT_DIR}

**Flags**

## Functional Annotation Eggnogmapper