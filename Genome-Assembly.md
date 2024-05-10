The genome of the Durian fruit was assembled using Pac-bio long reads WGS and Illumina short reads WGS.

##Illumina FastQC Quality Controll

The illumina short reads were quality controlled using FastQC 

## Pac-bio Assembly - FLYE 

Pacb-bio assembly job was run with the FLYE software. The input was the WGS Pac Bio long-reads. Output was a fasta file with the assembled genome. The job ran for ""  

## Illumina Mapping - BWA

Illumina mapping was done with BWA. The illumina short reads were 2 paired reads and both the forward and reverse read were mapped against the genome assembly generated from FLYE. The output was 

## Assembly Correction - Pilon

## Assembly Quality Controll - QUAST 

## Assembly Finetuning - RepeatMasker

