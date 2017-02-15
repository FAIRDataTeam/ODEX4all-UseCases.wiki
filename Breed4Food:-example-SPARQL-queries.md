**Namespace prefixes**
* Graph URI: `http://www.animalgenome.org/QTLdb/pig`
```
PREFIX obo: <http://purl.obolibrary.org/obo/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX bibo: <http://purl.org/ontology/bibo/>
PREFIX qtldb: <http://identifiers.org/pigQTLdb/>
PREFIX owl: <http://www.w3.org/2002/07/owl#>
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>
PREFIX pubmed: <http://identifiers.org/pubmed/>
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX faldo: <http://biohackathon.org/resource/faldo#>
PREFIX dcterms: <http://purl.org/dc/terms/>
```
* Graph URI: `http://www.ensembl.org/pig`
```
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>
PREFIX xml: <http://www.w3.org/XML/1998/namespace>
PREFIX void: <http://rdfs.org/ns/void#>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX dc: <http://purl.org/dc/elements/1.1/>
PREFIX obo: <http://purl.obolibrary.org/obo/>
PREFIX sio: <http://semanticscience.org/resource/>
PREFIX identifiers: <http://identifiers.org/>
PREFIX ident_type: <http://idtype.identifiers.org/>
PREFIX prosite: <http://purl.uniprot.org/prosite/>
PREFIX prints: <http://purl.uniprot.org/prints/>
PREFIX pirsf: <http://purl.uniprot.org/pirsf/>
PREFIX superfamily: <http://purl.uniprot.org/supfam/>
PREFIX tigrfam: <http://purl.uniprot.org/tigrfams/>
PREFIX pfam: <http://purl.uniprot.org/pfam/>
PREFIX smart: <http://purl.uniprot.org/smart/>
PREFIX faldo: <http://biohackathon.org/resource/faldo#>
PREFIX ensembl: <http://rdf.ebi.ac.uk/resource/ensembl/>
PREFIX transcript: <http://rdf.ebi.ac.uk/resource/ensembl.transcript/>
PREFIX protein: <http://rdf.ebi.ac.uk/resource/ensembl.protein/>
PREFIX exon: <http://rdf.ebi.ac.uk/resource/ensembl.exon/>
PREFIX term: <http://rdf.ebi.ac.uk/terms/ensembl/>
PREFIX taxon: <http://identifiers.org/taxonomy/>
PREFIX uniparc: <http://purl.uniprot.org/uniparc/>
```

**1. Count all QTLs in pig QTLdb.**
```
PREFIX obo: <http://purl.obolibrary.org/obo/>

SELECT
   COUNT(*)
FROM <http://www.animalgenome.org/QTLdb/pig> {
   ?qtl a obo:SO_0000771
}
```
->15905

**2. Count QTLs associated with the trait of interest (i.e. nipple quantity/teat number via VT/CMO ontologies).**
```
PREFIX obo: <http://purl.obolibrary.org/obo/>

SELECT
   COUNT(DISTINCT ?qtl) AS ?n
FROM <http://www.animalgenome.org/QTLdb/pig> {
   ?qtl a obo:SO_0000771 ;
      obo:RO_0002610 ?trait .
   FILTER(?trait IN (obo:VT_1000206, obo:CMO_0000445, obo:CMO_0000472, obo:CMO_0000473))
}
```
->258

**3. Count only those trait-associated QTLs that do contain/overlap with protein-coding genes.**
```
PREFIX obo: <http://purl.obolibrary.org/obo/>

SELECT
   COUNT(DISTINCT ?qtl)
FROM <http://www.animalgenome.org/QTLdb/pig> {
   ?qtl a obo:SO_0000771 ;
      obo:RO_0002610 ?trait ;
      obo:SO_overlaps ?gene .
   FILTER(?trait IN (obo:VT_1000206, obo:CMO_0000445, obo:CMO_0000472, obo:CMO_0000473))
}
```
->173

**4. Count only those trait-associated QTLs that do NOT contain/overlap with protein-coding genes.**
```
PREFIX obo: <http://purl.obolibrary.org/obo/>

SELECT
   COUNT(DISTINCT ?qtl)
FROM <http://www.animalgenome.org/QTLdb/pig> {
   ?qtl a obo:SO_0000771 ;
      obo:RO_0002610 ?trait .
   MINUS { ?qtl obo:SO_overlaps ?gene } .
   FILTER(?trait IN (obo:VT_1000206, obo:CMO_0000445, obo:CMO_0000472, obo:CMO_0000473))
}
```
->85

**5. Count all QTLs (regardless of trait of interest) across the pig chromosomes.**
```
PREFIX obo: <http://purl.obolibrary.org/obo/>

SELECT
   REPLACE(str(?chr), '.+/', '') AS ?chr
   COUNT(DISTINCT ?qtl) AS ?n
FROM <http://www.animalgenome.org/QTLdb/pig> {
   ?qtl a obo:SO_0000771 .
   ?qtl obo:SO_part_of ?chr .
}
GROUP BY ?chr ORDER BY DESC(?n)
```
|chr|n
|---|----
|1  |2072
|7  |1732
...

(20 rows in total)

**6. Count trait-associated QTLs across the pig chromosomes.**
```
PREFIX obo: <http://purl.obolibrary.org/obo/>

SELECT
   REPLACE(str(?chr), '.+/', '') AS ?chr
   COUNT(DISTINCT ?qtl) AS ?n
FROM <http://www.animalgenome.org/QTLdb/pig> {
   ?qtl a obo:SO_0000771 ;
      obo:SO_part_of ?chr ;
      obo:RO_0002610 ?trait .
   FILTER(?trait IN (obo:VT_1000206, obo:CMO_0000445, obo:CMO_0000472, obo:CMO_0000473))
}
GROUP BY ?chr ORDER BY DESC(?n)
```
|chr|n
|---|---
|7  |54
|8  |49
...

(19 rows in total)

**7. Count articles (PubMed IDs) that reference QTLs associated with the trait of interest.**
```
PREFIX obo: <http://purl.obolibrary.org/obo/>
PREFIX bibo: <http://purl.org/ontology/bibo/>

SELECT
   COUNT(DISTINCT ?pmid) AS ?n
FROM <http://www.animalgenome.org/QTLdb/pig> {
   ?qtl a obo:SO_0000771 ;
      obo:RO_0002610 ?trait ;
      bibo:isReferencedBy ?pmid .
   FILTER(?trait IN (obo:VT_1000206, obo:CMO_0000445, obo:CMO_0000472, obo:CMO_0000473))
}
```
->20

**8. List articles sorted by the number of trait-associated QTLs.**
```
PREFIX obo: <http://purl.obolibrary.org/obo/>
PREFIX bibo: <http://purl.org/ontology/bibo/>

SELECT
   ?pmid
   COUNT(?qtl) AS ?n
FROM <http://www.animalgenome.org/QTLdb/pig> {
   ?qtl a obo:SO_0000771 ;
      obo:RO_0002610 ?trait ;
      bibo:isReferencedBy ?pmid .
   FILTER(?trait IN (obo:VT_1000206, obo:CMO_0000445, obo:CMO_0000472, obo:CMO_0000473))
}
GROUP BY ?pmid ORDER BY DESC(?n)
```
|pmid	                               |n
|--------------------------------------|---
|http://identifiers.org/pubmed/26830357|130
|http://identifiers.org/pubmed/24981054|78
...

(20 rows in total)

**9. List pig breeds sorted by the number of trait-associated QTLs.**
```
PREFIX obo: <http://purl.obolibrary.org/obo/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>

SELECT
   str(?breed_name) AS ?breed_name
   COUNT(?qtl) AS ?n
WHERE {
   GRAPH <http://www.animalgenome.org/QTLdb/pig> {
      ?qtl a obo:SO_0000771 ;
         obo:RO_0002610 ?trait ;
         obo:RO_0002162 ?breed .
      FILTER(?trait IN (obo:VT_1000206, obo:CMO_0000445, obo:CMO_0000472, obo:CMO_0000473))
   }
   GRAPH <http://purl.bioontology.org/ontology/LBO> {
      ?breed rdfs:label ?breed_name
   }
}
GROUP BY ?breed_name ORDER BY DESC(?n)
```
|breed_name |n
|-----------|---
|Large White|310
Duroc       |116
...

(7 rows in total)

**10. List trait-associated QTLs sorted by the number of genes with which they overlap.**
```
PREFIX obo: <http://purl.obolibrary.org/obo/>
PREFIX dcterms: <http://purl.org/dc/terms/>

SELECT
   str(?qtl_id) as ?qtl_id
   ?qtldb
   COUNT(?gene) AS ?n
FROM <http://www.animalgenome.org/QTLdb/pig> {
   ?qtl a obo:SO_0000771 ;
      dcterms:identifier ?qtl_id ;
      dcterms:source ?qtldb ;
      obo:SO_overlaps ?gene ;
      obo:RO_0002610 ?trait .
   FILTER(?trait IN (obo:VT_1000206, obo:CMO_0000445, obo:CMO_0000472, obo:CMO_0000473))
}
GROUP BY ?qtl_id ?qtldb ORDER BY DESC(?n)
```
|qtl_id|qtldb                               |n
|------|------------------------------------|----
|5226  |http://identifiers.org/pigQTLdb/5226|3034
|5223  |http://identifiers.org/pigQTLdb/5223|2546
...

(173 rows in total)

**11. Count Ensembl genes that overlap with trait-associated QTLs.**
```
PREFIX obo: <http://purl.obolibrary.org/obo/>

SELECT
   COUNT(DISTINCT ?gene)
FROM <http://www.animalgenome.org/QTLdb/pig> {
   ?qtl a obo:SO_0000771 ;
      obo:SO_overlaps ?gene ;
      obo:RO_0002610 ?trait .
   FILTER(?trait IN (obo:VT_1000206, obo:CMO_0000445, obo:CMO_0000472, obo:CMO_0000473))
}
```
->10165

**12. List genes in QTLs associated with the trait of interest (incl. chromosome and PubMed ID info).**
```


PREFIX obo: <http://purl.obolibrary.org/obo/>
PREFIX dcterms: <http://purl.org/dc/terms/>

PREFIX obo: <http://purl.obolibrary.org/obo/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX bibo: <http://purl.org/ontology/bibo/>

SELECT
   DISTINCT(str(?qtl_id)) as ?qtl_id
   str(?gene_symbol) as ?gene_symbol
   replace(str(?chr), '.+/', '') AS ?chr
   ?pubmed
WHERE {
   GRAPH <http://www.animalgenome.org/QTLdb/pig> {
      ?qtl a obo:SO_0000771 ;
         dcterms:identifier ?qtl_id ;
         obo:SO_part_of ?chr ;
         obo:SO_overlaps ?gene ;
         obo:RO_0002610 ?trait ;
         bibo:isReferencedBy ?pubmed .
      FILTER(?trait IN (obo:VT_1000206, obo:CMO_0000445, obo:CMO_0000472, obo:CMO_0000473))
   }
   GRAPH <http://www.ensembl.org/pig> {
      ?gene rdfs:label ?gene_symbol
   }
}
```
|qtl_id|gene_symbol|chr|pubmed
|------|---------|---|--------
|277   |EIF2S1   |7  |http://identifiers.org/pubmed/11167524
|277   |MAX      |7  |http://identifiers.org/pubmed/11167524
...

(12114 rows in total)

**13. List only those pig genes in QTLs associated with the trait of interest which have human orthologs referenced in OMIM (incl. chromosome, PubMed and OMIM IDs).**
```
PREFIX obo: <http://purl.obolibrary.org/obo/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX bibo: <http://purl.org/ontology/bibo/>
PREFIX sio: <http://semanticscience.org/resource/>
PREFIX dcterms: <http://purl.org/dc/terms/>

SELECT
   DISTINCT(str(?qtl_id)) as ?qtl_id
   ?qtldb
   str(?gene_symbol) as ?gene_symbol
   replace(str(?chr), '.+/', '') AS ?chr
   ?pubmed
   ?omim
WHERE {
   GRAPH <http://www.animalgenome.org/QTLdb/pig> {
      ?qtl a obo:SO_0000771 ;
         dcterms:identifier ?qtl_id ;
         dcterms:source ?qtldb ;
         obo:SO_part_of ?chr ;
         obo:SO_overlaps ?gene ;
         obo:RO_0002610 ?trait ;
         bibo:isReferencedBy ?pubmed .
      FILTER(?trait IN (obo:VT_1000206, obo:CMO_0000445, obo:CMO_0000472, obo:CMO_0000473))
   }
   GRAPH <http://www.ensembl.org/pig> {
      ?gene rdfs:label ?gene_symbol;
         sio:SIO_000558 ?ortholog
   }
   GRAPH <http://www.ensembl.org/human> {
      ?ortholog obo:RO_0002331 ?bio2rdf_omim
   }
   GRAPH <http://bio2rdf.org/omim_resource:bio2rdf.dataset.omim.R4> {
      ?bio2rdf_omim a ?type ;
         owl:sameAs ?omim
   }
}
```
|qtl_id|qtldb|gene_symbol|chr|pubmed|omim
|------|-----|-----------|---|------|----
|277|http://identifiers.org/pigQTLdb/277|MAX|7|http://identifiers.org/pubmed/11167524|http://identifiers.org/omim/154950
|277|http://identifiers.org/pigQTLdb/277|ANPEP|7|http://identifiers.org/pubmed/11167524|http://identifiers.org/omim/151530

...

(9371 rows in total)

**14. Count unique protein accessions from UniProt that are referenced in Ensembl.**
```
PREFIX sio: <http://semanticscience.org/resource/>

SELECT
   COUNT(DISTINCT ?uniprot_acc)
FROM <http://www.ensembl.org/pig>
WHERE {
   ?s a <http://identifiers.org/uniprot> ;
      sio:SIO_000671 [ sio:SIO_000300 ?uniprot_acc ]
   FILTER regex(?uniprot_acc, '^[A-Z0-9]+$')
}
```
->25202

**15. Count unique protein accessions from UniProt that are referenced in Ensembl and in pig QTLdb for the trait of interest.**
```
PREFIX obo: <http://purl.obolibrary.org/obo/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>

SELECT
   COUNT(DISTINCT ?uniprot)
WHERE {
   GRAPH <http://www.ensembl.org/pig> {
      ?gene a obo:SO_0001217 ;
         rdfs:seeAlso ?uniprot .
      FILTER regex(?uniprot, 'uniprot/')
   }
   GRAPH <http://www.animalgenome.org/QTLdb/pig> {
      ?qtl a obo:SO_0000771 ;
      obo:SO_overlaps ?gene ;
         obo:RO_0002610 ?trait .
      FILTER(?trait IN (obo:VT_1000206, obo:CMO_0000445, obo:CMO_0000472, obo:CMO_0000473))
   }
}
```
->811