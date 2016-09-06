# Breed4Food use case

**Goal:** To rank candidate genes for teat number trait in pig

News & updates on the pig genome from the Swine Genome Sequencing Consortium ([SGSC](http://www.animalgenome.org/pig/genome/)).

Data sources and processing:

* Download [Pig QTLdb](http://www.animalgenome.org/cgi-bin/QTLdb/SS/index) data in [GFF3](http://www.animalgenome.org/cgi-bin/QTLdb/SS/download?file=gbpSS_10.2) format. This data set is part of a larger collection of trait mappings in animals called [Animal QTLdb](http://www.animalgenome.org/cgi-bin/QTLdb/index).

* Transform this GFF file into RDB ([SQLite](http://sqlite.com/)) and [RDF](https://www.w3.org/TR/rdf11-concepts/) graph using the [SIGA.py](https://github.com/NLeSC/candYgene) command-line tool, developed as part of the [candYgene](http://software.esciencecenter.nl/project/candygene/) project.

Note: Use of non-standard _feature types_ (keys) in the 3rd column (see DDBJ/ENA/GenBank [Feature Table Definition](http://www.insdc.org/) for  reference), namely

<pre>
Exterior_Association
Exterior_QTL
Health_Association
Health_QTL
Meat_and_Carcass_Association
Meat_and_Carcass_QTL
Meat_and_Carcass_eQTL
Production_Association
Production_QTL
Reproduction_Association
Reproduction_QTL
</pre>

These features are mapped to _misc_feature_ key in this tool.

* Download pig (_Sus scrofa_, assembly Sscrofa10.2) genome annotation in [GFF](ftp://ftp.ncbi.nlm.nih.gov/genomes/all/GCF_000003025.5_Sscrofa10.2/GCF_000003025.5_Sscrofa10.2_genomic.gff.gz) from the NCBI's Genome database.

Note: There are two other GFF files available via the [NCBI's ftp server](ftp://ftp.ncbi.nlm.nih.gov/genomes/Sus_scrofa/GFF/).