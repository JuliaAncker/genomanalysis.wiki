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

The differential expression was run twice using Deseq2. The first time it was run with only the samples with aril tissue and the design was specified as cultivar to compare the gene expression in the Musang King and Monthong cultivars. The second time it was run with only the Musang King samples comparing tissue to compare the gene expression in the root, leaf, stem and aril tissue. When comparing the cultivars the Monthong cultivar was compared against the Musang King cultivar and when comparing the tissue the root, stem and leaf tissues were compared against the aril tissue.  The differential expression finds genes that up and down regulated by calculating the log2 fold changes when comparing the gene counts from the different files. The log2 fold change value calculated by dividing the expression (in this case the counts) of the one sample with the expression of an other sample and then taking the logarithmic (log2) value of that to get an easier scale to compare. In this case the log2 fold change for each gene was calculated first by dividing the expression in the Monthong Samples with the expression in the Musang King samples and then by dividing the expression in the root leaf and stem samples with the expression in the aril samples. It also calculates a p-value that is used for statistical importance. This means how likely is it that it this difference in expression will be found randomly.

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

The result matrix was used to create a volcano plot and a heath map for both comparisons as well as a PCA plot for all samples see biological interpretation for the plots. 

## Volcano plot

For both the comparison of cultivar and tissues the same cut of value were set define the significant genes for the volcano plot. Which means genes that have a large difference in expression as well as a high p-value meaning that they are statistically important. The cut of value for the p-value was set to above 0.5, and the cut of for the log2 fold changes was set to 1 meaning that the gene expression had to be double of half in comparison to be considered signinfant. So all genes that had a log2 fold change value higher than 1 and a p-value above 0.5 were significantly up-regulated and all genes that had a log2 fold change value lower than -1 and a p-value above 0.5 were significantly down-regulated. 

### Comparing Cultivars

![image](https://github.com/JuliaAncker/genomanalysis/assets/115481324/1432813f-13ce-4b85-b474-533ac4d01edf)

This figure shows the volcano plot of the down and up regulated genes when comparing the Monthong cultivar against the Musang King cultivar.

### Comparing tissue 

![image](https://github.com/JuliaAncker/genomanalysis/assets/115481324/ac0545ee-8903-4d6a-9583-150a7910cce1)

This figure shows the volcano plot of the down and up regulated genes when comparing the root, stem and leaf tissue against the aril  tissue.

## Heatmap 

For the heatmap the most significant genes were chosen, and the counts for each sample for that gene was shown as a color. 

### Comparing Cultivars 

![image](https://github.com/JuliaAncker/genomanalysis/assets/115481324/e76abe0e-ec78-40c3-9a80-654cd2d6bc0d)


### Comparing tissue

![image](https://github.com/JuliaAncker/genomanalysis/assets/115481324/9154bbc8-7e06-4a52-8dfb-37d5ede1abb4)

## PCA

The PCA was done as a dimensionality reduction to be able to compare all 8 samples and see which are closest to each other in gene expression. As the annotation predicted around 4000 genes it would be difficult to visualize which samples are closest to each other. By doing a PCA the counts for each gene is transformed into 8 principal components with new values that captures the variance of the original dataset. For the plot the first two principal components that capture the most variance are plotted against each other. The tissues are differentiated by color and the cultivars by shape. The axes also display the amount of variance captured by both PCA components. 

![image](https://github.com/JuliaAncker/genomanalysis/assets/115481324/20e185e6-f928-43cf-bccb-39370d363d22)

As can be seen from the plot the first principal component seperate the cultivars and the second separate the tissue. One aril sample is far away from the other on both axes and one sample Musang King sample is far away from the others in the PCA 1 component. Two samples are from both aril tissue and the Musang King cultivar and should therefor reasonbly be close together in the PCA plot but are far away. This could be explained by the fact that the differential expression and counts are based on rna seq which changes all time as the fruit expresses new rna continuously, unlike DNA that stays the same. These results could therefor be a results of the samples being taken at different times or from different fruits and the the fruits therefor expressing different amounts of the genes at that point in the day. 
