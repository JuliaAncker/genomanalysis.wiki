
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


## Results for significant genes. 

### Comparing tissue in Musang King
| Gene Name | COG        | Function                                                                 | log2FoldChange | padj                |
| --------- | ---------- | -----------------------------------------------------------------------  | -------------- | ------------------- |
| 121       | KOG2190@1  | Transcription                                                          | -6.546         | 7.797e-08           |
| 2251      | COG0626@1  | sulfur compound metabolic process                                      | -10.717        | 9.257e-21           |
| 1079      | 29FU5@1    | Function unknown                                                     | -7.621         | 6.718e-08           |
| 2710      | 2AQXS@1    | Function unknown                                                       | -14.119        | 7.570e-18           |
| 2427      | 2CMA2@1    | Transcription                                                         | 8.888          | 1.735e-13           |
| 212       | -          | UDP-arabinopyranose mutase activity                                              | 6.580          | 6.718e-08           |
| 3071      | 290FS@1    | Transcription                                                                   | 7.217          | 5.728e-08           |
| 3523      | -          | Function unknown                                                               | 10.883         | 4.945e-10           |


Table 1 shows the most significant genes when comparing samples with only aril tissue from two different cultivars; Monthong and Musang King. For this comparison Mothong was compared against Musang King meaning that the genes that have a negative log2 fold change value are down regulated in the Monthong Cultivar compared to the Musang King Cultivar and genes with positive log2 fold change value are up regulated in the Monthong Cultivar compared to the Musang King Cultivar. Based on only the differential expression of the regulation of these genes it is hard to draw any conclusion of genes responsible for the smell of the fruit. Genes involved in blocking the smell would be upregulated and genes responsible for producing the smell would be down regulated therefor it cannot be said with certainty that any expression is resposible. These differences that are found could be due to other differences in the cultivars and the functional annotation is therefor done to see the function of these genes. Some of the genes have function unknown and many of them have very broad and vague function. The only gene which function could be connected to the odor is the gene 2251 

### Comparing cultivars with aril tissue 

| Gene Name | COG        | Function                                                                | log2FoldChange | padj                |
| --------- | ---------- | ------------------------------------------------------------------- | -------------- | ------------------- |
| 835       | COG2124    | Secondary metabolites biosynthesis, transport, and catabolism          | -6.364          | 3.311e-09           |
| 1315      | COG0622    | Retrograde transport, endosome to Golgi                           | -3.398          | 0.0171              |
| 2561      | KOG0773@1  | Transcription, DNA binding, the chemical reactions and pathways resulting in the breakdown of the transcript body of a nuclear-transcribed mRNA with stalls in translation elongation | -5.053          | 0.000261            |
| 1572      | -          | Protein import into chloroplast stroma                                                | 4.691           | 0.000417            |
| 172       | KOG2428@1  | Post-translational modification, protein turnover, and chaperones                       | 4.051           | 0.00167             |
| 1117      | 2B5EW@1    | Function unknown                                                                | 7.297           | 0.0474              |
| 2149      | KOG1792@1  | Lipid transport and metabolism                                                    | 8.678           | 0.000119            |
| 1755      | 28U0I@1    | WD40 repeats, function unknown                                                       | 4.421           | 0.000661            |
| 3665      | COG5243@1  | Post-translational modification, protein turnover, and chaperones                          | 3.852           | 0.000246            |
| 2761      | COG0451@1  | Carbohydrate transport and metabolism, cell wall/membrane/envelope biogenesis                | 7.779           | 4.62e-13            |
| 1160      | KOG2460@1  | Translation, ribosomal structure and biogenesis                                    | 4.618           | 0.00366             |
| 2504      | 2CFN3@1    | Function unknown                                                                            | 3.73            | 0.012               |

Discussion

Table 1 and  show the most up and down regulated as well as the most statistically significant genes along with their p value, and log2 fold change value as well as their function from the functional annotation done with eggnog mapper. Eggnogmapper finds many potential functions for the genes along with percentage for each function as we know from the article that the smell is somewhat sulfur like a hypothesis could therefor be to look for sulfur related function in the gene. Out of all these 20 genes it was only one that had a sulfur related function which was gene 225, and it was involved in sulfur compound metabolic processes. This gene was down regulated in the Monthong cultivar compared with the Musang King cultivar with a log2fold change value of -10.717 and had a p-value of 9.257e-21 indicating that it is a very low statistical chance that the high down regulation would have occurred by chance. Musang King is a cultivar were the fruit has the strong sulfur smell were as Monthong is a smell less cultivar, and seeing this large downregulation along with a low p-value could indicate that this gene could be involved in the the cause of the smell. This gene did not show upp as a significant gene when comparing the different tissues in the Musang King cultivar but for further analysis of this gene the log2fold change and p-value was examined. Gene 2251 had a log2fold change value of -0.567 and a p-value of 0.851. For the tissues stem root and leaf were compared against aril tissue. One could expect that the f genes responsible for the smell of the fruit are down regulated in the smell less cultivar compared to the cultivar that smells those genes would also be down regulated in the root stem and leaf tissues compared to the aril tissue as the aril tissue is the one with the smell. The gene 2251 is down regulated in the leaf root and stem tissues compared to the aril tissue but the down regulation is very low and the p -value is very high meaning that it is very likely to fin these results by random. Therefor no significant conclusions can be made analyzing the gene in the different tissues. 