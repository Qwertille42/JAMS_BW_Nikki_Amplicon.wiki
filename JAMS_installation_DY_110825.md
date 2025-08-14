# How to get JAMS running on your EMBL HPC Account
JAMSAmplicon assumes basic knowledge of Unix, HPC_slurm and R. Please see the [Slurm tutorial](https://hpc.nih.gov/docs/userguide.html) and [R tutorial](https://cran.r-project.org/doc/contrib/Paradis-rdebuts_en.pdf) for help before attempting installation and use if needed.


1. Log onto the EMBL HPC. Once on the cluster, we will git clone the following repository JAMS_BW_Nikki_Amplicon from GitHub.

```bash
mkdir -p $HOME/bin
cd $HOME/bin
git clone https://github.com/Qwertille42/JAMS_BW_Nikki_Amplicon.git
```

2. JAMS is an R package, so if this is your first time using R on the cluster, **FIRST** install one package in R to setup your R library folder correctly. If you have used R on the cluster already and installed packages, skip and move on to step 3.
```bash
#We will use the R module available on the cluster
module load R-bundle-CRAN/2024.11-foss-2024a
```
Then in R, do the following...
```R
install.packages("devtools")
#you will be prompted to start your own R library folder in your $HOME directory, please select yes
```

3. Install the JAMS package. This will take around 4/5 hours so just go get a nice brew and relax. 

```bash
#We will use the R module available on the cluster

module load R-bundle-CRAN/2024.11-foss-2024a
cd $HOME/bin/JAMS_BW_Nikki_Amplicon
./JAMSinstaller_BW --install
module unload R-bundle-CRAN/2024.11-foss-2024a
```


4. Verify installation. The documentation and help will display when this command is typed. 

```bash
JAMSAmplicon -h
```





## How to update JAMSAmplicon

To update JAMSAmplicon, just repeat the same instructions for the installations. This ensures a successful update.  

```bash
module load R-bundle-CRAN/2024.11-foss-2024a
cd $HOME/bin/JAMS_BW_Nikki_Amplicon
git pull
./JAMSinstaller_BW --install
module unload R-bundle-CRAN/2024.11-foss-2024a
```


## JAMS Amplicon Databases

To avoid all of us having copies of the same amplicon databases (which take up lots of space on our group share), I have put them in the following folder: /g/vangestel/Nikki/db/Amplicondb

Both the latest [pr2](https://app.pr2-database.org/pr2-database/) (protist database for 18S) and [silvia](https://www.arb-silva.de/) (bacterial and archae database for 16S) are located there. There are several versions in subfolders so feel free to explore around. JAMSAmplicon will **automatically detect** which database is needed for your chosen taxamethodology so just give it this path (/g/vangestel/Nikki/db/Amplicondb) when prompted for the option -a



## Test Installation


Now that we have JAMSAmplicon successfully installed, let's try to run the program! 

```bash
#!/bin/bash
#SBATCH --cpus-per-task=32 
#SBATCH --time=12:00:00
module load R-bundle-CRAN/2024.11-foss-2024a
module load cutadapt/4.4-GCCcore-12.2.0
JAMSAmplicon -p GGU_Aug122025_Euks_V4_SeqMethTesting
-t /g/vangestel/Nikki/Collabs/Gaby/Amplicon_extractions/Metadata/Metadata_Euks_V4_8_27_2024.tsv -y /g/vangestel/Nikki/Data/ -a /g/vangestel/Nikki/db/Amplicondb -M dada2pr2 -F CCAGCASCYGCGGTAATTCC -R ACTTTCGTTCTTGATYRA
```
Your metadata *-t* should look something like the following where there is one Sample column which corresponds to everything before _R1.fastq or _R2.fastq. For example, the first sample would then be: Unknown_CE266-002M0001

| ![](https://github.com/Qwertille42/JAMS_BW_Nikki_Amplicon/wiki/wikimedia/metadata_example.png)|


Your JAMSAmplicon raw reads **NEED** to be in named $SAMPLE_R1.fastq or $SAMPLE_R2.fastq. 



Example of minimum information needed to run JAMSAmplicon 
```bash
##JAMS requires the minimum following information. Please update all $ with all your infomation!!
JAMSAmplicon -p $My_Project -t $PATH/TO/MY/Metadata.tsv -y $PATH/TO/MY/SEQUENCES -a /g/vangestel/Nikki/db/Amplicondb -M $dada2_or_dada2pr2 -F $MYFORWARDPRIMER -R $MYREVERSEPRIMER

#-M should change to dada2 for 16S and dada2pr2 for 18S
```

### 1. Make our test swarm 



## GABY: I think hee is missing to list the outputs that you expect after running JAMS, and include that it might take several hours (in my case, it was something around 24 hours), so it would also be helpful to run it in a screen (I did that and it was super helpful, because at the beginning I was loosing connection)




When that finishes... head into R and you can export the useful excel sheets. 

## GABY: explain what would be in these excel sheets... 

# GABY:First create an output Directory


# GABY:go to a folder on the server
cd /g/vangestel/xxxxxx.

# GABY:create a directory for your excel sheets
mkdir JAMS_Analysis



```bash
module load R-bundle-CRAN/2024.11-foss-2024a
R
```

```R
###18Sv4

library("JAMS")

export_expvec_to_XL(expvec = expvec, usefulexp = "LKT", filename = "JAMS_Analysis/Euk18V4_ASVs_allASVs_ordered.xlsx", featcutoff = NULL, GenomeCompletenessCutoff = NULL, applyfilters = NULL, asPPM = FALSE, PPM_normalize_to_bases_sequenced = FALSE, includemetadata = TRUE, returncounts = FALSE, bothPPMandNumBases=TRUE)

expvec$famlvl <- agglomerate_features(ExpObj = expvec$LKT, glomby = "Family")
export_expvec_to_XL(expvec = expvec, usefulexp = "famlvl", filename = "JAMS_Analysis/Euk18V4_familylvl_all_Fams.xlsx", featcutoff = NULL, GenomeCompletenessCutoff = NULL, applyfilters = NULL, asPPM = FALSE, PPM_normalize_to_bases_sequenced = FALSE, includemetadata = TRUE, returncounts = FALSE, bothPPMandNumBases=TRUE)
```