## Background

The project is based on the paper by Christel et al (2018): [Multi-omics reveal the lifestyle of the acidophilic, mineral-oxidizing model species Leptospirillum ferriphilumT](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5772234/). <br/>
The aim of this project is to reproduce and discuss the results of the above cited paper and to get a better understanding of the bioinformatics workflow related to real world data analyses.

This study presents a complete and high-quality circular genome of _Leptospirillum ferriphilum_. The analysis of this newly sequenced genome, together with functional omics data, allowed an in-depth and complete characterization of this organism's metabolic potential. The adaptation strategies for growing on the copper mineral chalcopyrite were investigated as this bacteria is of relevant importance in the industrial process of biomining. <br/>

The genome was sequenced using PacBio single-molecule real time (SMRT) long-read sequencing. 

## General Pipeline 

The choice of the software that are used for the analysis are chosen based on the data type. The aim is to use a selection of softwares which perform the most reliable analysis and consequently good results, given the input. The input data for this project are: PacBio SMRT long-reads (DNA) and Illumina short-reads (RNA). <br/> 

### Basic Analysis:

A potential pipeline for the basics analysis is shown below: 

Step | Method | Time | Short Description
--- | --- | --- | --- 
Genome Assembly | Canu | 11.5 h (2 cores) | Assembly of the pre-processed PacBio reads
Assembly Quality Assessment | QUAST | < 15' (1 core) | Checking the quality of the assembly
Functional Annotation | Prokka | <5' (1 core)| Different genome parts are investigated based on their function. 
Synteny Comparison | BLAST | <5' | Compare closely related genomes
RNA reads Pre-Processing | FastQC, Trimmomatic | 15', 15' for each file (2 cores) | Quality check of the raw RNA reads (before and after) and trimming
Mapping RNA | BWA | 5 h (2 cores) | Mapping and counting RNA reads 
Reads counting | HTseq | 8h | Count the number of genes that map to the genome 
Differential Expression | DESeq2 | | Investigate changes in gene expression levels 

In this pipeline, pre-processing of raw DNA reads is missing because both the quality control and trimming steps are included in the genome assembly step. For this step the assembler Canu is used (there are different kinds of assembler based on the data type). It is a de-novo whole genome shotgun that is indicated for long-reads and should therefore work well for the PacBio long-reads that are available. As cited above, Canu performs three steps: Correct, Trim and Assemble. Canu furnishes therefore information about the reads that were discarded after trimming - this knowledge may affect the analysis and the results. The input data are raw PacBio SMRT long-reads and the obtained output is an assembled genome. <br/>

A quality assessment of the assembly is then performed using QUAST. I decided to use this software as it is fast. The input is the assembled genome obtained in the previous step and the output is a quality assessment of it - dotplot. <br/>

Genome annotation is performed using Prokka which combines multiple tools for the annotation or prokaryotic genomes. It considers both structural and functional annotation and it is pretty fast. It takes as input the assembled genome sequence and output a labelled genome sequence with the relevant features. <br/>

The fully assembled genome will be used to infer synteny with closely-related species - this will be done using BLASTn. In this case I will most probably use the same strand they are using on the paper for comparison. 

A reads quality control must be performed to the raw RNA reads before RNA mapping. The pre-processing pipeline includes the quality control and trimming step. Quality control is performed before and after trimming and this is essential to firstly, assess the quality of the raw data and secondly, after removing the low quality parts of the reads, to double check the quality. For this step FastQC can be used for quality control and Trimmomatic for trimming. Trimming is a long and space consuming step. The input for the pre-processing pipeline is raw RNA short-reads from Illumina and the output are the reads with higher quality. This step in fact, increases the quality of the reads, but of course, it mainly depends on the initial quality of the raw reads. <br/>

For RNA mapping BWA is used. It is a package for mapping low-divergence sequences against a reference genome. It works for sequences that do not present intron-exon structures, it is therefore indicated for bacteria RNA. The output of the previous step is taken as an input for RNA mapping and the alignment of the RNA reads against the genome (in .sam format), is given as output. <br/>

From the obtained alignment, reads counting is performed by HTseq which is a python package used to count the number of reads mapping to different genomic features - this allows to roughly get an estimation of the genes and their expression. Reads counting is a fundamental step to then analyze the expression of particular genes and to perform differential expression analysis. Differential expression analysis can be performed with DESeq2. <br/>

Attention: Genome Assembly and Differential Expression Analysis Pipelines require long time. Need to schedule it well and let it run overnight. <br/>

### Extra Analysis: 

Some other extra analysis that may be performed are the following: 

Step | Method 
--- | --- 
Assembly refinement and comparison with other software | MUMmerplot/QUAST for quality check <br/>
Annotation refinement (verification and improvement) | EggNOGmapper <br/>
Analysis of metabolic and other functional capabilities |  <br/>
Comparative genomics - comparison of genes in common with other species |  <br/>
Identification of other sequences within the genome (promoters, repeats, ...) | <br/>
Deeper analysis of the differential expression results | DESeq2 <br/>

### Data organization: 
Two datasets are used: PacBio SMRT DNA long-reads and Illumina RNA short-reads. It is important to keep a good data structure as there is a high amount of data. For this reason, I am planning to create a different folder for each analysis step in order to have all the information organized based on the performed analysis. It is important to use informative names for folders and files. Big files need to be compressed.  Moreover, it is essential also to keep the metadata, which in this case are information about the sequencing data and how it was generated.

### Time organization: 
My plan is to follow the timeframe available in Appendix III of the Student Manual, in particular the deadlines for the compulsory lab sessions and to use them as checkpoints. I am planning to finish all the planned analysis for the compulsory session of 13/05 and use these hours for small refinements and discussion about the performed analysis. 

Step | Deadline
--- | --- 
Genome assembly | 08/04/2022
Quality assessment | 08/04/2022
Genome annotation | 08/04/2022
Synteny comparison | 12/04/2022
Reads pre-processing FastQC, Trimmomatic | 18/04/2022
RNA mapping | 21/04/2022
Reads counting | 24/04/2022
Differential expression analysis | 27/04/2022
Move on with extra analysis | 
Last refinements/questions regarding the output analysis | 13/05/2022 
Finish wiki and prepare the presentation | 17/05/2022


