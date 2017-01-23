### Supported namespaces (prefixes)
* Graph URI: `http://www.animalgenome.org/QTLdb/pig`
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
* Graph URI: `http://ensembl.org/Sus_scrofa`
```
@prefix obo: <http://purl.obolibrary.org/obo/> .
@prefix sio: <http://semanticscience.org/resource/> .
@prefix pirsf: <http://purl.uniprot.org/pirsf/> .
@prefix oa: <http://www.w3.org/ns/oa#> .
@prefix blastprodom: <http://purl.uniprot.org/prodom/> .
@prefix uniprot_gn: <http://purl.uniprot.org/uniprot/> .
@prefix identifiers: <http://identifiers.org/> .
@prefix gene3d: <http://purl.uniprot.org/gene3d/> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .
@prefix xml: <http://www.w3.org/XML/1998/namespace> .
@prefix scanprosite: <http://purl.uniprot.org/prosite/> .
@prefix prints: <http://purl.uniprot.org/prints/> .
@prefix exon: <http://rdf.ebi.ac.uk/resource/ensembl.exon/> .
@prefix dc: <http://purl.org/dc/elements/1.1/> .
@prefix dcat: <http://www.w3.org/ns/dcat#> .
@prefix prodom: <http://purl.uniprot.org/prodom/> .
@prefix dctypes: <http://purl.org/dc/dcmitype/> .
@prefix dcmit: <http://purl.org/dc/dcmitype/> .
@prefix superfamily: <http://purl.uniprot.org/supfam/> .
@prefix foaf: <http://xmlns.com/foaf/0.1/> .
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix tigrfam: <http://purl.uniprot.org/tigrfams/> .
@prefix prosite_patterns: <http://purl.uniprot.org/prosite/> .
@prefix faldo: <http://biohackathon.org/resource/faldo#> .
@prefix void: <http://rdfs.org/ns/void#> .
@prefix transcript: <http://rdf.ebi.ac.uk/resource/ensembl.transcript/> .
@prefix ensemblvariation: <http://rdf.ebi.ac.uk/terms/ensemblvariation/> .
@prefix hmmpanther: <http://purl.uniprot.org/panther/> .
@prefix term: <http://rdf.ebi.ac.uk/terms/ensembl/> .
@prefix interpro: <http://purl.uniprot.org/interpro/> .
@prefix pfam: <http://purl.uniprot.org/pfam/> .
@prefix prov: <http://www.w3.org/ns/prov#> .
@prefix pav: <http://purl.org/pav/> .
@prefix smart: <http://purl.uniprot.org/smart/> .
@prefix ensembl: <http://rdf.ebi.ac.uk/resource/ensembl/> .
@prefix pfscan: <http://purl.uniprot.org/profile/> .
@prefix dcterms: <http://purl.org/dc/terms/> .
@prefix ident_type: <http://idtype.identifiers.org/> .
@prefix oban: <http://purl.org/oban/> .
@prefix dataset: <http://rdf.ebi.ac.uk/dataset/ensembl/> .
@prefix prosite_profiles: <http://purl.uniprot.org/prosite/> .
@prefix taxon: <http://identifiers.org/taxonomy/> .
@prefix panther: <http://purl.uniprot.org/panther/> .
@prefix uniparc: <http://purl.uniprot.org/uniparc/> .
@prefix skos: <http://www.w3.org/2004/02/skos/core#> .
@prefix protein: <http://rdf.ebi.ac.uk/resource/ensembl.protein/> .
@prefix ensembl_variant: <http://rdf.ebi.ac.uk/resource/ensembl.variant/> .
@prefix freq: <http://purl.org/cld/freq/> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix hamap: <http://purl.uniprot.org/hamap/> .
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