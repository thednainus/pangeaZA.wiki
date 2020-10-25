Steps used to analyse PANGEA data from South Africa.

* [**South Africa**](https://github.com/thednainus/pangeaZA/wiki/Analyses-of-South-Africa-data)
  - [Step 1: Get South African sequences from PANGEA extract](https://github.com/thednainus/pangeaZA/wiki/Analyses-of-South-Africa-data#step-1)
  - [Step 2: Get _gag_, _pol_ and _env_ from HIV genomic sequences](https://github.com/thednainus/pangeaZA/wiki/Analyses-of-South-Africa-data#step-2)
  - [Step 3: Get only gene sequences >= 800 bp](https://github.com/thednainus/pangeaZA/wiki/Analyses-of-South-Africa-data#step-3)
  - [Step 4: Subtype sequences per gene](https://github.com/thednainus/pangeaZA/wiki/Analyses-of-South-Africa-data#step-4)
  - [Step 5: Download GenBank HIV sequences](https://github.com/thednainus/pangeaZA/wiki/Analyses-of-South-Africa-data#step-5)
  - [Step 6: Get sequences from PANGEA](https://github.com/thednainus/pangeaZA/wiki/Analyses-of-South-Africa-data#step-6)
  - [Step 7: Create FASTA database for blast](https://github.com/thednainus/pangeaZA/wiki/Analyses-of-South-Africa-data#step-7)
  - [Step 8: Merge databases for blast](https://github.com/thednainus/pangeaZA/wiki/Analyses-of-South-Africa-data#step-8)
  - [Step 9: _blastn_ per gene](https://github.com/thednainus/pangeaZA/wiki/Analyses-of-South-Africa-data#step-9)
  - [Step 10: Get 3 best matches](https://github.com/thednainus/pangeaZA/wiki/Analyses-of-South-Africa-data#step-10)
  - [Step 11: Get metadata for best matches](https://github.com/thednainus/pangeaZA/wiki/Analyses-of-South-Africa-data#step-11)
    * [For GenBank CGR sequences](https://github.com/thednainus/pangeaZA/wiki/Analyses-of-South-Africa-data#genbank-cgr-sequences)
    * [For PANGEA CGR sequences](https://github.com/thednainus/pangeaZA/wiki/Analyses-of-South-Africa-data#pangea-cgr-sequences)
  - [The case of _env_ gene](https://github.com/thednainus/pangeaZA/wiki/Analyses-of-South-Africa-data#the-case-of-env-gene)
  - [Step 12: DNA sequence alignment](https://github.com/thednainus/pangeaZA/wiki/Analyses-of-South-Africa-data#step-12)
  - [Step 13: Removal of drug resistance sites](https://github.com/thednainus/pangeaZA/wiki/Analyses-of-South-Africa-data#step-13)
  - [Step 14: Detection of recombinant sequences](https://github.com/thednainus/pangeaZA/wiki/Analyses-of-South-Africa-data#step-14)
  - [Step 15: Removal of additional CGR sequences](https://github.com/thednainus/pangeaZA/wiki/Analyses-of-South-Africa-data#step-15)
  - [Step 16: Estimation of phylogenetic trees](https://github.com/thednainus/pangeaZA/wiki/Analyses-of-South-Africa-data#step-16)
  - [Final DNA sequence alignment](https://github.com/thednainus/pangeaZA/wiki/Analyses-of-South-Africa-data#final-alignment)


### **South Africa**

  - Wait for ML runs to finish then run bash scripts. Read about scripts [here](https://github.com/thednainus/pangeaZA/wiki#bash-scripts).
  - After running bash scripts, you should have the best ML tree. Remove the last 0,0 that RAxML add to the newick file. I remember that this would cause tree to show as rooted instead of unrooted.
  - Run [treedater](https://github.com/emvolz/treedater) on the best ML tree. You can use R scripts [treedater_gag.R](https://github.com/thednainus/pangeaZA/blob/master/Analyses/Scripts/R-scripts/South_Africa/treedater_gag.R), [treedater_pol.R](https://github.com/thednainus/pangeaZA/blob/master/Analyses/Scripts/R-scripts/South_Africa/treedater_pol.R), and [treedater_env.R](https://github.com/thednainus/pangeaZA/blob/master/Analyses/Scripts/R-scripts/South_Africa/treedater_env.R).



**NOTE** that scripts used for treedater analyses are organized in three sets per gene. For example: _treedater_pol.R_, _pol.R_ and _get_SA_data.R_. You should run script **treedater_pol.R only**. The other two scripts are sourced inside this script or pol.R.


***

***
## BASH SCRIPTS

Because I run the search for best maximum likelihood tree in parallel and using [RAxML-NG](https://github.com/amkozlov/raxml-ng), I wrote the bash scripts located [here](https://github.com/thednainus/pangeaZA/tree/master/Analyses/Scripts/bash-scripts) to pos-process all the files that are generated. 

[ML_script.sh](https://github.com/thednainus/pangeaZA/tree/master/Analyses/Scripts/bash-scripts/ML_script.sh) is used to pos-process files generated when searching for the best maximum likelihood tree.

[bootstrap_script.sh](https://github.com/thednainus/pangeaZA/tree/master/Analyses/Scripts/bash-scripts/bootstrap_script.sh) is used to pos-process files for the bootstrapped trees.

**ALWAYS REMEMBER TO CHANGE IN SCRIPT THE DIRECTORY IN WHICH YOUR FILES ARE LOCATED**


***

**VERSION OF PROGRAMS I USED**

[MAFFT](https://mafft.cbrc.jp/alignment/software/) version 7.427 (2019/Mar/24)

[RAxML-NG](https://github.com/amkozlov/raxml-ng) version  0.8.1

[RDP4](http://web.cbio.uct.ac.za/~darren/rdp.html) version 4.97

[AliView](http://ormbunkar.se/aliview/) version 1.18.1

[R](https://www.r-project.org/) version 3.5.1 

[BLAST command line applications](https://www.ncbi.nlm.nih.gov/books/NBK279690/) version 2.6.0+

[EDirect](https://www.ncbi.nlm.nih.gov/books/NBK179288/) version 11.1




