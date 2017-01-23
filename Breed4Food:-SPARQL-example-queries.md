### Supported namespaces (prefixes)
```
@prefix obo: <http://purl.obolibrary.org/obo/> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix bibo: <http://purl.org/ontology/bibo/> .
@prefix qtldb: <http://identifiers.org/pigQTLdb/> .
@prefix owl: <http://www.w3.org/2002/07/owl#> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .
@prefix pubmed: <http://identifiers.org/pubmed/> .
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix faldo: <http://biohackathon.org/resource/faldo#> .
@prefix dcterms: <http://purl.org/dc/terms/> .
```

### 1. Count all known QTLs in pig.
```
SELECT
   COUNT(DISTINCT ?qtl) AS ?n
FROM <http://www.animalgenome.org/QTLdb/pig> {
   ?qtl a obo:SO_0000771 ;
      obo:RO_0002610 ?trait
}
```

### 2. Count QTLs associated with the trait of interest.
```
SELECT
   COUNT(DISTINCT ?qtl) AS ?n
FROM <http://www.animalgenome.org/QTLdb/pig> {
   ?qtl a obo:SO_0000771 ;
      obo:RO_0002610 ?trait .
   FILTER(?trait IN (obo:VT_1000206, obo:CMO_0000445, obo:CMO_0000472, obo:CMO_0000473))
}
```

### 3. Count QTLs across the pig chromosomes.
```
SELECT
   REPLACE(str(?chr), '.+/', '') AS ?chr
   COUNT(DISTINCT ?qtl) AS ?n
FROM <http://www.animalgenome.org/QTLdb/pig> {
   ?qtl a obo:SO_0000771 .
   ?qtl obo:SO_part_of ?chr .
}
GROUP BY ?chr ORDER BY DESC(?n)
```

### 4. Count trait-associated QTLs across the pig chromosomes.
```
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

### 5. Count articles (PubMed IDs) that reference trait-associated QTLs.
```
SELECT
   COUNT(DISTINCT ?pmid) AS ?n
FROM <http://www.animalgenome.org/QTLdb/pig> {
   ?qtl a obo:SO_0000771 ;
      obo:RO_0002610 ?trait ;
      bibo:isReferencedBy ?pmid .
   FILTER(?trait IN (obo:VT_1000206, obo:CMO_0000445, obo:CMO_0000472, obo:CMO_0000473))
}
```

### 6. List articles sorted by the number of trait-associated QTLs.
```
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

### 7. List pig breeds sorted by the number of trait-associated QTLs.
```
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

### 8. List trait-associated QTLs sorted by the number of genes with which they overlap.
```
SELECT
   ?qtl_id
   COUNT(?gene) AS ?n
FROM <http://www.animalgenome.org/QTLdb/pig> {
   ?qtl a obo:SO_0000771 ;
      dcterms:source ?qtl_id ;
      obo:SO_overlaps ?gene ;
      obo:RO_0002610 ?trait .
   FILTER(?trait IN (obo:VT_1000206, obo:CMO_0000445, obo:CMO_0000472, obo:CMO_0000473))
}
GROUP BY ?qtl_id ORDER BY DESC(?n)
```

### 9. Count Ensembl genes that overlap with trait-associated QTLs.
```
SELECT
   COUNT(DISTINCT ?gene)
FROM <http://www.animalgenome.org/QTLdb/pig> {
   ?qtl a obo:SO_0000771 ;
      obo:SO_overlaps ?gene ;
      obo:RO_0002610 ?trait .
   FILTER(?trait IN (obo:VT_1000206, obo:CMO_0000445, obo:CMO_0000472, obo:CMO_0000473))
}
```

### 10. List gene(symbol)-QTL associations incl. chromosome info.
```
SELECT
   DISTINCT(str(?qtl_id)) as ?qtl_id
   str(?gene_symb) as ?gene_symb
   REPLACE(str(?chr), '.+/', '') AS ?chr
WHERE {
   GRAPH <http://www.animalgenome.org/QTLdb/pig> {
      ?qtl a obo:SO_0000771 ;
         rdfs:label ?qtl_id ;
         obo:SO_part_of ?chr ;
         obo:SO_overlaps ?gene ;
         obo:RO_0002610 ?trait .
      FILTER(?trait IN (obo:VT_1000206, obo:CMO_0000445, obo:CMO_0000472, obo:CMO_0000473))
   }
   GRAPH <http://ensembl.org/Sus_scrofa> {
      ?gene rdfs:label ?gene_symb
   }
}
```

### 11. Count UniProt accessions referenced from Ensembl.
```
SELECT
   COUNT(DISTINCT ?uniprot_acc)
FROM <http://ensembl.org/Sus_scrofa>
WHERE {
   ?s a <http://identifiers.org/uniprot> ;
      sio:SIO_000671 [ sio:SIO_000300 ?uniprot_acc ]
   FILTER regex(?uniprot_acc, '^[A-Z0-9]+$')
}
```

### 12. Count UniProt accessions referenced from Ensembl and coded by genes associated with the trait of interest.
```
SELECT
   COUNT(DISTINCT ?uniprot)
WHERE {
   GRAPH <http://ensembl.org/Sus_scrofa> {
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