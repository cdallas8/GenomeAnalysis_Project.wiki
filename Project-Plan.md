## Background

The project is based on the paper by Christel et al (2018): [Multi-omics reveal the lifestyle of the acidophilic, mineral-oxidizing model species Leptospirillum ferriphilumT](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5772234/)
The aim of this project is to reproduce and discuss the results of the above cited paper and to get a better understanding of the bioinformatics workflow related to real world data analyses.

This study presents a complete, circular genome of _Leptospirillum ferriphilum_. The analysis of this newly sequenced genome, mRNA transcripts and protein concentrations allowed an in-depth and complete characterization of this organism's metabolic potential. The adaptation strategies for growing on the copper mineral chalcopyrite have been investigated. 

The genome was sequenced using PacBio single-molecule real time (SMRT) long-read sequencing which .. and allowed the assembly of a circular genome. 

## General Pipeline 

Basics Analysis: 

Step | Method | Time | Description
--- | --- | --- | --- 
Reads Pre-processing | Trimmomatic | 15' for each file | includes trimming + quality check (trimming was already performed)
Genome Assembly | Canu | 11.5 h (2 cores) | assembly of the pre-processed PacBio reads
Assembly Quality Assessment | Quast, MUMmerplot | < 15' (1 core), <5' (1 core)| checking the quality of the assembly
Functional Annotation | Prokka, EggNOGmapper | <5' (1 core), 1h (HMM algorithm) | function of the different genome parts is investigated. 
Synteny comparison | BLAST |  | compare closely related genomes 
Mapping RNA | BWA | 5h (2 cores) | mapping and counting RNA reads 
Analyzing Differential Expression | HTseq | 8h | investigate changes in expression levels 

Regarding the Reads Pre-Processing pipeline, some steps were already performed such as the quality control of raw reads and trimming. 
Long time steps for the Genome Assembly and Differential Expression Analysis Pipelines


Some other extra analysis that may be performed are the following: 
