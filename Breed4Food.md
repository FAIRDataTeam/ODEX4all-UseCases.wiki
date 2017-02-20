# [Breed4Food](http://breed4food.com/)

**Objective:** Generate prioritized list of candidate genes from a QTL region based on phenotype information.  
  
**Output:** Semantic integration of genomic and phenotypic data to enable ranking of candidate genes associated with the number of teats in pig (_Sus scrofa_).  
  
![workflow](https://github.com/DTL-FAIRData/ODEX4all-UseCases/blob/master/docs/img/Data%20flow%20platform%20for%20final%20report2.png)

**Fig 1. Biological concepts and data flow in pig QTLdb-LD.**

  - AK: figure needs update...
  - user input: QTL ID, trait, breed name, chromosome (location), gene ID/symbol, protein accession, PMID
  - add trait, breed name and PMID to QTLs box
  - remove EntrezGene from the Genes box
  - remove (direct) links: from QTLs to Orthologs, (pig) Genes to OMIM
  - what's the difference between dark- vs. light-blue links?
  - the links should be bi-directional (e.g. you can get from a QTL to genes or from a gene to QTLs)

**Platform:** [Virtuoso Universal Server (OSE)](https://github.com/openlink/virtuoso-opensource). The installation and deployment instructions can be found [here](https://github.com/DTL-FAIRData/ODEX4all-UseCases/blob/master/B4F/README.md).
  
**Data sources:**
 
* _Non-RDF sources_
  * [Pig QTLdb](http://www.animalgenome.org/cgi-bin/QTLdb/SS/download?file=gbpSS_10.2): QTLs compiled manually from literature (see [here](https://github.com/DTL-FAIRData/ODEX4all-UseCases/wiki/pig-QTLdb-data-description) the detailed description of data used)
  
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

**Mappings:** (info on Github, then put in links here) AK: ???
  
**Features:**
* new triples are generated to link QTLs in _pig QTLdb_ to genes in _Ensembl_. Note: Only genes that overlap with QTLs associated with the trait of interest are linked.
* [some notes](https://github.com/DTL-FAIRData/ODEX4all-UseCases/wiki/Breed4Food-data-processing-&-analysis) on preliminary data processing & analysis
* web-based [faceted browsing](https://github.com/DTL-FAIRData/ODEX4all-UseCases/wiki/pig-QTLdb-Linked-Data-browser) and programmatic access to data via SPARQL endpoint (some example queries & output [here](https://github.com/DTL-FAIRData/ODEX4all-UseCases/wiki/Breed4Food:-example-SPARQL-queries))
* [Docker](https://www.docker.com/)-_ized_ Virtuoso server
* automated RDF data ingest & update procedures to enable the use of future versions of data sources
  
**Issues and solutions:**   
-	Euretos Knowledge Platform does not contain pig data and is not ready for use. Therefore, it was decided to generate an alternative platform being Virtuoso. 
-	Data curation (lot of manual work)  
-	Performance/speed/returned output limited for querying via external link: precomputed (AK: ???) 
-	Reason for fixed data source versions AK: ???
-	Others?  
  
**Possible extensions:** scoring/ranking method, data analysis and visualization not part of platform.   
  
**Partner experience:** (tbd B4F)  
  
**Platform EKP:** (tbd Anneke)  
