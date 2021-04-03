# Getting started

VGEA uses Snakemake [1], a robust workflow management system written in Python. Snakemake (>= 3.9.0) is now integrated with the Conda package manager, which allows to define the VGEA workflow together with its software dependencies. In order to use this feature, we strongly advise to install Snakemake using Conda. Additionally, we advise to install Python 3.5 or later versions, as required Snakemake versions depend on it.

# Installation for UNIX-like operating systems
VGEA integrates various open-source software packages. In order to avoid installation burdens, as well as overcome incompatibilities due to different software versions, we provide Conda environments for each rule.

Install conda
Conda is a cross-platform package management system, as well as an environment manager application. Particularly, conda allows you to install the workflow dependencies into an isolated environment. Before proceeding with Snakemake installation, check if conda is installed and if it is in your PATH. Type in a terminal conda -V, if conda is installed you should see something like the following:

conda 4.9.2
If you need to install conda, please refer to the documentation. We recommend to install miniconda3, and make sure that the .bash_profile file includes the path to miniconda3, taking precedence over previous Conda (or Anaconda) installations.

Install Python
Now, let’s proceed with the installation of Python (≥ 3.5). If Python is installed (and if it is in your PATH), you should be able to read the version number, after typing in a terminal: python −−version. Also, the Python version should correspond to the conda distribution you have installed. If Python is not installed or the version is outdated (< 3.5), please install a newer Python version as follows:

conda install python=3.6

# VGEA

Following installation of conda; 

Create a `conda` environment and install the dependencies

```
conda create -n vgea
conda activate vgea
conda install -c bioconda picard
conda install -c bioconda iva
conda install -c bioconda shiver
conda install -c bioconda snakemake
conda install -c bioconda quast
```

If Snakemake was succesfully installed, we can have a look at the command line help with snakemake −−help . Note that, e.g. , if you wish to use the Conda integration, the command-line option –use-conda must be added to the execution command.

Here, we have used the bioconda channel. A Conda channel refers to a repository where Conda looks for packages. Many bioinformatics tools are available through the bioconda channel and, particularly, all VGEA’s software dependencies are included in this repository. Although Conda is a cross-platform tool, bioconda pre-compiled packages are not tested in Windows. For this reason, this installation mode is only recommended for Linux and Mac OS.


Clone the directory

```
git clone git@github.com:pauloluniyi/VGEA.git
```

Run the snakemake pipeline assuming the input fastq files are in `/workingdir/`

```
snakemake -d /workingdir/
```


# Input Files 

As input, VGEA requires the raw sequencing data in fastq format. Particularly, paired-end sequencing is supported, in which case two fastq-files are expected as input.

The location of the reference, primer and adapter fasta files for **shiver** and the reference and gene features files for **quast** can be controlled by adjusting the `config.yaml` in the VGEA working directory.