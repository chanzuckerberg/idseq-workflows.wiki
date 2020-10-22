# IDseq Workflows

### Overview

#### Infectious Disease Sequencing Platform

IDseq is a hypothesis-free global software platform that helps scientists identify pathogens in metagenomic sequencing data.

* Discover - Identify the pathogen landscape
* Detect - Monitor and review potential outbreaks
* Decipher - Find potential infecting organisms in large datasets

A collaborative open project of [Chan Zuckerberg Initiative](https://www.chanzuckerberg.com/) and [Chan Zuckerberg Biohub](https://czbiohub.org/).
Check out our repositories:

* [idseq-web](https://github.com/chanzuckerberg/idseq-web) - Frontend portal 
* [idseq-dag](https://github.com/chanzuckerberg/idseq-workflows) - Bioinformatics pipeline and workflow engine (here)
* [idseq-cli](https://github.com/chanzuckerberg/idseq-cli) - Command line upload interface
* [idseq-bench](https://github.com/chanzuckerberg/idseq-bench) - Pipeline benchmarking tools


The documentation presented here reflects the current IDseq pipeline status and processes, with descriptions of the parameters used. It is divided into three main analysis sections.

1. Host Filtering and QC 
2. Alignment and Taxonomic Aggregation
3. Reporting and Visualization 



The pipeline relies on a variety of different software, whose versions are listed below.
The most up-to-date version information can be found in the
[Dockerfile](https://github.com/chanzuckerberg/idseq-workflows/blob/main/short-read-mngs/Dockerfile).

| Dependency | Version |
|:--------------------:|----------------------|
| Python | 3.6 |
| STAR | 2.5.3a |
| Trimmomatic | 0.38 |
| PriceSeqFilter | [source](http://derisilab.ucsf.edu/software/price/PriceSource140408.tar.gz) |
| [idseq-dedup](https://github.com/chanzuckerberg/idseq-dedup) | 1.0  |
| HTSeq | 0.6.1 |
| Bowtie2 | 2.3.2 |
| Gsnap | [source 2017-11-15](http://research-pub.gene.com/gmap/src/gmap-gsnap-2017-11-15.tar.gz) |
| Samtools | 1.5 |
| Spades | 3.11.0 |
| ncbi-blast | 2.6.0 |
| kSNP3.1 | [source](https://sourceforge.net/projects/ksnp/files/kSNP3.1_Linux_package.zip) |
| SRST2 | [Python3 Compatible Fork](https://github.com/chanzuckerberg/srst2) |

