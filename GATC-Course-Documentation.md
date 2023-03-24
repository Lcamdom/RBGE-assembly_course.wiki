Welcome to the RBGE-assembly_course wiki!
Here you will find all the course documentation for the GATC course.

# Day1
## 1. Course intro

A few main aspects of the course:
 * We will work from the [cropdiversity server](https://help.cropdiversity.ac.uk/). **Everyone is expected to have access to cropdiversity** and create their own working space (preferably on scratch: ```/mnt/shared/scratch/your_username```). 
 * The course materials (datasets, scripts and output files) can be found on: ```/mnt/shared/projects/rbge/GATC-course/```. 
 * This course **does not include any introduction on how to work on the command line or on how to use cropdiversity**. If you are new to all this, don't worry, you will still be able to follow the course and participate in the discussions. If you would like to do all the practical exercises, I'd recommend going through the [cropdiversity help page](https://help.cropdiversity.ac.uk/slurm-overview.html#jobs) to learn how to submit jobs, and maybe check a command line tutorial for beginners like [this one](https://ubuntu.com/tutorials/command-line-for-beginners#1-overview).
 * The aim of the course is to provide **an introduction to the concept of genome assembly** and to take you through the process while understanding every step. I will be also explaining and emphasizing **how diverse genomes can be, and how these differences will have an impact on your assembly** process and output.

You'll find the course intro slides [here](https://docs.google.com/presentation/d/1LIe6Et_eUkI9yX-mJajGCG7Cpf_wb_8gIa3szm3H7ZU/edit?usp=sharing).

## 2. Intro to genome sequencing and NGS data

Here we will go through the different technologies we can use for genome sequencing, their current pros and cons, their different datasets and the effect of each type of data on the assembly process. 

Slides can be found [here](https://docs.google.com/presentation/d/1RGrOk_ehIlQwSnyG_qa7m2f9sM3B0qlqAD4BO14oggo/edit?usp=sharing).

### 2.1 Genome data QC: practical exercise
#### Short read data
To check the quality of our short-read dataset we are using [fastqc](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/). 

You can run fastqc on the *Begonia luxurians* Illumina dataset. Just type on your working directory:
```sbatch /mnt/shared/projects/rbge/GATC-course/1-data_QC/short_reads/fastqc/script/fastqc.sh```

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
The output of fastqc is a html report with a summary of the input data and indicating whether the dataset has any adapter contamination, duplications, contamination... You can find all the output files on ```/mnt/shared/projects/rbge/GATC-course/1-data_QC/short_reads/fastqc/output```. The fastqc reports of our *Begonia luxurians* datasets can also be downloaded for the [forward](https://drive.google.com/file/d/1FEC5LQxe0P8JMntMzGLNdeNAZTZmYJnC/view?usp=share_link) and [reverse](https://drive.google.com/file/d/17HcuWIs_y5ANEYW3yjmyARghXgo_xWsy/view?usp=share_link) reads.

#### Long read data
To check the quality of our long-read dataset we are using [Nanoplot](https://github.com/wdecoster/NanoPlot).

You can run Nanoplot yourself on the Begonia luxurians HiFi dataset by running the following command:
```sbatch /mnt/shared/projects/rbge/GATC-course/1-data_QC/long_HiFi_reads/Nanoplot/script/nanoplot.sh```

This is what the script looks like:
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
You can have a look at the output files here on ```/mnt/shared/projects/rbge/GATC-course/1-data_QC/long_HiFi_reads/Nanoplot/output``` or just click [here](https://drive.google.com/file/d/1DqJoMsAFzk0DPW9KOYyYGVbb60zX0-lA/view?usp=share_link) to download the full html report.

### General questions:
 * How much data do we have from short-read and long-read datasets?
 * The genome size of *Begonia luxurians* is 342 Mbp. How much coverage do these datasets represent?
 * Do you think the same coverage will be needed for assembly from short-read and long-read data? what would this depend on?

## 3. The genome assembly process

In this section we will explore the process from reads to assembly: how much can my data say about my genome of interest before assembly? what assembly approaches can we use?

The slides from this session can be found [here](https://docs.google.com/presentation/d/1GyWdWvs9u5BG9L376Ro6C8GOuBqSSWo8bhsotuX17WY/edit?usp=sharing).

### 3.1 Genome profiling using k-mers: practical exercise

Let's explore the kmer distribution in one of our datasets. For this we are going to use [KMC](https://github.com/refresh-bio/KMC), which will decompose our reads into kmers, and then count the copies of each of them and plot their coverage distribution. For this exercise, we will use our HiFi dataset and look at its 21-mer distribution. You can submit the script directly from your working directory by sbatching ```/mnt/shared/projects/rbge/GATC-course/2-kmer_counting/script/kmc-k21.sh```

This is what the script looks like:
```
#!/bin/bash
#SBATCH --cpus-per-task=16
#SBATCH --mem=48G
#SBATCH --job-name="kmc run HiFi"

# kmer 21, 16 threads, counting kmer coverages between 1 and 100000x
/mnt/shared/scratch/lcampos/apps/conda/bin/kmc \
-k21 -ci1 -cs100000 -m16 \
/mnt/shared/projects/rbge/GATC-course/raw_data/HiFi/m64175e_221214_164117.hifi_reads.fastq.gz \
bluxurians-HiFi-k21 \
./kmc/

#getting a k-mer histogram
/mnt/shared/scratch/lcampos/apps/conda/bin/kmc_tools transform bluxurians-HiFi-k21 histogram bluxurians-HiFi-k21.hist
```
One of our outputs will be a [.hist file](https://drive.google.com/file/d/1ZQZxCYOSqhnsVf-WPUHtnaZEXPsfYZpk/view?usp=share_link), a text file with two columns: coverage and number of unique kmers. You can plot this file directly or use tools such as [genomescope](http://qb.cshl.edu/genomescope/genomescope2.0/) to observe the distribution and try to fit a genome model to it. 

### Questions
 * Does *B. luxurians* have a homozygous or heterozygous genome?
 * How does the Genomescope model fit our distribution? 
 * Can we detect any polyploidy signal/evidence?
 * How similar is the estimated genome size to our c-value? 

### 3.2 Two genome assembly approaches using short and long reads: practical exercise

Given the high heterozygosity levels found on the *Begonia luxurians* genome, it is likely that we will have to deal with high levels of duplicated alleles in our data. There are assemblers that already take that into account, and post-assembly approaches that are designed to deal with said allelic duplications. For this course, we will use the [platanus_allee assembler](http://platanus.bio.titech.ac.jp/platanus2) with our short-read data, and [hifiasm](https://hifiasm.readthedocs.io/en/latest/index.html) to assemble our long-read data.

**Keep in mind the aim is that you do ONE of these assemblies**, and we then discuss both all together in tomorrow's session!

The platanus script is located here: ```/mnt/shared/projects/rbge/GATC-course/3-assembly/short_read_assembly/script/platanus.sh```
Platanus_allee is an assembler that includes three modules, assemble, phase and consensus. This will help deal with the high levels of heterozygosity in our genome. Here's the whole script :
```
#!/bin/bash
#SBATCH --partition=long
#SBATCH --cpus-per-task=32
#SBATCH --mem=120G
#SBATCH --job-name="Bluxurians platanus assembly"

#primary assembly
/mnt/shared/projects/rbge/platanus_assembler/Platanus_allee_v2.0.2_tmp_file_fixed/./platanus_allee assemble \
-f /mnt/shared/projects/rbge/GATC-course/raw_data/illumina/luxurians_forward_paired.fq.gz \
/mnt/shared/projects/rbge/GATC-course/raw_data/illumina/luxurians_reverse_paired.fq.gz \
-o blux-platanus-assemble -t 32 -m 120 2>assembly.log

##haplotype phasing

/mnt/shared/projects/rbge/platanus_assembler/Platanus_allee_v2.0.2_tmp_file_fixed/./platanus_allee phase \
-o blux-platanus-phased \
-c ./blux-platanus-assemble_contig.fa \
-IP1 /mnt/shared/projects/rbge/GATC-course/raw_data/illumina/luxurians_forward_paired.fq.gz \
/mnt/shared/projects/rbge/GATC-course/raw_data/illumina/luxurians_reverse_paired.fq.gz \
-t 32 2>phase.log

#platanus consensus

/mnt/shared/projects/rbge/platanus_assembler/Platanus_allee_v2.0.2_tmp_file_fixed/./platanus_allee consensus \
-o blux-platanus-consensus \
-c ./blux-platanus-phased_primaryBubble.fa \
./blux-platanus-phased_nonBubbleHomoCandidate.fa \
-IP1 /mnt/shared/projects/rbge/GATC-course/raw_data/illumina/luxurians_forward_paired.fq.gz \
/mnt/shared/projects/rbge/GATC-course/raw_data/illumina/luxurians_reverse_paired.fq.gz \
-t 32 2>consensus.log
```

Each step will generate an output fasta, that will be the input of the next step. Our final assembly after the "consensus" step will be in a fasta format with the name of ```blux-platanus-consensus_consensusScaffold.fa```. All platanus output files can be found here: ```/mnt/shared/projects/rbge/GATC-course/3-assembly/short_read_assembly/output/```

On the other hand, hifiasm will resolve our haplotypes using the long Hi-Fi reads, and generate a "partially phased" primary assembly. This involves one single step, and therefore a simpler script:

```
#!/bin/bash
#SBATCH --partition=long
#SBATCH --cpus-per-task=16
#SBATCH --mem=180G
#SBATCH --job-name="Blux assembly hifiasm"

/mnt/shared/scratch/lcampos/apps/conda/bin/hifiasm \
-o Blux-hifiasm.asmm \
-t 16 \
/mnt/shared/projects/rbge/GATC-course/raw_data/HiFi/m64175e_221214_164117.hifi_reads.fastq.gz
```

Our Hifiasm run will generate a number of gfa files (assembly graph files). These can be visualised using [bandage](https://rrwick.github.io/Bandage/), and our primary assembly graph of *B. luxurians* looks like this:

<img width="1268" alt="image" src="https://user-images.githubusercontent.com/28604909/226765791-e45461be-fc19-455b-aff7-dd5ce0d0c227.png">

Gfa files can also easily transformed into fasta files with the following command:

```
awk '/^S/{print ">"$2"\n"$3}' in.gfa | fold > out.fa
```

E.g. To obtain the fasta file of our primary assembly:

```
awk '/^S/{print ">"$2"\n"$3}' Blux-hifiasm.asmm.bp.p_ctg.gfa | fold > Blux-hifiasm.asmm.bp.p_ctg.fa
```

### Questions
 * Which assembly do you think will be more fragmented?
 * What does the sneak peek of visualising the assembly graph tell us about our assembly?
 * What can the file size of each assembly file tell us about our assembly results?

We will look into what else can we do to assess the quality of our assemblies tomorrow!

# Day 2

Today we start by looking into how can we tell whether our genome assembly is a good "representation" of our genome. Things that we should look into are contiguity, levels of duplication and missing sequences. For this, we are looking at the basic assembly stats and using two different tools: [BUSCO](https://busco.ezlab.org/) to assess genome completeness and [kat comp](https://kat.readthedocs.io/en/latest/walkthrough.html#genome-assembly-analysis-using-k-mer-spectra) to build k-mer comparisons plots with our assembly and raw data.

### 3.3 Assesing your genome assembly: practical exercise

First of all, let's look at the basic assembly stats of our assemblies. There's a simple tool call assembly-stats here: ```/mnt/shared/scratch/lcampos/apps/conda/bin/assembly-stats``` which can be run just by calling the assembly fasta file with it (e.g. ```/mnt/shared/scratch/lcampos/apps/conda/bin/assembly-stats assembly.fasta```. It will print all the stats (assembly size, number of contigs, N50 etc) in your terminal.

Regarding the other tools, you will be able to find all the scripts and outputs for busco and kat comp **on both assemblies** here: ```/mnt/shared/projects/rbge/GATC-course/4-assembly_QC```

Let's run both [BUSCO](https://busco.ezlab.org/) and [kat comp](https://kat.readthedocs.io/en/latest/walkthrough.html#genome-assembly-analysis-using-k-mer-spectra) on one of our assemblies (the hifiasm or platanus one). Here I will be only showing the scripts for one of the assemblies, but the only differences are the files and paths to either assembly or to the raw files.

Here's what the busco script looks like (you can submit it by running ```sbatch /mnt/shared/projects/rbge/GATC-course/4-assembly_QC/busco/hifiasm_assembly/script/busco-hifiasm.sh```):

```
#! /bin/bash
#SBATCH --mem=12G
#SBATCH --cpus-per-task=4
#SBATCH --job-name="BUSCO-hifiasm-assembly"

## path to the software
/mnt/shared/scratch/lcampos/apps/conda/bin/busco \
## you can run busco on genomes and transcriptomes- here we specify the mode genome
-m genome \
## our input file (assembly fasta), in this case the hifiasm one
-i /mnt/shared/projects/rbge/GATC-course/3-assembly/long_read_assembly/output/Blux-hifiasm.asmm.bp.p_ctg.fa \
## folder to write the ouptus in
-o hifiasm-assembly-busco-results \
## busco database. busco will have different set of genes for different groups of organisms. For this Begonia genome we are using a general eudicots database
-l /mnt/shared/projects/rbge/GATC-course/4-assembly_QC/busco/busco_db/eudicots_odb10
```

If you'd like to run busco on the platanus assembly, the script is here ```/mnt/shared/projects/rbge/GATC-course/4-assembly_QC/busco/platanus_assembly/script/busco-platanus.sh```.


## 4. Improving your genome assembly
Now we have a genome assembly, and thanks to the above QC steps we know their completeness and duplication level. Here we will go through a number of steps that can be taken to improve a genome assembly by both improving contiguity and removing redundat alleles. Slides of this course section are [here](https://docs.google.com/presentation/d/1er0K6HwZUMN-0s1FNjVkYclXqEkcwgFeiSv75fDJZjU/edit?usp=sharing).

### 4.1 Intro to haplotype purging
When the heterozygosity is high and alleles are not collapsed together we have haplotype duplications in a genome assembly. Because all alleles should be evenly sequenced in a genome, these "duplicated" contigs will have half the coverage of the collapsed parts of the genome, and this can help distiguish and eliminate one of the copies from the main assembly. This step is called haplotype purging, and can be done by running the [purge_dups](https://github.com/dfguan/purge_dups) pipeline. This pipeline is very memory-heavy and we will not be running it during the course, but we will evaluate its performance on a few genomes. If you are curious about how purging affects the assembly, there are plenty of assemblies to look at on DToL's data from the [tolqc site](https://tolqc.cog.sanger.ac.uk/).

We can assess the purge_dups effect by looking at the assembly stats, busco or kat completeness plots before and after purging and assembly.
For example, these are the assembly stats and busco results of the *B. luxurians* hifiasm assembly before and after purging:

<img width="600" alt="image" src="https://user-images.githubusercontent.com/28604909/227026922-96e97f85-816e-4556-9552-4dd1e27844f8.png">

And these are the kmer completeness plots before purging:
![Blux_reads_vs_primassembly-main mx spectra-cn](https://user-images.githubusercontent.com/28604909/227014970-f7fd860b-5ec8-4256-b18d-1a06a020c0ff.png)
and after purging:
![Blux_reads_vs_purgedassembly-main mx spectra-cn](https://user-images.githubusercontent.com/28604909/227015139-d844b64c-914e-41bb-9208-8a7ec40e7ad8.png)

### Questions
 * What are the main differences?
 * Are these changes having an impact on the assembly quality? how?
 * Which assembly version represents the genome better?

### 4.2 Intro to Hi-C scaffolding and genome manual curation

Another way to improve our genome assembly's contiguity is by generating Hi-C data. This sequencing technique (chromosome conformation capture) is based on squencing paired-end short-read data from adjacent chromosomal regions, linking chromosomal structure directly to the genomic sequence (see image below). This type of dataset is of great help to build chromosome-level genome assemblies, and they can be used to scaffold our contigs into pseudo-chromosomes. Here's a [video](https://www.youtube.com/watch?v=-MxEw3IXUWU) that can help understand how the technology works.
<img width="800" alt="image" src="https://user-images.githubusercontent.com/28604909/227029794-93872c9e-a56c-45a5-a7d8-cbcb0e22aac8.png">

Image from Arima genomics.

There are countless pipelines to use Hi-C data for scaffolding, such as [SALSA](https://github.com/marbl/SALSA) or [YAhS](https://github.com/c-zhou/yahs). They are all based on mapping the Hi-C reads onto our assembly and joining the contigs based on the level of Hi-C signal, which translates into DNA interaction (aka genome proximity). Sadly we do not have Hi-C data of our *B. luxurians* genome to keep building on it. Nevertheless, here's an example from another genome (*Cirsium vulgare*, the Scottish thistle ):

<img width="600" alt="image" src="https://user-images.githubusercontent.com/28604909/227060364-99948897-9611-44c8-8237-e4e2d468d88b.png">


### Questions:

 * What are the main differences? How has the genome been improved?
 * What do you think the busco and kat comp differences between these two assembly versions would be?

### 4.3 Genome curation using Hi-C maps

The level of physical proxmity between two sequences inferred by the Hi-C datasets can be translated into "contact maps" or "Hi-C maps" in which you can tell how close two sequences are in the genome by the level of signal in a heatmap:

<img width="600" alt="image" src="https://user-images.githubusercontent.com/28604909/227029433-16f79cb0-a0e6-4abf-b7d5-7ceac6687c43.png">

(Wang et al.,2019)

These maps can be used to spot find mistakes in our assembly such as missassembled regions, haplotype duplications, translocations, or to even relocate smaller fragments within a chromosome.

To modify hi-c maps in .pretext format, you can use the [PretextView](https://github.com/wtsi-hpag/PretextView) tool which will allow you to manually modify your map and will translate your changes into a text file (agp format) with the coordinates of your genome edits. This will allow you to transform your assembly fasta file into your shiny **manually curated** ```final_assembly.fasta```. This process is called genome curation, and there is a full tutorial [here](https://gitlab.com/wtsi-grit/rapid-curation/-/blob/main/RAPID%20CURATION%20TRAINING%20MANUAL.pdf).

[Link to google drive for Pretext map](https://drive.google.com/file/d/1aC-TJNEx5IVwGXFaBYALyJU1oTlYolLU/view?usp=share_link)

## 5. Closing remarks and final discussions

This slot is saved for final questions and take home messages. Please feel free to contact me at lcampos@rbge.org.uk with any feedback on the course!
Slides of this section can be found [here](https://docs.google.com/presentation/d/1fy3_vAmycnCQGnDndBzrjzU5u7Ne93bjM-UgVANavD0/edit?usp=sharing).

