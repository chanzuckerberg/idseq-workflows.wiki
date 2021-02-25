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

