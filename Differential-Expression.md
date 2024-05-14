The next step of the analysis was to perform a differential expression to compare gene expression in the different tissues and different cultivars. For the differential expression the rna seq expression files from each sample, from the STAR rna mapping, were counted against the braker annotation and counts files were created with each gene listed as well as the number of times it had been expressed in that sample. To be able to properly compare and find genes that are differently expressed the samples have been divided into two groups. The first group was all the aril samples, these samples were used to compare differences between the two cultivars; Monthong and Musang King. The second group was all the Musang King samples, these samples were used to compare differences between the tissues. It was important to differentiate the samples in this way so that the results could be analyzed and to know for certain that the difference were because of either a difference in cultivar or a difference in tissue. Calculating a differential expression using all samples could lead to misleading results even if the design is specified as either tissue or cultivar.  

## Counts with Htseq

The counts for the rna seq files were done with htseq version 2.0.2. Htseq takes the mapped rna seq bam files from STAR as well as the genemark.gtf from braker and counts the amount of times that that gene is expressed in the specific sample. This code was run 8 times in a loop to create one counts file for each sample. 

**Command**

htseq-count -f bam -s no "$bamfile" "$genemark_file" > "$output_file"

**Flags**

-f specifies the type of input file. \
-s specifies that that the input file is not stranded 

The output from htseq was 8 text files with the gene counts for each sample. 

## Differential expression Deseq2

The differential expression was run twice using Deseq2. The first time it was run with only the samples with aril tissue and the design was specified as cultivar to compare the gene expression in the Musang King and Monthong cultivars. The second time it was run with only the Musang King samples and the design was specified as tissue to compare the gene expression in the root, leaf, stem and aril tissue. When comparing the cultivars the Monthong cultivar was compared against the Musang King cultivar and when comparing the tissue the root, stem and leaf tissues were compared against the aril tissue. The differential expression finds genes that are up and down regulated by calculating the log2 fold changes when comparing the gene counts from the different samples. The log2 fold change value is calculated by dividing the expression (in this case the counts) of one type of sample sample with the expression of an other type of sample and then taking the logarithmic (log2) value of that to get an easier scale to compare. In this case the log2 fold change for each gene was calculated first by dividing the expression in all the aril Mothong Samples with the expression in all the aril Musang King samples and then by dividing the expression in the Musang King root leaf and stem samples with the expression in all the Musang King aril samples.  Deseq2 also calculated a p-value that is used for statistical importance. This means how likely is it that it this difference in expression will be found randomly. A low p -value indicates that the difference in expression is very statistically unlikely to be found by chance and is therefor a significant difference. 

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

The result matrix (res) was used to create a volcano plot and a heath map for both comparisons and were also used to choose the most significant genes for functional annotation. 

## Volcano plot

For both the comparison of cultivar and tissues the same threshold value were set to define the significant genes for the volcano plot. Which means genes that have a large difference in expression as well as a high p-value meaning that they are statistically important. The threshold value for the p-value was set to below 0.05, and the threshold for the log2 fold changes was set to 1 meaning that the gene expression had to be double or half in comparison to be considered significant. So all genes that had a log2 fold change value higher than 1 and a p-value below 0.05 were significantly up-regulated and all genes that had a log2 fold change value lower than -1 and a p-value above 0.05 were significantly down-regulated. See Results and biological interpretation for the plots. 

## Heatmap 

Heathmaps were produced for both comparisons by finding the most significant genes. For this the thresholds for p-value and log2fold change was increased until an appropriate amount of genes could be selected. For the cultivar comparison the p-value and log2fold threshold were kept the same as in the volcano plot as not so many significant regulated genes were found. For the tissue comparison many more significantly regulated genes were found by the volcano plot and the p-value threshold was set to For each gene the the normalized counts of each gene for each sample in the comparison was calculated and plotted. See Results and biological interpretation for the heat maps.  

## PCA

The PCA was done as a dimensionality reduction to be able to compare all 8 samples and see which are closest to each other in gene expression. As the annotation predicted around 4000 genes it would be difficult to visualize which samples are closest to each other. By doing a PCA the counts for each gene is transformed into 8 principal components with new values that captures the variance of the original dataset. The dataset can then be plotted in 2d using the first two principal components. See Results and biological interpretation for the PCA plot.
