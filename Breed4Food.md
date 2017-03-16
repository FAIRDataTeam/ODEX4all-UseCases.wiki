# [Breed4Food](http://breed4food.com/)

**Objective:** Generate a prioritized list of candidate genes from a QTL region based on phenotype information.  
  
**Output:** Semantic integration of genomic and phenotypic data to enable ranking of candidate genes associated with the _number of teats_ in pig (_Sus scrofa_).  
  
![workflow](https://github.com/DTL-FAIRData/ODEX4all-UseCases/blob/master/docs/img/Data%20flow%20B4F_LD.png)

**Fig 1. Biological entities and data flow in pig QTLdb-LD.**  
User entry points are indicated in blue  

UPDATE:
* all entities/concepts mentioned in the boxes can potentially be used as inputs so there is not need to indicate these in blue, and the one-sided (blue) arrows pointing to the boxes seem superfluous
* I would also move the data set names to the top (bold font) and the example inputs below (in smaller, std. fonts).
* to correct existing/make new links among the data sets (once loaded) required some kind of post-processing so indicating _precomputed_ between pig QTLdb and Ensembl only is a bit unfair to other links;) I suggest to remove this label.
* UniProt: add protein accession, gene symbol
* OMIM: add OMIM ID
* pigQTLdb: QTL -> QTL ID

**Platform:** [Virtuoso Universal Server (OSE)](https://github.com/openlink/virtuoso-opensource). The installation and deployment instructions can be found [here](https://github.com/DTL-FAIRData/ODEX4all-UseCases/blob/master/B4F/README.md).
  
**Data sources:**
 
* _Non-RDF sources_
  * [Pig QTLdb](http://www.animalgenome.org/cgi-bin/QTLdb/SS/download?file=gbpSS_10.2): QTLs compiled manually from literature (release 30, detailed description [here](https://github.com/DTL-FAIRData/ODEX4all-UseCases/wiki/pig-QTLdb-data-description))
  
* _RDF sources_
  * [Ensembl](http://www.ensembl.org): genome annotations for [pig](ftp://ftp.ensembl.org/pub/release-86/rdf/sus_scrofa/) and [human](ftp://ftp.ensembl.org/pub/release-86/rdf/homo_sapiens) (release 86)
  * [UniProt](http://www.uniprot.org/proteomes/UP000008227): (reference) pig proteome (release 2016_11)
  * [Bio2RDF OMIM](http://download.bio2rdf.org/release/4/omim/): human genes and genetic disorders (release 4)

* _Database cross-references_
  * [HGNC](http://www.genenames.org/)
  * NCBI's [Gene](https://www.ncbi.nlm.nih.gov/gene), [UniGene](https://www.ncbi.nlm.nih.gov/unigene), [Refseq](https://www.ncbi.nlm.nih.gov/refseq/), [Taxonomy](https://www.ncbi.nlm.nih.gov/taxonomy) and [PubMed](https://www.ncbi.nlm.nih.gov/pubmed)
  * [WikiGenes](https://www.wikigenes.org/)
  * [ENA](https://www.ebi.ac.uk/ena)
  * [InterPro](http://www.ebi.ac.uk/interpro/) family members (e.g. PROSITE, Pfam, Gene3D etc.)
 
**Features:**
* pig genes in QTLs linked via orthologs to human genetic diseases in OMIM
* web-based [Faceted Browser](https://github.com/DTL-FAIRData/ODEX4all-UseCases/wiki/Breed4Food:-Faceted-Browser--on-pig-QTLdb-Linked-Data) on Linked Data sets
  * (Google-like)_Text Search_ (e.g. `vertebrae`, `kinase`)
  * _Entity Label Lookup_ including QTL ID, trait, breed name, chromosome (location), gene ID/symbol, protein accession or PubMed ID
  * _Entity URI Lookup_ (e.g. `http://identifiers.org/pigQTLdb/66299`)
* programmatic data access via SPARQL endpoint including some [example queries & output](https://github.com/DTL-FAIRData/ODEX4all-UseCases/wiki/Breed4Food:-example-SPARQL-queries)
* [Docker](https://www.docker.com/)-_ized_ Virtuoso server to easy on premise deployment
* automated data ingest & reconciliation procedures, which can aid in future updates of the platform when new releases of data sources become available

**Current issues & limitations**
* see [this](https://github.com/DTL-FAIRData/ODEX4all-UseCases/issues) list of open (or closed) issues
* only protein-coding genes that overlap with QTLs associated with the trait of interest are precomputed/shown in the QTL data facet
* making pig QTLdb data (in GFF) available in RDF requires manual effort aided by OpenRefine+custom script in Python
* (non-)RDF data quality & curation (e.g. some Ensembl links to other resources)
* [some notes](https://github.com/DTL-FAIRData/ODEX4all-UseCases/wiki/Breed4Food-data-processing-&-analysis) on preliminary data processing & analysis
* data licensing & re-use by private partners (e.g. OMIM is NOT distributed as open access)

**Possible extensions:**
* add QTL-related statistics to the RDF graph (e.g. using [STATO](http://stato-ontology.org/), [MeSH](http://purl.bioontology.org/ontology/MESH))
* couple the Linked Data platform with an algorithm(s) to score/rank (candidate) genes associated with the trait of interest
* web interface including data visualization tailored to domain scientists
  
**Partner experience:** (tbd B4F)  
  
**Platform EKP:** (tbd Anneke)  
