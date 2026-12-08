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
**Step 1: Fastp - Cleaning sequencing reads**

fastp -i sample_1_fwd_read.fastq.gz -I sample_1_rev_read.fastq.gz --stdout \
      --detect_adapter_for_pe --length_required 50 |
      
**Step 2: BWA-MEM2 - cleaning the sequencing reads**

bwa-mem2 mem -p -R '@RG\tID:sample_1\tSM:sample_1' SvME34v.fasta - |

**Step 3: Samtools - Add mate information (confirm that reads are correctly located and paried), sort, mark duplicates and index the BAM file**

samtools collate -O - |
samtools fixmate -m - - |
samtools sort - |
samtools markdup - sample_1.sorted.bam 
samtools index sample_1.sorted.bam

**Step 4: BCFtools - Identify SNP variants, determine genotypes for each sample, and index the vcf file followed by filtering of variant SNPs and extracting allele-depth and genotype information**

bcftools mpileup -f SvME34v.fasta -Q 20 -q 20 -C 50 -d 500 -a AD,ADF,ADR \
    sample_1.sorted.bam sample_2.sorted.bam sample_3.sorted.bam |
bcftools call -mv -a GQ -Oz -o calls.vcf.gz 
bcftools index -t calls.vcf.gz
bcftools view -m2 -M2 -v snps -i 'QUAL>=20' calls.vcf.gz |
bcftools query -H -f '%CHROM\t%POS\t%REF\t%ALT\t%QUAL\t%INFO/DP[\t%SAMPLE\t%AD\t%ADF\t%ADR\t%GT\t%GQ]\n' \
  > calls.allele_depths.tab


## Output:
- output file: .tab
tab delimited file containing:
  - allele depths
  - genotype qualities
  - individual genotypes
- This file should be used for further filtering to narrow SNP genotype differences based on quality and allele depth 
