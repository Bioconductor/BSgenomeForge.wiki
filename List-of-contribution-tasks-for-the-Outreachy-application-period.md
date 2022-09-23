_BSgenome data packages_ are one of the many types of annotation packages available in Bioconductor. They contain the genomic sequences, which comprise chromosome sequences and other DNA sequences, of a particular genome assembly for a given organism. For example **BSgenome.Hsapiens.UCSC.hg19** is a BSgenome data package that contains the genomic sequences of the hg19 genome from UCSC. Users can easily and efficiently access the sequences, or portions of the sequences, stored in these packages, via a common API implemented in the **BSgenome** _software_ package.

Bioconductor currently provides more than 100 BSgenome data packages, for more than 30 organisms. Most of them contain the genomic sequences of UCSC genomes (i.e. genomes supported by the UCSC Genome Browser) or NCBI assemblies. The packages are used in various Bioconductor workflows, as well as in man page examples and vignettes of other Bioconductor packages, typically in conjunction with tools available in the **BSgenome** and **Biostrings** software packages. New BSgenome data packages get added on a regular basis, based on demand.

The process of making a new BSgenome data package is documented in the "How to forge a BSgenome data package" vignette from the **BSgenome** software package. This process relies on tools, referred to as "the BSgenomeForge tools", implemented in the same package. The process is partially automated but requires some manual preliminary steps like downloading the input data from a genome provider and preparing a "seed" file. Also, depending on the origin and format of the input data, some ad-hoc preprocessing can be required to put the data in a form that is compatible with the BSgenomeForge tools. These steps can be a burden and error-prone. The Bioconductor core team is frequently solicited to provide assistance to users who are struggling with them. These users typically get help by asking on the Bioconductor support site, or by opening an issue in the BSgenome or GenomeInfoDb repositories on GitHub.

Links:

- **BSgenome.Hsapiens.UCSC.hg19** landing page: https://bioconductor.org/packages/BSgenome.Hsapiens.UCSC.hg19

- List of BSgenome data packages available in Bioconductor: https://bioconductor.org/packages/release/BiocViews.html#___BSgenome

- **BSgenome** software package landing page (with link to the "How to forge a BSgenome data package" vignette): https://bioconductor.org/packages/BSgenome

- **BSgenome** software package on GitHub: https://github.com/Bioconductor/BSgenome

- **Biostrings** software package landing page: https://bioconductor.org/packages/Biostrings

- **GenomeInfoDb** software package on GitHub: https://github.com/Bioconductor/GenomeInfoDb

- Questions tagged with "BSgenome" on the Bioconductor support site: https://support.bioconductor.org/tag/bsgenome/

- Download stats for Bioconductor data annotation packages: https://bioconductor.org/packages/stats/data-annotation.html

- Bioconductor home page: https://bioconductor.org/

- Bioconductor package submissions: https://github.com/Bioconductor/Contributions

- The R Project landing page: https://www.r-project.org/

- List of genomes available at UCSC: https://genome.ucsc.edu/FAQ/FAQreleases.html

- NCBI assembly database: https://www.ncbi.nlm.nih.gov/assembly