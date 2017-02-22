# [VLPB](http://vlpb.nl/)

**Objective:** Generate a prioritized list of candidate genes from a QTL region based on phenotype information.  

**Output**: Semantic integration of plant genomic and phenotypic data to enable ranking of candidate genes associated with _fruit ripening_ in tomatoes (_Solanum lycopersicum_).

TODO: **Fig 1. Biological entities and data flow in tomato SGN-LD.**

**Platform:** [Virtuoso Universal Server (OSE)](https://github.com/openlink/virtuoso-opensource). The installation and deployment instructions can be found [here](https://github.com/DTL-FAIRData/ODEX4all-UseCases/blob/master/VLPB/README.md).

**Data sources:**
 
* _Non-RDF sources_
  * [SGN](https://solgenomics.net/): (wild) tomato genome annotations and genetic markers (detailed description [here](https://github.com/DTL-FAIRData/ODEX4all-UseCases/wiki/SGN-tomato-data-description))
    * [_Solanum lycopersicum_](ftp://ftp.solgenomics.net/genomes/Solanum_lycopersicum/annotation/ITAG2.4_release/)
    * [_Solanum pennellii_](ftp://ftp.solgenomics.net/genomes/Solanum_pennellii/)

  * QTLs extracted from scientific literature/tables
  * [TGRC](https://github.com/DTL-FAIRData/ODEX4all-UseCases/wiki/TGRC-tomato-mutants) for tomato mutants (deprecated)

* _RDF sources_
  * [Ensembl Plants](http://plants.ensembl.org/): [tomato](ftp://ftp.ensemblgenomes.org/pub/plants/release-33/rdf/solanum_lycopersicum) genome annotations (release 33)
  * [UniProt](http://www.uniprot.org/proteomes/UP000004994): (reference) tomato proteome (release 2016_11)

* _Database cross-references_