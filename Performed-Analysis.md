## Basics Analysis: 

### GENOME ASSEMBLY 

Canu 

Genome assembly is the first step that was performed because it is required also in the next analysis. 
Input = raw DNA reads – PacBio Long Reads 
Canu was used and therefore no reads preprocessing was required as Canu already includes the correction step while assembling the genome. 
Important to remark that Canu did not stop on read quality – even if there were some low-quality data, it did not stop --- reformulate and change. 
Information about the genome is found in literature (reference paper) and it was therefore provided to Canu. 

Script: 
`canu -p L_ferriphilum_assembly\
 -d /home/chiar/genome_analysis/01_genome_assembly/canu\
 genomeSize=2.57m useGrid=false\
 -pacbio-raw /home/chiar/genome_analysis/data/DNA_raw_data/*`

The complete code is [here](https://github.com/cdallas8/GenomeAnalysis_Project/blob/main/Code/canu_script). 

In detail: 

-p – prefix of the output file. In this case it is: L_ferriphilum_assembly
-d – output directory. In this case: /home/chiar/genome_analysis/01_genome_assembly/canu
genomeSize: parameter giving the approximate value of the genome size in Mbp - 2.5 m 







## Extra Analysis: 