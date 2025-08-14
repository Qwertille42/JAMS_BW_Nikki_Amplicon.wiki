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

Now that we have JAMSAmplicon successfully installed, let's try to run the program! With a formatted metadata sheet, the path to our samples, and our primer infomration (if known), we can get the composition of our community. 

```bash
#!/bin/bash
#SBATCH --cpus-per-task=32 
#SBATCH --time=12:00:00
module load R-bundle-CRAN/2024.11-foss-2024a
module load cutadapt/4.4-GCCcore-12.2.0
JAMSAmplicon -p GGU_Aug122025_Euks_V4_SeqMethTesting -t /g/vangestel/Nikki/Collabs/Gaby/Amplicon_extractions_Benchmarking/Metadata/Metadata_Euks_V4_8_27_2024.tsv -y /g/vangestel/Nikki/Collabs/Gaby/Data -a /g/vangestel/Nikki/db/Amplicondb -M dada2pr2 -F CCAGCASCYGCGGTAATTCC -R ACTTTCGTTCTTGATYRA -d
```


We expect the following to be outputted: 

| ![](https://github.com/Qwertille42/JAMS_BW_Nikki_Amplicon/wiki/wikimedia/JAMS_Ampliconoutputs.pdf)|


### Formatting
Your metadata *-t* should look something like the following where there is one column called Sample which corresponds to everything before _R1.fastq or _R2.fastq. For example, the first sample would then be: Unknown_CE266-002M0001. Add as much information about your samples as possible but **do NOT** add spaces to your metadata sheet.

| ![](https://github.com/Qwertille42/JAMS_BW_Nikki_Amplicon/wiki/wikimedia/metadata_example.png)|


Your JAMSAmplicon raw reads **NEED** to be in named $SAMPLE_R1.fastq or $SAMPLE_R2.fastq in your data folder. 


Example of minimum information needed to run JAMSAmplicon 
```bash
# JAMS requires the minimum following information. Please update all $ with all your infomation!!

JAMSAmplicon -p $My_Project -t $PATH/TO/MY/Metadata.tsv -y $PATH/TO/MY/SEQUENCES -a /g/vangestel/Nikki/db/Amplicondb -M $dada2_or_dada2pr2 -F $MYFORWARDPRIMER -R $MYREVERSEPRIMER

#-M should change to dada2 for 16S and dada2pr2 for 18S
```





## Further exploration with JAMS functions

There are several plotting functions already included with JAMS such as ordination plots, heatmaps, and more. Here is one example of 
```bash
module load R-bundle-CRAN/2024.11-foss-2024a
R
```

```R
###18Sv4

library("JAMS")


```