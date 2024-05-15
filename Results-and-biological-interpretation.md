
## Volcano plot

For both the comparison of cultivar and tissues the same threshold value were set to define the significant genes for the volcano plot. Which means genes that have a large difference in expression as well as a high p-value meaning that they are statistically important. The threshold value for the p-value was set to below 0.05, and the threshold for the log2 fold changes was set to 1 meaning that the gene expression had to be double or half in comparison to be considered significant. So all genes that had a log2 fold change value higher than 1 and a p-value below 0.05 were significantly up-regulated and all genes that had a log2 fold change value lower than -1 and a p-value above 0.05 were significantly down-regulated. See Results and biological interpretation for the plots. 


### Comparing Cultivars

![image](https://github.com/JuliaAncker/genomanalysis/assets/115481324/1432813f-13ce-4b85-b474-533ac4d01edf)

_This figure shows the volcano plot of the down and up regulated genes when comparing the Monthong cultivar against the Musang King cultivar_


### Comparing tissue 

![image](https://github.com/JuliaAncker/genomanalysis/assets/115481324/ac0545ee-8903-4d6a-9583-150a7910cce1)

_This figure shows the volcano plot of the down and up regulated genes when comparing the root, stem and leaf tissue against the aril  tissue._

### Discussion

When comparing the two volcano plots it can be seen that the genes when comparing the cultivars are more compacted in the area were the log2 fold change value is between -1 and 1, meaning that there is not much difference in expression in these genes. Most genes that do have a larger difference in expression does have a  p - value higher than 0.05 and can therefor be considered not statistically significant. When looking at the volcano plot for the comparison of tissue there is a lot more genes that are shown to be significantly up and down regulated. It would be resonable that the comparison between tissue from the same cultivar would show a greater difference in gene expression than comparison between two cultivars from the same tissue as leaf and fruit are much more different than two fruits from different cultivars. 

## Heatmap 

Heathmaps were produced for both comparisons by finding the most significant genes. For this the thresholds for p-value and log2fold change was increased until an appropriate amount of genes could be selected. For the cultivar comparison the p-value and log2fold threshold were kept the same as in the volcano plot as not so many significant regulated genes were found. For the tissue comparison many more significantly regulated genes were found by the volcano plot and the p-value threshold was set to 0.0000001 and the log2fold threshold was set to 6. For each gene the the normalized counts of each gene for each sample in the comparison was calculated and plotted. See Results and biological interpretation for the heat maps.  

### Comparing Cultivars 

![image](https://github.com/JuliaAncker/genomanalysis/assets/115481324/e76abe0e-ec78-40c3-9a80-654cd2d6bc0d)
_Figure showing the heath map of normalized gene counts when comparing cultivars_

### Comparing tissue

![image](https://github.com/JuliaAncker/genomanalysis/assets/115481324/9154bbc8-7e06-4a52-8dfb-37d5ede1abb4)
_Figure showing the heath map of normalized gene counts when comparing tissues_


### Discussion

The volcano plots showed an amount of genes that were significantly up or down regulated. The heath map instead shows the amount of counts for the most differentialy expressed genes and the counts for each sample. Here it differences between samples from the same type can be seen. Sample SR.. and sample SR.. are both from Musang King and Aril tissue but still have a big difference in counts. It can all be seen that root and leaf are closer than stem. 

## PCA
The PCA was done as a dimensionality reduction to reduce the gene counts to two principal components in order to be able to plot all 8 samples in a 2d space showing their closeness to each other based on gene expression. As the annotation predicted around 4000 genes it would be difficult to visualize which samples are closest to each other. By doing a PCA the counts for each gene is transformed into 8 principal components with new values that captures the variance of the original dataset. For the plot the first two principal components that capture the most variance are plotted against each other. The tissues are differentiated by color and the cultivars by shape. The axes also display the amount of variance captured by both PCA components. 

![image](https://github.com/JuliaAncker/genomanalysis/assets/115481324/20e185e6-f928-43cf-bccb-39370d363d22)
_PCA plot for all samples_

As can be seen from the plot the first principal component seperate the cultivars and the second separate the tissue. One aril sample is far away from the other on both axes and one sample Musang King sample is far away from the others in the PCA 1 component. Two samples are from both aril tissue and the Musang King cultivar and should therefor reasonbly be close together in the PCA plot but are far away. This could be explained by the fact that the differential expression and counts are based on rna seq which changes all time as the fruit expresses new rna continuously, unlike DNA that stays the same. These results could therefor be a results of the samples being taken at different times or from different fruits and the the fruits therefor expressing different amounts of the genes at that point in the day. 


## Functional annotation results

### Comparing tissue in Musang King

| Gene Name | COG        | Function                                                                 | log2FoldChange | p -value               |
| --------- | ---------- | -----------------------------------------------------------------------  | -------------- | ------------------- |
| 121       | KOG2190@1  | Transcription                                                          | -6.546         | 7.797e-08           |
| 2251      | COG0626@1  | sulfur compound metabolic process                                      | -10.717        | 9.257e-21           |
| 1079      | 29FU5@1    | Function unknown                                                     | -7.621         | 6.718e-08           |
| 2710      | 2AQXS@1    | Enzyme inhibitor activity                                                     | -14.119        | 7.570e-18           |
| 2427      | 2CMA2@1    | Transcription                                                         | 8.888          | 1.735e-13           |
| 212       |arCOG06245@1        | UDP-arabinopyranose mutase activity                                              | 6.580          | 6.718e-08           |
| 3071      | 290FS@1    | Transcription                                                                   | 7.217          | 5.728e-08           |
| 3523      |2CXH5@1| Function unknown                                                             | 10.883         | 4.945e-10           |


Table 1 shows the most significant genes when comparing samples with only aril tissue from two different cultivars; Monthong and Musang King. For this comparison Mothong was compared against Musang King meaning that the genes that have a negative log2 fold change value are down regulated in the Monthong Cultivar compared to the Musang King Cultivar and genes with positive log2 fold change value are up regulated in the Monthong Cultivar compared to the Musang King Cultivar. Based on only the differential expression of the regulation of these genes it is hard to draw any conclusion of genes responsible for the smell of the fruit. Genes involved in blocking the smell would be upregulated and genes responsible for producing the smell would be down regulated therefor it cannot be said with certainty that any expression is resposible. These differences that are found could be due to other differences in the cultivars and the functional annotation is therefor done to see the function of these genes. Some of the genes have function unknown and many of them have very broad and vague function. The only gene which function could be connected to the odor is the gene 2251 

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

Table 2 shows the most significant genes when comparing the differential expression of the leaf stem and root tissue with the aril tissue in samples that all come from the same cultivar Musang King. Just like for the comparison of cultivars it is hard to draw a conclusion about a gene responsible for the odor of the fruit. 

### Discussion

Table 1 and  show the most up and down regulated as well as the most statistically significant genes along with their p value, and log2 fold change value as well as their function from the functional annotation done with eggnog mapper. Eggnogmapper finds many potential functions for the genes. Looking at the p - value for all these genes the conclusion that they all have statistically significant expression differences can be made. However that does not nessecerily mean that they are responsible for the odor of the durian fruit. It is likely that most genes found here are differently expressed in the aril tissue compared to the fruit leaf and stem for many other reasons as these tissue differ from each other alot. It is also very likely that the Monthong and Musang King cultivars differ in many more ways than just the aril and the genes found here could just as likely be involved in other differences. Looking

The reference paper that this study was based on describes the odor of the durian fruit as "sulfury and onion like", making it possible to hypothesis that candidate genes would be linked to sulfur production related function. The article found an up regulation in sulfur, ethylene and lipid - related pathways in the durian fruit which could possibly be the reason for the smell. Out of all these 20 genes it was only one that had a sulfur related function which was gene 225, and it was involved in sulfur compound metabolic processes. This gene was down regulated in the Mothong cultivar compared with the Musang King cultivar with a log2fold change value of -10.717 and had a p-value of 9.257e-21 indicating that it is a very low statistical chance that the high down regulation would have occurred by chance. Musang King is a cultivar were the fruit has the strong sulfur smell were as Mothong is a smell less cultivar, and since this gene was unregulated in the cultivar with the odor and had a high statistical significance it could be linked to the odor. This gene did not show upp as a significant gene when comparing the different tissues in the Musang King cultivar but for further analysis of this gene the log2fold change and p-value was examined. Gene 2251 had a log2fold change value of -0.567 and a p-value of 0.851 for the tissues stem root and leaf were compared against aril tissue. One could expect that the genes responsible for the smell of the fruit are down regulated in the smell less cultivar compared to the cultivar that smells those genes would also be down regulated in the root stem and leaf tissues compared to the aril tissue as the aril tissue is the one with the smell. The gene 2251 is down regulated in the leaf root and stem tissues compared to the aril tissue but the down regulation is very low and the p -value is very high meaning that it is very likely to fin these results by random. Gene 3071 has a function related to ethylene and lipid pathways and was downregulated in the Monthong cultivar compared to the Musang King with a log2fold change value of 7.217 and a p-value 5.728e-08. This gene unlike the other however is not upregulated in the cultivar with the odor. It could be that this gene is in some way related to inhabitation of the pathways or blocking them in some other way. 


### Conclussion on candidate genes

From this study no actually conclusion can be made about the cause of the Durian fruit odor. Comparing the results here to the results from the paper of which this study is based shows that not the same results were achieved. The article found stronger evidence for their suggestion of sulfur, ethylene and lipid related pathways. The difference in results could be due to a difference in genetic material for the assembly and annotation. The reference paper used all genomic material for their assembly and annotation while this study was done using only sequenced data from the tenth scaffold, this was done due to time limitations. This means that genes related to the odor that was found by the reference paper might not have been present in this study. For this study only 8 out of the 1 samples were used and samples from a third cultivar was not used at all. 

Based on the hypothesis made by the reference paper that genes related to  sulfur, ethylene and lipid related pathways were unregulated in the Durian fruit and looking at the highly differently expressed genes with related functions two genes can be defined as candidates. Gene 2251 that is unregulated in the Musang King cultivar compared to the odorless Mothong Cultivar and related to sulfur metabolism. The second one is gene 3523 that was down regulated in Musang King compared to Monthong and related to ethylene signaling pathways. Both these genes has a possibility of being involved in the special odor of the Durain fruit but no real conclusions can be drawn from this study. 