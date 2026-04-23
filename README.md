# RMS-LongRead-RNA-Analysis

Pipeline used to analyze RD and Rh30 bulk long read RNA-sequencing data to identify full-length transcript isoforms, novel splicing events, and isoform-level expression.

---

## Software Setup

You will need to install Miniforge into our data directory using the method described in the [Conda on Biowulf](https://hpc.nih.gov/docs/diy_installation/conda.html) documentation.


### Change Working Directory 

```bash
cd /data/mckeeka
pwd
```

### Install MiniConda 

```bash
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh
bash Miniconda3-latest-Linux-x86_64.sh
#Type "yes" to accept the license. When asked for the installation location, change the directory to "/data/mckeeka/miniconda3". Type "yes" when asked to initialize MiniConda.
```

### Activate Changes and Source bashrc File

```bash
source ~/.bashrc
conda --version
```

## Upload Data and Reference Into Directory

### Make Working Directory

```bash
cd /data/mckeeka
mkdir bulkRNA_LR_RMS
cd /data/mckeeka/bulkRNA_LR_RMS
mkdir bulkRNA_LR
```

### Download and Reformat FASTQ Files

RD and Rh30 FASTQ files were transferred to a folder called "bulkRNA_LR" in the bulkRNA_RMS directory using Globus.
The following code changes the file names to fit the pipeline format (<sample>.fastq.<read>.gz).

UUID for Globus Transfer: 0670514c-9f87-40fc-a9f3-060b6658ed8d

```bash
cd /data/mckeeka/bulkRNA_LR_RMS/bulkRNA_LR

for f in *_*.hifi.fastq; do
  new=$(echo "$f" | cut -d'_' -f2).hifi.fastq
  mv "$f" "$new"
done
```

### Download Human Reference Transcriptome and GTF

A copy of the reference folder from bulkRNA_sarcoma was symlinked into the bulkRNA_RMS directory. This folder contains the human reference transcriptome (Ensembl release 115, GRCh38).

```bash
cd /data/mckeeka/bulkRNA_LR_RMS/
ln -s /data/mckeeka/bulkRNA_sarcoma/reference/
```

## Create Raw QC Pipeline Working Directory

```bash
cd /data/mckeeka/bulkRNA_LR_RMS/
mkdir run_lrRNA
cd /data/mckeeka/bulkRNA_LR_RMS/run_lrRNA
mkdir rawQC
cd /data/mckeeka/bulkRNA_LR_RMS/run_lrRNA/rawQC
mkdir fastqc
cd /data/mckeeka/bulkRNA_LR_RMS/
```

## Generate Raw QC Pipeline Configuration

This pipeline was generated to perform analysis of the raw FASTQ data after sequencing.

### Install QC Tools

```bash
cd /data/mckeeka/bulkRNA_LR_RMS/
conda create -n rawQC -c bioconda snakemake fastqc multiqc -y
conda activate rawQC
```

### Create Snakemake Raw QC Configuration File

```bash
nano rawQC_pipeline.smk

# Add the following code to the configuration file:

SAMPLES = glob_wildcards("bulkRNA_LR/{sample}.hifi.fastq").sample

rule all:
    input:
        expand("run_lrRNA/rawQC/fastqc/{sample}.hifi_fastqc.html", sample=SAMPLES),
        expand("run_lrRNA/rawQC/fastqc/{sample}.hifi_fastqc.zip", sample=SAMPLES),
        "run_lrRNA/rawQC/multiqc_report.html"

rule fastqc:
  input:
    "bulkRNA_LR/{sample}.hifi.fastq"
  output:
    html="run_lrRNA/rawQC/fastqc/{sample}.hifi_fastqc.html",
    zip="run_lrRNA/rawQC/fastqc/{sample}.hifi_fastqc.zip"
  shell:
    """
    fastqc -o run_lrRNA/rawQC/fastqc {input}
    """

rule multiqc:
  input:
    expand("run_lrRNA/rawQC/fastqc/{sample}.hifi_fastqc.zip",
            sample=SAMPLES)
  output:
    "run_lrRNA/rawQC/multiqc_report.html"
  shell:
    """
    multiqc run_lrRNA/rawQC/fastqc -o run_lrRNA/rawQC
    """
```

### Run Raw QC Configuration File

The pipeline must be run using sbatch on the Biowulf cluster.

```bash
cd /data/mckeeka/bulkRNA_LR_RMS/
sbatch --time=00-04:00:00 --wrap="snakemake -s rawQC_pipeline.smk"
```
## Create CutAdapt Pipeline Working Directory

The CutAdapt pipeline requires a working directory where the FASTQ files can be accessed.

```bash
cd /data/mckeeka/bulkRNA_RMS/run_bulkRNA
mkdir trimmed_FASTQ
mkdir logs
cd /data/mckeeka/bulkRNA_RMS/run_bulkRNA/logs
mkdir logs_CutAdapt
cd /data/mckeeka/bulkRNA_RMS
```

## Generate CutAdapt Pipeline Configuration

This pipeline was generated to cut the adapters from the raw FASTQ files after sequencing.

### Install CutAdapt Tools

```bash
cd /data/mckeeka/bulkRNA_RMS
conda create -n CutAdapt -c bioconda snakemake cutadapt -y
conda activate CutAdapt
```

### Create Snakemake CutAdapt Configuration File

```bash
nano CutAdapt_pipeline.smk

# Add the following code to the configuration file:

adapter = "AGATCGGAAGAG"         #Illumina Universal Adapter
nextera = "CTGTCTCTTATACACATCT"  #Nextera transposase
minimum_length = 15              #Decreased from the recommended 20 since I am interested in smORFs
quality_trimming = "20,20"       #Recommended value
overlap = 5                      #Recommended value
threads = 4 

SAMPLES = glob_wildcards("bulkRNA/{sample}.fastq.R1.gz").sample

rule all:
    input:
        expand("run_bulkRNA/trimmed_FASTQ/{sample}.fastq.R1.trimmed.gz", sample=SAMPLES),
        expand("run_bulkRNA/trimmed_FASTQ/{sample}.fastq.R2.trimmed.gz", sample=SAMPLES)

rule cutadapt_pe:
  input:
    r1 = "bulkRNA/{sample}.fastq.R1.gz",
    r2 = "bulkRNA/{sample}.fastq.R2.gz"
  output:
    r1 = "run_bulkRNA/trimmed_FASTQ/{sample}.fastq.R1.trimmed.gz",
    r2 = "run_bulkRNA/trimmed_FASTQ/{sample}.fastq.R2.trimmed.gz"
  log:
    "run_bulkRNA/logs/logs_CutAdapt/{sample}.CutAdapt.log"
  shell:
    """
    cutadapt \
        -a {adapter} \
        -A {adapter} \
        -a {nextera} \
        -A {nextera} \
        -a "G{{10}}" \
        -A "G{{10}}" \
        -m {minimum_length} \
        -q {quality_trimming} \
        -O {overlap} \
        --pair-filter=any \
        --cores {threads} \
        -o {output.r1} \
        -p {output.r2} \
        {input.r1} {input.r2} > {log} 2>&1
    """

```

### Run CutAdapt Configuration File

The pipeline must be run using sbatch on the Biowulf cluster.

```bash
cd /data/mckeeka/bulkRNA_RMS
sbatch --cpus-per-task=4 --mem=16G --time=08:00:00 \--wrap "snakemake -s CutAdapt_pipeline.smk -j 4"
```
