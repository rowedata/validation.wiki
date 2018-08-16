This project contains code to perform validation of GWAS results. There are a few R files there:

calculate_P_values.R -calculates p-values based on phenotype permutation on discovery sample (MGS).

cutting_custom_swd.R - cuts the genotype region of the validation dataset based on position of first and last element of the discovery region. 
genotype and phenotype files are saved to: /storage/nipm/kerimbae/validation

validation_pval.R -calculates validation p-value using mean metric compared to usual sum to account for difference in length between discovery and validation regions. 

What is also there are bash scripts performing the runs necessary for validation.
The bash scripts are located in cloud computing environment : /home/kerimbae/progs/pimass/pimass/input/newpbs 
