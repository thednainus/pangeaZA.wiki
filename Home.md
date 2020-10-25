Steps used to analyse PANGEA data from South Africa.

* [**South Africa**](https://github.com/thednainus/pangea/wiki/Analyses-of-South-Africa-data)
  - [Step 1: Get South African sequences from PANGEA extract](https://github.com/thednainus/pangea/wiki/Analyses-of-South-Africa-data#step-1)
  - [Step 2: Get _gag_, _pol_ and _env_ from HIV genomic sequences](https://github.com/thednainus/pangea/wiki/Analyses-of-South-Africa-data#step-2)
  - [Step 3: Get only gene sequences >= 800 bp](https://github.com/thednainus/pangea/wiki/Analyses-of-South-Africa-data#step-3)
  - [Step 4: Subtype sequences per gene](https://github.com/thednainus/pangea/wiki/Analyses-of-South-Africa-data#step-4)
  - [Step 5: Download GenBank HIV sequences](https://github.com/thednainus/pangea/wiki/Analyses-of-South-Africa-data#step-5)
  - [Step 6: Get sequences from PANGEA](https://github.com/thednainus/pangea/wiki/Analyses-of-South-Africa-data#step-6)
  - [Step 7: Create FASTA database for blast](https://github.com/thednainus/pangea/wiki/Analyses-of-South-Africa-data#step-7)
  - [Step 8: Merge databases for blast](https://github.com/thednainus/pangea/wiki/Analyses-of-South-Africa-data#step-8)
  - [Step 9: _blastn_ per gene](https://github.com/thednainus/pangea/wiki/Analyses-of-South-Africa-data#step-9)
  - [Step 10: Get 3 best matches](https://github.com/thednainus/pangea/wiki/Analyses-of-South-Africa-data#step-10)
  - [Step 11: Get metadata for best matches](https://github.com/thednainus/pangea/wiki/Analyses-of-South-Africa-data#step-11)
    * [For GenBank CGR sequences](https://github.com/thednainus/pangea/wiki/Analyses-of-South-Africa-data#genbank-cgr-sequences)
    * [For PANGEA CGR sequences](https://github.com/thednainus/pangea/wiki/Analyses-of-South-Africa-data#pangea-cgr-sequences)
  - [The case of _env_ gene](https://github.com/thednainus/pangea/wiki/Analyses-of-South-Africa-data#the-case-of-env-gene)
  - [Step 12: DNA sequence alignment](https://github.com/thednainus/pangea/wiki/Analyses-of-South-Africa-data#step-12)
  - [Step 13: Removal of drug resistance sites](https://github.com/thednainus/pangea/wiki/Analyses-of-South-Africa-data#step-13)
  - [Step 14: Detection of recombinant sequences](https://github.com/thednainus/pangea/wiki/Analyses-of-South-Africa-data#step-14)
  - [Step 15: Removal of additional CGR sequences](https://github.com/thednainus/pangea/wiki/Analyses-of-South-Africa-data#step-15)
  - [Step 16: Estimation of phylogenetic trees](https://github.com/thednainus/pangea/wiki/Analyses-of-South-Africa-data#step-16)
  - [Final DNA sequence alignment](https://github.com/thednainus/pangea/wiki/Analyses-of-South-Africa-data#final-alignment)

***
## TO DO

***

### **South Africa**

  - Wait for ML runs to finish then run bash scripts. Read about scripts [here](https://github.com/thednainus/pangea/wiki#bash-scripts).
  - After running bash scripts, you should have the best ML tree. Remove the last 0,0 that RAxML add to the newick file. I remember that this would cause tree to show as rooted instead of unrooted.
  - Run [treedater](https://github.com/emvolz/treedater) on the best ML tree. You can use R scripts [treedater_gag.R](https://github.com/thednainus/pangea/blob/master/Analyses/Scripts/R-scripts/South_Africa/treedater_gag.R), [treedater_pol.R](https://github.com/thednainus/pangea/blob/master/Analyses/Scripts/R-scripts/South_Africa/treedater_pol.R), and [treedater_env.R](https://github.com/thednainus/pangea/blob/master/Analyses/Scripts/R-scripts/South_Africa/treedater_env.R).

**NOTE THAT I still have not had the time to fix additional scripts sourced inside these R scripts, such as [gag.R](https://github.com/thednainus/pangea/blob/master/Analyses/Scripts/R-scripts/South_Africa/gag.R), [pol.R](https://github.com/thednainus/pangea/blob/master/Analyses/Scripts/R-scripts/South_Africa/pol.R), and [env.R](https://github.com/thednainus/pangea/blob/master/Analyses/Scripts/R-scripts/South_Africa/env.R)**
  
I have added sample collection date to all CGR sequences in which metadata was not available. However, I still have not had the time to organize csv file in a way that my script would read it. You can find these metadata can found [here](https://github.com/thednainus/pangea/tree/master/Analyses/Blast_source/South_Africa/Metadata). 

Data in csv should be organized as in this example located [here](https://github.com/thednainus/pangea/blob/master/inst/data/SA/SA_src_metadata_example.csv)

OR alternatively, a new script should be written that can make use of the [metadata](https://github.com/thednainus/pangea/tree/master/Analyses/Blast_source/South_Africa/Metadata) as currently is.

**NOTE** that scripts used for treedater analyses are organized in three sets per gene. For example: _treedater_pol.R_, _pol.R_ and _get_SA_data.R_. You should run script **treedater_pol.R only**. The other two scripts are sourced inside this script or pol.R.

***

