
## Volcano plot

The results from the differential expression was visualized using a volcano plot. For both the comparison of cultivar and tissues the same threshold value were set to define the significant genes. Which means genes that have a large difference in expression as well as a high p-value meaning that they are statistically important. The threshold value for the p-value was set to below 0.05, and the threshold for the log2 fold changes was set to 1 meaning that the gene expression had to be double or half in comparison to be considered significant. So all genes that had a log2 fold change value higher than 1 and a p-value below 0.05 were significantly up-regulated and all genes that had a log2 fold change value lower than -1 and a p-value above 0.05 were significantly down-regulated. See Results and biological interpretation for the plots. 


### Comparing Cultivars

![image](https://github.com/JuliaAncker/genomanalysis/assets/115481324/1432813f-13ce-4b85-b474-533ac4d01edf)

_Figure showing the volcano plot of the down and up regulated genes when comparing the Monthong cultivar against the Musang King cultivar_


### Comparing tissue 

![image](https://github.com/JuliaAncker/genomanalysis/assets/115481324/ac0545ee-8903-4d6a-9583-150a7910cce1)

_Figure showing the volcano plot of the down and up regulated genes when comparing the root, stem and leaf tissue against the aril  tissue._

### Discussion

When comparing the two volcano plots it can be seen that the genes when comparing the cultivars are more compacted in the area were the log2 fold change value is between -1 and 1, meaning that there is not much difference in expression in these genes. Most genes that do have a larger difference in expression does have a  p - value higher than 0.05 and can therefor be considered not statistically significant. When looking at the volcano plot for the comparison of tissue there is a lot more genes that are shown to be significantly up and down regulated. It would be resonable that the comparison between tissue from the same cultivar would show a greater difference in gene expression than comparison between two cultivars from the same tissue as their is much more difference in the function of different tissues in one fruit than two fruits from different cultivars. 

## Heatmap 

Heathmaps were produced for both comparisons by finding the most significant genes from the differential expression. For the heathmaps the  thresholds for p-value and log2fold change was increased until an appropriate amount of genes could be selected. For the cultivar comparison the p-value and log2fold threshold were kept the same, because as can be seen in the volcano plot not so many significant regulated genes were found. For the tissue comparison many more significantly regulated genes were found by the volcano plot so for the heath map the p-value threshold was set to 0.0000001 and the log2fold threshold was set to 6. For each gene the the normalized counts of each gene for each sample in the comparison was calculated and plotted. 

### Comparing Cultivars 

![image](https://github.com/JuliaAncker/genomanalysis/assets/115481324/e76abe0e-ec78-40c3-9a80-654cd2d6bc0d)
_Figure showing the heath map of normalized gene counts when comparing Monthong cultivar against the Musang King cultivar_

### Comparing tissue

![image](https://github.com/JuliaAncker/genomanalysis/assets/115481324/9154bbc8-7e06-4a52-8dfb-37d5ede1abb4)
_Figure showing the heath map of normalized gene counts when comparing leaf, root and stem tissue against aril tissue._


### Discussion

The heath map shows the normalized counts for the most differentially expressed genes. From these two heath maps differences between specific samples are shown unlike the volcano plot where the samples with the same features are pooled for the differential expression comparison. There are differences in the samples with the same features, like the samples SR6040094 and SR6040097 that are both aril samples from Musang King. Some genes that are found to be highly differentially expressed in the aril tissue compared to the other tissues are shown here to be mostly expressed in just one of the aril samples. 

## PCA
The PCA was done as a dimensionality reduction to reduce the gene counts to two principal components in order to be able to plot all 8 samples in a 2d space showing their closeness to each other based on gene expression. As the annotation predicted around 4000 genes it would be difficult to visualize which samples are closest to each other with all 4000 features. By doing a PCA the counts for each gene is transformed into 8 principal components with new values that captures the variance of the original dataset. For the plot the first two principal components that capture the most variance are plotted against each other. The tissues are differentiated by color and the cultivars by shape. The axes also display the amount of variance captured by both PCA components. 

![image](https://github.com/JuliaAncker/genomanalysis/assets/115481324/20e185e6-f928-43cf-bccb-39370d363d22)
_PCA plot for all samples_

As can be seen from the plot the first principal component seperate the cultivars and the second separate the tissue. One aril sample is far away from the other on both axes and one Musang King sample is far away from the others in the PCA 1 component. Two samples are from both aril tissue and the Musang King cultivar and should therefor reasonbly be close together in the PCA plot but are far away. This could be explained by the fact that the counts are based on rna seq which changes all time as the fruit expresses new rna continuously, unlike DNA that stays the same. These results could therefor be a results of the samples not being gathered under the exact same conditions which is hard to do. In this PCA plot PCA 1 captures around 60 % of the variance and PCA 20% of the variance which in total makes up 80% of the variance in the dataset. Ideally one would like to have higher than 95% variance as 80% is not a total representation of the samples closeness in gene expression. 

## Functional annotation results

### Comparing cultivars with aril tissue 

| Gene Name | COG        | Function                                                                | log2FoldChange | p -value                |
| --------- | ---------- | ------------------------------------------------------------------- | -------------- | ------------------- |
| 835       | COG2124    | Secondary metabolites biosynthesis, transport, and catabolism          | -6.364          | 3.311e-09           |
| 1315      | COG0622    | Retrograde transport, endosome to Golgi                           | -3.398          | 0.0171              |
| 2561      | KOG0773@1  | Transcription, DNA binding, the chemical reactions and pathways resulting in the breakdown of the transcript body of a nuclear-transcribed mRNA with stalls in translation elongation | -5.053          | 0.000261            |
| 1572      | 2CMQD@1         | Protein import into chloroplast stroma                                                | 4.691           | 0.000417            |
| 172       | KOG2428@1  | Post-translational modification, protein turnover, and chaperones                       | 4.051           | 0.00167             |
| 1117      | 2B5EW@1    | Peroxiredoxin activity                                                               | 7.297           | 0.0474              |
| 2149      | KOG1792@1  | Lipid transport and metabolism                                                    | 8.678           | 0.000119            |
| 1755      | 28U0I@1    | WD40 repeats, function unknown                                                       | 4.421           | 0.000661            |
| 3665      | COG5243@1  | Post-translational modification, protein turnover, and chaperones                          | 3.852           | 0.000246            |
| 2761      | COG0451@1  | Carbohydrate transport and metabolism, cell wall/membrane/envelope biogenesis                | 7.779           | 4.62e-13            |
| 1160      | KOG2460@1  | Translation, ribosomal structure and biogenesis                                    | 4.618           | 0.00366             |
| 2504      | 2CFN3@1    | Function unknown                                                                            | 3.73            | 0.012               |

Table showing the most significant genes when comparing samples with only aril tissue from two different cultivars; Monthong and Musang King. Here the function of the gene found by eggnogmapper is also displayed. For this comparison Monthong was compared against Musang King meaning that the genes that have a negative log2 fold change value are down regulated in the Monthong Cultivar compared to the Musang King Cultivar and genes with positive log2 fold change value are up regulated in the Monthong Cultivar compared to the Musang King Cultivar.

### Comparing tissue in Musang King

| Gene Name | COG        | Function                                                                 | log2FoldChange | p -value               |
| --------- | ---------- | -----------------------------------------------------------------------  | -------------- | ------------------- |
| 121       | KOG2190@1  | Transcription                                                          | -6.546         | 7.797e-08           |
| 2251      | COG0626@1  | sulfur compound metabolic process                                      | -10.717        | 9.257e-21           |
| 1079      | 29FU5@1    | Function unknown                                                     | -7.621         | 6.718e-08           |
| 2710      | 2AQXS@1    | Enzyme inhibitor activity                                                     | -14.119        | 7.570e-18           |
| 2427      | 2CMA2@1    | Transcription                                                         | 8.888          | 1.735e-13           |
| 212       |arCOG06245@1        | UDP-arabinopyranose mutase activity                                              | 6.580          | 6.718e-08           |
| 3071      | 290FS@1    | Ethylene-activated signaling pathway                                                                   | 7.217          | 5.728e-08           |
| 3523      |2CXH5@1| Function unknown                                                             | 10.883         | 4.945e-10           |

Table showing the most significant genes when comparing the differential expression of the leaf stem and root tissue with the aril tissue in samples that all come from the same cultivar Musang King. Here the function of the gene found by eggnog mapper is also displayed. The genes that have a negative log2fold change value are therefore highly expressed in the aril tissue compared to the others and genes that have a positive value are not. 

### Discussion

Table 1 and  show the most up and down regulated as well as the most statistically significant genes along with their p value, and log2 fold change value as well as their function from the functional annotation done with eggnog mapper. However just because a gene is up regulated in the aril tissue or the Musang King tissue does not nessecerily mean that they are responsible for the odor of the durian fruit. It is likely that most genes found here are differently expressed in the aril tissue compared to the fruit leaf and stem for many other reasons as these tissue differ from each other alot. This is also true for the difference in Monthong and Musang King cultivars and all expression differences found here could be due to many other differences in the fruits.  

The reference paper that this study was based on describes the odor of the durian fruit as "sulfury and onion like", making it possible to hypothesis that candidate genes would be linked to sulfur production related function. The article found an up regulation in sulfur, ethylene and lipid - related pathways in the durian fruit which could possibly be the reason for the odor. Out of all these 20 genes it was only one that had a sulfur related function which was gene 2251, and it was involved in sulfur compound metabolic processes. This gene was down regulated in the root leaf and stem compared to the aril tissue with a log2fold change value of -10.717 and had a p-value of 9.257e-21 indicating that it is a very low statistical chance that the high down regulation would have occurred by chance. Aril is the fruit tissue so it would be reasonable that the sulfur metabolism genes were unregulated in this tissue making this a very possible candidate gene for the odor. This gene did not show upp as a significant gene when comparing the different cultivars so for further analysis of this gene the log2fold change and p-value was examined. Gene 2251 had a log2fold change value of -0.567 and a p-value of 0.851 when comparing the Monthong cultivar with the Musang King cultivar. One could expect that the genes responsible for the smell of the fruit would be down regulated in the smell less cultivar as well, which is the gene 2251 was. However the  down regulation is very low and the p -value is very high meaning that it is very likely to find these results by random. This indicates that high down regulation in root leaf and stem could be due to something else.  Gene 3071 has a function related to ethylene pathways and was up regulated in the root leaf and stem tissue compared to the aril tissue with a log2fold change value of 7.217 and a p-value 5.728e-08. Since this gene is related to the ethylene pathways but is not unregulated in the aril tissue it could be that this gene is in some way related to inhabitation of the pathways or blocking them in some other way. When looking at the differential expression for this gene when comparing cultivars the log2fold change was 0.24273943384549 and the p - value was 0.959891100930564. Like for gene 2255 the expression is in the same direction in both comparisons but was much lower and the p - value indicates that the difference is not statistically relevant. 

### Conclussion on candidate genes

From this study no actually conclusion can be made about the cause of the Durian fruit odor. Comparing the results here to the results from the paper of which this study is based shows that not the same results were achieved. The article found stronger evidence for their suggestion of sulfur, ethylene and lipid related pathways. The difference in results could be due to a difference in genetic material, for the assembly and annotation. The reference paper used all genomic material for their assembly and annotation while this study was done using only sequenced data from the tenth scaffold, this was done due to time limitations. This means that genes related to the odor that was found by the reference paper might not have been present in this study. For this study only 8 out of the 12 samples were used and samples from a third cultivar was not used at all. 

Based on the hypothesis made by the reference paper that genes related to  sulfur, ethylene and lipid related pathways were up regulated in the Durian fruit and looking at the highly differently expressed genes with related functions two genes can be defined as candidates for the Durain odor. Gene 2251 that is unregulated in the aril tissue compared to the root leaf and stem tissue and related to sulfur metabolism. The second one is gene 3071 that was down regulated in Musang King compared to Monthong and related to ethylene signaling pathways. These genes were only significantly differently expressed when comparing the tissue and not the cultivars indicating that this difference could be due to other differences than the odor it can't be said for certain. Both these genes has a possibility of being involved in the special odor of the Durain fruit but no real conclusions can be drawn from this study. 