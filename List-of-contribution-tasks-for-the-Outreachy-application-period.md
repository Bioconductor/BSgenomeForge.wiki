Welcome Outreachy applicants!

Please use my email (hpages.on.github at gmail.com) to get in touch with me, or open an issue in this repository to start a discussion (it will be public).

Bioconductor Outreachy applicants are also strongly encouraged to join the #outreachy channel on the community-bioc Slack. First register to the Slack at https://bioc-community.herokuapp.com/, then join the #outreachy channel and quickly introduce yourself (nothing formal, communication on Slack tends to be rather informal).

See https://github.com/Bioconductor/BSgenomeForge#readme for an introduction to BSgenome data packages and some useful links.

During the Outreachy application period, applicants need to get familiar with the current process of making a BSgenome data package. This requires that they install R and Bioconductor _devel_ on their machine (at least the **BSgenome** package and all its dependencies). The contribution tasks listed below will also require that they learn to navigate the wealth of resources available at the [UCSC Genome Browser](https://genome.ucsc.edu) and [NCBI](https://www.ncbi.nlm.nih.gov/assembly).


### System requirements

- A computer with Linux, Mac OS, or other Unix-like OS. Make sure the system is a 64-bit system.

- At least 6GB of RAM.

- A hard drive with at least 20 GB of free space.

- A good internet connection.


### Preliminary tasks (all applicants)

1. Install R _release_ (4.2) and Bioconductor _devel_ (currently BioC 3.16). See https://bioconductor.org/install/

2. Install the **BSgenome** package and all its dependencies. See https://bioconductor.org/packages/devel/BSgenome Then load the package with `library(BSgenome)`, and check the man pages of the following functions or objects: `available.genomes`, `matchPattern`, `alphabetFrequency`, `DNAString`, and `IUPAC_CODE_MAP`. Don't hesitate to run the examples by yourself.

3. Get familiar with basic R package development commands `R CMD INSTALL`, `R CMD build`, and `R CMD check`.

4. Register on the [Bioconductor support site](https://support.bioconductor.org) and follow questions/discussion tagged with `bsgenome`.


### Proposed contribution tasks

- Register UCSC genome canFam6: https://github.com/Bioconductor/GenomeInfoDb/issues/43

- Register NCBI assembly Dog10K_Boxer_Tasha: https://github.com/Bioconductor/GenomeInfoDb/issues/44
