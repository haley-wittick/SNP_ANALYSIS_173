# SNP_ANALYSIS_173

## Purpose: 
To identify homozygous SNPs that differ between a PEPC-KO of ME34V *Setaria viridis* and a NMU mutagenized, recovered growth line of the same species. This is a rough cleaning and filtering should be continued after allele frequency depths and genotypes are obtained. 

This pipeline was developed and executed on the Washington State University High Performance Computing (HPC) cluster using a Uniex environment with Bash and Python scripting. The following software and tools were accessed through the HPC module system are needed to run the analysis:

## Setup Needed: 
### Modules to load:
- module load StdEnv
- module load fastp/0.23.2
- module load bwa_mem2/2.2.1
- module load samtools/1.21
- module load bcftools/1.20.0
### Input files:
- Reference genome (Setaria viridis Me34V --> Whole Genome Sequence)
- Paired-end sequencing FASTQ files (Family 173 NMU line --> forward and reverse whole genome sequence) 
## Usage: 
1. Usage: Include example commands and/or screenshots showing how the scripts are meant to be used and in what order. 
## Output:
- output file: .tab
tab delimited file containing:
  - allele depths
  - genotype qualities
  - individual genotypes
- This file should be used for further filtering to narrow SNP genotype differences based on quality and allele depth 
