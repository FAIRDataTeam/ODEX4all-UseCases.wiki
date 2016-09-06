# Breed4Food use case

**Goal:** Integrate genomic/phenotypic data to rank candidate genes for teat number trait in pig

News & updates on the pig genome from the Swine Genome Sequencing Consortium ([SGSC](http://www.animalgenome.org/pig/genome/)).

## Data processing steps

* Download [Pig QTLdb](http://www.animalgenome.org/cgi-bin/QTLdb/SS/index) data in [GFF3](https://github.com/The-Sequence-Ontology/Specifications/blob/master/gff3.md) format. This data set is part of a larger collection of trait mappings in animals called [Animal QTLdb](http://www.animalgenome.org/cgi-bin/QTLdb/index).

Example lines in this GFF file:
<pre>
Chr.17	Animal QTLdb	Reproduction_QTL	 61830469	61855765	 QTL_ID=8814;Name=Teat number;Abbrev=TNUM;PUBMED_ID=22443659;trait_ID=167;trait=Teat number;breed=large white,meishan;FlankMarkers;VTO_name=nipple quantity;CMO_name=teat number;Map_Type=Linkage;Model=Mendelian;Test_Base=Genome-wise;peak_cM=85.9;Significance=Significant;P-value=<0.05;Likelihood_Ratio=67.2
Chr.18	Animal QTLdb	Reproduction_QTL	 4571421	4571526	.	.	QTL_ID=24290;Name=Teat number;Abbrev=TNUM;PUBMED_ID=24456574;trait_ID=167;trait=Teat number;breed=large white,meishan;FlankMarkers=SW1808,SW1808;VTO_name=nipple quantity;CMO_name=teat number;Map_Type=Linkage;Model=Mendelian;Test_Base=Chromosome-wise;Significance=Significant;P-value=<0.05;F-Stat=6.44;Dominance_Effect=-0.17;Additive_Effect=-0.55;gene_IDsrc=HGNC
</pre>

Note: GFF requires nine columns; some columns/values from this file are missing, which makes parsing particularly challenging for available tools/libraries ([issue #6](https://github.com/DTL-FAIRData/ODEX4all-UseCases/issues/6))

* Transform this GFF file into RDB ([SQLite](http://sqlite.com/)) and [RDF](https://www.w3.org/TR/rdf11-concepts/) graph using the [SIGA.py](https://github.com/NLeSC/candYgene) command-line tool, developed as part of the [candYgene](http://software.esciencecenter.nl/project/candygene/) project.

Note: Use of non-standard _feature types_ (keys) in the 3rd column (see DDBJ/ENA/GenBank [Feature Table Definition](http://www.insdc.org/) for  reference), namely

<pre>
 321 Meat_and_Carcass_QTL
  96 Meat_and_Carcass_eQTL
  73 Reproduction_QTL
  60 Meat_and_Carcass_Association
  51 Production_QTL
  46 Health_QTL
  38 Exterior_QTL
  21 Health_Association
  15 Exterior_Association
  14 Production_Association
   9 Reproduction_Association
</pre>

These features are mapped to _misc_feature_ key in this tool.

* Download pig (_Sus scrofa_, assembly Sscrofa10.2) genome annotation in [GFF](ftp://ftp.ncbi.nlm.nih.gov/genomes/all/GCF_000003025.5_Sscrofa10.2/GCF_000003025.5_Sscrofa10.2_genomic.gff.gz) from the NCBI's Genome database. Note: There are also two other GFF files available via the [NCBI's ftp server](ftp://ftp.ncbi.nlm.nih.gov/genomes/Sus_scrofa/GFF/).

Example lines in the GFF file:
<pre>
NC_010443.4	RefSeq	region	1	315321322	.	+	.	ID=id0;Dbxref=taxon:9823;Name=1;breed=mixed;chromosome=1;gbkey=Src;genome=chromosome;mol_type=genomic DNA
NC_010443.4	Gnomon	gene	13708	21219	.	-	.	ID=gene0;Dbxref=GeneID:100620291;Name=LOC100620291;gbkey=Gene;gene=LOC100620291;gene_biotype=protein_coding;partial=true;start_range=.,13708
</pre>

* Transform this GFF file into RDB and RDF graph.

Feature types/counts present in the GFF file ('*' indicates non-standard feature key):

<pre>
564049 exon
456586 CDS
47405 mRNA
43266 cDNA_match (*)
39488 gene
16715 ncRNA
4583 region (*)
2044 transcript (*, a more specific term?)
 501 tRNA
 343 primary_transcript
 290 match (*)
  91 V_gene_segment (*, V_region?)
   9 C_gene_segment (*, C_region?)
   4 rRNA
   1 repeat_region
   1 D_loop (*, D-loop)
</pre>