## Welcome Outreachy applicants!

If you are interested to work on the "Refactor the BSgenomeForge tools" project, please get in touch with me. You can use my email (hpages.on.github at gmail.com), or direct message me (Hervé Pagès) on the community-bioc Slack at https://bioc-community.herokuapp.com/ (you'll need to register first). Quickly introduce yourself, nothing formal.

Bioconductor Outreachy applicants are also strongly encouraged to join the #outreachy channel on the community-bioc Slack.

See https://github.com/Bioconductor/BSgenomeForge#readme for an introduction to BSgenome data packages and some useful links.

During the Outreachy application period, applicants need to get familiar with the current process of making a BSgenome data package. This requires that they install R and Bioconductor _devel_ on their machine (at least the **GenomeInfoDb** and **BSgenome** packages, plus all their dependencies). The contribution tasks listed below will also require that they learn to navigate the wealth of resources available at the [UCSC Genome Browser](https://genome.ucsc.edu) and [NCBI](https://www.ncbi.nlm.nih.gov/assembly).


## System requirements

- A computer with Linux, Mac OS, or other Unix-like OS. Make sure the system is a 64-bit system. Note that Windows can not be used for this project.

- At least 6GB of RAM.

- A hard drive with at least 20 GB of free space.

- A good internet connection.


## Preliminary tasks (all applicants)

1. Install R _release_ (4.2) and Bioconductor _devel_ (currently BioC 3.16). See https://bioconductor.org/install/

2. Install the **BSgenome** package and all its dependencies. See https://bioconductor.org/packages/devel/BSgenome Then load the package with `library(BSgenome)`, and check the man pages of the following functions or objects: `available.genomes`, `matchPattern`, `alphabetFrequency`, `DNAString`, and `IUPAC_CODE_MAP`. Note that some of these man pages actually belong to the **Biostrings** package. Don't hesitate to run the examples contained in the man pages by yourself.

3. Get familiar with basic R package development commands `R CMD INSTALL`, `R CMD build`, and `R CMD check`. For example:
    - Clone the **BSgenome** repository (`git clone https://github.com/Bioconductor/BSgenome`). No need to create a fork.
    - Make a small change to it e.g. modify a man page (including some of its examples) and bump the package version in the `DESCRIPTION` file.
    - See your changes with `git status` and `git diff`.
    - Install the locally modified package with `R CMD INSTALL`.
    - In a fresh R session, load the package and check that your changes look _as expected_ e.g. open the man page that you modified and observe your changes there. Also check `packageVersion("BSgenome")`.
    - Finally run `R CMD build` on the locally modified package, followed by `R CMD check`. Note that `R CMD check` should _always_ be run on the _source tarball_ produced by `R CMD build`.
    - `R CMD check` might produce some `NOTE`s and even some `WARNING`s. These are ok if they existed before your changes. You can check that by taking a look at the daily report produced by our automated builds here: https://bioconductor.org/checkResults/devel/bioc-LATEST/ Make sure to not introduce new `NOTE`s or `WARNING`s!
    - That's it! In normal times, you would also commit your changes and push them but we're not going to do this here :wink: 

4. Register on the [Bioconductor support site](https://support.bioconductor.org) and follow questions/discussions tagged with `bsgenome`.


## Proposed contribution tasks

Tasks in a given group are closely related. If possible, try to choose your first task from a group where no task has been taken yet. Although it's not a requirement that the tasks in a given group be completed by the same applicant, it will be a more interesting learning experience if they are.

### First group of tasks (Dog :dog2:)

- Register UCSC genome `canFam6`: https://github.com/Bioconductor/GenomeInfoDb/issues/43  :heavy_check_mark: 

- Register NCBI assembly `Dog10K_Boxer_Tasha`: https://github.com/Bioconductor/GenomeInfoDb/issues/44  :heavy_check_mark: 

- Link `canFam6` to `Dog10K_Boxer_Tasha`: https://github.com/Bioconductor/GenomeInfoDb/issues/45  :heavy_check_mark: 

- Enable "offline mode" for `canFam6`: https://github.com/Bioconductor/GenomeInfoDb/issues/55  :heavy_check_mark: 

- Forge BSgenome data package for UCSC genome `canFam6`: https://github.com/Bioconductor/BSgenome/issues/38  :heavy_check_mark: 

- Forge BSgenome data package for NCBI assembly `Dog10K_Boxer_Tasha`: https://github.com/Bioconductor/BSgenome/issues/39  :heavy_check_mark: 

### Second group of tasks (Frog :frog:)

- Register UCSC genome `xenTro10`: https://github.com/Bioconductor/GenomeInfoDb/issues/46  :heavy_check_mark: 

- Register NCBI assembly `UCB_Xtro_10.0`: https://github.com/Bioconductor/GenomeInfoDb/issues/47  :heavy_check_mark: 

- Link `xenTro10` to `UCB_Xtro_10.0`: https://github.com/Bioconductor/GenomeInfoDb/issues/48  :heavy_check_mark: 

- Enable "offline mode" for `xenTro10`: https://github.com/Bioconductor/GenomeInfoDb/issues/56  :heavy_check_mark: 

- Forge BSgenome data package for UCSC genome `xenTro10`: https://github.com/Bioconductor/BSgenome/issues/40  :heavy_check_mark: 

- Forge BSgenome data package for NCBI assembly `UCB_Xtro_10.0`: https://github.com/Bioconductor/BSgenome/issues/41  :heavy_check_mark: 

### Third group of tasks (Cat :cat2:)

- Register UCSC genome `felCat9`: https://github.com/Bioconductor/GenomeInfoDb/issues/49  :heavy_check_mark: 

- Register NCBI assembly `Felis_catus_9.0`: https://github.com/Bioconductor/GenomeInfoDb/issues/50  :heavy_check_mark: 

- Link `felCat9` to `Felis_catus_9.0`: https://github.com/Bioconductor/GenomeInfoDb/issues/51  :heavy_check_mark: 

- Enable "offline mode" for `felCat9`: https://github.com/Bioconductor/GenomeInfoDb/issues/57  :heavy_check_mark: 

- Forge BSgenome data package for UCSC genome `felCat9`: https://github.com/Bioconductor/BSgenome/issues/42  :heavy_check_mark: 

- Forge BSgenome data package for NCBI assembly `Felis_catus_9.0`: https://github.com/Bioconductor/BSgenome/issues/43  :heavy_check_mark: 

### Forth group of tasks (Gorilla :gorilla:)

- Register UCSC genome `gorGor6`: https://github.com/Bioconductor/GenomeInfoDb/issues/60

- Register NCBI assembly `Kamilah_GGO_v0`: https://github.com/Bioconductor/GenomeInfoDb/issues/61

- Link `gorGor6` to `Kamilah_GGO_v0`: https://github.com/Bioconductor/GenomeInfoDb/issues/62

- Enable "offline mode" for `gorGor6`: https://github.com/Bioconductor/GenomeInfoDb/issues/63

- Forge BSgenome data package for UCSC genome `gorGor6`: https://github.com/Bioconductor/BSgenome/issues/44

- Forge BSgenome data package for NCBI assembly `Kamilah_GGO_v0`: https://github.com/Bioconductor/BSgenome/issues/45

### Additional tasks

- Add `organism` argument to `registered_UCSC_genomes()`: https://github.com/Bioconductor/GenomeInfoDb/issues/72  :heavy_check_mark: 

- Add `replace` argument to `forgeBSgenomeDataPkg()`: https://github.com/Bioconductor/BSgenome/issues/50  :heavy_check_mark: 

- Implement, export, and document `downloadGenomicSequencesFromUCSC()` in **BSgenomeForge**: https://github.com/Bioconductor/BSgenomeForge/issues/2  :heavy_check_mark: 

- Implement, export, and document `downloadGenomicSequencesFromNCBI()` in **BSgenomeForge**: https://github.com/Bioconductor/BSgenomeForge/issues/1  :heavy_check_mark: 

### Remember to record your contributions on Outreachy

You can record your contributions on Outreachy for this project at https://www.outreachy.org/outreachy-december-2022-internship-round/communities/bioconductor/refactor-the-bsgenomeforge-tools/contributions/