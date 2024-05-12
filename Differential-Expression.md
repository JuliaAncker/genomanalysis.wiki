A differential expression was performed to compare gene expression in the different tissues and different cultivars. For the differential expression the rna seq expression files from each sample are counted against the braker annotation and counts files are created with each gene listed as well as the number of times it has been expressed in thet sample. To be able to properly compare and find genes that are differently expressed the samples have been divided into two groups. The first group is all the aril samples, these samples were used to compare differences between the two cultivars; Monthong and Musang King. The second group was all the Musang King samples, these samples were used to compare differences between the tissues. It was important to differentiate the samples in this way so that the results would be easy to interpret. A difference in gene expression if all samples were used to calculate the differential expression would be hard to analyze and make a conclusion if the difference was due to a difference in cultivar or tissue. 

## Counts with Htseq

The counts for the rna seq files were done with htseq version 2.0.2. Htseq takes the mapped rna seq bam files from STAR as well as the genemark.gtf from braker and counts the amount of times that that gene is expressed in the specific sample. This code was run 8 times in a loop to create one counts file for each sample. 

**Command**

htseq-count -f bam -s no "$bamfile" "$genemark_file" > "$output_file"

**Flags**

-f specifies the type of input file

-s specifies that that the input file is not stranded 

The output from htseq is a text files with the gene counts for each sample. 

## Differential expression Deseq

The differential expression was run twice using Deseq2. The first time it was run with only the samples with aril tissue and the design was specified as cultivar to compare the gene expression in the Musang King and Monthong cultivars. The second time it was run with only the Musang King samples comparing tissue to compare the gene expression in the root, leaf, stem and aril tissue. 

**Command 1 comparing cultivars**

dds <- DESeqDataSetFromMatrix(countData = count_matrix,
                              colData = metadata,
                              design = ~ Cultivar)
dds <- DESeq(dds)
res <- results(dds)

**Command 2 comparing tissues**

dds <- DESeqDataSetFromMatrix(countData = count_matrix,
                              colData = metadata,
                              design = ~ tissue)
dds <- DESeq(dds)
res <- results(dds)

## Volcano plon
### Comparing Cultivars

![image](https://github.com/JuliaAncker/genomanalysis/assets/115481324/1432813f-13ce-4b85-b474-533ac4d01edf)

### Comparing tissue 

![image](https://github.com/JuliaAncker/genomanalysis/assets/115481324/ac0545ee-8903-4d6a-9583-150a7910cce1)


## Heatmap 

### Comparing Cultivars 

![image](https://github.com/JuliaAncker/genomanalysis/assets/115481324/e76abe0e-ec78-40c3-9a80-654cd2d6bc0d)


### Comparing tissue

![image](https://github.com/JuliaAncker/genomanalysis/assets/115481324/9154bbc8-7e06-4a52-8dfb-37d5ede1abb4)

## PCA

![image](https://github.com/JuliaAncker/genomanalysis/assets/115481324/20e185e6-f928-43cf-bccb-39370d363d22)
