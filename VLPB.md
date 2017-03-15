# [VLPB](http://vlpb.nl/)

**Objective:** Generate a prioritized list of candidate genes from a QTL region based on phenotype information.  

**Output**: Semantic integration of plant genomic and phenotypic data to enable ranking of candidate genes associated with _fruit ripening_ in tomatoes (_Solanum lycopersicum_).

![Workflow](https://github.com/DTL-FAIRData/ODEX4all-UseCases/blob/master/docs/img/Data%20flow%20VLPB_LD%20v.2.png)  
**Fig 1. Biological entities and data flow in tomato SGN-LD.**  
Both SGN tomato species share most of the markers, no gene/protein-based orthology mappings available yet.
User entry points are indicated in blue.  

UPDATE:
* all entities/concepts mentioned in the boxes can potentially be used as inputs so there is not need to indicate these in blue, and the one-sided (blue) arrows pointing to the boxes seem superfluous
* I would also move the data set names to the top (bold font) and the example inputs below (in smaller, std. fonts).
* Table mining: change to Europe PMC (table mining); add QTL ID, gene ID and genetic marker
* UniProt: add protein accession, gene symbol

**Platform:** [Virtuoso Universal Server (OSE)](https://github.com/openlink/virtuoso-opensource). The installation and deployment instructions can be found [here](https://github.com/DTL-FAIRData/ODEX4all-UseCases/blob/master/VLPB/README.md).

**Data sources:**
 
* _Non-RDF sources_
  * [SGN](https://solgenomics.net/): (wild) tomato genome annotations and genetic markers (detailed description [here](https://github.com/DTL-FAIRData/ODEX4all-UseCases/wiki/SGN-tomato-data-description))
    * [_Solanum lycopersicum_](ftp://ftp.solgenomics.net/genomes/Solanum_lycopersicum/annotation/ITAG2.4_release/)
    * [_Solanum pennellii_](ftp://ftp.solgenomics.net/genomes/Solanum_pennellii/)

  * QTLs extracted from [Europe PMC](https://europepmc.org/) articles/tables. Note: Developed as part of the [candYgene](https://www.esciencecenter.nl/project/prediction-of-candidate-genes-for-traits-using-interoperable-genome-annotat) NLeSC project in collaboration with Plant Breeding, Wageningen University & Research.

  * [TGRC](https://github.com/DTL-FAIRData/ODEX4all-UseCases/wiki/TGRC-tomato-mutants) for tomato mutants (deprecated)

* _RDF sources_
  * [Ensembl Plants](http://plants.ensembl.org/): [tomato](ftp://ftp.ensemblgenomes.org/pub/plants/release-33/rdf/solanum_lycopersicum) genome annotations (release 33)
  * [UniProt](http://www.uniprot.org/proteomes/UP000004994): (reference) tomato proteome (release 2016_11)

* _Database cross-references_
  * [Gramene](http://ensembl.gramene.org)
  * NCBI's [Gene](https://www.ncbi.nlm.nih.gov/gene/), [UniGene](https://www.ncbi.nlm.nih.gov/unigene), [RefSeq](https://www.ncbi.nlm.nih.gov/refseq/) and [Taxonomy](https://www.ncbi.nlm.nih.gov/taxonomy)
  * [ENA](https://www.ebi.ac.uk/ena)
  * [STRING](http://string-db.org/)
  * [InterPro](https://www.ebi.ac.uk/interpro/) database members
  * [OMA](http://omabrowser.org/), [OrthoDB](http://www.orthodb.org), [eggNOG](http://eggnogdb.embl.de), [InParanoid](http://inparanoid.sbc.su.se) and [KEGG (KO)](http://www.genome.jp/kegg/ko.html) orthology databases
  * [PaxDb](http://pax-db.org/)

**Features:**
* web-based [Faceted Browser](https://github.com/DTL-FAIRData/ODEX4all-UseCases/wiki/VLPB:-Faceted-Browser--on-pig-QTLdb-Linked-Data) on Linked Data sets
  * (Google-like)_Text Search_ (e.g. `...`)
  * _Entity Label Lookup_ including QTL ID, trait, genetic marker/variation, genome, chromosome (location), gene ID/symbol, protein accession, GO term/ID or PMCID
  * _Entity URI Lookup_ (e.g. `...`)
* programmatic data access via SPARQL endpoint including some [example queries & output](https://github.com/DTL-FAIRData/ODEX4all-UseCases/wiki/VLPB:-example-SPARQL-queries)
* [Docker](https://www.docker.com/)-_ized_ Virtuoso server to easy on premise deployment
* automated data ingest & reconciliation procedures, which can aid in future updates of the platform when new releases of data sources become available

**Current issues & limitations**
* see [this](https://github.com/DTL-FAIRData/ODEX4all-UseCases/issues) list of open (or closed) issues
* making tomato SGN data (in GFF) and QTLs from literature (in CSV) available in RDF requires manual effort aided by OpenRefine+custom script in Python
* (non-)RDF data quality & curation (e.g. some Ensembl links to other resources)
* data licensing & re-use by private partners

**Possible extensions:**
* couple the Linked Data platform with an algorithm(s) to score/rank (candidate) genes associated with the trait of interest
* web interface including data visualization tailored to domain scientists

**Partner experience:** (tbd VLPB)
  
**Platform EKP:** (tbd Anneke)