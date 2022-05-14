## Basics Analysis: 

### GENOME ASSEMBLY 

Genome assembly is the first step that was performed because it is required also in the next analysis.

_Leptospirillum ferriphilum_ genomic DNA was sequenced using PacBio SMRT and raw DNA PacBio long reads are used as input. As raw data are available the first step that needs to be done is a quality control of the data. However, as the assembler Canu was used, no reads preprocessing was required as Canu already includes the correction step while assembling the genome. Canu pipeline consists of 3 steps: quality check, trimming and assembly. 

Input = raw DNA reads – PacBio Long Reads 

Script: 
`canu -p L_ferriphilum_assembly -d /home/chiar/genome_analysis/01_genome_assembly/canu genomeSize=2.57m useGrid=false stopOnReadQuality=false -pacbio-raw /home/chiar/genome_analysis/data/DNA_raw_data/*`

The complete code is [here](https://github.com/cdallas8/GenomeAnalysis_Project/blob/main/Code/canu_script). 

In detail: 

-p – prefix of the output file. In this case it is: L_ferriphilum_assembly
-d – output directory. In this case: /home/chiar/genome_analysis/01_genome_assembly/canu
genomeSize: parameter giving the approximate value of the genome size in Mbp - 2.5 m. This value is important as it gives Canu an estimation of the length of the genome that needs to be assembled in order to distribute the resources for the jobs to run. 
useGrid=false restricts Canu to using only the current machine
stopOnReadQuality=false as the quality of the reads is not optimal. If not set as false, if the software detects that the quality of the PacBio reads is not as high as it would be optimal it will stop the assembly. It should be false by default. 
-pacbio-raw indicates the type of the input reads. 

This code could be improved by creating an input and output path
INPUT = /home/chiar/genome_analysis/data/DNA_raw_data/*
OUTPUT = /home/chiar/genome_analysis/01_genome_assembly/canu
and then using these variables: 
canu -p L_ferriphilum_assembly -d $OUTPUT genomeSize=2.57m stopOnReadQuality=false -pacbio-raw $INPUT 

Important to remark that Canu did not stop on read quality – even if there were some low-quality data, it did not stop --- reformulate and change. 
Information about the genome is found in literature (reference paper) and it was therefore provided to Canu.

How many reads were excluded? How long are they? Is it relevant?
How many reads were trimmed? is it probably because of the adapters?  

The assembly produced different contigs. The circular ones have been extracted with the following command: 
`grep ">" L_ferriphilum_assembly.contigs.fasta  | grep Circular=yes`

>tig00000001 len=2561990 reads=3814 class=contig suggestRepeat=no suggestBubble=no suggestCircular=yes  
>tig00000010 len=4930 reads=26 class=contig suggestRepeat=no suggestBubble=yes suggestCircular=yes

The first one has a length of 2561990 which represents almost the entire length of the genome. Compare this to the contains that have been found in the reference paper. 

### QUALITY ASSESSMENT

When the assembly is performed and an assembled genome is available, a quality control is necessary to check that the obtained result actually is accurate enough to enable to build up more analysis with the assembly and to draw biological conclusions from the obtained output.

For this part, Quast was used. It took as input the assembly performed in the previous step. 

The code that was used is the following: 

`quast.py /home/chiar/genome_analysis/genome_assembly/canu/L_ferriphilum_assembly.contigs.fasta -o /home/chiar/genome_analysis/02_genome_eval/quast --threads 1 -r /home/chiar/genome_analysis/data/reference/OBMB01.fasta `

`-o` output directory
`-r` indicates the reference genome to which the assembled genome is compared to. The reference genome that was used is the genome obtained by Christel et. al (2017) 
`--threads` is the number of used threads

Comment on the result: 



## Extra Analysis: 