# [Breed4Food](http://breed4food.com/)

**Objective:** Generate prioritized list of candidate genes from a QTL region based on phenotype information.  
  
**Output:** Semantic integration of genomic and phenotypic data to enable ranking of candidate genes associated with the number of teats in pig (_Sus scrofa_).  
  
![workflow](https://github.com/DTL-FAIRData/ODEX4all-UseCases/blob/master/docs/img/Data%20flow%20platform%20for%20final%20report2.png)  
  
**Platform:** [Virtuoso Universal Server](https://www.openlinksw.com/). Installation & deployment [instructions](https://github.com/DTL-FAIRData/ODEX4all-UseCases/blob/master/B4F/README.md).
  
**Data sources:**
 
* _Non-RDF sources_
  * [Pig QTLdb](http://www.animalgenome.org/cgi-bin/QTLdb/SS/download?file=gbpSS_10.2): QTLs compiled manually from literature (detailed description [here](https://github.com/DTL-FAIRData/ODEX4all-UseCases/wiki/pig-QTLdb-data-description))    
  
* _RDF sources_
  * [Ensembl](http://www.ensembl.org): genome annotations for [pig](ftp://ftp.ensembl.org/pub/release-86/rdf/sus_scrofa/) and [human](ftp://ftp.ensembl.org/pub/release-86/rdf/homo_sapiens) (release 86)
  * [UniProt](http://www.uniprot.org/proteomes/UP000008227): (reference) pig proteome (release 2016_11)
  * [Bio2RDF OMIM](http://download.bio2rdf.org/release/4/omim/): human genes and genetic disorders (release 4)

* _Database cross-references_:
  * [HGNC](http://www.genenames.org/)
  * NCBI's [Gene](https://www.ncbi.nlm.nih.gov/gene), [UniGene](https://www.ncbi.nlm.nih.gov/unigene), [Refseq](https://www.ncbi.nlm.nih.gov/refseq/), [Taxonomy](https://www.ncbi.nlm.nih.gov/taxonomy) and [PubMed](https://www.ncbi.nlm.nih.gov/pubmed)
  * [WikiGenes](https://www.wikigenes.org/)
  * [ENA](https://www.ebi.ac.uk/ena)
  * [InterPro](http://www.ebi.ac.uk/interpro/) family database members (e.g. PROSITE, Pfam, Gene3D etc.)

**Mappings:** (info on Github, then put in links here) AK: ???
  
**Precomputed:** genes in QTL region, others? Data processing and some preliminary data analyses can be found [here](https://github.com/DTL-FAIRData/ODEX4all-UseCases/wiki/Breed4Food-data-processing-&-analysis) AK: ???
  
**Example SPARQL queries & output can be found [here](https://github.com/DTL-FAIRData/ODEX4all-UseCases/wiki/Breed4Food:-example-SPARQL-queries)(e.g. list of candidate genes and their human orthologs associated with disease phenotypes in OMIM)
  
**Features:**  
-	Browsing functionality (Pig QTLdb-LD Linked Data Browser [screenshots](https://github.com/DTL-FAIRData/ODEX4all-UseCases/wiki/pig-QTLdb-Linked-Data-browser))  
-	All packed in a Docker (link)  
-	Others?  
  
**Issues and solutions:**   
-	EKP lacking pig data and not ready to use. Therefore, it was decided to generate an alternative platform being Virtuoso.  
-	Data curation (lot of manual work)  
-	Phenotype data source  
-	Performance/speed/returned output limited for querying via external link: precomputed  
-	Reason for fixed data source versions  
-	Others?  
  
**Possible extensions:** scoring/ranking method, data analysis and visualization not part of platform.   
  
**Partner experience:** (tbd B4F)  
  
**Platform EKP:** (tbd Anneke)  
