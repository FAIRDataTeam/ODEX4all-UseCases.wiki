1. Download [Pig QTLdb](http://www.animalgenome.org/cgi-bin/QTLdb/SS/index) data in [GFF3](http://www.animalgenome.org/cgi-bin/QTLdb/SS/download?file=gbpSS_10.2) format. This data set is part of a larger collection of trait mappings in animals called [Animal QTLdb](http://www.animalgenome.org/cgi-bin/QTLdb/index).

2. Transform this GFF file into RDB (SQLite) and RDF graph using the [SIGA.py](https://github.com/NLeSC/candYgene) command-line tool (developed as part of the [candYgene](http://software.esciencecenter.nl/project/candygene/) project).

Note: Use of non-standard _feature types_ in the 3rd column.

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