# Aim
1. Go through the pipeline of phasing and imputing high density genotype to sequence level
2. Understand the importance of quality control 
3. Know how to evaluate the imputation performance

# Tools we need
BCFtools: basic bioinformatics software, in this tutorial, we use it for creating subsets and quality control ([http://samtools.github.io/bcftools/bcftools.html](http://samtools.github.io/bcftools/bcftools.html))

VCFtools: basic bioinformatics software, in this tutorial, we use it for compare two vcf files and evaluate the concordance rate ([https://vcftools.github.io/index.html](https://vcftools.github.io/index.html))

R: basic statistics software

Beagle 5.0: software for phasing and imputation ([https://faculty.washington.edu/browning/beagle/beagle.html](https://faculty.washington.edu/browning/beagle/beagle.html))

Minimac3: software for imputation ([https://genome.sph.umich.edu/wiki/Minimac3](https://genome.sph.umich.edu/wiki/Minimac3))

# Input files
In this tutorial, we used 5MB segment (30-35MB) of chr13 from the 1000 Genome phase 3, which is publicly available and can be downloaded from https://mathgen.stats.ox.ac.uk/impute/impute_v2.html

# Procedures
## 1. Load the module that required on NeSI
To find modules which are already available on NeSI, use `module spider #module_name`

To load modules and start using, use `module load #module_name`

`module load BCFtools`

`module load VCFtools`

`module load R`

`beagle5= #(TO BE TRANSFERED TO TRAINING PROJECT FOLDER)`

`minimac3= #(TO BE TRANSFERED TO TRAINING PROJECT FOLDER)`

## 2. Copy the files into the home directory
Define two directories: workshop directory and home directory. In this workshop, the analysis will be conducted in the home directory

`maindir=/scale_wlg_nobackup/filesets/nobackup/nesi00187/yuwan0/workshop`

`home=/home/ywang17`

The main input file (seqvcf) is extracted (from 30MB to 35MB) on chr13 from 1000 human genome data. I selected some of the reliable SNPs to generate a HD genotype dataset(hdvcf). 

`seqvcf=$maindir/nonfilter_seq_5MB.vcf.gz`

`hdvcf=$maindir/hd_5MB.vcf.gz`

Now what you need to do is to cp both genotype and sequence data to your own home directory. In addition, we have to software that we need to use which are not avaiable on NeSI. Please also copy these two files in your own working directory.

`cp $seqvcf $home`

`cp $hdvcf $home`

`cp $beagle5 $home`

`cp $minimac3 $home`

`beagle5=/home/ywang17/beagle.12Jul19.0df_bg5.jar`

`minimac3=/home/ywang17/Minimac3`

The genotype and sequence files use "vcf.gz" format. We can not open it directly. To check how the genotype looks like, you need to use: zless -S. -S is to make the file well formated. 

`zless -S $seqvcf`

`zless -S $hdvcf`

## 3. Explore the input file
To have a basic idea of the genotype, BCFtools have a very convenient function: `stats`. By checking the original sequence file's information. the code you need is as below. -s is a common tag to show "samples". Samples to include or "-" to apply all variants. Via adding this, we also generate the statistics for each individual. The output will be named: original.stats

`bcftools stats -s "-" nonfilter_seq_5MB.vcf.gz > original.stats`

Now let's have a look at the output:

`less original.stats`

So in the first part you can see the basic statistics of the sequence file. We have 2504 samples in total, with 149,854 variants. 144,069 of them are SNPs, 5777 indels, 98 other, 694 multi-allelic sites with 467 multi-allelic SNPs.  

## 4. Quality control process

