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

For the complete code: 



## Extra Analysis: 