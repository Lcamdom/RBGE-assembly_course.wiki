Welcome to the RBGE-assembly_course wiki!
Here you will find all the course documentation for the GATC course.

# Day1
## 1. Course intro

A few main aspects of the course:
 * We will work from the [cropdiversity server](https://help.cropdiversity.ac.uk/). **Everyone is expected to have access to cropdiversity** and create their own working space (preferably on scratch: ```/mnt/shared/scratch/your_username```). 
 * The course materials (datasets, scripts and output files) can be found on: ```/mnt/shared/projects/rbge/GATC-course/```. 
 * This course **does not include any introduction on how to work on the command line or on how to use cropdiversity**. If you are new to all this, don't worry, you will still be able to follow the course and participate in the discussions. If you would like to do all the practical exercises, I'd recommend going through the [cropdiversity helpage](https://help.cropdiversity.ac.uk/slurm-overview.html#jobs) to learn how to submit jobs, and maybe check a command line tutorial for beginners like [this one](https://ubuntu.com/tutorials/command-line-for-beginners#1-overview).
 * The aim of the course is to provide **an introduction to the concept of genome assembly** and to take you through the process while understanding every step. I will be also explaining and emphasizing **how diverse genomes can be, and how these differences will have an impact on your assembly** process and output.

You'll find the course intro slides [here](https://docs.google.com/presentation/d/1LIe6Et_eUkI9yX-mJajGCG7Cpf_wb_8gIa3szm3H7ZU/edit?usp=sharing).

## 2. Intro to genome sequencing and NGS data

Here we will go through the different sequencing technologies we can use for genome sequencing, their current pros and cons, their different datasets and the effect of each type of data on the assembly process. 

Slides can be found [here](https://docs.google.com/presentation/d/1RGrOk_ehIlQwSnyG_qa7m2f9sM3B0qlqAD4BO14oggo/edit?usp=sharing).

### 2.1 Genome data QC: practical exercise
#### Short read data
To check the quality of our short-read dataset we are using [fastqc](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/). 

You can run fastqc on the *Begonia luxurians* illumina dataset. Just type on your working directory:
```sbatch /home/lcampos/projects/rbge/GATC-course/1-data_QC/short_reads/fastqc/script/fastqc.sh```

We have used a very simple script:
```
#!/bin/bash
#SBATCH --mem=2G
#SBATCH --job-name="Bluxurians fastqc run"

#path to the software
/mnt/shared/scratch/lcampos/apps/conda/bin/fastqc \
#path to your own working directory to write the outputs there (right now it will write them right where you are typing your command from)
-o ./ \
#two threads to run both files in parallel
-t 2 \
#path to the two input files
/mnt/shared/projects/rbge/GATC-course/raw_data/illumina/luxurians_forward_paired.fq.gz \
/mnt/shared/projects/rbge/GATC-course/raw_data/illumina/luxurians_reverse_paired.fq.gz

exit
```
The output of fastqc is a html report with a summary of the input data and indicating whether the dataset has any adapter contamination, duplications, contamination... 
The fastqc reports of our *Begonia luxurians* datasets can also be downloaded for the [forward](https://drive.google.com/file/d/1FEC5LQxe0P8JMntMzGLNdeNAZTZmYJnC/view?usp=share_link) and [reverse](https://drive.google.com/file/d/17HcuWIs_y5ANEYW3yjmyARghXgo_xWsy/view?usp=share_link) reads.

#### Long read data
To check the quality of our long-read dataset we are using [Nanoplot](https://github.com/wdecoster/NanoPlot).

You can run Nanoplot yourself on the Begonia luxurians HiFi dataset by running the following command:
```sbatch /home/lcampos/projects/rbge/GATC-course/1-data_QC/long_HiFi_reads/Nanoplot/script/nanoplot.sh```

This is how the script looks like:
```
#!/bin/bash
#SBATCH --mem=2G
#SBATCH --job-name="Bluxurians Nanoplot run"

##path to the program
/mnt/shared/scratch/lcampos/apps/conda/bin/NanoPlot \
##input file is a fastq file
--fastq \
##path to the file
/mnt/shared/projects/rbge/GATC-course/raw_data/HiFi/m64175e_221214_164117.hifi_reads.fastq.gz
```
You can have a look at the output files here on ```/home/lcampos/projects/rbge/GATC-course/1-data_QC/long_HiFi_reads/Nanoplot/output``` or just click [here](https://drive.google.com/file/d/1DqJoMsAFzk0DPW9KOYyYGVbb60zX0-lA/view?usp=share_link) to download the full html report.

### General questions:
 * How much data do we have from shor-read and long-read datasets?
 * The genome size of *Begonia luxurians* is 342 Mbp. How much coverage do these datasets represent?
 * Do you think the same coverage will be needed for assembly from short-read and long-read data?

## 3. The genome assembly process

In this section we will explore the process from reads to assembly: how much can my data say about my genome of interest brefore assembly? what assembly approaches can we use?

The slides from this session can be found [here](https://docs.google.com/presentation/d/1GyWdWvs9u5BG9L376Ro6C8GOuBqSSWo8bhsotuX17WY/edit?usp=sharing).

### 3.1 Genome profiling using k-mers: practical exercise

### 3.2 Two genome assembly approaches using short and long reads: practical exercise

# Day 2
### 3.3 Assesing your genome assembly: practical exercise
## 4. Improving your genome assembly
Slides [here](https://docs.google.com/presentation/d/1er0K6HwZUMN-0s1FNjVkYclXqEkcwgFeiSv75fDJZjU/edit?usp=sharing).

### 4.1 Intro to haplotype purging
### 4.2 Intro to Hi-C scaffolding and genome manual curation
### 4.3 Genome curation using Hi-C maps: practical exercise

## 5. Closing remarks and final discussions
Slides [here]().

