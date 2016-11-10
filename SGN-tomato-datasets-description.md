Data set/catalog level metadata
-------------------------------
 
Dataset title: _Solanum lycopersicum_ gene models

Dataset description: The ITAG2.4 release of the official tomato genome annotation with 34,725 gene models, available from the [Sol Genomics Network](https://solgenomics.net/) (SGN).

Download URL: ftp://ftp.solgenomics.net/genomes/Solanum_lycopersicum/annotation/ITAG2.4_release/ITAG2.4_gene_models.gff3

Release/version: ITAG2.4 genome annotation (based on [SL2.50](http://www.ebi.ac.uk/ena/data/view/GCA_000188115.2) genome assembly)

Release issue date: 23-02-2014

Distribution format: [GFF3](https://github.com/The-Sequence-Ontology/Specifications/blob/master/gff3.md)

MD5 checksum: `4bf947efde8b0f8101e3bcb9746e5986`

Data record metadata
--------------------

Example:

<pre>
SL2.50ch00	ITAG_eugene	gene	16437	18189	.	+	.	Alias=Solyc00g005000;ID=gene:Solyc00g005000.2;Name=Solyc00g005000.2;from_BOGAS=1;length=1753
SL2.50ch00	ITAG_eugene	mRNA	16437	18189	.	+	.	ID=mRNA:Solyc00g005000.2.1;Name=Solyc00g005000.2.1;Note=Aspartic proteinase nepenthesin I (AHRD V1 **-- A9ZMF9_NEPAL)%3B contains Interpro domain(s)  IPR001461  Peptidase A1 ;Ontology_term=GO:0006508;Parent=gene:Solyc00g005000.2;from_BOGAS=1;interpro2go_term=GO:0006508;length=1753;nb_exon=2
SL2.50ch00	ITAG_eugene	exon	16437	17275	.	+	.	ID=exon:Solyc00g005000.2.1.1;Parent=mRNA:Solyc00g005000.2.1;from_BOGAS=1</pre>

GFF3 files are nine-column, tab-delimited, plain text files:

Column 1 "seqid": tomato chromosome numbers (e.g. SL2.50ch00..ch12), mandatory

Note: Link the chromosomes to [ENA](http://www.ebi.ac.uk/ena/data/view/GCA_000188115.2)/[GenBank](https://www.ncbi.nlm.nih.gov/nuccore/AEKE00000000.2) accessions (e.g. SL2.50ch01 -> [CM001064.2](http://www.ebi.ac.uk/ena/data/view/CM001064.2)).

Column 2 "source": data source (constant: ITAG_eugene, refers to [Eugene](http://eugene.toulouse.inra.fr/) gene predictor), mandatory

Column 3 "type": feature types (gene, mRNA, CDS, exon, intron, five_prime_UTR, three_prime_UTR), mandatory

Column 4 "start": start coordinate of the feature, mandatory

Column 5 "end": end coordinate of the feature, mandatory

Column 6 "score": not available (.)

Column 7 "strand": DNA strandedness (+/-), mandatory

Column 8 "phase": the phase of feature type (CDS or exon) indicates where the feature begins with reference to the reading frame (0, 1 or 2; and '.' used for other features), mandatory

Column 9 "attributes": _key_=value pairs separated by `;`

   * _ID_: SGN feature ID (redundantly) prefixed with feature type (e.g. [gene:Solyc00g005000.2](https://solgenomics.net/locus/Solyc00g005000.2/view) or mRNA:Solyc00g005000.2.1) and (inconsistently) used in the non-prefixed form at the web front-end.

   * _Name_: the non-prefixed form of feature ID (e.g. Solyc00g005000.2 or Solyc00g005000.2.1)

   * _Parent_: refers to the parent ID of this (child) feature, indicates part-of relation (e.g. to group transcripts into genes or exons into transcripts, see the example above)

   * _Note_: function annotation of transcripts based on homology to (plant) proteins in [UniProtKB](http://www.uniprot.org/), domains/motifs in [InterPro](https://www.ebi.ac.uk/interpro/)

   * _Ontology_term_, _interpro2go_term_ or _Sifter_term_ cross-references to Gene Ontology term IDs
