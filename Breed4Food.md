# [Breed4Food](http://breed4food.com/)

**Objective:** Generate prioritized list of candidate genes from a QTL region based on phenotype information.  
  
**Output:** Semantic integration of genomic and phenotypic data to enable ranking of candidate genes associated with the number of teats in pig (_Sus scrofa_).  
  
![workflow](https://github.com/DTL-FAIRData/ODEX4all-UseCases/blob/master/docs/img/Data%20flow%20platform%20for%20final%20report.png)  
  
**Platform:** Virtuoso  
  
**Data sources:** (versions- what fields are in – curation, are these documented and is it reproducible?) 
 
-**Non-RDF sources**
* [Pig QTLdb](http://www.animalgenome.org/cgi-bin/QTLdb/SS/download?file=gbpSS_10.2): QTLs compiled manually from literature (detailed description [here](https://github.com/DTL-FAIRData/ODEX4all-UseCases/wiki/pig-QTLdb-data-description))  
  
-**RDF sources**
* [Ensembl](http://www.ensembl.org/pig): pig genome annotations ([release 86](ftp://ftp.ensembl.org/pub/release-86/rdf/sus_scrofa/))
* [UniProt](http://www.uniprot.org/proteomes/UP000008227): (reference) pig proteome (release 2016_11)

**Mappings:** (info on Github, then put in links here)  
  
**Precomputed:** genes in QTL region, others?  
  
**Links to external sources:** name data sources  
  
**Query and output:** being a list of candidate genes and their orthologues with associated phenotypes for a given QTL (SSC7 102.01-105.22)  
  
**Other example queries:** (links to Github)  
  
**Features:**  
-	Browsing functionality  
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
