### 1. Count all known quantitative trait loci (QTLs) in pig.
```
PREFIX obo: <http://purl.obolibrary.org/obo/>

SELECT
   COUNT(DISTINCT ?qtl) AS ?n
FROM <http://www.animalgenome.org/QTLdb/pig> {
   ?qtl a obo:SO_0000771 ;
      obo:RO_0002610 ?trait
}
```

### 2. Count QTLs associated with the trait of interest (ToI).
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

### 3. Count QTLs across the pig chromosomes.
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

### 4. Count trait-associated QTLs across the pig chromosomes.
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

### 5. Count articles (PubMed IDs) that reference QTLs associated with ToI.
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

### 6. List articles sorted by the number of QTLs associated with ToI.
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

### 7. List pig breeds sorted by the number of QTLs associated with ToI.
```
PREFIX obo: <http://purl.obolibrary.org/obo/>
PREFIX bibo: <http://purl.org/ontology/bibo/>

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

### 8. List QTLs sorted by the number of genes with which they overlap.
```
PREFIX obo: <http://purl.obolibrary.org/obo/>
PREFIX dcterms: <http://purl.org/dc/terms/>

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

### 9. Count Ensembl genes that overlap with QTLs associated with ToI.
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

### 10. List gene(symbol)-QTL associations incl. chromosome info.
```
PREFIX obo: <http://purl.obolibrary.org/obo/>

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
PREFIX obo: <http://purl.obolibrary.org/obo/>

SELECT
   COUNT(*)
FROM <http://ensembl.org/Sus_scrofa>
WHERE {
   ?gene a obo:SO_0001217 ;
      rdfs:seeAlso ?xref .
   FILTER regex(?xref, 'uniprot')
}
```

### 12. Count UniProt accessions referenced from Ensembl and coded by genes associated with ToI.
```
PREFIX obo: <http://purl.obolibrary.org/obo/>

SELECT
   COUNT(DISTINCT ?uniprot)
WHERE {
   GRAPH <http://ensembl.org/Sus_scrofa> {
      ?gene a obo:SO_0001217 ;
         rdfs:seeAlso ?uniprot .
      FILTER regex(?uniprot, 'uniprot')
   }
   GRAPH <http://www.animalgenome.org/QTLdb/pig> {
      ?qtl a obo:SO_0000771 ;
      obo:SO_overlaps ?gene ;
         obo:RO_0002610 ?trait .
      FILTER(?trait IN (obo:VT_1000206, obo:CMO_0000445, obo:CMO_0000472, obo:CMO_0000473))
   }
}
```