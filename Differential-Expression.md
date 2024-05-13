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

For both the comparison of cultivar and tissues the same cut of value were set define the significant genes for the volcano plot. Which means genes that have a large difference in expression as well as a high p-value meaning that they are statistically important. The cut of value for the p-value was set to above 0.5, and the cut of for the log2 fold changes was set to 1 meaning that the gene expression had to be double of half in comparison to be considered signinfant. So all genes that had a log2 fold change value higher than 1 and a p-value above 0.5 were significantly up-regulated and all genes that had a log2 fold change value lower than -1 and a p-value above 0.5 were significantly down-regulated. See Results and biological interpretation for the plots. 

## Heatmap 

Heathmaps were produced for both comparisons by finding the most significant genes. For this the thresholds for p-value and log2fold change was increased until an appropriate amount of genes could be selected. For each gene the the normalized counts of each gene for each sample in the comparison was calculated and plotted. See Results and biological interpretation for the heat maps.  

## PCA

The PCA was done as a dimensionality reduction to be able to compare all 8 samples and see which are closest to each other in gene expression. As the annotation predicted around 4000 genes it would be difficult to visualize which samples are closest to each other. By doing a PCA the counts for each gene is transformed into 8 principal components with new values that captures the variance of the original dataset. For the plot the first two principal components that capture the most variance are plotted against each other. The tissues are differentiated by color and the cultivars by shape. The axes also display the amount of variance captured by both PCA components. See Results and biological interpretation for the PCA plot.
