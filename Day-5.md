# Day3 ‐ 7. Phylogenetic placement and Pathphynder analysis
We will learn how to run the tool pathPhynder and find the best path for ancient sheep reads within the modern phylogeny.
## create VCF with snp-sites from multiple sequence alignment (MSA) file
snp-sites -v -c -o Aln_mafft_taxa_references.vcf Aln_mafft_taxa_references.fa
## make sure package stringr is installed
open R
library(stringr)
## if not install it:
install.packages("stringr")
quit()
## fix vcf file
Rscript /path_to_Rscript/fix_vcf.R Aln_mafft_taxa_references.vcf Aln_mafft_taxa_references_output.vcf
## fix consensus naming problem in vcf file (replace 1’s with “consensus”)
awk '{ if ($1 == "1") $1="consensus";}1' Aln_mafft_taxa_references_output.vcf | sed 's/ /\t/g' > Aln_mafft_taxa_references_fixed_output.vcf
## Create consensus for MSA.fa and index it
python /path_To_Script/get_consensus.txt Aln_mafft_taxa_references.fa Cons_Aln_mafft_taxa_references.fa
bwa index Cons_Aln_mafft_taxa_references.fa
## Create directory in pathPhynder_analysis folder
mkdir map_to_cons
## bwa mapping of Ovis reads to consensus: conda activate day1
bwa aln -l 1024 -n 0.001 -t 5 /path_to_folder/Consensus_Mafft_All_references.fa /path_to_folder/library.fq
| bwa samse /path_to_folder/Consensus_Mafft_All_references.fa  - /path_to_folder/library.fq
| samtools view -F 4 -q 25 -@ 5 -uS - | samtools sort -@ 5 -o library.sort.bam
## Count number of mapped reads
samtools view -c file.bam
# 8. Run pathPhynder
## Install pathPhynder
git clone https://github.com/ruidlpm/pathPhynder.git
## make a new .bash_profile
touch ~/.bash_profile
vi ~/.bash_profile
## ADD manually these lines, using the path where pahPhynder is installed:
"# .bash_profile
alias pathPhynder="Rscript /path_to_pathPhynder_folder/pathPhynder.R" "
## save file
Esc 
:wq
## source it
source ~/.bash_profile
## test it
pathPhynder -h
## Create directory in pathPhynder_analysis folder
mkdir pathphynder_results
## Assign informative SNPs to tree branches: use condo activate day2
phynder -B -o /path_to_folder/branches.snp /path_to_folder/Mafft_All_BEAST4.nwk /path_to_folder/Mafft_All_references_fixed_consensus.vcf
## Use conda activate r
## Install samtools
mamba install -c bioconda samtools
## Prepare data - this will output a bed file for calling variants and tables for phylogenetic placement
pathPhynder -s prepare -i /path_to_folder/Mafft_All_BEAST4.nwk -p taxa_pathphynder_tree -f /path_to_folder/branches.snp -r /path_to_folder/Consensus_Mafft_All_references.fa
## PathPhynder command1: ### only transversions
pathPhynder -s all -t 100 -m transversions -i /path_to_folder/Mafft_All_BEAST4.nwk -p /path_to_folder/taxa_pathphynder_tree -l /path_to_folder/bamlist.txt -r /path_to_folder/Consensus_Mafft_All_references.fa
## PathPhynder command2: ###transitions and transvertions
pathPhynder -s all -t 100 -i /path_to_folder/Mafft_All_BEAST4.nwk -p /path_to_folder/taxa_pathphynder_tree -l /path_to_folder/bamlist.txt -r /path_to_folder/Consensus_Mafft_All_references.fa
## Visualise pdf files with the results: download them.