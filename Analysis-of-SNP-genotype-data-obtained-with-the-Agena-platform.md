# Table of content
<!-- MDTOC maxdepth:6 firsth1:0 numbering:0 flatten:0 bullets:0 updateOnSave:1 -->

[Introduction](#introduction)   
[Software requirements](#software-requirements)   
[1. Quality control of raw data](#1-quality-control-of-raw-data)   
&emsp;[1 1 Convert raw genotypes into PLINK format (ped and map files)](#1-1-convert-raw-genotypes-into-plink-format-ped-and-map-files)   
&emsp;[1 2 Obtaining missing rate statistics](#1-2-obtaining-missing-rate-statistics)   
&emsp;[1 3 Remove loci with more than 10% missing rate using PLINK](#1-3-remove-loci-with-more-than-10%-missing-rate-using-plink)   
[2. Plot SNP genotypes using R](#2-plot-snp-genotypes-using-r)   
&emsp;[2 1 Transform final SNP dataset from PLINK to VCF format using PGDSpider](#2-1-transform-final-snp-dataset-from-plink-to-vcf-format-using-pgdspider)   
&emsp;[2 2 Create separate VCF files for each SNP category for all populations](#2-2-create-separate-vcf-files-for-each-snp-category-for-all-populations)   
&emsp;[2 3 Phase the SNP genotypes of each VCF file (one per SNP category) using BEAGLE](#2-3-phase-the-snp-genotypes-of-each-vcf-file-one-per-snp-category-using-beagle)   
&emsp;[2 4 Recode and extract phased genotypes from VCF files into 0,1,2 format](#2-4-recode-and-extract-phased-genotypes-from-vcf-files-into-012-format)   
&emsp;[2 5 Create input TXT files for R to make plots for each scaffold for each SNP category](#2-5-create-input-txt-files-for-r-to-make-plots-for-each-scaffold-for-each-snp-category)   
&emsp;[2 6 Make a plot for each scaffold and SNP category using R](#2-6-make-a-plot-for-each-scaffold-and-snp-category-using-r)   
&emsp;[2 7 Make a summary image using Microsoft Power Point](#2-7-make-a-summary-image-using-microsoft-power-point)   
&emsp;[2 8 Final comments and recommendations](#2-8-final-comments-and-recommendations)   

<!-- /MDTOC -->

## Introduction

This tutorial will walk you through the main steps to obtain a final SNP dataset ready for population genetics analyses. It also includes instructions on how to make plots in R to visualize the distribution of genotypes across individuals and populations.

The dataset of raw genotypes that will be used in the tutorial is called `Sequenome_results_RAW_Jan102916.xlsx` and was generated in the paper [Lamichhaney *et al.* 2017](http://www.pnas.org/content/114/17/E3452.full). The dataset corresponds to the genotype of 384 herring individuals (192 from NW and 192 from NE Atlantic populations) in 115 SNPs obtained with the Agena (Sequenom) SNP genotyping platform.

These 115 SNPs correspond to 4 categories:

- **Shared SNPs**: 35 SNPs showing highly significant allele frequency differences among autumn- and spring-spawning populations that are shared in herring populations from NW and NE Atlantic.
- **Unique NE**: 35 SNPs showing highly significant allele frequency differences among autumn- and spring-spawning populations that are unique to herring from NE Atlantic.
- **Unique NW**: 35 SNPs showing highly significant allele frequency differences among autumn- and spring-spawning populations that are unique to herring from NW Atlantic.
- **Unique FB**: 35 SNPs showing highly significant allele frequency differences among autumn- and spring-spawning populations that are unique to herring from Fortune Bay (NW Atlantic).

> **Note: The "Unique FB" SNP set has been proven not to be informative. Thus, please exclude this set from the analysis.**

## Software requirements
Make sure these programs are installed/available in your computer:

- [R](https://www.r-project.org/)
- [PLINK](http://zzz.bwh.harvard.edu/plink/), version 1.9
- [BEAGLE](http://beast.community/beagle)
- [VCFtools](http://vcftools.github.io/)
- Microsoft Microsoft Excel

All the instructions are developed to be used in UNIX based operating systems (e.g. Ubuntu Linux or Mac).


## 1. Quality control of raw data

### 1 1 Convert raw genotypes into PLINK format (ped and map files)

We will use the whole genome analysis toolset called [PLINK](http://zzz.bwh.harvard.edu/plink/) to obtain missing data summary statistics and remove individuals and loci with high missing rate. This quality control of the raw data is necessary to obtain a curated SNP dataset for posterior analyses.

Genotypes directly obtained from the Agena platform come in the format "GT" for heterozygotes and "G" for homozygotes. We need to transform this format to the one required by PLINK, which is "G T" and "G G", respectively. For this, follow the next steps:

**i)**	Create two files, a Tab-limited file (`.txt`) with all the genotypes (no headers. Pop ID, or other info) and a `list.file` file, with a list of numbers (one number in a new line) correspondent to the number of columns (or SNPs) in the input file (e.g. I had 115 SNPs, the `list.infile` file has the numbers 1 to 115 in separate lines)

**To create the `*.txt` file,**
- Create a new file in Microsoft Excel
- Copy the genotypes and SNPs ID header in a new Microsoft Excel spread sheet

  > Note: Make sure you have a back up file with the info about population sample, sample ID, etc. and be very careful on keeping the same order for your genotypes and loci. In my case, I made an Microsoft Excel file summarizing all this, named: Sequenom_results_RAW_SORTED_Jan102016_FEB022016.xlsx

-	Sort SNPs in alphabetical order from left to right:
    -	Right click to a column > Column Width > 13 > OK
    -	Sort & Filter > Custom filter > Sort Option > Sort left to right > OK
    -	Sort by Row 1, Sort On Values, Order A to Z > OK
    > Note: I had to do this because needed to identify which SNPs are Canadian, shared, or unique, and I received the SNPs ID in alphabetical order.

-	Fill empty cells with zero (0), using the function "Find/Replace" in Microsoft Excel

-	Delete the SNP ID header (leave only the genotypes, genotypes should start in the first row and column)

-	Open a Terminal window, open `nano` text editor, copy (`Ctrl+C`) and paste (`Ctrl+V`) the genotypes from Microsoft Excel to `nano`. Save the file as `.txt` (e.g. all_SNPs_input.txt) (`Ctrl+X` – to exit `nano` editor, `Y`- to save changes).
For very big files, you can save the Microsoft Excel file into CSV format and use the commands below to replace the commas for spaces:

```
cat all_SNPs_input.csv | tr ',' ' ' > all_SNPs_input.txt
```

**To create the `list.file`,**
-	In Microsoft Excel, make a list of numbers correspondent to the number of columns (or total number of SNPs) of your input file (Agena raw file). For this, create a new row above the genotype data and make this series of numbers from 1 (SNP1) to the last column with data (SNPn). Right click in the corner of the last cell and select "Complete Series".

-	Select these numbers, copy, and "Paste Special", select "Values and Transpose", and copy them in a new spread sheet (in this way you have one number per new line).

-	Open a Terminal window, open `nano` editor, copy (`Ctrl+C`) and paste (`Ctrl+V`) the list of numbers from Microsoft Excel to Nano, and save the file as `list.file`. This file should look like this:

![Pic1](https://github.com/apfuentes/bioinfo-training/blob/master/pics_md/Picture1.png)

<br>

**ii)**	Use the scripts below to transform the format of the original genotypes to the one required by PLINK. The first script does it for each column separately, and the second one creates the final output file with all the columns.

> Note: Make sure you have the `*.txt` and `list.file` files created in the previous steps in the same folder where you have these scripts.

**Script name:** `change_format_GT_Sequenom_each_col.sh`

```
## This script will generate a separate file for each column, which are handy to have, as then you can randomly check results of a certain column if the script has worked properly or not.

## Note list.file is the list of number of columns (one number in a new line) until the last column of input file

#!/usr/sh

while read line
do
cat all_SNPs_input.txt  | awk -v line=$line '{print $line}' | sed 's/.\{1\}/& /g' | awk '{if (NF == 3) {print 0,0} else if (NF == 1) {print $1, $1} else {print $0}}' > $line.output ;

echo "####### $line has been done"
done <list.file
```

**Script name:** `make_output_file_GT_Sequenom.sh`

```
## Script to produce the final output file

#!/usr/sh

cat list.file | awk '{print $1".output"}' | tr '\n' '\t' | awk '{print "paste", $0}' | bash - > all_SNPs_output.txt
```

The final output file should look like this (e.g. all_SNPs_output.txt):

![Pic2](https://github.com/apfuentes/bioinfo-training/blob/master/pics_md/Picture2.png)

<br>

**iii)**	In Microsoft Excel, create the map and ped files for PLINK based on the output file of the last step. These two files are required by PLINK to run any analysis. Theses files have a specific structure. Follow the instructions given in this [website](http://pngu.mgh.harvard.edu/~purcell/plink/data.shtml#plink). Also, good examples of these input files can be found [here](https://www.cog-genomics.org/plink2/formats), [here](http://www.gwaspi.org/?page_id=145), and [here](http://www.shapeit.fr/pages/m02_formats/pedmap.html).

> Note: Remember these files should not have headers, genotypes should start in the first row. Be very careful on maintaining the genotype and SNP ID order (concordance between map and ped files).

My files looked like this:

Ped file

![Ped](https://github.com/apfuentes/bioinfo-training/blob/master/pics_md/ped.png)

Map file

![Map](https://github.com/apfuentes/bioinfo-training/blob/master/pics_md/map.png)

<br>

**iv)**	Save these files separately in TXT format. If you save them as TXT files from Microsoft Excel you would have extra invisible characters that can produce problems when running other software (learned from experience). So, I recommend you to open a Terminal window, open `nano` editor, copy (`Ctrl+C`) and paste (`Ctrl+V`) the data from Microsoft Excel to `nano`, and save the file as `.txt` (e.g. `all_SNPs.ped`, or `all_SNPs.map`). Or for big files, first save the file in CSV format (in Microsoft Excel) and then use the bash command below to transform commas for spaces while saving the file in TXT format:
```
cat all_SNPs.ped.csv | tr ',' ' ' > all_SNPs.ped.txt
```

> Note: Your files should have the extension .ped or .map. You can delete the txt extension in the Terminal window using:

```
mv all_SNPs.ped.txt all_SNPs.ped
mv all_SNPs.map.txt all_SNPs.map
```
<br>

### 1 2 Obtaining missing rate statistics

Verify if a SNP locus or individual need to be excluded from the final dataset due to high rate of missing data. The cut-off depends on how your data looks like and what the purpose of your study is. In my case, I used the criterion stated in PLINK (10% or 0.1).  

To generate a list genotyping/missingness rate statistics, use PLINK function called `--missing`, that is described [here](http://pngu.mgh.harvard.edu/~purcell/plink/summary.shtml#missing). The usage of this function follows this structure:

`plink --file data --missing`

This option creates two files, `plink.imiss` and `plink.lmiss`, which detail missingness by individual and by SNP (locus), respectively. For individuals, the format is:

```
     FID          Family ID
     IID          Individual ID
     MISS_PHENO   Missing phenotype? (Y/N)
     N_MISS       Number of missing SNPs
     N_GENO       Number of non-obligatory missing genotypes
     F_MISS       Proportion of missing SNPs
```
For each SNP, the format is:
```
     SNP          SNP identifier
     CHR          Chromosome number
     N_MISS       Number of individuals missing this SNP
     N_GENO       Number of non-obligatory missing genotypes
     F_MISS       Proportion of sample missing for this SNP
```

Command lines to run PLINK:
```
################## Running missing statistics in PLINK ####################
## Because I run the programs in UPPMAX; need to first load the modules. This does not apply in a Desktop computer.

module load bioinfo-tools
module load plink

## To check for summary statistics on missing genotypes use

plink –file all_SNPs --missing --out missing.ALL.SNPs

## Here you don't need to specify ped and map files since the program identify them from the shared name, 'all_SNPs' in this case
```

Open the resulting files in Microsoft Excel and make bar plots to visualize the loci and individuals with high missing rate:

![Miss1](https://github.com/apfuentes/bioinfo-training/blob/master/pics_md/miss1.png)

![Miss2](https://github.com/apfuentes/bioinfo-training/blob/master/pics_md/miss2.png)


When your dataset is small, you can use the “Conditional formatting option” in Microsoft Excel to identify the loci and individuals with missing data above 0.1 (F_MISS column), they can be highlighted in red:

![table1](https://github.com/apfuentes/bioinfo-training/blob/master/pics_md/table1.png)


Based on the results of the missing rate statistics generated by PLINK, I removed 7 individuals from the East Atlantic and created new ped and map files (`all_SNPs.377ind.map` and `all_SNPs.377ind.map`). There is a function in PLINK that does that for you but for some reason it did not work for me. I did it “manually” in Microsoft Excel. Then saved the new file as CSV from Microsoft Excel, and used this command line in bash to transform the commas into Tabs:

```
cat all_SNPs.377ind.ped.csv | tr ',' ' ' > all_SNPs.377ind.ped.txt

## Remove the txt extension
mv all_SNPs.377ind.ped.txt all_SNPs.377ind.ped
```
<br>

### 1 3 Remove loci with more than 10% missing rate using PLINK

PLINK has a function called `--geno` that removes loci from a dataset based on a cut-off value for missing rate. This is the command I used to remove loci with missing rate above 0.1 (10%) using PLINK:
```
######## Remove SNPs with missing rate above 10% (0.1) using PLINK ############
## The function --recode will create new ped and map files without these SNPs

plink --file all_SNPs.377ind --geno 0.1 --recode --out all_SNPs.377ind.filtered
```
Results from the PLINK run (shown in the screen):
```
Total genotyping rate is 0.970984.
7 variants removed due to missing genotype data (--geno).
108 variants and 377 people pass filters and QC.
```
To avoid confusion between file versions, I renamed the resulting file to the total number of SNPs that passed the filter:
```
mv all_SNPs.377ind.filtered.ped 108.SNPs.377ind.ped
mv all_SNPs.377ind.filtered.map 108.SNPs.377ind.map
```
> Note: If we have wanted to remove also individuals with low missing rate, we would have added the flag `--mind 0.1`.

<br><br>

## 2. Plot SNP genotypes using R
### 2 1 Transform final SNP dataset from PLINK to VCF format using PGDSpider

In order to make a plot to visualize the distribution of SNP genotypes across populations and samples, we first need to "phase" them using the program [BEAGLE](https://github.com/beagle-dev/beagle-lib) (documentation [here](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3243739/)) (more on "phasing" in step 2.3). BEAGLE version 4.0 (and later) requires input files in [VCF format](https://samtools.github.io/hts-specs/VCFv4.2.pdf) (VCF version 4.2 or later) (more about the VCF format can be found [here](https://gatkforums.broadinstitute.org/gatk/discussion/1268/what-is-a-vcf-and-how-should-i-interpret-it)). Therefore, the final SNP dataset obtained in step 1.3 with PLINK needs to be transformed into a VCF file format. For this, you can use the software package [PGDSpider](http://www.cmpg.unibe.ch/software/PGDSpider/). You need to have the PED and MAP files obtained with PLINK within the same directory as well as a SPID file that you can create using the GUI of the program.
```
########### PGDSpider to convert PLINK format into VCF format #############
## Within the PGDSpider directory, execute the GUI and follow the instructions
## Type the command below to execute the GUI in Ubuntu

sh ./PGDSpider2.sh

## Note: I added a map file and left the rest settings as default
## input file name: 108.SNPs.377ind.ped, and 108.SNPs.377ind.map
## spid file name: convert_ped_to_vcf_108SNps_377ind.spid
## output file name: 108.SNPs.377ind.allpops.vcf
```

> Note: I initially used [fcGENE](https://sourceforge.net/projects/fcgene/) to create the VCF file from MAP and PED files but when I run VCFtools to create separate VCF files for each SNP category I got an error message that warned the VCF input file did not have a correct header. I decided to try an alternative software and found PGDSpider. I used it and run VCFtools with no problem.

<br>

### 2 2 Create separate VCF files for each SNP category for all populations

Use the software package [VCFtools](https://vcftools.github.io/index.html), function `--snps <filename>`, to create separate VCF files for each SNP category (*Shared W-E, Unique E, Unique CA, Unique FB*) from the original VCF file (obtained in step 2.1).

First, create a TXT file with the ID of the SNPs for each category, **one ID per new line**. For this, open a Terminal window, open `nano` editor, copy (`Ctrl+C`) and paste (`Ctrl+V`) the list of SNPs ID from Microsoft Excel to `nano`, and save the file with a `.txt` extension. These TXT files look like this:

**Filename:** `shared.SNPs.IDs.txt`

```
CLUHAR000113
CLUHAR000114
CLUHAR000115
CLUHAR000116
CLUHAR000117
CLUHAR000119
CLUHAR00025
CLUHAR00026
CLUHAR00027
CLUHAR00029
CLUHAR00030
CLUHAR00031
CLUHAR00032
CLUHAR00033
CLUHAR00034
CLUHAR00035
CLUHAR00037
CLUHAR00038
CLUHAR00040
CLUHAR00041
CLUHAR00042
CLUHAR00043
CLUHAR00044
CLUHAR00046
CLUHAR00047
CLUHAR00048
CLUHAR00073
CLUHAR00074
CLUHAR00075
CLUHAR00076
CLUHAR00078
CLUHAR00079
```

**Filename:** `unique.CA.SNPs.IDs.txt`

```
CLUHAR0001
CLUHAR00010
CLUHAR00011
CLUHAR00012
CLUHAR000120
CLUHAR000121
CLUHAR00049
CLUHAR00051
CLUHAR00052
CLUHAR00054
CLUHAR00055
CLUHAR00057
CLUHAR00059
CLUHAR0006
CLUHAR00063
CLUHAR00064
CLUHAR00065
CLUHAR00067
CLUHAR00068
CLUHAR00069
CLUHAR0007
CLUHAR00070
CLUHAR00072
CLUHAR0008
CLUHAR00080
CLUHAR00081
CLUHAR00082
CLUHAR00083
CLUHAR00084
```

**Filename:** `unique.E.SNPs.IDs.txt`

```
CLUHAR000100
CLUHAR000101
CLUHAR000102
CLUHAR000103
CLUHAR000105
CLUHAR000106
CLUHAR000107
CLUHAR000108
CLUHAR000109
CLUHAR000110
CLUHAR00014
CLUHAR00015
CLUHAR00017
CLUHAR00018
CLUHAR00019
CLUHAR00020
CLUHAR00022
CLUHAR00023
CLUHAR00060
CLUHAR00061
CLUHAR00062
CLUHAR00085
CLUHAR00086
CLUHAR00087
CLUHAR00088
CLUHAR00089
CLUHAR00090
CLUHAR00091
CLUHAR00092
CLUHAR00094
CLUHAR00095
CLUHAR00096
CLUHAR00098
```

> Note: I did not include the SNP IDs that were removed by PLINK, but if you leave them, the program won’t find them anyways.

> For this exercise, **ignore the steps involving the category "Unique FB"**.

<br>

Use the commands below to create the separate VCF files:
```
########## Using VCFtools to create a VCF file for each SNP category ###########

# For shared SNPs
vcftools --vcf 108.SNPs.377ind.allpops.vcf --snps ./SNP_categories/shared.SNPs.IDs.txt --recode --out shared.SNPs.allpops.unphased

# For Unique CA SNPs
vcftools --vcf 108.SNPs.377ind.allpops.vcf --snps ./SNP_categories/unique.CA.SNPs.IDs.txt --recode --out unique.CA.SNPs.allpops.unphased

# For Unique E SNPs
vcftools --vcf 108.SNPs.377ind.allpops.vcf --snps ./SNP_categories/unique.E.SNPs.IDs.txt --recode --out unique.E.SNPs.allpops.unphased

# For Unique FB SNPs
vcftools --vcf 108.SNPs.377ind.allpops.vcf --snps ./SNP_categories/unique.FB.SNPs.IDs.txt --recode --out unique.FB.SNPs.allpops.unphased
```
The resulting VCF files for each category had this number of SNPs remaining:

- Shared SNPs - 32 SNPs (out of 34)
- Unique CA SNPs - 29 SNPs (out of 34)
- Unique E SNPs - 33 SNPs (out of 34)
- Unique FB SNPs - 14 SNPs (out of 15)

<br>

### 2 3 Phase the SNP genotypes of each VCF file (one per SNP category) using BEAGLE

[BEAGLE](https://faculty.washington.edu/browning/beagle/beagle.html) is a software package that performs genotype calling, genotype phasing, imputation of ungenotyped markers, and identity-by-descent segment detection. In general, phasing is the process of determining the parental source of a SNP's alleles (the As, Cs, Ts and Gs). A simpler way to put it, it is the process of trying to determine which allele came from the mother, and which came from the father. The benefit of phasing is being able to identify which ancestor a segment was inherited from (http://isogg.org/wiki/Phasing).

In our case, we do not have information of parents, so the phasing of genotypes consists of inferring from which chromosome an allele comes. For this, BEAGLE uses an algorithm based on the localized haplotype-cluster model (*Reference: Browning SR and Browning BL. (2007). Rapid and accurate haplotype phasing and missing data inference for whole genome association studies by use of localized haplotype clustering. Am J Hum Genet 81:1084-1097. doi:10.1086/521987*). Phasing helps in the visualization of genetic patterns when creating plots.

> Because at the time I run this analysis for the first time I couldn't install the latest Java version (1.8) in Ubuntu, I run [BEAGLE version 4.0](https://faculty.washington.edu/browning/beagle/b4_0.html#download) (instead of 4.1, the latest at that time).

Command used to run BEAGLE on the VCF file for each SNP category:
```
## Command used to run BEAGLE on the VCF file for each SNP category

# For shared SNPs
java -jar beagle.r1399.jar gt=shared.SNPs.allpops.unphased.recode.vcf out=shared.SNPs.allpops.phased

# For Unique CA SNPs
java -jar beagle.r1399.jar gt=unique.CA.SNPs.allpops.unphased.recode.vcf out=unique.CA.SNPs.allpops.phased

# For Unique E SNPs
java -jar beagle.r1399.jar gt=unique.E.SNPs.allpops.unphased.recode.vcf out=unique.E.SNPs.allpops.phased

# For Unique FB SNPs
java -jar beagle.r1399.jar gt=unique.FB.SNPs.allpops.unphased.recode.vcf out=unique.FB.SNPs.allpops.phased
```
BEAGLE will produce a compressed `*.gz` file with the name you indicated in the command line.

> Note: You can verify if the genotypes in the output file are phased or not by looking at the symbol that separates them. Phased genotypes are separated by “|” (e.g. 0|1, 1|1) whereas unphased genotypes are separated by “/” (e.g. 1/1, or 0/1).

<br>

### 2 4 Recode and extract phased genotypes from VCF files into 0,1,2 format

To make the plots in R we need to recode the genotype format of the VCF files. For this use VCFtools, function `–012`. This option outputs the genotypes as a large matrix.

Three files are produced:
1. File with suffix `.012`, contains the genotypes of each individual on a separate line. Genotypes are represented as 0, 1 and 2, where the number represents that number of non-reference alleles. 012 means, 0=homozygous for reference, A/A, 1 = heterozygous, A/B and 2=homozygous for variant allele, B/B. Missing genotypes are represented by -1.

2. File with suffix `.012.indv`, details the individuals included in the main file.

3. File with suffix `.012.pos`, details the site locations included in the main file, [source](https://vcftools.github.io/man_latest.html).

These are the commands used in VCFtools:

```
# For shared SNPs
vcftools --gzvcf shared.SNPs.allpops.phased.vcf.gz --012 --out shared.SNPs.allpops.phased.vcf

# For Unique CA SNPs
vcftools --gzvcf unique.CA.SNPs.allpops.phased.vcf.gz --012 --out unique.CA.SNPs.allpops.phased.vcf

# For Unique E SNPs
vcftools --gzvcf unique.E.SNPs.allpops.phased.vcf.gz --012 --out unique.E.SNPs.allpops.phased.vcf

# For Unique FB SNPs
vcftools --gzvcf unique.FB.SNPs.allpops.phased.vcf.gz --012 --out unique.FB.SNPs.allpops.phased.vcf
```
> Note: In case the version of VCFtools you are using is not reading "phased" genotype like 0|1, it is only expecting 0/1, you can convert VCF to PLINK files using VCFtools, and then use the line below to convert A/T/C/G to 0,1,2:
```
plink --file X --recode12 --tab --out Y
```

<br>

### 2 5 Create input TXT files for R to make plots for each scaffold for each SNP category

For each SNP category (0,1,2 format file), create separate TXT files for each scaffold (scaffold= SNPs in the same “chromosome” in the VCF file). For this, open each of the 0,1,2 files separately in Microsoft Excel. In each file, insert 4 new rows between populations, fill the cells with “3”, and insert one new column between scaffolds. You can later assign color "white" to these cells filled with "3s" in R to facilitate visualization. Write the correspondent scaffold number for each SNP group somewhere at the beginning of the file. This Microsoft Excel file looks like this:

![excel1](https://github.com/apfuentes/bioinfo-training/blob/master/pics_md/excel1.png)

In Microsoft Excel, select and copy the genotypes of each scaffold for all populations:

![excel2](https://github.com/apfuentes/bioinfo-training/blob/master/pics_md/excel2.png)

Open a Terminal window. Create a new TXT file in `nano` editor with the command:

```
nano <filename>.txt
```
Paste the genotypes of one scaffold for all populations in the `nano` editor (make sure no extra spaces are added at the end of the file, if so, delete them) and save them. The resulting file looks like this:

![pic4](https://github.com/apfuentes/bioinfo-training/blob/master/pics_md/Picture4.png)

Repeat these steps for the remaining scaffolds (changing the file name accordingly) and for the other SNP category files.

<br>

### 2 6 Make a plot for each scaffold and SNP category using R

Use the TXT files created in step 2.5 as input to create a plot of the genotypes in R. I chose color-blind friendly colors. The color-genotype equivalences are:

- 0 = 0/0 homozygote for the reference allele = red
- 1 = 0/1 or 0/1 heterozygote = yellow
- 2 = 1/1 homozygote for the variant allele = blue
- 3 is to distinguish among populations, break = white

This is the command I used in R:

>Note: Remember to update the "path" to your own files
```
##### R script to make plots for each scaffold for each SNP category #####
## Load necessary packages
library("gplots")
library("RColorBrewer")

## Set working directory
setwd("/path/8_Create_input_files_for_R/Shared")

## Upload your data as a table
y=read.table("/path/8_Create_input_files_for_R/Shared/test.txt", header=FALSE)

## Create a matrix with the data of your table
mat_data=data.matrix(y)

## creates a own color palette from red to green
my_palette <- colorRampPalette(c("red", "yellow", "blue", "white"))(n = 4)

## (optional) defines the color breaks manually for a "skewed" color transition
col_breaks = c(seq(-0.5,0.5,length=1),  # 0 = 0/0 homozygote for the reference allele = red
              seq(0.5,1.5,length=1),    # 1 = 0/1 or 0/1 heterozygote = yellow
              seq(1.5,2.5,length=1),    # 2 = 1/1 homozygote for the variant allele = blue
              seq(2.5,3.5,length=1),    # 3 is to distinguish among populations, break
              seq(3.5,3.6,length=1))

## Create a PNG file for the plot
png("plot_allpops_test.png",    # create PNG for the plot        
    width = 5*300,        # 5 x 300 pixels
    height = 30*300,
    res = 300,            # 300 pixels per inch
    pointsize = 8)

## Make the plot
heatmap.2(mat_data,
          Rowv=FALSE,
          Colv=FALSE,          # turn off column clustering
          scale="none",
          dendrogram=c("none"),     # only draw a row dendrogram
          main = "Test shared SNPs BoB chr3", # plot title
          density.info="none",  # turns off density plot inside color legend
          trace="none",         # turns off trace lines inside the plot
          margins =c(0.5,0.5),     # widens margins around plot
          key=FALSE,
          lwid=c(0.5,4),
          lhei=c(0.1,4),
          col=my_palette,
          breaks=col_breaks)

## Close the PNG device
dev.off()
```

Repeat this step for each file (SNP category). These are the parts of the script that you should modify each time:

-	Set working directory
-	Upload data as a table
-	Name of the PGN file
-	Title of the plot (main=title)

More ideas to make nicer heatmaps can be found [here](http://www2.warwick.ac.uk/fac/sci/moac/people/students/peter_cock/r/heatmap/) and [here](http://sebastianraschka.com/Articles/heatmaps_in_r.html).

<br>

### 2 7 Make a summary image using Microsoft Power Point

In a Power point, insert the plots of the scaffolds in each SNP category. I arranged them by geographical order from North to South (in the West) and South to North (in the East), and according to spawning time. Select all the images, right click and choose “Group”, then "Save as Image" (in PNG format).

For example, this is the summary image for shared SNPs:

![Pic5](https://github.com/apfuentes/bioinfo-training/blob/master/pics_md/Picture5.png)

<br>

### 2 8 Final comments and recommendations

Since you have to handle multiple files, I would recommend to create separate folders for each step, which allows you to keep track of file versions and groups of data. For example:


![Pic6](https://github.com/apfuentes/bioinfo-training/blob/master/pics_md/Picture6.png)

![Pic7](https://github.com/apfuentes/bioinfo-training/blob/master/pics_md/Picture7.png)

![Pic8](https://github.com/apfuentes/bioinfo-training/blob/master/pics_md/Picture8.png)

![Pic9](https://github.com/apfuentes/bioinfo-training/blob/master/pics_md/Picture9.png)
