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
## Create IsoSeq Pipeline Working Directory

The IsoSeq pipeline requires a working directory where the FASTQ files can be accessed.

```bash
cd /data/mckeeka/bulkRNA_LR_RMS/run_lrRNA
mkdir IsoSeq_FASTQ
cd /data/mckeeka/bulkRNA_LR_RMS/run_lrRNA/IsoSeq_FASTQ
mkdir lima
cd /data/mckeeka/bulkRNA_LR_RMS/run_lrRNA
mkdir logs
cd /data/mckeeka/bulkRNA_LR_RMS/run_lrRNA/logs
mkdir logs_IsoSeq
cd /data/mckeeka/bulkRNA_LR_RMS
```

## Generate IsoSeq Pipeline Configuration

This pipeline was generated to remove the primers and poly A tails from the raw FASTQ files after sequencing.

### Install IsoSeq Tools

```bash
cd /data/mckeeka/bulkRNA_LR_RMS
conda create -n IsoSeq -c conda-forge -c bioconda snakemake lima isoseq samtools -y
conda activate IsoSeq
```

### Create Snakemake CutAdapt Configuration File

```bash
nano IsoSeq_pipeline.smk

# Add the following code to the configuration file:

SAMPLES = glob_wildcards("bulkRNA_LR/{sample}.hifi.fastq").sample

rule all:
    input:
        expand(f"run_lrRNA/IsoSeq_FASTQ/{{sample}}.flnc.fastq", sample=SAMPLES)

rule make_primers:
    output:
        "reference/primers.fasta"
    shell:
        """
        cat > {output} << 'EOF'
>primer_5p
AAGCAGTGGTATCAACGCAGAGTAC
EOF
        """

rule lima:
    input:
        fq="bulkRNA_LR/{sample}.hifi.fastq",
        primers="reference/primers.fasta"
    output:
        bam=f"run_lrRNA/IsoSeq_FASTQ/lima/{{sample}}.lima.bam"
    log:
        f"run_lrRNA/logs/logs_IsoSeq/{{sample}}.lima.log"
    threads: 8
    shell:
        """
        lima --isoseq -j {threads} {input.fq} {input.primers} {output.bam} > {log} 2>&1
        """

rule refine:
    input:
        bam=f"run_lrRNA/IsoSeq_FASTQ/lima/{{sample}}.lima.bam",
        primers="reference/primers.fasta"
    output:
        bam=f"run_lrRNA/IsoSeq_FASTQ/{{sample}}.flnc.bam"
    log:
        f"run_lrRNA/logs/logs_IsoSeq/{{sample}}.refine.log"
    threads: 4
    shell:
        """
        isoseq refine {input.bam} {input.primers} {output.bam} --require-polya > {log} 2>&1
        """

rule bam_to_fastq:
    input:
        f"run_lrRNA/IsoSeq_FASTQ/{{sample}}.flnc.bam"
    output:
        f"run_lrRNA/IsoSeq_FASTQ/{{sample}}.flnc.fastq"
    shell:
        """
        samtools fastq {input} > {output}
        """

```

### Run IsoSeq Configuration File

The pipeline must be run using sbatch on the Biowulf cluster.

```bash
cd /data/mckeeka/bulkRNA_LR_RMS
sbatch --cpus-per-task=8 --mem=16G --time=08:00:00 --wrap "snakemake -s IsoSeq_pipeline.smk -j 8"
```
