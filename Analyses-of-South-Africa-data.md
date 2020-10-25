To analyse South Africa data, I used the latest extract of PANGEA data from 2019-04-16.

## **Step 1** 

Get all South African sequences and exclude duplicates.

Use R script [1.1_SA_getting_data_part1.R](https://github.com/thednainus/pangeaZA/blob/master/Analyses/Scripts/R-scripts/South_Africa/1.1_SA_getting_data_part1.R)

Total of 2,804 SA sequences, including duplicates.

After removing duplicated sequences, there are a total of 2,502 sequences.

**OBS.:** I removed sequence PG14-ZA100719 because DNA sequence was literally 2 base pairs. 

## **Step 2** 

Separate DNA sequences in the alignment into gene: _gag_, _pol_ and _env_. This was done using a reference sequence for subtype C; GenBank accession number KU319528. Because I had previously analysed SA data, I knew that the majority of SA sequences are from subtype C.

I used the [BLAST command line applications](https://www.ncbi.nlm.nih.gov/books/NBK279690/) in terminal to separate HIV genomes by gene.

```bash
blastn -query reference_subtype_C_pol.fasta
       -subject SA_all_data.fasta
       -max_target_seqs 3000
       -max_hsps 1
       -task "dc-megablast"
       -outfmt "10 sseid length seq"
       -out SA_pol.csv
```

## **Step 3** 

Get South African sequences in which length >= 800 bp per gene and save them as FASTA format.

Use R script [1.2_SA_getting_data_part2.R](https://github.com/thednainus/pangeaZA/blob/master/Analyses/Scripts/R-scripts/South_Africa/1.2_SA_getting_data_part2.R)

## **Step 4** 

Subtype sequences by gene using [COMET HIV-1](https://comet.lih.lu/index.php?cat=hiv1).
Results after running COMET. Files containing results were saved [here](https://github.com/thednainus/pangeaZA/tree/master/Analyses/Subtyping/SouthAfrica).

Numbers listed in table below was observed when running script [2_SA_subtyping.R](https://github.com/thednainus/pangeaZA/blob/master/Analyses/Scripts/R-scripts/South_Africa/2_SA_subtyping.R). I also used this script to save only sequences classified as subtype C as FASTA format. 

| Gene   | Subtype C  | non-subtype C  |
| -------|:----------:| :-------------:|
| _gag_  | 1,726      | 6              |
| _pol_  | 2,340      | 18             |
| _env_  | 1,592      | 40             |

## **Step 5**

Download HIV database from GenBank excluding sequences from South Africa. 

**Aim:** Create a database without sequences from South Africa. This will allow blast to only get sequences that are **not** from South Africa.

I downloaded GenBank FASTA sequences using [EDirect](https://www.ncbi.nlm.nih.gov/books/NBK179288/) and following command in terminal:

```bash
esearch -db nuccore
        -query "txid11676[Organism:noexp] AND 
               Human immunodeficiency virus 1 [porgn:--txid11676] NOT 
               country south africa [TEXT]" |
efetch -format fasta > GenBank_SAexcluded.fasta
```   

## **Step 6**

I got the all FASTA sequences from the latest extract of PANGEA dataset from 2019-04-16. I excluded all sequences from South Africa and in which country was unknown.

Use R script [3_SA_convert_PANGEA_toFASTA.R](https://github.com/thednainus/pangeaZA/blob/master/Analyses/Scripts/R-scripts/South_Africa/3_SA_convert_PANGEA_toFASTA.R)

## **Step 7**

Convert FASTA sequences (GenBank and PANGEA) to a blast database. Note that you run the command below for each fasta file to create a database. For more information on these commands see [BLAST command line applications](https://www.ncbi.nlm.nih.gov/books/NBK279690/).

```bash
makeblastdb -in mydb.fasta -dbtype nucl -parse_seqids

# mydb.fasta = the filename of the FASTA sequences downloaded from GenBank or the filename of the FASTA sequences
# saved from PANGEA
```

_Total of sequences in GenBank database:_ 776,969

_Total of sequences in PANGEA database:_ 9,602

**OBS.:** I replaced all "?" symbol in PANGEA FASTA sequences by "N" as blast/makeblast return an error message when "?" is present in the sequence. 



## **Step 8**

Merge GenBank and PANGEA databases into a single database. I used the following command in terminal, also using [BLAST command line applications](https://www.ncbi.nlm.nih.gov/books/NBK279690/).

```bash
blastdb_aliastool -dblist "mydb1 mydb2"
                  -dbtype nucl
                  -out mergedb
                  -title "mydb1 and mydb2 merged"

# mydb1 and mydb2 are the names of the databases created in Step 6.
```
_Total sequences in the merged database:_ 786,571

## **Step 9**

_blastn_ for _pol_, _gag_ and _env_ genes to select close global reference (CGR) sequences.

Command line used in terminal using [BLAST command line applications](https://www.ncbi.nlm.nih.gov/books/NBK279690/). Below is an example, and respective file names for query and output should be changed.

```bash
blastn -db merged_HIV_db_noSA
       -query SA_pol.fasta
       -task "megablast"
       -evalue 0.001
       -max_target_seqs 25
       -max_hsps 1
       -outfmt 5
       -out SA_pol.xml
```

## **Step 10**

Get 3 best matches for each South African sequence.

Use Python script [get_source_IDs.py](https://github.com/thednainus/pangeaZA/blob/master/Analyses/Scripts/Python-scripts/get_source_IDs.py)

This script returns two files: One file contains only the list of best matches, the second file contains the query sequence, the best match and order of best match. This second file might be useful in case you want to remove South African sequences from the alignment. In this case, it might be worth to check whether any CGR sequence should also be removed. 

Note that in this python script, you should change country name (to the country of interest) and directory names to save files.

## **Step 11**

### **GENBANK CGR SEQUENCES**

Get data for CGR sequences: metadata and FASTA sequence.

Use Python script [getGenBank.py](https://github.com/thednainus/pangeaZA/blob/master/Analyses/Scripts/Python-scripts/getGenBank.py).

**OBS.:** Before running this script I manually split results obtained in **Step 10**: I separated into two different files IDs from GenBank accession numbers and IDs from PANGEA data. **For this Python script I only use as input GenBank accession numbers.**

Metadata I am collecting are sampling date and country. Note that to I also save IDs in which country is not available. However, I manually removed these CGR sequences from alignment.

**Country was not available for the following CGR sequences:**

_gag_ gene: AX457080; AX753181; CQ827728; CQ891779; FW420563; FW503059; and GM836351.

_pol_ gene: AX457082; AX753183; FW503061; and GM836355.

_env_ gene: AX457084; AX457092; FW420571; FW503062; GM836357; KR608875; KC894134; and HIV1U07237 (This is the results using the "new" _env_ alignment (see [below](https://github.com/thednainus/pangeaZA/wiki/Analyses-of-South-Africa-data#the-case-of-env-gene)).

**OTHER SEQUENCES THAT WAS REMOVED**

I also removed CGR sequences in which was in one of the following category: non-functional provirus, non-functional genes, truncated and hypermutated sequences:

_gag_ gene: AY857000; AY857051; AY857062; AY857070; and AY857170

_pol_ gene: MF109567

_env_ gene: EF078278; MF109425; MF109486 MF109517; MF109528; MF109535; MF109539; MF109557; MF109560; MF109567; MF109579; MF109583; MF109604; MF109607; MF109653; MF109662; MF109670; MF109693; MF109712; KY229459; and JX239371.


### **PANGEA CGR SEQUENCES**

Get fasta sequences for PANGEA CGRs using R script [4_SA_get_PANGEA_CGR.R](https://github.com/thednainus/pangeaZA/blob/master/Analyses/Scripts/R-scripts/South_Africa/4_SA_get_CGR_PANGEA.R)



## **The case of _env_ gene**

When running Python scripts (**steps 10 and 11**) for the _env_ gene, I noticed a very high number of CGR sequences compared to _gag_ and _pol_ genes. Because of that, and after discussing with Erik, we decided to run **steps 9 to 11** on an aligned version of the _env_ gene. I used [GeneCutter](https://www.hiv.lanl.gov/content/sequence/GENE_CUTTER/cutter.html) to align sequences.

**What is the difference?**

In the aligned version of the _env_ gene, I manually removed three hypervariable regions in which seem the cause of having so many CGR sequences for _env_. I used [AliView](http://ormbunkar.se/aliview/) to check alignment and remove hypervariable regions. The "new" _env_ alignment was used a input in **step 9**.


## **Step 12**

I manually merged DNA sequences for South Africa, CGRs and outgroup sequences into a single file for _gag_, _pol_ and _env_ genes and aligned them using [GeneCutter](https://www.hiv.lanl.gov/content/sequence/GENE_CUTTER/cutter.html). I always check the box for _insert HXB2(K03455) for HIV-1_ and _do not translate_. The HXB2 sequence is necessary for checking for drug resistance sites.


After getting the alignment using [GeneCutter](https://www.hiv.lanl.gov/content/sequence/GENE_CUTTER/cutter.html), I manually removed all columns in which the majority of sequences have a gap. However, I left sequence HXB2 intact (and respective columns in the rest of the alignment) because the [big.phylo R package](https://github.com/olli0601/big.phylo) requires the HXB2 sequence to check for drug resistance sites in a sequence alignment.

**OBS.:** I also checked alignment using [AliView](http://ormbunkar.se/aliview/) and manually align regions of the alignment that seems misaligned. 


## **Step 13**

I removed drug resistance sites using script [5_SA_remove_drugResistance.R](https://github.com/thednainus/pangeaZA/blob/master/Analyses/Scripts/R-scripts/South_Africa/5_SA_remove_drugResistance.R).

After getting the alignment with the drug resistance sites removed, I removed sequence HXB2 from alignment, and finished removing columns in the alignment in which the vast majority of sequences have a gap. Note that I always keep the codon triplets in the sequence alignment. You can see your alignment by codon at the DNA level using [AliView](http://ormbunkar.se/aliview/).

## **Step 14**

I used the alignment generated in **Step 13** with [RDP4](http://web.cbio.uct.ac.za/~darren/rdp.html) to detect potential recombinant sequences.

The following sequences were removed from alignment because of they are potential recombinants:

**_gag_ gene:**
PG14-ZA100298; PG16-ZA004372 and PG14-ZA100948

**_pol_ gene:**
PG16-BW002602_CGR; PG14-ZA103040; PG14-ZA102068 and PG14-ZA101735

**_env_ gene:**

When I first run RDP4 in the _env_ alignment, I noticed that many sequences were classified as recombinants. However, many of them has the warning message suggesting that sequences PG14-ZA100090 and/or PG14-ZA100010 could actually be the recombinant sequences. I then decided to remove these two sequences from the alignment and re-run RDP4. After that the following sequences were removed: PG14-ZA100182; PG14-ZA100051; PG16-ZA004241; PG14-ZA102606; PG14-ZA100035; PG16-ZA004248; and HM638784.

## **Step 15**

I used [COMET HIV-1](https://comet.lih.lu/index.php?cat=hiv1) to check the subtype for CGR sequences.
I removed all sequences classified as non-subtype C.

**_gag_ gene:** 
AF286229; FJ853540; KC870034; KC870037; KC898992; KC990125; KY847823; PG14-BW000156; PG14-UG501572; and PG15-UG504273

**_pol_ gene:** 
JQ028388; PG14-BW000113; PG16-UG000765; and PG17-KE000231

**_env_ gene:**
HQ326126; JF346903; KY345767; KY345749; KY345768; AF286230; AY669747; EF117256; KY345765; AY894994; KX582249; MH000298; MH000296; JF346901; KF250378; AB023804; AF067157; AY669738; DQ367252; KF011493; KY229338; KY229341; KY229346; KY229344; GU329275; GU329302; GU329306; HM215254; KX907339; KY229342; KY229345; KY229339; KY229340; JF346906; KY346323; PG17-UG002505; PG15-UG000237; PG16-BW003270; and PG17-KE001141

## **Step 16**

Estimate phylogenetic tree for _gag_, _pol_ and _env_ genes. I used HKY+G and two partitions by codon position: one partition for codon 1 and 2, and a second partition for codon 3.


The table below show the number of outgroup, South African and CGR sequences in the alignment after removing recombinants.

| Gene   | #outgroup  | #South Africa  | #CGR   | Total |
| -------|:----------:| :-------------:|:------:|:-----:|
| _gag_  | 2          | 1,723          |764     |2,489  |
| _pol_  | 2          | 2,347          |484     |2,833  |
| _env_  | 2          | 1,580          |883     |2,465  |

With this alignment, I run the command below using [raxml-ng](https://github.com/amkozlov/raxml-ng) version 0.8.1.

```bash
raxml-ng --parse --msg alignment.fasta --model partitions.txt

# alignment.fasta = file name for the alignment 
# partitions.txt = file containing information for DNA substitution model and partitions
```

You can find the files I used with the command above for [_gag_](https://github.com/thednainus/pangeaZA/tree/master/Analyses/Alignments/South_Africa/byCodon/noRecombinants/gag), [_pol_](https://github.com/thednainus/pangeaZA/tree/master/Analyses/Alignments/South_Africa/byCodon/noRecombinants/pol), and [_env_](https://github.com/thednainus/pangeaZA/tree/master/Analyses/Alignments/South_Africa/byCodon/noRecombinants/env) genes.

Final trees were estimated using alignment in directory **raxml_parse_results_noIdentical**

The raxml-ng command above was used to estimate **memory requirement** and recommended **number of threads**.


**Identical sequences:**

After running the parse raxml command above, it identified identical sequences within the dataset. For CGR sequences I kept one sequence per identical pair of sequences, but I left identical sequences identified for PANGEA data.

For _gag_ gene, raxml identified 36 duplicates, two of which were from PANGEA data: PG17-ZA001885 = PG17-ZA001880; and PG14-ZA100519 = PG14-ZA100612. The rest of duplicated sequences were from CGRs. 

For _pol_ gene, raxml identified 12 duplicates; all from CGR sequences. 

For _env_ gene, raxml identified 43 duplicates; all from CGR sequences.

**OBS.:** When running the parse command above, it also generated a sequence alignment in which no duplicates were present. I used this alignment as a base to create the FINAL alignment to estimate phylogenetic tree (see [below](https://github.com/thednainus/pangeaZA/wiki/Analyses-of-South-Africa-data#final-alignment)).

**IMPORTANT WARNING:**

If you decide to use the reduced alignment file provided by RAxML, you should also use the partition file also provided by RAxML. The reduced alignment (when using a partition) will be a rearranged alignment, in which nucleotide in different partitions will be moved together. 

## **Final Alignment**

The table below show the number of outgroup, South African and CGR sequences in the FINAL alignment used to estimate phylogenetic trees using the Imperial College London cluster. All duplicated sequences were removed.

Outgroup sequences are from subtype D. GenBank accession numbers: AY371157 and K03454.

| Gene   | #outgroup  | #South Africa  | #CGR   | Total |
| -------|:----------:| :-------------:|:------:|:-----:|
| _gag_  | 2          | 1,723          |730     |2,455  |
| _pol_  | 2          | 2,337          |482     |2,821  |
| _env_  | 2          | 1,580          |840     |2,422  |








 

